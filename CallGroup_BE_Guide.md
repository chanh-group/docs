# Kế hoạch triển khai cuộc gọi nhóm — LemonChat Backend

Triển khai group call trong `src/domain/call`, theo mô hình FE trong [WebRTC_FE_Dev_Guide.md](WebRTC_FE_Dev_Guide.md): REST cho thao tác, WebSocket để BE gửi cập nhật, LiveKit SDK cho audio/video. Direct giữ API, caller_id/callee_id và nghiệp vụ hiện tại; không ghi hoặc backfill direct vào call_participants.

## 1. Database cần triển khai

### 1.1. Bảng `calls`

Chỉ thêm một cột `kind`, enum `DIRECT | GROUP`, NOT NULL và default `DIRECT`. Các cuộc gọi cũ giữ nguyên dữ liệu.

| Trường                   | Direct                                | Group                                                                    |
| ------------------------ | ------------------------------------- | ------------------------------------------------------------------------ |
| `caller_id`              | Người gọi                             | Người khởi tạo, không đổi khi chuyển host                                |
| `callee_id`              | Bắt buộc có người nhận                | NULL                                                                     |
| `status`                 | Giữ các giá trị và nghiệp vụ hiện tại | GROUP_INIT → GROUP_ACTIVE → COMPLETED                                    |
| `started_at`             | Giữ nguyên                            | Thời điểm tạo phiên                                                      |
| `answered_at`            | Giữ nguyên                            | Lần đầu có ít nhất hai người JOINED                                      |
| `ended_at`, `end_reason` | Giữ nguyên                            | Thời điểm và nguyên nhân kết thúc                                        |
| `duration_secs`          | Giữ nguyên                            | Công thức hiện có: ended_at trừ answered_at; bằng 0 nếu chưa từng ACTIVE |

Thêm `GROUP_INIT`, `GROUP_ACTIVE` vào enum `call_status`; dùng lại `COMPLETED` cho mọi trường hợp group kết thúc. `end_reason` phân biệt HOST_ENDED, NO_ANSWER_TIMEOUT, CANCELLED_BEFORE_ACTIVE, INSUFFICIENT_PARTICIPANTS, MAX_DURATION, GROUP_DISBANDED hoặc SYSTEM_FAILURE. COMPLETED không mặc nhiên là gọi thành công.

Bỏ NOT NULL toàn cột callee_id, giữ FK tới users và thêm CHECK:

```sql
CHECK (
  (kind = 'DIRECT' AND callee_id IS NOT NULL)
  OR (kind = 'GROUP' AND callee_id IS NULL)
)
```

Thêm CHECK về status: DIRECT chỉ dùng các status cũ; GROUP chỉ dùng GROUP_INIT, GROUP_ACTIVE, COMPLETED. Giữ constraint caller khác callee. Thêm partial unique theo conversation_id cho GROUP có status GROUP_INIT/GROUP_ACTIVE để một group chỉ có một cuộc gọi mở.

`kind` lấy từ conversation sau khi kiểm quyền, không tin giá trị FE gửi. Khai báo schema bằng Drizzle, sinh migration bằng `db:generate`; không sửa tay SQL migration.

### 1.2. Bảng mới `call_participants`

Đây là **bảng mới duy nhất, chỉ lưu participant của group call**. Mỗi thành viên trong snapshot lời mời lúc bắt đầu có một hàng, gồm người khởi tạo; phải có ít nhất hai user hợp lệ. Initiator là ACCEPTED và is_host=true, được cấp join_attempt_id; các member khác là INVITED. ACCEPTED của initiator chưa làm tăng joinedCount. Chỉ insert/cập nhật bảng này khi calls.kind=GROUP; direct mới và cũ không có hàng participant.

| Cột               | Tác dụng                                                        |
| ----------------- | --------------------------------------------------------------- |
| `call_id`         | FK → calls.id                                                   |
| `user_id`         | FK → users.id; khóa chính ghép `(call_id,user_id)`              |
| `state`           | INVITED, ACCEPTED, JOINED, DECLINED, MISSED, RECONNECTING, LEFT |
| `is_host`         | Boolean, default false; chỉ group dùng vai trò host             |
| `invited_at`      | Thời điểm được mời                                              |
| `accepted_at`     | Thời điểm xin tham gia của lượt hiện tại                        |
| `joined_at`       | Thời điểm vào media; dùng chọn host tiếp theo                   |
| `left_at`         | Thời điểm rời                                                   |
| `join_attempt_id` | UUID của lượt media; phân biệt message/request cũ với lượt mới  |

`join_attempt_id` có thể NULL khi user chưa xin tham gia group call. Group dùng ID này làm LiveKit identity; BE map về user qua participant. Direct giữ identity=userId như hiện tại. Reconnect trong grace giữ ID và joined_at; Join again sau LEFT dùng ID mới và joined_at mới.

Index: `(user_id,call_id)` cho history, `(call_id,state)` cho roster/count; unique join_attempt_id khi khác NULL. Thêm partial unique index để mỗi cuộc gọi tối đa một host:

```sql
CREATE UNIQUE INDEX call_one_host
ON call_participants (call_id)
WHERE is_host = true;
```

Service giữ invariant host của group: initiator là host đầu tiên; host rời thì chọn người còn JOINED và còn quyền, theo `joined_at ASC, user_id ASC`. Việc cho host cũ LEFT, bỏ is_host và chọn host mới nằm trong cùng transaction, khóa hàng calls. Chỉ emit sau commit.

Số người tham gia được tính trực tiếp:

```sql
SELECT count(*) FROM call_participants
WHERE call_id = :callId AND state = 'JOINED';
```

ACCEPTED chưa tính vào count; phải có xác nhận kết nối media mới JOINED. BE cập nhật state, đếm lại và xử lý host/end trong cùng transaction. Count và roster không lưu thêm trong calls hoặc Redis.

### 1.3. Quan hệ và lịch sử

```mermaid
erDiagram
    conversations ||--o{ calls : contains
    users ||--o{ calls : initiates
    calls ||--o{ call_participants : group_participants
    users ||--o{ call_participants : participates
    calls ||--o| messages : has_call_card
    calls ||--o{ call_history_hidden_for_users : hidden_per_user
    users ||--o{ call_history_hidden_for_users : hides
```

Direct có thêm FK callee_id → users. Dùng lại messages.kind=CALL, messages.call_id và bảng call_history_hidden_for_users; không tạo loại message hoặc bảng session khác.

- Group: tạo một card CALL ngay lúc start, cập nhật cùng card khi count/host/status đổi; không tạo card thứ hai lúc end. Không đổi created_at của card.
- Direct: giữ hành vi tạo card khi kết thúc.
- History direct: tiếp tục đọc calls theo caller_id/callee_id, loại history đã hide; giữ caller/callee và profile trong response. Không JOIN hoặc EXISTS call_participants cho direct.
- History group: đọc calls với kind=GROUP, lọc EXISTS call_participants theo user_id rồi loại history đã hide.
- Nếu API trả cả hai loại, điều kiện quyền là `(kind=DIRECT AND user là caller/callee) OR (kind=GROUP AND EXISTS participant của user)`. Áp cursor/limit chung trên calls; không ghép hai trang độc lập. Các query direct phải được giới hạn kind=DIRECT khi cần để không đọc nhầm group trong bảng dùng chung.
- Phân trang calls trước, tải roster/profile theo batch; không join toàn roster rồi phân trang các dòng bị nhân lên.
- Card cập nhật phải ghi vào timeline sync hiện có. Giữ quyền xem/history boundary, hide riêng, preview/unread của CALL như code hiện tại.
- Direct mới và cũ tiếp tục chỉ dùng dữ liệu hiện có trong calls; không thêm thao tác ghi participant, không backfill hoặc chuyển đổi lịch sử direct.

Snapshot chỉ gồm danh sách user lúc bắt đầu. Người thêm mới sau đó không được join phiên cũ. Mỗi lần join/token phải kiểm user vẫn là thành viên hiện tại. Nếu user trong snapshot rời nhóm rồi được thêm lại, có thể xin join khi phiên còn mở và đã có quyền trở lại.

### 1.4. Redis và timer

| Nơi lưu                           | Dữ liệu                                            | Tác dụng                                              |
| --------------------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| PostgreSQL                        | calls và call_participants                         | Trạng thái phiên, danh sách tham gia, host và lịch sử |
| Redis `call:active:user:<userId>` | Owner của cuộc gọi/lượt đang giữ user, có TTL      | Ngăn user gọi direct và join group cùng lúc           |
| Redis adapter hiện có             | Socket.IO pub/sub                                  | Chuyển event và thao tác room                         |
| Redis rate limit hiện có          | Counter user/IP                                    | Chống spam start/join/token                           |
| Map timer trong BE                | Init/ring, chờ join, reconnect grace, max duration | Xử lý các thời hạn khi ứng dụng đang chạy             |

Direct tiếp tục giữ busy cho caller/callee trong giai đoạn ring. Group giữ busy cho initiator và người đã xin join, không khóa tất cả người được mời. Direct có thể dùng owner=callId như hiện tại; group dùng owner=callId:joinAttemptId để message lượt cũ không xóa busy lượt mới.

Luồng group dùng CacheStore và Lua compare owner khi release/renew, không ghi đè hoặc xóa vô điều kiện. Dùng cùng key theo user với direct hiện tại, không thay flow lock direct. Trước khi cho group join, kiểm busy và đối chiếu cả direct trong calls lẫn group qua call_participants; Redis lỗi trả lỗi hạ tầng 503 cho REST hoặc UNAVAILABLE trong ACK của message, không giả thành BUSY.

Giá trị group đưa vào constants: init/ring 45 giây, chờ join 30 giây, reconnect grace 15 giây, max duration 5 giờ; token TTL dùng cấu hình hiện có. Timer lưu deadline trong bộ nhớ, gắn callId/userId/joinAttemptId, không gia hạn do request hoặc message lặp; clear khi hoàn tất và khi shutdown.

Phạm vi triển khai là một BE phục vụ project học tập. Không bổ sung cơ chế phục hồi timer sau restart, hàng đợi bền vững hoặc xử lý đa node cho lifecycle call.

## 2. Các message WebSocket cần triển khai

### 2.1. FE → BE: báo kết nối media

Start/Accept/Reject/Cancel/Join/Leave/End/Token và đọc snapshot dùng REST ở mục 3. FE chỉ bổ sung một message group:

| Message          | Payload                                                                    | Xử lý                                                                                                                           |
| ---------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| call:media-state | callId, joinAttemptId, connectionState=CONNECTED/RECONNECTING/DISCONNECTED | Báo trạng thái LiveKit SDK của chính user; BE kiểm user từ socket, quyền, call còn mở và đúng attempt trước khi đổi participant |

Khi SDK kết nối thành công, FE gửi CONNECTED; khi SDK reconnecting/disconnected ngoài ý muốn, gửi trạng thái tương ứng. Message không mang userId/isHost để xin quyền. Chỉ socket đang điều khiển lượt gọi được báo; không báo hộ user khác.

BE trả Socket.IO ACK riêng: {ok:true,data:{call: snapshot}} hoặc {ok:false,error:{code,message}}. Validation/auth/attempt/quyền/rate limit đều có ACK lỗi, không im lặng bỏ qua. Token không đi qua ACK này. ACK timeout thì FE gọi GET /api/calls/sync để kiểm tra, không tự kết luận participant đã LEFT.

**Cần hỗ trợ từ FE** (sau await room.connect() thành công gửi CONNECTED; xử lý SDK Reconnecting/Reconnected/Disconnected để báo trạng thái của chính mình. Từ chối quyền mic/camera vẫn giữ kết nối và không gửi DISCONNECTED, theo Soft Permission Fallback của direct. Không triển khai bộ lệnh điều khiển call bằng WebSocket).

### 2.2. BE → FE

BE cập nhật DB và commit trước rồi emit. Envelope group có kind=GROUP, callId, conversationId; khi thay đổi participant có userId/joinAttemptId và summary joinedCount/hostUserId. Host/count do BE tính; không broadcast token hoặc myState/quyền riêng của viewer.

| Message                       | Khi gửi / payload                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| call:incoming                 | Lời mời: caller summary, media, ringExpiresAt, placeholderMessageId                                                |
| call:participant-accepted     | userId, joinAttemptId; xin join hợp lệ, chưa tăng joinedCount                                                      |
| call:participant-declined     | userId; từ chối cá nhân, những người khác tiếp tục                                                                 |
| call:participant-missed       | userId, attempt nếu có, reason RING_TIMEOUT/JOIN_TIMEOUT/JOIN_FAILED                                               |
| call:participant-joined       | userId, joinAttemptId, joinedAt, count mới; FE đã báo SDK connected và BE chấp nhận transition                     |
| call:participant-reconnecting | userId, attempt, reconnectExpiresAt; giữ host/busy trong grace                                                     |
| call:participant-reconnected  | userId, attempt, count; về trước grace, giữ joinedAt/host                                                          |
| call:participant-left         | userId, attempt, reason USER_LEAVE/DISCONNECTED_TIMEOUT/MEMBERSHIP_REVOKED/JOIN_FAILED; gồm cả user bị BE buộc rời |
| call:host-transferred         | previousHostId, hostUserId mới; gửi các người đang theo dõi phiên                                                  |
| call:updated                  | Summary công khai: status, media, callerId, count, host, card ID, timestamps/endReason/durationSecs                |
| call:ended                    | COMPLETED, endedAt, endReason, durationSecs, joinedCount=0, hostUserId=NULL                                        |
| call:history-updated          | callId/kind; yêu cầu refresh history                                                                               |
| call:timeline-updated         | conversationId/callId/kind/placeholderMessageId; refresh card hiện có                                              |

Audience:

- Incoming tới user rooms của snapshot member còn quyền, trừ initiator.
- Accepted/declined/missed/left tới call room và user room của user bị tác động. Các tab khác của user đóng incoming popup khi user đã accept/decline/missed.
- Joined/reconnecting/reconnected/host-transferred tới call room; gửi user room liên quan khi cần.
- Ended tới call room và user rooms của toàn snapshot còn quyền, kể cả người còn INVITED hoặc đã LEFT; popup đang đổ chuông cũng phải đóng.
- Updated/timeline-updated tới member được xem card theo history boundary; history-updated tới user có mục lịch sử.
- Join hoặc API sync hợp lệ cho socket của user join lại call room, nhưng không tự chuyển participant sang JOINED. BE có thể dùng userRoom để bổ sung routing khi socket chưa kịp vào room.

Emit một lần tới union các room để dedup socket. Khi kick/leave group phải rời room và thu hồi quyền nhận live state. Snapshot private trả qua REST/ACK riêng, không phát bản mapper của một viewer cho cả nhóm.

### 2.3. FE xử lý tránh trùng với SDK

- LiveKit SDK quản lý track và ô video/audio; BE quản lý participant, count, host, placeholder và kết thúc.
- Không tự cộng/trừ count theo event SDK; dùng joinedCount BE gửi và snapshot REST.
- call:participant-left của chính user, đúng attempt: dừng media và đóng màn gọi cá nhân; group có thể vẫn tiếp tục.
- call:ended: hiển thị kết quả, disconnect SDK, bỏ nút Join, cập nhật card/history và đóng màn gọi theo UI.
- Toast rời/kết thúc chỉ theo message BE; SDK disconnected đến sau chỉ cleanup. Lệnh Leave/End đã hoàn tất thì media-state DISCONNECTED lặp là no-op.

**Cần hỗ trợ từ FE** (nhận các message trên; SDK xử lý media, BE quyết định UI nghiệp vụ. Khi event đến mà thiếu snapshot, hoặc nghi có dữ liệu trễ, fetch REST thay vì cộng/trừ trạng thái bằng tay).

## 3. Các service và API cần triển khai

### 3.1. File và trách nhiệm

| File                                              | Việc cần làm                                                                                   |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| call/controller.ts, dto/*                         | REST group theo route calls hiện tại; validation, response mapper và rate limit                |
| realtime/gateway.ts, constants.ts, types.ts       | Một handler FE → BE call:media-state; event BE → FE, ACK và hook socket disconnect/reconnect   |
| call/service.ts                                   | Use case group start/accept/join/reject/cancel/leave/end/token/sync/media-state và Map timer   |
| call/lifecycle.ts                                 | Hàm thuần chọn host, transition và điều kiện kết thúc                                          |
| call/pg.ts, repository.ts                         | Participant group, transaction/lock/count, card/timeline, query snapshot/history               |
| call/media.ts                                     | LiveKitMediaService cho group: cấp token, remove đúng identity và delete room bằng SDK hiện có |
| call/schema.ts, types.ts, constants.ts, module.ts | Kind/status, schema participant, DI và các constants                                           |
| message và conversation                           | Hydrate card, history visibility, hook leave/kick/disband nhóm                                 |

Direct giữ use case, API/event và cách gọi SDK hiện tại; không refactor hoặc ghi participant cho direct. Không triển khai webhook hoặc raw-body parser.

SQL nằm trong pg.ts, không trong controller/gateway/service. Khóa theo conversation → calls → participant theo userId; cùng thứ tự khi join/leave/kick/end. Không gọi Redis/SDK/emit trong lúc giữ DB transaction. Tải roster/profile theo batch, Promise.all cho I/O độc lập. Dùng get_env(), CacheStore, RateLimiter và typed errors hiện có.

### 3.2. REST API: FE gửi thao tác

Base path /api/calls. Direct dùng các request như hiện tại; phần body/query bổ sung dưới đây chỉ bắt buộc khi xử lý GROUP.

| API                                              | Hành vi group / response                                                                                                                                      |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| POST /calls                                      | Body conversationId, media; kiểm GROUP và membership, tạo GROUP_INIT/snapshot/host/card. Trả 201 snapshot với myJoinAttemptId của initiator; chưa có token.   |
| GET /calls/:id/token?joinAttemptId=...           | Cấp token riêng cho attempt hiện tại ACCEPTED/JOINED/RECONNECTING còn được phép; initiator dùng sau Start, user dùng khi cần cấp lại. Cache-Control no-store. |
| POST /calls/:id/accept                           | Body joinAttemptId, previousJoinAttemptId; dùng chung logic join group. Direct tiếp tục accept không cần các field này.                                       |
| POST /calls/:id/join                             | Body như accept; Join từ card hoặc Join again sau LEFT/MISSED/DECLINED; trả 200 snapshot + livekit connection details.                                        |
| POST /calls/:id/reject                           | Dùng reason theo allowlist hiện có khi cần; group INVITED → DECLINED, không kết thúc toàn phiên.                                                              |
| POST /calls/:id/cancel                           | Chỉ host khởi tạo khi GROUP_INIT; COMPLETED + CANCELLED_BEFORE_ACTIVE, phát call:ended. Direct giữ flow cancel hiện tại.                                      |
| POST /calls/:id/leave                            | Body joinAttemptId và reason hợp lệ như USER_LEAVE/WINDOW_CLOSED; rời cá nhân, count/host/end theo luật. Trả snapshot.                                        |
| POST /calls/:id/end                              | Chỉ host group được End for everyone; trước ACTIVE ghi CANCELLED_BEFORE_ACTIVE, sau ACTIVE ghi HOST_ENDED. Direct giữ quyền caller/callee hiện tại.           |
| GET /calls/:id                                   | Snapshot group theo quyền; direct giữ response và caller/callee hiện tại.                                                                                     |
| GET /calls/active                                | Giữ shape {call}; direct tìm theo caller/callee, group qua ACCEPTED/JOINED/RECONNECTING của participant. Lời mời INVITED không chiếm active call.             |
| GET /calls/sync?knownCallIds=...                 | activeCall, invitations chưa hết hạn, snapshot known call kể cả COMPLETED, unavailableCallIds và serverTime; không trả token.                                 |
| GET /calls?conversationId=&cursor=&limit=        | History direct theo caller/callee; group theo EXISTS participant. Nếu trả chung, cursor/limit chung trên calls.                                               |
| DELETE /calls/:id/history, DELETE /calls/history | Hide history cá nhân đã terminal; không xóa participant, card hoặc dữ liệu người khác.                                                                        |

Response REST theo wrapper created()/ok() hiện tại, không dùng Socket.IO ACK cho HTTP. Accept/join trả snapshot cùng livekit:{serverUrl,room,token} trong data của người gọi API; GET token trả connection details riêng. Không đưa token vào call:accepted/call:updated broadcast của group.

Route literal active/sync phải khai báo trước :id. knownCallIds có giới hạn theo constants và UUID validation; user mất quyền vào unavailableCallIds, không làm cả batch sync thất bại. Group snapshot gồm status/media/caller, hostUserId, joinedCount, roster được phép, myState/myJoinAttemptId, joinEligibility, card ID, timestamps/endReason/durationSecs và serverTime; deadline trong Map có thể trả ringExpiresAt/reconnectExpiresAt.

**Cần hỗ trợ từ FE** (giữ callApi REST hiện tại; bổ sung joinGroupCall, leaveGroupCall và syncCalls. Group Accept gửi body attempt; initiator lấy token qua GET token sau Start. Cúp máy/đóng cửa sổ group dùng /leave; chỉ host chủ động End for everyone mới dùng /end. Hủy lúc đang chờ dùng /cancel. Direct giữ /end khi cúp máy).

### 3.3. Join và báo trạng thái media

Accept/Join gửi {joinAttemptId,previousJoinAttemptId}. FE tạo UUID mới khi chủ động Join again; previousJoinAttemptId lấy từ snapshot, NULL khi chưa có lượt. Initiator dùng ID BE trả từ Start.

1. Cùng ID hiện tại còn hợp lệ: trả trạng thái/token khi cần, không reset accepted_at/timer/count.
2. Lượt đã LEFT/MISSED: không tự mở lại bằng ID cũ.
3. ID hiện tại khác previousJoinAttemptId hoặc đang có lượt khác hoạt động: trả conflict để FE GET snapshot.
4. Khi hợp lệ: ACCEPTED, giữ busy, đặt join timer; response API trả token riêng.
5. Khi SDK connect thành công, FE gửi call:media-state CONNECTED. BE kiểm user từ socket, call GROUP còn mở, membership, attempt và deadline rồi mới ghi JOINED.
6. Đủ hai JOINED lần đầu: GROUP_ACTIVE, set answered_at một lần, đặt max-duration timer, commit card/timeline rồi emit.

Leave/token/media-state phải gắn đúng attempt. BE nhớ socket điều khiển lượt gọi trong bộ nhớ khi CONNECTED/phục hồi; không lưu device/socket ID trong DB. Socket chat khác không được tự phục hồi hoặc kéo dài grace cho lượt.

| State hiện tại                           | Báo cáo / hành động              | Kết quả                                                                                                        |
| ---------------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| ACCEPTED                                 | CONNECTED trước join deadline    | JOINED, clear join timer, joinedAt mới và count mới                                                            |
| ACCEPTED                                 | RECONNECTING                     | Giữ chờ join, không tạo grace hoặc gia hạn join deadline                                                       |
| ACCEPTED                                 | DISCONNECTED do connect thất bại | MISSED nếu chưa từng join, LEFT nếu join lại; JOIN_FAILED, clear timer/release busy, áp luật host/init khi cần |
| JOINED                                   | CONNECTED lặp                    | No-op, không đổi joinedAt/count                                                                                |
| JOINED                                   | RECONNECTING hoặc DISCONNECTED   | RECONNECTING, đặt một grace deadline, giữ host/busy                                                            |
| RECONNECTING                             | CONNECTED trước deadline         | JOINED, giữ joinedAt/host, clear grace                                                                         |
| RECONNECTING                             | CONNECTED sau deadline           | Hoàn tất timeout, không khôi phục attempt cũ; trả snapshot/lỗi để FE sync                                      |
| LEFT/MISSED/DECLINED hoặc call COMPLETED | CONNECTED của lượt cũ            | Không mở lại, muốn tham gia phải qua REST join nếu còn quyền                                                   |

/leave nhận cả ACCEPTED để user hủy lúc đang connect; không chờ SDK mới release busy. /reject chỉ chuyển INVITED; DECLINED lặp là no-op, người đã tham gia phải dùng /leave. Socket disconnect trước JOINED vẫn giữ join deadline. Kiểm thời hạn trong Map, không chỉ dựa timer callback đã được chạy hay chưa.

**Cần hỗ trợ từ FE** (giữ attempt qua retry; sau F5/timeout GET snapshot trước, không tự replay Start/Join. Hook group phải quản lý nhiều participant/track theo identity=joinAttemptId và map sang user qua roster, thay vì một remoteVideoTrack/remoteAudioTrack của direct).

### 3.4. Quy tắc lifecycle và đối chiếu message

| Tình huống                             | Xử lý / thông báo                                                                                                         |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Start                                  | GROUP_INIT; initiator ACCEPTED và có busy nhưng chưa JOINED. HTTP response riêng, call:incoming/updated/timeline-updated. |
| Hai JOINED lần đầu                     | GROUP_ACTIVE, answered_at một lần; participant-joined và updated.                                                         |
| Chưa đủ hai người trước init timeout   | COMPLETED + NO_ANSWER_TIMEOUT; ended/updated/history-updated/timeline-updated tới cả user còn đổ chuông.                  |
| Host hủy hoặc Leave khi GROUP_INIT     | COMPLETED + CANCELLED_BEFORE_ACTIVE; call:ended, không cần event cancelled riêng cho group.                               |
| Host chưa vào nhưng hai người khác vào | Bầu JOINED sớm nhất nếu host chưa JOINED/không có grace; host-transferred.                                                |
| Leave hoặc quá grace                   | LEFT, đếm lại; participant-left tới cả user bị loại, bầu host nếu cần.                                                    |
| Dưới hai JOINED sau ACTIVE             | Chờ grace còn hợp lệ; hết grace không đủ người thì COMPLETED + INSUFFICIENT_PARTICIPANTS.                                 |
| Host end hoặc max duration             | COMPLETED với reason tương ứng, clear timer/busy, cập nhật card và call:ended/invalidation.                               |
| Kick/leave group/disband               | Thu hồi membership, LEFT hoặc COMPLETED; membership event hiện có và call state tương ứng.                                |

Các tên participant-* và invalidation trong bảng có prefix call: như mục 2. Init timer không end phiên GROUP_ACTIVE. User đang ACTIVE decline/missed không làm kết thúc phần còn lại. End luôn hoàn tất participant/bỏ host; host cũ quay lại không tự giành host. Message/request lặp trả trạng thái hiện tại, không tạo card hoặc transition thứ hai.

## 4. Sequence Diagram các tình huống trong group call

### 4.1. Tạo cuộc gọi và initiator vào media

```mermaid
sequenceDiagram
    actor A as Người tạo A
    participant BE as Backend
    participant DB as PostgreSQL
    participant LK as LiveKit
    actor G as Thành viên nhóm
    A->>BE: POST /api/calls (conversationId, media)
    BE->>BE: Xác thực, kiểm quyền và acquire busy
    BE->>DB: GROUP_INIT, snapshot, host A và card CALL
    DB-->>BE: Commit
    BE->>BE: Đặt init/ring/join timer
    BE-->>A: 201 snapshot với myJoinAttemptId
    BE-->>G: call:incoming, call:updated, call:timeline-updated
    A->>BE: GET /api/calls/id/token?joinAttemptId=...
    BE-->>A: 200 connection details riêng
    A->>LK: room.connect
    LK-->>A: SDK connected
    A->>BE: Socket call:media-state CONNECTED
    BE->>DB: JOINED, đếm lại, commit
    BE-->>G: call:participant-joined và call:updated
```

Nếu group đã có call mở, trả thông tin phiên/conflict để FE GET snapshot. DB thất bại sau acquire busy thì release đúng owner, trả lỗi có context; không tạo thêm card khi retry phiên hiện có.

### 4.2. Accept / Join / Join again

```mermaid
sequenceDiagram
    actor U as User B
    participant BE as Backend
    participant DB as PostgreSQL
    participant LK as LiveKit
    actor G as Client liên quan
    U->>BE: POST /api/calls/id/accept hoặc /join với attempt
    BE->>BE: Kiểm auth, snapshot/member/busy
    BE->>DB: Đúng lượt, participant ACCEPTED
    DB-->>BE: Commit
    BE->>BE: Đặt join timer, cấp token
    BE-->>U: 200 snapshot và livekit riêng
    BE-->>G: call:participant-accepted
    U->>LK: room.connect
    LK-->>U: SDK connected
    U->>BE: Socket call:media-state CONNECTED
    BE->>DB: Đúng attempt/deadline, JOINED và đếm
    opt Hai JOINED lần đầu
        BE->>DB: GROUP_ACTIVE và answeredAt
    end
    DB-->>BE: Commit card/timeline
    BE->>BE: Clear join timer
    BE-->>U: ACK riêng của media-state
    BE-->>G: call:participant-joined và call:updated
```

### 4.3. Từ chối, hủy và bỏ qua

```mermaid
sequenceDiagram
    actor U as Người nhận hoặc host
    participant BE as Backend và timer
    participant DB as PostgreSQL
    actor G as Client liên quan
    alt Người nhận từ chối
        U->>BE: POST /api/calls/id/reject
        BE->>DB: INVITED sang DECLINED, commit
        BE-->>U: 200 snapshot
        BE-->>G: call:participant-declined
    else Host hủy lúc GROUP_INIT
        U->>BE: POST /api/calls/id/cancel
        BE->>DB: COMPLETED và CANCELLED_BEFORE_ACTIVE, commit
        BE-->>U: 200 snapshot
        BE-->>G: call:ended và invalidation
    else Hết hạn lời mời
        BE->>DB: INVITED còn lại sang MISSED, commit
        BE-->>G: call:participant-missed
    end
    opt Hết init timeout khi vẫn GROUP_INIT
        BE->>DB: COMPLETED và NO_ANSWER_TIMEOUT, commit
        BE->>BE: Clear timer và release busy
        BE-->>G: call:ended tới cả popup đang đổ chuông
    end
```

### 4.4. Leave và chuyển host

```mermaid
sequenceDiagram
    actor U as Người rời
    participant BE as Backend
    participant DB as PostgreSQL
    participant LK as LiveKit
    actor G as Người còn lại
    U->>BE: POST /api/calls/id/leave (joinAttemptId)
    BE->>DB: Lock, đúng user/attempt, LEFT và count
    alt Còn đủ người hoặc còn grace
        opt U là host
            BE->>DB: Chọn host JOINED sớm nhất nếu có
        end
        DB-->>BE: Commit
        BE-->>G: call:participant-left, call:host-transferred nếu đổi
        BE->>LK: Remove identity lượt U
    else Không đủ người và không còn grace
        BE->>DB: COMPLETED, update card, commit
        BE-->>G: call:ended
        BE->>LK: Delete room
    end
    BE->>BE: Clear timer và release busy đúng owner
    BE-->>U: 200 snapshot
    LK-->>G: SDK cập nhật track/ô video
```

SDK disconnected sau Leave không chuyển LEFT sang RECONNECTING. FE dùng count BE, không trừ thêm theo SDK.

### 4.5. Host kết thúc cho mọi người

```mermaid
sequenceDiagram
    actor H as Host
    participant BE as Backend
    participant DB as PostgreSQL
    participant LK as LiveKit
    actor G as Client liên quan
    H->>BE: POST /api/calls/id/end
    BE->>DB: Lock, kiểm is_host theo user từ JWT
    alt Không có quyền
        BE-->>H: HTTP 403
    else Đúng host
        BE->>DB: COMPLETED, endedAt/reason và card, commit
        BE->>BE: Clear timer và release busy
        BE-->>H: 200 snapshot
        BE-->>G: call:ended tới người tham gia và được mời
        BE->>LK: Delete room
    end
```

**Cần hỗ trợ từ FE** (call:ended đóng cả màn gọi lẫn popup; cập nhật card/history, bỏ Join. Xử lý kết thúc một lần theo callId, SDK disconnected đến sau chỉ cleanup. Riêng self participant-left đóng màn của chính user, không kết thúc UI của cả nhóm).

### 4.6. Rời nhóm, bị kick hoặc disband

```mermaid
sequenceDiagram
    actor U as Người thao tác nhóm
    participant BE as Conversation và Call backend
    participant DB as PostgreSQL
    participant LK as LiveKit
    actor G as Client liên quan
    U->>BE: API leave group, remove member hoặc disband hiện có
    BE->>DB: Lock conversation/call, thu hồi quyền và LEFT hoặc end
    BE->>DB: Bầu host nếu cần, update card, commit
    BE->>BE: Clear timer và release busy liên quan
    BE-->>G: Membership event, participant-left/host-transferred/ended phù hợp
    BE->>LK: Remove identity hoặc delete room
```

**Cần hỗ trợ từ FE** (member-removed/disbanded hoặc REST trả mất quyền thì dừng media và bỏ Join, không chờ riêng call:ended).

## 5. Mất mạng, bỏ lỡ WebSocket và reconnect không kịp

### 5.1. Socket reconnect trong grace

Socket.IO là kênh cập nhật và báo kết nối của group. Socket điều khiển lượt gọi mất kết nối thì RECONNECTING, chờ 15 giây và giữ host/busy. Nếu LiveKit media còn chạy nhưng Socket.IO chưa về, quá grace BE vẫn loại lượt đó để thống nhất vòng đời như cách direct hiện tại chờ socket reconnect.

```mermaid
sequenceDiagram
    actor FE as Client A
    participant BE as Backend
    participant DB as PostgreSQL
    Note over FE,BE: Socket mất kết nối, media có thể vẫn còn
    BE->>DB: JOINED sang RECONNECTING, commit
    BE->>BE: Đặt grace timer đúng attempt
    FE->>BE: Socket reconnect, chờ ready
    FE->>BE: GET /api/calls/sync?knownCallIds=C1
    BE->>DB: Snapshot nhất quán và quyền viewer
    BE-->>FE: 200 snapshot và attempt hiện tại
    FE->>BE: Socket call:media-state CONNECTED khi SDK thực sự connected
    BE->>DB: Đúng attempt trong grace, JOINED, commit
    BE->>BE: Clear grace, giữ host/joinedAt
    BE-->>FE: call:participant-reconnected và count mới
```

**Cần hỗ trợ từ FE** (sau ready/reconnect, online, F5 hoặc focus lại gọi REST sync; không khôi phục host từ local state. Chỉ báo CONNECTED khi SDK đang connected, socket reconnect một mình không biến participant thành JOINED).

### 5.2. Media gián đoạn nhưng Socket.IO vẫn hoạt động

```mermaid
sequenceDiagram
    actor FE as Client A
    participant LK as LiveKit
    participant BE as Backend
    participant DB as PostgreSQL
    LK-->>FE: SDK reconnecting/disconnected
    FE->>BE: Socket call:media-state RECONNECTING/DISCONNECTED
    BE->>DB: Đúng attempt, RECONNECTING, commit
    BE->>BE: Đặt một grace deadline
    BE-->>FE: ACK, call:participant-reconnecting tới client liên quan
    FE->>LK: SDK thử phục hồi
    LK-->>FE: SDK connected/reconnected
    FE->>BE: Socket call:media-state CONNECTED
    BE->>DB: JOINED nếu còn grace, commit
    BE->>BE: Clear grace, giữ host và joinedAt
    BE-->>FE: ACK, call:participant-reconnected
```

Nếu connect thất bại ngay ở ACCEPTED thì xử lý JOIN_FAILED và join timer theo mục 3, không giả là đã JOINED. Tắt mic/camera hoặc bị từ chối quyền thiết bị không phải mất kết nối.

### 5.3. Reconnect sau timeout hoặc bỏ lỡ ended

```mermaid
sequenceDiagram
    participant BE as Backend và grace timer
    participant DB as PostgreSQL
    participant LK as LiveKit
    actor G as Người còn lại
    actor A as User quay lại muộn
    BE->>DB: Recheck attempt/deadline/state, LEFT và count
    alt Đủ người hoặc còn grace khác
        BE->>DB: Bầu host JOINED nếu cần, commit
        BE-->>G: call:participant-left, call:host-transferred nếu đổi
        BE->>LK: Remove attempt quá hạn
    else Không đủ người và không còn grace
        BE->>DB: COMPLETED và card, commit
        BE-->>G: call:ended
        BE->>LK: Delete room
    end
    A->>BE: GET /api/calls/sync sau khi trở lại
    BE-->>A: 200 snapshot và quyền hiện tại
    alt Call còn mở và còn quyền
        A->>BE: POST /api/calls/id/join khi bấm Join again
        Note over A,BE: Attempt/joinedAt mới, không tự lấy lại host
    else COMPLETED hoặc mất quyền
        A->>A: Dừng media, đóng màn gọi, cập nhật card
    end
```

**Cần hỗ trợ từ FE** (LEFT thì Join again qua REST nếu còn quyền; COMPLETED thì dừng media, bỏ Join và cập nhật history/card. Không tự dùng token cũ để nối lại hoặc replay lệnh chưa biết kết quả).

### 5.4. Request/message trễ và mất response

REST snapshot là nguồn đúng. FE mỗi call chỉ chạy một sync/fetch tại một thời điểm; event đến trong lúc fetch thì đánh dấu fetch lại sau đó. Khi reconnect/F5 bỏ response hoặc ACK của lượt kết nối cũ. Không lưu version hoặc hàng đợi vào DB.

| Tình huống                         | BE                                                                             | Cần hỗ trợ từ FE                                         |
| ---------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------- |
| Start mất response                 | Một group chỉ một call mở, trả phiên hiện tại/conflict                         | GET active/sync trước khi retry Start                    |
| Accept/Join mất response           | Retry đúng attempt trả trạng thái/token khi hợp lệ, không reset deadline/count | Giữ attempt, GET snapshot rồi retry nếu cần              |
| Leave/End mất response             | LEFT/COMPLETED trả snapshot, không tạo transition thứ hai                      | Sync thay vì suy rằng thao tác chưa thực hiện            |
| media-state mất ACK/lặp            | Đúng call/user/attempt, no-op nếu đã áp dụng                                   | GET sync; gửi lại trạng thái SDK hiện tại khi hợp lệ     |
| Message/timer của lượt cũ          | Không ghi đè attempt mới, cleanup đúng identity                                | Gắn attempt đúng màn gọi, bỏ ACK cũ                      |
| Đóng tab không Leave được          | Socket disconnect → grace → LEFT/end                                           | beforeunload chỉ best effort, không phụ thuộc để cleanup |
| Bỏ lỡ event participant/host/ended | GET sync trả known call kể cả COMPLETED; mất quyền vào unavailableCallIds      | Sync sau ready/focus và khi mở lại màn gọi               |
| Redis/SDK lỗi                      | HTTP/ACK lỗi hạ tầng, không giả thành BUSY/DECLINED/MISSED                     | Hiển thị lỗi kết nối, retry có giới hạn và sync          |

Timer phải recheck attempt/state/socket điều khiển và deadline trước khi áp dụng. Socket chat khác không được tự phục hồi hoặc kéo dài grace. Token chỉ trả qua REST riêng cho đúng user/attempt, không nằm trong sync hoặc broadcast.

### 5.5. Kiểm thử và phần FE cần hỗ trợ

- Unit mirror controller/gateway/service/pg/lifecycle/DTO/media; stub DB/SDK I/O, dùng MemoryCacheService khi cần. API dùng wrapper REST hiện có; chỉ media-state có Socket.IO ACK.
- DB e2e: một group mở, tối đa một host, join tranh kick/end, host leave/end đồng thời, card/history không nhân đôi.
- Test đủ REST start/accept/reject/cancel/join/leave/end/token/active/detail/sync và toàn bộ message BE → FE. Direct không ghi/backfill participant, history vẫn theo caller/callee.
- Test CONNECTED lặp/sai attempt/sau deadline, connect fail lúc ACCEPTED, socket disconnect trước JOINED, grace trước/sau timeout và stale timer.
- Test audience: host cancel/end khi user còn INVITED phải đóng popup; user bị loại nhận self participant-left; accept/decline ở một tab đóng popup tab khác; token không broadcast.
- **Cần hỗ trợ từ FE** (bổ sung REST group join/leave/sync; body/query attempt cho group; một message call:media-state và các listener BE → FE; hook roster/track nhiều người, host controls, Join again, Soft Permission Fallback và self-left/ended cleanup).
- Chạy typecheck/lint/unit, DB e2e và thử voice/video/reconnect trên LiveKit; kiểm Node/Bun. Clear timer end/shutdown, release lock đúng owner, không giữ DB lock qua mạng, không N+1 hoặc log token/PII.

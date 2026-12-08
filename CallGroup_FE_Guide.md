# Kế hoạch triển khai Group Call Frontend

## 1. Phạm vi và cơ sở thiết kế

Triển khai gọi thoại/video nhóm trong feature `src/features/call` của FE, tích hợp với backend hiện có. Tài liệu này là kế hoạch triển khai; các tên file mới bên dưới là đề xuất.

Luồng group sử dụng REST cho thao tác nghiệp vụ và Socket.IO cho thông báo, báo trạng thái media. LiveKit truyền audio/video. Không dùng webhook.

Backend hiện có host, chuyển host và End for everyone. Group dùng `GROUP_INIT → GROUP_ACTIVE → COMPLETED`; participant dùng `INVITED / ACCEPTED / JOINED / DECLINED / MISSED / RECONNECTING / LEFT`. FE lấy host, số người tham gia và quyết định kết thúc từ BE.

Giữ hành vi direct hiện tại. Những thành phần dùng chung như API, dispatcher, màn hình, lịch sử và card cần phân nhánh theo loại cuộc gọi.

Nguồn đối chiếu chính:

- FE: `features/call`, `features/messaging`, `features/conversation`, `features/shell`, `lib/socket.ts`, router và realtime constants.
- BE: `domain/call/controller.ts`, `dto/request.ts`, `dto/response.ts`, `group/service.ts`, `group/lifecycle.ts`, `group/mapper.ts`, `group/events.ts`; `domain/realtime/dto/response.ts`, `call.ts`, `rooms.ts`; mapper message CALL.
- [CallGroup_BE_Guide.md](./CallGroup_BE_Guide.md) và [WebRTC_FE_Dev_Guide.md](./WebRTC_FE_Dev_Guide.md) cung cấp bối cảnh; tên trường, payload và hành vi dưới đây theo mã nguồn BE đã triển khai.

## 2. Kết quả review FE và các phần cần thay đổi

Các đường dẫn trong bảng tính từ thư mục FE.

| Vị trí                                                                                  | Hiện trạng                                                                                                     | Việc cần triển khai                                                                                                           |
| --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `features/shell/components/ChatShell.tsx`                                               | `startCall` trả về ngay khi `selected.isGroup`                                                                 | Cho phép bắt đầu group; nếu đã biết một phiên còn mở thì mở phiên đó để Join/Resume, không tạo thêm                           |
| `features/messaging/components/conversation/ConversationHeader.tsx`                     | Ẩn hai nút gọi khi là group                                                                                    | Hiện gọi thoại/video khi còn quyền trong nhóm; pending và trạng thái tham gia phiên đang mở                                   |
| `features/call/types/call.types.ts`                                                     | Chỉ có status direct; Accept cố định `status: ACCEPTED`; chưa có roster/attempt/group events                   | Thêm kiểu group và union direct/group; phân biệt trạng thái cuộc gọi với trạng thái participant                               |
| `features/call/api/call.api.ts`                                                         | Accept không có body, token không có query attempt; chưa có join/leave/sync                                    | Thêm hợp đồng group, giữ chữ ký/hành vi direct tương thích                                                                    |
| `domain/realtime/constants.ts`                                                          | Thiếu `CALL_MEDIA_STATE` và các event participant/host/updated                                                 | Bổ sung đúng tên BE; giữ các event direct                                                                                     |
| `features/call/context/CallContext.tsx`                                                 | Một incoming modal; recovery dựa `/active`; reconnect chủ yếu invalidate cache                                 | Quản lý lời mời group theo callId, sync sau ready, đóng lời mời của chính mình khi accept/reject ở tab khác                   |
| `app/router.tsx`                                                                        | Route `/call/:conversationId` nằm ngoài `ApplicationLayout`, nơi mount `CallProvider`                          | Đảm bảo listener group và sync hoạt động cả ở popup route; không mount hai provider chồng nhau                                |
| `features/call/components/CallScreen/CallScreen.tsx`                                    | Người gọi chờ `call:accepted` mới kết nối; khôi phục khi status ACCEPTED; close/end/unload gọi cancel hoặc end | Dispatcher direct/group; group initiator vào LiveKit ngay; close cá nhân dùng leave; host có hành động riêng End for everyone |
| `features/call/hooks/useLiveKitCall.ts`                                                 | Một `remoteVideoTrack`, một `remoteAudioTrack`, speaking chung cho một peer                                    | Hook group quản lý nhiều participant/track; giữ hook direct để tránh thay đổi luồng 1–1                                       |
| `features/call/utils/callWindow.ts`                                                     | Popup riêng, query `ringing/active`; chưa phân biệt Start/Accept/Join/Resume                                   | Thêm intent group và callId; focus popup đang mở, không mở nhiều controller cho cùng attempt                                  |
| `features/call/components/CallScreen/CallWindowProvider.tsx`                            | Có PiP/preview; `CallScreen` bỏ setup API khi có previewCall                                                   | Luồng group thật dùng popup route hiện tại; không coi preview/PiP là tích hợp group đã hoàn tất                               |
| `features/call/components/IncomingCallModal.tsx`                                        | Chỉ hiển thị caller và media, chưa có pending                                                                  | Hiển thị tên nhóm + người gọi; Accept/Reject có pending, chống bấm lặp và xử lý hết hạn                                       |
| `features/call/components/CallCard.tsx`                                                 | Nút callback luôn Start một cuộc gọi mới                                                                       | Card group còn mở phải Join/Return to call; card đã kết thúc mới cho Start phiên mới                                          |
| `features/messaging/types/message.types.ts`                                             | `CallMessageDetails.calleeId: string`; thiếu trường group                                                      | Union call details, group calleeId null; thêm count/host/card ID; card không có đầy đủ snapshot                               |
| `features/call/hooks/useCallHistory.ts`, `utils/history.ts`, `components/CallsView.tsx` | Tìm peer qua caller/callee; `CallEntry.kind` đang có nghĩa voice/video                                         | Lịch sử group hiển thị conversation; thêm `callKind` riêng để không nhầm với media                                            |
| `CallContext.tsx`, `call.api.ts`, `CallScreen.tsx`                                      | Có REST + keepalive + postMessage fallback cho cancel/end; postMessage chưa kiểm origin/source                 | Group phải có cleanup riêng theo attempt, không tái dùng fallback end của direct                                              |

Kiểm tra hàm `verifyContracts(FE, BE)` trong `scripts/contract-parity.mjs` hiện thất bại tại `SUBSCRIBE_EVENTS`: FE thiếu `CALL_MEDIA_STATE: "call:media-state"`. Đây là kết quả kiểm tra hiện trạng, chưa phải kết quả triển khai FE.

### Những điểm phải theo code BE hiện tại

- Response direct hiện không có `kind`. Chỉ coi là group khi `kind === 'GROUP'`; parser direct phải chấp nhận response cũ thiếu kind. Không suy ra loại call từ `COMPLETED`.
- Group REST có cả `id` và `callId`; event dùng `callId`. Dùng một khóa callId thống nhất trong state FE.
- Group snapshot dùng trường **`roster`**, không phải `participants`.
- `call:ended` group có **`endReason`**; direct hiện có `reason`. Phân nhánh payload trước khi xử lý.
- `/active` chỉ trả group khi chính user đang ACCEPTED/JOINED/RECONNECTING. INVITED phải khôi phục qua `/sync.invitations`.
- BE hiện cho group join khi `joinEligibility = ALLOWED`, kể cả đã DECLINED/MISSED/LEFT nếu call còn mở và còn quyền. Không khóa vĩnh viễn nút Join vì đã từ chối.
- `joinEligibility` hiện chưa kiểm busy với phiên khác trong mapper; dù ALLOWED, REST join vẫn có thể trả `CALL_USER_BUSY`.
- Hết 45 giây, INVITED thành MISSED; nếu vẫn GROUP_INIT thì call kết thúc. Nếu đã GROUP_ACTIVE, các người còn lại tiếp tục. Code hiện chưa có kết thúc sớm ngay khi tất cả người nhận DECLINED; FE không tự bổ sung quy tắc này.
- Mất socket điều khiển đủ lâu có thể khiến BE loại user dù LiveKit vẫn truyền media. Tab chat còn online không thay thế socket điều khiển.
- Một API có thể báo lỗi sau khi DB đã commit vì cleanup Redis/LiveKit lỗi. FE phải sync để biết kết quả, không mặc định thao tác thất bại hoàn toàn.

## 3. Type, API và message cần tích hợp

### 3.1. Type và snapshot

Thêm các kiểu `GroupCallStatus`, `GroupParticipantState`, `GroupCallEndReason`, `GroupCallRosterMember`, `GroupCallSnapshot`, `GroupCallSummary`, `GroupJoinRequest`, `GroupLeaveRequest`, `CallSyncResponse`, `CallMediaStateAck` và group event payloads.

Snapshot là trạng thái hiện tại BE trả qua REST/ACK, dùng để dựng lại màn hình sau reconnect hoặc khi bỏ lỡ event. Không phải dữ liệu FE tự tính.

| Nhóm trường snapshot | Trường và cách dùng                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Nhận diện            | `kind: GROUP`, `id`, `callId`, `conversationId`, `calleeId: null`                                                        |
| Cuộc gọi             | `status`, `media`, `callerId`, `caller`, `startedAt`, `answeredAt`, `endedAt`, `endReason`, `durationSecs`               |
| Tổng hợp             | `joinedCount`, `hostUserId`, `placeholderMessageId`                                                                      |
| Danh sách            | `roster[]`: userId, username, fullName, avatarUrl, state, isHost, joinAttemptId, invitedAt, acceptedAt, joinedAt, leftAt |
| Riêng viewer         | `myState`, `myJoinAttemptId`, `joinEligibility`                                                                          |
| Đồng bộ thời gian    | `serverTime`, `ringExpiresAt?`, `reconnectExpiresAt?`                                                                    |

Ngày giờ trên wire là ISO string; schema BE dùng Date ở nội bộ không có nghĩa FE nhận Date object. Validate/parse tại biên transport. Có thể dùng Zod đã cài, không cần dependency mới.

`GroupCallSummary` trong `call:updated` không có roster hay quyền của viewer. `message.call` còn ít trường hơn summary; không cast hai loại này thành snapshot.

### 3.2. REST API

Dùng Axios `api` hiện có; interceptor đã unwrap envelope thành `res.data`. URL dưới đây tính sau API_BASE_URL, không thêm `/api` lần nữa nếu base đã có.

| Hành động           | Request                                                                       | Response và xử lý FE                                                                                             |
| ------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Start               | `POST /calls`, `{conversationId, media}`                                      | Group snapshot, có myJoinAttemptId, **không có token**; chuyển sang lấy token và connect ngay                    |
| Accept group        | `POST /calls/:id/accept`, `{joinAttemptId, previousJoinAttemptId}`            | Snapshot và `livekit` ở cùng cấp; myState thường ACCEPTED, call status vẫn GROUP_INIT hoặc GROUP_ACTIVE          |
| Join/Join again     | `POST /calls/:id/join`, cùng body Accept group                                | Snapshot + livekit; dùng cho tham gia phiên còn mở từ card/banner, hoặc quay lại sau LEFT/MISSED/DECLINED        |
| Token               | `GET /calls/:id/token?joinAttemptId=...`                                      | `{serverUrl,room,token}`; chỉ lấy cho attempt hợp lệ của chính mình                                              |
| Từ chối             | `POST /calls/:id/reject`, `{reason:'USER_DECLINED'}`                          | Snapshot; chỉ từ chối lời mời của mình, không kết thúc cả group                                                  |
| Rời cá nhân         | `POST /calls/:id/leave`, `{joinAttemptId,reason:'USER_LEAVE'}`                | Snapshot; áp dụng cả lúc ACCEPTED đang connect                                                                   |
| Đóng popup          | Best effort `POST /calls/:id/leave`, `{joinAttemptId,reason:'WINDOW_CLOSED'}` | Không chờ response trong unload; sau khi mở lại phải sync                                                        |
| Hủy lúc khởi tạo    | `POST /calls/:id/cancel`                                                      | Chỉ người tạo đồng thời còn là host khi GROUP_INIT; nhận COMPLETED nếu thành công                                |
| Kết thúc mọi người  | `POST /calls/:id/end`, body `{}`                                              | Chỉ host; BE quyết định endReason theo status. Không gửi GROUP endReason qua DTO reason của direct               |
| Snapshot            | `GET /calls/:id`                                                              | Snapshot theo quyền viewer                                                                                       |
| Phiên đang tham gia | `GET /calls/active`                                                           | `{call: DirectCallResponse \| GroupCallSnapshot \| null}`; không thay thế danh sách lời mời                      |
| Đồng bộ             | `GET /calls/sync?knownCallIds=id1,id2`                                        | `{activeCall,invitations,calls,unavailableCallIds,serverTime}`; knownCallIds tối đa 50, UUID, phân cách dấu phẩy |
| Lịch sử             | `GET /calls?conversationId=&cursor=&limit=`                                   | `{items,hasMore,nextCursor}`; items là union direct/group, phân trang chung                                      |
| Xóa lịch sử         | `DELETE /calls/:id/history` hoặc `DELETE /calls/history`                      | 204; chỉ ẩn lịch sử cá nhân, không xóa card trong chat                                                           |

Giữ direct `acceptCall(callId)` không body và `getCallToken(callId)` không query. Có thể thêm helper group rõ tên thay vì khiến tham số group bắt buộc cho mọi caller.

Quy tắc attempt:

1. Người tạo dùng myJoinAttemptId BE trả từ Start.
2. Accept/Join lần mới: FE tạo UUID, lấy previousJoinAttemptId từ snapshot; lần đầu là null.
3. Retry cùng thao tác phải giữ nguyên hai giá trị. Không tạo UUID mới mỗi lần retry.
4. Resume ACCEPTED/JOINED/RECONNECTING dùng attempt hiện tại và GET token nếu cần; không tự gọi Join bằng attempt mới.
5. Chỉ khi lượt cũ đã kết thúc và user chủ động Join again mới tạo UUID mới. CONFLICT phải sync trước.

Tách `livekit` khỏi response Accept/Join trước khi ghi snapshot vào Query/context; credentials chỉ nằm trong bộ nhớ của session media.

`/sync` không trả token. `calls` chỉ chứa các call đã đưa trong knownCallIds; merge thêm activeCall và invitations theo callId. unavailableCallIds phải loại dữ liệu đang hiển thị và ngừng media nếu là phiên của popup.

### 3.3. FE → BE: báo trạng thái media

Chỉ thêm một message:

```ts
type GroupMediaStateRequest = {
  callId: string;
  joinAttemptId: string;
  connectionState: "CONNECTED" | "RECONNECTING" | "DISCONNECTED";
};

// Ví dụ báo kết nối thành công; các trạng thái khác dùng cùng cấu trúc.
socket.emit(
  "call:media-state",
  {
    callId,
    joinAttemptId,
    connectionState: "CONNECTED",
  },
  acknowledgement,
);
```

Payload không có userId, isHost, kind hay quyền do FE tự khai. Schema BE là strict object.

ACK:

```ts
type CallMediaStateAck =
  | { ok: true; data: { call: GroupCallSnapshot } }
  | { ok: false; error: { code: string; message: string } };
```

| Sự kiện tại client                                    | Báo về BE                                                                             |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `room.connect()` thành công                           | CONNECTED ngay khi room đã connected, không đợi người dùng xử lý hộp quyền mic/camera |
| SDK đang reconnect                                    | RECONNECTING                                                                          |
| SDK phục hồi thành công                               | CONNECTED                                                                             |
| Connect thất bại hoặc SDK disconnect ngoài ý muốn     | DISCONNECTED nếu còn đúng attempt và chưa chủ động cleanup                            |
| User chủ động Leave/End, nhận call:ended hoặc bị loại | Gọi REST/cleanup tương ứng; không phát thêm DISCONNECTED để tạo transition mới        |

Chỉ socket của cửa sổ đang giữ Room được gửi. Tab chính và tab chat khác nhận dữ liệu, không báo media thay popup.

Đợi `ready` của BE, không chỉ `socket.connect`. Nếu mount sau khi ready đã phát, kiểm `isChatSocketReady()` để chạy tiếp. Không emit media-state vào hàng đợi Socket.IO khi offline; lưu trạng thái SDK mới nhất trong bộ nhớ, sau ready thì sync rồi mới báo trạng thái còn hợp lệ.

Đặt ACK timeout và retry có giới hạn trong constants FE. ACK timeout là chưa rõ kết quả: sync rồi đối chiếu trước khi gửi lại. Gửi tuần tự trạng thái theo attempt; gộp event SDK lặp, bỏ yêu cầu cũ khi trạng thái mới đã thay thế. CONNECTED từ `connect()` và event SDK không được tạo hai luồng connect/báo trạng thái độc lập.

### 3.4. BE → FE: đủ 13 message group

Tất cả có envelope `{kind:'GROUP',callId,conversationId}`. Trường ngày giờ trên wire là string.

Các participant message mang userId, joinedCount, hostUserId; attempt bắt buộc với accepted/joined/reconnecting/reconnected, nullable ở left, nullable/optional ở missed. Declined không có attempt trong DTO broadcast.

| Message                         | Payload bổ sung / cách xử lý                                                                                                                                                          |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `call:incoming`                 | caller, media, ringExpiresAt, placeholderMessageId; thêm lời mời, fetch thông tin conversation nếu thiếu, không tự connect                                                            |
| `call:participant-accepted`     | joinAttemptId; chuyển user sang đang kết nối, đóng modal ở các tab của chính user; không tăng count thủ công                                                                          |
| `call:participant-declined`     | userId; cập nhật trạng thái từ chối của một người, không đóng group                                                                                                                   |
| `call:participant-missed`       | attempt nếu có, reason RING_TIMEOUT/JOIN_TIMEOUT/JOIN_FAILED; đóng lời mời của user tương ứng, sync nếu liên quan lượt đang connect                                                   |
| `call:participant-joined`       | joinAttemptId, joinedAt; cập nhật roster qua snapshot; chờ track SDK để hiện media                                                                                                    |
| `call:participant-reconnecting` | joinAttemptId, reconnectExpiresAt; hiện badge kết nối lại; không tự quyết định LEFT khi đồng hồ UI hết                                                                                |
| `call:participant-reconnected`  | joinAttemptId; bỏ badge sau xác nhận, giữ lượt hiện tại                                                                                                                               |
| `call:participant-left`         | nullable joinAttemptId, reason USER_LEAVE/DISCONNECTED_TIMEOUT/MEMBERSHIP_REVOKED/JOIN_FAILED; bỏ tile tham gia của user; nếu là chính mình và đúng attempt thì cleanup media cá nhân |
| `call:host-transferred`         | previousHostId, hostUserId, joinedCount; cập nhật nhãn/quyền sau snapshot, không đổi callerId                                                                                         |
| `call:updated`                  | Summary đầy đủ, không có roster/myState; cập nhật card/summary và yêu cầu snapshot cho phiên đang theo dõi                                                                            |
| `call:ended`                    | status COMPLETED, endedAt, endReason, durationSecs, joinedCount 0, hostUserId null; kết thúc idempotent, dừng chuông, disconnect, đóng popup theo UI                                  |
| `call:history-updated`          | Invalidate lịch sử cuộc gọi; chấp nhận cả payload direct/private history cũ                                                                                                           |
| `call:timeline-updated`         | placeholderMessageId; cập nhật đúng card hiện có trong conversation                                                                                                                   |

Dispatcher phải phân nhánh group trước handler direct. Group không nhận quy tắc “một người rejected/missed là cả cuộc gọi kết thúc” của direct. BE cũng không phát `call:accepted` cho group; không chờ event đó để connect hoặc bắt đầu luồng group.

Các event có thể tới nhiều tab. Lời mời của user B chỉ đóng theo participant event khi userId là B; C accept không được đóng popup incoming của B. Bỏ event sai callId; với callback media/self-left có attempt phải kiểm attempt. Event thiếu attempt hoặc có nguy cơ cũ chỉ kích hoạt đọc lại, không ghi đè lượt mới.

SDK xử lý track; message BE xử lý vòng đời cuộc gọi. SDK participant disconnected không được tự gọi `/end`, tự bầu host hay trừ joinedCount. Chỉ một nơi phát toast/âm thanh nghiệp vụ; tránh phát hai lần vì SDK và BE cùng báo rời.

## 4. Cấu trúc FE và state cần triển khai

### 4.1. Các file và trách nhiệm

Đường dẫn tính từ FE. Không thêm một feature group-call tách khỏi call.

| File                                                                                                           | Việc cần làm                                                                                                  |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `features/call/types/call.types.ts`                                                                            | Union response, request group, snapshot/summary, event/ACK; type guard group                                  |
| `features/call/api/call.api.ts`                                                                                | Helper acceptGroupCall/joinGroupCall/leaveGroupCall/getGroupCallToken/syncCalls; keepalive leave đúng attempt |
| `features/call/constants.ts` (mới)                                                                             | ACK timeout, retry limit/delay, sync coalescing, giới hạn known IDs và key session metadata                   |
| `domain/realtime/constants.ts`                                                                                 | Bổ sung tên message/event                                                                                     |
| `features/call/context/CallContext.tsx`                                                                        | Dữ liệu lời mời, snapshot và thao tác mở/focus popup; tích hợp listener group, giữ direct                     |
| `features/call/hooks/useGroupCallRealtime.ts` (mới)                                                            | Đăng ký listener và ready/reconnect, đưa invalidation vào sync; không tự giữ LiveKit Room                     |
| `features/call/hooks/useGroupCallSync.ts` (mới)                                                                | Sync có gộp request, chống response cũ, merge snapshot và phục hồi lời mời                                    |
| `features/call/hooks/useGroupCallSession.ts` (mới)                                                             | Điều phối Start/Accept/Join/Resume, attempt, mutation pending và kết thúc lúc đang await                      |
| `features/call/hooks/useLiveKitGroupCall.ts` (mới)                                                             | Room group, map track, SDK connection state, attach/detach và báo media-state qua callback điều phối          |
| `features/call/utils/groupCallState.ts` (mới)                                                                  | Hàm thuần map snapshot ra phase/quyền; guard attempt/terminal; không nhân bản toàn bộ state BE                |
| `features/call/components/CallScreen/CallScreen.tsx`                                                           | Dispatcher direct/group theo dữ liệu được xác minh; giữ nhánh direct hiện tại                                 |
| `features/call/components/CallScreen/GroupCallScreen.tsx` (mới)                                                | Màn group, trạng thái chờ/kết nối/active/reconnect/result và roster                                           |
| `features/call/components/CallScreen/GroupParticipantTile.tsx` (mới)                                           | Tile voice/video, avatar, speaking, muted/camera off/reconnecting, host                                       |
| `features/call/components/CallScreen/GroupCallControls.tsx` (mới)                                              | Leave cá nhân, host End for everyone, cancel khi hợp lệ; pending và lỗi xác nhận                              |
| `features/call/utils/callWindow.ts`, `CallContext.tsx`, `app/router.tsx`                                       | Intent group, focus cửa sổ, provider ở cả popup route, cross-window cleanup đúng phiên                        |
| `features/messaging/components/conversation/ConversationHeader.tsx`, `features/shell/components/ChatShell.tsx` | Entry point group và banner phiên còn mở                                                                      |
| `IncomingCallModal.tsx`, `CallCard.tsx`, `useCallHistory.ts`, `utils/history.ts`, `CallsView.tsx`              | Lời mời group, Join/Return, lịch sử group và kết quả đúng nghĩa                                               |
| `features/messaging/types/message.types.ts`, mapper và cache messaging                                         | Parse group card, merge theo ID, giữ timeline/cursor                                                          |
| `infrastructure/query/keys.ts`, `locales/vi.json`, `locales/en.json`                                           | Query key theo user/call, text group và lỗi tương ứng                                                         |

Tận dụng React context, TanStack Query và LiveKit đang có. Không cần thêm thư viện hay một store toàn cục mới chỉ để sao chép roster.

### 4.2. Nguồn dữ liệu và phase

- **BE snapshot:** call status, roster/state, count, host, quyền join, timestamps.
- **LiveKit:** track audio/video, mute publication, speaking và trạng thái kết nối media.
- **State FE:** intent/pending/error, generation của thao tác, cửa sổ đang mở, trạng thái loa/thiết bị. Đây không phải nguồn quyết định cuộc gọi đã kết thúc.
- **Session metadata:** callId, conversationId, intent, attempt đang dùng và previousAttemptId cần retry. Không lưu token, Room hoặc track vào URL/localStorage/query cache.

Phase UI đề xuất: `loading / starting / connecting / waiting / active / reconnecting / leaving / ending / left / ended / error`. Pending action dùng union `none | start | accept | join | leave | end | reject`, tránh nhiều boolean mâu thuẫn.

| Dữ liệu xác nhận                                               | UI                                                                      |
| -------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Đang xin Start/Accept/Join hoặc chưa có snapshot               | Loading/pending; không hiển thị “đã tham gia”                           |
| myState ACCEPTED                                               | Đang kết nối, kể cả call của người khác đã GROUP_ACTIVE                 |
| myState JOINED và call GROUP_INIT                              | Đã vào phòng, đang chờ người khác                                       |
| myState JOINED và call GROUP_ACTIVE                            | Đang gọi                                                                |
| myState RECONNECTING hoặc SDK đang reconnect chưa xác nhận lại | Đang kết nối lại; không coi socket chat online là media đã phục hồi     |
| myState LEFT/MISSED/DECLINED khi call còn mở                   | Đã rời/bỏ lỡ/từ chối; Join again nếu đủ điều kiện                       |
| status COMPLETED                                               | Kết quả cuộc gọi, cleanup và không cho nối lại cùng callId              |
| unavailableCallIds có callId / mất quyền                       | Dừng media, bỏ Join; hiển thị không còn quyền hoặc phiên không khả dụng |

Thời lượng lấy từ answeredAt khi call đã GROUP_ACTIVE, bù chênh lệch giờ theo serverTime; kết thúc dùng durationSecs BE. Không bắt đầu đếm tại Accept hoặc lúc chỉ có initiator.

### 4.3. Tab chính và popup

Giữ popup route `/call/:conversationId` làm cửa sổ media thật của group.

1. Mở popup ngay trong user gesture trước await, tránh popup blocker. Nếu bị chặn thì giữ incoming modal và không gửi Accept/Start.
2. Thêm intent group `start | accept | join | resume` và callId khi đã biết. Query chỉ là ý định điều hướng, không quyết định quyền, status hoặc loại call cuối cùng.
3. Khi Start thành công, lưu callId vào URL bằng replaceState để F5 không tạo call mới.
4. Mount `CallProvider` ở tổ tiên dùng chung cả route call và ApplicationLayout; bỏ mount lặp trong layout. Chỉ ẩn incoming modal trên call route, không bỏ toàn bộ listener/sync.
5. Tab chính theo dõi lời mời/card/history. Popup giữ Room và gửi media-state; provider không được tự gửi CONNECTED vì thấy myState JOINED.
6. Trong cùng tab chính, giữ Window reference và focus cửa sổ đang mở thay vì mở lại. Nếu cửa sổ khác đang điều khiển cùng attempt, BE trả CONFLICT; tab mới hiển thị “cuộc gọi đang mở ở cửa sổ khác”, không lấy token rồi connect đè lên identity đó.
7. Nếu cần liên lạc giữa cửa sổ, dùng postMessage theo origin cụ thể, kiểm origin/source và payload callId/attempt/action. Không chấp nhận message bất kỳ để gọi /end. Đồng bộ server vẫn qua WebSocket và REST, không dựa vào postMessage để xác nhận trạng thái.
8. F5/refresh popup: sync, đối chiếu session metadata rồi Resume đúng attempt trong grace. Không dựa riêng việc bắt phím F5 vì refresh bằng toolbar/điều hướng không phát phím này.

BE chỉ bind controller khi nhận CONNECTED; FE phải ngăn bấm lặp/mở nhiều popup trước thời điểm đó. Trong một trình duyệt có thể dùng tên cửa sổ group ổn định theo user và conversation để tái sử dụng cửa sổ; metadata/focus là điều phối UI, không phải quyền sở hữu do FE tự áp đặt lên BE.

Đóng popup bằng X/unload khó phân biệt chắc chắn với refresh. Với group, giữ Resume qua grace làm cơ chế chuẩn; không tự động gửi leave ở mọi beforeunload/pagehide. Nút Leave/Close trong app gửi REST bình thường. Tab chính có thể gửi keepalive leave khi xác nhận Window.closed và biết đúng callId/attempt; kiểm lại snapshot nếu kết quả chưa rõ. Tab chính đóng chỉ dẫn tới Leave cá nhân nếu popup cũng đóng theo, không được gọi End for everyone.

## 5. Media nhiều người và giao diện

### 5.1. LiveKit Room và track

Hook group giữ một Room cho một callId/attempt. Dữ liệu remote theo `participant.identity = joinAttemptId`; tra roster để biết userId/tên/avatar. Không dùng identity như userId của direct.

- Quản lý participant bằng Map theo identity; track theo identity + publication/track SID. Một người tắt camera không được xóa audio hoặc track của người khác.
- Khi room connect xong, đọc cả remote participants và publications đã tồn tại, đồng thời nghe subscribe/unsubscribe, participant connected/disconnected, mute/unmute, local track và active speakers. Chỉ nghe TrackSubscribed có thể bỏ qua trạng thái đã có trước đó.
- Một audio element cho mỗi remote audio track; video element remote luôn muted để không phát tiếng lần hai. Local preview muted.
- Voice/video dùng chung roster; camera off hoặc không có quyền thì hiện avatar. Hiện speaking riêng từng người, không dùng một isPeerSpeaking chung cho cả nhóm.
- Nếu track đến trước roster, giữ theo identity, yêu cầu snapshot, không gán nhầm người. Nếu BE báo LEFT nhưng SDK chưa dọn track, bỏ tile/audio của identity đó; vẫn cho user xem trạng thái “đã rời” trong danh sách nếu cần.
- Với RECONNECTING có thể giữ tile và badge trong grace; track có thể tạm mất. Không bầu host hoặc kết thúc vì SDK giảm số remote.
- Khi một user Join again, bỏ map identity cũ của user; callback cũ không được xóa tile của attempt mới.
- Nút loa áp dụng lên tất cả remote audio. Autoplay bị chặn phải có nút “Bật âm thanh”; thử phát lại trong user gesture.
- Cleanup: tháo đúng listener, detach audio/video, dừng local capture, disconnect Room và clear map. Không để timeout/audio/track tồn tại sau unmount, logout hoặc đổi call.
- Không yêu cầu screen sharing/recording trong phạm vi này.

### 5.2. Quyền mic/camera

Giữ soft fallback của direct: lỗi quyền/thiết bị chỉ tắt mic/camera, vẫn cho nghe và tham gia room.

Hook direct hiện đợi enable mic/camera sau room.connect. Hook group phải báo CONNECTED ngay khi transport kết nối thành công; không chờ permission dialog làm participant bị JOIN_TIMEOUT 30 giây.

Mỗi bước async enable/publish phải kiểm generation/attempt còn hiện hành. Nếu người dùng đã Leave hoặc host đã End, đóng track vừa tạo và không publish tiếp.

### 5.3. Các thành phần UI

| Thành phần           | Hành vi                                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------- |
| Header conversation  | Nút voice/video group; tên/ảnh nhóm; banner phiên đang mở, số người theo BE                                     |
| Incoming modal       | “A đang gọi nhóm X”, media, thời hạn lời mời; Accept/Reject pending; không phát ringtone lại vì event trùng     |
| Màn chờ              | Initiator hoặc user đã vào room nhưng call còn GROUP_INIT; hiển thị người đang được mời/đang connect            |
| Lưới group           | Local tile và nhiều remote tile, responsive; tên, mic/camera, speaking, reconnect, host                         |
| Danh sách thành viên | Phân biệt INVITED/ACCEPTED/JOINED/RECONNECTING/DECLINED/MISSED/LEFT; số thành viên nhóm không phải joinedCount  |
| Controls             | Mic/camera/loa, Leave cá nhân; host có End for everyone riêng; Cancel chỉ khi đúng initiator/host và GROUP_INIT |
| Kết quả              | Lý do kết thúc và thời lượng BE; đóng một lần, không gửi /leave hoặc /end lần nữa vì SDK disconnect             |

Không dùng nhãn “cúp máy” duy nhất cho cả Leave và End for everyone. Header Back/Escape/nút Close trong màn group dùng Leave cá nhân; End for everyone chỉ xảy ra khi user chọn hành động đó.

## 6. Luồng triển khai và Sequence Diagram

Các diagram chỉ dành cho group call.

### 6.1. Bắt đầu và người tạo vào phòng

```mermaid
sequenceDiagram
    actor A as Người tạo
    participant FE as Popup group A
    participant BE as Backend
    participant LK as LiveKit
    actor B as FE thành viên khác
    A->>FE: Bấm gọi thoại/video nhóm
    FE->>BE: POST /calls (conversationId, media)
    BE-->>B: call:incoming
    BE-->>FE: Snapshot GROUP_INIT, myJoinAttemptId
    FE->>FE: Lưu callId/attempt, cập nhật URL
    FE->>BE: GET /calls/id/token?joinAttemptId=...
    BE-->>FE: serverUrl, room, token
    FE->>LK: room.connect
    LK-->>FE: Connected
    FE->>BE: call:media-state CONNECTED sau ready
    BE-->>FE: ACK snapshot JOINED
    BE-->>B: call:participant-joined, call:updated
    FE->>FE: Hiện đã vào phòng, chờ người khác
```

Người tạo không đợi ai Accept mới connect. Dispatch sang GroupCallScreen sau khi xác minh conversation/group snapshot; không để effect direct chạy trước trong thời gian conversation query đang tải.

Nếu Start timeout, giữ UI “chưa xác nhận”, gọi sync; tìm activeCall/invitations/call đã biết và không POST Start lặp mù. Backend mỗi group chỉ cho một phiên mở; CONFLICT phải tìm phiên hiện có bằng sync hoặc history có conversationId rồi GET snapshot.

### 6.2. Accept / Join / Join again

```mermaid
sequenceDiagram
    actor B as Người nhận
    participant FE as Popup group B
    participant BE as Backend
    participant LK as LiveKit
    actor G as FE người còn lại
    B->>FE: Accept lời mời hoặc Join phiên còn mở
    FE->>BE: GET snapshot hoặc dùng snapshot vừa sync
    BE-->>FE: myState, myJoinAttemptId, joinEligibility
    FE->>FE: Tạo attempt mới, giữ previousAttemptId
    FE->>BE: POST /accept hoặc /join với hai attempt ID
    BE-->>G: call:participant-accepted
    BE-->>FE: Snapshot ACCEPTED và livekit
    FE->>LK: room.connect
    LK-->>FE: Connected
    FE->>BE: call:media-state CONNECTED
    BE-->>FE: ACK snapshot hiện tại
    BE-->>G: call:participant-joined, call:updated
    Note over FE,G: BE chuyển GROUP_ACTIVE khi lần đầu đủ 2 JOINED
```

Trong popup, GET snapshot trước giúp phân biệt Accept mới với Resume sau F5. Nếu myState đã ACCEPTED/JOINED/RECONNECTING, không tạo attempt mới. Người dùng vẫn thấy “đang kết nối” cho tới BE xác nhận JOINED.

Nếu tất cả người khác decline/missed, FE tiếp tục theo snapshot/timer BE; không tự end và không suy rằng chỉ còn một tile thì phải kết thúc.

### 6.3. Leave cá nhân, chuyển host và End for everyone

```mermaid
sequenceDiagram
    actor U as User hoặc host
    participant FE as Popup
    participant BE as Backend
    participant LK as LiveKit
    actor G as FE còn lại
    alt Leave cá nhân
        U->>FE: Chọn Rời cuộc gọi
        FE->>FE: Đặt leaving, chặn callback media cũ
        FE->>BE: POST /leave (joinAttemptId)
        FE->>LK: Disconnect media cá nhân
        BE-->>FE: Snapshot kết quả
        alt Phiên vẫn tiếp tục
            BE-->>G: participant-left, host-transferred nếu cần, updated
        else BE quyết định kết thúc
            BE-->>G: call:ended
        end
    else Host chọn End for everyone
        U->>FE: Chọn Kết thúc với mọi người
        FE->>BE: POST /end
        BE-->>FE: Snapshot COMPLETED
        BE-->>G: call:ended
        BE->>LK: Delete room
        FE->>FE: Cleanup và hiển thị kết quả một lần
    end
```

Host rời cá nhân vẫn gọi /leave; BE tự chuyển host nếu phiên tiếp tục. FE lấy host mới từ event/snapshot, không chọn người theo thứ tự UI.

Khi Leave chủ động có thể dừng media ngay vì user đã chọn rời, nhưng giữ trạng thái “đang xác nhận đã rời” cho tới REST/sync xác nhận. End for everyone chỉ hiển thị hoàn tất khi có COMPLETED; timeout không đồng nghĩa cả nhóm đã kết thúc. 403 do host đã đổi thì sync và cập nhật controls.

### 6.4. Host End trong lúc người khác đang Join

```mermaid
sequenceDiagram
    actor H as Host A
    participant BE as Backend
    participant FE as Popup B
    participant LK as LiveKit
    FE->>BE: POST /accept với attempt B1
    BE-->>FE: ACCEPTED và livekit
    FE->>LK: room.connect đang chạy
    H->>BE: POST /end
    BE->>BE: Commit COMPLETED
    BE-->>FE: call:ended
    FE->>FE: Đặt terminal, tăng generation, chặn continuation
    FE->>LK: Disconnect, hủy/dọn room đang connect
    BE->>LK: Delete room
    LK-->>FE: Connect có thể resolve hoặc reject muộn
    FE->>FE: Kiểm terminal/generation, cleanup, không publish
    opt CONNECTED cũ đã được gửi trước đó
        FE->>BE: call:media-state CONNECTED đến muộn
        BE-->>FE: CALL_INVALID_STATE hoặc snapshot cần đối chiếu
        FE->>BE: GET sync nếu chưa biết kết quả
    end
```

Phải bảo vệ mọi continuation sau await: Accept, token, room.connect, enable mic/camera và ACK. Chỉ AbortController cho HTTP là chưa đủ vì thao tác BE có thể đã commit và room.connect có thể hoàn tất sau cleanup.

Nếu user đóng cửa sổ khi Start/Accept/Join chưa trả về, giữ ý định rời và attempt đã gửi. Khi nhận response hoặc reconcile thấy thao tác đã commit, gửi `/leave` cho đúng callId/attempt và dọn media; không dùng `/end` làm fallback cho người đang join. Nếu chưa có kết quả do mạng mất, dựa timer BE rồi sync khi quay lại.

Event ended có thể đến trước response Accept/Start. Dispatcher ghi terminal theo callId ngay; khi request trả về, đối chiếu trước khi connect. Trong pending Start chưa có callId, giữ event của conversation đang khởi tạo để đối chiếu với ID response, không làm mất quyết định kết thúc.

Nếu không nhận được ended, CONNECTED có thể bị BE từ chối. Không tiếp tục giữ media/UI active sau lỗi này; sync để xác nhận COMPLETED và dọn.

### 6.5. Mất Socket.IO và reconnect trong grace

```mermaid
sequenceDiagram
    participant FE as Popup giữ Room
    participant BE as Backend
    participant LK as LiveKit
    Note over FE,BE: Socket điều khiển bị mất; media có thể vẫn chạy
    BE->>BE: JOINED sang RECONNECTING, grace 15 giây
    FE->>FE: Hiện đang kết nối lại
    FE->>BE: Socket reconnect
    BE-->>FE: ready
    FE->>BE: GET /calls/sync?knownCallIds=C1
    BE-->>FE: Snapshot còn RECONNECTING và attempt hiện tại
    alt Room đang Connected và attempt còn hợp lệ
        FE->>BE: call:media-state CONNECTED
        BE-->>FE: ACK JOINED, participant-reconnected
    else SDK cũng đang reconnect
        FE->>LK: Đợi SDK phục hồi trong thời hạn
        LK-->>FE: Reconnected
        FE->>BE: call:media-state CONNECTED
        BE-->>FE: ACK snapshot
    end
```

Socket connected/ready một mình không chuyển UI sang JOINED. Sau ready, chỉ popup đang giữ Room báo lại CONNECTED; các tab còn lại chỉ cập nhật snapshot.

### 6.6. Reconnect quá hạn hoặc bỏ lỡ kết thúc

```mermaid
sequenceDiagram
    participant BE as Backend
    participant LK as LiveKit
    participant FE as Popup quay lại
    BE->>BE: Hết grace, LEFT và chuyển host hoặc end
    BE->>LK: Remove identity cũ hoặc Delete room
    FE->>BE: ready rồi GET /calls/sync?knownCallIds=C1
    BE-->>FE: LEFT, COMPLETED hoặc unavailableCallIds
    FE->>LK: Dừng Room/track cũ nếu vẫn còn
    alt Call còn mở và user được phép Join
        FE->>FE: Hiện Join again
        FE->>BE: POST /join với attempt mới khi user bấm
        BE-->>FE: Snapshot và livekit mới
    else Call đã kết thúc hoặc mất quyền
        FE->>FE: Bỏ Join, đóng màn gọi, cập nhật card/history
    end
```

F5 làm Room trong trang cũ mất; sau sync, nếu attempt còn hợp lệ và controller cũ đã disconnect thì lấy token mới và connect lại cùng attempt. Nếu CONFLICT vì controller cũ chưa được giải phóng, chờ/reconcile có giới hạn; không tạo attempt mới hoặc connect cùng identity để giành quyền.

## 7. Sync, mất kết nối và xử lý race

### 7.1. Khi nào gọi sync

Gọi `GET /calls/sync` khi:

- Đăng nhập/phục hồi session và socket ready; listener mount sau ready cũng phải chạy.
- Socket ready trở lại sau mất mạng, tab chuyển online, focus/visibility quay lại.
- Mở popup có callId, F5, hoặc user mở lại card của phiên đang theo dõi.
- REST/ACK timeout, CONFLICT, CALL_INVALID_STATE, hoặc thấy media/snapshot lệch nhau.
- Nhận group event ảnh hưởng roster, host hoặc quyền của chính mình mà chưa có snapshot mới.

Gộp trigger liên tiếp; không chạy một GET cho mỗi event trong cùng một transition. Không bật polling liên tục toàn bộ lịch sử hay toàn bộ conversation.

Mỗi phiên đăng nhập chỉ có một sync đang chạy trên một JS context; event tới trong lúc fetch đặt dirty flag để fetch lại sau. Giới hạn knownCallIds ở các call popup/lời mời/card đang hiển thị, dedup và tối đa 50; không đưa toàn bộ lịch sử vào query.

### 7.2. Không để response cũ khôi phục trạng thái đã kết thúc

Dùng generation/session generation và request sequence ở FE:

1. Mỗi thao tác gắn user/session, callId, joinAttemptId, Room instance và operation generation.
2. Sau mỗi await, kiểm lại các giá trị này trước khi cập nhật UI, kết nối hoặc publish.
3. Khi nhận call:ended: đặt terminal ngay và tăng operation generation. Snapshot/ACK/HTTP cũ không được chuyển cùng callId từ COMPLETED về mở.
4. Self-left đúng attempt chặn continuation của attempt đó; Join again tạo attempt/generation mới, không khóa vĩnh viễn callId.
5. REST mutation, snapshot fetch và ACK đi qua cùng hàm apply/reconcile, không cạnh tranh setState rời rạc.
6. Nếu mutation hoặc event tới trong lúc snapshot đang tải, đánh dấu dirty và bỏ kết quả đã bị thay thế theo request/generation; đọc lại sau đó.
7. Event thông thường không có version để chứng minh mới hơn snapshot. Dùng làm tín hiệu fetch; chỉ terminal/self-left đúng lượt cần ngừng media ngay.
8. Logout/đổi user: hủy request, listener và Room, clear metadata/cache theo session; bỏ mọi callback của session cũ.

Không dùng serverTime như số version tuyệt đối. Không ghi đè toàn bộ infinite cache bằng một bản backup cũ.

### 7.3. Ma trận xử lý lỗi và gián đoạn

| Tình huống                                                           | FE xử lý                                                                                                                                              |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Socket mất, SDK còn Connected                                        | Hiện reconnect; sau ready sync rồi báo CONNECTED nếu vẫn cùng attempt hợp lệ. Quá grace bị LEFT thì dừng media còn sót                                |
| SDK reconnect nhưng socket còn ready                                 | Báo RECONNECTING; khi SDK thật sự phục hồi báo CONNECTED. Không gia hạn deadline vì event lặp                                                         |
| Connect thất bại khi ACCEPTED                                        | Báo DISCONNECTED nếu còn đúng lượt, sync xem MISSED/LEFT/COMPLETED; không hiển thị JOINED hoặc tự tạo grace 15 giây                                   |
| Socket chưa ready sau room.connect                                   | Giữ trạng thái đang xác nhận tham gia; sau ready sync và báo trạng thái SDK hiện tại. Nếu BE đã hết deadline thì cleanup                              |
| REST Start mất response                                              | Sync trước; không tạo call mới chỉ vì chưa có response. Nếu vẫn không xác định được, hiện chưa xác nhận + nút kiểm tra lại                            |
| Accept/Join mất response                                             | Giữ attempt đã gửi, sync; nếu DB đã ACCEPTED thì lấy token cho đúng attempt. Chỉ retry cùng request khi còn hợp lệ                                    |
| media-state mất ACK                                                  | Không coi là chưa JOINED. Sync rồi đối chiếu; chỉ gửi lại trạng thái hiện tại, không replay cả chuỗi trạng thái cũ                                    |
| Leave/End trả 5xx hoặc timeout                                       | Có thể DB đã commit. Sync có giới hạn; phân biệt đã LEFT/COMPLETED với vẫn đang mở; lỗi infra không biến thành declined/busy                          |
| Host đổi ngay trước khi bấm End                                      | Nếu 403, sync; bỏ quyền End for everyone và không tự retry bằng Leave nếu user chưa chọn rời                                                          |
| Bị kick/rời nhóm/disband                                             | Nhận member-removed/conversation-disbanded và snapshot/event tương ứng; nếu là chính mình/mất quyền thì dừng media, bỏ Join. Không chỉ dựa call:ended |
| Self-left của attempt cũ tới sau Join again                          | Bỏ ảnh hưởng trực tiếp lên Room mới; sync nếu cần. Không đóng phiên mới bằng userId đơn thuần                                                         |
| Lời mời hết hạn hoặc accept ở tab khác                               | Đóng đúng lời mời, dừng đúng ringtone; user khác accept không được đóng lời mời của mình                                                              |
| Đóng tab không gửi được leave                                        | Dựa socket disconnect và timer BE; lần quay lại sync. Không cam kết unload/keepalive luôn gửi thành công                                              |
| SDK disconnected sau cleanup chủ động                                | Không gửi thêm DISCONNECTED, không phát thêm âm kết thúc hoặc REST termination                                                                        |
| API trả NOT_PARTICIPANT/CALL_UNAUTHORIZED_PARTICIPANT/CALL_NOT_FOUND | Reconcile quyền/phiên, dừng media khi quyền đã mất; không tự hiểu mọi CALL_NOT_FOUND là thành công của thao tác Join                                  |
| API trả CALL_USER_BUSY                                               | Thông báo đang có cuộc gọi khác, sync activeCall; không đánh dấu lời mời là declined tự động                                                          |
| API/ACK trả UNAUTHORIZED                                             | Theo lifecycle session hiện có; không tự reconnect room bằng token cũ khi session mất hiệu lực                                                        |

Đề xuất constants FE: ACK timeout 3 giây, tự gửi lại tối đa một lần sau sync; mỗi đợt reconcile tối đa hai lượt đọc, không lặp vô hạn. Thời hạn request sync cần phù hợp grace 15 giây thay vì giữ mặc định Axios 15 giây rồi mới bắt đầu xử lý. Giá trị cuối cùng tập trung trong constants và kiểm bằng test, không rải số trong component.

Nếu hết số lần đọc mà hạ tầng vẫn lỗi: hiện “Chưa xác nhận trạng thái cuộc gọi” và nút thử lại; không báo thành công giả. Khi user đã chủ động Leave thì giữ media tắt trong thời gian này. Không thực hiện Join/Start mới để “sửa” một thao tác chưa rõ kết quả.

Countdown chỉ là hiển thị. Hết ring/reconnect countdown thì yêu cầu snapshot; BE quyết định transition. Thời hạn group hiện tại: ring/init 45 giây, join 30 giây, reconnect grace 15 giây, max duration 5 giờ.

## 8. Card trong chat và lịch sử cuộc gọi

### 8.1. Group call card

Backend tạo một message CALL ngay lúc Start và cập nhật cùng placeholderMessageId. FE không tự append card khi mỗi người Join/Leave hoặc khi ended.

`message.call` group có các trường chung của call, thêm `kind: GROUP`, `joinedCount`, `hostUserId`, `placeholderMessageId`; không có roster, myState, myJoinAttemptId hay joinEligibility. Cần snapshot khi thực hiện hành động.

| Trạng thái card group                                     | Hành động                                                                                      |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| GROUP_INIT/GROUP_ACTIVE, user chưa tham gia               | Join: GET snapshot, kiểm quyền rồi mở popup intent join                                        |
| User đang tham gia và popup còn mở                        | Return to call: focus popup, không gọi Join lại                                                |
| Call COMPLETED                                            | Hiện kết quả, bỏ Join; có thể có nút Gọi lại để Start một phiên mới sau khi kiểm phiên đang mở |
| Không còn quyền hoặc không nằm trong roster mời của phiên | Không Join; hiển thị trạng thái phù hợp, không lấy conversation membership thay quyền call     |

`call:updated` có thể cập nhật các trường summary trên card đã tải; `call:timeline-updated` là tín hiệu đối chiếu card theo placeholderMessageId. Dùng một hàm merge theo message ID, giữ reactions, createdAt và dữ liệu message khác.

Khi card chưa nằm trong cache, dùng cơ chế timeline sync hiện có hoặc `getMessageWindow(conversationId, placeholderMessageId)` đã có trong message API để lấy message được phép rồi merge; không tạo message giả từ summary vì thiếu trường và quyền visibility.

Gộp updated + timeline-updated của cùng transition. Không invalidate toàn bộ messagesRoot hoặc tải lại mọi trang/URL media cho mỗi participant event. Khi cần refetch, giới hạn conversation/card liên quan và giữ vị trí scroll. Giữ hành vi preview/unread hiện tại của message CALL; không tự tăng unread hoặc đẩy inbox lên đầu vì một cập nhật count.

### 8.2. Call history

Thêm nhánh map group; direct vẫn xác định caller/callee như hiện tại.

- Dùng `callKind: 'DIRECT' | 'GROUP'` trong view model; `CallEntry.kind` hiện là voice/video, không gán GROUP vào trường này.
- Group dùng conversationId làm khóa gom lịch sử, hiển thị tên/ảnh nhóm từ conversation cache/query. Direct vẫn dùng peerId. Khóa nhóm nên có loại để không gom nhầm group và user.
- Response group history hiện chưa có conversation title/avatar. Tận dụng danh sách conversation đã tải, lấy metadata nhóm cần thiết có gộp/dedup; không query một lần cho từng item lịch sử. Khi không còn quyền, dùng nhãn nhóm dự phòng; không mượn caller làm tên nhóm.
- callerId chỉ người khởi tạo, không thay bằng host hiện tại. Có thể dùng để phân biệt mình bắt đầu hay được mời; “người nhận” group là roster, không có một callee.
- answeredAt là thời điểm cả phiên có đủ hai người, **không chứng minh viewer đã tham gia**. Nhãn kết quả cá nhân phải xem myState/roster của viewer và joinedAt; người DECLINED/MISSED không được hiện “đã nghe máy” chỉ vì A/B đã gọi thành công.
- COMPLETED không luôn thành công. Dùng endReason: NO_ANSWER_TIMEOUT, CANCELLED_BEFORE_ACTIVE, SYSTEM_FAILURE, GROUP_DISBANDED, INSUFFICIENT_PARTICIPANTS, HOST_ENDED, MAX_DURATION.
- durationSecs là thời lượng chung của phiên, không tự đặt tên là thời gian tham gia cá nhân. Thời gian tham gia cá nhân nhiều lượt chưa được BE cung cấp.
- User đã mất membership vẫn có thể thấy lịch sử cá nhân; BE có thể trả roster rỗng và joinEligibility NOT_MEMBER. Không coi roster rỗng là cho phép Join.
- Giữ một cursor/phân trang cho danh sách union, dedup theo callId. History-updated invalidate đúng query lịch sử; hide/clear vẫn chỉ tác động lịch sử cá nhân, không xóa card chat.

## 9. Thứ tự triển khai

| Bước                        | Công việc                                                                                | Điều kiện hoàn tất                                                                    |
| --------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1. Contract                 | Types/guards/parser, API group, constants realtime, fixtures theo BE                     | Phân biệt direct thiếu kind và group; parse REST/ACK/event đúng; contract parity qua  |
| 2. Snapshot và realtime     | Provider chung cả popup route, listener 13 message, sync/generation, lời mời theo callId | Bỏ lỡ incoming/ended rồi reconnect vẫn phục hồi đúng; không có listener trùng         |
| 3. Popup và session         | Intent Start/Accept/Join/Resume, attempt, pending, timeout reconcile                     | Không duplicate Start/Join khi bấm lặp/F5; tab chat không nhận quyền điều khiển media |
| 4. Media group              | Hook multi-participant, map identity/track, báo media-state, soft fallback               | Ít nhất ba client nghe/nhìn đúng từng người; BE xác nhận JOINED và count              |
| 5. Controls và lifecycle    | Leave, Cancel, End for everyone, host transfer, self-left, cleanup                       | Leave không gọi end; host đổi cập nhật controls; end lúc connect không hồi sinh media |
| 6. Entry point/card/history | Nút group, incoming UI, banner Join, card một ID, history group, i18n                    | Join phiên đang mở đúng callId; lịch sử có đúng tên nhóm và kết quả viewer            |
| 7. Kiểm thử tích hợp        | Race, reconnect/F5, nhiều tab, thiết bị, direct regression                               | Qua ma trận dưới đây và các lệnh kiểm tra FE                                          |

Mỗi mutation có pending nhìn thấy được, chặn thao tác xung đột, lỗi rõ ràng và trạng thái chưa xác nhận khi timeout, theo `FE/CONTRIBUTING.md`.

## 10. Kiểm thử và tiêu chí nghiệm thu

### 10.1. Unit và component/integration test

Dùng Vitest, Testing Library hiện có; mock HTTP/Socket.IO/LiveKit ở biên I/O, phát event có kiểm soát. Các hàm state/merge dùng dữ liệu thật. Test tương ứng file/hook, không cần LiveKit thật cho unit.

| Nhóm              | Case bắt buộc                                                                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Contract/API      | Start không token; Accept group có đủ hai attempt ID; token query; leave đúng reason; sync comma-separated/max 50; direct Accept không body; direct payload thiếu kind vẫn đúng |
| Event             | Đủ 13 message group; ended endReason khác direct reason; participant-declined của C không đóng lời mời B; self accept/reject/missed đóng modal đúng call                        |
| Media             | Ba remote identities; unsubscribe A không mất B; một user nhiều publication; track trước roster; local preview muted; audio không phát hai lần; camera denied vẫn JOINED        |
| Room lifecycle    | Báo CONNECTED trước khi permission prompt hoàn tất; connect fail báo DISCONNECTED; cleanup không gửi báo mất mạng; track/Room resolve muộn bị dọn                               |
| Attempt           | Retry cùng UUID; previousAttemptId null/lượt cũ; Join again đổi UUID; CONFLICT sync; callback/self-left/ACK cũ không phá lượt mới                                               |
| Race kết thúc     | Host End trước Accept response, trước token response, trong room.connect, trong publish và trước CONNECTED ACK; COMPLETED không bị response cũ mở lại                           |
| Host/Leave        | Host Leave còn đủ người, host transfer, người thường End bị 403, host đổi giữa click và response, initiator Leave lúc GROUP_INIT                                                |
| Reconnect         | Socket mất nhưng media còn, SDK mất nhưng socket còn, ready trước/sau mount, F5 trong grace, quá grace LEFT/COMPLETED, unavailableCallIds, ACK mất                              |
| Mutation timeout  | BE đã commit nhưng REST lỗi; sync xác nhận thành công; sync không được thì hiện chưa xác nhận và dừng retry có giới hạn                                                         |
| Popup/session     | Popup bị chặn không gọi API; focus thay mở lại; tab khác không gửi media-state; postMessage sai origin/source bị bỏ; logout/đổi user dọn tài nguyên                             |
| Snapshot/cache    | Event đến giữa fetch, fetch cũ sau mutation, ended trước response, dirty fetch gộp; không ghi đè reaction/message mới hoặc tạo hai card                                         |
| History/card      | Group calleeId null; người bị MISSED dù phiên có answeredAt; COMPLETED chưa active; roster rỗng vì mất quyền; Join/Return/Start mới đúng hành động                              |
| Direct regression | Start/Accept/Reject/Cancel/End, popup, media, card và history 1–1 giữ hành vi cũ                                                                                                |

### 10.2. Thử thực tế với BE và LiveKit

- A Start, B Accept, C Join; A vào room ngay, đủ hai JOINED thì GROUP_ACTIVE. Đối chiếu roster, joinedCount, host và media trên các client.
- B/C cùng nói, bật/tắt mic/camera, một người rời; các audio/video khác vẫn hoạt động.
- B đang room.connect thì A End for everyone. B không được ở lại màn active hoặc publish sau khi đã nhận ended.
- Host Leave khi còn đủ người; host mới có quyền End, host cũ Join again không tự lấy lại quyền.
- A mất socket trong khi media vẫn chạy, sau đó quay lại trước và sau 15 giây; kiểm sync và cleanup đúng deadline BE.
- Mất riêng kết nối LiveKit; F5 bằng phím và nút refresh trình duyệt; đóng popup bằng X; đóng tab chính khi popup đang mở.
- Hai tab cùng user Accept/Join, lời mời đến nhiều tab, stale event của attempt trước.
- Tất cả người nhận từ chối hoặc không phản hồi: UI theo timeout BE, không tự kết thúc sớm.
- Kick user/disband trong lúc JOINED và ACCEPTED; người mất quyền dừng media dù bỏ lỡ call event.
- Mạng chậm, API mất response, ACK timeout, permission denied, không có thiết bị và autoplay bị chặn.

### 10.3. Kiểm tra khi triển khai FE

Chạy từ thư mục FE theo scripts hiện có:

```sh
bun run test
bun run lint
bun run fmt:check
bun run build
bun run contract:parity -- ../BE
bun run test:contract-parser
```

Script contract parity phải thực sự chạy `verifyContracts`; nếu entrypoint không hoạt động trên Windows thì gọi trực tiếp hàm export trong Node ESM hoặc sửa cách nhận diện entrypoint trong bước triển khai. Việc tiến trình thoát 0 mà không chạy kiểm tra không phải bằng chứng parity.

Khi hoàn tất triển khai, ghi kết quả lệnh thực tế và các case LiveKit đã thử. Trong bước lập kế hoạch này chỉ review mã nguồn, chạy kiểm tra contract hiện trạng và kiểm định dạng tài liệu; chưa triển khai hay chạy bộ nghiệm thu cho tính năng group trên FE.

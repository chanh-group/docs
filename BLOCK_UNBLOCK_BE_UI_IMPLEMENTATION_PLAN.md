# Kế hoạch Block/Unblock — BE là nguồn sự thật, UI đồng bộ quyền liên hệ

> Trạng thái: **Đã triển khai, kiểm chứng local, chia commit/push và tạo PR BE #99/UI #77**; chưa deploy. Kết quả thực tế tách riêng tại [báo cáo triển khai](BLOCK_UNBLOCK_IMPLEMENTATION_REPORT.md).
>
> Ngày: 11/12/2026 — Asia/Bangkok.
>
> Nhánh đã tạo ở **cả UI và BE**: `fix/block-unblock-management`.
>
> **Base bắt buộc: `main` mới nhất của từng repo tại thời điểm bắt đầu triển khai.** Cả hai nhánh được tạo từ main; trước khi code phải cập nhật lại theo mục 1. Không dùng nhánh PR #76/#98 làm base.

## 1. Baseline và nguyên tắc làm việc

| Repo | Nhánh chuẩn bị triển khai | SHA main đã xác minh tại lượt chốt kế hoạch |
| --- | --- | --- |
| `lemon-backend` | `fix/block-unblock-management` | `8775a281a97a5303a12c4ca1e24f86183d8d01f1` |
| `lemon-ui` | `fix/block-unblock-management` | `3cda8375d781a86894af3078e48c0497a5d81594` |
| `docs` | File kế hoạch đang ở working tree `main` | `2a9df3bc2f9dc7502dd93eb3193701f26bfcdc9a` |

Quy tắc duy trì trong các lượt sau:

1. Luôn fetch và pull main mới nhất trước khi tạo nhánh mới.
2. Nhánh triển khai BE/UI phải cùng tên. Không dùng lại nhánh avatar/CallCard cho tính năng này.
3. Khi bắt đầu triển khai, kiểm tra working tree sạch, fetch/prune, chuyển về main của từng repo và pull bằng fast-forward; sau đó cập nhật nhánh `fix/block-unblock-management` đã chuẩn bị từ main đó. Không reset/xóa commit hoặc thay đổi local của người dùng. Ghi SHA main thực tế của cả hai repo vào báo cáo trước khi code; các SHA trong bảng là mốc đã khảo sát, không khóa base ở phiên bản cũ.
4. Không đưa những thay đổi chưa merge từ nhánh khác vào chỉ để tiện triển khai.
5. Tại lượt chốt, UI PR #76 và BE PR #98 vẫn mở, chưa nằm trên main. Theo dõi lại trạng thái khi triển khai; chỉ nhận các thay đổi này qua main nếu đã merge, không tạo stacked branch, merge hoặc cherry-pick trực tiếp các nhánh PR đó. Tái sử dụng avatar, CallCard và repository theo API thực sự có trên main lúc code; tính năng Block/Unblock không yêu cầu nhập các thay đổi chưa merge để chạy được.
6. SQL nằm trong repository/PG helper; controller xử lý auth/validation/rate limit, service điều phối nghiệp vụ. Tuân thủ [AGENTS.md của BE](../lemon-backend/AGENTS.md).

## 2. Mục tiêu và các quy tắc đã thống nhất

### 2.1. BE là nguồn sự thật

- BE sở hữu lệnh chặn, trạng thái quan hệ và quyền thực hiện thao tác Direct.
- UI hiển thị trạng thái/quyền được BE trả về; không suy ra từ Contacts, menu, toast, localStorage hoặc việc một API trước đó thành công.
- Mọi API ghi dữ liệu và cấp quyền media phải kiểm tra lại ở BE. Button bị disabled không thay thế kiểm tra quyền.
- Group có nhánh phân quyền riêng: **không kiểm tra BLOCK giữa các thành viên**.

### 2.2. Ma trận nghiệp vụ chính

| Tình huống | Kết quả cần đạt |
| --- | --- |
| A chặn B | Cả A và B không được nhắn tin/gọi Direct với nhau |
| A và B cùng chặn nhau | Hai lệnh chặn tồn tại độc lập |
| A bỏ chặn B, B vẫn chặn A | Chỉ gỡ A → B; Direct vẫn không khả dụng |
| Không còn chiều chặn nào | Trạng thái tiếp theo do BE xác định từ quan hệ hiện tại |
| Bỏ chặn | Không tự khôi phục bạn bè hoặc lời mời; cần kết bạn lại để liên hệ Direct |
| Tin nhắn trong nhóm chung | Tiếp tục theo quyền thành viên; không kiểm tra block cá nhân |
| Group Call trong nhóm chung | Vẫn start/join/resume/media theo quyền group; không kiểm tra block cá nhân |
| Lịch sử Message/Calls đã có | Không xóa, không đổi người gửi, không reset trạng thái ẩn cá nhân |
| Unblock người khác đã chặn mình | Không được gỡ lệnh chặn của người kia |

Các thao tác quản trị nhóm, membership, visibility boundary và yêu cầu kết bạn hiện có để mời/thêm người vẫn giữ nguyên. “Nhóm không kiểm tra BLOCK” không có nghĩa bỏ kiểm tra quyền quản trị hoặc cho mời mọi tài khoản tùy ý.

### 2.3. Các lựa chọn UX đã chốt

- Nơi quản lý chính: **Settings → Quyền riêng tư → Người đã chặn**.
- Info Direct có thao tác Bỏ chặn nếu chính người xem đang giữ lệnh chặn.
- New Chat giữ Contacts/Groups; không thêm section Blocked trong đợt này.
- Mở Direct đã bị chặn vẫn đọc được metadata/lịch sử hợp lệ theo membership/history boundary. Cho phép đánh dấu đã đọc cho chính mình; khi không còn quyền liên hệ Direct thì không phát read receipt hoặc typing tới đối phương.
- Direct bị chặn không cho gửi mới, edit hoặc reaction. Thu hồi tin của chính mình và xóa/ẩn cá nhân tiếp tục theo các ràng buộc tác giả, membership, visibility và loại tin hiện có; không thêm một thời hạn thu hồi mới trong đợt này.
- Khi Block trong lúc Direct Call đang đổ chuông/đã kết nối, BE kết thúc đúng cuộc gọi Direct của cặp và lưu cleanup bền vững. Trạng thái kết thúc chốt tại mục 7.2; điều kiện kỹ thuật/token cũ và bằng chứng nghiệm thu tại mục 7.4.

## 3. Khảo sát hiện trạng

### 3.1. Dữ liệu chặn đang nằm chung với friendship

Nguồn:

- [friend/schema.ts](../lemon-backend/src/domain/friend/schema.ts).
- [friend/pg.ts](../lemon-backend/src/domain/friend/pg.ts).
- [friend/service.ts](../lemon-backend/src/domain/friend/service.ts).
- [friend/controller.ts](../lemon-backend/src/domain/friend/controller.ts).

Một cặp người dùng hiện chỉ có một row `friendships` theo cặp canonical `userLow/userHigh`. Trạng thái gồm `PENDING`, `ACCEPTED`, `BLOCKED`.

`blockPair` upsert cùng row và ghi đè `requesterId = người chặn`, `addresseeId = người bị chặn`. Vì vậy A → B rồi B → A sẽ mất thông tin lệnh chặn đầu tiên. Không thể bổ sung Unblock đúng cho hai chiều độc lập chỉ bằng cách xóa row hiện tại.

BE mới có `POST /friends/:friendId/block`; chưa có danh sách đã chặn, Unblock hoặc DTO trạng thái quan hệ phục vụ UI.

### 3.2. Quyền Message đang gắn cả đọc và ghi vào friendship

- [FriendService.assertCanChat](../lemon-backend/src/domain/friend/service.ts) từ chối `BLOCKED`, sau đó yêu cầu `ACCEPTED`.
- [message/service.ts](../lemon-backend/src/domain/message/service.ts) dùng helper Direct chung cho gửi, đọc timeline/changes/window và một số mutation.
- [message/pg.ts](../lemon-backend/src/domain/message/pg.ts) kiểm tra lại friendship trong transaction, có `FOR SHARE` ở các đường ghi liên quan.
- [conversation/service.ts](../lemon-backend/src/domain/conversation/service.ts) gọi `assertCanChat` cả trong `getById` của Direct.

Vì thế chỉ thêm button Unblock trong Info sẽ chưa đủ: BE có thể từ chối tải chính màn Info đó. Cần tách quyền đọc lịch sử theo membership khỏi quyền liên hệ Direct, không xóa bỏ toàn bộ guard bằng một sửa đổi chung.

### 3.3. Direct Call còn thiếu kiểm tra tương ứng

Nguồn: [call/service.ts](../lemon-backend/src/domain/call/service.ts), [call/pg.ts](../lemon-backend/src/domain/call/pg.ts).

- Start lấy hội thoại bằng repository, kiểm tra Direct/participant/busy rồi tạo call.
- Accept và cấp token kiểm tra participant/trạng thái call.
- Chưa thấy gate quan hệ chặn tương ứng với Message ở những đường này.

Trong khi đó UI Block đang mô tả người bị chặn không thể nhắn tin hoặc gọi điện. Đợt sửa phải làm đúng cam kết này ở BE, kể cả gọi API trực tiếp.

### 3.4. UI chỉ có thao tác Block

Nguồn:

- [friend.api.ts](../lemon-ui/src/features/friend/api/friend.api.ts), [useFriends.ts](../lemon-ui/src/features/friend/hooks/useFriends.ts).
- [FriendRowMenu](../lemon-ui/src/features/friend/components/FriendRowMenu.tsx), [RequestRow](../lemon-ui/src/features/friend/components/RequestRow.tsx).
- [ConversationInfoPanel](../lemon-ui/src/features/messaging/components/conversation/ConversationInfoPanel.tsx).
- [SettingsView](../lemon-ui/src/features/settings/components/SettingsView.tsx).

Chưa có API client/hook/list Unblock hoặc mục Privacy trong Settings. Block từ Info hiện điều hướng ra Messages. Hook invalidate friends/requests/conversations nhưng chưa có hợp đồng trạng thái quan hệ và đồng bộ đầy đủ các thiết bị.

Tài liệu [LEMON_CHAT.md](./LEMON_CHAT.md) từng đề cập Unblock về người lạ, nhưng đường dẫn và một số mô tả trong phần bạn bè đã cũ; phải cập nhật theo hợp đồng thực thi mới, không sao chép nguyên API cũ vào code.

## 4. Mô hình dữ liệu và migration

### 4.1. Lệnh chặn có hướng

Thêm bảng `user_blocks`, đặt schema cùng domain friend:

| Trường | Yêu cầu |
| --- | --- |
| `id` | UUID theo helper hiện có, dùng nhận diện một lần chặn cụ thể |
| `blockerId` | FK người tạo lệnh chặn |
| `blockedId` | FK người bị chặn |
| `createdAt` | Thời điểm tạo lệnh; giữ ổn định khi POST Block bị lặp |

Ràng buộc/index:

- Unique `(blockerId, blockedId)`; check không tự chặn chính mình.
- FK/cascade khi xóa vật lý tài khoản; xử lý tài khoản soft-delete theo quy tắc danh sách hiện có.
- Với target soft-delete còn own block, list dùng nhãn tài khoản không còn khả dụng và vẫn cho actor gỡ lệnh của mình; không làm lộ lại profile đã bị ẩn/xóa. DTO item giữ `blockedUserId`, `blockId`, `blockedAt`, có `user: null` khi profile không còn được phép trả. Unblock không bắt buộc target còn active; vẫn kiểm tra actor, ownership và expected block ID.
- Index phục vụ danh sách của blocker theo `(blockerId, createdAt DESC, id DESC)`.
- Kiểm tra hai chiều bằng hai khóa có hướng hoặc batch query phù hợp, không N+1.
- Không dùng `userLow/userHigh` làm unique duy nhất cho bảng chặn; hai hướng cần hai row.
- Không lưu thêm các boolean quyền độc lập trong DB. Quyền là kết quả suy ra tại BE từ block + friendship + trạng thái tài khoản.

### 4.2. Backfill dữ liệu cũ

1. Sinh migration bằng Drizzle từ schema mới theo hướng dẫn repository; không tự đặt số migration hoặc sửa migration đã phát hành.
2. Với mỗi row `friendships.status = BLOCKED`, backfill một lệnh `requesterId → addresseeId`; `createdAt` của lệnh chặn lấy `COALESCE(respondedAt, updatedAt, createdAt)` từ row cũ, không dùng thời điểm kết bạn thay cho thời điểm chặn khi có dữ liệu tốt hơn. Ghi nhận số lượng và dữ liệu thiếu/bất thường.
3. Insert idempotent theo unique direction; chạy lại không tạo trùng hoặc ghi đè lệnh mới.
4. Sau khi đối chiếu, xóa row friendship cũ đang `BLOCKED` trong bước chuyển đổi được kiểm soát; không chuyển thành `ACCEPTED`.
5. Giữ enum `BLOCKED` trong DB ở đợt đầu để tránh rebuild enum không cần thiết. Runtime mới không ghi trạng thái này nữa; legacy guard vẫn fail closed nếu phát hiện row chưa được chuyển đổi.
6. Không suy đoán lệnh chặn trước đã bị upsert ghi đè. Dữ liệu cũ chỉ có thể khôi phục hướng đang còn được lưu.
7. Kiểm tra không mất Message, Call, membership và trạng thái hide/revoke.

Backfill SQL phải là artifact được review, nằm đúng repository/migration/script của repo. Schema thay đổi được sinh bằng công cụ; phần chuyển dữ liệu thực hiện theo custom migration/backfill workflow được dự án hỗ trợ tại thời điểm code, không sửa file SQL lịch sử.

### 4.3. Triển khai dữ liệu an toàn

Không chạy đồng thời old backend còn ghi `friendships.BLOCKED` và new backend chỉ đọc `user_blocks` mà thiếu cầu nối dữ liệu.

Chốt dùng cửa sổ triển khai có kiểm soát: chặn ingress, dừng và drain toàn bộ instance BE/socket/worker cũ, xử lý cuộc gọi đang mở theo runbook, rồi migrate/backfill/đối chiếu trên một phiên bản ghi duy nhất. Khởi động BE và worker mới đồng nhất, kiểm chứng quyền/cleanup rồi mở lại. Chỉ khóa endpoint friendship là không đủ: code Call/token cũ cũng không được tiếp tục phục vụ trong thời gian chuyển đổi.

Rolling deploy/dual-read/dual-write không thuộc phương án hiện tại. Không chạy old BE trở lại sau khi đã chuyển dữ liệu nếu chưa có bản tương thích bảng mới; xem rollback ở mục 13.

## 5. Quyền và trạng thái do BE trả về

### 5.1. Trạng thái quan hệ theo người xem

Chốt enum wire dùng chung, khai báo ở BE và được kiểm tra parity trên UI:

| State | Ý nghĩa theo người đang đăng nhập |
| --- | --- |
| `BLOCKED_BY_ME` | Mình đang có lệnh chặn người này, dù chiều ngược có hay không |
| `UNAVAILABLE` | Không thể liên hệ; không trả danh tính người chặn hoặc chi tiết nội bộ |
| `FRIENDS` | Không có block, friendship đang accepted |
| `OUTGOING_REQUEST` | Không có block, mình đã gửi lời mời |
| `INCOMING_REQUEST` | Không có block, mình đang có lời mời nhận |
| `NONE` | Không có block hoặc quan hệ bạn bè/lời mời |

Thứ tự ưu tiên: block của mình → không khả dụng → quan hệ friendship. BE xử lý legacy BLOCKED fail closed trong giai đoạn chuyển dữ liệu.

DTO gồm `userId`, `state`, `ownBlockId` khi thuộc chính mình, và `permissions` do BE tính từ một policy chung:

- Các capability liên hệ: `sendMessage`, `reactMessage`, `editMessage`, `emitTyping`, `sendReadReceipt`, `startCall`, `acceptCall`, `issueCallToken`; nhóm này chỉ được mở khi không có block, quan hệ accepted và tài khoản phù hợp còn khả dụng.
- Các capability quản lý quan hệ: `sendFriendRequest`, `block`, `unblock`, được tính riêng theo state và ownership; `unblock` vẫn được mở cho own block của target soft-delete.
- Đây là quyền ở cấp cặp người dùng. Start/accept/token vẫn phải thỏa trạng thái call, đúng participant và membership; edit/react vẫn phải thỏa quyền của tin nhắn. Snapshot quan hệ không tự cấp quyền đọc một conversation hoặc sửa tin của người khác.
- Đây là capabilities được tính ra từ state, không phải nhiều boolean trạng thái được lưu hoặc cập nhật riêng.
- `ownBlockId` chỉ xuất hiện với lệnh chặn do chính người xem sở hữu.
- Không trả `blockedByOtherUserId`, danh sách người đã chặn mình hoặc block ID của đối phương.
- UI dùng capabilities để render; request thực tế vẫn bị BE kiểm tra lại nếu snapshot đã cũ.
- Khi phía kia đang chặn mình, `block` vẫn có thể được BE cho phép để tạo chiều chặn độc lập của mình; không suy ra phải vô hiệu hóa mọi thao tác chỉ từ state `UNAVAILABLE`. Target không hợp lệ/tự chặn vẫn bị BE từ chối.

### 5.2. Tách quyền đọc và quyền liên hệ

| Nhóm thao tác | Direct có block | Group chung |
| --- | --- | --- |
| Đọc metadata và lịch sử vốn được phép xem | Cho phép theo membership/history boundary; readonly | Theo quyền group hiện tại |
| Gửi text/media, reply, forward vào hội thoại | Từ chối ở BE | Không kiểm tra block |
| Gửi lời mời kết bạn | Từ chối nếu còn bất kỳ chiều chặn nào | Không áp dụng cho hoạt động group |
| Start/accept/cấp token Direct Call | Từ chối | Nhánh Group không dùng gate này |
| Đánh dấu đã đọc cho chính mình | Cho phép theo membership/visibility; không yêu cầu friendship | Giữ quyền group hiện có |
| Read receipt tới đối phương và typing | Không phát khi không còn quyền liên hệ Direct; dọn typing đang tồn tại | Giữ luồng group |
| Reaction/edit trong Direct | Từ chối nếu block hoặc không còn accepted friendship; kiểm tra lại trong transaction ghi | Giữ quyền group hiện có |
| Delete for me, ẩn lịch sử Calls | Giữ quyền cá nhân hiện tại | Giữ quyền hiện tại |
| Revoke tin của chính mình | Cho phép độc lập với friendship/block, vẫn giữ điều kiện tác giả, loại tin, membership/visibility và các ràng buộc thu hồi hiện có | Giữ quyền group hiện có |
| Đọc attachment/reply cũ, đọc nguồn forward | Theo quyền đọc/visibility hiện có; đích gửi forward phải qua gate ghi riêng | Giữ quyền group hiện có |

Không thay helper có cả read/write bằng cách bỏ toàn bộ kiểm tra friendship. Tạo helper/policy đọc và ghi rõ trách nhiệm; rà từng caller, kể cả timeline changes/window và reply/source forward.

Điều chỉnh readonly không cho người ngoài membership xem lịch sử, không bỏ hide/revoke/joinGeneration/history boundary. Tải media cũ vẫn cần đúng quyền và URL ký hợp lệ.

Readonly dùng ID của hội thoại đã có và quyền đọc hợp lệ. Không nới `getOrCreateDirect` để tạo hoặc phục hồi hội thoại với target bị chặn/chưa đủ quyền liên hệ; snapshot phải được thêm vào response khi endpoint này được phép thành công.

Direct Call được đồng bộ điều kiện liên hệ với Direct Message: không còn block vẫn phải đáp ứng accepted friendship. Đây là thay đổi có chủ đích so với đường Call hiện chỉ kiểm tra participant; cần có test trước/sau.

`markAsRead` chỉ cập nhật mốc đọc/unread của actor theo quyền đọc. Phần phát read receipt phải kiểm tra policy Direct riêng, không tái dùng guard gửi tin để từ chối cả request đọc. UI tiếp tục reconcile unread theo response BE, không phát toast lỗi chỉ vì mở lịch sử của một Direct đã bị chặn.

Typing hiện tin vào socket room membership; cần thêm policy BE trước broadcast vì người dùng bị chặn vẫn giữ quyền đọc room. Không kick khỏi Group/Direct room chỉ để thay thế kiểm tra typing. Dùng cơ chế kiểm tra/cache có invalidation theo pair phù hợp, tránh truy vấn DB cho từng phím; cache lỗi hoặc chưa xác minh thì không phát typing Direct.

### 5.3. Không N+1 hoặc dependency vòng

- Một policy dữ liệu dùng chung cho service và PG transaction helper; không có một phiên bản kiểm tra ở Message và một phiên bản khác ở Call.
- Batch trạng thái quan hệ cho inbox/search khi cần; không tạo một request/SQL lookup cho từng avatar hoặc row.
- Không khiến `FriendService → CallService → ConversationService → FriendService` thành vòng inject.
- Dùng transaction helper hoặc coordinator ở lớp PG phù hợp để thao tác block và call terminal; service điều phối side effect sau commit. Không chuyển SQL vào controller/service để tránh vòng module.
- Tái sử dụng `canonicalPair`, DTO mapper, typed error và CacheStore hiện có.

## 6. Hợp đồng API và giới hạn đã chốt

### 6.1. Endpoints

Giữ đường Block hiện có; thêm API theo cùng cấu trúc:

| Method / path | Nội dung |
| --- | --- |
| `POST /friends/:userId/block` | Tạo/giữ lệnh chặn của chính mình; trả snapshot quan hệ sau commit |
| `DELETE /friends/:userId/block` | Gỡ đúng lệnh chặn mình sở hữu; trả snapshot sau thao tác |
| `GET /friends/blocked?cursor=&limit=` | Cursor page người do mình chặn |
| `GET /friends/:userId/relationship` | Snapshot quan hệ/quyền của mình với người đó |

Auth identity lấy từ `getAuthUser(req)`. Path UUID được validate; không nhận blocker ID từ body/header do client tự cung cấp.

Danh sách chặn trả `blockedUserId`, `blockId`, `blockedAt` và `user` summary tối thiểu: ID, tên, username, avatar; `user: null` theo quy tắc target không khả dụng ở mục 4.1. Không trả email, trạng thái session hoặc thông tin người chặn khác.

DTO relationship được bổ sung vào Direct conversation response theo cách tương thích; Group không cần hoặc không có relationship cá nhân. Search result cần dùng cùng trạng thái khi render thao tác kết bạn. Không đổi từ response hiện có sang shape bất tương thích chỉ để thêm field.

Chốt cách phân phối capability, không thêm API batch mới trong đợt này:

| Nguồn response | Snapshot cần bổ sung |
| --- | --- |
| Conversation list/detail/get-or-create Direct và accept friend request | `relationship` theo viewer trên mọi Direct response, cùng một mapper/policy |
| Danh sách/chi tiết Direct Call, active-call REST response | `relationship` theo viewer để CallsView/callback/phục hồi không phụ thuộc việc inbox đã tải |
| Friends list dùng ở New Call/Contacts, request rows và search user | Snapshot theo viewer để render thao tác trực tiếp từ dữ liệu BE |
| Block/Unblock | Snapshot sau transaction; Unblock luôn trả trạng thái hiện tại, không mặc định trở thành friends |

BE gom các target ID khác nhau trong một page rồi batch đọc block/friendship và tính snapshot bằng policy chung. Không SQL hoặc HTTP lookup theo từng row; nhiều cuộc gọi cùng một peer chỉ tra cặp đó một lần trong batch. `GET relationship` phục vụ một target đang mở khi cần làm mới, không gọi trong vòng lặp để bù DTO thiếu field.

Không broadcast snapshot theo actor cho cả hai bên qua socket. Event quan hệ chỉ invalidate; incoming/popup lấy chi tiết call theo đúng viewer và kiểm tra trạng thái/capability qua controller dùng chung trước khi thao tác.

### 6.2. Idempotency và Unblock đến muộn

- POST Block lặp khi cùng lệnh còn tồn tại không tạo row mới, không đổi `id/createdAt` hoặc phát thông báo thành công lặp không cần thiết.
- DELETE chỉ xóa row của actor; không tác động block ngược chiều.
- DELETE bắt buộc có JSON body `{ expectedBlockId }` lấy từ DTO/list, được validate bằng schema request và truyền qua API client DELETE hiện có.
- Nếu lệnh đó đã được gỡ thì trả thành công kèm snapshot hiện tại.
- Nếu actor đã tạo một lệnh chặn mới có ID khác thì trả conflict với cơ chế refetch trạng thái; request Unblock cũ không được xóa lệnh mới.
- Phải dùng điều kiện ownership + block ID trong SQL, không chỉ check trước bằng SELECT rồi DELETE toàn bộ pair.
- Idempotency của trạng thái không đồng nghĩa exactly-once trên mọi lần retry có thao tác xen kẽ; UI không tự retry vô hạn mutation cũ sau khi người dùng đã tạo ý định mới.

### 6.3. Phân trang và rate limit

Danh sách dùng `DEFAULT_PAGE_SIZE = 20`, `MAX_PAGE_SIZE = 50` hiện có. Cursor theo `(createdAt, id)` giảm dần, decode/validate nghiêm ngặt; không âm thầm coi cursor hỏng là trang đầu.

Giới hạn đã chốt:

| Nhóm API | Theo user | Theo IP | Cửa sổ |
| --- | ---: | ---: | ---: |
| Block + Unblock dùng chung bucket mutation | 30 | 120 | 60 giây |
| GET blocked + relationship dùng chung bucket read | 60 | 180 | 60 giây |

Đặt action key, giới hạn và TTL trong constants/config đúng mẫu repository; dùng `assertMixedRateLimit` và xử lý lỗi hạ tầng theo cơ chế hiện có. Không đưa magic value vào controller. Trả `TOO_MANY_REQUESTS`/429 nhất quán; UI giữ danh sách và khả năng thử lại, không xóa item khi 429.

Các response danh sách được làm giàu relationship vẫn dùng rate limit hiện có của endpoint đó; không tiêu thụ thêm một lượt bucket GET relationship cho từng item.

### 6.4. Lỗi và thông tin được phép công khai

- Dùng mã lỗi nghiệp vụ chung `CONTACT_UNAVAILABLE`/403 cho việc từ chối liên hệ khi có block hoặc target không khả dụng tại các đường liên hệ liên quan; bổ sung BE/UI constants, i18n, mapper và parity cùng nhau.
- Không trả `BLOCKED_BY_OTHER`, block ID của người kia hoặc thông điệp xác nhận người kia đã chặn mình qua REST/socket/toast. UI chỉ hiển thị own block khi snapshot của chính actor xác nhận `BLOCKED_BY_ME`.
- `FRIENDSHIP_REQUIRED` tiếp tục mô tả trường hợp target khả dụng, không có block nhưng chưa accepted; lỗi call state/participant, ownership, UUID, auth và 429 giữ semantics tương ứng. Không đổi lỗi hạ tầng thành lỗi quan hệ.
- Unblock với block ID cũ trong khi đã có own block mới trả `CONFLICT`/409; UI refetch list/snapshot và không xóa row mới. Không tự retry mutation dùng block ID cũ.
- Lý do kết thúc call công khai dùng `CONTACT_UNAVAILABLE` theo mục 7.3, không dùng wire reason `BLOCKED` để tiết lộ nguyên nhân cho peer.

## 7. Transaction, race condition và Direct Call đang tồn tại

### 7.1. Serialization theo cặp người dùng

Sử dụng cùng cơ chế serialize cho cặp canonical ở mọi mutation liên quan: block, unblock, create/accept/remove friendship, gửi/edit/react Direct Message, start/accept Direct Call và lần kiểm tra quyền cấp token. Revoke và mark-read cá nhân tuân theo quyền riêng đã chốt, không bị từ chối chỉ vì pair bị chặn.

Chốt transaction-scoped advisory lock theo cặp, qua helper PG dùng chung và namespace constant; tái sử dụng mẫu `pg_advisory_xact_lock` đã có trong repo. Lock có hiệu lực cả khi chưa có row friendship/block, tránh khóa row không tồn tại.

- Thứ tự khóa phải được ghi rõ: pair trước, sau đó conversation/participant/call theo thứ tự ổn định tại những đường cần kết hợp.
- Thứ tự chung cho đường Direct kết hợp: **pair → friendship/block rows nếu cần → conversation → participant → message/call → timeline/sync head**. Không bổ sung pair lock ở giữa một transaction đã giữ conversation/message/call lock. Rà helper terminal hiện có vì call status update hiện có thể khóa call rồi tạo marker; các đường terminal/recovery cùng chạm conversation phải được đưa về thứ tự tương thích.
- Với edit/react nhận `messageId`, đọc tối thiểu để xác định Direct pair trước, lấy pair lock rồi đọc/validate lại target/membership/visibility trong transaction trước khi ghi. Không dựa vào kết quả service đã kiểm tra trước khi phải chờ khóa.
- Lập danh sách caller của send/edit/react, friendship accept/remove, Call start/accept/token, terminal timeout/end/cleanup; kiểm tra không còn đường Direct lấy khóa ngược. Group/hide/revoke không cần pair lock vẫn giữ thứ tự conversation trước target, không lấy pair lock về sau.
- Với forward có nguồn/đích khác nhau, không khóa nhiều cặp theo thứ tự tùy caller; kiểm tra quyền nguồn đọc và khóa các đích ghi cần thiết theo canonical order.
- Không giữ khóa PostgreSQL khi gọi Redis/LiveKit hoặc HTTP ngoài hệ thống.
- Message/call được serialize trước Block có thể hoàn tất theo thứ tự đó; thao tác serialize sau Block phải bị từ chối. Không hứa thu hồi một message đã commit trước thời điểm chặn.

### 7.2. Block transaction

Trong transaction:

1. Xác thực actor/target, lấy pair lock.
2. Upsert lệnh A → B theo hướng, giữ block cũ cùng hướng nếu đã tồn tại.
3. Xóa quan hệ PENDING/ACCEPTED của cặp; xử lý legacy BLOCKED đúng quy trình chuyển dữ liệu.
4. Chỉ tìm Direct Call giữa đúng hai người, giới hạn status còn mở.
5. Chuyển trạng thái bằng compare-and-set và bảng bên dưới; call đã terminal thì không ghi đè. Tính duration qua cơ chế DB hiện có.
6. Ghi marker/timeline và cleanup jobs trong cùng transaction, dùng helper hiện có để không tạo marker trùng.
7. Commit rồi mới invalidate cache, phát realtime và thực hiện cleanup nhanh.

Tuyệt đối không tìm mọi call đang mở theo một user rồi kết thúc cả Group Call của user đó. Điều kiện `kind = DIRECT` và đúng pair là bắt buộc.

Unblock transaction lấy cùng pair lock, chỉ xóa đúng own block và trả trạng thái hiện tại. Không tạo friendship và không tác động call/group mới.

| Trạng thái Direct Call trước Block | Trạng thái sau Block | End reason / thời lượng / UI |
| --- | --- | --- |
| `INITIATED` / `RINGING` | `FAILED` | `CONTACT_UNAVAILABLE`, `endedAt` ở DB, duration 0; hiển thị cuộc gọi không khả dụng, không gán thành nhỡ hoặc từ chối của peer |
| `ACCEPTED` | `COMPLETED` | `CONTACT_UNAVAILABLE`, `endedAt` và duration từ `answeredAt`; CallCard đã kết nối giữ cách hiển thị thời lượng, chi tiết Calls có lý do trung tính |
| Đã terminal | Giữ nguyên | Không đổi outcome/duration, không tạo marker hoặc cleanup trùng |

Marker/timeline phải bảo toàn trạng thái Delete for me ở cả Messages và Calls; việc cập nhật terminal không làm hiện lại mục đã ẩn.

### 7.3. Lý do kết thúc và dọn tài nguyên

- Bổ sung `CALL_END_REASON.CONTACT_UNAVAILABLE` cho server-generated termination; UI có bản dịch trung tính cho cuộc gọi không còn khả dụng, không nêu ai chặn ai. Không thêm wire reason `BLOCKED`.
- Không thêm lý do này vào `CALL_END_REQUEST_REASON` để client tùy ý gửi; end reason nội bộ và input cho client là hai hợp đồng khác nhau.
- `calls.endReason` hiện là text, nhưng BE/UI constants và parity tests vẫn phải được cập nhật đồng bộ.
- Release Redis lock theo đúng call ID bằng cơ chế so sánh owner hiện có; cleanup đến muộn không được xóa lock của một call mới.
- Room/participant cleanup phải có retry bền vững qua `call_cleanup_jobs`, không chỉ timer hoặc Set trong RAM.

Bảng cleanup hiện đã có `callKind` và hỗ trợ DIRECT trong constraint; worker/repository hiện tại chủ yếu xử lý GROUP. Cần bổ sung worker DIRECT hoặc tách primitive dùng chung, giữ claim/lease/settle có filter theo callKind. Không chỉ insert job DIRECT rồi để worker GROUP bỏ qua.

- Cleanup sau crash/restart phải tiếp tục được; thao tác room/participant không tồn tại cần idempotent.
- Giữ retry/backoff/lease theo constants hoặc mẫu sẵn có; không thêm một hàng đợi không bền vững song song.
- Không biến lỗi Redis/LiveKit thành “không có block” hoặc “không đủ quyền”. Nếu block đã commit mà cleanup chưa xong, trạng thái relation vẫn bị chặn; ghi lỗi vận hành có ngữ cảnh và retry cleanup đã lưu.

### 7.4. Token đã cấp, spike bắt buộc và điều kiện nghiệm thu media

Khảo sát compose dev/prod của repo cho thấy LiveKit self-hosted `livekit/livekit-server:v1.13.11`. TTL JWT Direct hiện có là 60 giây. Trước khi thực thi cần xác nhận môi trường deploy thực tế có dùng cùng cấu hình không, không đọc hoặc đưa secret vào báo cáo.

Tài liệu LiveKit phân biệt rõ việc ngắt participant với thu hồi token: revocation là khả năng của Cloud; self-hosted không tự vô hiệu hóa token cũ khi remove participant. Token còn có cơ chế refresh trong session. Vì vậy không coi DeleteRoom/RemoveParticipant hoặc TTL ngắn là bằng chứng đã cấm tuyệt đối mọi rejoin bằng token cũ. Nguồn đối chiếu: [Tokens & grants](https://docs.livekit.io/frontends/reference/tokens-grants/), [Participant management](https://docs.livekit.io/intro/basics/rooms-participants-tracks/participants/).

Chốt giai đoạn 0 có spike kỹ thuật trên media deployment thử nghiệm cùng cấu hình thực tế, trước khi triển khai phần media. Spike phải xác nhận image/SDK/cấu hình sử dụng và thử token trước Block, token refresh, reconnect sau cleanup, client bỏ qua event đóng popup; không dùng dữ liệu/token production.

Yêu cầu khi triển khai:

1. BE từ chối start/accept/token được authorize sau Block. Điểm xác định thứ tự là transaction lấy pair lock và kiểm tra lại quyền/trạng thái; credential đã được authorize trước Block nhưng response đến muộn phải được xử lý như token đã cấp, không hứa thu hồi một response đang truyền trên mạng.
2. Kết thúc trạng thái call và dọn media đã có bằng cơ chế server; không chỉ đợi UI đóng popup.
3. Kiểm thử token được cấp trước Block, reconnect trực tiếp, token refresh và trường hợp media server tạm lỗi.
4. Ghi riêng thời điểm quyền DB bị khóa và thời điểm media thực sự bị ngắt; không tuyên bố hệ thống phân tán cắt media đồng thời tức thì.
5. Không đánh dấu phần media đạt nếu token cũ vẫn cho hai bên kết nối lại và trao đổi media sau khi cleanup được xác nhận thành công. Nếu spike chứng minh self-hosted hiện tại không đáp ứng điều kiện này, ghi rõ trở ngại kỹ thuật và phương án khả thi trước khi tiếp tục phần media/rollout; không tự đổi sang Cloud, thay hạ tầng hoặc hạ nghiệm thu xuống chỉ disable UI. Các phần schema/policy/API độc lập vẫn có thể thực hiện và kiểm thử theo kế hoạch.

Đây là điều kiện kỹ thuật đã chốt để kiểm chứng, không phải cam kết rằng cấu hình self-hosted hiện tại đã hỗ trợ revocation. Giữ bằng chứng spike và tách rõ kết quả DB/API, cleanup media và chống dùng lại token cũ trong báo cáo; không ghi “hoàn tất toàn bộ” khi còn phần chưa đạt.

### 7.5. Response và event Call đến muộn

- Pair lock bảo vệ transaction, không bảo đảm thứ tự network sau commit. Start/accept có thể đã commit rồi tạm dừng ở profile lookup, ký token hoặc side effect, trong khi Block chuyển call sang terminal.
- Dùng helper orchestration chung để kiểm tra lại call state/policy trước khi cấp credential/phát incoming hoặc accepted. Ký token là thao tác local; không giữ khóa PostgreSQL qua Redis/LiveKit/HTTP ngoài hệ thống. Khi không còn hợp lệ, bỏ side effect mở cuộc gọi, không phục hồi trạng thái call từ snapshot cũ.
- UI Direct controller giữ trạng thái terminal theo call ID trong vòng đời xử lý và không cho response/event cũ mở lại cùng call; chỉ danh tính phiên hiện tại được cập nhật popup. Khi reconnect/phục hồi hoặc nhận incoming chưa xác minh, lấy chi tiết call từ BE theo viewer; `incoming`/`accepted` không tự cấp lại quyền sau terminal.
- Marker/realtime terminal vẫn phải đến đúng call ID; không đóng Group hoặc Direct Call mới của user. Dữ liệu đang chờ chưa xác minh không được tự phát media credential ra popup.
- Test có barrier trì hoãn profile/token/event của start hoặc accept, hoàn tất Block trước rồi giải phóng tác vụ cũ; xác nhận không popup/ringtone/media khởi động lại và không cấp credential từ authorization sau Block. Test riêng event terminal đến trước incoming/accepted trên UI.

## 8. Thiết kế UI

### 8.1. Settings → Quyền riêng tư → Người đã chặn

- Thêm section `privacy` theo mẫu Settings hiện tại, giữ bố cục desktop/mobile và nút quay lại.
- List gồm avatar chung, tên, `@username`, nút Bỏ chặn; không biến cả row thành nút mở chat.
- Cursor pagination từ BE; không tải toàn bộ rồi chỉ cắt hiển thị ở UI.
- Có initial loading, lỗi + Thử lại, rỗng, tải thêm và lỗi tải thêm tách biệt.
- Chỉ query khi authenticated/có user ID và section phù hợp đang mở; query key có user ID.
- Confirm giải thích bỏ chặn không tự kết bạn lại. Pending theo item/target, khóa thao tác xung đột và không tự đóng dialog khi API lỗi.
- Sau thành công loại đúng row khỏi mọi trang cache đã tải, giữ cursor/cấu trúc trang và vị trí cuộn trong giới hạn nội dung.
- Xóa item cuối của trang chưa có nghĩa danh sách rỗng nếu còn `hasNextPage`; giữ khả năng tải tiếp/thử lại.
- Nếu BE trả snapshot vẫn `BLOCKED_BY_ME` do một lệnh chặn mới từ thiết bị khác, không xóa mù row hoặc bật quyền liên hệ.
- Avatar dùng component chung trên main; labels VI/EN và accessibility theo pattern hiện có.

### 8.2. Info Direct và màn hội thoại

- Hiển thị trạng thái/chế độ readonly từ DTO BE; người đang tự chặn có nút Bỏ chặn.
- Composer, upload gửi mới, reply gửi mới, callback CallCard và nút gọi header tuân theo capabilities BE.
- Action bar/pill reaction và menu edit dùng capability tương ứng, kể cả reaction của CallCard Direct. Menu revoke tin của mình và Delete for me giữ quyền riêng theo mục 5.2; không disable toàn bộ menu chỉ vì `sendMessage = false`.
- Mở lịch sử readonly vẫn cập nhật unread cá nhân qua response BE; không gửi typing/read receipt khi capability đó không cho phép. Khi Block thành công trong Info, giữ màn đang mở ở chế độ readonly và hiển thị Bỏ chặn; không buộc điều hướng ra Messages.
- Không làm mất quyền xóa cá nhân và các thao tác đọc hợp lệ.
- Bỏ chặn thành công không tự mở popup gọi, không tự gửi tin hoặc tự gửi lời mời.
- Nếu chiều ngược vẫn chặn, dùng trạng thái không khả dụng chung; không lộ danh tính người chặn bằng banner/tooltip/toast.
- Direct không còn friendship vẫn chỉ đọc; cách gửi lời mời theo state được BE cho phép.
- Group không render banner khóa Direct hoặc disable composer/call vì một thành viên nằm trong danh sách chặn.

### 8.3. New Chat, search và các điểm gọi khác

- Không thêm danh sách Blocked cạnh Contacts/Groups trong đợt này.
- Search/request row dùng relationship do BE trả để tránh gửi lời mời vô ích; request thật vẫn được BE kiểm tra.
- Rà toàn bộ điểm gọi Direct: header, CallCard, CallsView, New Call, incoming modal, popup phục hồi và API token; không chỉ sửa button ở ConversationView.
- Nhánh Group tiếp tục gọi provider và endpoint group hiện tại; không dùng capabilities Direct để chặn Group start/join/resume.
- Khi response capability chưa có hoặc đang lỗi, không tự bật thao tác nhạy cảm dựa trên Contacts cũ. Không vô hiệu hóa cả Group chỉ vì field Direct không tồn tại.

## 9. Realtime, cache và phiên tài khoản

### 9.1. Event chỉ phục vụ đồng bộ, không thay thế nguồn dữ liệu

Thêm event invalidation `friend:relationship:updated`, khai báo một lần trong BE/UI constants và parity test:

- Payload tối thiểu `peerId`, không chứa hướng chặn hoặc block ID của người khác.
- Phát tới user room của các bên cần làm mới và các thiết bị của chính actor sau commit.
- Actor làm mới cả danh sách do mình chặn. Peer chỉ refetch snapshot của chính họ; không nhận toast “A vừa chặn/bỏ chặn bạn”.
- Event đến trễ/lặp chỉ invalidate và refetch BE, không apply một snapshot cũ từ event để mở lại quyền.
- Event cập nhật relation không được đóng hoặc khóa Group chung.
- Ngoài Block/Unblock, send/accept/decline/cancel request và remove friendship cũng làm snapshot thay đổi: giữ các event chuyên biệt hiện có và invalidate relationship liên quan để capability không bị giữ ở state cũ.

Chỉ dùng `FRIEND_REMOVED` khi thực sự có accepted friendship bị xóa, theo semantics hiện tại. Không giả mọi Block/Unblock thành sự kiện hủy kết bạn, nhất là khi không có friendship trước đó.

### 9.2. Cache và auth generation

- Thêm key blocked list/relationship ở factory tập trung; chứa user ID và target/query phù hợp.
- Request list/detail phải consume AbortSignal; khi mutation thành công, hủy query cũ liên quan trước khi áp dụng response BE và invalidate.
- Mutation lưu auth generation/user ID lúc bắt đầu; callback đến sau logout/đổi tài khoản không được cập nhật cache hoặc toast của phiên mới.
- Không bật optimistic Unblock để mở composer/call trước phản hồi BE. Có thể cập nhật UI theo response sau commit rồi refetch để reconcile.
- Invalidate đúng phạm vi blocked list, relationship, friends/requests, conversation list/detail và search result liên quan. Tránh refetch toàn bộ Messages/Stories cho mọi target khi không cần.
- Làm mới snapshot trên Direct Calls list/detail/active và Contacts/New Call khi nhận event hoặc mutation của đúng peer. Các response được làm giàu vẫn dùng policy BE chung, không suy ra quyền từ việc row còn xuất hiện trong cache friends.
- BE giữ invalidate Story/Note cache khi accepted friendship thay đổi; không khôi phục audience chỉ vì Unblock thành công.
- Reconnect/tải lại trang lấy lại state từ BE. Không lưu danh sách chặn như nguồn quyền trong localStorage hoặc chỉ BroadcastChannel.
- Timeout Unblock là kết quả chưa rõ: giữ an toàn, refetch bounded và cho phép thử lại đúng block ID. Không đổi timeout thành “đã bỏ chặn” hoặc tự gửi lại yêu cầu cũ vô hạn.

## 10. Phạm vi file và thứ tự triển khai

Đường dẫn dự kiến; tên helper mới chọn theo responsibility và pattern repository, không tạo service vòng phụ thuộc.

### Giai đoạn 0 — Cập nhật main và kiểm chứng tiền đề kỹ thuật

1. Đọc lại `AGENTS.md`, kiểm tra working tree, fetch/prune và pull main fast-forward của từng repo; cập nhật hai nhánh `fix/block-unblock-management` từ main tương ứng và ghi SHA thực thi.
2. Kiểm tra lại UI #76/BE #98 đã merge hay chưa. Base vẫn là main; không merge/cherry-pick nhánh PR đang mở, không mang code CallCard/reaction chưa merge sang tính năng Block/Unblock.
3. Lập bản đồ caller/khóa và producer DTO theo mục 5–7; xác nhận các capability/error/status mới trong parity, không mở lại quyết định nghiệp vụ đã chốt ở mục 14.2.
4. Chạy spike media theo mục 7.4 trước phần media; ghi kết quả và điều kiện nào đã/chưa được đáp ứng. Không lẫn kế hoạch đã duyệt với kết quả kỹ thuật chưa kiểm chứng.

### Giai đoạn 1 — Schema, migration và policy BE

- `friend/schema.ts`, `friend/repository.ts`, `friend/pg.ts`.
- DTO request/response/mapper/constants và helper policy PG phù hợp.
- Schema barrel, migration/backfill và test chuyển đổi dữ liệu.
- Implement directional ownership, pair serialization và batch snapshot.

### Giai đoạn 2 — API và quyền Direct BE

- `friend/controller.ts`, `friend/service.ts`, module/rate limit/i18n.
- `conversation/service.ts`, DTO mapper/repository nếu cần batch relation.
- `message/service.ts`, `message/pg.ts`, các caller quyền đọc/ghi liên quan.
- Tách read/write gate, bổ sung kiểm tra trong transaction send/edit/react và quyền mark-read/revoke đã chốt; giữ Group không kiểm tra BLOCK.
- Làm giàu snapshot theo batch trên mọi producer Conversation/Friends/Request/Search/Calls đã liệt kê; kiểm thử số query và không có HTTP lookup theo từng row.
- Đồng bộ `CONTACT_UNAVAILABLE`, `CONFLICT` và response compatible cho UI cũ.

### Giai đoạn 3 — Direct Call và cleanup

- `call/service.ts`, `call/pg.ts`, repository/constants/DTO nếu cần.
- Pair-aware guard cho start/accept/token; terminal transition khi Block.
- Helper terminal marker/timeline và worker cleanup DIRECT bền vững dùng bảng hiện có.
- Module wiring không tạo vòng; giữ worker GROUP và call ownership hiện tại.
- Chuyển lock order Direct tương thích helper dùng chung, CAS status theo bảng 7.2; bảo vệ event/response đến muộn theo mục 7.5.
- Chỉ hoàn tất phần media khi spike và test deployment đáp ứng mục 7.4; không thay hạ tầng mặc định.

### Giai đoạn 4 — UI API, trạng thái và Settings

- `friend.api.ts`, types, hooks, query key factory.
- Conversation/Calls/Friends/Request/Search response types/mapper và state/capability consumers.
- `SettingsSection`, `SettingsView`, privacy/blocked list component.
- Confirm, item pending, pagination, lỗi/timeout/session change và bản dịch.

### Giai đoạn 5 — UI điểm liên hệ và realtime

- `ConversationInfoPanel`, `ConversationHeader`, composer/ConversationView.
- `CallCard`, CallsView/New Call, incoming/popup controller theo các điểm thực sự cần.
- Search/request/menu và realtime hooks/constants.
- Không nhân bản logic quyền BE ở từng component; tái sử dụng snapshot/capability hook.

### Giai đoạn 6 — Kiểm chứng, commit và PR

- Chạy unit/PG E2E, contract parity, browser smoke và media test phù hợp.
- Chia commit có trách nhiệm rõ, tests đi cùng thay đổi.
- PR BE/UI riêng, cùng tên nhánh, mô tả tiếng Việt và liên kết chéo cùng tài liệu.
- Chỉ push/tạo PR khi được yêu cầu ở bước triển khai/bàn giao; lượt hiện tại chỉ tạo nhánh và viết kế hoạch.

## 11. Nhóm commit dự kiến

| Repo | Nhóm thay đổi |
| --- | --- |
| BE | Schema directional blocks, migration/backfill và test dữ liệu |
| BE | Policy/serialization, API list/relationship/block/unblock, ownership và rate limit |
| BE | Tách Direct read/write và gate Message/Friendship, giữ Group |
| BE | Gate Direct Call, terminal transition và cleanup/recovery |
| BE | Realtime/DTO parity và bổ sung kiểm chứng tích hợp nếu cần commit riêng |
| UI | Types/API/query keys/hook theo contract BE |
| UI | Privacy Settings, blocked list và confirm Unblock |
| UI | Info/composer/call actions/search và realtime/session guards |
| Docs | Kế hoạch; báo cáo kết quả/migration/ảnh và giới hạn kiểm thử |

Không dồn toàn bộ vào một commit. Không tách tests thành commit chỉ bổ sung về sau làm các commit trước thiếu regression. Có thể điều chỉnh ranh giới để mỗi commit vẫn build được.

## 12. Ma trận kiểm thử bắt buộc

### 12.1. BE unit và hợp đồng

- Block người khác khi chưa có quan hệ, đang pending hai hướng, đã friends; chặn chính mình/UUID sai/không có phiên.
- Chặn lặp giữ block ID và thời gian; hai chiều có hai row độc lập.
- Unblock chỉ xóa row của actor; lặp lại an toàn; người khác không xóa được; stale expectedBlockId không xóa block mới.
- A và B cùng chặn, A bỏ chặn → A không còn item của mình nhưng Direct vẫn bị cấm; không leak block ngược.
- Sau khi gỡ hết block vẫn NONE, không tự friends; gửi lời mời/accept mới theo luồng hiện có.
- Snapshot state và capabilities thống nhất; batch query không N+1.
- Mọi producer list/detail/get-or-create/accept-request/active-call trả đúng snapshot theo viewer. Search/Calls không cần tải inbox trước; Group không bị gán capability Direct.
- Mark-read khi bị chặn vẫn cập nhật unread cá nhân, không phát read receipt; reaction/edit bị từ chối; revoke own message và hide cá nhân giữ ràng buộc đúng loại tin/tác giả/visibility. Không cho revoke CallCard qua quyền thu hồi tin thường.
- `CONTACT_UNAVAILABLE` và thông điệp trung tính nhất quán ở REST/socket; không lộ hướng chặn, block ID của peer hoặc end reason `BLOCKED`.
- Rate limit shared bucket, lỗi 429, lỗi hạ tầng và auth identity không nhận dữ liệu giả từ client.
- Cursor sai/trùng timestamp, danh sách rỗng, target soft-deleted/xóa vật lý, trang cuối.
- Realtime không phát trước commit; rollback không phát event thành công; event không tiết lộ người chặn.
- Every public service/PG method mới có coverage trực tiếp hoặc gián tiếp theo hướng dẫn BE.

### 12.2. PostgreSQL E2E và race condition

| Cặp thao tác đồng thời | Điều cần chứng minh |
| --- | --- |
| A block B / B block A | Không ghi đè hướng và không deadlock |
| Block / send friend request | Không tạo pending sau khi block đã serialize |
| Block / accept request | Không accepted trong khi còn block |
| Block / send Direct Message, kể cả media/reply/forward | Ghi trước Block theo thứ tự được giữ; ghi sau bị từ chối |
| Block / edit hoặc reaction Direct Message/CallCard | Không ghi sau authorization bị chặn; cùng lock order, không deadlock |
| Block / remove friendship, mark-read hoặc revoke tin của mình | Quan hệ không tự phục hồi; các quyền cá nhân đã chốt vẫn hợp lệ, không phát read receipt sai hoặc nới quyền tác giả/visibility |
| Block / start Direct Call | Không để một call còn mở lọt qua thời điểm Block có hiệu lực |
| Block / accept hoặc cấp token | Không phát quyền mới từ read cũ sau khi bị chặn |
| Block / terminal call event | Một transition/marker hợp lệ, không nhân đôi lịch sử |
| Unblock / block mới cùng chiều | Request cũ không xóa block mới |
| Cleanup / cuộc gọi mới dùng cùng user | Không xóa nhầm Redis lock hoặc room của call mới |
| Backfill chạy lại | Không tạo trùng, không accepted lại quan hệ cũ |
| Send/edit/react / terminal marker / accept friendship | Lock order thống nhất, không có chu trình pair/conversation/message/call |

Test thật trên PostgreSQL, dùng transaction barrier để điều khiển thứ tự. Không dùng unit mock SQL hoặc sleep ngẫu nhiên để kết luận đã xử lý race.

### 12.3. Call/media

- Sau Block, gọi API start/accept/token trực tiếp đều bị BE từ chối dù UI cũ còn enabled.
- Block khi ringing và active: DB terminal đúng, event/marker đúng, giải phóng tài nguyên đúng call ID.
- `INITIATED/RINGING → FAILED`, `ACCEPTED → COMPLETED`, reason `CONTACT_UNAVAILABLE`; call đã terminal giữ outcome, không làm hiện lại lịch sử đã ẩn và duration không bị tính lại ở retry.
- Barrier trì hoãn profile/token/event của start/accept; Block hoàn tất rồi tác vụ cũ tiếp tục không được phục hồi call hoặc phát credential từ authorization mới sau Block. UI terminal đến trước incoming/accepted không mở lại popup.
- LiveKit/Redis down sau commit: block vẫn tồn tại, cleanup có job; restart xử lý tiếp được.
- Thử token cấp trước Block và reconnect theo mục 7.4, kể cả client không tuân event đóng popup.
- Hai người chặn nhau vẫn gửi group message, react group, tham gia Group Call và chuyển HOST/reconnect theo luồng group bình thường.
- Block không tạo cleanup nhầm cho room Group đang có hai người đó.

### 12.4. UI

- Settings desktop/mobile: Privacy navigation, avatar theo component chung, list loading/error/empty/pagination và confirm.
- Unblock liên tiếp nhiều item giữ màn và scroll; xóa item cuối khi vẫn còn trang không kết luận rỗng.
- Lỗi API, 429, timeout, xác nhận kết quả chưa rõ và retry không làm mất row sai hoặc mở quyền sớm.
- Đổi account/logout trong lúc request pending: không cập nhật cache/toast sang tài khoản mới.
- Event trễ/lặp, mất socket/reconnect và thay đổi từ thiết bị thứ hai luôn refetch đúng BE snapshot.
- Info Direct readonly có trạng thái đúng, Unblock đúng owner; không tự kết bạn/gửi tin/gọi lại.
- Mở Direct readonly không có toast lỗi mark-read, unread cá nhân được xác nhận từ BE; typing/read receipt không phát sang peer. Reaction/edit bị khóa nhưng revoke own message/Delete for me vẫn theo đúng quyền.
- Mọi nút gọi Direct/composer và luồng popup đều dùng capabilities; gọi REST trực tiếp vẫn bị BE chặn.
- CallsView/New Call/search sử dụng snapshot trên response của chúng, không gọi GET relationship theo từng row và không cần inbox đã tải. Menu/pill CallCard Direct tuân theo capability reaction.
- Không có banner/disable Direct lan sang group chung; Contacts/Groups trong New Chat giữ nguyên thiết kế.
- Keyboard/focus, pending accessibility, tên dài, avatar lỗi, VI/EN và light/dark.

### 12.5. Lệnh xác minh khi code xong

BE, theo scripts thực tế và phiên bản toolchain repository:

```sh
bun run typecheck
bun run lint
bun run fmt:check
bun run test
bun run test:e2e
bun run build
git diff --check
```

E2E cần DB thử nghiệm riêng và migration tương ứng; không chạy vào dữ liệu production. Nếu chạy chọn lọc hoặc có test skip, ghi rõ tên/phạm vi/lý do, không ghi toàn bộ E2E đạt.

UI:

```sh
bun run test
bun run test:contract-parser
bun run contract:parity -- ../lemon-backend
bun run lint
bun run fmt:check
bun run build
git diff --check
```

Parity phải gồm state, capability/error mới, event relation và `CALL_END_REASON.CONTACT_UNAVAILABLE`; cập nhật exhaustive tests hai phía và giữ request allowlist hẹp hơn internal reason. Ghi SHA cả BE/UI được dùng. Không trộn kết quả của base cũ với code thực thi mới.

## 13. Rollout, kiểm chứng và rollback

1. Review migration/backfill trên bản sao dữ liệu đại diện; thống kê số legacy block, số directional rows, timestamp đã chọn và bất thường.
2. Có bằng chứng spike media ở mục 7.4, backup và runbook maintenance/rollback. Chặn ingress, drain và dừng toàn bộ BE/socket/worker cũ; không chỉ khóa social mutation. Xử lý các cuộc gọi đang mở trước khi chuyển dữ liệu.
3. Migrate/backfill/đối chiếu khi không còn old BE ghi dữ liệu, rồi deploy BE/schema/worker mới trước UI; API cũ POST Block vẫn tương thích với UI chưa cập nhật, field response mới là bổ sung.
4. Kiểm tra BE mới từ chối Direct bị chặn, Group không ảnh hưởng, worker DIRECT thực sự nhận job.
5. Deploy UI, kiểm tra list/Info/actions/realtime trên hai tài khoản và hai thiết bị thử nghiệm.
6. Lưu bằng chứng browser/network/DB và kết quả cleanup/restart; không đưa token/secret hoặc PII thật vào log, ảnh hoặc fixture commit.
7. CI parity hiện checkout BE main theo cấu hình repository. Khi hai PR chưa merge, đối chiếu BE branch tương ứng trong local hoặc cơ chế checkout revision đã được repo hỗ trợ; không làm giảm/bỏ qua parity để lấy CI xanh. Sau BE merge, kiểm tra lại UI với BE main.

Rollback:

- Có thể rollback UI riêng vì BE giữ endpoint cũ và additive response.
- Không rollback BE cũ một cách mù quáng sau khi có directional blocks: schema cũ không biểu diễn được hai chiều, có nguy cơ mất quyền chặn.
- Khi cần rollback BE, giữ dữ liệu bảng mới, bảo đảm chế độ ghi/đọc tương thích hoặc tạm khóa thao tác liên quan và dùng hotfix; không drop bảng/backfill ngược bằng cách chọn một blocker tùy ý.
- Không đánh dấu nghiệm thu hoàn tất nếu chỉ API xanh nhưng media token cũ còn vượt qua yêu cầu đã chốt.

## 14. Tiêu chí nghiệm thu và quyết định đã chốt

### 14.1. Checklist bàn giao

Các mục được đánh dấu dưới đây dựa trên bằng chứng local trong báo cáo. SHA commit thực thi và SHA-256 nội dung đã kiểm chứng có trong báo cáo và `verification.json`. Public/staging vẫn chưa nghiệm thu.

- [x] Hai repo dùng nhánh cùng tên, base từ main và SHA kiểm chứng được ghi lại.
- [x] Directional blocks, ownership và backfill được kiểm thử, không mất dữ liệu chặn còn lưu được.
- [x] BE trả state/capabilities và tự thực thi quyền ở mọi đường Direct liên quan.
- [x] Block bất kỳ chiều nào ngăn Direct Message/Call; Unblock không tự phục hồi friendship.
- [x] Group message/Group Call giữa người đã chặn nhau vẫn hoạt động theo membership.
- [x] Direct metadata/lịch sử readonly đúng quyền; các guard history/hide/revoke không bị nới nhầm.
- [x] Mark-read/unread cá nhân hoạt động khi bị chặn; không phát typing/read receipt, edit/react bị khóa, revoke own message giữ quyền tác giả/visibility.
- [x] Calls/Friends/Search/Conversation có snapshot theo viewer bằng batch, không lookup theo row hoặc suy quyền từ Contacts cũ.
- [x] List ở Settings và thao tác nhanh ở Info dùng dữ liệu BE, pagination/mutation/session an toàn.
- [x] Race Block/Unblock/Friendship/Message/Call có bằng chứng PostgreSQL E2E.
- [x] Cleanup DIRECT bền vững, restart/retry không làm ảnh hưởng Group hoặc call mới.
- [x] Direct terminal status/reason/duration đúng bảng; response/event muộn không mở lại call; wire không tiết lộ người kia đã chặn.
- [ ] Phạm vi chặn media/token cũ trên môi trường thực tế được xác nhận, không chỉ đóng popup.
- [ ] Các checks, parity, browser smoke và media test phù hợp có kết quả tại đúng SHA.
- [x] PR BE/UI liên kết chéo; commit chia theo trách nhiệm; tài liệu nêu rõ giới hạn kiểm thử.

### 14.2. Quyết định làm căn cứ thực thi

| Nội dung | Quyết định đã chốt |
| --- | --- |
| Base/nhánh | `main` mới nhất của từng repo khi bắt đầu; BE/UI cùng tên `fix/block-unblock-management`; không base trên PR #76/#98 |
| Nguồn quyền | Policy BE chung; UI chỉ dùng snapshot/capabilities, BE kiểm tra lại tại mutation/token |
| Mô hình chặn | Bảng `user_blocks` có hướng, hai chiều độc lập; Unblock không phục hồi friendship/pending |
| Nơi quản lý | Settings → Quyền riêng tư → Người đã chặn; thao tác nhanh ở Info Direct; không thêm Blocked vào New Chat |
| Direct readonly | Đọc metadata/lịch sử/media cũ theo quyền; mark-read cá nhân được phép, không phát receipt/typing khi không có quyền liên hệ |
| Mutation tin nhắn | Send/edit/react Direct cần accepted và không có block; revoke own message/hide giữ quyền tài nguyên cá nhân, không yêu cầu friendship |
| Group chung | Không kiểm tra block cá nhân trong message/reaction/Group Call; vẫn kiểm tra membership/admin/visibility |
| DTO và hiệu năng | Snapshot theo viewer trên các endpoint đang tải; batch ở BE, không thêm request/SQL theo từng row |
| Call đang diễn ra | Block kết thúc đúng Direct Call; FAILED trước kết nối, COMPLETED sau kết nối; reason công khai CONTACT_UNAVAILABLE, cleanup bền vững |
| Token/media cũ | Spike bắt buộc trước phần media; không coi TTL/remove participant là revocation. Điều kiện nghiệm thu tại 7.4, không tự hạ yêu cầu hoặc đổi hạ tầng |
| Lỗi công khai | CONTACT_UNAVAILABLE/403 cho liên hệ không khả dụng; không xác nhận peer đã chặn. Giữ lỗi auth/ownership/call state/infra riêng |
| Rate limit | Mutation chung: 30/user, 120/IP mỗi 60 giây; GET blocked/relationship chung: 60/user, 180/IP mỗi 60 giây |
| Unblock cũ | JSON `{ expectedBlockId }` bắt buộc; ownership + ID trong SQL, ID cũ gặp block mới trả CONFLICT/409 |
| Rollout | Maintenance, dừng/drain toàn bộ old BE/socket/worker trước migrate/backfill; BE mới đồng nhất rồi UI; không rolling deploy trong phương án này |

### 14.3. Phạm vi lượt chốt kế hoạch trước khi triển khai

- Lượt này chỉ hoàn thiện tài liệu làm căn cứ triển khai; chưa checkout/chuyển nhánh BE/UI, chưa sửa code ứng dụng, chưa chạy migration hoặc triển khai môi trường.
- Các checkbox nghiệm thu vẫn để trống đến khi có kết quả thực tế tại SHA thực thi. Việc chốt kế hoạch không được ghi thành bằng chứng spike/media hoặc test đã đạt.
- Những lựa chọn nghiệp vụ và kỹ thuật nêu ở 14.2 đã được quyết định; bước triển khai xác minh tiền đề và thực thi theo kế hoạch, không tự thay đổi base/phạm vi để xử lý phụ thuộc chưa merge.


## 15. Quyết định bổ sung đã được duyệt khi triển khai

Người dùng đã chọn: **“Giữ self-hosted, bổ sung cổng kiểm tra quyền trước LiveKit”** sau khi spike xác nhận DeleteRoom không thu hồi được token cũ trên LiveKit self-hosted.

Phương án thực thi được mở rộng có chủ đích:

1. Giữ LiveKit self-hosted; thêm `MediaGateway.Caddyfile` và service `media-gateway` vào cả hai Compose.
2. Public signaling chỉ đi qua gateway. Mỗi request `/rtc` và `/rtc/*` phải được BE cho phép qua `GET /api/calls/media-admission`; không cache quyết định.
3. Endpoint admission xác minh LiveKit JWT, tách biệt với Lemon access token. Direct kiểm tra call/participant/friendship/block hiện tại; Group tái sử dụng membership/join attempt/state/busy ownership, không kiểm tra block cá nhân.
4. LiveKit WS 7880 không publish riêng. TLS ingress phải trỏ vào gateway; RTC TCP/UDP 7881/7882 vẫn đi LiveKit.
5. Dọn room và lock sau Block dùng job DIRECT bền vững. Lỗi hạ tầng được retry; không đổi quyền từ chối token thành fail-open.
6. Query credentials được loại khỏi URI forwarded và lọc khỏi log Caddy, kể cả error log giữ original request. Không forward header Upgrade/Connection sang endpoint forward-auth HTTP.
7. Bằng chứng local và phần cần xác minh khi triển khai nằm trong báo cáo, không thay thế nghiệm thu staging/public ingress.

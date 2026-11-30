# Kế hoạch thống nhất: lịch sử cuộc gọi, panel và xóa tin nhắn

> Trạng thái: **tài liệu đối chiếu và kế hoạch; chưa triển khai**. Khảo sát ngày 30/11/2026; mốc cuối khi tạo nhánh là `lemon-ui@94fc7a1`, `lemon-backend@0232443`, `docs@e138c3e`. Hai repo mã nguồn tiến thêm commit trong lúc lập tài liệu; các commit mới không đổi kiến trúc lịch sử cuộc gọi/Thu hồi nêu dưới đây, nhưng có thay đổi xử lý reply preview cần tính vào đợt D. Đối chiếu lại commit trước khi sửa. Phạm vi gồm lịch sử cuộc gọi, Voice/Video sau reload, thu gọn panel, call card trong timeline, Thu hồi/Xóa với mọi người và Xóa ở phía tôi.

## 1. Mục tiêu và quyết định sản phẩm

1. Tab Cuộc gọi có **một dòng cho mỗi ngày lịch theo múi giờ người dùng**. Chọn ngày để xem các lượt gọi trong ngăn bên phải; trên mobile mở màn chi tiết. Nút gọi lại đặt trên từng lượt gọi.
2. Thông tin cuộc gọi từ BE là nguồn xác thực cho `media`, người tham gia, kết quả và thời gian. URL chỉ là dữ liệu khởi tạo màn gọi, không được ghi đè thông tin cuộc gọi đã có.
3. Nút thu gọn panel danh sách hoạt động nhất quán ở Tin nhắn, Story và Cuộc gọi trên desktop. Mobile theo điều hướng danh sách/chi tiết, không dùng nút thu gọn desktop.
4. Bảng `calls` là nguồn dữ liệu nghiệp vụ của cuộc gọi. Call card trong timeline chỉ là sự kiện tham chiếu `callId`, được tạo một lần khi cuộc gọi kết thúc.
5. **Thu hồi / Xóa với mọi người**: người gửi gỡ nội dung cho toàn bộ người có quyền xem. Xóa nội dung DB và dọn object R2. Nếu vẫn hiện nhãn “Đã gỡ tin nhắn” sau reload, chỉ giữ metadata tombstone không chứa nội dung ở cấu trúc riêng.
6. **Xóa ở phía tôi**: chỉ thay đổi khả năng nhìn thấy của người thao tác; không xóa nội dung chung, không dọn R2, không ảnh hưởng người còn lại.
7. Bản Forward sở hữu object riêng trước khi object của tin gốc được phép xóa. Bản Forward còn hợp lệ không bị mất file khi nguồn bị thu hồi.

## 2. Đối chiếu với hiện trạng

| Yêu cầu | Hiện trạng xác nhận trong code | Kết quả cần đạt |
|---|---|---|
| Nhóm lịch sử theo ngày, xem bên phải | UI có `CallsView` và danh sách Calls trong `MiddlePanel`; mỗi cuộc gọi là một dòng. Ngăn phải của `/calls` trống. Bấm dòng ở `/calls` chuyển sang tìm cuộc gọi mới theo tên. | Một màn `/calls` thống nhất; dòng ngày chọn chi tiết, gọi lại bằng định danh. |
| Danh tính, avatar, thời gian, trạng thái | `useCallHistory` map ngay cả khi `user?.id` chưa có; `CallEntry` bỏ avatar, `conversationId`, ngày, thời lượng, trạng thái gốc; chỉ lấy 50 lượt. | Query theo user, giữ dữ liệu gốc, phân trang, map theo người xem/locale. |
| Voice/Video sau reload | `calls.media` được lưu ở BE. `CallScreen` dùng `media` từ URL khi khởi tạo/accept; UI chưa đối chiếu toàn bộ thông tin cuộc gọi đã lưu. | Phân biệt lỗi màn gọi và lỗi lịch sử bằng `callId`; khôi phục từ BE. |
| Kết quả cuộc gọi | `endCall` có thể đổi `INITIATED`, `RINGING` hoặc `ACCEPTED` thành `COMPLETED`; chỉ nhìn `status` hoặc `durationSecs` sẽ phân loại sai. | Dựa trên `answeredAt`, status, end reason; thống nhất đường kết thúc. |
| Thu gọn panel | `ChatShell` sở hữu `sidebarOpen`; `/calls` dựng `SideNav` riêng nhưng không nối callback thu gọn. | Layout/state dùng chung, không còn nút bấm vô tác dụng. |
| Call card timeline | Chưa có `CALL` trong message kind; constraint nội dung hiện không cho loại sự kiện không có body. | Sự kiện duy nhất theo `callId`, ghi transaction với trạng thái cuối. |
| Thu hồi | `revokeMessage` gọi `softDelete`: chỉ đặt `deleted_at`; body, attachment metadata và R2 object còn tồn tại. | Nội dung DB bị xóa, object R2 được dọn có retry. |
| Xóa ở phía tôi | `hideForUser` là dữ liệu ẩn theo user. | Giữ ngữ nghĩa riêng; không đi vào luồng dọn object. |

Các điểm neo để đối chiếu: `lemon-ui/src/features/call/hooks/useCallHistory.ts`, `lemon-ui/src/features/call/components/CallsView.tsx`, `lemon-ui/src/features/shell/components/{ChatShell,MiddlePanel,SideNav}.tsx`, `lemon-ui/src/features/call/components/CallScreen/CallScreen.tsx`, `lemon-backend/src/domain/call/{service,pg,schema}.ts`, `lemon-backend/src/domain/message/{service,pg,schema}.ts`, `lemon-backend/src/domain/conversation/schema.ts`.

## 3. Thiết kế lịch sử cuộc gọi và điều hướng

### 3.1. Dữ liệu và API

- Query lịch sử chỉ chạy khi đã xác thực và có user ID; key chứa user ID. Giữ `CallResponse` hoặc một dạng trung gian đầy đủ trong cache thay vì chỉ giữ `CallEntry` đã format. Không đưa tên/giờ đã dịch vào cache gốc.
- Giữ `id`, `conversationId`, caller/callee ID và avatar, `media`, `status`, `startedAt`, `answeredAt`, `endedAt`, `endReason`, `durationSecs`. Map `peer` theo user hiện tại. Khi chưa có user, không suy diễn hướng gọi.
- Mô hình UI tách `direction = incoming|outgoing` khỏi `outcome = answered|missed|cancelled|rejected|failed|ongoing`. Phía gọi và phía nhận có nhãn riêng cho `REJECTED`/`CANCELLED`; `COMPLETED` chỉ là đã đàm thoại khi có `answeredAt`.
- Dùng cursor `hasMore/nextCursor` của BE, dedup theo `callId`. Khi trang sau nối vào cùng ngày, không tạo dòng ngày thứ hai. Trước khi tải hết các trang của ngày, chỉ hiển thị số lượt **đã tải** hoặc chỉ báo còn lượt khác; không hiển thị một tổng số sai.
- Lịch sử mới được làm mới sau các trạng thái kết thúc, reconnect, focus lại và khi vào `/calls`; socket là tín hiệu cập nhật nhanh, API là nguồn xác thực. Popup gọi và tab chính có cache riêng nên không dựa vào invalidation trong popup.
- Tìm kiếm phải có phạm vi rõ: trong những lượt đã tải hoặc qua API. Không gọi đó là tìm toàn bộ lịch sử nếu mới tải 50 lượt. Nếu cần tìm toàn bộ, bổ sung API truy vấn có phân trang.

### 3.2. Giao diện

- SideNav điều hướng Calls về một route `/calls`; bỏ hai implementation danh sách khác nhau. Trạng thái thu gọn panel do shell chung quản lý qua các route. Khi panel thu gọn, ngăn chi tiết mở rộng; khi chưa chọn ngày, hiển thị hướng dẫn chọn ngày.
- Nhóm theo ngày địa phương của `startedAt`, có nhãn Hôm nay/Hôm qua tương ứng VI/EN. Lượt gọi tại ranh giới ngày, đổi múi giờ và giờ mùa hè phải được nhóm lại đúng khi locale/timezone đổi.
- Dòng ngày tóm tắt ngày và số lượt đã tải. Ngăn phải hiển thị từng lượt với avatar, tên, Voice/Video, hướng, kết quả, giờ, thời lượng khi đã trả lời và nút gọi lại. Nút gọi lại dùng `conversationId` và `media`, không dùng tên hiển thị.
- Có loading skeleton, lỗi + thử lại, empty state, trạng thái tải thêm và lựa chọn ngày rõ ràng. Mobile điều hướng sang trang chi tiết ngày với nút quay lại; không render ngăn desktop bị ẩn rồi mất nội dung.

### 3.3. Sửa media sau F5 và semantics kết thúc

- Thu thập một `callId` Voice và một `callId` Video sai sau F5; so `calls.media` trong DB, `GET /calls/:id`/`GET /calls/active`, URL và UI. Tách ca lỗi lịch sử khỏi màn gọi đang hoạt động trước khi sửa.
- UI nhận đầy đủ `media` từ response `acceptCall`/`getActiveCall`; trên recovery dùng giá trị BE. Nếu URL mâu thuẫn, cập nhật URL hiển thị sau khi xác minh, không khởi tạo lại cuộc gọi với media sai.
- BE thống nhất phân loại trạng thái cuối trên các đường bấm kết thúc, từ chối, timeout, ngắt kết nối và cron. Có thể giữ contract status cũ trong giai đoạn chuyển tiếp nhưng mapper phải dựa thêm vào `answeredAt` và `endReason`. Không lấy `durationSecs = 0` làm bằng chứng cuộc gọi chưa được trả lời.
- Sau commit trạng thái cuối, gửi một tín hiệu thay đổi lịch sử đến cả caller và callee; refetch khi reconnect/focus xử lý mất socket.

## 4. Call card trong timeline — đợt sau lịch sử

- Tạo một `CALL` event cho **mỗi** cuộc gọi đã ở trạng thái kết thúc, liên kết `calls.id` bằng `callId` unique. BE ghi nội bộ; không tái dùng API gửi tin của người dùng hoặc `clientMsgId` vì API đó đòi UUID.
- Migration thêm kind/DTO/mapper và điều chỉnh `messages_content_chk` cho sự kiện không có body. Ghi trạng thái cuối, event và cập nhật conversation trong cùng transaction; emit sau commit. Hai yêu cầu kết thúc đồng thời hoặc retry chỉ tạo một event.
- Event chỉ chứa `callId` và metadata cần render, tuyệt đối không lưu LiveKit token/connection details. Kết quả và tên hiển thị lấy từ `calls` cùng người xem hiện tại; xử lý khi thông tin người dùng đổi.
- Card có nút gọi lại và nhãn VI/EN. Không cho edit, forward, reaction hay Thu hồi như tin nhắn thường. Cho phép **Xóa ở phía tôi**; nếu người dùng xóa card, dùng trạng thái ẩn per-user thống nhất để card và cùng lượt trong lịch sử đều biến mất với người đó, không ảnh hưởng người kia.
- Call card mới có thể cập nhật preview/thứ tự hoạt động với token preview được dịch ở UI, nhưng không tự tăng unread tin nhắn. Backfill cuộc gọi cũ không được đẩy inbox hàng loạt hoặc tạo unread. Làm rõ cách giữ `lastMessageId`, `lastMessageAt`, search và pagination khi thêm event mới.
- Resync từ API xử lý socket bị lỡ. Nếu yêu cầu phát event bền vững ngay cả khi process chết sau commit, bổ sung transactional outbox; không coi `emit` sau commit là bảo đảm delivery.

## 5. Thu hồi, xóa cứng DB và dọn R2

### 5.1. Contract bắt buộc

| Thao tác | Quyền | Timeline/API | Database | R2 |
|---|---|---|---|---|
| Thu hồi / Xóa với mọi người | Người gửi theo quyền hiện hành | Tất cả người có quyền thấy tombstone, không lấy được nội dung | Xóa hàng nội dung; giữ tombstone tối thiểu ở bảng riêng nếu cần nhãn/điều hướng | Dọn object của tin đã thu hồi sau khi không còn bản hợp lệ nào tham chiếu |
| Xóa ở phía tôi | Người đang xem | Chỉ ẩn với người đó | Ghi trạng thái ẩn per-user | Không xóa |

- “Xóa cứng” ở đây nghĩa là **không còn body, story preview, attachment metadata hoặc hàng tin chứa nội dung trong `messages`**. Tombstone riêng chỉ giữ ID, conversation, vị trí thời gian, loại nội dung cần cho nhãn và thời điểm thu hồi. Nếu muốn không lưu cả metadata tombstone thì phải chấp nhận không còn nhãn “Đã gỡ” trong timeline sau reload; kế hoạch này chọn giữ nhãn.
- Trong transaction thu hồi: kiểm tra sender/membership/visibility; chặn nội dung qua API ngay; ghi tombstone và job cleanup; xóa nội dung/hàng tin; cập nhật preview/unread revision và dữ liệu ẩn per-user. Revoke retry phải idempotent theo message ID. Chỉ emit tombstone sau commit.
- **Migration phụ thuộc trước khi xóa:** `conversation_participants.history_boundary_message_id` đang `ON DELETE RESTRICT`. Chuyển boundary sang mốc ổn định độc lập hàng message (ví dụ tuple `createdAt,id`), backfill, đổi tất cả query quyền/timeline/unread và chứng minh fail-closed trước khi bỏ FK cũ. Rà cả reply target, `lastMessageId`, `lastReadMessageId`, reactions, message-hidden và preview. `replyToId` bị `SET NULL` không đủ nếu UI vẫn cần biết target đã bị gỡ.
- Commit BE `21ed48a` và các commit UI mới nhúng `replyTarget`/preview attachment ngay trong timeline response. Khi chuyển sang tombstone riêng, phải dựng reply preview an toàn từ tombstone cho đúng từng người xem, tuyệt đối không cấp lại URL file đã thu hồi; cập nhật cả đường response và đường realtime chỉ gửi phần chung.
- Xóa ở phía tôi vẫn dùng dấu ẩn per-user. Nếu trước đó người này đã ẩn tin, Thu hồi sau đó không được làm tombstone hiện lại với riêng họ; chuyển/mở rộng dấu ẩn để tồn tại sau khi hàng message bị xóa.

### 5.2. Vòng đời object

- Hiện Forward lấy lại `objectKey` của message nguồn. Đổi sang **copy-on-forward** với object riêng và tham chiếu riêng; object mới phải được xác nhận tồn tại trước khi commit bản Forward. Thao tác thất bại/retry phải dọn bản copy mồ côi.
- Trước khi bật purge cho tin cũ, backfill những key đang được nhiều message tham chiếu. Với key cũ còn shared, không xóa object khi vẫn còn tin hợp lệ; tạo bản copy cho các tham chiếu cần giữ và chỉ xóa nguồn sau khi xác minh. Đây là bước chặn bắt buộc, không xử lý bằng giả định “mỗi attachment một object”.
- Job dọn R2 ghi trong cùng transaction DB với Thu hồi, có unique key, trạng thái, số lần thử và lỗi cuối. Worker có lock, batch, retry/backoff và cảnh báo job tồn quá hạn. Object 404 được xem là đã dọn; lỗi R2 không làm khôi phục tin. Job hoàn tất chỉ sau khi đã xác minh kết quả xóa.
- Ngừng cấp presigned GET mới ngay khi thu hồi. URL đã cấp trước đó chỉ hết khả dụng sau khi object bị xóa; nếu phục vụ qua custom domain/CDN cache, purge cache tương ứng. Bổ sung quy tắc dọn upload mồ côi do presign/upload thành công nhưng không tạo message.
- Presigned PUT cũ có thể vẫn còn hiệu lực sau khi job xóa object và ghi lại cùng key. Chặn tái sử dụng key ở luồng ứng dụng, ghi hạn hiệu lực PUT cho job và quét/xóa xác nhận thêm sau hạn đó; kiểm thử ca upload đang bay khi Thu hồi. Không xem một lần `HEAD` trả 404 là bằng chứng vĩnh viễn nếu PUT cũ vẫn có thể hoàn tất.
- Không log nội dung tin, presigned URL hoặc secret trong job. Có chỉ số job pending/failed/age và đối chiếu DB–R2 định kỳ.

## 6. Thứ tự triển khai và cổng nghiệm thu

### Đợt A — Sửa lịch sử cuộc gọi và media (UI + BE nếu cần)

1. Test tái hiện bằng `callId`, phân loại media và outcome; sửa mapper/status/recovery.
2. Query lịch sử theo user, phân trang, loading/error, cập nhật sau call events; dùng chung một màn Calls.
3. Nhóm theo ngày, chi tiết bên phải, gọi lại bằng ID, VI/EN và mobile.

**Qua cổng khi:** Voice/Video và peer đúng sau F5; >50 lượt và ranh giới trang/ngày đúng; callback đúng người trùng tên; timeout/missed/rejected/completed chưa trả lời có nhãn đúng.

### Đợt B — Shell/panel (UI)

1. Trích layout/state thu gọn dùng chung; route Calls dùng cùng layout.
2. Kiểm tra Tin nhắn, Story, Cuộc gọi trên desktop; mobile đi theo danh sách/chi tiết.

**Qua cổng khi:** nút thu gọn có tác dụng ở mọi màn có nút, không làm mất nội dung đang chọn sau chuyển tab/route.

### Đợt C — Call card (BE + UI + migration)

1. Migration kind/`callId` unique/constraint, đường ghi terminal transaction, realtime/refetch.
2. Render card và nhãn per-viewer; triển khai ẩn per-user đồng nhất lịch sử và timeline.
3. Backfill có kiểm soát; không tạo unread hoặc đổi thứ tự inbox cũ.

**Qua cổng khi:** hai yêu cầu kết thúc đồng thời chỉ có một card; restart/mất socket rồi reload vẫn thấy card; không lộ token; backfill không làm inbox nhảy.

### Đợt D — Thu hồi thật (BE + UI + migration + R2)

1. Migration boundary và các tham chiếu phụ thuộc; backfill và test quyền lịch sử nhóm.
2. Copy-on-forward và tách object shared cũ; có kiểm tra trước khi bật xóa.
3. Tombstone, hard delete nội dung, cleanup job R2, retry/giám sát; UI xử lý tombstone/reply.
4. Bật theo cấu hình sau khi migration và kiểm tra dữ liệu cũ; theo dõi job tồn.

**Qua cổng khi:** Thu hồi xóa nội dung DB/R2 mà người khác không còn lấy được; Forward độc lập còn dùng được; Xóa ở phía tôi không xóa DB/R2; lịch sử nhóm vẫn fail-closed; mọi job cuối cùng đạt trạng thái hoàn tất hoặc báo lỗi có thể xử lý.

## 7. Ma trận kiểm thử tối thiểu

| Lĩnh vực | Ca bắt buộc |
|---|---|
| Call data | Profile tải chậm, đổi tài khoản, trùng tên, avatar, voice/video, F5 caller/callee, reconnect, socket bị lỡ, hai tab/popup. |
| Call outcome | Missed, cancelled, rejected, failed, completed trước/sau khi trả lời, trả lời dưới 1 giây, caller/callee kết thúc đồng thời, server restart trong lúc ringing. |
| History UI | 0/1/>50 lượt, nhiều trang cùng ngày, múi giờ và ranh giới ngày, chuyển VI/EN, tìm kiếm trong phạm vi đã công bố, gọi lại, lỗi mạng và thử lại. |
| Panel | Tin nhắn/Story/Cuộc gọi, thu gọn/mở lại, đổi route, desktop/mobile, keyboard và aria-expanded. |
| Call card | Exactly-once theo `callId`, thứ tự timeline/inbox, unread, preview, backfill, xóa phía tôi chỉ ở một user. |
| Thu hồi | Text/file/audio, reply tới tin đã gỡ, last message, unread, hide trước revoke, retry concurrent, boundary group, message không còn trong DB, R2 404 sau job. |
| Forward/R2 | Hai message dùng cùng key cũ, copy thất bại, delete thất bại rồi retry, object đã 404, URL GET/PUT cũ/CDN, upload đang bay khi Thu hồi, upload mồ côi. |

Chạy test unit và integration cho BE/UI; test e2e trên PostgreSQL + Redis + R2 test bucket, rồi migrate trên DB thử có dữ liệu cũ. Trước merge kiểm tra typecheck/lint/format/test và chụp số liệu job R2 còn pending. Không chạy migration hoặc xóa object trên dữ liệu thật trong bước lập kế hoạch.

## 8. Phụ thuộc, rủi ro và nguồn tham khảo

- **Phụ thuộc 1:** `CALL` event và tombstone đều ảnh hưởng schema `messages`/timeline. Chốt DTO, preview, pagination và migration thứ tự trước khi làm đợt C/D; không viết hai migration xung đột.
- **Phụ thuộc 2:** Không xóa hàng `messages` khi boundary còn FK `RESTRICT`; bỏ ràng buộc mà không có boundary độc lập sẽ làm sai quyền xem lịch sử.
- **Phụ thuộc 3:** R2 và PostgreSQL không có transaction chung. Quyền truy cập bị cắt ngay; xóa vật lý R2 qua job bền vững có retry, không hứa xóa đồng thời tuyệt đối.
- **Phụ thuộc 4:** `CopyObject` được R2 hỗ trợ nhưng việc copy phải có cleanup khi DB write thất bại. Trường hợp object đang dùng chung cần backfill trước purge.

Tham khảo: [TanStack Query keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys), [Signal Desktop schema](https://github.com/signalapp/Signal-Desktop/blob/main/DATABASE_SCHEMA.md) (tham khảo mô hình calls history và call-history event, không sao chép nghiệp vụ), [Cloudflare R2 S3 compatibility](https://developers.cloudflare.com/r2/api/s3/api/) (`CopyObject`/`DeleteObject`), [Cloudflare R2 consistency and cache](https://developers.cloudflare.com/r2/reference/consistency/).

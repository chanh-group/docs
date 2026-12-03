# Kế hoạch triển khai CallCard trong Message

> Trạng thái: Đặc tả thực thi, chưa triển khai  
> Ngày: 03/12/2026

## 1. Phạm vi và quyết định đã chốt

Đợt này làm lại CallCard của cuộc gọi 1:1 trong timeline Message theo bản phác thảo. CallCard tiếp tục hiển thị từ message hệ thống loại **CALL** đã lưu. Backend hiện ghi một marker cho mỗi cuộc gọi khi cuộc gọi kết thúc. Giữ dữ liệu và vị trí của marker cũ để lịch sử đã có tiếp tục hiển thị được.

- Người gọi nhìn thấy card bên phải, người nhận nhìn thấy card bên trái. Căn theo **message.fromMe**. Vị trí card thể hiện chiều cuộc gọi, nên phần nội dung chỉ hiển thị loại và kết quả.
- Card có hai dòng chữ bên trái. Dòng trên là **Gọi thoại** hoặc **Gọi video**. Dòng dưới là thời lượng hoặc trạng thái.
- Nút tròn bên phải dùng lại icon điện thoại hoặc camera của header hội thoại. Bấm nút sẽ gọi lại đúng loại cuộc gọi.
- **CallCardActionPill** có hai nút cạnh card là **Reaction** và **Ba chấm**. Menu ba chấm có đúng một mục **Xóa ở phía tôi / Delete for me**.
- Xóa cá nhân theo đúng nơi thao tác. Xóa CallCard trong **Message** chỉ ẩn card trong Message. Xóa mục trong **Calls** chỉ ẩn mục lịch sử trong Calls.
- Backend quyết định quyền reaction và trả trạng thái đã lưu. Frontend dùng phản hồi API và sự kiện realtime để đồng bộ reaction trên card.
- Phần 7 ghi yêu cầu đã thảo luận cho placeholder Group Call. Hạng mục này được triển khai cùng luồng Group Call, sau phần CallCard 1:1.

Đối chiếu hiện trạng qua [CallCard](../lemon-ui/src/features/call/components/CallCard.tsx), [MessageList](../lemon-ui/src/features/messaging/components/conversation/MessageList.tsx) và [CallPgRepository](../lemon-backend/src/domain/call/pg.ts).

## 2. Giao diện CallCard 1:1

### Bố cục và nút gọi lại

- Giữ dạng bubble gọn và timestamp của message. Card nhận dùng avatar người đối thoại theo bố cục hiện tại. Timestamp nằm dưới card, tách khỏi dòng thời lượng.
- Dùng lại **CallIcon** cho Voice và **Video01Icon** cho Video từ header hội thoại. Đặt icon trong nút tròn bên phải và dùng một icon duy nhất cho loại cuộc gọi. Chỉ nút này kích hoạt gọi lại khi người dùng bấm hoặc dùng bàn phím.
- Giữ **startCall** hiện có. Truyền conversation hiện tại, đúng media thoại/video của cuộc gọi cũ và thông tin người đối thoại. Đây là thao tác tạo cuộc gọi 1:1 mới.
- Tooltip và tên truy cập dùng bản dịch VI/EN, ví dụ **Gọi lại cho Alice / Call back Alice**. Dùng trạng thái focus nhìn thấy được và vùng bấm phù hợp trên cảm ứng.
- Nếu thiếu dữ liệu cuộc gọi, hiển thị **Không có thông tin cuộc gọi** và vô hiệu hóa nút gọi lại. Vô hiệu hóa nút trong lúc yêu cầu xóa card đang chờ. Khả năng reaction và xóa vẫn dựa trên message và quyền do API tương ứng kiểm tra.

Nguồn icon và hành vi hiện có nằm ở [ConversationHeader](../lemon-ui/src/features/messaging/components/conversation/ConversationHeader.tsx) và [CallCard](../lemon-ui/src/features/call/components/CallCard.tsx).

### Nội dung và màu theo kết quả

| Kết quả nhìn từ phía người xem | Màu | Dòng thứ hai |
| --- | --- | --- |
| Cuộc gọi đã kết nối và đã kết thúc | Xanh | Chỉ thời lượng, ví dụ **00:42** |
| Người nhận bỏ lỡ cuộc gọi | Đỏ | **Cuộc gọi nhỡ / Missed call** |
| Người gọi chờ hết thời gian và không được trả lời | Đỏ | **Không được trả lời / No answer** |
| Người gọi hủy trước khi kết nối | Đỏ | **Đã hủy / Cancelled** ở phía người gọi. Dùng **Cuộc gọi nhỡ** ở phía người nhận theo cách phân loại hiện có |
| Cuộc gọi bị từ chối | Đỏ | **Đã từ chối / Declined** |
| Cuộc gọi thất bại | Đỏ | **Thất bại / Failed** |
| Thiếu chi tiết cuộc gọi hoặc dữ liệu trạng thái ngoài dự kiến | Trung tính | Thông báo tương ứng. Chỉ hiện thời lượng khi có kết quả đã kết nối và đã kết thúc |

- Vị trí bubble thể hiện đến/đi. Dữ liệu chiều cuộc gọi chỉ dùng nội bộ để chọn nhãn ở các ca như **Cuộc gọi nhỡ** và **Không được trả lời**.
- Dùng thời lượng từ **durationSecs** trả về từ backend, định dạng **MM:SS**. Cuộc gọi đã kết nối dưới một giây có thể hiện **00:00**. Dòng này bỏ chữ **Thời lượng / Duration** và **Đã trả lời / Answered** theo bản phác thảo. Tên truy cập có thể ghi đầy đủ ý nghĩa của số.
- Dùng token màu theo theme cho kết quả và bảo đảm tương phản sáng/tối. Nhãn hoặc thời lượng vẫn luôn hiện để người dùng đọc được kết quả.
- Tận dụng các nhãn VI/EN và cách phân loại theo người xem hiện có. Nếu CallCard cần định dạng riêng, áp dụng ở tầng trình bày của card để các nhãn đang dùng trong tab Calls tiếp tục hoạt động theo quy ước của tab đó.

Đối chiếu [callOutcome và callOutcomeLabelKey](../lemon-ui/src/features/call/utils/history.ts).

## 3. CallCardActionPill và Delete for me

| Thành phần | Trách nhiệm |
| --- | --- |
| **MessageList** | Truyền **messageId**, handler reaction và xóa, cùng trạng thái pending hiện có cho nhánh render CallCard |
| **CallCard** | Render nội dung, bố cục theo **fromMe**, nút gọi lại, reaction chips và vị trí của action pill |
| **CallCardActionPill** | Mở emoji picker và menu ba chấm. Nhận **messageId**, **onReact**, **onDeleteForMe**, **pending/disabled** và **align** nếu cần căn dropdown |

- Dựng action pill riêng với danh sách thao tác cố định. Dùng chung icon, primitive dropdown và phần emoji picker/chip khi có thể tái sử dụng chúng độc lập. **MessageActionPill** hiện render mặc định một số mục như Forward và Pin, nên cấu hình bằng việc bỏ callback thôi sẽ chưa đủ.
- Đặt pill ở phía thoáng của bubble. Card bên trái đặt pill bên phải, card bên phải đặt pill bên trái. Hiện khi hover, khi focus bằng bàn phím và khi nhấn giữ trên cảm ứng. Giữ pill hiện trong lúc picker/menu đang mở. Tách thao tác của picker và menu khỏi nút gọi lại.
- Dùng bộ emoji của message thường. Hiển thị chip cạnh đáy card và số lượng theo quy ước hiện tại. Một reaction trên mỗi tài khoản cho một message. Chọn lại emoji đang dùng sẽ gỡ, chọn emoji khác sẽ thay thế.
- Menu ba chấm hiển thị một mục trực tiếp **Xóa ở phía tôi / Delete for me**. Chuyển nút xóa đang nằm cạnh timestamp vào menu. Danh sách thao tác này loại trừ Reply, Forward, Edit, Revoke for everyone, Copy, Pin và các thao tác tệp.
- Tái sử dụng **DELETE /api/messages/:messageId/for-me** và xử lý pending, lỗi, thử lại của message thường. Khi backend xác nhận, gỡ card khỏi timeline và đồng bộ các tab của cùng tài khoản qua **message:hidden**.
- Khi xóa trong Message, backend lưu trạng thái ẩn của **messageId** trong **message_hidden_for_users**. Cuộc gọi vẫn hiện trong tab Calls của tài khoản đó nếu mục lịch sử chưa được xóa riêng.
- Khi xóa trong Calls, backend lưu trạng thái ẩn của **callId** trong **call_history_hidden_for_users** qua **DELETE /api/calls/:id/history**. CallCard và reaction vẫn hiện trong Message nếu marker chưa được xóa riêng.
- Cả hai đường xóa chỉ ghi trạng thái cá nhân. Cuộc gọi và reaction đã lưu tiếp tục khả dụng cho những người còn quyền xem.

Đối chiếu [MessageActionPill](../lemon-ui/src/features/messaging/components/conversation/AttachmentActionMenu.tsx), [useDeleteMessageForMeMutation](../lemon-ui/src/features/messaging/hooks/useMessages.ts) và [bộ lọc lịch sử cuộc gọi](../lemon-backend/src/domain/call/pg.ts).

## 4. Backend là nguồn sự thật cho reaction

### 4.1 Quyền ghi reaction

Hiện **MessageService.reactToMessage()** và **MessagePgRepository.reactMessage()** đều từ chối **CALL**. Service đang kiểm tra riêng mốc lịch sử và trạng thái ẩn cá nhân trước khi gọi repository. Repository hiện kiểm tra message, membership và quan hệ 1:1 trong transaction.

Thực hiện theo hướng một quyết định cuối cùng trong **MessagePgRepository.reactMessage()**:

1. Đọc message và xác định hội thoại từ dữ liệu lưu trữ trong transaction. Cho phép **CALL** trong đường ghi reaction hiện có.
2. Kiểm tra hội thoại còn truy cập được, người dùng còn là thành viên, message nằm trong phạm vi lịch sử được phép xem, chưa bị ẩn với người dùng và còn là message hợp lệ để tương tác. Với 1:1, kiểm tra quan hệ được chấp nhận và trạng thái chặn theo rule hiện tại.
3. Chia sẻ điều kiện kiểm tra mốc lịch sử và ẩn cá nhân với logic visibility hiện có bằng helper có thể chạy trên cùng transaction. Giữ thứ tự khóa nhất quán với đường ẩn message và thay đổi membership. Đường ẩn hiện khóa conversation, rồi membership, rồi message. Rà thứ tự tương ứng của reaction trước khi bổ sung khóa để hai thao tác đồng thời có kết quả xác định.
4. Chỉ ghi thêm, đổi hoặc gỡ emoji khi đã qua các kiểm tra. Tái sử dụng bảng **message_reactions**, semantics toggle, API **POST /api/messages/:messageId/react** và rate limit hiện tại.
5. Trả về tổng hợp reaction đã lưu và ngữ cảnh tối thiểu để service chọn người nhận sự kiện. Bỏ kiểm tra loại **CALL** và các kiểm tra quyền reaction trùng ở service sau khi đã chuyển đủ điều kiện vào transaction. Giữ các mã lỗi đang được sử dụng cho message ẩn hoặc không tồn tại, mất membership, và quan hệ 1:1 không hợp lệ.

Các API chỉ cho phép xóa cá nhân và reaction đối với card theo thiết kế này. Giữ các điểm chặn **CALL** của Reply, Forward, Edit và Revoke, kể cả khi gọi API trực tiếp. Schema reaction hiện có đã liên kết theo **messageId**, đủ để dùng cho marker 1:1. Xóa mục trong Calls vẫn cho phép react từ CallCard còn hiển thị trong Message.

Đối chiếu [MessageService](../lemon-backend/src/domain/message/service.ts), [MessagePgRepository](../lemon-backend/src/domain/message/pg.ts), [MessageController](../lemon-backend/src/domain/message/controller.ts) và [quyền xem message](../lemon-backend/src/domain/conversation/pg.ts).

### 4.2 Realtime và trạng thái frontend

- Service phát **message:reaction** sau khi ghi thành công. Với **CALL**, lọc người nhận theo quyền xem message cho cả hội thoại 1:1 và nhóm. Dùng danh sách người nhận được backend xác định và phát qua phòng cá nhân. Danh sách rỗng đồng nghĩa với việc không có người nhận. Group message vẫn áp dụng mốc lịch sử theo thành viên.
- Hiện reaction 1:1 mặc định phát vào phòng hội thoại. Nhánh **CALL** cần dùng danh sách lọc để người đã **Delete for me** được loại khỏi người nhận. Trường hợp dùng realtime cho message thường tiếp tục được kiểm tra hồi quy.
- Dùng lại **useReactMessageMutation** và cache timeline hiện có. Cho người dùng thấy cập nhật ngay, lấy kết quả API/realtime để xác nhận, và hoàn tác hoặc đồng bộ lại khi API từ chối. Nếu card đã ẩn hoặc người dùng đã đổi phiên, một phản hồi đến muộn phải được bỏ qua ở UI.
- Khi quyền đã bị thu hồi trước lượt ghi, reaction bị từ chối và không có sự kiện mới. Nếu reaction ghi thành công trước thao tác ẩn, reaction vẫn tồn tại cho những người còn quyền xem. Khi phát sự kiện, lấy danh sách người xem hợp lệ theo trạng thái server lúc chọn người nhận. UI xử lý event reaction muộn mà không tái tạo marker đã ẩn.

Đối chiếu [RealtimeService](../lemon-backend/src/domain/realtime/service.ts) và [useReactMessageMutation](../lemon-ui/src/features/messaging/hooks/useMessages.ts).

### 4.3 Tách phạm vi ẩn của Message và Calls

- `notHiddenForUser()` và `isHiddenForUser()` trong [CallPgRepository](../lemon-backend/src/domain/call/pg.ts) hiện tính cả trạng thái ẩn marker. Giới hạn bộ lọc lịch sử Calls vào **call_history_hidden_for_users** ở danh sách tổng, danh sách theo hội thoại và API chi tiết phục vụ lịch sử. Giữ kiểm tra quyền tham gia cho truy vấn chi tiết.
- Timeline tiếp tục dùng **message_hidden_for_users** để lọc marker. Payload CallCard được lấy cùng message theo quyền xem timeline. Việc ẩn lịch sử ở Calls chỉ tác động lên bộ đọc lịch sử.
- Rà các đường cập nhật cache Calls khi xóa message trong [useMessages](../lemon-ui/src/features/messaging/hooks/useMessages.ts) và khi nhận **message:hidden** trong [CallContext](../lemon-ui/src/features/call/context/CallContext.tsx). Bỏ liên kết cập nhật Calls xuất phát riêng từ việc ẩn message. Vẫn dùng **message:hidden** cho các tab Message của cùng tài khoản.
- Dùng dữ liệu ẩn hiện có trong hai bảng. Sau khi triển khai, mục từng bị lọc khỏi Calls chỉ vì người dùng đã ẩn card trong Message sẽ hiện lại trong Calls. Các mục đã được xóa riêng trong Calls vẫn ẩn.

## 5. Thứ tự triển khai

| Đợt | Thay đổi | Điều kiện qua đợt |
| --- | --- | --- |
| 1. Quyền, realtime và phạm vi xóa ở backend | Gom quyền reaction vào transaction, cho phép **CALL**, lọc người nhận theo visibility, tách bộ lọc ẩn của Calls khỏi Message và cập nhật test cũ | Reaction hoạt động trên marker hợp lệ. Nhánh từ chối không ghi và không phát event. API mỗi nơi lọc theo đúng trạng thái ẩn cá nhân của nơi đó |
| 2. Bố cục CallCard | Cập nhật [CallCard.tsx](../lemon-ui/src/features/call/components/CallCard.tsx), format thời lượng, màu, icon gọi lại và bản dịch | Hai phía cuộc gọi đúng vị trí, mọi outcome hiển thị đúng, nút gọi lại dùng đúng media |
| 3. Action pill và timeline | Thêm **CallCardActionPill**, nối handlers từ [MessageList.tsx](../lemon-ui/src/features/messaging/components/conversation/MessageList.tsx), render chip, chuyển Delete for me vào menu và tách cập nhật cache khi xóa | Chọn emoji, gỡ/đổi reaction và xóa cá nhân hoạt động qua API hiện có. Menu có đúng một mục và xóa chỉ tác động nơi thao tác |
| 4. Kiểm thử và phát hành | Kiểm thử UI, API, realtime và hành vi lịch sử. Khi phát hành riêng từng phần, đưa backend lên trước frontend | UI mới gọi được reaction API ngay khi hiển thị picker cho CallCard |

## 6. Kiểm thử và tiêu chí nghiệm thu

| Nhóm | Ca cần kiểm thử |
| --- | --- |
| Hiển thị | Cùng một cuộc gọi hiện bên phải ở phía caller và bên trái ở phía callee. Cuộc gọi đã kết nối hiện thời lượng thuần, gồm cả **00:00** và **00:42**. Các trạng thái nhỡ, không trả lời, hủy, từ chối, thất bại có đúng nhãn và màu |
| Gọi lại | Icon thoại/camera khớp header và đúng media. Bấm icon gọi lại đúng hội thoại. Thiếu dữ liệu hoặc đang xóa thì nút bị khóa. Bấm picker, chip hoặc menu không kích hoạt gọi |
| Action pill | Hover, focus bàn phím và nhấn giữ đều truy cập được hai nút. Ba chấm có đúng **Delete for me** ở cả hai phía của hội thoại |
| Reaction | Hai tài khoản cùng nhìn thấy reaction sau khi ghi. Bấm lại cùng emoji để gỡ, bấm emoji khác để đổi. Kiểm tra optimistic rollback, reload và event đến muộn sau khi card bị ẩn |
| Xóa trong Message | Hai tab Message cùng tài khoản đều mất card. Mục trong Calls của chính tài khoản đó vẫn hiện sau khi tải lại và còn mở được từ lịch sử. Tài khoản còn lại vẫn thấy marker, reaction và lịch sử của mình |
| Xóa trong Calls | Mục lịch sử của người thao tác biến mất sau khi tải lại. Card và reaction vẫn thấy và thao tác được trong Message. Nếu người dùng xóa riêng ở cả hai nơi, mỗi nơi ẩn mục của mình. Tài khoản còn lại vẫn thấy cả hai |
| Dữ liệu ẩn đã có | Marker đã ẩn trong Message vẫn ẩn. Call từng chỉ bị ẩn gián tiếp do marker đã ẩn thì hiện trong Calls. Call đã bị ẩn riêng ở Calls vẫn ẩn |
| Quyền và lỗi | Card đã ẩn, người ngoài hội thoại, người đã rời/rejoin nhóm ngoài mốc lịch sử, tài khoản bị chặn hoặc mất quan hệ 1:1 và message mất hiệu lực đều bị từ chối theo quyền tương ứng. Reply, Forward, Edit và Revoke đối với **CALL** vẫn bị chặn qua API |
| Cạnh tranh và realtime | Trên PostgreSQL, kiểm tra có điều khiển thứ tự giữa reaction với Delete for me và thay đổi membership. Thử cả hai thứ tự commit. Kiểm tra sự kiện **CALL** đến người còn quyền xem và không đến người đã ẩn marker trước lúc xác định người nhận |
| Hồi quy | Reaction và action menu tin nhắn thường, marker cuộc gọi cũ và phân trang timeline, lịch sử Calls, dark mode và màn hình hẹp |

Mở rộng [CallCard.test.tsx](../lemon-ui/src/features/call/components/CallCard.test.tsx), [MessageList.test.tsx](../lemon-ui/src/features/messaging/components/conversation/MessageList.test.tsx), [useMessages.reaction.test.tsx](../lemon-ui/src/features/messaging/hooks/useMessages.reaction.test.tsx), [message service tests](../lemon-backend/test/unit/domain/message/service.spec.ts) và [message repository tests](../lemon-backend/test/unit/domain/message/pg.spec.ts). Bổ sung ca có transaction thật cho thao tác đồng thời vì mock repository chỉ kiểm tra được nhánh xử lý. Cập nhật ca E2E cũ đang kỳ vọng xóa card kéo theo ẩn lịch sử, cùng test bộ lọc repository tương ứng. [Call events E2E](../lemon-backend/test/e2e/call-events.e2e-spec.ts) · [Call repository tests](../lemon-backend/test/unit/domain/call/pg.spec.ts)

Chạy các test liên quan, lint và build UI. Chạy test Message/Call, typecheck và lint backend. Kiểm thử tay bằng hai tài khoản và nhiều tab để đối chiếu timeline, realtime và lịch sử.

## 7. Placeholder Group Call trong đợt riêng

Group Call dùng cùng ngôn ngữ giao diện của CallCard và có biến thể theo session. Backend hiện tạo marker 1:1 khi kết thúc và liên kết **messages.callId** với bảng **calls**. Thiết kế Group Call cần hợp đồng session và participant riêng trước khi dùng card sống trong timeline.

| Trạng thái | Nội dung và hành động của card nhóm |
| --- | --- |
| Vừa mở lời mời, đang chờ người tham gia | Hiện marker ngay khi backend tạo session. Thành viên có quyền có thể **Join** trong lúc chờ để phiên đạt tối thiểu hai người và chuyển sang hoạt động. Popup cuộc gọi đến là điểm vào bổ sung |
| Đang hoạt động | Hiện loại cuộc gọi, người khởi tạo, host hiện tại và số người đang tham gia. Có thể hiển thị avatar cùng số lượng, theo dữ liệu backend |
| Người xem chưa vào, đã từ chối hoặc bỏ lỡ | Hiện **Join** nếu backend vẫn xác nhận có quyền vào |
| Người xem từng vào và đã rời | Hiện **Join again** nếu session còn hoạt động và quyền tham gia còn hiệu lực |
| Người xem đang ở trong cuộc gọi | Hiện **Open call** hoặc trạng thái **In call** |
| Session đã kết thúc | Cùng marker chuyển thành bản tóm tắt và hiện thời lượng hoặc kết quả. Mọi đường Join/Rejoin của session này dừng tại backend |

- Mỗi session có một marker ổn định. Khi participant vào, rời, reconnect hoặc host thay đổi, cập nhật trạng thái của cùng card theo realtime. Khi mở lại nhóm hoặc kết nối lại, lấy snapshot từ backend. Dùng timestamp tạo marker ổn định để card giữ vị trí trong timeline.
- **Join / Join again** nhắm vào đúng session hiện tại. Backend kiểm tra trạng thái session, tư cách thành viên hiện tại và danh sách người được mời ban đầu trước khi cấp quyền kết nối. Chỉ tính là đã vào sau khi kết nối media thành công. Giữ token kết nối ở đường cấp token cho người tham gia, ngoài payload message và sự kiện timeline.
- Khi host rời và phiên còn đủ người, chọn người đã Accept sớm nhất trong số người đã vào thành công và còn tham gia. Host cũ vào lại với vai trò participant. Nếu mất kết nối, chờ thời gian reconnect trước khi áp dụng quy tắc rời. Chỉ áp dụng ngưỡng kết thúc dưới hai người sau khi phiên đã hoạt động và thao tác rời đã có hiệu lực. Card kết thúc ngay khi backend xác nhận phiên kết thúc.
- **Delete for me** là thao tác trên marker, độc lập với **Leave** và **End call for everyone**. Trước khi áp dụng cho placeholder đang hoạt động, đặc tả Group Call cần xác định điểm vào lại dành cho người đã ẩn card, cùng thời điểm bật reaction cho card đang hoạt động.
- Realtime của placeholder dùng quyền xem lịch sử nhóm và membership hiện tại. Quyền nhìn thấy marker và quyền nhận token tham gia là hai kiểm tra riêng.

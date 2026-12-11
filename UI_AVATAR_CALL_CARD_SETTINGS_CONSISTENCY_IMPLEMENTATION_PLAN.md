# Kế hoạch chuẩn hóa Avatar, CallCard và icon Settings

> Trạng thái: Đã được yêu cầu triển khai; đã hoàn tất mã nguồn và kiểm chứng local. Báo cáo ở mục 12.
>
> Ngày khảo sát: 11/12/2026 — Asia/Bangkok.
>
> Nhánh UI đã tạo: `fix/message-callcard-settings-consistency`.
>
> Base UI: `main` tại `3cda8375d781a86894af3078e48c0497a5d81594`.
>
> Các mục 1–11 lưu phương án khảo sát và tiêu chí thực thi. Mục 12 ghi kết quả thực tế, gồm giới hạn kiểm thử; UI đã chia commit/push và mở [PR #76](https://github.com/chanh-group/lemon-ui/pull/76); tài liệu/bằng chứng có nhánh riêng để review.

## 1. Mục tiêu và phạm vi

Thực hiện đồng bộ bốn hạng mục trên UI:

1. Chuẩn hóa toàn bộ avatar theo một quy chuẩn kích thước, typography và fallback.
2. Đồng nhất nguồn dữ liệu và vị trí avatar giữa tin nhắn thường với CallCard, bao gồm người khởi tạo cuộc gọi nhóm.
3. Cho Group Call kế thừa phần trình bày của Direct CallCard; giữ đúng các hành động gọi lại, Join và Return.
4. Bổ sung icon Expand/Collapse còn thiếu ở Settings bằng khả năng hiện có của `SideNav`.

Phạm vi avatar mở rộng ra toàn UI, gồm Messages, info nhóm, danh sách bạn bè/hội thoại, Calls, màn gọi, Stories và Settings/Profile. Không chỉ sửa những vị trí đã xuất hiện trong ảnh.

Dự kiến chỉ cần thay đổi UI. Không thay API, schema DB, quyền reaction, cách lưu lịch sử, HOST election, deadline reconnect hoặc lifecycle cuộc gọi. Nếu lúc triển khai phát hiện payload thiếu thông tin bắt buộc, ghi nhận chính xác hợp đồng bị thiếu để xem xét riêng; không tự tạo thêm request cho từng avatar/card hoặc suy luận thay BE.

Tài liệu này kế thừa các quyết định nghiệp vụ trong [CALL_CARD_IMPLEMENTATION_PLAN.md](./CALL_CARD_IMPLEMENTATION_PLAN.md). Phần quy chuẩn avatar toàn UI và trình bày Group Call dưới đây là đề xuất cần xem xét, không phải tính năng đã triển khai.

## 2. Kết quả khảo sát và nguyên nhân

### 2.1. Avatar dùng chung component nhưng chưa có quy chuẩn kích thước chung

Đã tìm thấy **33 vị trí JSX sử dụng `UserAvatar` trong 20 file nguồn**, không tính test. Wrapper `Avatar` ở phần bạn bè cũng trả về `UserAvatar`; số nơi hiển thị thực tế lớn hơn số vị trí JSX vì có danh sách lặp và wrapper.

Nguồn chính:

- [UserAvatar](../lemon-ui/src/components/common/UserAvatar.tsx).
- [Avatar primitive](../lemon-ui/src/components/ui/avatar.tsx).
- [Hàm initials và màu avatar](../lemon-ui/src/lib/avatar.ts).
- [Loader ảnh nhóm](../lemon-ui/src/lib/avatar-loader.ts).

Hiện trạng:

- Khung mặc định `size-11`, nhưng fallback luôn dùng `text-3.25`, tương đương 13px.
- Nhiều consumer đổi kích thước khung bằng `className`, nhưng chữ không đổi theo.
- Một số màn dùng `fallbackClassName` để tự đặt cỡ chữ, tạo nhiều quy tắc riêng.
- Đặt `text-2xl` trên khung ngoài không điều khiển được fallback có typography riêng bên trong.
- Bo góc khung và fallback đang được truyền riêng; cần tránh khung bo vuông nhưng fallback vẫn theo bán kính khác.

Các ví dụ đã xác minh:

| Vị trí | Hiện trạng | Hệ quả |
| --- | --- | --- |
| Members trong info nhóm | Khung 32px, chữ mặc định 13px | Chữ lớn so với avatar như ảnh báo lỗi |
| CallCard | Khung 28px, chữ mặc định 13px | Khác tin nhắn thường có chữ 10px |
| Group incoming call | Khung 96px, chữ mặc định 13px | Chữ quá nhỏ so với khung |
| Avatar info hội thoại | Khung 80px, `text-2xl` đặt ở root | Chữ fallback vẫn theo quy tắc bên trong |
| Participant tile Group Call | Khung dùng `clamp`, chữ cố định | Tỷ lệ chữ thay đổi theo chiều cao viewport |
| Profile, Settings, Direct Call | Từng nơi tự ghi đè typography | Cùng kích thước chưa chắc cùng format |

### 2.2. Avatar của Message và CallCard lệch cả kiểu dáng lẫn dữ liệu

Nguồn: [MessageList](../lemon-ui/src/features/messaging/components/conversation/MessageList.tsx), [ConversationView](../lemon-ui/src/features/messaging/components/conversation/ConversationView.tsx), [message mapper](../lemon-ui/src/features/conversation/utils/chat.mapper.ts).

- Message thường dùng avatar 28px, fallback 10px, khoảng cách 10px; avatar xuất hiện ở cuối cụm tin cùng người gửi.
- CallCard dùng avatar 28px, fallback mặc định 13px, khoảng cách 8px.
- CallCard đặt avatar trong hàng `items-end` chứa cả bubble, reaction và timestamp. Reaction hoặc footer cao lên sẽ làm vị trí avatar thay đổi so với bubble.
- Message thường đang dùng `mt-auto mb-4`, cũng phụ thuộc cấu trúc footer; cần thống nhất bằng bố cục rõ ràng thay vì sao chép khoảng bù này sang CallCard.
- Message thường ưu tiên `msg.senderAvatarUrl`; CallCard chỉ nhận `peerName/peerAvatar` từ thông tin hội thoại.
- Trong group, thông tin hội thoại có thể là tên/ảnh nhóm. Dùng thông tin đó làm avatar người gửi CallCard sẽ nhận diện sai người khởi tạo.
- Biểu thức `msg.senderAvatarUrl ?? senderAvatarUrl` ở Message thường cũng có thể rơi về ảnh nhóm khi người gửi không có ảnh; cần xử lý cùng đợt.

Mapper đã cung cấp `sender`, `senderId`, `senderAvatarUrl` cho `ChatMessage`. Trước hết tái sử dụng dữ liệu này, không bổ sung API chỉ để hiển thị avatar.

### 2.3. Direct và Group đang dùng chung CallCard nhưng có hai cách trình bày

Nguồn: [CallCard](../lemon-ui/src/features/call/components/CallCard.tsx).

- Direct dùng dòng kết quả chung: thời lượng xanh khi kết nối, nhãn đỏ cho cuộc gọi không thành công.
- Group bị tách khỏi phần tính outcome của Direct.
- Group có chiều rộng riêng `w-72` và dòng xám riêng: đang gọi/số người hoặc “Cuộc gọi đã kết thúc · thời lượng”.
- Các phần chung như icon Voice/Video, reaction, timestamp và `CallCardActionPill` đã có sẵn, cần tiếp tục tái sử dụng.

Khác biệt dữ liệu quan trọng:

- [CallMessageDetails](../lemon-ui/src/features/messaging/types/message.types.ts) của Group chứa summary.
- [GroupCallSummary](../lemon-ui/src/features/call/types/group-call.types.ts) có kết quả chung của cuộc gọi nhưng không có đầy đủ roster, `myState` và `joinEligibility`.
- [callOutcome](../lemon-ui/src/features/call/utils/history.ts) xử lý Group bằng snapshot đầy đủ. Không ép summary thành snapshot hoặc DirectCallDetails để tái sử dụng hàm này.

### 2.4. Settings chưa yêu cầu SideNav hiển thị icon

Nguồn: [SettingsView](../lemon-ui/src/features/settings/components/SettingsView.tsx), [SideNav](../lemon-ui/src/features/shell/components/SideNav.tsx).

`SideNav` đã có hai chế độ:

1. Có `onToggleSidebar`: render button có hành vi thu gọn/mở rộng.
2. Chỉ có `showSidebarIcon`: render icon trang trí để đồng nhất rail.

Settings hiện không truyền cả hai. New Chat và Story Archive đã sử dụng chế độ chỉ hiển thị icon.

## 3. Thiết kế đề xuất: Avatar thống nhất toàn UI

### 3.1. Một nơi quyết định kích thước và chữ

Mở rộng `UserAvatar` để kích thước avatar đồng thời quyết định cỡ chữ fallback và bán kính bo vuông. Consumer không tự ghép `size-*` với `fallbackClassName="text-*"`.

Hợp đồng sử dụng đề xuất:

- Kích thước cố định chọn qua prop `size` từ tập giá trị được hỗ trợ; mặc định 44px để giữ kích thước mặc định hiện tại.
- Hỗ trợ cấu hình responsive có base và các breakpoint thực sự đang dùng, hiện chủ yếu là `sm`.
- Có cấu hình dùng chung cho participant tile hiện dùng `clamp(2.25rem, 10vh, 5rem)`; kích thước và chữ cùng responsive.
- `className` dành cho layout, ring, shadow và trạng thái; không dùng để ghi đè kích thước/typography tại các consumer đã chuyển đổi.
- Chốt kiểu TypeScript và tên cấu hình khi triển khai, nhưng phải đáp ứng hợp đồng trên, không phân tích chuỗi Tailwind để đoán kích thước.

Giải pháp ưu tiên là tập token/CSS variables được quản lý tại component hoặc file style dành cho avatar. Width/height và font-size lấy từ cùng cấu hình. Các lớp responsive cần khai báo tĩnh để build CSS nhận diện được.

Không dùng `ResizeObserver`, đọc kích thước DOM hoặc JavaScript theo dõi viewport chỉ để căn cỡ chữ. Không sinh lớp Tailwind động từ số và không để từng màn tự tính font-size.

### 3.2. Bảng kích thước đề xuất

Đây là bảng để duyệt hình thức trước khi triển khai. Cỡ chữ lấy tỷ lệ gần một phần ba đường kính, làm tròn theo token để avatar nhỏ dễ đọc.

| Khung | Chữ fallback | Ngữ cảnh chính |
| --- | --- | --- |
| 28px | 10px | Message, CallCard, typing |
| 32px | 11px | Members trong info group |
| 36px | 12px | Thêm thành viên, forward, người xem/reaction story |
| 40px | 13px | Header hội thoại, Story Viewer, participant nhỏ |
| 44px | 14px | Inbox, danh sách bạn bè, Calls, danh sách Stories |
| 48px | 16px | Settings account, local preview, participant responsive |
| 56px | 18px | Avatar ở màn tạo Story |
| 64px | 21px | Local preview Direct Video ở breakpoint lớn hơn |
| 80px | 26px | Info hội thoại, preview tạo group |
| 96px | 32px | Incoming call, Profile trên viewport nhỏ |
| 112px | 36px | Profile/preview ảnh đại diện |
| 128px | 42px | Direct Call stage trên viewport nhỏ |
| 160px | 52px | Direct Voice stage trên viewport lớn |
| 176px | 56px | Direct Video stage trên viewport lớn |
| 36–80px theo `clamp` | Khoảng 12–26px theo cùng kích thước | Participant tile/local placeholder Group Call |

Giữ các đường kính và breakpoint có ý nghĩa hiện tại; chuẩn hóa typography theo bảng. Không đưa mọi avatar về cùng một kích thước.

### 3.3. Format chung và biến thể hợp lệ

- Cùng font của ứng dụng, độ đậm chung `font-bold`, chữ căn giữa cả hai chiều, line-height gọn.
- Tiếp tục dùng `initials()` và `avatarColor()`; không thay thuật toán chữ viết tắt hoặc màu theo tên trong đợt này.
- Ảnh dùng `object-cover`; loading, lỗi ảnh và fallback tiếp tục đi qua `UserAvatar`/`useAvatarSrc`.
- Giữ thời gian chờ fallback và cơ chế tải/release blob của avatar nhóm.
- Cá nhân mặc định hình tròn; avatar đại diện group giữ biến thể bo vuông tại những ngữ cảnh hiện dùng. Members luôn là avatar cá nhân.
- Root, image và fallback phải cùng shape; fallback không có bán kính riêng làm lệch khỏi root.
- Ring story, ring đang nói, online badge, shadow và trạng thái disabled vẫn do ngữ cảnh quản lý, không ghi đè typography.
- Loại bỏ các override cỡ chữ/màu fallback rải rác sau khi rà đủ call site. Nếu prop override không còn consumer hợp lệ thì thu hẹp/xóa prop thay vì để lại hai cách cấu hình song song.
- Avatar ảnh thật và avatar chữ phải có cùng khung và căn vị trí; đổi ảnh thành fallback không làm nhảy layout.

### 3.4. Danh sách chuyển đổi bắt buộc

Các đường dẫn dưới đây tính từ `lemon-ui/`. Số vị trí là baseline khảo sát, cần rà lại khi bắt đầu triển khai nếu main thay đổi.

| File | Số vị trí `UserAvatar` | Yêu cầu |
| --- | ---: | --- |
| `src/features/call/components/CallCard.tsx` | 1 | 28px/10px, dữ liệu người gửi và căn bubble chung |
| `src/features/call/components/CallScreen/GroupCallScreen.tsx` | 2 | Cấu hình clamp và 40→48px responsive |
| `src/features/call/components/CallScreen/GroupParticipantTile.tsx` | 1 | Cấu hình clamp đồng bộ chữ |
| `src/features/call/components/CallScreen/VideoCallStage.tsx` | 2 | 128→176px và 48→64px responsive |
| `src/features/call/components/CallScreen/VoiceCallStage.tsx` | 1 | 128→160px responsive |
| `src/features/call/components/CallsView.tsx` | 2 | 44px, giữ grouping và thao tác lịch sử |
| `src/features/call/components/GroupIncomingCallModal.tsx` | 1 | 96px, thống nhất fallback lớn |
| `src/features/call/components/IncomingCallModal.tsx` | 1 | 96px cùng format Group incoming |
| `src/features/friend/components/GroupWizard.tsx` | 1 | Preview group 80px |
| `src/features/friend/components/kit.tsx` | 1 | Wrapper 44px cho bạn bè, requests, search, New Call và các bước wizard |
| `src/features/messaging/components/conversation/ConversationHeader.tsx` | 2 | 40px, giữ ring story và biến thể group |
| `src/features/messaging/components/conversation/ConversationInfoPanel.tsx` | 4 | Hai avatar info 80px, Members 32px, thêm thành viên 36px |
| `src/features/messaging/components/conversation/ForwardMessageModal.tsx` | 1 | 36px, giữ lựa chọn đích forward |
| `src/features/messaging/components/conversation/MessageList.tsx` | 1 | 28px/10px, nguồn người gửi và căn bubble chung |
| `src/features/messaging/components/conversation/TypingIndicator.tsx` | 1 | 28px/10px, giữ hành vi typing group hiện tại |
| `src/features/settings/components/ProfileSettings.tsx` | 2 | 96→112px và preview 112px |
| `src/features/settings/components/SettingsView.tsx` | 1 | 48px |
| `src/features/shell/components/MiddlePanel.tsx` | 3 | 44px cho hội thoại và Stories, giữ ring |
| `src/features/story/components/StoriesCreateView.tsx` | 2 | 56px và 44px |
| `src/features/story/components/StoryViewer.tsx` | 3 | 40px và hai danh sách 36px |
| **Tổng** | **33** | **20 file nguồn** |

Sau chuyển đổi, tìm lại `UserAvatar`, `AvatarFallback`, `AvatarImage`, `initials`, `avatarColor`, `fallbackClassName` và các avatar dựng thủ công. Chỉ xử lý phần đại diện người/nhóm, không coi thumbnail media hoặc icon hành động hình tròn là avatar.

## 4. Nguồn dữ liệu và bố cục avatar Message/CallCard

### 4.1. Tách người gửi khỏi đối tượng gọi lại

CallCard cần nhận rõ hai nhóm dữ liệu:

| Dữ liệu | Dùng cho |
| --- | --- |
| Người gửi/khởi tạo: ID, tên, ảnh | Avatar và nhãn người gửi trong timeline |
| Hội thoại/đối phương: conversation ID, tên, ảnh | Tham số gọi lại, tên đối tượng của hành động |

Không chỉ đổi `peerName/peerAvatar` thành tên/ảnh người gửi tại tất cả chỗ dùng. Cách đó có thể sửa avatar nhưng làm sai thông tin đối tượng gọi lại ở card outgoing.

Quy tắc nguồn:

1. Ưu tiên dữ liệu `sender`/`senderId`/`senderAvatarUrl` đã được mapper trả về.
2. Với Direct Chat, khi thông tin người gửi bị thiếu và xác định được đó là đối phương, được dùng tên/ảnh đối phương làm fallback.
3. Với Group Chat, không dùng tên/ảnh group làm fallback cho cá nhân. Thiếu ảnh thì dùng initials theo tên người gửi; thiếu cả tên thì dùng nhãn người dùng chưa xác định đã có hoặc bổ sung bản dịch chung.
4. Phân biệt ảnh `null` đã xác định là không có ảnh với `undefined` chưa có dữ liệu; không để `??` vô tình đổi ảnh người sang ảnh nhóm.
5. Nếu chỉ có thông tin người gọi từ snapshot đã có trong store, chỉ dùng khi ID khớp. Không lấy người đầu tiên trong roster hoặc tạo request mới cho mỗi message.
6. Vị trí trái/phải tiếp tục theo `message.fromMe`; không đổi theo HOST hiện tại hoặc trạng thái tham gia.

Đưa quy tắc chọn người gửi vào helper nhỏ dùng chung cho Message và CallCard nếu việc đó loại bỏ logic trùng. Tên helper quyết định theo cấu trúc repository khi triển khai; không tạo một tầng profile store mới.

### 4.2. Một bố cục căn avatar theo bubble

Đề xuất cấu trúc hàng tin nhận:

```text
[Avatar] [Bubble nội dung] [Action pill khi hiện]
         [Reaction]
         [Timestamp / trạng thái]
```

Avatar căn đáy với bubble, không căn đáy toàn bộ cột reaction và timestamp.

- Message và CallCard dùng cùng kích thước 28px/10px, cùng khoảng cách cột avatar, đề xuất 10px theo Message hiện tại.
- Message thường vẫn chỉ hiện avatar ở tin cuối của một cụm; các tin trước giữ spacer cùng chiều rộng.
- CallCard vẫn là message tách cụm như hiện tại, không gộp vào chuỗi text liên tiếp.
- Người gửi hiện tại không có avatar bên trái và tiếp tục căn phải.
- Reaction nhiều dòng, trạng thái xóa pending, dòng tên người gửi group hoặc nội dung dài không làm avatar đổi điểm căn với bubble.
- Tái sử dụng `UserAvatar` và một wrapper/layout nhỏ nếu cần. Không trích xuất toàn bộ `MessageList` thành framework layout hoặc viết lại virtualizer.
- Khi chiều cao row thay đổi, bảo đảm virtualizer đo lại như cơ chế hiện có; kiểm tra lịch sử tải thêm và vị trí scroll.

Với group, thống nhất nhãn tên người gửi CallCard với cách Message thường đang hiển thị; avatar là người khởi tạo marker, không đổi theo người đang là HOST sau chuyển quyền.

## 5. CallCard Direct/Group dùng một phần trình bày

### 5.1. Kiến trúc

Tiếp tục có một `CallCard` render trong timeline. Phần khác biệt nằm ở dữ liệu trình bày và hành động, không có hai bộ JSX/CSS hoàn chỉnh cho Direct và Group.

Tách phần tính nội dung thành helper thuần nếu đủ phức tạp, ví dụ chuẩn bị loại media, nội dung dòng hai, tone và hành động. Không đưa React/provider hoặc API request vào helper thuần.

- Direct tiếp tục tái sử dụng `callOutcome` và `callOutcomeLabelKey` với kiểu dữ liệu đúng.
- Group summary có quy tắc kết quả chung riêng; không cast thành `GroupCallSnapshot` hoặc DirectCallDetails.
- Nếu cần chia sẻ hàm định dạng thời lượng, rà hàm hiện có rồi tái sử dụng hoặc chuẩn hóa ở vị trí dùng chung phù hợp, tránh thêm nhiều formatter tương đương.
- Chỉ số tham gia và trạng thái mở/kết thúc lấy từ summary BE/realtime. Store chỉ bổ sung thông tin tham gia khi đã có snapshot tương ứng.

### 5.2. Phần hình thức dùng chung

- Giữ tiêu đề Voice/Video với màu chữ chính trung tính theo Direct hiện tại.
- Dòng hai dùng cùng font-size, line-height, tabular numbers và khoảng cách.
- Cuộc gọi đã kết nối rồi kết thúc hiển thị **chỉ thời lượng xanh**, không thêm chữ “Duration” hoặc tiền tố “Cuộc gọi đã kết thúc ·”. Giữ nhãn hỗ trợ screen reader.
- CallCard Direct và Group dùng cùng quy tắc chiều rộng responsive; loại bỏ chiều rộng riêng `isGroup && w-72`.
- Đề xuất dùng khung gọn của Direct làm chuẩn, với min-width theo container và max-width hiện có. Không đặt lại chiều rộng Group cố định ở nơi khác; nhãn dài được xuống dòng phù hợp.
- Cùng padding, bo góc incoming/outgoing, nút icon tròn, hover/focus, loading opacity, action pill, reaction và timestamp.
- Giữ vùng bấm nút hiện có khoảng 44px; chỉ nút gọi kích hoạt hành động gọi, reaction/menu không kích hoạt gọi.
- Không hiển thị thêm hướng đến/đi bằng chữ hoặc icon trong nội dung card.

### 5.3. Bảng kết quả Group đề xuất

Xét `COMPLETED` và mốc kết nối trước khi suy diễn kết quả. Quy tắc dưới đây mô tả **cuộc gọi nhóm nói chung**, không phải trạng thái riêng từng người xem.

| Dữ liệu BE | Dòng hai | Tone |
| --- | --- | --- |
| `GROUP_INIT` / `GROUP_ACTIVE` | Trạng thái đang mở và số người từ `joinedCount` | Trung tính |
| `COMPLETED`, `answeredAt` có giá trị | Chỉ `durationSecs` đã format | Xanh |
| `COMPLETED`, chưa kết nối, `CANCELLED_BEFORE_ACTIVE` | Nhãn cuộc gọi bị hủy | Đỏ |
| `COMPLETED`, chưa kết nối, `NO_ANSWER_TIMEOUT` | Nhãn không có người trả lời | Đỏ |
| `COMPLETED`, chưa kết nối, `SYSTEM_FAILURE` | Nhãn cuộc gọi lỗi | Đỏ |
| `COMPLETED`, chưa kết nối, lý do khác | Nhãn kết thúc chung, không gán nhỡ/từ chối cá nhân | Trung tính |
| Thiếu dữ liệu call | Nhãn không có thông tin cuộc gọi | Trung tính; vô hiệu hóa gọi |

Ràng buộc:

- `answeredAt` của Group nói rằng cuộc gọi đã hoạt động, không chứng minh người đang xem đã tham gia.
- `durationSecs = 0` vẫn hiển thị `00:00` nếu `answeredAt` có giá trị.
- Không dùng `durationSecs > 0` làm điều kiện kết nối.
- Khi có `answeredAt`, ưu tiên dòng thời lượng như Direct; không tự tạo thêm nhãn lỗi chồng lên thời lượng trong đợt chuẩn hóa này.
- `INSUFFICIENT_PARTICIPANTS`, `HOST_ENDED`, `GROUP_DISBANDED`, `MAX_DURATION` không tự biến thành “nhỡ/từ chối” của người xem.
- Nếu sau này cần trạng thái nhỡ/từ chối theo từng thành viên, cần hợp đồng BE phù hợp; không lấy kết quả chung để thay thế.

### 5.4. Giữ luồng thao tác hiện có

| Loại | Hành động |
| --- | --- |
| Direct | `startCall` với đúng conversation, media và đối phương |
| Group đang mở, chưa tham gia | Đi qua `groupCall.open` để Join vào đúng call ID |
| Group đang mở, đã tham gia | Nhãn Return; provider xử lý focus/resume như hiện tại |
| Group đã kết thúc | Yêu cầu gọi nhóm mới qua provider; provider tiếp tục xử lý nếu nhóm đã có cuộc gọi mới đang mở |

- Không thay logic chọn popup, khóa controller, dedupe Start, reconnect hoặc chuyển HOST.
- `joinEligibility` chỉ được dùng từ snapshot BE đã có. UI không tự tính quyền tham gia từ `joinedCount` hoặc vai trò quản trị viên.
- Provider vẫn xử lý busy, focus popup và lỗi theo luồng hiện có; không bypass API kiểm tra quyền.
- Nếu thiếu provider cho Group, không để nút trông khả dụng nhưng bấm không làm gì; dùng trạng thái không khả dụng nhất quán.
- `CallCardActionPill` giữ reaction và đúng một mục **Delete for me**. Không thêm Forward, Edit, Revoke hoặc Delete for everyone.
- Xóa trong Message chỉ ảnh hưởng Message; không thay nội dung tab Calls.
- Giữ guard không phục hồi card đã ẩn, đồng bộ timeline liên tiếp và bảo vệ khi đổi phiên tài khoản.

## 6. Settings: chỉ bổ sung icon theo thiết kế đã thảo luận

Truyền `showSidebarIcon` vào `SideNav` của Settings như New Chat và Story Archive.

- Dùng đúng icon, màu, kích thước và vị trí rail hiện có.
- Đây là chế độ **hiển thị icon**, không thêm chức năng thu gọn danh mục/form Settings.
- Không gắn một button không có tác dụng; tiếp tục dùng chế độ icon trang trí hiện có của `SideNav`.
- Desktop có icon; mobile tiếp tục dùng thanh điều hướng và nút quay lại hiện tại.
- Không đổi layout cột, trạng thái section, dữ liệu form, nội dung Profile/Security/Appearance/Notifications hoặc hành vi quay lại.

Nếu muốn một nút Expand/Collapse có chức năng thực tế ở Settings, đó là quyết định mở rộng phạm vi và cần duyệt lại trước khi thực hiện.

## 7. Thứ tự triển khai và nhóm commit dự kiến

Chưa thực hiện các bước dưới đây cho tới khi phương án được xem xét.

### Bước 0 — Đồng bộ baseline

1. Kiểm tra working tree UI/docs và các thay đổi của người dùng.
2. Fetch remote và pull main mới nhất trước khi tạo thêm nhánh. Với nhánh UI đã tạo, tích hợp main theo quy trình repository nếu main thay đổi.
3. Đối chiếu lại danh sách avatar, summary Group và tests ở HEAD mới; ghi SHA thực thi thực tế.
4. Đọc hướng dẫn repository nếu có thêm `AGENTS.md` trước khi sửa.

### Bước 1 — Hạ tầng avatar chung

1. Bổ sung contract kích thước, bảng token và cấu hình responsive/clamp dùng chung.
2. Đảm bảo root, image, fallback cùng kích thước/shape và typography đúng cấu hình.
3. Giữ loader/fallback/image lifecycle và accessibility hiện tại.
4. Thêm test có ý nghĩa cho contract fixed size, responsive và fallback, không snapshot hàng loạt toàn bộ className.

Commit dự kiến: `refactor(avatar): centralize sizing and fallback typography`.

### Bước 2 — Chuyển toàn bộ consumer avatar

1. Chuyển đủ 33 vị trí và kiểm tra các màn dùng wrapper.
2. Bỏ override kích thước/chữ cũ; giữ ring, shadow, online và speaking state.
3. Kiểm tra Members 32px và incoming Group 96px làm hai đối chứng avatar nhỏ/lớn.
4. Rà lại usage để tránh còn cấu hình cũ song song; chỉ điều chỉnh test khi hành vi mong đợi thực sự đổi.

Commit dự kiến: `refactor(ui): apply shared avatar format across features`.

### Bước 3 — Avatar trong timeline

1. Tách dữ liệu người gửi khỏi đối tượng gọi lại.
2. Đồng nhất fallback dữ liệu giữa Message và CallCard; sửa tình huống dùng nhầm avatar group.
3. Căn avatar theo bubble; giữ reaction/timestamp ở phần dưới và giữ grouping/virtualization.
4. Thêm regression test người gửi group không có ảnh, tin nhận/gửi và reaction nhiều dòng.

Commit dự kiến: `fix(chat): align message and call card sender avatars`.

### Bước 4 — Presentation CallCard

1. Dùng một layout cho Direct và Group.
2. Bổ sung phép chuyển Group summary thành nội dung/tone theo bảng đã duyệt.
3. Giữ dispatch gọi lại/Join/Return và `CallCardActionPill`.
4. Bổ sung tests cho dữ liệu Group, boundary duration và hành động; không chỉ kiểm tra màu/class.

Commit dự kiến: `fix(call): unify direct and group call card presentation`.

### Bước 5 — Settings và kiểm chứng tổng

1. Bổ sung icon Settings bằng `showSidebarIcon`.
2. Kiểm chứng desktop/mobile, navigation và form state.
3. Chạy kiểm tra tự động và browser smoke theo mục 8–9; sửa lỗi được phát hiện trong phạm vi.
4. Ghi kết quả thật, ảnh so sánh và SHA vào báo cáo triển khai/PR.

Commit dự kiến: `fix(settings): restore shared sidebar icon`.

Tests đi cùng commit của thay đổi tương ứng. Có thể điều chỉnh ranh giới commit theo dependency thực tế; không gộp tất cả thành một commit và không push/tạo PR trong giai đoạn chỉ xem xét kế hoạch này.

## 8. Kiểm thử tự động khi triển khai

### 8.1. Avatar

- Kích thước 28/32/44/96px thể hiện cỡ chữ đúng bảng đã duyệt.
- Kích thước thay đổi theo breakpoint/clamp kéo theo typography; kiểm tra layout thực trên browser vì DOM test không tính đầy đủ responsive CSS.
- Tên một từ, tên tiếng Việt, khoảng trắng, tên trống/null, tên dài; giữ quy tắc initials hiện tại.
- Không ảnh, ảnh hợp lệ, ảnh lỗi, ảnh đang tải, đổi `src` và avatar nhóm cần xác thực.
- Bo tròn/bo vuông nhất quán giữa image và fallback.
- Ring story/speaking/online và preview upload vẫn đúng; không phát sinh request lặp hoặc rò blob do thay component key.

### 8.2. Nguồn người gửi và bố cục Message

- Direct incoming dùng đúng người gửi; outgoing vẫn đúng đối phương khi gọi lại.
- Group có hai thành viên khác nhau liên tiếp: tên/ảnh theo đúng sender ID.
- Sender có tên nhưng ảnh null: hiện initials người đó, không hiện ảnh group.
- Sender thiếu dữ liệu: fallback an toàn theo ngữ cảnh; không nhận nhầm người dùng/nhóm khác.
- Avatar Message và CallCard cùng kích thước/chữ; CallCard có hoặc không có reaction đều căn theo bubble.
- Tin thường đầu/giữa/cuối cụm giữ spacer và chỉ hiện avatar ở cuối cụm.
- Card vẫn tách cụm; scroll, tìm tin và tải lịch sử không mất vị trí hoặc chồng row.

### 8.3. CallCard

- Direct Voice/Video: duration xanh, missed/cancelled/rejected/failed đỏ, ongoing trung tính.
- Group Voice/Video: đang mở, đã kết nối/kết thúc, chưa kết nối bị hủy, hết thời gian không có người trả lời, lỗi và kết thúc chung chưa xác định.
- `answeredAt` có giá trị và duration bằng 0; duration nhiều phút/giờ không bị cắt nội dung hoặc tự reset số phút.
- Không diễn giải một người chưa tham gia là đã tham gia chỉ vì group có duration.
- Từ group summary thiếu roster vẫn render được, không đọc `roster.find` hoặc crash do ép kiểu.
- Callback Direct đúng media/đối phương; Join/Return đúng call ID, start nhóm qua provider, pending/thiếu dữ liệu/thiếu provider có trạng thái phù hợp.
- Reaction/menu/long press không kích hoạt gọi; menu chỉ có Delete for me.
- Xóa card, nhận event đồng thời, đổi tài khoản và tải lại lịch sử không làm card đã ẩn xuất hiện lại.

Ưu tiên mở rộng các suite hiện có: `UserAvatar.test.tsx`, `avatar-loader.test.tsx`, `CallCard.test.tsx`, `MessageList.test.ts[x]`, `ConversationInfoPanel.test.tsx`, `TypingIndicator.test.tsx` và các regression Group/timeline hiện có. Tạo suite Settings nhỏ nếu cần kiểm chứng việc sử dụng đúng chế độ SideNav; không viết một test chỉ phản chiếu literal prop.

### 8.4. Lệnh kiểm tra

Chạy tại repo UI sau khi code hoàn tất, dùng phiên bản Bun được repository khai báo:

```sh
bun run test
bun run test:contract-parser
bun run contract:parity ../lemon-backend
bun run lint
bun run fmt:check
bun run build
git diff --check
```

Đảm bảo nguồn BE dùng để kiểm tra parity được ghi rõ SHA. Chỉ công bố tests/build/CI đạt khi có kết quả của HEAD thực thi, không dùng lại số lượng test từ PR trước.

## 9. Browser smoke và bằng chứng nghiệm thu

| Nhóm màn | Kịch bản cần xem |
| --- | --- |
| Direct Message | Tin nhận/gửi, text ngắn/dài, CallCard cạnh text, Voice/Video, reaction nhiều chip |
| Group Message | Hai người gọi/gửi khác nhau, sender không có ảnh, chuyển HOST không đổi avatar marker |
| Info nhóm | Danh sách Members thu gọn/mở rộng; ảnh thật và initials; thêm thành viên; avatar group lớn |
| Calls | Danh sách và chi tiết, avatar đúng format, xóa mục vẫn giữ màn theo hành vi đã sửa |
| Incoming/call screen | Direct/Group incoming; Voice/Video không có video track; participant tile và local preview |
| Friends/New Chat | Contacts, Groups, requests, tìm người, New Call và Group Wizard |
| Stories | List, tạo story, viewer, người xem/reaction; ring và ảnh đại diện còn đúng |
| Settings/Profile | Icon rail, account avatar, profile preview/upload; chuyển section và quay lại |

Viewport tối thiểu: desktop khoảng 1280×800; mobile khoảng 390×844; kiểm tra ngay trước/sau breakpoint `sm` thực tế của project và màn gọi có chiều cao thấp. Không suy đoán breakpoint chỉ từ tên; đối chiếu cấu hình CSS khi triển khai.

Kiểm tra light/dark, bàn phím và focus, zoom 200%, tên dài và nhãn VI/EN. Dùng dữ liệu có ảnh hợp lệ, ảnh lỗi và không ảnh; không chỉ chụp trường hợp thuận lợi.

Bằng chứng cần lưu trong báo cáo triển khai:

- Ảnh cùng một người ở Message/CallCard/Members để đối chiếu hình thức.
- Ảnh Direct và Group CallCard ở trạng thái đã kết nối/kết thúc.
- Ảnh avatar nhỏ/lớn và responsive ở màn gọi.
- Ảnh Settings desktop có icon và mobile còn navigation đúng.
- Kết quả console/network nếu có lỗi; ghi rõ phần chỉ mock/test tự động và phần thực sự đã kiểm thử với media/server.

Không tạo cuộc gọi thật hoặc thay đổi dữ liệu tài khoản người khác chỉ để chụp ảnh. Dùng tài khoản/dữ liệu thử nghiệm phù hợp cho smoke có thao tác.

## 10. Tiêu chí nghiệm thu

- [ ] Quy chuẩn avatar được xem xét, gồm bảng kích thước/chữ và cách xử lý responsive.
- [ ] Cả 33 vị trí baseline cùng các consumer mới phát sinh đã được rà và chuyển về format chung.
- [ ] Members 32px có typography theo quy chuẩn; avatar lớn không còn chữ mặc định quá nhỏ.
- [ ] Không còn override cỡ chữ avatar tùy tiện tại từng màn.
- [ ] Message và CallCard dùng đúng cá nhân; không fallback sang ảnh group cho người gửi.
- [ ] Avatar căn bubble ổn định khi có reaction, timestamp và trạng thái pending.
- [ ] Direct/Group CallCard dùng chung phần trình bày, không còn chiều rộng riêng theo loại call.
- [ ] Group đã kết nối/kết thúc hiển thị thời lượng xanh; kết quả chưa kết nối theo bảng đã duyệt.
- [ ] Trạng thái cá nhân không bị suy ra từ kết quả chung của Group.
- [ ] Callback/Join/Return, quyền BE, reaction và Delete for me giữ đúng nghiệp vụ.
- [ ] Settings có icon desktop theo chế độ trang trí đã nêu; form/navigation không bị ảnh hưởng.
- [ ] Các kiểm tra tự động và browser smoke phù hợp đều có kết quả tại đúng HEAD thực thi.
- [ ] Báo cáo ghi rõ giới hạn kiểm thử, SHA, dữ liệu BE/parity và kết quả CI nếu đã mở PR.

## 11. Các điểm cần xem xét trước khi bắt đầu

1. **Tỷ lệ chữ avatar:** đề xuất bảng mục 3.2, giữ độ đậm hiện tại và chuẩn hóa cỡ chữ theo khung.
2. **Nội dung Group CallCard:** đề xuất dùng kết quả chung theo mục 5.3; cuộc gọi đã kết nối/kết thúc chỉ hiện duration xanh, không dùng nhãn cá nhân khi summary không đủ dữ liệu.
3. **Chiều rộng CallCard:** đề xuất dùng quy tắc gọn responsive của Direct cho cả hai, không ép mọi trạng thái thành cùng một chiều rộng cố định.
4. **Settings:** đề xuất chỉ hiện icon theo cách New Chat/Archive đang dùng; chức năng collapse thật chưa nằm trong phạm vi.

Người dùng đã yêu cầu thực thi phương án. Kết quả triển khai và các kiểm chứng thực tế được ghi riêng dưới đây; không dùng các checkbox kế hoạch làm bằng chứng đã kiểm thử mọi màn với dịch vụ thật.

## 12. Kết quả thực thi local — 11/12/2026

### 12.1. Các thay đổi đã thực hiện

- Nhánh UI: `fix/message-callcard-settings-consistency`, base vẫn là `3cda8375d781a86894af3078e48c0497a5d81594` sau khi fetch lại main.
- Thêm `avatarSizes.ts`: bảng typography theo đường kính đã duyệt, responsive `{ base, sm }` và preset `call-tile` dùng CSS clamp. `UserAvatar` dùng CSS variables cho kích thước/chữ; không theo dõi viewport bằng JavaScript.
- Avatar ảnh và fallback cùng shape; giữ loader ảnh nhóm, màu theo tên, thuật toán initials và vòng story/speaking hiện có.
- Chuyển đủ 33 vị trí baseline sang contract mới. Hiện còn 32 vị trí JSX trực tiếp vì hai avatar trong Message/CallCard được gom qua một `MessageSenderAvatar` dùng chung. Không còn override `fallbackClassName` rải rác.
- Thêm `resolveMessageSender`: tách danh tính người gửi khỏi đối tượng gọi lại; phân biệt ảnh null với thiếu dữ liệu; group không lấy ảnh/tên hội thoại để thay cho cá nhân.
- Message giữ cách tách cụm hiện có; avatar gắn vào wrapper của bubble, có spacer riêng. CallCard dùng cùng avatar và khoảng cách, không căn avatar theo reaction/footer.
- Thêm `callCardPresentation` xử lý Group summary đúng kiểu dữ liệu, không cần roster và không ép kiểu snapshot. Direct/Group dùng chung layout; Group đã kết nối/kết thúc chỉ hiển thị duration xanh. Group đang mở giữ banner trung tính; kết quả chưa kết nối theo bảng mục 5.3.
- Đưa formatter duration vào utils dùng chung và re-export từ đường import cũ để giữ consumer màn gọi.
- Giữ callback Direct, Join/Return/start qua provider Group, reaction và Delete for me. Group không có provider hoặc đang pending không có nút gọi khả dụng giả.
- Settings dùng `showSidebarIcon`, giữ chế độ icon trang trí như New Chat/Archive.
- Không thay code BE, API, DB, quyền hoặc lifecycle cuộc gọi.

### 12.2. Kiểm chứng tự động

| Kiểm tra | Kết quả |
| --- | --- |
| Full suite bàn giao: `bun run test`, Bun **1.4.2** theo `.bun-version` | **103 file / 780 tests passed**; chạy mặc định, không giới hạn worker |
| Full coverage: `bun run test:cov`, Bun **1.4.2** | **103 file / 780 tests passed**; có lcov cho kiểm tra coverage |
| Contract parser, xác nhận thêm bằng `node --test --test-isolation=none` | **34/34 tests passed** |
| `bun run contract:parity ../lemon-backend` | Passed, BE `8775a281a97a5303a12c4ca1e24f86183d8d01f1` |
| `bun run lint` | Passed |
| `bun run fmt:check` | Passed |
| TypeScript và production build cuối | Passed (`tsc -b && vite build`); Bun **1.4.2**, bundling 25.54s. CSS production có đủ rule kích thước và typography responsive của avatar |
| `git diff --check` | Passed |

Lượt full suite đầu chạy cùng build có một test countdown có sẵn của `ForgotPasswordWizard` không tìm được nút `Resend in`. Test này pass khi chạy riêng (7/7), full suite pass sau khi giới hạn worker, và full suite cuối sau khi bổ sung regression tests cũng pass 780/780. Lượt kiểm thử trước khi tạo PR sau đó đã chạy lại chế độ mặc định (không giới hạn worker), đạt 780/780 trên cả Bun đang cài 1.4.5 và Bun 1.4.2 theo repository; coverage trên Bun 1.4.2 cũng đạt 780/780. Không sửa code/test Forgot Password trong đợt này; đây là giới hạn ổn định của lượt chạy đầu, không công bố lượt đó là pass.

Tests bổ sung tập trung vào typography fixed/responsive/clamp, dữ liệu người gửi group, grouping avatar, kết quả Group không có roster, duration bằng 0 và trên một giờ, hành động Join/Return/start, menu reaction/Delete for me, và navigation/form draft Settings.

### 12.3. Chrome smoke

Chạy Google Chrome headless với component thật và CSS Tailwind thực tế trong fixture tạm. Fixture dùng dữ liệu người dùng/cuộc gọi giả, stub các hook dịch vụ/provider để tránh gọi server; không thay source production để phục vụ fixture.

Đã kiểm chứng:

- Toàn bộ token avatar từ 28px đến 176px; ảnh data URL tải thành công và ảnh lỗi chuyển về initials.
- Responsive ngay trước/sau breakpoint 639/640px; khung và chữ đổi cùng nhau, shape fallback khớp root.
- Preset participant tile ở chiều cao 300/800/1000px.
- Message và CallCard: avatar 28px/10px, bám đáy bubble khi không reaction và khi reaction xuống nhiều dòng.
- Direct/Group outgoing có cùng chiều rộng với cùng nội dung; không còn chiều rộng Group riêng.
- Tên người gửi rất dài, viewport 280/390/639/640/1280px và boundary overflow tương ứng ConversationView. Smoke không thay đổi cách bố trí action bar text vốn có ở viewport rất hẹp.
- Callback Direct truyền đúng đối tượng hội thoại; Group Join/start đi qua provider đúng intent.
- Light/dark, tăng cỡ chữ root lên 200%, nhãn VI/EN và không có lỗi JavaScript trong lượt smoke cuối.
- Info nhóm thực tế với cache đã seed: Members dùng avatar **32px/11px**, danh sách thu gọn 3 người và mở đủ 5 người; kiểm tra desktop 1280px/mobile 390px, không phát sinh request dịch vụ.
- Settings: icon rail desktop hiện diện, không có button toggle giả; mobile giữ thanh điều hướng hiện có. Profile thật render với dữ liệu fixture; thao tác lưu profile không được chạy.

Bằng chứng:

- [Ảnh desktop](./assets/avatar-callcard-settings/desktop.png).
- [Ảnh mobile dark](./assets/avatar-callcard-settings/mobile-dark.png).
- [Ảnh Settings desktop](./assets/avatar-callcard-settings/settings-desktop.png).
- [Số đo Chrome và hành động ghi nhận](./assets/avatar-callcard-settings/report.json).
- [Info nhóm desktop](./assets/avatar-callcard-settings/group-info-desktop.png).
- [Info nhóm mobile](./assets/avatar-callcard-settings/group-info-mobile.png).
- [Kết quả kiểm chứng Info nhóm](./assets/avatar-callcard-settings/info-report.json).

### 12.4. Giới hạn và trạng thái bàn giao

- Full suite bao gồm regression hiện có của Info, Stories, Calls và Group lifecycle; không xem đó là browser smoke đầy đủ trên mọi trang với tài khoản thật.
- Chưa chạy media nhiều người, SMTP/S3/LiveKit, upload/lưu profile hoặc cuộc gọi thật trên môi trường triển khai.
- UI đã chia thành ba commit và push lên [PR #76](https://github.com/chanh-group/lemon-ui/pull/76):
  - `a391ade` — chuẩn hóa avatar và chuyển các consumer; snapshot commit riêng đã được kiểm tra TypeScript.
  - `62de0d9` — danh tính người gửi, bố cục timeline và Direct/Group CallCard.
  - `7fd26fd` — icon Settings và regression navigation/form draft.
- HEAD UI được bàn giao: `7fd26fd4edec1746568ad825699dcf4d795ede7a`. Working tree UI sạch; không thay code BE.
- [CI PR #76](https://github.com/chanh-group/lemon-ui/actions/runs/48732403963) được khởi chạy trên HEAD này. Trạng thái cuối xem tại checks của PR; không coi kết quả local là kết quả CI. Job Sonar được cấu hình repository tự bỏ qua trong lượt này.
- Tài liệu được tách commit kế hoạch và commit báo cáo/bằng chứng trên nhánh `docs/avatar-callcard-settings-consistency`.

# Kế hoạch gửi OTP từ BE NestJS trên Render

> Trạng thái 02/12/2026: mã BE/UI đã triển khai và kiểm thử tự động cục bộ trên `feat/render-otp-email-api`; cần cấu hình domain/API key Resend và kiểm tra gửi email thật trên Render. Phạm vi là chuyển cách gửi email OTP và sửa thông báo liên quan; giữ luồng yêu cầu lại mã hiện tại.

Luồng Quên mật khẩu trong đợt tích hợp này là luồng tại thời điểm tách nhánh. Luồng ba bước và nút Gửi lại ngay tại bước xác minh OTP được triển khai theo [kế hoạch Forgot Password](./FORGOT_PASSWORD_THREE_STEP_IMPLEMENTATION_PLAN.md).

## 1. Mục tiêu và quyết định sản phẩm

- BE gửi được OTP khi chạy trên Render Free bằng email API qua HTTPS. Render Free chặn SMTP outbound ở cổng 25, 465 và 587; email API dùng HTTPS/443. Xem [quy định của Render](https://render.com/articles/can-i-send-email-over-smtp-from-render).
- Màn hình đăng ký dùng **nút Resend đã có**. Màn hình quên mật khẩu tiếp tục cho quay lại bước nhập email để yêu cầu mã mới; không bổ sung nút ở bước nhập mã trong đợt này.
- Mỗi yêu cầu gửi lại tạo **OTP mới**, làm mã trước đó hết hiệu lực. Không đổi: 6 chữ số, TTL 2 phút, nút Resend chờ 60 giây, tối đa 5 lần nhập sai cho mỗi mã.
- Không thêm hàng đợi Redis, worker hay cơ chế tự gửi lại email. BE gọi nhà cung cấp ngay trong request và chờ kết quả tiếp nhận. Phản hồi được nhà cung cấp chấp nhận **không bảo đảm** thư đã vào hộp thư người nhận.

## 2. Hiện trạng đã đối chiếu

| Thành phần | Hiện trạng | Việc cần làm |
| --- | --- | --- |
| `lemon-backend/src/utils/mail/service.ts` | `sendOtp()` trả về sau khi đưa email vào `PQueue` trong bộ nhớ; hàng đợi đầy và hết retry có thể bỏ email. Chế độ `log-only` cũng hoàn tất như gửi thành công. | OTP phải chờ email API trả lời; không báo thành công giả trên môi trường deploy. |
| `lemon-backend/src/domain/auth/service.ts` | Đăng ký và quên mật khẩu lưu mã vào Redis trước khi gọi `sendOtp()`. Mỗi lần yêu cầu tạo mã mới. | Giữ hành vi mã mới; xử lý kết quả email API và trường hợp kết quả không xác định. |
| `lemon-backend/src/utils/cache/constants.ts` và `lemon-ui/src/config/constants.ts` | TTL OTP là 120 giây; FE dùng 60 giây cho Resend và 5 lần nhập sai. | Giữ nguyên các giá trị. |
| `lemon-ui/src/features/auth/components/signup/SignupWizard.tsx` | Đã có nút Resend; gửi lại thành công khởi động lại bộ đếm 2 phút. | Giữ luồng; chỉnh thông báo để người dùng biết chỉ mã mới nhất có hiệu lực. |
| `lemon-ui/src/features/auth/components/forgot/ResetPasswordStep.tsx` | Không có nút Resend tại bước nhập mã; có thể quay lại bước email. | Giữ cách yêu cầu lại hiện tại. |

## 3. Thiết kế BE

### 3.1. Cấu hình và transport

1. Chọn một nhà cung cấp có email API qua HTTPS, đề xuất Resend. Tạo API key và xác minh domain gửi theo [hướng dẫn Resend](https://resend.com/docs/send-with-nodejs).
2. Đặt API key và địa chỉ người gửi trong biến môi trường **BE** của Render; không đưa vào UI, log hoặc response. Cập nhật hướng dẫn cấu hình và biến môi trường mẫu bằng tên biến nhất quán.
3. `MailService` tiếp tục là điểm gửi email của NestJS. Dùng lại `renderOtpEmail()` và nội dung VI/EN; chỉ đổi transport cho môi trường Render. Nếu cần giữ SMTP/Mailpit ở local, chọn transport bằng cấu hình rõ ràng, không suy diễn từ việc có/không có một biến môi trường.
4. Ở môi trường deploy, thiếu cấu hình hoặc cấu hình không hợp lệ phải bị phát hiện khi khởi động. Không dùng `log-only mode` cho OTP production. Kiểm tra cả trường `error` mà SDK trả về, không chỉ bắt exception.
5. Đặt timeout hữu hạn cho request tới nhà cung cấp. Không tự retry bằng cách tạo mã khác trong cùng request. Nếu HTTP client/SDK có retry, mọi retry của **cùng yêu cầu** phải dùng cùng nội dung và idempotency key để tránh gửi trùng; việc người dùng bấm Resend là yêu cầu mới. [Resend hỗ trợ idempotency key](https://resend.com/changelog/idempotency-keys).

### 3.2. Quy tắc phản hồi và lỗi

| Trường hợp | BE/UI cần làm |
| --- | --- |
| Nhà cung cấp xác nhận đã nhận yêu cầu gửi | Hoàn tất request; UI chuyển sang bước nhập OTP và hiển thị thông báo chung. |
| Thiếu hoặc sai cấu hình tĩnh khi khởi động | Từ chối khởi động BE để không phục vụ yêu cầu OTP bằng transport lỗi. |
| Nhà cung cấp từ chối trong lúc chạy, kể cả lỗi xác thực | Ghi lỗi theo mã trạng thái và cảnh báo vận hành; phản hồi công khai chung. Trả lỗi chỉ cho email đủ điều kiện sẽ làm lộ trạng thái tài khoản. Kiểm thử gửi email thật sau deploy để phát hiện khóa API/domain chưa đúng. |
| Timeout, không rõ nhà cung cấp đã nhận yêu cầu chưa | Trả phản hồi chung để UI mở bước nhập mã, vì email có thể vẫn đến; ghi nhận trạng thái không chắc chắn ở BE. Không tự gửi thêm mã trong cùng request. Nếu không nhận thư, người dùng yêu cầu mã mới bằng thao tác hiện có. |
| Nhà cung cấp từ chối riêng một địa chỉ | Ghi log/cảnh báo nội bộ; giữ phản hồi công khai chung để không tiết lộ trạng thái tài khoản. Đây là giới hạn của phương án tối giản: nút yêu cầu lại không khắc phục được địa chỉ luôn bị từ chối. |
| Email cũ đến sau email của lần Resend | Chỉ OTP mới nhất còn hiệu lực. UI nêu rõ quy tắc này bằng VI/EN. |

**Quyền riêng tư:** Hai endpoint hiện trả phản hồi chung khi email không đủ điều kiện nhận OTP (đã có tài khoản trong đăng ký, hoặc không có tài khoản trong quên mật khẩu). Giữ hành vi chống dò tài khoản đó. Trong cấu trúc endpoint hiện tại, BE chỉ gọi nhà cung cấp cho email đủ điều kiện; vì thế trả 503 theo lỗi nhà cung cấp lúc chạy sẽ trở thành kênh dò tài khoản. Quyết định triển khai: cấu hình thiếu được chặn khi khởi động; mọi lỗi gửi lúc chạy được ghi nhận ở BE và giữ phản hồi chung. Điều này có nghĩa response công khai **không xác nhận** provider đã nhận email trong mọi trường hợp. Thông báo UI phải diễn đạt ở mức **đã tiếp nhận yêu cầu**, không khẳng định đã gửi thành công.

**Ranh giới thời gian:** BE lưu OTP trước khi gọi email API, nên TTL 120 giây bắt đầu trước khi UI thấy request thành công. Giữ nguyên giá trị 2 phút, nhưng giới hạn timeout gửi ngắn và kiểm tra độ lệch hiển thị; nếu cần độ chính xác tuyệt đối, bổ sung thời điểm hết hạn vào response một cách không làm lộ trạng thái tài khoản. Không âm thầm kéo dài TTL để bù cho email đến chậm.

### 3.3. Các hành vi được giữ

- `request-otp` và `forgot-password/otp` tiếp tục dùng các endpoint hiện có; không yêu cầu UI chuyển sang API mới.
- Resend tạo mã mới, đặt lại TTL và số lần nhập sai của **mã mới** như hiện nay. Nếu người dùng giữ email cũ, mã đó có thể không còn dùng được.
- Giữ giới hạn tần suất theo IP/email ở BE. Đánh giá riêng việc giới hạn theo email hiện là 3 yêu cầu/giờ khi kiểm thử gửi lại; không thay đổi ngầm trong PR transport.

## 4. Công việc ở UI

1. Giữ nút Resend và đồng hồ đếm ngược hiện tại ở bước đăng ký. Chỉ bắt đầu lại 2 phút khi yêu cầu mã mới thành công theo phản hồi của BE.
2. Giữ cách quay lại bước email ở quên mật khẩu. Không thêm nút Resend tại `ResetPasswordStep`.
3. Chỉnh thông báo VI/EN ở nơi gửi và nhập mã: thông báo việc **yêu cầu gửi đã được tiếp nhận**, hướng dẫn kiểm tra hộp thư/thư rác, và ghi rõ **chỉ mã gửi gần nhất có hiệu lực**. Không mô tả email đã vào inbox.
4. Khi BE trả lỗi gửi rõ ràng, giữ người dùng ở bước hiện tại, hiển thị lỗi dịch được và cho thử lại theo giới hạn BE. Nếu BE trả kết quả không chắc chắn, UI vẫn cho nhập mã có thể đã được gửi và dùng thao tác yêu cầu lại hiện có nếu không nhận thư.

## 5. Kiểm thử

### Tự động

- **BE MailService:** nhà cung cấp chấp nhận, trả `error` trong response, throw exception, timeout, thiếu cấu hình, API key sai; OTP không dùng hàng đợi `PQueue` để báo thành công trước kết quả. Không để lộ bí mật trong log.
- **BE AuthService/controller:** đăng ký và quên mật khẩu tạo OTP mới mỗi lần yêu cầu; mã cũ không hợp lệ sau Resend; TTL vẫn 120 giây; giới hạn 5 lần nhập sai và rate limit không đổi; phản hồi không tiết lộ trạng thái tài khoản.
- **UI:** nút Resend hiện có hoạt động sau 60 giây; thành công khởi động lại bộ đếm 2 phút; lỗi không hiện toast thành công; hướng dẫn mã mới nhất và thông báo lỗi đủ VI/EN; luồng quên mật khẩu vẫn yêu cầu lại qua bước email.

### Trên môi trường Render

1. Kiểm tra domain gửi đã xác minh và các biến môi trường của BE. Gửi OTP đăng ký và quên mật khẩu đến email thử nghiệm thật; xác minh cả text và HTML của VI/EN.
2. Kiểm tra Resend sau 60 giây: mã mới dùng được, mã cũ bị từ chối; thử trường hợp email cũ đến muộn.
3. Thử thiếu API key, provider từ chối và timeout có kiểm soát; kiểm tra response, UI và log. Xác nhận không còn tình huống Render chặn SMTP nhưng BE vẫn báo gửi thành công.
4. Chạy bộ test, lint, typecheck của BE/UI sau thay đổi; đối chiếu các giá trị 120 giây, 60 giây, 5 lần và 6 chữ số trước khi deploy.

## 6. Tiêu chí hoàn thành

- OTP được gửi từ BE NestJS trên Render qua HTTPS; secret chỉ tồn tại ở BE.
- Kết quả gửi của nhà cung cấp không còn bị che bởi hàng đợi trong bộ nhớ hoặc `log-only mode` trên deploy.
- Người dùng tiếp tục dùng đúng nút Resend đang có ở đăng ký hoặc quay lại bước email ở quên mật khẩu; không đổi độ dài mã, TTL, cooldown hay số lần nhập sai.
- Phản hồi lỗi và bản dịch VI/EN rõ ràng; luồng đăng ký/quên mật khẩu không làm lộ trạng thái tài khoản.

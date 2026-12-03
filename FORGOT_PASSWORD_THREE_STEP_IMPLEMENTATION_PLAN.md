# LemonChat — Kế hoạch chuẩn hóa Forgot Password thành 3 bước

> Đã triển khai trên `feat/forgot-password-three-step` ở UI và backend.
>
> Ngày khảo sát: 03/12/2026
>
> Phạm vi: chuẩn hóa flow Forgot Password theo mô hình “Nhập email → Verify OTP → Reset Password”, tương tự Signup.

## 1. Mục tiêu

Đưa Forgot Password từ flow UI hiện tại gồm 2 bước sang flow rõ ràng gồm 3 bước:

~~~text
1. Nhập email
2. Xác minh OTP
3. Đặt lại mật khẩu
~~~

Mục tiêu cụ thể:

- Người dùng không nhìn thấy form mật khẩu trước khi OTP hợp lệ.
- OTP được xác minh ở một bước độc lập, có trạng thái lỗi, resend và countdown rõ ràng.
- Backend vẫn kiểm tra lại và consume OTP ở request reset cuối cùng.
- Không phá vỡ anti-enumeration, TTL, rate limit OTP, revoke session và các quy tắc bảo mật hiện có.
- Tài liệu, API collection và test phản ánh cùng một flow.

## 2. Kết luận khảo sát hiện trạng

### 2.1. Frontend hiện tại

Flow hiện tại là:

~~~text
email → reset
~~~

Trong đó bước reset chứa đồng thời:

- OTP.
- Mật khẩu mới.
- Xác nhận mật khẩu.

Các điểm liên quan:

| Thành phần | Hiện trạng | Tác động |
|---|---|---|
| lemon-ui/src/domain/auth/types.ts | ForgotStep = email \| reset | Không có state OTP riêng |
| ForgotPasswordWizard.tsx | Gửi OTP xong chuyển thẳng sang reset | Không có verify OTP độc lập |
| ResetPasswordStep.tsx | Chứa cả OTP và password fields | UX sai so với Signup |
| useAuth.ts | Forgot flow chỉ dùng useForgotPassword và useResetPassword | Chưa gọi useVerifyOtp với purpose reset |
| vi.json, en.json | Hiển thị Bước {{current}}/2 | Không khớp flow mục tiêu |
| Frontend tests | Chưa có test chuyên biệt cho ForgotPasswordWizard | Dễ regress khi tách step |

### 2.2. Backend hiện tại

Backend đã có đủ endpoint cho flow 3 bước:

~~~text
POST /auth/forgot-password/otp
POST /auth/verify-otp              { purpose: "reset" }
POST /auth/forgot-password/reset
~~~

Hành vi hiện tại:

1. forgot-password/otp tạo OTP reset trong Redis với TTL 2 phút.
2. verify-otp kiểm tra OTP nhưng không consume.
3. forgot-password/reset kiểm tra lại OTP và consume ở request cuối.
4. Reset thành công cập nhật password và revoke toàn bộ session.

Vì vậy, phạm vi tối thiểu không cần thay đổi contract backend. Đây là thay đổi flow frontend, tài liệu và test.

### 2.3. Kết quả test hiện tại

Đã chạy nhóm test Auth hiện có:

~~~text
3 test files passed
77 tests passed
~~~

Backend đã có coverage tốt cho:

- Anti-enumeration khi email không tồn tại.
- Reset bằng OTP hợp lệ.
- OTP chỉ được consume một lần.
- Hai request reset đồng thời chỉ cập nhật password một lần.
- Không xóa nhầm OTP mới được cấp trong lúc reset.
- Không revoke session nếu hash hoặc update password thất bại.

Khoảng trống hiện tại:

- Chưa có frontend test cho ForgotPasswordWizard.
- Chưa có test rõ ràng cho verify-otp với purpose reset.
- Chưa có test đầy đủ cho resend/countdown của Forgot Password.

## 3. Flow mục tiêu

### 3.1. Bước 1 — Nhập email

UI:

- Hiển thị email input.
- Hiển thị Bước 1/3.
- Submit gọi POST /auth/forgot-password/otp.

Success:

- Lưu email đã normalize vào wizard state.
- Xóa OTP đang nhập và bắt đầu countdown.
- Chuyển sang bước 2.
- Hiển thị thông báo chung: yêu cầu gửi mã đã được tiếp nhận.

Failure:

- Giữ nguyên bước 1.
- Hiển thị lỗi dịch được.
- Không chuyển bước khi request chưa thành công.

Anti-enumeration:

- Email tồn tại và email không tồn tại đều phải có response công khai tương đương.
- Không hiển thị thông báo xác nhận email có tài khoản hay không.

### 3.2. Bước 2 — Verify OTP

UI:

- Hiển thị email đích đã được mask hoặc hiển thị theo convention hiện tại.
- Chỉ hiển thị ô OTP 6 chữ số.
- Hiển thị thời gian hiệu lực ước tính từ lúc gửi yêu cầu. Backend áp dụng TTL 120 giây từ lúc lưu OTP.
- Hiển thị cooldown Resend: 60 giây.
- Có nút Verify.
- Có nút Resend code.
- Có nút Change email.
- Hiển thị Bước 2/3.

API:

~~~http
POST /api/auth/verify-otp
~~~

~~~json
{
  "email": "user@example.com",
  "otp": "123456",
  "purpose": "reset"
}
~~~

Success:

- Lưu OTP đã verify trong state tạm của wizard để dùng ở bước 3.
- Chuyển sang bước 3 khi `data.valid === true`.
- Không consume OTP ở bước này.

Mã sai, hết hạn, đã khóa hoặc không còn trong Redis cùng trả `400 INVALID_OTP`. UI giữ bước 2 và gợi ý kiểm tra mã mới nhất hoặc gửi lại sau cooldown. Backend theo dõi số lần sai cho từng mã.

Resend:

- Gọi lại POST /auth/forgot-password/otp.
- Mã mới làm mã cũ mất hiệu lực.
- Xóa OTP đang nhập và OTP đã verify trước đó.
- Reset countdown 2 phút.
- Reset cooldown resend 60 giây.
- Vẫn ở bước 2.
- Khóa Verify, Gửi lại và Đổi email trong thời gian chờ xác minh hoặc gửi mã.

Change email:

- Xóa email, OTP, trạng thái đã xác minh và countdown.
- Quay về bước 1.

### 3.3. Bước 3 — Reset Password

UI:

- Chỉ hiển thị mật khẩu mới.
- Chỉ hiển thị xác nhận mật khẩu mới.
- Không hiển thị lại ô OTP.
- Hiển thị Bước 3/3.

API:

~~~http
POST /api/auth/forgot-password/reset
~~~

~~~json
{
  "email": "user@example.com",
  "otp": "123456",
  "newPassword": "NewPassword#123"
}
~~~

Backend vẫn phải:

1. Kiểm tra OTP reset.
2. Tìm người dùng theo email.
3. Hash mật khẩu đồng thời với kiểm tra và tiêu thụ OTP nguyên tử.
4. Cập nhật mật khẩu.
5. Thu hồi toàn bộ phiên đăng nhập.

Success:

- Clear auth/query/draft state như flow hiện tại.
- Hiển thị thông báo reset thành công.
- Chuyển về Login.

OTP invalid ở bước 3:

- Không báo reset thành công.
- Xóa password fields hiện tại.
- Quay về bước 2 để người dùng nhập hoặc yêu cầu OTP mới.

Lý do cần xử lý nhánh này: OTP có thể hết hạn sau khi verify nhưng trước khi người dùng submit password.

Nếu reset trả `429`, UI giữ form để thử lại. Khi mất kết nối hoặc nhận `5xx`, UI xóa mật khẩu và OTP đã xác minh, quay lại bước 2 và gợi ý thử đăng nhập bằng mật khẩu mới hoặc yêu cầu mã mới.

## 4. State machine frontend đề xuất

~~~text
EMAIL
  ├─ request OTP success → OTP
  └─ request OTP error   → EMAIL

OTP
  ├─ verify success      → RESET
  ├─ verify invalid      → OTP
  ├─ resend success      → OTP
  └─ change email        → EMAIL

RESET
  ├─ reset success       → LOGIN
  ├─ OTP invalid/expired → OTP
  ├─ kết quả chưa rõ     → OTP
  └─ lỗi form hoặc 429  → RESET
~~~

Wizard state cần giữ:

~~~text
step
email
verifiedOtp (chỉ tại RESET)
thời điểm bắt đầu yêu cầu mã và countdown
~~~

Không lưu password vào localStorage, URL hoặc persistent storage. Password chỉ tồn tại trong form state ở bước 3.

Wizard giữ `verifiedOtp` trong bộ nhớ khi mở form mật khẩu. Backend xác minh lại mã ở endpoint reset.

## 5. Kế hoạch thay đổi frontend

### 5.1. Wizard và type

File liên quan:

- lemon-ui/src/domain/auth/types.ts
- lemon-ui/src/features/auth/components/forgot/ForgotPasswordWizard.tsx

Việc cần làm:

- Đổi ForgotStep thành email | otp | reset.
- Bổ sung state OTP và verified state.
- Thêm mutation useVerifyOtp.
- Điều khiển chuyển bước theo kết quả API.
- Dùng error code thay vì dò nội dung error.message.
- Khi reset thất bại vì OTP, quay lại OTP thay vì tiếp tục giữ password form.

### 5.2. Component OTP

Có hai hướng:

#### Hướng khuyến nghị — dùng chung component OTP

Dùng chung `components/otp/OtpStep` cho Signup và Forgot Password. Wizard chọn `purpose` khi gọi API.

Component cần nhận được:

- email.
- attemptsLeft tùy chọn để giữ cách hiển thị của Signup.
- validitySecondsLeft.
- resendSecondsLeft.
- isVerifying.
- isResending.
- Callback verify/resend/change email.

Ưu điểm:

- Hai flow có cùng UX.
- Không duplicate logic OTP input/countdown.
- Dễ bảo trì khi thay đổi chính sách OTP.

#### Hướng không khuyến nghị

Copy toàn bộ OtpStep thành ForgotOtpStep. Cách này nhanh nhưng dễ làm Signup và Forgot lệch hành vi về countdown, resend và lỗi.

### 5.3. Reset password component

File hiện tại:

- lemon-ui/src/features/auth/components/forgot/ResetPasswordStep.tsx

Việc cần làm:

- Bỏ OTP input khỏi component.
- Chỉ giữ newPassword và confirmPassword.
- Tách schema reset password khỏi schema đang chứa OTP.
- onSubmit chỉ trả password values.
- Nút Back nên quay về bước OTP, không quay thẳng về email.

### 5.4. Schema và validation

File liên quan:

- lemon-ui/src/domain/auth/schemas.ts
- lemon-ui/src/domain/auth/types.ts

Schema mục tiêu:

- forgotOtpSchema: email.
- verifyOtpSchema: email + OTP + purpose.
- forgotResetPasswordSchema: newPassword + confirmPassword.

Không gửi confirmPassword lên backend.

Password validation phải tiếp tục khớp với Signup và backend: tối thiểu 8 ký tự theo contract hiện tại.

### 5.5. Countdown và resend

Tái sử dụng:

- useOtpCountdown.
- OtpInputGroup.

Giữ nguyên policy:

| Chính sách | Giá trị |
|---|---:|
| OTP length | 6 chữ số |
| OTP TTL | 120 giây |
| Resend cooldown | 60 giây |
| Tối đa nhập sai | 5 lần |

Backend mới là nguồn sự thật về OTP và attempts. Countdown frontend chỉ phục vụ UX, không được dùng để bỏ qua kiểm tra backend.

### 5.6. Translation

Files:

- lemon-ui/src/locales/vi.json
- lemon-ui/src/locales/en.json

Việc cần làm:

- Đổi forgotStep từ /2 thành /3.
- Bổ sung/kiểm tra label cho OTP reset.
- Bổ sung thông báo gửi lại, thời gian hiệu lực ước tính và lỗi OTP dùng chung.
- Thông báo nên nói “yêu cầu gửi mã đã được tiếp nhận”, không khẳng định email chắc chắn đã vào inbox.
- Giữ nội dung “chỉ mã mới nhất có hiệu lực”.

## 6. Backend: giữ nguyên và điểm cần quyết định

### 6.1. Phần có thể giữ nguyên

Không cần thay đổi trong phạm vi MVP:

- forgot-password/otp.
- verify-otp với purpose reset.
- forgot-password/reset.
- Redis key forgot_otp:{email}.
- OTP TTL 120 giây.
- Consume OTP ở reset cuối cùng.
- Revoke toàn bộ session sau reset.
- Anti-enumeration.

### 6.2. Quyết định đã chốt — rate limit reset endpoint

Áp dụng giới hạn riêng cho endpoint sau.

~~~text
POST /auth/forgot-password/reset
~~~

Quyết định thực thi:

- Bổ sung rate limit 10 requests/IP/60s cho /forgot-password/reset.
- Guard tính request đã đến route trước khi validate DTO. Request sai schema và request có OTP sai hoặc hết hạn đều được tính.
- Vượt giới hạn trả TOO_MANY_REQUESTS (HTTP 429).
- Chỉ rate limit theo IP; không thêm giới hạn theo email ở endpoint reset.
- Giữ nguyên giới hạn tối đa 5 lần nhập sai cho từng OTP trong Redis.

Hai lớp bảo vệ sau khi triển khai:

~~~text
IP rate limit:     10 requests/IP/60s
OTP attempt limit: 5 lần sai trên mỗi OTP
~~~

Không dùng rate limit theo email ở endpoint reset để tránh tạo hành vi khóa email hoặc làm lộ trạng thái tài khoản. Rate limit theo email hiện tại của endpoint gửi OTP vẫn giữ nguyên.

Test HTTP xác nhận request thứ 11 trả `429` và dừng trước service reset.

### 6.3. Có cần reset ticket không?

Không cần cho MVP.

Lý do:

- Verify OTP hiện không consume.
- Reset endpoint kiểm tra lại OTP.
- Không thể reset nếu không có OTP hợp lệ.
- Đây là cách Signup hiện đang sử dụng.

Chỉ cần thêm reset ticket nếu sản phẩm yêu cầu backend bắt buộc tuần tự tuyệt đối: verify trước rồi mới cho reset. Khi đó phải bổ sung Redis state hoặc signed one-time token, nhưng đây là phạm vi mở rộng không cần thiết cho lỗi UI hiện tại.

## 7. Tài liệu và API collection cần cập nhật

### 7.1. Tài liệu phải cập nhật

- docs/AUTH.md
  - Thêm sơ đồ UI 3 bước.
  - Nêu rõ verify-otp được gọi với purpose reset.
  - Giữ reset endpoint là nơi consume OTP.
  - Ghi rõ rate limit reset endpoint là 10 requests/IP/60s.

- docs/LEMON_CHAT.md
  - Cập nhật mục Forgot Password.
  - Phân biệt “3 UI steps” với “các request API” hiện tại.

- docs/RENDER_OTP_EMAIL_API_PLAN.md
  - Xóa hoặc cập nhật quyết định cũ “Forgot Password tiếp tục 2 bước”.
  - Ghi rõ Resend ở bước OTP nếu sản phẩm chọn giống Signup.
  - Không để tài liệu transport Resend quyết định flow sản phẩm trái với spec mới.

### 7.2. API collection

Cập nhật:

- docs/LemonChat/Public/Auth/Verify OTP.yml
  - Bổ sung ví dụ purpose: reset hoặc tạo request riêng.

- docs/LemonChat/Public/Auth/Reset Password.yml
  - Giữ payload hiện tại.
  - Ghi chú OTP phải được xác minh ở UI trước đó nhưng backend vẫn revalidate.

## 8. Kế hoạch test

### 8.1. Frontend unit/component tests

Phải bổ sung test cho ForgotPasswordWizard:

1. Render bắt đầu ở bước email và hiển thị 1/3.
2. Gửi email thành công chuyển sang OTP.
3. Gửi email thất bại vẫn ở email.
4. OTP đúng gọi verify-otp với purpose reset.
5. OTP sai không chuyển bước.
6. OTP expired/locked hiển thị đúng lỗi.
7. Resend gọi đúng endpoint và reset countdown/state.
8. Change email xóa email, OTP và countdown.
9. Verify thành công chuyển sang reset và chỉ hiển thị password fields.
10. Submit reset gửi email + OTP đã verify + newPassword.
11. Reset thành công chuyển về Login.
12. OTP hết hạn giữa bước 2 và 3 đưa người dùng quay lại OTP.
13. Không gửi confirmPassword lên backend.
14. Refresh/reload trang không làm lộ password hoặc OTP trong storage.

### 8.2. Backend tests

Bổ sung hoặc xác nhận:

1. verifyOtp với purpose reset đọc đúng key forgot_otp:{email}.
2. Verify reset OTP đúng không consume key.
3. Verify sai vẫn tăng attempts và giữ TTL.
4. Reset hợp lệ consume key đúng một lần.
5. Reset request thứ hai với cùng OTP bị từ chối.
6. Resend tạo mã mới làm mã cũ không dùng được.
7. Rate limit reset endpoint khớp tài liệu sau khi quyết định.
8. Email không tồn tại vẫn không lộ thông tin.
9. Hash/update/revoke lỗi không tạo trạng thái reset giả thành công.

### 8.3. Manual QA matrix

| Case | Kết quả mong đợi |
|---|---|
| Email hợp lệ | Sang bước OTP |
| Email không tồn tại | Vẫn hiển thị flow chung, không leak |
| OTP đúng | Sang bước Reset Password |
| OTP sai | Ở lại bước OTP |
| OTP hết hạn | Yêu cầu mã mới |
| Sai OTP 5 lần | OTP bị khóa, không sang bước reset |
| Resend | Mã mới hợp lệ, mã cũ vô hiệu |
| Đổi email | Quay về bước 1 và clear state |
| Chờ OTP hết hạn ở bước reset | Reset thất bại an toàn, quay lại OTP |
| Reset thành công | Revoke session, về Login |
| Double-click Verify | Chỉ xử lý mutation hợp lệ, không chuyển state sai |
| Double-click Reset | Chỉ một request thành công, OTP dùng một lần |
| Refresh browser giữa flow | Không giữ password/OTP persistent; quay lại trạng thái an toàn |

## 9. Thứ tự thực thi đề xuất

### Phase 0 — Chốt quyết định

- [x] Xác nhận flow UI chính thức là 3 bước.
- [x] Xác nhận Forgot OTP có Resend ngay tại bước 2 như Signup.
- [x] Chốt rate limit cho /forgot-password/reset: 10 requests/IP/60s, chỉ theo IP.
- [x] Dùng mã OTP hiện có để xác minh lại tại endpoint reset.

### Phase 1 — Cập nhật contract nội bộ frontend

- [x] Cập nhật ForgotStep.
- [x] Tách schema OTP và reset password.
- [x] Chuẩn hóa xử lý theo mã lỗi.
- [x] Xác định thời gian giữ state và quy tắc xóa state.

### Phase 2 — Tách UI flow

- [x] Dùng chung component OTP cho Signup và Forgot Password.
- [x] Tách bước xác minh OTP.
- [x] Rút gọn bước đặt mật khẩu.
- [x] Kết nối `useVerifyOtp` với `purpose: "reset"`.
- [x] Tích hợp gửi lại, countdown và đổi email.

### Phase 3 — Rà backend contract

- [x] Bổ sung test `purpose: "reset"`.
- [x] Áp dụng rate limit cho endpoint reset.
- [x] Kiểm chứng việc tiêu thụ OTP và thu hồi phiên.

### Phase 4 — Cập nhật tài liệu

- [x] Cập nhật AUTH.md.
- [x] Cập nhật LEMON_CHAT.md.
- [x] Cập nhật kế hoạch Resend.
- [x] Cập nhật API collection.

### Phase 5 — Verification

- [x] Chạy test UI, 474/474 đạt.
- [x] Chạy test backend, 1.332/1.332 đạt.
- [x] Chạy typecheck, lint và build của cả UI và backend.
- [x] Kiểm tra luồng trên Chrome với PostgreSQL, Redis và SMTP cục bộ. Đã xác nhận email chưa đăng ký, tải lại trang, mã sai, mã hết hạn sau xác minh, gửi lại, reset thành công, thu hồi phiên cũ và đăng nhập bằng mật khẩu mới. Test tự động bổ sung kiểm tra giới hạn nhập sai, đổi email và các thao tác đồng thời.
- [x] Rà soát diff của UI, backend và tài liệu.

## 10. Phạm vi không làm trong kế hoạch này

- Không đổi cơ chế gửi email Resend.
- Không đổi TTL OTP, độ dài OTP, cooldown hoặc số lần thử.
- Không đổi password hashing.
- Không đổi login/Signup flow ngoài việc dùng chung OTP component nếu cần.
- Không thêm reset ticket nếu chưa có yêu cầu bắt buộc từ backend security review.
- Không lưu OTP/password vào URL, localStorage hoặc sessionStorage.
- Không tự động đăng nhập sau khi reset password.

## 11. Acceptance criteria cuối cùng

Chỉ xem kế hoạch hoàn thành khi tất cả điều kiện sau đạt:

- [x] UI hiển thị ba bước Nhập email → Xác minh OTP → Đặt lại mật khẩu.
- [x] Form ở bước 3 gồm mật khẩu mới và xác nhận mật khẩu.
- [x] Chỉ mở bước 3 khi backend xác nhận OTP hợp lệ.
- [x] Xác minh mã reset với `purpose: "reset"`.
- [x] Backend kiểm tra lại và tiêu thụ OTP ở request reset cuối.
- [x] Gửi lại thay thế mã cũ và khởi động lại countdown.
- [x] Giữ email và luồng xác minh khi OTP hết hạn hoặc bị khóa.
- [x] Reset thành công thu hồi toàn bộ phiên và đưa người dùng về đăng nhập.
- [x] Yêu cầu mã thành công trả cùng thông báo cho email có và chưa có tài khoản.
- [x] Tài liệu và API collection khớp code.
- [x] Rate limit reset thống nhất ở 10 request/IP/60 giây.
- [x] Test UI bao phủ các chuyển bước và nhánh lỗi chính.
- [x] Test backend Auth đạt.


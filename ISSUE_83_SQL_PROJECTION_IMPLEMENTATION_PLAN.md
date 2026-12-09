# Kế hoạch triển khai Issue #83 — Projection SQL và kiểm chứng truy vấn đầu vào

**Ngày lập** 09/12/2026

**Trạng thái** Đã triển khai, kiểm chứng và mở PR review

**Nhánh BE đã tạo** `fix/issue-83-query-projections`

**PR BE** [lemon-backend #92](https://github.com/chanh-group/lemon-backend/pull/92)

**Nhánh tài liệu** `docs/issue-83-query-projections`

**Base BE** `origin/main` tại `009a14026ccd26b714d9f7b241cb0cca7ee88450`

**Mốc đối chiếu UI** `main` tại `79bcca5d5c0f447ac9ce86309088bc8974485d67`

Tài liệu là căn cứ thực thi cho việc giảm cột đọc từ PostgreSQL, giữ đúng quyền truy cập và xác thực, sửa cursor tìm kiếm username, bổ sung kiểm chứng đầu vào cho raw SQL và identifier động. [Issue BE #83](https://github.com/chanh-group/lemon-backend/issues/83)

## 1. Kết quả cần bàn giao

1. Mỗi query production lấy full row có quyết định rõ về projection tối thiểu hoặc lý do cần đủ model.
2. Các truy vấn profile, existence, summary và xác thực có kiểu trả về thể hiện đúng mục đích đọc. Các API tiếp tục trả đúng DTO đã công bố.
3. Tìm username có `_`, `%`, dấu gạch chéo ngược và ký tự tiếng Việt cho thứ tự, cursor và kết quả phân trang nhất quán.
4. Query nhận dữ liệu từ request dùng bind parameters. Identifier động được chọn từ tập giá trị cố định và có regression test theo đường gọi thực tế.
5. Báo cáo kiểm chứng có kết quả unit, PostgreSQL E2E, hợp đồng BE/UI, kiểm thử giao diện và các test bị skip nếu có.

BE là nơi xác định projection và kiểm tra đầu vào. UI tham gia kiểm chứng các hợp đồng đang sử dụng, bao gồm trạng thái hồ sơ, lỗi auth, tên và avatar, tìm bạn và danh sách hội thoại.

## 2. Bằng chứng khảo sát và lựa chọn phạm vi

### 2.1. Projection hiện tại

- Năm phương thức lookup trong `src/domain/user/pg.ts` dùng `.select()` toàn bộ user. Các caller khác nhau đang dùng chung kiểu `User`, bao gồm auth, public profile, nhóm chat, bạn bè, avatar và cuộc gọi.
- `AuthSessionPgRepository.findAuthState(userId, sessionId)` đã có projection hẹp cho `isActive`, `authVersion`, `sessionActive`. Đây là logic có thể tái sử dụng cho việc xác thực socket.
- `findSharedAttachmentReferences` dùng `candidate.*` ở outer SELECT. Subquery hiện đã xác định bảy cột. Lợi ích tại điểm này là hợp đồng projection rõ và ổn định khi sửa subquery.
- Một số query đang có projection hẹp phù hợp, ví dụ search user, sender profile và dữ liệu hydrate timeline. Tái sử dụng các representation này khi caller cần cùng dữ liệu.
- Các raw identifier trong message được đối chiếu gồm alias `m`/`t`, tên bảng `messages`/`message_tombstones` và alias cố định `record`. `LISTEN` dùng hằng `AUTH_REVOCATION_CHANNEL`.

Drizzle có thể sinh danh sách cột tường minh từ `.select()`. Khi đánh giá phải kiểm tra cột thực tế trả về và caller tiêu thụ, đồng thời phân biệt chi phí đọc thừa với cách viết SQL.

### 2.2. Lỗi cursor đã xác nhận

Trên PostgreSQL thử nghiệm, tìm `nam_hai` với `limit=1` cho trang đầu `nam_hai_a` và `hasMore=true`, nhưng trang sau rỗng. Đọc đủ trong một trang cho ba kết quả `nam_hai_a`, `nam_hai`, `nam_hai_b`. Đối chứng tìm `nam` phân trang được sang kết quả tiếp theo.

SQL và hàm `searchRank()` trong JavaScript đang dùng chuỗi có escape wildcard theo hai ngữ nghĩa khác nhau. Cursor sinh ra có hạng `3`, còn SQL xếp các bản ghi còn lại ở hạng thấp hơn, dẫn đến bỏ sót trang tiếp theo.

Chốt sửa cursor trong cùng nhánh vì lỗi thuộc truy vấn có đầu vào được rà theo Issue #83. Truy vấn sử dụng từ khóa chuẩn hóa để xét exact match, mẫu escape để xét `ILIKE`, và hạng SQL thực tế để tạo cursor.

### 2.3. Mốc kiểm chứng đã có

- 166 unit test liên quan User, Auth repository và Conversation repository đã đạt trong lượt khảo sát trên BE `009a140`.
- Kiểm tra hợp đồng giữa UI `79bcca5` và BE `009a140` đã đạt.
- Lỗi cursor đã tái hiện bằng repository thật trên PostgreSQL local với dữ liệu giả.

Các kết quả trên là baseline. Phần thực thi cần ghi kết quả sau sửa theo đúng SHA cuối cùng. Chưa có số đo chi phí hoặc hiệu năng production.

## 3. Nhánh và thứ tự công việc

| Mục | Quyết định |
| --- | --- |
| Nhánh thực thi BE | `fix/issue-83-query-projections`, tạo trực tiếp từ `origin/main`, upstream được đặt khi push nhánh feature |
| Điểm bắt đầu | `009a140`, đã bao gồm PR BE #90 về reconnect delta |
| Phạm vi Group Call | Nhánh Group Call hiện có các query và caller bổ sung. Khi tích hợp, rà lại các đường đó theo mục 11 |
| Vai trò UI | Kiểm tra hợp đồng và hồi quy trên UI `main`; quyết định hiện tại tập trung implementation vào BE |
| Tài liệu | File trong repository tài liệu chung `docs/` của workspace |
| Thay đổi dữ liệu | Các bước dự kiến là TypeScript, projection và SQL được parameterize trên schema hiện có |

Trước khi thực thi, đối chiếu SHA base với `origin/main`, xác định các caller mới và cập nhật inventory trong tài liệu này nếu main đã tiến thêm.

## 4. Inventory bắt buộc và cách ra quyết định

Rà toàn bộ `src/` theo `.select()`, `getTableColumns`, object table lồng trong `.select({ ... })`, `.returning()`, `.execute()`, `sql.raw`, raw `client.query` và relational query chọn đủ cột nếu phát sinh. Rà thêm các script sử dụng repository đã đổi kiểu trả về.

Với mỗi query, ghi tên phương thức, caller, cột đang đọc, cột cần dùng, projection sau sửa, điều kiện quyền truy cập, kiểu trả về và test chứng minh. Mỗi ngoại lệ full model phải gắn với nhu cầu của caller cụ thể.

| Khu vực và điểm rà | Hướng triển khai |
| --- | --- |
| `user/pg.ts`, 5 lookup user và 2 mutation trả user | Tách read model theo mục 5, điều chỉnh `.returning()` theo kết quả caller thực sự dùng |
| `auth/pg.ts`, `findAuthState` và `LISTEN` | Tái sử dụng projection trạng thái, kiểm chứng phiên và hằng channel |
| `conversation/pg.ts`, `createGroup` | Lookup replay dùng `id`, `deletedAt`, `createRequestHash`. Bản ghi insert chỉ cần trường tạo response và member relation |
| `conversation/pg.ts`, `addGroupMembers` | Dữ liệu quản lý nhóm, mốc lịch sử và các trường dựng response cần có trong projection cùng transaction |
| `conversation/pg.ts`, `leaveGroup` | Chọn `id`, `kind`, `avatarUrl` và các trường phát sinh từ caller sau rà. Quyết định dọn avatar dựa trên dữ liệu đã khóa |
| `conversation/pg.ts`, `createDirectConversation` | Chọn `id`, `createdAt`, `lastMessageId`, `lastMessagePreview`, `lastMessageAt`. Rà `.returning()` ở nhánh tạo mới |
| `friend/pg.ts`, `findByPair`, `createRequest` | Đối chiếu kiểu friendship và dữ liệu realtime mà service dựng trước khi giảm cột |
| `friend/pg.ts`, `acceptRequest` | Các lookup, insert và restore conversation dùng cùng projection, gồm `id`, `deletedAt` và các trường response ở phần cuối phương thức |
| `message/pg.ts`, `findExistingByClientMsgId` | Kết quả retry phải đủ để dựng response và attachment như lần đầu gửi |
| `message/pg.ts`, retry gặp tombstone và `findReplyTargets` | Đọc cột cần dựng tin đã thu hồi hoặc quote. Join participant chủ yếu phục vụ điều kiện quyền xem, tránh kéo cả participant vào kết quả |
| `message/pg.ts`, `findById`, `resolveWriteMiss`, mutation sửa/thu hồi | Rà caller theo nghiệp vụ, bao gồm phân biệt sai quyền với xung đột, details, quote, cleanup và realtime |
| `message/pg.ts`, `backfillLegacyRevocations`, `hardRevoke` | Giữ các trường nhận diện, category, timestamp và khóa object phục vụ tombstone/cleanup. Thu hẹp dữ liệu payload cũ khi chỉ đọc metadata |
| `message/pg.ts`, `reactMessage` | Lookup reaction hiện có chỉ cần `emoji` cho nhánh toggle. Kết quả trả về dùng các trường mà service và realtime tiêu thụ |
| `message/pg.ts`, `findSharedAttachmentReferences` | Liệt kê bảy cột `id`, `bucket`, `objectKey`, `messageId`, `conversationId`, `senderId`, `sizeBytes` ở outer SELECT |
| `message/pg.ts`, attachment/reaction/call hydration | Tái sử dụng `AttachmentResponseSource`, `ReactionResponseSource`, `ReplyAttachmentSource` và projection call hiện có khi đáp ứng caller |
| `story/pg.ts`, lookup active/viewable, feed và archive | Đối chiếu mapper cùng kiểm tra audience, thời hạn, quyền xem media, archive và storage. `getTableColumns(stories)` trong ranked feed cần có quyết định rõ |
| `note/pg.ts`, lookup, feed và upsert | Mapper hiện dùng đủ bảy trường Note. Có thể dùng projection tường minh chung cho cả lookup và nested note |
| `call/pg.ts`, create, detail, active, history và cleanup | DTO và lifecycle hiện dùng đủ Call. Dùng projection tường minh phù hợp với `CallWithUsers` và giữ shape nested caller/callee |
| `message/sync.pg.ts`, cleanup/avatar và các repository khác | Rà raw SQL, binding, query trả full model, kiểu thời gian và kết quả update theo caller |

Projection dùng lại chỉ được gom khi các caller cần cùng hợp đồng. Tập trung vào representation đang dùng, ưu tiên `Pick<>` và object projection dễ đọc. Các truy vấn độc lập tiếp tục chạy song song theo luồng hiện tại.

## 5. User/Auth và các caller dùng chung

### 5.1. Kiểu dữ liệu và hợp đồng dự kiến

Đặt read model ở module User gần `repository.ts`. Mapper nhận đúng source type để TypeScript chỉ ra caller còn cần dữ liệu nào. Các tên dưới đây là phương án triển khai cụ thể, được điều chỉnh theo naming sẵn có khi code.

| Read model | Cột |
| --- | --- |
| `UserProfile` | `id`, `email`, `username`, `fullName`, `avatarUrl`, `bio`, `phone`, `emailVerifiedAt`, `lastSeenAt`, `createdAt`, `updatedAt` |
| `PublicUserProfile` | `id`, `username`, `fullName`, `avatarUrl`, `bio` |
| `UserSummary` hiện có | `id`, `username`, `fullName`, `avatarUrl` |
| Lookup tồn tại | `id`, trả `null` khi tài khoản đã soft-delete hoặc chưa tồn tại |
| Kiểm tra thành viên nhóm | `id`, `isActive` theo từng ID được yêu cầu |
| `UserLoginRecord` | Các trường của `UserProfile` cộng `passwordHash`, `isActive`, `authVersion` để kiểm tra credential, ký token và dựng response login trong một lần đọc |
| Lookup đổi mật khẩu | `id`, `passwordHash` |
| Trạng thái xác thực socket | `isActive`, `authVersion`, `sessionActive` từ `AuthSessionRepository.findAuthState` |

`UserProfile` chứa đủ 11 trường cho `UserResponseDto`. `passwordHash`, `authVersion`, `googleId`, `deletedAt` và `isActive` chỉ đi vào read model có nghiệp vụ cần trường tương ứng.

### 5.2. Chuyển caller theo mục đích

| Caller | Source sau sửa và tiêu chí |
| --- | --- |
| `AuthService.requestOtp`, `signup`, `forgotPasswordOtp` | Lookup tồn tại theo email/username. Giữ hành vi chống dò tài khoản, thứ tự kiểm tra OTP và mapping unique violation |
| `AuthService.login` | `findByIdentifier` trả `UserLoginRecord`, vẫn kiểm tra hash, active, email verified trước khi ký token với `authVersion` |
| `AuthService.forgotPasswordReset` | Lookup email trả ID cho cập nhật hash và revoke family sau khi OTP hợp lệ |
| `AuthService.changePassword` | Lookup riêng cho hash cũ. Cập nhật hash vẫn tăng `authVersion`, thu hồi session và phát tín hiệu revocation |
| `AuthController.getMe`, `UserService.getProfile`, `updateProfile` | `UserProfile`, mapper dựng đầy đủ response với quy tắc `null` hiện có |
| `UserController.getByEmail`, `getByUsername` | Lookup public profile riêng, tiếp tục trả `PublicUserResponse` |
| `UserService.create`, `AuthService.signup` | `.returning()` phục vụ profile trả về. Input insert vẫn chứa hash và dữ liệu nghiệp vụ cần thiết |
| `ConversationService.getOrCreateDirect`, creator nhóm, addressee/target ở Friend | Lookup tồn tại khi caller chỉ kiểm tra có bản ghi |
| `ConversationService.createGroup`, `addGroupMembers` | Lookup nhiều ID trả `id`, `isActive`. Giữ kiểm tra số lượng, ID trùng và user bị khóa |
| `FriendService.sendRequest`, dữ liệu người gửi | `UserSummary`, đủ tên và username cho payload realtime |
| `CallService` ở lấy token, initiate, accept | `UserSummary`, đủ tên hiển thị và avatar cho cuộc gọi, giữ fallback hiện có khi thiếu hồ sơ |
| `FileController.getAvatar` | Profile summary có `avatarUrl`, giữ đối chiếu object key và xử lý URL avatar |
| `ChatGateway.handleConnection` | Tái sử dụng `sessions.findAuthState(sub, sid)` để kiểm tra account và session. Đối chiếu `authVersion`, `isActive`, `sessionActive` cùng track revocation và token expiry |

Rà mọi caller qua tìm kiếm toàn repository và script trước khi thay kiểu `findById`, `findByIds`, `findByEmail`, `findByUsername`, `findByIdentifier`. Cập nhật test double tương ứng. Chỉ xóa wrapper hết caller sau khi kiểm tra imports.

### 5.3. Điểm kiểm chứng trọng yếu

- Login đúng/sai, user khóa, email chưa xác minh, hash rỗng và soft-delete cho cùng kết quả nghiệp vụ đã quy định.
- Socket từ chối token/session hết hiệu lực, sai `authVersion`, user khóa hoặc đã xóa. Lỗi DB trả lỗi hạ tầng đúng luồng.
- Đổi/reset mật khẩu làm phiên HTTP và socket cũ hết hiệu lực qua cùng cơ chế version/revocation.
- Response login, signup, `auth/me`, public lookup và update profile có đủ trường DTO, đồng thời loại các trường nhạy cảm khỏi payload.
- Tên/avatar cuộc gọi, dữ liệu lời mời kết bạn và API avatar hoạt động với projection mới.

## 6. Sửa cursor tìm kiếm username

1. Tách `normalizedQuery` bằng trim/lowercase khỏi chuỗi dùng làm mẫu `ILIKE`.
2. Escape ký tự escape, `%` và `_` theo một quy tắc nhất quán với PostgreSQL. Dùng quy tắc này cho mẫu contains và prefix, cả nhánh email lẫn username/fullName.
3. Exact match so sánh với `normalizedQuery`. Prefix/contains so sánh với mẫu đã escape. Mỗi value đi qua bind parameter.
4. Chọn thêm hạng do SQL tính vào result nội bộ. `ORDER BY`, điều kiện trang tiếp theo và encoder đều dùng cùng hạng đó cùng `id` làm tie-breaker.
5. Bỏ trường hạng nội bộ khi dựng `UserSummary` và response API. Rà hàm `searchRank()` để loại logic tính trùng khi hết caller.
6. Giữ định dạng username cursor `rank:id` được base64url. Nhánh email tiếp tục dùng cursor ID. Decoder kiểm tra rank và UUID trước khi đưa vào truy vấn. Chốt `BAD_REQUEST` cho cursor qua kiểm tra hình thức base64url nhưng giải mã ra rank/UUID sai, thay cho fallback về trang đầu đang có trong repository. Test HTTP cần pin rõ thay đổi này.
7. Cursor hợp lệ đang dùng vẫn được decode theo cấu trúc đó. Cursor do code cũ tạo sai hạng đã thiếu thông tin để khôi phục thứ tự, nên ca nghiệm thu bắt đầu tìm lại từ trang đầu sau phát hành.

Các fixture bắt buộc gồm exact username, prefix username, prefix fullName và contains. So sánh hợp nhiều trang với truy vấn đủ dữ liệu, kiểm tra thứ tự, trùng và thiếu ID. Kiểm thử `nam_hai`, `%`, `_`, `\`, chuỗi kết thúc bằng `\`, dấu nháy đơn và Unicode.

Có ít nhất một fixture vượt page size mặc định để xác nhận `hasMore` và cursor với luồng HTTP. UI hiện đọc trang đầu khi tìm bạn, nên vẫn kiểm tra các trường và thứ tự của trang đầu.

## 7. SQL và đầu vào

### 7.1. Quy tắc triển khai

- Value từ request đi qua Drizzle expression hoặc tagged template. Các ID được bind và kiểm tra đúng kiểu theo entry point đang dùng.
- Identifier được chọn trong source từ tập cố định, ví dụ alias `m`/`t`, bảng live/tombstone, lựa chọn field search và chiều sắp xếp. Đối chiếu cả caller của helper nhận identifier.
- `sql.raw` trong schema chứa hằng ứng dụng có thể giữ khi đã ghi rõ nguồn. `LISTEN` tiếp tục dùng channel cố định và test nguồn channel.
- Điều kiện quyền xem, `deletedAt`, lịch sử trước/sau lần tham gia, `leftAt`, hide-for-me và audience tiếp tục nằm trong query gốc khi chỉ đổi SELECT.

### 7.2. Ma trận kiểm chứng đầu vào

| Đường nhận đầu vào | Fixture và bằng chứng |
| --- | --- |
| Search username/email | Dấu nháy, comment SQL, wildcard và escape được tìm như dữ liệu. Trường hợp không khớp trả tập rỗng đúng ngữ nghĩa |
| Profile lookup/login identifier | Chuỗi giống payload SQL đi qua lookup như identifier. Đối chiếu dữ liệu nhạy cảm và quyền truy cập trên tài khoản fixture |
| Message timeline/reply/hide | Kiểm tra ID/cursor không hợp lệ tại HTTP, quyền của hai user và người ngoài nhóm. Repository test chứng minh params tách khỏi text SQL |
| Bảng live/tombstone khi hide | Đi qua cả hai nhánh trên PostgreSQL, kiểm tra đúng bản ghi, idempotency và hide được giữ sau thu hồi |
| Group/direct lookup và cursor | Input dạng chuỗi SQL bị validation hoặc được xử lý như dữ liệu theo kiểu trường, giữ đúng status/error code |
| Background SQL nhận object key/reason | Dùng dấu nháy và ký tự đặc biệt trong object key/error text với dữ liệu giả, kiểm tra đúng record và giá trị lưu |
| Channel auth | Test rằng giá trị channel được lấy từ hằng ứng dụng |

Kiểm tra SQL bằng logger/test adapter tại ranh giới I/O để thấy text query và params riêng. Test PostgreSQL phải xác nhận kết quả dữ liệu và các bản ghi đối chứng sau mỗi payload. Chỉ assert câu lệnh compile hoặc một request trả 400 là chưa đủ chứng minh toàn bộ call path.

## 8. Rà Story, Note, Call và model đầy đủ

1. Với Note, mapper dùng cả bảy cột model. Ghi ngoại lệ hợp lý hoặc dùng object projection tường minh cho lookup, feed và return upsert.
2. Với Call, `CallWithUsers` hiện dùng đầy đủ trạng thái, participant ID, media và timestamps cho lifecycle/DTO. Dùng lại một projection rõ ràng cùng caller/callee summary. Rà fallback sau insert, cleanup và `.returning()` của status update.
3. Với Story, phân biệt query phục vụ feed/DTO với lookup phục vụ audience, media và cleanup. `deletedAt`, `expiresAt`, `archivedAt`, owner và object key có thể cần ở kiểm tra quyền dù DTO tiêu thụ ít hơn.
4. Với ranked feed, định nghĩa projection phù hợp cho cả subquery và outer SELECT. Giữ per-author cap, thứ tự, alias và cách revive Date sau cache.
5. Với Message/Attachment/Tombstone, full model chỉ được giữ khi caller thật sự dựng response hoặc làm mutation/cleanup từ đủ dữ liệu. Ưu tiên source type đã tồn tại và giữ đúng nullability cùng row shape khi join.

Đối với trường hợp đủ model là hợp lý, ghi danh sách cột và caller trong inventory thay vì tạo thêm một query chỉ để tách hình thức. Điều này giúp tránh phát sinh N+1 hoặc tăng số round trip.

## 9. Trình tự thực hiện và commit

| Bước | Công việc | Bằng chứng hoàn thành |
| --- | --- | --- |
| 1 | Chốt inventory và thêm regression search `_` trước sửa | Test thất bại đúng lỗi bỏ trang trên PostgreSQL |
| 2 | Sửa từ khóa, SQL rank, cursor và đầu vào search | Unit và E2E search đạt, HTTP response đúng shape |
| 3 | Tách projection User/Auth, cập nhật toàn bộ caller | Typecheck, auth, gateway, avatar, friend và conversation tests đạt |
| 4 | Thu hẹp Conversation/Friend và Message | Group create replay, accept race, timeline, hide/revoke, retry và backfill tests đạt |
| 5 | Rà Story/Note/Call, chốt ngoại lệ full model | Inventory đóng đủ query và test từng domain đạt |
| 6 | Hoàn thiện regression đầu vào, kiểm chứng BE/UI | Toàn bộ lệnh kiểm tra và ma trận tích hợp có kết quả |

Các commit dự kiến trên cùng nhánh BE, kèm test liên quan trong từng commit.

1. `fix(user): keep search ranking and cursors consistent`
2. `refactor(user): separate profile and authentication projections`
3. `refactor(chat): narrow conversation and message lookup columns`
4. `refactor(feeds): make story note and call projections explicit`
5. `test(sql): cover bound inputs and access rules on PostgreSQL`

Giữ mỗi commit biên dịch và có phạm vi review rõ. Chia nhỏ commit thứ ba theo domain nếu diff vượt khả năng review trong một lượt.

## 10. Ma trận test và lệnh kiểm tra

### 10.1. Unit và SQL projection

Mở rộng spec hiện có trong `test/unit/domain/` cho User, Auth, Conversation, Friend, Message, Story, Note, Call, File và Realtime khi caller tương ứng thay đổi. Test cần kiểm tra tập trường, query params, lỗi nghiệp vụ và kết quả theo luồng, có cả null, empty list và missing row.

Đối với DTO, assert các key công khai và giá trị quan trọng. Kiểm tra `passwordHash`, `authVersion`, `googleId` không lọt vào payload profile/login/public response. Với lookup batch, kiểm tra dữ liệu đã soft-delete, ID trùng và tài khoản inactive.

### 10.2. PostgreSQL và E2E

Chạy PostgreSQL/Redis thử nghiệm tách riêng bằng fixture. `DATABASE_URL` và `TEST_DATABASE_URL` phải trỏ cùng database thử nghiệm để các spec hiện có dùng đúng data source. Cấu hình app cần lấy từ cấu hình test hợp lệ cho các spec boot `AppModule`.

- Bổ sung spec PostgreSQL search cho ranking/cursor/wildcard vì mock query hiện tại chưa bắt lỗi `_`.
- Bổ sung hoặc mở rộng E2E SQL input theo mục 7 với các đường thực sự thay đổi.
- Chạy các spec `auth-version`, `auth-cache`, `chat-socket`, `group-chat`, `conversation-inbox`, `timeline-snapshot`, `message-hard-revocation`, `message-hide-revoke-race`, `story-flow`, `call-events`, `reconnect-sync` theo phạm vi sửa, rồi chạy full E2E trước bàn giao.
- Rà teardown của fixture, pool, timer, socket và container. Ghi rõ spec bị skip cùng lý do và đường kiểm chứng còn thiếu.

### 10.3. Kiểm tra UI

| Luồng | Kết quả cần kiểm tra |
| --- | --- |
| Login và reload | Hồ sơ đủ dữ liệu, tên/avatar hiển thị đúng và socket nhận sự kiện |
| Đăng ký và quên mật khẩu | Các bước OTP, trạng thái lỗi và chống dò tài khoản tương thích API |
| Đổi/reset mật khẩu | Phiên cũ hết hiệu lực, socket cũ bị thu hồi và lần đăng nhập mới dùng được |
| Public profile và cập nhật hồ sơ | Tên, bio, avatar, dữ liệu riêng của tài khoản và giá trị null đúng DTO |
| Tìm bạn | Username có `_`, email và Unicode cho kết quả hợp lệ; ký tự wildcard được xử lý như dữ liệu |
| Nhóm chat và kết bạn | Tạo nhóm, thêm thành viên, nhận lời mời và mở hội thoại thành công |
| Tin nhắn và cuộc gọi | Quote, media, thu hồi, reaction, reconnect, incoming call, tên người gọi và lịch sử hoạt động |
| Story và Note | Feed, quyền xem media, archive, tên/avatar và dữ liệu cache hydrate đúng |

Phần UI tìm bạn hiện chỉ lấy `items` trang đầu. Chấp nhận triển khai Issue #83 dựa trên response hiện có; nâng cấp giao diện tải thêm cần một yêu cầu riêng nếu sản phẩm muốn hiển thị đủ các trang.

### 10.4. Lệnh kiểm tra khi triển khai

Trong repository BE, chạy lần lượt các lệnh sau sau khi môi trường E2E đã được cấu hình.

```bash
bun run typecheck
bun run fmt:check
bun run lint
bun run test
bun run test:e2e
bun run build
git diff --check
```

Trong repository UI, chạy kiểm tra hợp đồng và các test liên quan auth/friend/call/realtime/profile. Nếu có thay đổi source UI phát sinh từ một lỗi đã xác nhận, mở rộng kiểm chứng bằng lint, format, full test và build của UI.

```bash
bun run contract:parity ../lemon-backend
```

Trước commit BE, chạy formatter theo quy định repository rồi kiểm tra diff để loại formatting ngoài phạm vi. Báo cáo ghi lệnh thực tế, kết quả và SHA đã kiểm tra.

## 11. Tích hợp với Group Call và phát hành

Base nhánh fix là main `009a140`. Nhánh Group Call đang phát triển thêm các call lookup, caller của UserService và `call/group/pg.ts`. Khi main đã nhận Group Call hoặc khi tích hợp nhánh fix vào nó, thực hiện lại các bước sau.

1. Rà inventory trên SHA sau tích hợp, gồm projection `call: calls`, user summary và member/session lookup mới.
2. Giải quyết conflict theo contract đã thống nhất, nhất là `UserService`, `ConversationService` và Message call hydration.
3. Chạy lại auth/socket, membership generation, gọi/nhận/rời/join lại, host transfer, CallCard và cursor reconnect trên code tích hợp.
4. Đối chiếu API với UI Group Call tương ứng trước khi phát hành phần kết hợp.

Phát hành BE theo quy trình main sau khi review và CI đạt. Projection dự kiến chạy trên schema đang dùng. Nếu quá trình thực thi phát hiện cần đổi schema/index, ghi bằng chứng truy vấn và cập nhật kế hoạch cho thay đổi đó trước khi tạo migration. Rollback dùng bản build BE trước và các DTO đã kiểm chứng tương thích.

## 12. Tiêu chí nghiệm thu

- [x] Inventory bao phủ full row trong production `src/`, kể cả nested table, `getTableColumns` và mutation return.
- [x] Mỗi điểm thu hẹp có caller, source type, cột và test rõ ràng. Ngoại lệ có lý do nghiệp vụ được kiểm chứng.
- [x] User profile/existence/summary tách khỏi lookup hash và xác thực.
- [x] Login, OTP, reset/change password, auth version, session và socket revocation đạt đủ ca hồi quy.
- [x] Avatar, incoming call và lời mời kết bạn nhận đúng tên, username và avatar sau khi đổi user projection.
- [x] `candidate.*` đã chuyển thành bảy cột tường minh.
- [x] Search `_` đạt cả exact/prefix/contains và mọi trang, cursor được tạo từ rank SQL thực tế.
- [x] Các test đầu vào chứng minh binding, identifier allowlist và quyền truy cập bằng dữ liệu đối chứng.
- [x] Transaction, lock, idempotency, nullability, Date hydration và thứ tự dữ liệu được giữ đúng theo từng contract.
- [x] So sánh trước/sau cho query thay đổi cho thấy cột đọc giảm hoặc ngoại lệ đủ model hợp lý; số query trong cùng luồng được ghi lại.
- [x] Unit, E2E, typecheck, lint, format, build, kiểm tra hợp đồng và kịch bản UI có kết quả gắn SHA cuối.
- [x] Mọi test skip và phần tích hợp Group Call còn chờ được ghi rõ khi bàn giao.

Khi báo cáo tối ưu, dùng số cột, dữ liệu trả về và số round trip đã đo trên fixture. Kết luận latency/production cần phép đo tương ứng.


## 13. Báo cáo thực thi ngày 09/12/2026

### 13.1. Phạm vi và phiên bản được kiểm chứng

Đã hoàn thiện trên `lemon-backend/fix/issue-83-query-projections`, với HEAD/base `009a14026ccd26b714d9f7b241cb0cca7ee88450` và working tree chưa commit. Kết quả bên dưới gắn với working tree sau sửa, không phải kết quả chỉ chạy trên HEAD nguyên bản. Không thêm migration hoặc dependency. UI giữ nguyên source tại `79bcca5d5c0f447ac9ce86309088bc8974485d67`.

### 13.2. Inventory sau triển khai

| Query/nhóm phương thức | Caller, projection và quyết định | Kiểm chứng |
| --- | --- | --- |
| User `findById`, `create`, `updateProfile` | Auth/me, UserService và mapper dùng `UserProfile`, 11 cột công khai của hồ sơ cá nhân. Mutation trả cùng projection | Unit User/Auth, E2E projection, smoke login/reload/update profile |
| User `findIdentityById`, `findByEmail`, `findByUsername` | Conversation/Friend và OTP/signup chỉ cần `id`, một cột. Giữ điều kiện loại soft-delete | E2E null/deleted/existence, unit caller, OTP/signup API |
| User `findByIds` | Conversation membership cần `id`, `isActive`. Loại ID trùng, early return khi rỗng, loại soft-delete | E2E batch missing/deleted/inactive/duplicate, group-chat |
| User `findSummaryById` | Call, File avatar và requester Friend dùng `UserSummary`, bốn cột `id`, `username`, `fullName`, `avatarUrl` | Unit caller, chat-socket/call-events, browser avatar/incoming call |
| User `findPublicByEmail`, `findPublicByUsername` | Public profile có thêm `bio`, tổng năm cột. Service chọn lookup public riêng | E2E projection, API assert đúng năm key |
| User `findPasswordById` | Auth change password cần `id`, `passwordHash`, hai cột | Unit Auth, API change password và token cũ 401 |
| User `findByIdentifier` | Login dùng profile cùng `passwordHash`, `isActive`, `authVersion`, 14 cột. Hash và trạng thái chỉ là source nội bộ, mapper không đưa vào DTO | Unit Auth/User, auth-version/cache E2E, API login/reset |
| User `search` | Bốn cột summary cộng SQL rank nội bộ. Chuỗi chuẩn hóa dùng exact match, chuỗi escape dùng ILIKE. Cursor username dùng rank SQL thực tế, cursor email dùng UUID. Rank bị loại khỏi DTO | E2E PostgreSQL exact/prefix/fullName/contains, Unicode, wildcard, cursor lỗi, HTTP phân trang và browser `_` |
| Auth `findAuthState`, ChatGateway | Tái sử dụng query ba cột `isActive`, `authVersion`, `sessionActive` thay hai query user/session. Giữ kiểm tra version, session, revoke tracking và lỗi UNAVAILABLE | 51 test gateway, auth/socket/reconnect E2E, browser realtime |
| Conversation `createGroup` | Replay ba cột `id`, `deletedAt`, `createRequestHash`. Insert trả bốn cột `id`, `title`, `avatarUrl`, `createdAt` cho response và quan hệ thành viên | Group-chat/inbox E2E, test replay với title chứa chuỗi SQL và request idempotent |
| Conversation `addGroupMembers`, `leaveGroup` | Add dùng tám trường quản lý/response. Leave chỉ cần `kind`, `avatarUrl`, không cần đọc lại ID đã có trong tham số. Giữ transaction và row lock | Unit Conversation, group-chat E2E |
| Conversation `createDirectConversation` | Lookup năm cột `id`, `createdAt`, `lastMessageId`, `lastMessagePreview`, `lastMessageAt`. Insert hai cột `id`, `createdAt` | Conversation/inbox và Friend E2E |
| Friend `findByPair`, `createRequest` | `FriendshipRecord` chỉ gồm `id`, `requesterId`, `addresseeId`, `status`, giảm từ chín xuống bốn cột | Unit Friend và E2E nhóm/hội thoại/socket |
| Friend `acceptRequest` | Lookup/create/restore conversation cùng projection năm cột `id`, `deletedAt`, `lastMessagePreview`, `lastMessageAt`, `createdAt` | E2E quan hệ bạn bè và hội thoại, giữ xử lý concurrent create |
| Message `findExistingByClientMsgId`, `createMessage`, `findById`, `resolveWriteMiss`, edit/revoke mutation | `messageColumns` có đủ 14 trường. Cần đủ source để trả send/retry/mutation, phân biệt quyền và write miss. `attachmentColumns` đủ 13 trường vì forwarding/checksum và cleanup dùng bucket/objectKey | Unit Message, timeline/hard-revocation/race E2E |
| Message retry/findById/hardRevoke gặp tombstone | `revokedColumns` sáu cột `id`, `conversationId`, `senderId`, `kind`, `createdAt`, `deletedAt`. `revokedMessage` tái dựng source có body null và giữ Date | Hard-revocation và query-projections E2E |
| Message `findReplyTargets` tombstone | Nested projection năm cột `id`, `senderId`, `kind`, `deletedAt`, `contentCategory`. Participant chỉ dùng JOIN kiểm quyền, không lấy toàn bộ participant | E2E reply/tombstone, outsider không nhận quote |
| Message `backfillLegacyRevocations`, `hardRevoke` | Lookup message sáu cột nhận diện/category source. Legacy attachment chỉ lấy `messageId`, `kind`, `bucket`, `objectKey`. Giữ lock, cleanup và tombstone idempotency | Revocation/race/projection E2E |
| Message `reactMessage`, detail hydration | Toggle lookup chỉ `emoji`. Detail reaction ba cột `messageId`, `userId`, `emoji`; call hydration mười cột cần cho marker, bỏ `conversationId` đã có ở message | Unit Message và call-events E2E |
| Message `findSharedAttachmentReferences` | Outer SELECT liệt kê đúng bảy cột `id`, `bucket`, `objectKey`, `messageId`, `conversationId`, `senderId`, `sizeBytes`, loại `candidate.*` | Shared attachment/cleanup E2E |
| Story create/findById/findActiveById/findViewableByIds/archive mutation | Projection 19 cột tường minh. Full source có chủ đích cho audience/media permission, storage accounting và mutation | Story-flow E2E và unit Story |
| Story `findActiveByUserIds`, archive list | `StoryFeedItem` và mapper dùng 17 cột, bỏ `mediaSizeBytes`, `deletedAt`. Ranked feed giữ rank nội bộ để lọc giới hạn mỗi tác giả | Story-flow/feed/archive unit và E2E |
| Note lookup/feed/upsert | `noteColumns` bảy trường, mapper cần đủ Note. Nested note chọn cùng object tường minh | Unit Note và E2E liên quan |
| Call create/detail/active/history/update/cleanup | `callColumns` đủ 11 trường phục vụ lifecycle, terminal marker và `CallWithUsers`. Caller/callee summary giữ projection riêng | Unit Call, call-events E2E, browser incoming/history |
| Message sync, cleanup/avatar và repository còn lại | Rà các query tường minh sẵn có, binding và kiểu dữ liệu. Identifier message chỉ từ alias `m`/`t`, bảng live/tombstone cố định và alias `record`; LISTEN dùng `AUTH_REVOCATION_CHANNEL` | E2E hai nhánh hide live/tombstone, quoted objectKey/error cleanup, reconnect, auth revocation |

Rà cuối toàn `src/` không còn `.select()` hoặc `.returning()` không chỉ định cột, `getTableColumns` hay `SELECT *`/`candidate.*`. Các projection đủ model còn lại được ghi lý do tại bảng trên và gần khai báo trong source. Tên bảng/alias động tiếp tục chọn từ giá trị nội bộ cố định. Giá trị request tiếp tục đi qua SQL bind parameters.

### 13.3. Lỗi search và kiểm chứng đầu vào

- Chạy test username `_` trên baseline `009a140` đã tái hiện lỗi exact/prefix và cursor. Cùng test đạt trên working tree sau sửa.
- Test PostgreSQL mới kiểm tra đầy đủ bốn mức rank và từng trang, email cursor, Unicode, ký tự wildcard/backslash, ID trùng và soft-delete. Endpoint search được kiểm tra với 25 kết quả qua hai trang mặc định 20.
- Kiểm tra cursor/UUID có hình dạng SQL injection trả 400 và outsider trả 403. Chuỗi tìm kiếm, title nhóm, object key và cleanup error được assert nằm trong parameters, không nằm trong SQL text.
- Hai nhánh bảng live/tombstone được gọi thực tế qua PostgreSQL. Hide lặp lại giữ idempotency, quote của outsider không lọt dữ liệu và body thu hồi vẫn null.
- Bổ sung bốn ca gateway cho auth state thiếu/inactive/session revoked và database failure. Lỗi DB trả UNAVAILABLE, không cho join phòng.

### 13.4. Đo trên fixture

| Lookup | Trước | Sau | Số query sau |
| --- | --- | --- | --- |
| Profile | User 16 cột | 11 cột | 1 |
| Existence | User 16 cột | 1 cột | 1 |
| Summary | User 16 cột | 4 cột | 1 |
| Public profile | User 16 cột | 5 cột | 1 |
| Password check | User 16 cột | 2 cột | 1 |
| Login source | User 16 cột | 14 cột | 1 |
| Socket initial auth | User 16 cột cùng query kiểm session riêng, hai query tổng | Ba cột auth state trong một query | 1 |

Các số sau sửa lấy từ SQL logger trên fixture PostgreSQL thật. Đây là số cột trả về và số query, chưa phải số byte/latency hay benchmark production. Các điểm chỉ chuyển full model thành projection tường minh, như Call/Note/Message, giữ nguyên số cột và có lý do sử dụng cụ thể ở inventory.

### 13.5. Kết quả kiểm chứng

| Kiểm tra | Kết quả |
| --- | --- |
| BE typecheck | Đạt |
| BE fmt:check, lint | Đạt |
| BE full unit | 88/88 file, 1.349/1.349 test đạt |
| BE full E2E | 17/17 file, 106/106 test đạt, không có test skip |
| E2E mới `query-projections.e2e-spec.ts` | 20 test đạt, đã nằm trong tổng 106 |
| BE build và `git diff --check` | Đạt |
| UI/backend contract parity | Đạt |
| UI auth/friend/call/realtime | 22 file, 154 test đạt |
| UI production build dùng smoke | Đạt, output đặt ngoài repository |

Full E2E dùng PostgreSQL 16 và Redis riêng với dữ liệu giả. Tất cả biến database dùng cho các suite auth/call/conversation/read-recipients đều trỏ đúng database thử nghiệm. Không có suite bị bỏ qua do thiếu biến môi trường.

Smoke Chrome dùng production UI cùng BE đã sửa. Desktop 1280×850 đạt login, reload phiên, tên/avatar, inbox/timeline, tìm username chứa `_` với exact trước prefix, nhận tin nhắn Socket.IO và incoming call có đúng tên người gọi, bấm từ chối thành công. Mobile 390×844 đạt timeline và lịch sử cuộc gọi. Không ghi nhận Runtime.exceptionThrown trong phiên smoke. Đăng ký OTP, verify, signup, forgot OTP, verify/reset, login mật khẩu mới, public profile, sửa profile và đổi mật khẩu được kiểm tra qua HTTP API thật; token trước đổi mật khẩu trả 401.

Mail và object storage trong smoke được thay bằng adapter fixture, không gửi email thật hoặc gọi kho object production. Các bước OTP/settings ở trên kiểm qua API cùng test UI liên quan, không có tuyên bố đã bấm toàn bộ form trên trình duyệt. Các nghiệp vụ nhóm/bạn bè, quote/media/reaction/thu hồi, Story/Note và reconnect được kiểm qua bộ unit/E2E, không phải tất cả đều chạy lại thủ công trên UI.

### 13.6. Bàn giao và phần tích hợp còn lại

Tại thời điểm báo cáo triển khai ban đầu, implementation chưa commit/push hoặc tạo PR. Source UI không đổi vì hợp đồng DTO vẫn tương thích. Các commit và PR được ghi bổ sung tại mục 15.

Mục 11 vẫn là yêu cầu tích hợp có điều kiện. Base hiện tại chưa chứa Group Call, nên các query/caller mới và kịch bản host transfer/join lại phải được rà và test trên SHA sau khi hai nhánh tích hợp. Kết quả local ở trên không thay thế kiểm chứng cho code Group Call chưa có trong nhánh này.


## 14. Kiểm thử toàn diện bổ sung ngày 09/12/2026

### 14.1. Kết quả cuối của lượt kiểm thử

Lượt này chạy lại trên working tree BE `fix/issue-83-query-projections`, HEAD `009a140`, và UI main `79bcca5`. Chỉ bổ sung ba test PostgreSQL trong `test/e2e/query-projections.e2e-spec.ts`, không sửa production source trong lượt kiểm thử này. Số liệu bên dưới cập nhật kết quả mục 13.

| Hạng mục | Kết quả cuối |
| --- | --- |
| BE full unit | 88/88 file, 1.349/1.349 test đạt |
| BE full E2E | 17/17 file, 109/109 test đạt, không skip |
| Spec projection/search PostgreSQL | 23/23 test đạt, nằm trong tổng E2E |
| UI full suite | 82/82 file, 525/525 test đạt |
| UI contract parser | 1/1 test đạt |
| UI/backend contract parity | Đạt |
| BE typecheck, lint, fmt:check, build | Đạt |
| UI lint, fmt:check, build gồm tsc -b | Đạt |
| Repository projection trên Bun | Đạt, số cột/query khớp phép đo mục 13.4 |
| Chrome với production UI và BE chạy Node | Đạt các kịch bản tại mục 14.3 |
| Git diff whitespace | Đạt, UI source vẫn sạch |

### 14.2. Biên dữ liệu bổ sung

1. Batch user rỗng không chạy SQL. Batch có ID trùng/missing/deleted chỉ trả đúng user chưa xóa, giữ `isActive: false` cho caller quyết định quyền. Existence của user inactive vẫn trả ID, user deleted trả null.
2. Tất cả lookup user, batch và updateProfile đối với ID/identifier không tồn tại trả null/rỗng đúng contract. Profile người khác vẫn tồn tại và không bị sửa.
3. Auth state socket thực tế chỉ chạy một SQL query và không lấy hash, Google ID hoặc tên. Session hết hạn, SID không tồn tại và SID thuộc user khác có `sessionActive: false`. Tài khoản inactive/version thay đổi được trả đúng trạng thái; user soft-delete hoặc missing trả null. Gateway unit kiểm chứng việc từ chối kết nối theo trạng thái này.

Full E2E tiếp tục bao phủ auth/cache/revocation, chat socket, group chat, conversation/inbox, message timeline/snapshot/hard-revoke/hide-race, attachment cleanup, call events, Story và reconnect. Log lỗi Redis/503/listener trong các ca fault injection là kết quả được chủ động tạo và assert, không phải test thất bại.

Lượt unit BE đầu trong sandbox có 33 test HTTP lỗi `listen EPERM` và một test cache module timeout. Chạy lại toàn bộ với quyền mở cổng localhost và `--maxWorkers=6` đạt đủ 1.349 test. Không sửa source hoặc nới timeout để làm các ca này đạt; timeout không tái hiện trong lượt chạy lại.

### 14.3. Smoke trình duyệt và API

Chrome headless kết nối production UI build với BE local chạy Node, PostgreSQL 16 và Redis 7 trong hai container riêng.

- Desktop 1280×850 đạt đăng nhập, hard reload, hồ sơ/tên/avatar, inbox/timeline và tìm username `_` với exact đứng trước prefix.
- Tin nhắn gửi từ peer qua API được nhận trên UI qua Socket.IO. Incoming call có đúng tên người gọi và từ chối thành công.
- Mobile 390×844 đạt timeline và lịch sử cuộc gọi.
- Đăng ký trực tiếp trên UI đi đủ email → OTP → thông tin tài khoản → tự đăng nhập. Form thông tin chưa xuất hiện trước khi OTP được xác minh.
- Quên mật khẩu trực tiếp trên UI đi đủ email → OTP → reset. OTP sai hiển thị lỗi và không mở form reset. OTP đúng mở bước reset, đổi mật khẩu thành công đưa về signin và đăng nhập được bằng mật khẩu mới.
- API riêng kiểm tra request/verify OTP signup, signup, request/verify reset, reset, login, public profile đúng năm key, update profile và change password. Access token trước change password trả 401.
- Không ghi nhận Runtime.exceptionThrown trong phiên Chrome. Server smoke không ghi nhận ERROR/WARN.

Mail và object storage dùng adapter fixture, không xác minh việc gửi thư qua SMTP/Resend hoặc đọc/ghi S3 thật. Cuộc gọi kiểm tra signaling và marker/history, chưa kiểm tra âm thanh/video qua LiveKit thật. Group Call chưa có trong base nên vẫn cần kiểm chứng sau tích hợp theo mục 11.

### 14.4. Bằng chứng và kết luận

Log và helper dùng cho lượt này được giữ ngoài repository tại `/tmp/lemon83-full-_38g29tc/`. Các file đối chiếu chính gồm `be-unit-final.log`, `be-e2e-final.log`, `ui-unit.log`, `contract.log`, `contract-parser.log`, các log lint/format/typecheck/build, `browser-results.json`, `browser-api-calls.json` và `measure-bun.log`. Các fixture đều là dữ liệu giả.

Các lệnh chính đã chạy là `bun run test -- --maxWorkers=6`, `bun run test:e2e`, `bun run typecheck`, `bun run lint`, `bun run fmt:check`, `bun run build` trên BE; `bun run test`, `bun run test:contract-parser`, `bun run contract:parity ../lemon-backend`, lint, format và build trên UI. UI build phục vụ smoke ghi output ra thư mục tạm với API/WS trỏ localhost.

Chưa phát hiện lỗi chức năng mới trong phạm vi đã kiểm thử. Không ghi nhận N+1 mới, thay đổi transaction/lock hoặc lỗi infrastructure bị đổi thành lỗi nghiệp vụ trong các đường đã rà. Các phép đo projection giữ số query như mục 13.4 và socket auth còn một query. Tiến trình smoke và hai container do lượt này tạo được dừng sau kiểm chứng; môi trường có sẵn được giữ nguyên. Kết quả này được chạy trên working tree trước commit; đối chiếu với các commit bàn giao tại mục 15.


## 15. Commit và PR bàn giao

PR thực thi [chanh-group/lemon-backend #92](https://github.com/chanh-group/lemon-backend/pull/92) hướng vào `main`, liên kết đóng [Issue #83](https://github.com/chanh-group/lemon-backend/issues/83). Sáu commit theo thứ tự dưới đây đã push lên `fix/issue-83-query-projections`.

| Commit | Phạm vi |
| --- | --- |
| `e181d5c` | Socket xác thực bằng một query projected auth state, kèm test từ chối kết nối và lỗi DB |
| `055b2cd` | User read model theo mục đích và cập nhật caller Auth/Conversation/Friend/File/Call cùng unit test |
| `d0b149f` | Search rank SQL, escape wildcard/backslash, cursor username/email và kiểm tra cursor sai |
| `911c311` | Projection Conversation/Friend/Message, tombstone/reaction/cleanup và bảy cột shared attachment |
| `3d739b6` | Projection Call/Story/Note tường minh, giảm source feed/archive và cập nhật test Note |
| `38ad50d` | 23 regression test PostgreSQL/API, gồm ba ca biên bổ sung của lượt kiểm thử toàn diện |

Đã đối chiếu hash nội dung 30 file implementation/test ở commit cuối `38ad50d` với bản đã kiểm thử và xác nhận trùng khớp. Source BE sạch sau commit, không có migration/dependency hoặc source UI phát sinh. Metadata migration bị formatter repo-wide chạm tới đã được khôi phục trước commit vì nằm ngoài phạm vi.

Tài liệu được commit riêng trên `docs/issue-83-query-projections`, chỉ gồm file kế hoạch này. File `CALLS_VIEW_AND_ISSUE_65_IMPLEMENTATION_PLAN.md` đang có sẵn ở local được giữ nguyên ngoài commit. Các số liệu mới nhất là mục 14, gồm 1.349 unit BE, 109 E2E và 525 test UI đạt. Các điều kiện tích hợp Group Call và giới hạn kiểm chứng dịch vụ bên ngoài vẫn áp dụng như đã ghi.

# Báo cáo triển khai Block/Unblock BE/UI

Ngày 11/12/2026 — Asia/Bangkok.

Trạng thái: đã triển khai và kiểm chứng local; **đã chia commit, push và tạo PR; chưa deploy**. Kế hoạch gốc: [BLOCK_UNBLOCK_BE_UI_IMPLEMENTATION_PLAN.md](BLOCK_UNBLOCK_BE_UI_IMPLEMENTATION_PLAN.md).

## 1. Baseline và phạm vi

| Repo | Nhánh | Base main |
| --- | --- | --- |
| BE | `fix/block-unblock-management` | `8775a281a97a5303a12c4ca1e24f86183d8d01f1` |
| UI | `fix/block-unblock-management` | `3cda8375d781a86894af3078e48c0497a5d81594` |

Đã fetch/prune và pull main bằng fast-forward trước khi cập nhật nhánh chuẩn bị triển khai. Không đưa trực tiếp code PR UI #76/BE #98 vào nhánh này. Avatar, CallCard, Settings dùng API component thực tế trên main tại baseline.

Code thực thi đã được commit: BE `2f4d38c147d3e3bed079e49eff772d4fb006b430`, UI `37fb4d4f47151c9c49bbcb925d18c3154a070088`. [verification.json](assets/block-unblock/verification.json) lưu base, nhánh, số file thay đổi và SHA-256 của nội dung working tree đã kiểm chứng, bao gồm các file mới chưa tracked.

## 2. Kết quả nghiệp vụ

- Bảng `user_blocks` lưu từng chiều độc lập. Block lặp giữ nguyên ID/thời gian; hai người cùng Block không ghi đè nhau.
- Unblock chỉ xóa block của actor đang đăng nhập và ID người dùng đã xác nhận. ID cũ gặp block mới trả `409`; không tự phục hồi friendship/pending.
- Script backfill chuyển đúng requester → addressee của legacy `BLOCKED`, giữ ID/thời gian và chạy lại an toàn. Runtime cũng bảo toàn block legacy chiều ngược nếu còn sót row.
- BE có một policy sinh `state`/`permissions`, đồng thời áp dụng lại trong transaction ghi. Snapshot trên Friends/Requests/Search/Conversation/Calls được batch theo viewer, không lookup theo từng row.
- Direct send/edit/react/request/accept/call/token bị từ chối khi có block. Public wire dùng `CONTACT_UNAVAILABLE`, không tiết lộ peer đã Block.
- Đọc lịch sử và mark-read cá nhân vẫn được phép theo membership/visibility; không phát receipt sang peer khi không có quyền liên hệ. Giữ quyền revoke own message và Delete for me.
- Group message/reaction/call không kiểm tra block cá nhân; membership, lịch sử và quyền tài nguyên vẫn được kiểm tra.
- Mutation Block/Unblock dùng chung rate bucket 30/user, 120/IP mỗi 60 giây; GET blocked/relationship dùng chung 60/user, 180/IP mỗi 60 giây.

## 3. Call và media

### 3.1. Kết thúc Direct Call

Block và chuyển terminal call diễn ra cùng transaction, khóa theo cặp → hội thoại → call. RINGING/INITIATED chuyển FAILED; ACCEPTED chuyển COMPLETED. Reason công khai `CONTACT_UNAVAILABLE`; duration do DB tính.

Marker/timeline được lưu đúng một lần. Sau commit phát ended/history/timeline, rời socket call room và xóa typing Direct. Job cleanup `DIRECT` lưu bền vững trong DB, có claim lease, retry và owner-safe release; không nhận job GROUP hoặc xóa busy owner của call mới.

UI xác minh metadata/quyền hiện tại trước khi nhận incoming/accepted, bỏ token cũ trong event khi thiết lập media, chặn phản hồi đến muộn sau terminal hoặc đổi phiên tài khoản. Caller và callee đều có kiểm thử phản hồi async đến sau Block.

### 3.2. Quyết định hạ tầng đã được duyệt

Spike trên LiveKit self-hosted `v1.13.11` chứng minh: DeleteRoom thành công nhưng hai token còn hạn vẫn kết nối lại và trao đổi dữ liệu được. Vì vậy không xem TTL/DeleteRoom là thu hồi token.

Người dùng đã duyệt **giữ self-hosted và thêm cổng kiểm tra quyền trước LiveKit**. Đã thực thi:

- `MediaGateway.Caddyfile`, service `media-gateway` trong cả Compose dev/prod.
- Gateway kiểm tra mỗi request signaling qua `GET /api/calls/media-admission` trước khi proxy, không cache quyết định và không fail-open khi BE lỗi.
- Endpoint xác minh LiveKit JWT thay cho Lemon JWT; Direct dùng quyền hiện tại từ DB, Group tái sử dụng join attempt và lifecycle đang có.
- Không publish riêng LiveKit WS 7880. TLS ingress public phải trỏ tới gateway; RTC 7881 TCP/7882 UDP giữ đường media LiveKit.
- Forward-auth không nhận Upgrade/Connection của WebSocket. Query token được đưa sang bearer rồi bỏ khỏi URI forwarded; log lọc original URI/Authorization để tránh lộ credential khi proxy lỗi.

### 3.3. Bằng chứng media local

Chrome headless + `livekit-client` thật, LiveKit/Caddy thật, API/AppModule và PostgreSQL/Redis thật. Đã kiểm tra trên API chạy Node và Bun; lượt cuối với Bun dùng bản build sau sửa timeline event.

| Kịch bản | Kết quả |
| --- | --- |
| Hai client Direct kết nối qua gateway | Cả hai connected; remote nhận audio + video tổng hợp |
| Block khi đang kết nối | Cả hai disconnected |
| Dùng token cũ sau Block | HTTP admission 403; cả hai reconnect bị từ chối |
| Hai người đã Block vào nhóm chung | Cả hai connected; nhận audio/video và trao đổi data channel |
| BE admission offline | Gateway trả 502, không cho vào LiveKit |
| Proxy error có query credential | Probe token/join request không xuất hiện nguyên văn trong log |

Audio/video là track tổng hợp tạo bằng AudioContext/canvas, không phải microphone/camera vật lý. Kết quả nằm tại [verification.json](assets/block-unblock/verification.json), không kèm JWT hoặc secret.

## 4. UI và kiểm thử trình duyệt

- Settings → Quyền riêng tư → Người đã chặn: infinite pagination, loading/empty/error/retry, tài khoản không khả dụng, tên dài, avatar dùng component chung và confirm Unblock.
- Unblock giữ ID đã xác nhận; nếu ID thay đổi khi dialog đang mở phải xác nhận lại. Trong lúc chờ API, nút xác nhận bị khóa.
- Info Direct có thao tác Bỏ chặn dùng chung; Block giữ màn đang mở ở readonly. Composer/callback/edit/react dùng permissions BE; không mở Blocked ở New Chat.
- Cache chỉ cập nhật sau BE success, bảo toàn pages/cursor; bỏ kết quả cũ khi generation tài khoản đổi. Realtime invalidation/reconnect đồng bộ quan hệ, không refetch toàn bộ Messages/Stories cho mọi target.

Smoke Chrome dùng Settings và hooks/component thật; auth/network được thay bằng fixture. HTTP contract và media ở mục 3/5 dùng BE thật.

| Viewport | Ngôn ngữ/theme | Kiểm tra |
| --- | --- | --- |
| 1280×800 | VI/light | Privacy, tên dài, confirm/expectedBlockId, pending, retry pagination, fallback tài khoản |
| 390×844 | EN/dark | Luồng tương tự, mobile detail, không overflow ngang |

Cả hai không có page error. Ảnh minh họa: [desktop](assets/block-unblock/desktop.png), [mobile](assets/block-unblock/mobile.png).

## 5. Kiểm chứng tự động

| Check | Kết quả |
| --- | --- |
| BE typecheck / lint / format / build | Đạt, lint không warning/error |
| BE unit, `bun run test -- --maxWorkers=2` | 110 files pass, 1 file opt-in skip; 1.630 pass, 2 skip |
| Hai test opt-in PostgreSQL/Redis | Password transaction: 1/1 pass với `AUTH_TEST_DATABASE_URL`; file Redis đạt 12/12 khi bật `TEST_REDIS_URL`, gồm test owner-safe lock, trên hạ tầng cô lập |
| BE full E2E | 21/21 files, 164/164 tests, không skip |
| BE HTTP cuối sau bổ sung timeline/rời room | 3/3 pass, gồm Accept-vs-Block khi trì hoãn profile và receipt readonly |
| UI unit, `bun run test --maxWorkers=2` | 105/105 files, 771/771 tests |
| UI format / lint / TypeScript + production build | Đạt; lint không warning/error |
| Contract parser và UI/BE parity | Đạt; kiểm tra cả relationship states và capability fields |
| Caddy validate / Compose dev và prod với env test | Đạt |
| Chrome Settings / media | Đạt như mục 3/4 |

E2E dùng PostgreSQL 16 và Redis 7 cô lập, database localhost có tên `_test`, bật đầy đủ `TEST_DATABASE_URL`, `GROUP_CALL_E2E_DATABASE_URL`, `CALL_EVENTS_E2E_DATABASE_URL`, `READ_RECIPIENTS_E2E_DATABASE_URL`, `CONVERSATION_E2E_DATABASE_URL`. Không áp dụng migration/backfill lên DB ứng dụng của người dùng.

Các race PostgreSQL dùng barrier/lock thật: Block với send/edit/react/friend request/friend accept/call start/call accept/token; opposite blocks; stale Unblock; precision cursor; marker và cleanup lease. Unit bổ sung policy, repository boundaries, backfill, admission JWT, cleanup retry, session/cache và phản hồi call muộn.

Trong lượt chạy mặc định đồng thời nhiều build/suite, CacheModule/StoriesCreateView từng timeout 5 giây do tải. Đã giữ nguyên tests và timeout, chạy lại full suites giới hạn 2 worker; kết quả pass ở bảng trên. Production build UI vẫn báo warning chunk >500 kB và plugin timing như baseline, không phải lỗi build.

## 6. Điều kiện triển khai và giới hạn

1. Chưa nghiệm thu trên staging hoặc public TLS ingress thật. Cần xác nhận mọi đường signaling đều qua gateway, không còn host/port đi thẳng LiveKit.
2. Maintenance theo kế hoạch: drain/dừng toàn bộ writer/socket/worker cũ; backup; migrate; chạy `db:backfill:user-blocks`; đối chiếu dữ liệu; khởi động BE/gateway mới rồi UI. Không rollback sang BE cũ không hiểu directional blocks.
3. Chặn reconnect từ quyết định admission mới đã được kiểm chứng. Việc ngắt kết nối đã tồn tại dùng cleanup server có retry, không cam kết ngắt vật lý đồng thời tuyệt đối tại DB commit. Cần kiểm thử staging cả lỗi/recovery LiveKit và proxy thực tế.
4. Compose đã validate bằng env test hợp lệ. `.env` hiện có ở workspace không parse được bởi Docker Compose tại dòng 49 (`key cannot contain a space`); đây là cấu hình local có sẵn, chưa sửa và không đưa secret vào báo cáo. Cần sửa cấu hình môi trường này trước khi dùng Compose với chính `.env` đó.
5. Browser Settings dùng fixture network; chưa xác nhận S3/avatar ảnh thật hoặc đăng nhập bằng tài khoản production. Track media dùng nguồn tổng hợp như đã mô tả.
6. Đã chia 5 commit BE và 4 commit UI, push lên nhánh cùng tên. PR [BE #99](https://github.com/chanh-group/lemon-backend/pull/99) và [UI #77](https://github.com/chanh-group/lemon-ui/pull/77) đều là PR thường về `main`, cần review trước khi merge/deploy. Điều kiện staging/public ingress vẫn áp dụng.


## 7. PR và CI sau khi push

- [BE #99](https://github.com/chanh-group/lemon-backend/pull/99): 5 commit, head `2f4d38c`; CI `checks` và `production-compose` pass.
- [UI #77](https://github.com/chanh-group/lemon-ui/pull/77): 4 commit, head `37fb4d4`; CI dừng ở parity với BE main do thiếu file `src/domain/friend/policy.ts` chưa merge từ #99. Unit và contract parser qua trước đó; các check sau parity chưa chạy trong lượt CI này.
- [Docs #13](https://github.com/chanh-group/docs/pull/13): kế hoạch, báo cáo và evidence, base main.

Cả ba là PR thường, chưa merge. BE/UI vẫn cùng tên nhánh `fix/block-unblock-management`. Merge BE #99 sau review, rồi rerun workflow UI #77 để kiểm chứng với BE main đã có contract mới. Không tắt parity, đổi base hoặc thay biến BE ref toàn repo để bỏ qua phụ thuộc.

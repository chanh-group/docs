# Triển khai Thu hồi tin nhắn và dọn R2

Tài liệu này là runbook cho đợt D trong [kế hoạch lịch sử cuộc gọi và thu hồi](CALL_HISTORY_AND_MESSAGE_REVOCATION_PLAN.md). Áp dụng cho nhánh `feat/call-history-and-revocation` của BE/UI. **Không chạy các lệnh dưới đây trên database thật nếu chưa có bản sao lưu và cửa sổ triển khai.**

## 1. Contract và điều kiện

- **Thu hồi / Xóa với mọi người:** xóa hàng nội dung trong `messages` và `message_attachments`; giữ `message_tombstones` chỉ gồm định danh, loại nội dung, mốc thời gian và `client_msg_id` để retry gửi không làm sống lại tin. Object R2 được xóa bất đồng bộ qua `message_cleanup_jobs` sau thời gian hiệu lực PUT + khoảng đệm.
- **Xóa ở phía tôi:** chỉ tạo hàng trong `message_hidden_for_users`; không xóa nội dung DB/R2. Dấu ẩn còn hiệu lực sau khi người gửi thu hồi.
- Mốc lịch sử và đã đọc của thành viên được lưu độc lập với hàng `messages`. Người mới vào nhóm không xem được tin/tombstone trước lần gia nhập.
- Forward có file tạo object riêng; key cũ đang được nhiều tin dùng phải được tách trước khi bật hard revoke.
- Cần cấu hình R2 hoạt động và chạy ít nhất một cleanup worker. Các cờ trong `.env.example` mặc định `false` để deploy schema/code không tự xóa dữ liệu.

## 2. Thứ tự triển khai

1. Sao lưu PostgreSQL, ghi nhận bucket R2 và bố trí cửa sổ triển khai. Chạy `bun run db:migrate` để áp dụng migration đến **0034** trên DB đã chọn, **trước khi cho BE mới nhận traffic**. Xác nhận DB có `message_tombstones`, `message_cleanup_jobs`, `call_history_hidden_for_users`, `history_boundary_created_at` và `last_read_message_created_at`. Khởi động BE/UI mới với cả bốn cờ `MESSAGE_*` ở `false`.
2. Chạy `bun run db:backfill:revocation-boundaries`. Lệnh phải trả `unresolvedBoundaries=0` và `unresolvedReads=0`. Nếu khác 0, dừng; kiểm tra dữ liệu tham chiếu bị thiếu trước khi tiếp tục.
3. Bật `MESSAGE_COPY_ON_FORWARD_ENABLED=true` trên **mọi node BE**. Chờ rollout hoàn tất. Chạy `bun run db:backfill:shared-message-objects`; script chỉ chạy khi cờ copy đã bật và hard revoke còn tắt. Script sao chép key shared sang key riêng, kiểm tra `HEAD`, rồi đổi tham chiếu DB. Có thể chạy lại sau lỗi; object copy chưa được gắn sẽ được job ORPHAN dọn.
4. Chạy `bun run db:backfill:revoked-messages`. Script kiểm tra lại snapshot và key shared, sau đó đổi các hàng soft-deleted cũ thành tombstone, tạo job REVOKE và xóa nội dung cũ. Có thể chạy lại; mỗi lô là một transaction.
5. Kiểm tra các truy vấn ở mục 3. Chạy ca gửi/forward/thu hồi trên bucket thử nghiệm và xác nhận file forward vẫn tải được, file gốc về 404 sau cleanup. Bật `MESSAGE_SHARED_KEYS_VERIFIED=true`, rồi `MESSAGE_HARD_REVOKE_ENABLED=true` trên mọi node. Giữ cờ copy bật.
6. Bật `MESSAGE_CLEANUP_WORKER_ENABLED=true` trên node xử lý cleanup, theo dõi số job `FAILED`, `exhausted` và tuổi job. Worker có lease và `SKIP LOCKED`, nên nhiều node cùng chạy được; một node là đủ ở giai đoạn đầu.

## 3. Kiểm tra SQL sau từng bước

```sql
SELECT count(*) AS missing_boundary_snapshot FROM conversation_participants
WHERE history_boundary_message_id IS NOT NULL AND history_boundary_created_at IS NULL;

SELECT count(*) AS missing_read_snapshot FROM conversation_participants
WHERE last_read_message_id IS NOT NULL AND last_read_message_created_at IS NULL;

SELECT count(*) AS shared_live_keys FROM (
  SELECT a.bucket, a.object_key FROM message_attachments a
  JOIN messages m ON m.id = a.message_id AND m.deleted_at IS NULL
  GROUP BY a.bucket, a.object_key HAVING count(*) > 1
) shared;

SELECT status, purpose, count(*) AS jobs, min(created_at) AS oldest
FROM message_cleanup_jobs GROUP BY status, purpose ORDER BY status, purpose;

SELECT count(*) AS legacy_revoked_content FROM messages
WHERE deleted_at IS NOT NULL AND kind <> 'CALL';
```

Trước bước 5, hai cột `missing_*`, `shared_live_keys` và `legacy_revoked_content` phải đều bằng **0**. Sau bước 6, job đã tới `not_before` phải chuyển dần sang `COMPLETE`; kiểm tra `last_error` của job thất bại, không log key hay URL presigned ra kênh công khai.

`0034` thêm bảng ẩn **từng cuộc gọi cho từng người** trong tab lịch sử. `DELETE /api/calls/:id/history` chỉ ẩn mục lịch sử của người đang đăng nhập; nó không xóa cuộc gọi, marker trong chat hay lịch sử phía người kia. Endpoint chỉ chấp nhận cuộc gọi đã kết thúc và an toàn khi gọi lại. Sau khi deploy, kiểm tra việc xóa một mục, tải lại trang và xác nhận phía người kia vẫn thấy cuộc gọi.

## 4. Dừng và khôi phục

- Nếu backfill báo lỗi, giữ hard revoke tắt; sửa nguyên nhân rồi chạy lại. Không bật `MESSAGE_SHARED_KEYS_VERIFIED` dựa trên ước lượng.
- Nếu R2 lỗi sau khi hard revoke thành công, nội dung DB vẫn đã xóa. Job giữ trạng thái `FAILED` và retry; không khôi phục nội dung tin. Có thể tắt worker để điều tra rồi bật lại.
- Nếu cần dừng hard revoke mới, đặt `MESSAGE_HARD_REVOKE_ENABLED=false` trên mọi node. Giữ `MESSAGE_COPY_ON_FORWARD_ENABLED=true` để không tạo thêm shared key. Không rollback migration khi đã có tombstone/job.
- Object đã được cấp presigned GET trước Thu hồi còn dùng được cho đến khi R2 xóa object hoặc URL hết hạn. Nếu có CDN/custom domain, cần purge cache độc lập với worker.

## 5. Kiểm thử đã thực hiện trong nhánh

- Migration đến 0033 trên PostgreSQL 16 tạm; E2E có DB thật cho: boundary nhóm, hide-for-me trước Thu hồi, tombstone/reply, retry gửi, attachment cleanup/retry, dữ liệu soft-deleted cũ và key shared cũ.
- Unit, typecheck, lint và format cho BE/UI; UI kiểm tra redaction URL trong cache sau sự kiện realtime.
- E2E R2 dùng storage giả lập. Trước rollout thật vẫn cần chạy một smoke test `CopyObject`/`DeleteObject`/`HEAD` trên **bucket thử nghiệm** cùng cấu hình R2 dự kiến.

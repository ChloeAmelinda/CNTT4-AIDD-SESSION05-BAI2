# Bằng chứng kiểm chứng & Giải thích — Bài 02 (`ex02/app`)

## 1. Bảng đối chiếu Trước khi sửa vs Sau khi sửa

| STT | Điều cần kiểm | Trước khi sửa (`AGENTS.md` mơ hồ) | Sau khi sửa (`AGENTS.md` kiểm chứng được + Hội thoại 2) | Bằng chứng |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Hủy lịch (lưu vết dữ liệu) | Dòng `id=1` biến mất hoàn toàn khỏi bảng `bookings`; không có cột `cancelled_at` (`DELETE FROM bookings`). | Tự động migrate thêm cột `cancelled_at TEXT` trên DB cũ; hủy lịch chỉ cập nhật `cancelled_at` (ISO 8601), dòng `id=2` và `id=4` **vẫn còn trong bảng**. | `npm.cmd run show:bookings` trước & sau (Mục 2 bên dưới & `evidence/test-output.txt`) |
| 2 | API hủy lịch | Dùng `DELETE /api/bookings/:id` (`200`); gọi `PATCH /api/bookings/2/cancel` trả `404`. | Đã gỡ `DELETE /api/bookings/:id` (trả `404`); `PATCH /api/bookings/:id/cancel` trả `200 { ok: true, id, cancelledAt }` khi hủy lần đầu và `404` khi hủy lại hoặc không tồn tại. | `evidence/test-output.txt` (Mục 1, 3, 4) & `app/server/index.js` dòng 59–68 |
| 3 | Danh sách lịch đang hiệu lực (`GET /api/bookings`) | Truy vấn toàn bộ bảng `bookings`, không lọc `cancelled_at`. | Lọc `WHERE b.cancelled_at IS NULL`; sau khi hủy `id=2` và `id=4`, `GET /api/bookings?owner=Nam` trả về `[]`, `GET /api/bookings` chỉ trả lịch chưa hủy. | `evidence/test-output.txt` (Mục 2 & Mục 5) & `app/server/index.js` dòng 27–36 |
| 4 | Đặt lại khung giờ đã hủy (`POST /api/bookings`) | Kiểm tra trùng giờ trên mọi dòng trong bảng (không loại trừ dòng đã hủy). | Kiểm tra trùng giờ thêm `AND cancelled_at IS NULL`; đặt lại đúng `Phòng Mai (roomId=3), 2026-12-15, 14:00–15:30` trả `HTTP 201` (tạo `id=5`), đặt trùng lần nữa bị chặn `HTTP 409`. | `evidence/test-output.txt` (Mục 6 & Mục 7) & `app/server/index.js` dòng 48–53 |
| 5 | Giao diện `src/MyBookings.jsx` & Build | Gọi `fetch('/api/bookings/' + id, { method: 'DELETE' })`. | Gọi `fetch('/api/bookings/' + id + '/cancel', { method: 'PATCH' })`, giữ xác nhận 2 bước và khóa nút khi gửi; `npm.cmd run build` thành công (`1.47s`, 0 lỗi). | `app/src/MyBookings.jsx` dòng 48 & `evidence/test-output.txt` (Mục 9) |

---

## 2. Bằng chứng dữ liệu Trước – Sau (`npm.cmd run show:bookings`)

### A. Trước khi sửa (Hội thoại 1 — `DELETE /api/bookings/1` xóa cứng dòng dữ liệu)
Sau khi gọi `DELETE /api/bookings/1` (`HTTP 200`), bảng `bookings` mất hẳn dòng `id=1` (*Nam – Họp nhóm tuần*) và không có cột `cancelled_at`:

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┤
│ 0       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │
│ 1       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┘
```

### B. Sau khi sửa (Hội thoại 2 đọc `ex02/app/AGENTS.md` mới)
1. Khởi chạy server tự động chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` trên `data.db` hiện có (giữ nguyên `id=2`, `id=3`).
2. Hủy `id=2` và sau đó hủy `id=4` bằng `PATCH /api/bookings/:id/cancel` → trả `HTTP 200` kèm thời điểm `cancelledAt` chuẩn ISO 8601; gọi `GET /api/bookings?owner=Nam` trả về `[]`.
3. Đặt lại đúng khung giờ vừa hủy (`roomId: 3`, `2026-12-15`, `14:00–15:30`) bằng `POST /api/bookings` → trả `HTTP 201` (tạo `id=5`).
4. Kết quả `npm.cmd run show:bookings` sau khi kiểm chứng:

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ '2026-12-11T09:04:49.432Z' │
│ 1       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 2       │ 4  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ '2026-12-11T09:06:10.339Z' │
│ 3       │ 5  │ 3       │ 'Nam' │ 'Demo cho khach' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

**Đối chiếu trên bảng dữ liệu:**
- Kế toán tra lại được đầy đủ các lịch đã từng đặt rồi hủy (`id=2` và `id=4`) kèm mốc thời gian hủy chính xác trong cột `cancelled_at`.
- Khung giờ `Phòng Mai 2026-12-15 14:00–15:30` sau khi hủy đã đặt lại thành công thành dòng `id=5` (`cancelled_at = null`).

---

## 3. Giải thích bằng lời

Ban đầu `ex02/app/AGENTS.md` chỉ có 4 câu mang tính khẩu hiệu (*"Dữ liệu phải an toàn"*, *"API viết theo chuẩn REST"*), không nêu tên cột, phương thức HTTP hay tiêu chí kiểm chứng. Khi đọc những câu mơ hồ như vậy, agent mặc định chọn cách phổ biến nhất của REST là `DELETE /api/bookings/:id` kết hợp `DELETE FROM bookings`, làm mất hoàn toàn lịch sử khiến kế toán không tra lại được.

Sau khi viết lại [ex02/app/AGENTS.md](file:///c:/Users/Thu%20Trang/Downloads/homework-session-05-bank/ex02/app/AGENTS.md) thành các quy ước kiểm chứng được (tên cột `cancelled_at`, migration `ALTER TABLE` cho DB cũ, cấm `DELETE FROM bookings`, chốt endpoint `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` cho cả `GET` và `POST`, cùng 4 bước kiểm chứng bằng dữ liệu), mình mở một phiên Hội thoại 2 độc lập và **không nhắc lại bất kỳ quy tắc nào trong lời giao**. Agent mới tự đọc `AGENTS.md` đã sửa đúng đồng bộ cả DB, API lẫn giao diện `MyBookings.jsx`, và toàn bộ 4 tiêu chí đều vượt qua khi kiểm chứng độc lập bằng `npm.cmd run show:bookings`, API và `npm.cmd run build`.


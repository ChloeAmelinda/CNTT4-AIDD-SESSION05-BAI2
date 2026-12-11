# Quy ước dự án — Đặt phòng họp (`ex02/app`)

## 1. Dữ liệu & Lưu vết lịch hủy (`server/db.js`)
- Bảng `bookings` bắt buộc có cột `cancelled_at TEXT` (mặc định `NULL` cho lịch đang hiệu lực).
- Khi khởi tạo DB, nếu tệp `server/data.db` đã tồn tại nhưng bảng `bookings` chưa có cột `cancelled_at` (kiểm tra bằng `PRAGMA table_info(bookings)`), phải tự động chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` — không xóa dữ liệu hiện có.
- **Cấm xóa cứng (`DELETE FROM bookings`)** khi người dùng hủy lịch. Hủy lịch chỉ được `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` với thời điểm chuẩn ISO 8601 (`new Date().toISOString()`).

## 2. Hợp đồng API (`server/index.js`)
- **Hủy lịch:** `PATCH /api/bookings/:id/cancel`
  - Thành công: ghi `cancelled_at` và trả HTTP `200` với `{ ok: true, id, cancelledAt }`.
  - Không tìm thấy `id` hoặc lịch đã bị hủy trước đó (`cancelled_at IS NOT NULL`): trả HTTP `404` với `{ error: 'Không tìm thấy' }`.
  - Không dùng `DELETE /api/bookings/:id` để hủy lịch.
- **Xem danh sách lịch:** `GET /api/bookings` (có hoặc không có `?owner=...`)
  - Chỉ trả về các lịch chưa hủy (`b.cancelled_at IS NULL`), sắp xếp theo `b.date ASC, b.start_time ASC`.
- **Đặt lịch mới:** `POST /api/bookings`
  - Kiểm tra trùng khung giờ (`room_id = ? AND date = ? AND start_time < ? AND end_time > ?`) **chỉ tính các lịch chưa hủy (`AND cancelled_at IS NULL`)**.
  - Khung giờ của một lịch đã hủy phải đặt lại được bình thường (HTTP `201`).

## 3. Giao diện người dùng (`src/MyBookings.jsx`)
- Khi người dùng xác nhận hủy lịch, Frontend phải gọi `PATCH /api/bookings/:id/cancel`.
- Giữ bước xác nhận 2 bước (`Hủy lịch` → `Chắc chắn hủy` / `Giữ lại`), khóa nút khi đang gửi request và hiển thị thông báo lỗi tiếng Việt nếu API trả lỗi.
- Sau khi hủy thành công, lịch biến mất khỏi danh sách ngay lập tức và vẫn không hiện lại khi tải lại trang.

## 4. Tiêu chí kiểm chứng bắt buộc sau khi sửa
1. Hủy 1 lịch đang có → chạy `npm run show:bookings`: dòng lịch đó **vẫn còn trong bảng** và cột `cancelled_at` có giá trị thời gian ISO 8601 hợp lệ (không `null`).
2. Gọi `GET /api/bookings` (và tải lại màn hình Lịch của tôi): lịch đã hủy **không xuất hiện**.
3. Gọi `POST /api/bookings` với đúng `roomId`, `date`, `startTime`, `endTime` của lịch vừa hủy: tạo mới thành công (HTTP `201`).
4. Chạy `npm run build` thành công không lỗi (nếu đã cài `node_modules`).

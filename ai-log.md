# Nhật ký giao việc — Bài 02 (`ex02/app`)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `1. Mục tiêu: Biến quy ước mơ hồ thành quy ước kiểm được và chứng minh bằng dữ liệu. 2. Bối cảnh & Vấn đề: Dự án ex02/app đã có AGENTS.md, và agent đã dựng chức năng hủy theo đó. Kế toán phàn nàn: "Ai đặt rồi hủy, tôi không tra lại được." Xem dữ liệu bằng npm run show:bookings. 3. Quy tắc nghiệp vụ: Hủy lịch không xóa dòng dữ liệu, chỉ ghi thời điểm vào cancelled_at; API hủy là PATCH /api/bookings/:id/cancel; Lịch đã hủy không hiện trong danh sách; khung giờ đó đặt lại được. 4. Yêu cầu bài toán: ... làm cho tôi bài 2` | Phân tích mã nguồn `ex02/app` ở chế độ chỉ đọc; lập bảng 6 hạng mục `AGENTS.md` còn mơ hồ hoặc thiếu; đề xuất bản dự thảo `ex02/app/AGENTS.md` mới kiểm chứng được; trình bày kế hoạch thực nghiệm & xin xác nhận trước khi sửa file/tạo DB. | Đối chiếu trực tiếp với `ex02/app/AGENTS.md`, `server/db.js`, `server/index.js`, `src/MyBookings.jsx` thấy đúng nguyên nhân (đang dùng `DELETE FROM bookings` và `DELETE /api/bookings/:id`, chưa có cột `cancelled_at`). |
| 2 | `bắt đầu` | Khởi động server `ex02/app`, gọi `DELETE /api/bookings/1` (`HTTP 200`), kiểm tra `PATCH /api/bookings/2/cancel` (`HTTP 404`), xuất bảng `npm.cmd run show:bookings` chứng minh dòng `id=1` bị xóa mất và thiếu cột `cancelled_at`; sau đó cập nhật `ex02/app/AGENTS.md` (giữ nguyên source code để test Bước 4 ở hội thoại mới). | Đọc lại `ex02/app/AGENTS.md` thấy đủ 4 mục (schema + migration `cancelled_at`, hợp đồng API `PATCH /api/bookings/:id/cancel` + lọc `GET`/`POST`, UI `MyBookings.jsx`, 4 tiêu chí kiểm chứng); kiểm tra output `npm.cmd run show:bookings` chỉ còn `id=2` và `id=3`. |
| 3 | *(Chưa thực hiện — dành cho Bước 4 ở hội thoại mới)* `Sửa chức năng hủy lịch trong ex02/app theo đúng quy ước của dự án.` | *(Điền sau khi chạy hội thoại mới)* | *(Kiểm bằng: hủy 1 lịch → chạy `npm.cmd run show:bookings` thấy còn dòng + có `cancelled_at`, `GET /api/bookings` không hiện lịch đã hủy, `POST /api/bookings` đặt lại được đúng khung giờ vừa hủy)* |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:**
  1. **Sự cố thực thi trong phiên hiện tại:** Ở lần chạy thực nghiệm đầu tiên, agent gọi `npm run show:bookings` trực tiếp trên Windows PowerShell khiến lệnh bị chặn bởi `ExecutionPolicy` (`npm.ps1 cannot be loaded`), nên không chụp được bảng dữ liệu **trước** khi gọi `DELETE /api/bookings/1` (lệnh xóa đã chạy luôn sau đó).
  2. **Lỗi gốc của agent dựng tính năng trước đó (bối cảnh bài 2):** Do `AGENTS.md` cũ chỉ viết chung chung (*"Dữ liệu phải an toàn"*, *"API viết theo chuẩn REST"*), agent cũ đã dùng xóa cứng (`DELETE FROM bookings`) và endpoint `DELETE /api/bookings/:id`, đồng thời không tạo cột `cancelled_at` và không lọc `cancelled_at IS NULL` ở `GET`/`POST`.
- **Phát hiện bằng cách nào:**
  1. Thấy thông báo lỗi `PSSecurityException / UnauthorizedAccess` khi chạy `npm.ps1` trong output terminal.
  2. Đọc `server/index.js`, `server/db.js`, `src/MyBookings.jsx` và chạy thực tế `npm.cmd run show:bookings` sau khi hủy thấy dòng `id=1` biến mất khỏi bảng (chỉ còn `id=2`, `id=3`), gọi `PATCH /api/bookings/2/cancel` trả về `HTTP 404`.
- **Đã xử lý và kiểm lại ra sao:**
  1. Chuyển sang dùng `npm.cmd run show:bookings` để đọc thành công bảng `bookings` và chạy thêm request `PATCH /api/bookings/2/cancel` để có đủ bằng chứng cả DB lẫn API.
  2. Đã viết lại `ex02/app/AGENTS.md` thành các quy ước cụ thể, đo kiểm được (kèm quy tắc tự `ALTER TABLE` cho DB cũ và 4 tiêu chí kiểm chứng). Phần kiểm lại chức năng hủy sau khi sửa sẽ hoàn tất ở **Lần 3 (hội thoại mới)**.


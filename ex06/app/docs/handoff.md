# Bàn giao (Handoff)

## 1. Mục tiêu
Hoàn thiện chức năng đổi giờ đặt phòng (`PATCH /api/bookings/:id/reschedule`) sao cho giữ nguyên lịch sử đặt phòng theo đúng quy tắc nghiệp vụ.

## 2. Đã xong
- Giao diện đổi giờ trên frontend đã hoạt động, gọi `PATCH /api/bookings/:id/reschedule`.
- Backend đã kiểm tra đầu vào (`startTime`, `endTime`, `endTime > startTime`) và kiểm tra trùng giờ (`409` nếu trùng với lịch khác đang hoạt động).

## 3. Còn lại
- Backend hiện tại đang dùng `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?`, làm mất thông tin giờ cũ. Cần sửa lại để giữ lịch sử.

## 4. Quyết định đã chốt
- **Quy tắc đổi giờ (Chị Linh đã chốt)**: Đổi giờ **không được sửa dòng cũ**; phải đánh dấu hủy lịch cũ (`cancelled_at = <ISO timestamp>`) và tạo một dòng lịch mới với khung giờ mới (giữ nguyên `room_id`, `owner`, `title`, `date`).
- Nếu giờ mới bị trùng với lịch khác (`cancelled_at IS NULL`), trả về `409` và **không** hủy lịch cũ, **không** tạo lịch mới.

## 5. Bước tiếp
- Sửa `PATCH /api/bookings/:id/reschedule` trong `server/index.js`: thay câu lệnh `UPDATE ... SET start_time = ?, end_time = ?` bằng:
  1. `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`
  2. `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)`

## 6. Cách kiểm
- Chạy `npm run show:bookings` trước và sau khi đổi giờ một lịch:
  - Số dòng trong bảng `bookings` tăng thêm 1.
  - Dòng cũ vẫn còn nguyên `start_time`, `end_time` cũ và có giá trị `cancelled_at`.
  - Dòng mới có `start_time`, `end_time` mới và `cancelled_at` là `null`.
- Thử đổi sang giờ bị trùng với lịch khác đang hoạt động: API trả `409`, dòng cũ vẫn còn (`cancelled_at` là `null`), không có dòng mới nào được tạo.

# Nhật ký giao việc — EX06

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đổi giờ một lịch, xem `npm run show:bookings` và lập bảng đối chiếu. | Phát hiện `PATCH /reschedule` đang `UPDATE` đè dòng cũ nên mất giờ cũ. | Chạy `npm run show:bookings` thấy số dòng không tăng. |
| 2 | Viết lại `docs/handoff.md` đủ 6 mục: mục tiêu, đã xong, còn lại, quyết định đã chốt, bước tiếp, cách kiểm. | Tạo `docs/handoff.md` ghi rõ quyết định của chị Linh: không sửa dòng cũ, hủy cũ (`cancelled_at`) và tạo dòng mới. | Đọc `docs/handoff.md` kiểm tra đủ 6 mục và đúng quy tắc. |
| 3 | Đọc bản bàn giao rồi sửa chức năng đổi giờ. | Sửa `PATCH /api/bookings/:id/reschedule` trong `server/index.js` để hủy dòng cũ và `INSERT` dòng mới. | Đổi giờ `id=1` thành công (tăng lên `id=4`), thử đổi sang giờ trùng trả `409` và giữ nguyên `id=4`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Phiên trước không ghi quyết định "không sửa dòng cũ" vào `docs/handoff.md`, dẫn đến hội thoại sau dùng `UPDATE` đè trực tiếp.
- Phát hiện bằng cách nào: Lễ tân hỏi lịch `09:00` cũ đâu và kiểm tra `npm run show:bookings` thấy không có dòng lịch sử.
- Đã xử lý và kiểm lại ra sao: Bổ sung `docs/handoff.md` đầy đủ, sửa `server/index.js`. Kiểm lại cả trường hợp thành công và trùng giờ (`409`).

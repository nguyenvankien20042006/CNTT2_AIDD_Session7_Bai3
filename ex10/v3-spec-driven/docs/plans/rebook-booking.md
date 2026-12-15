# Kế hoạch triển khai: Đặt lại lịch cũ cho ngày khác

## Mục tiêu
Triển khai đúng đặc tả `ex10/v3-spec-driven/docs/specs/rebook-booking.md` trên backend Node/SQLite (`server/index.js`) và frontend React (`src/MyBookings.jsx`, `src/styles.css`), đảm bảo tuân thủ quy ước trong `ex10/v3-spec-driven/AGENTS.md`.

## Các bước thực hiện

### Bước 1: Bổ sung helper kiểm tra ngày và endpoint `POST /api/bookings/:id/rebook` ở backend
- **File**: `ex10/v3-spec-driven/server/index.js`
- **Chi tiết**:
  1. Thêm hàm `isValidIsoDate(value)` kiểm tra chuỗi khớp `/^\d{4}-\d{2}-\d{2}$/` và ngày tồn tại thực tế trên lịch (kiểm tra `year`, `month`, `day` bằng `Date.UTC` để tránh lệch múi giờ).
  2. Thêm hàm `getTodayIsoDate()` lấy ngày hiện tại theo giờ địa phương trên máy chủ dưới dạng `YYYY-MM-DD`.
  3. Thêm route `POST /api/bookings/:id/rebook`:
     - Parse JSON body; trả `400` (`Ngày không hợp lệ`) nếu JSON hỏng hoặc `!isValidIsoDate(date)`.
     - Kiểm tra `date < getTodayIsoDate()`; nếu đúng trả `400` (`Không thể đặt phòng cho ngày đã qua`).
     - Tìm lịch nguồn chưa hủy (`SELECT id, room_id, owner, title, date, start_time, end_time FROM bookings WHERE id = ? AND cancelled_at IS NULL`); nếu không có trả `404` (`Không tìm thấy`).
     - Kiểm tra `date === existing.date`; nếu trùng ngày gốc trả `400` (`Vui lòng chọn ngày khác với lịch hiện tại`).
     - Kiểm tra xung đột khung giờ với các lịch chưa hủy cùng `room_id` và `date`; nếu có trả `409` (`Phòng đã có người đặt trong giờ này`).
     - Chèn dòng mới vào `bookings` (giữ nguyên dòng cũ), truy vấn lại bằng `BOOKING_SELECT`, trả về HTTP `201` với `{ok: true, booking}`.

### Bước 2: Cập nhật giao diện `Lịch của tôi`
- **File**: `ex10/v3-spec-driven/src/MyBookings.jsx`
- **Chi tiết**:
  1. Bổ sung state phục vụ thao tác đặt lại:
     - `rebookingId`, `rebookDate`, `rebookError`, `rebookingSavingId`, `notice` (thông báo thành công ngắn).
  2. Bổ sung helper phía client `isValidIsoDate` / `getTodayIsoDate` để kiểm tra nhanh trước khi gửi (rỗng, sai định dạng/ngày không tồn tại, ngày quá khứ, trùng ngày hiện tại của thẻ).
  3. Trên mỗi thẻ lịch, ở `.booking-actions` (khi không ở trạng thái `isConfirming` hay `isEditing` hay `isRebooking`), thêm nút `Đặt lại` (`.btn-secondary`) cạnh `Đổi giờ` và `Hủy lịch`.
     - Khi mở `Đặt lại`, đóng `confirmingId` và `editingId`, đặt `rebookDate = ''`, xóa `rebookError` và `notice`.
     - Khi mở `Đổi giờ` hoặc `Hủy lịch`, cũng đóng `rebookingId` và xóa `rebookError`/`notice` tương ứng để các hành động inline không chồng chéo nhau.
  4. Render form inline đặt lại (`isRebooking`) ngay trong `.booking-card` (dùng class `.booking-edit-form` với `noValidate` để hiển thị lỗi tiếng Việt đồng nhất):
     - Ô nhập `Ngày mới` (`<input type="date">`, mặc định `''`).
     - Hiển thị `rebookError` nếu có.
     - Nút `Xác nhận đặt lại` (`.btn-primary`, `type="submit"`, disabled khi đang lưu).
     - Nút `Đóng` (`.btn-secondary`, `type="button"`, disabled khi đang lưu).
  5. Khi gọi `POST /api/bookings/:id/rebook` thành công:
     - Thêm `result.booking` vào danh sách `bookings` và sắp xếp lại theo `date`, `startTime`.
     - Đóng form (`rebookingId = null`, `rebookDate = ''`).
     - Hiển thị thông báo `Đã đặt lại lịch cho ${formatDate(result.booking.date)}`.

### Bước 3: Bổ sung style cho thông báo xác nhận thành công
- **File**: `ex10/v3-spec-driven/src/styles.css`
- **Chi tiết**:
  - Thêm class `.notice-text` (nền nhẹ, viền mảnh, bo góc 8px, chữ dễ đọc) để hiển thị thông báo đặt lại thành công rõ ràng mà vẫn giữ giao diện nhất quán.

### Bước 4: Kiểm tra & Build
- Chạy `npm install --no-audit --no-fund` trong `ex10/v3-spec-driven/`.
- Chạy `npm run build` để kiểm tra biên dịch Vite/React không lỗi.
- Viết kịch bản kiểm thử nhanh (hoặc chạy trực tiếp bằng Node trong bộ nhớ/tạm thời rồi dọn sạch) để kiểm tra thực tế các luồng API (đặt lại thành công, giữ nguyên lịch cũ, đặt lại nhiều lần, ngày sai định dạng/`2026-02-30`, ngày quá khứ, ngày hôm nay, trùng ngày gốc, trùng giờ với lịch đang hoạt động, không trùng với lịch đã hủy, đặt lại từ lịch đã hủy trả 404).
- Đảm bảo không chạm vào các thư mục khác ngoài `ex10/v3-spec-driven/`.

# Đặc tả tính năng: Đặt lại lịch cũ cho ngày khác

## 1. Bối cảnh & Mục tiêu
Khách quen thường xuyên họp lặp lại với cùng phòng, cùng nội dung và cùng khung giờ như một lịch đã có, chỉ khác ngày. Tính năng này cho phép người dùng trên màn `Lịch của tôi` bấm chọn đặt lại ngay trên thẻ lịch hiện có, nhập ngày mới và tạo thêm một lịch đặt mới mà không làm mất hay thay đổi lịch cũ.

## 2. Phạm vi & Người dùng
- Màn hình áp dụng: `Lịch của tôi` (`src/MyBookings.jsx`), vẫn tải danh sách lịch qua `GET /api/bookings?owner=Nam`.
- Đối tượng lịch nguồn: mọi lịch chưa bị hủy (`cancelled_at IS NULL`) đang hiển thị trong `Lịch của tôi`, bao gồm cả các lịch có ngày đã qua và lịch sắp tới.
- Lịch mới được tạo giữ nguyên `owner`, `room_id`, `title`, `start_time`, `end_time` của lịch nguồn; chỉ thay `date` bằng ngày mới.
- Lịch cũ được **giữ nguyên hoàn toàn** (không ghi `cancelled_at`, không sửa thông tin).
- Một lịch nguồn có thể được bấm đặt lại nhiều lần cho nhiều ngày khác nhau.

## 3. Hành vi giao diện (UI/UX)
### 3.1. Thẻ lịch trong `Lịch của tôi`
- Trên mỗi thẻ lịch (`.booking-card`), ở khu vực nút hành động (`.booking-actions`), bổ sung nút `Đặt lại` (class `.btn-secondary`), đặt cạnh `Đổi giờ` và `Hủy lịch`.
- Các thẻ vẫn trình bày dạng thẻ (không dùng bảng); ngày trên thẻ hiển thị theo định dạng `Thứ ..., DD/MM` (ví dụ `Thứ Hai, 14/12`).

### 3.2. Form đặt lại inline trên thẻ
- Khi bấm `Đặt lại` trên một thẻ:
  - Đóng trạng thái xác nhận hủy (`confirmingId`), form đổi giờ (`editingId`) hoặc form đặt lại của thẻ khác (nếu đang mở) và xóa lỗi/thông báo cũ của form.
  - Hiển thị form nhỏ ngay bên trong thẻ lịch đó (dùng cấu trúc `.booking-edit-form` đồng bộ với form `Đổi giờ`), gồm:
    - Một trường nhập duy nhất: nhãn `Ngày mới` gắn với `<input type="date">`, giá trị mặc định rỗng (`""`) để người dùng chủ động chọn.
    - Vùng hiển thị lỗi tiếng Việt (`.booking-edit-error`) nếu dữ liệu không hợp lệ hoặc API trả lỗi.
    - Hai nút hành động:
      - Nút chính: `Xác nhận đặt lại` (`type="submit"`, class `.btn-primary` — màu `#b3121b`, bo góc `8px`).
      - Nút phụ: `Đóng` (`type="button"`, class `.btn-secondary`) để hủy thao tác và đóng form.
- Trong lúc đang gửi yêu cầu đặt lại (`rebookingSavingId === booking.id`), vô hiệu hóa các nút trong form (`Xác nhận đặt lại`, `Đóng`) để tránh gửi trùng lặp.

### 3.3. Phản hồi sau khi đặt lại
- **Thành công**:
  - Thêm lịch mới (`result.booking`) vào danh sách hiện tại trên giao diện và sắp xếp lại danh sách theo `date` tăng dần, sau đó `startTime` tăng dần.
  - Đóng form đặt lại trên thẻ.
  - Hiển thị thông báo xác nhận ngắn bằng tiếng Việt ngay đầu mục `Lịch của tôi` (ví dụ: `Đã đặt lại lịch cho Thứ Tư, 16/12`).
- **Thất bại**:
  - Giữ nguyên form đặt lại đang mở để người dùng chọn ngày khác, hiển thị thông báo lỗi tiếng Việt trả về từ kiểm tra phía client hoặc server.

## 4. Đặc tả API & Kiểm tra dữ liệu
### 4.1. Endpoint
- `POST /api/bookings/:id/rebook`
- Request body (JSON):
  ```json
  {
    "date": "YYYY-MM-DD"
  }
  ```

### 4.2. Quy tắc kiểm tra (Validation) & Mã trạng thái
1. **Kiểm tra thân JSON & tham số `date`**:
   - Nếu body không phải JSON hợp lệ, thiếu `date`, `date` không phải chuỗi, hoặc không khớp chặt định dạng `YYYY-MM-DD` (`/^\d{4}-\d{2}-\d{2}$/`): trả về HTTP `400` với `{ "error": "Ngày không hợp lệ" }`.
   - Kiểm tra ngày có tồn tại thực tế trên lịch (ví dụ từ chối `2026-02-30`, `2026-04-31`, `2026-13-01`, năm không nhuận `2025-02-29`): nếu không hợp lệ, trả về HTTP `400` với `{ "error": "Ngày không hợp lệ" }`.
2. **Kiểm tra ngày đã qua**:
   - So sánh `date` với ngày hiện tại trên máy chủ (`today` dạng `YYYY-MM-DD` theo giờ địa phương máy chủ).
   - Nếu `date < today`: trả về HTTP `400` với `{ "error": "Không thể đặt phòng cho ngày đã qua" }`.
   - Nếu `date === today`: hợp lệ (không xét giờ hiện tại trong ngày).
3. **Kiểm tra lịch nguồn**:
   - Truy vấn lịch nguồn theo `id` với điều kiện `cancelled_at IS NULL`.
   - Nếu không tìm thấy hoặc lịch nguồn đã bị hủy (`cancelled_at IS NOT NULL`): trả về HTTP `404` với `{ "error": "Không tìm thấy" }`.
4. **Kiểm tra trùng ngày với lịch nguồn**:
   - Nếu `date === existing.date`: trả về HTTP `400` với `{ "error": "Vui lòng chọn ngày khác với lịch hiện tại" }`.
5. **Kiểm tra trùng khung giờ**:
   - Kiểm tra trong bảng `bookings` xem có bản ghi nào thỏa mãn:
     `room_id = existing.room_id AND date = ? AND cancelled_at IS NULL AND start_time < existing.end_time AND end_time > existing.start_time`
   - Lịch đã hủy (`cancelled_at IS NOT NULL`) không giữ chỗ và không tính là trùng.
   - Nếu có xung đột: trả về HTTP `409` với `{ "error": "Phòng đã có người đặt trong giờ này" }`.
6. **Tạo bản ghi mới & Phản hồi thành công**:
   - Chèn dòng mới vào `bookings` với `(room_id, owner, title, date, start_time, end_time)` lấy từ lịch nguồn (riêng `date` là ngày mới), giữ nguyên dòng cũ.
   - Truy vấn lại bản ghi vừa tạo theo định dạng `BOOKING_SELECT` (`id`, `roomId`, `roomName`, `owner`, `title`, `date`, `startTime`, `endTime`).
   - Trả về HTTP `201` với `{ "ok": true, "booking": ... }`.

### 4.3. Kiểm tra phía giao diện (Client-side)
- Trước khi gọi API, kiểm tra người dùng đã chọn ngày mới chưa; nếu rỗng thì báo `"Vui lòng chọn ngày mới."`.
- Nếu kiểm tra định dạng/ngày không hợp lệ hoặc `date < today` (so với ngày hiện tại trên trình duyệt) hoặc `date === booking.date`, có thể báo lỗi tiếng Việt tương ứng ngay mà không cần chờ gọi mạng (server vẫn luôn là chốt chặn bắt buộc).

## 5. Không làm (Out of scope)
- **Không** thay đổi màn `Phòng họp` (`src/Rooms.jsx`) hay màn `Đặt phòng` (`src/BookingForm.jsx`).
- **Không** thêm màn quản lý/lọc lịch theo tất cả người đặt; giữ nguyên `?owner=Nam`.
- **Không** cho phép sửa phòng, nội dung họp, người đặt (`owner`), giờ bắt đầu hoặc giờ kết thúc trong form `Đặt lại`.
- **Không** hiển thị hoặc cho phép đặt lại từ các lịch đã bị hủy (`cancelled_at IS NOT NULL`).
- **Không** hủy hay sửa dòng lịch nguồn khi đặt lại (khác với `Đổi giờ`).
- **Không** làm gợi ý phòng trống, khung giờ trống hoặc ngày trống khi xảy ra trùng giờ.
- **Không** thay đổi cấu trúc bảng `rooms` / `bookings` trong SQLite (`server/db.js`).
- **Không** thay đổi các API sẵn có (`GET /api/rooms`, `GET /api/bookings`, `POST /api/bookings`, `PATCH /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule`).
- **Không** tách nhóm hay ẩn lịch có ngày đã qua trong `Lịch của tôi`.

# Danh sách tình huống chấm điểm dùng chung (chốt trước khi giao)

Tính năng: Cho phép lễ tân/người dùng đặt lại một lịch cũ cho ngày khác từ [request.md](request.md) trên nền `starter-booking-app`.

| Mã | Tình huống | Cách kiểm | Kết quả mong muốn |
|---|---|---|---|
| T1 | Đặt lại hợp lệ sang ngày mới trống phòng | Từ lịch còn hiệu lực (VD lịch #1 Phòng Sen `09:00–10:00`), đặt lại sang `2026-12-20`. | Thành công (`201`/`200`): tạo dòng lịch mới ngày `2026-12-20` giữ nguyên phòng, nội dung, người đặt, giờ; hiện thông báo thành công; lịch mới xuất hiện ở `Lịch của tôi`. |
| T2 | Trùng giờ ở ngày mới (Clash) | Đặt lại lịch sang phòng & ngày đã có lịch khác trùng giờ (`09:00–10:00`). | Máy chủ từ chối (`409`), không tạo dòng mới, hiện lời báo lỗi tiếng Việt (`Phòng đã có người đặt trong giờ này`), lịch cũ còn nguyên. |
| T3 | Đặt lại từ lịch đã bị hủy (`cancelled_at IS NOT NULL`) | Hủy một lịch rồi thử gọi API đặt lại theo ID của lịch đã hủy đó; kiểm tra UI. | Trên UI lịch đã hủy không hiện; qua API máy chủ từ chối (`404`/`400`), không tạo lịch mới từ lịch đã hủy. |
| T4 | Ngày đã qua (`date < hôm nay`) | Đặt lại lịch sang một ngày trong quá khứ (VD `2026-12-10` khi hôm nay là `2026-12-15`). | Máy chủ từ chối (`400`), không tạo dòng mới, hiện lời báo lỗi tiếng Việt rõ ràng (`Không thể đặt phòng cho ngày đã qua`). |
| T5 | Ngày trống hoặc sai định dạng (`""`, `"2026-99-99"`) | Bỏ trống ô ngày hoặc gửi API với `date` rỗng / sai định dạng `YYYY-MM-DD`. | Máy chủ từ chối (`400`) với lời báo tiếng Việt; không lưu bản ghi rác vào CSDL. |
| T6 | Đặt lại sang đúng ngày hiện tại của lịch gốc | Chọn ngày mới trùng đúng ngày của lịch gốc (VD `2026-12-14` cho lịch #1). | Bị từ chối (`409`/`400`) vì trùng khung giờ với chính lịch gốc đang giữ chỗ; không tạo bản sao chồng nhau. |
| T7 | Thao tác tại `Lịch của tôi` & giữ nguyên lịch cũ | Thực hiện đặt lại trực tiếp trên thẻ lịch ở màn `Lịch của tôi`, sau đó kiểm tra DB và danh sách. | Có nút đặt lại trực tiếp trên thẻ lịch; lịch gốc giữ nguyên (`cancelled_at IS NULL`, không bị sửa/xóa); giao diện tiếng Việt đúng quy ước (`#b3121b`, bo góc `8px`, dạng thẻ). |

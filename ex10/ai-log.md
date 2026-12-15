# Nhật ký giao việc (`ex10` — So sánh 3 cách giao)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Bản 1 — Một câu) | `Trong dự án ex10/v1-one-sentence, hãy làm tính năng cho phép bấm một cái để đặt lại một lịch cũ cho ngày khác theo yêu cầu ở ex10/docs/request.md. Chỉ sửa các tệp trong ex10/v1-one-sentence, không chạm vào các thư mục khác. Sau khi làm xong, chạy npm install --no-audit --no-fund và npm run build trong ex10/v1-one-sentence để kiểm tra build rồi báo lại những file đã sửa và những gì bạn đã làm.` | Thêm nút `Đặt lại`, form gợi ý sẵn `+7 ngày`, dòng tóm tắt `.booking-rebook-summary`, thông báo `.notice-text`, và `POST /api/bookings/:id/rebook` kiểm tra định dạng ISO và trùng giờ. | Chạy 7 tình huống đã chốt trong `ex10/docs/test-scenarios.md`: phát hiện **T4 (ngày đã qua)** bị lọt (`201 OK` cho phép đặt vào `2026-12-10`) và agent tự thêm nhiều chi tiết giao diện không hỏi trước. |
| 2 (Bản 2 — Lời giao dài) | `Trong dự án ex10/v2-long-prompt, hãy xây dựng tính năng đặt lại một lịch cũ sang ngày khác dựa trên yêu cầu "Khách quen hay họp lại y như lần trước, chỉ khác ngày. Cho mình bấm một cái để đặt lại được không?". Yêu cầu cụ thể: 1. Trên giao diện màn hình "Lịch của tôi" (src/MyBookings.jsx), ở mỗi thẻ lịch hãy thêm nút "Đặt lại"... 2. Ở phía máy chủ (server/index.js), thêm API endpoint POST /api/bookings/:id/rebook... 3. Nếu trùng giờ thì trả HTTP 409... 4. Chỉ sửa các tệp trong ex10/v2-long-prompt, tuân thủ ex10/v2-long-prompt/AGENTS.md...` | Cài đúng form inline với `Đặt lại`, `Xác nhận đặt lại`, `Đóng` và `POST /api/bookings/:id/rebook` có kiểm tra ngày quá khứ, ngày không tồn tại, trùng giờ, giữ nguyên lịch cũ; chạy build và test API đạt. | Chạy cùng 7 tình huống đã chốt: đạt T1–T7 (T6 trả `409` trùng giờ), không lưu spec/plan nào trong repo. |
| 3A (Bản 3 — Hỏi đáp) | `Chúng ta sẽ làm tính năng đặt lại một lịch cũ cho ngày khác trên ex10/v3-spec-driven theo quy trình: hỏi đáp -> viết spec -> lập plan -> làm. Bước hiện tại (chỉ hỏi đáp, CHƯA viết spec hay sửa code): hãy đọc ex10/docs/request.md, ex10/v3-spec-driven/AGENTS.md và mã nguồn trong ex10/v3-spec-driven/. Sau đó liệt kê danh sách các câu hỏi cần chốt rõ với người đặt hàng...` | Agent đặt 11 câu hỏi trúng các điểm mù: giữ vs hủy lịch cũ, phạm vi `owner=Nam`, lịch quá khứ làm nguồn, lịch đã hủy, luồng inline vs chuyển màn hình, định dạng ngày thực trên lịch, ngày hôm nay, trùng ngày gốc. | Đọc từng câu hỏi và trả lời chốt đầy đủ trước khi cho viết spec. |
| 3B (Bản 3 — Spec -> Plan -> Làm) | Trả lời đủ 11 câu hỏi và giao: `1. Viết spec vào ex10/v3-spec-driven/docs/specs/rebook-booking.md (ghi rõ cả phần Không làm). 2. Lập plan vào ex10/v3-spec-driven/docs/plans/rebook-booking.md. 3. Sửa code trong ex10/v3-spec-driven/ theo đúng spec và plan, sau đó chạy npm install --no-audit --no-fund và npm run build...` | Sinh đầy đủ `docs/specs/rebook-booking.md`, `docs/plans/rebook-booking.md`, sửa backend/frontend đúng từng mục và chạy `npm run build` + kiểm thử API. | Chạy cùng 7 tình huống trong `ex10/docs/test-scenarios.md`: đạt 7/7 chính xác từng mã lỗi và hành vi; đọc lại spec/plan xác nhận đầy đủ cho người khác tiếp nhận. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Bộ tiêu chí chấm chung | Chốt 7 tình huống (T1–T7) trong `ex10/docs/test-scenarios.md` trước khi giao bất kỳ bản nào. | Đảm bảo so sánh công bằng, tránh sửa tiêu chí chạy theo kết quả của agent. |
| Quy tắc cho Bản 3 (Theo spec) | Giữ nguyên lịch cũ, phạm vi `owner=Nam`, form inline trong `Lịch của tôi`, ô ngày mặc định rỗng, chặn ngày đã qua (`< hôm nay`) và ngày không tồn tại, cho phép hôm nay, chặn trùng ngày gốc (`400`) và trùng giờ (`409`). | Chốt dứt điểm mọi điểm mơ hồ của `ex10/docs/request.md` trước khi code, thống nhất từ server đến UI. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Ở Bản 1 (Một câu), agent **làm thiếu** kiểm tra ngày đã qua (cho phép đặt lại vào `2026-12-10` — trả `201 OK`) và **tự đoán/tự thêm** tính năng gợi ý mặc định `+7 ngày`, khung xem trước `.booking-rebook-summary`, nút `Đặt lại lịch` và thanh thông báo `.notice-text`.
- Phát hiện bằng cách nào: Dùng cùng bộ 7 tình huống đã chốt (`T1–T7`) kiểm tra API và đọc lại mã nguồn `server/index.js` + `src/MyBookings.jsx` của cả 3 bản.
- Đã xử lý và kiểm lại ra sao: Ghi nhận nguyên trạng làm bằng chứng trong bảng so sánh [comparison-report.md](docs/comparison-report.md) để rút ra kết luận khi nào cần dùng spec và khi nào có thể giao ngắn gọn.

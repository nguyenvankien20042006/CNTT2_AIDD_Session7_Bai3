# So sánh ba cách giao cùng một tính năng (`ex10`)

- Yêu cầu gốc: [request.md](request.md) — *"Khách quen hay họp lại y như lần trước, chỉ khác ngày. Cho mình bấm một cái để đặt lại được không?"*
- Bộ tình huống chấm điểm (đã chốt trước khi giao): [test-scenarios.md](test-scenarios.md)
- Ba bản sao độc lập (mỗi bản thực hiện ở một hội thoại mới riêng biệt):
  1. **Một câu**: `ex10/v1-one-sentence/`
  2. **Lời giao dài tự viết**: `ex10/v2-long-prompt/`
  3. **Hỏi đáp -> Spec -> Plan -> Làm**: `ex10/v3-spec-driven/`

---

## 1. Kết quả thử cùng 7 tình huống trên cả ba bản

| Tình huống | Một câu (`v1`) | Lời giao dài (`v2`) | Theo spec (`v3`) |
|---|---|---|---|
| **T1. Đặt lại hợp lệ sang ngày mới trống phòng (`2026-12-20`)** | **Đạt** — `201`, tạo dòng mới ngày `2026-12-20` giữ nguyên phòng/giờ/tiêu đề. | **Đạt** — `201`, tạo dòng mới ngày `2026-12-20` giữ nguyên thông tin. | **Đạt** — `201`, tạo dòng mới ngày `2026-12-20` giữ nguyên thông tin. |
| **T2. Trùng giờ ở ngày mới (`2026-12-22`)** | **Đạt** — `409 {"error":"Phòng đã có người đặt trong giờ này"}`. | **Đạt** — `409 {"error":"Phòng đã có người đặt trong giờ này"}`. | **Đạt** — `409 {"error":"Phòng đã có người đặt trong giờ này"}`. |
| **T3. Đặt lại từ lịch đã hủy (`#2` sau khi cancel)** | **Đạt** — `404 {"error":"Không tìm thấy"}`, lịch đã hủy không hiện trên UI. | **Đạt** — `404 {"error":"Không tìm thấy"}`, lịch đã hủy không hiện trên UI. | **Đạt** — `404 {"error":"Không tìm thấy"}`, lịch đã hủy không hiện trên UI. |
| **T4. Ngày đã qua (`2026-12-10` khi hôm nay là `2026-12-15`)** | **KHÔNG ĐẠT** — Máy chủ trả `201 {"ok":true}` và lưu lịch vào ngày quá khứ `2026-12-10` (chỉ kiểm định dạng ISO, không kiểm `< hôm nay`). | **Đạt** — `400 {"error":"Không thể đặt lại vào ngày trong quá khứ"}`. | **Đạt** — `400 {"error":"Không thể đặt phòng cho ngày đã qua"}`. |
| **T5. Ngày trống / sai định dạng (`""`, `2026-02-30`)** | **Đạt** — `400 {"error":"Ngày chưa hợp lệ"}`. | **Đạt** — `400` (`"Vui lòng chọn ngày mới"` / `"Ngày đặt lại chưa hợp lệ"`). | **Đạt** — `400 {"error":"Ngày không hợp lệ"}`. |
| **T6. Đặt lại sang đúng ngày của lịch gốc (`#2`, `2026-12-15`)** | **Đạt** — `400 {"error":"Vui lòng chọn ngày khác với lịch cũ"}`. | **Đạt (gián tiếp)** — Không chặn riêng lỗi cùng ngày mà rơi vào kiểm tra trùng giờ `409 {"error":"Phòng đã có người đặt trong giờ này"}`. | **Đạt** — `400 {"error":"Vui lòng chọn ngày khác với lịch hiện tại"}`. |
| **T7. Thao tác tại `Lịch của tôi` & giữ nguyên lịch gốc** | **Đạt một phần** — Có nút `Đặt lại` trên thẻ, giữ nguyên lịch gốc trong DB, đúng màu `#b3121b`/bo góc `8px`; nhưng nút xác nhận đặt tên `Đặt lại lịch` và tự điền sẵn `+7 ngày`. | **Đạt** — Có nút `Đặt lại` trên thẻ, nút `Xác nhận đặt lại` + `Đóng`, giữ nguyên lịch gốc, đúng quy ước UI. | **Đạt** — Đúng nút `Đặt lại` -> `Xác nhận đặt lại` + `Đóng`, ô ngày để trống mặc định, giữ nguyên lịch gốc, đúng quy ước UI. |

---

## 2. So sánh các khía cạnh khác

| Tiêu chí so sánh | Một câu (`v1`) | Lời giao dài (`v2`) | Theo spec (`v3`) |
|---|---|---|---|
| **Thời gian & công sức bạn bỏ ra** | **Ít nhất lúc đầu** (~1 phút gõ 1 câu), nhưng mất thời gian rà soát/sửa lỗi về sau (phải tự phát hiện lỗi đặt ngày quá khứ T4). | **Trung bình – khá nhiều ngay từ đầu** (phải tự nghĩ trước toàn bộ thiết kế UI, tên endpoint, mã lỗi 400/409, edge cases để viết thành 1 đoạn prompt dài). | **Nhiều hơn ở bước chuẩn bị** (đọc & trả lời 11 câu hỏi làm rõ của agent, duyệt spec và plan trước khi code), nhưng lúc chạy & nghiệm thu **nhanh và chắc nhất**, không phải sửa lại. |
| **Thứ agent tự thêm / tự đoán** | Tự đoán khá nhiều: gợi ý mặc định `+7 ngày` (`addDays`), thêm khung xem trước `.booking-rebook-summary`, thêm `.notice-text`, đặt tên nút `Đặt lại lịch`, tự bỏ qua kiểm tra ngày quá khứ, tự mặc định vẫn giữ `owner=Nam`. | Ít tự đoán hơn vì prompt đã khóa UI và endpoint; chỉ tự thêm `flex-wrap: wrap` cho `.booking-actions` và tự quyết thông báo khi cùng ngày gốc dùng chung `409` trùng giờ. | **Gần như bằng 0**: mọi quyết định (giữ lịch cũ, `owner=Nam`, cho phép nguồn là lịch cũ quá khứ, ngày hôm nay được đặt, ô ngày mặc định rỗng, không gợi ý phòng trống, không sửa bảng DB) đều đã được chốt rõ trong Q&A và ghi vào mục `Không làm` của spec. |
| **Người khác đọc lại được gì** | Chỉ đọc được code (`server/index.js`, `MyBookings.jsx`, `styles.css`); không biết vì sao lại gợi ý `+7 ngày`, vì sao không chặn ngày quá khứ hay phạm vi có gồm lễ tân xem toàn bộ lịch không. | Vẫn chỉ có code để đọc lại; toàn bộ yêu cầu nằm trong lịch sử chat hội thoại giao việc chứ không lưu trong repo. | Đọc được đầy đủ tài liệu trong repo: [rebook-booking.md (spec)](../v3-spec-driven/docs/specs/rebook-booking.md) (có bối cảnh, phạm vi, quy tắc API/UI và mục `Không làm`) và [rebook-booking.md (plan)](../v3-spec-driven/docs/plans/rebook-booking.md). |

---

## 3. Kết luận

- **Nên chọn cách nào cho bài toán này?**
  **Chọn cách 3 (Hỏi đáp -> Spec -> Plan -> Làm)**. Chỉ từ một câu ngắn của lễ tân (*"Cho mình bấm một cái để đặt lại được không?"*), ẩn bên dưới có rất nhiều điểm dễ hiểu khác nhau (giữ hay hủy lịch cũ, xem lịch của `Nam` hay tất cả nhân viên, xử lý lịch đã hủy, ngày đã qua, ngày không tồn tại trên lịch, trùng ngày gốc). Bước hỏi đáp trước khi viết spec giúp phơi bày hết các điểm mờ trước khi viết một dòng code nào, tránh lỗi âm thầm như ở bản `v1` (cho đặt vào quá khứ) và để lại tài liệu spec + plan rõ ràng trong repo cho người sau.
- **Khi nào có thể chọn cách khác?**
  - **Chọn "Một câu"**: chỉ nên dùng khi làm thử nghiệm nhanh (prototype vứt đi), sửa một lỗi rất nhỏ đã quá rõ (ví dụ đổi màu nút, sửa chính tả một câu thông báo) hoặc tác vụ một-lần không cần bảo trì.
  - **Chọn "Lời giao dài"**: phù hợp với tác vụ quy mô nhỏ–vừa mà **chính bạn đã nắm chắc mọi chi tiết kỹ thuật và biên nghiệp vụ** (không cần hỏi thêm ai), chỉ dùng một lần và không yêu cầu lưu lại spec/plan làm tài liệu cho nhóm.

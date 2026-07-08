# V-AELTIS — Bàn giao thiết kế cho Dev

## Nội dung gói bàn giao
- `V-AELTIS-Landing.html` — trang Landing (marketing/giới thiệu).
- `V-AELTIS-Dashboard.html` — toàn bộ app: guest shell (Trang chủ/Thư viện đề thi/Bảng giá), đăng nhập/đăng ký, Dashboard học viên, Luyện Speaking (rules → device check → fullscreen exam → kết quả), Luyện Writing, Thư viện đề thi, Pomodoro, Giới thiệu bạn bè, Cá nhân, Nâng cấp.
- `support.js` — runtime bắt buộc, nạp bởi cả 2 file HTML trên (component engine: `<sc-if>`, `<sc-for>`, template holes...). Không sửa file này.
- `image-slot.js` — web component `<image-slot>` dùng cho các vùng cần ảnh do người dùng/admin tự kéo-thả vào (avatar, camera preview...).

## Cách mở xem
Mở trực tiếp `V-AELTIS-Landing.html` hoặc `V-AELTIS-Dashboard.html` bằng trình duyệt (double-click hoặc kéo vào tab). Không cần server, không cần build.

## Kiến trúc kỹ thuật
Mỗi file `.html` là một **Design Component**: file HTML đơn, tự chứa, gồm:
1. Một khối template (đánh dấu `<x-dc>...</x-dc>` khi xem source) chứa toàn bộ markup, style **inline** (không dùng class CSS ngoài trừ vài rule bắt buộc trong `<style>` cho `@font-face`/`@keyframes`).
2. Một class logic JS (`class Component extends DCLogic`) chứa toàn bộ state, side-effects, và hàm `renderVals()` trả về dữ liệu/handler cho template.
3. `support.js` diễn giải template + chạy class logic — bắt buộc load trước bằng `<script src="./support.js"></script>` (đã có sẵn trong file, không cần chỉnh).

### Điểm dev cần biết khi tích hợp vào codebase thật (React/Vue/...)
- **State & data**: toàn bộ dữ liệu hiện là mock, khai báo trong `componentDidMount()`/`state = {...}` của class logic (tìm thẻ `<script data-dc-script>` ở cuối file). Cần thay bằng API thật (auth, exam data, quests, pomodoro, study plan...).
- **Điều hướng trang**: dùng state nội bộ (`this.state.page`, các cờ `showXxxPage`) thay vì router — khi chuyển sang codebase thật nên map sang route thật (React Router/Next.js).
- **LocalStorage**: dùng để lưu tạm lịch học tuần (`vaeltis_studyplan`), theme (`vaeltis_dark`), ngôn ngữ (`vaeltis_lang`) — thay bằng lưu server-side nếu cần đồng bộ nhiều thiết bị.
- **Media thật**: mic/camera trong luồng thi Speaking hiện là mock UI, chưa nối MediaRecorder/WebRTC thật — cần dev bổ sung khi tích hợp chấm điểm AI thật.
- **Style**: toàn bộ style là inline (không có file CSS riêng) — nếu chuyển sang component framework khác, khuyến khích trích xuất thành theme tokens (màu, spacing đã dùng nhất quán, xem bảng màu bên dưới) thay vì copy inline y nguyên.

## Bảng màu chính
- Nền trang: `#FFFBF2` (sáng) / `#12161D` (tối)
- Nền thẻ/card: `#FFFFFF` (sáng) / `#1B212B` (tối)
- Chữ chính: `#17202B` (sáng) / `#EDEFF3` (tối)
- Chữ phụ: `#5B6472`, chữ mờ: `#8A99AD`
- Viền: `rgba(23,32,43,0.07–0.12)`
- Accent cam thương hiệu: dùng trong nút CTA, tiến độ, điểm số.

Dark mode và chuyển ngôn ngữ (VI/EN) đã có state nền tảng trong Dashboard nhưng **chưa nối đầy đủ vào toàn bộ UI** — đây là phần còn dang dở, sẽ hoàn thiện ở bản cập nhật tiếp theo trước khi bàn giao final.

## Font
`Inter` (Google Fonts, đã import trong `<helmet>` mỗi file).
# landingpage

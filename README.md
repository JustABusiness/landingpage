# V-AELTIS — Bàn giao thiết kế cho Dev

## Nội dung gói bàn giao
- `V-AELTIS-Landing.html` — trang Landing (marketing/giới thiệu), responsive mobile + hamburger menu.
- `V-AELTIS-Dashboard.html` — toàn bộ app: guest shell (Trang chủ/Thư viện đề thi/Bảng giá), đăng nhập/đăng ký, Dashboard học viên, Luyện Speaking (rules → device check → fullscreen exam → kết quả), Luyện Writing, Thư viện đề thi, Pomodoro, Giới thiệu bạn bè, Cá nhân, Nâng cấp. Đầy đủ responsive mobile (bottom tab bar, hamburger menu full-screen, floating chat FAB) + dark mode + PWA.
- `support.js` — runtime bắt buộc, nạp bởi cả 2 file HTML trên (component engine: `<sc-if>`, `<sc-for>`, template holes...). Không sửa file này.
- `image-slot.js` — web component `<image-slot>` dùng cho các vùng cần ảnh do người dùng/admin tự kéo-thả vào (avatar, camera preview, examiner 3D...).
- `manifest.json` — Web App Manifest cho PWA (tên, icon, theme color, display: standalone).
- `sw.js` — Service worker tối giản (cache-first cho shell, cho phép "Add to Home Screen" hoạt động khi deploy lên HTTPS thật).
- `icons/icon-192.png`, `icons/icon-512.png` — icon app dùng cho manifest + home screen.

## Cách mở xem
Mở trực tiếp `V-AELTIS-Landing.html` hoặc `V-AELTIS-Dashboard.html` bằng trình duyệt (double-click hoặc kéo vào tab). Không cần server, không cần build. **Lưu ý:** service worker (PWA cài đặt thật, "Add to Home Screen") chỉ hoạt động khi deploy lên domain HTTPS thật (hoặc localhost) — mở file trực tiếp qua `file://` sẽ không đăng ký được service worker, đây là giới hạn bảo mật của trình duyệt chứ không phải lỗi.

## Kiến trúc kỹ thuật
Mỗi file `.html` là một **Design Component**: file HTML đơn, tự chứa, gồm:
1. Một khối template (đánh dấu `<x-dc>...</x-dc>` khi xem source) chứa toàn bộ markup, style **inline** (không dùng class CSS ngoài trừ vài rule bắt buộc trong `<style>` cho `@font-face`/`@keyframes`).
2. Một class logic JS (`class Component extends DCLogic`) chứa toàn bộ state, side-effects, và hàm `renderVals()` trả về dữ liệu/handler cho template.
3. `support.js` diễn giải template + chạy class logic — bắt buộc load trước bằng `<script src="./support.js"></script>` (đã có sẵn trong file, không cần chỉnh).

### Responsive / Mobile
- Cả 2 trang tự phát hiện màn hình di động bằng `window.innerWidth < 860` (nghe sự kiện `resize`), lưu vào state `isMobile`, và chuyển hàng loạt style/layout theo state đó (ẩn sidebar desktop → hiện hamburger + menu full-screen + thanh tab dưới cùng, thu nhỏ padding, gộp lưới nhiều cột thành 1 cột...).
- Đây KHÔNG phải media query CSS thật — khi tích hợp vào codebase production, khuyến khích dev thay bằng CSS breakpoint chuẩn (`@media (max-width: 860px)`) để tránh phụ thuộc JS resize listener và tránh nhấp nháy khi resize.
- Các lưới nhiều cột dùng `grid-template-columns: repeat(auto-fit, minmax(...))` nên tự co giãn theo container mà không cần JS — phần này đã responsive thuần CSS.

### Điểm dev cần biết khi tích hợp vào codebase thật (React/Vue/...)
- **State & data**: toàn bộ dữ liệu hiện là mock, khai báo trong `componentDidMount()`/`state = {...}` của class logic (tìm thẻ `<script data-dc-script>` ở cuối file). Cần thay bằng API thật (auth, exam data, quests, pomodoro, study plan, notifications...).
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

Dark mode và chuyển ngôn ngữ (VI/EN) đã nối vào toggle ở header (cả guest + dashboard shell), lưu lựa chọn vào localStorage.

## Font
`Inter` + `Plus Jakarta Sans` (Google Fonts, đã import trong `<helmet>` mỗi file).

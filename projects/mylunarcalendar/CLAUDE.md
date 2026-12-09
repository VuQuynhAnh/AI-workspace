# MyLunarCalendar

Lịch âm Việt Nam và đổi ngày âm ↔ dương, mobile-first; kèm app Android (web trong webview) và widget lịch tháng chạy offline, không quảng cáo. **Không tài khoản, không database, không API:** mọi thứ tính trên máy, server chỉ trả giao diện. Tử vi, hoàng đạo, AI đã bỏ hẳn (user chốt 2026-12-09). Tài liệu, comment và thông báo viết **tiếng Việt**.

## Repo

| Thư mục | Remote · branch | Stack | Kiến trúc |
|---|---|---|---|
| `repos/mylunarcalendar/` | `VuQuynhAnh/MyLunarCalendar` · `main` | Node 22 · TypeScript · npm workspaces (`shared`, `server`, `web`) · Express 4 (chỉ trả web tĩnh) · React 18 + Vite 6 + Tailwind 4 · `android/` Kotlin (SDK chuẩn) | `architecture/mylunarcalendar/ARCHITECTURE.md` |

## Lệnh (chạy trong `repos/mylunarcalendar/`, đã chạy thử 2026-11-17)

| Việc | Lệnh |
|---|---|
| Cài đặt | `npm install` |
| Dev (server :4000 + web :5173) | `npm run dev` |
| Test tất cả / một file | `npm test` / `cd server && npx vitest run test/api.test.ts` |
| Kiểm tra kiểu | `npm run lint` |
| Build web | `npm run build` |
| Test + build Android | chỉ chạy ở GitHub Actions (`.github/workflows/android.yml`); máy dev không có JDK/Android SDK |

## Domain spec

| Thư mục | Prefix | Phạm vi |
|---|---|---|
| `specs/calendar/` | `CAL` | Lịch âm, can chi, tiết khí, ngày lễ, đổi ngày, widget tháng, sáng/tối |

## Quy ước riêng

- Lịch âm theo **múi giờ +7** (khác lịch Trung Quốc ở vài năm). Có hai bản cùng thuật toán: TypeScript `shared/src/lunar.ts` và Kotlin `android/…/LunarCalendar.kt`; sửa một bên thì sửa cả bên kia, cả hai chạy chung `shared/test/lunar-cases.json` (R-LUNAR-01).
- Ngày giờ theo giờ VN (R-TIME-01). Mobile-first, vùng bấm ≥ 44px, giao diện tối, màu chỉ dùng token (R-UI-*).
- Deploy một service trên Render, không cần database hay biến môi trường. Thêm thứ gì cần lưu thì lưu trên máy (`web/src/lib/storage.ts`, R-LOCAL-01); thêm API, AI hay DB phải hỏi user trước.
- Khung code chép từ GoldFolio; giữ cùng kiểu khi sửa.

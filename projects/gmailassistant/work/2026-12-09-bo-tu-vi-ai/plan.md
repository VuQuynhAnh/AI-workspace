# Bỏ tử vi, hoàng đạo, AI; chỉ còn lịch âm và đổi ngày

## Yêu cầu (user, 2026-12-09)
Bỏ toàn bộ phần tử vi, hoàng đạo và AI, chỉ giữ phần lịch âm và đổi ngày.

User chốt:
- Giữ: lưới lịch tháng có ngày âm, ngày lễ, widget Android, icon theo ngày, đổi Dương ⇄ Âm, Cài đặt sáng/tối.
- Chi tiết ngày giữ: ngày âm kèm năm can chi, can chi ngày và tháng, tiết khí, ngày lễ.
- Bỏ: hoàng đạo/hắc đạo, giờ tốt (giờ hoàng đạo), ngũ hành nạp âm, hồ sơ, tử vi, chat AI, Gemini, mật khẩu chung.
- Giữ 3 tab Lịch / Tiện ích (chỉ còn đổi ngày) / Cài đặt. Server chỉ trả giao diện, không còn `/api`.

## Cách làm
- [x] `shared`: bỏ `gioHoangDao`, `ngayHoangDao`, `napAm`, `quanHeChi`, `quanHeNguHanh` khỏi `lunar.ts`; `tuvi.ts` → `day.ts` chỉ còn `dayInfo`; xoá `profile.ts`; sửa test.
- [x] `server`: xoá `ai/`, `chat/`, `horoscope/`, `access.ts`, `http.ts`; `createApp` chỉ trả web tĩnh; bỏ `@google/genai`; `.env.example` chỉ còn `PORT`; test mới cho trả giao diện.
- [x] `web`: bỏ `Gate`, `api.ts`, cấu hình AI, hồ sơ, chat, trang Tử vi/Hồ sơ/Mật khẩu; Tiện ích chỉ còn đổi ngày; chi tiết ngày bỏ 3 dòng; dọn khoá localStorage cũ (hồ sơ, tử vi, mật khẩu, cấu hình) để không giữ ngày sinh vô ích; sửa test.
- [x] `android`: bỏ `gioHoangDao`, `ngayHoangDao`, `napAm` ở `LunarCalendar.kt` (R-LUNAR-01, giữ hai bản khớp nhau); dòng cuối widget đổi "Giờ tốt" thành can chi ngày, tháng; sửa test Kotlin.
- [x] Tài liệu: CAL-UC01 (BR-4, BR-6, BR-10, Cài đặt), xoá domain `specs/horoscope/`, glossary, ARCHITECTURE, README, CLAUDE.md dự án và workspace.
- [x] Chạy `npm test`, `npm run lint`, `npm run build`, `node tools/check-docs.mjs`.

## Spec đổi
- CAL-UC01: BR-4 bỏ hoàng đạo, ngũ hành, giờ hoàng đạo; BR-6 dòng cuối widget; BR-10 Tiện ích chỉ còn đổi ngày; BR-7 bỏ nhắc hồ sơ, tử vi.
- HORO-UC01, HORO-UC02: bỏ cả domain.

## Rủi ro
- Android chỉ build ở CI: sửa Kotlin chưa kiểm được trên máy dev.
- Máy đã cài bản cũ: service worker trả bản cũ một lần rồi mới có bản mới (ARCHITECTURE bẫy 6).
- Render: biến `GEMINI_API_KEY`, `APP_PASSWORD` còn trên Render thì vô hại, user tự xoá nếu muốn.

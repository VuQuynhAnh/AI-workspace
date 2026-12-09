# MyLunarCalendar

App lịch âm Việt Nam cho Android (Kotlin thuần, không webview), đổi ngày âm ↔ dương, widget lịch tháng chạy offline, không quảng cáo. **Không tài khoản, không server, không database:** mọi thứ tính trên máy. Tử vi, hoàng đạo, AI, bản web đã bỏ hẳn (user chốt 2026-12-09). Tài liệu, comment và chữ trên giao diện viết **tiếng Việt**.

## Repo

| Thư mục | Remote · branch | Stack | Kiến trúc |
|---|---|---|---|
| `repos/mylunarcalendar/` | `VuQuynhAnh/MyLunarCalendar` · `main` | `android/` Kotlin, chỉ SDK chuẩn (View dựng trong code), minSdk 26 · targetSdk 35 · JUnit 4 | `architecture/mylunarcalendar/ARCHITECTURE.md` |

## Lệnh

| Việc | Lệnh |
|---|---|
| Test + build APK + phát hành | GitHub Actions `.github/workflows/android.yml`, tự chạy khi push `android/**` lên `main` |
| Tại chỗ (cần JDK 17 + Android SDK, máy dev hiện chưa có) | `cd android && gradle test assembleRelease` |

## Domain spec

| Thư mục | Prefix | Phạm vi |
|---|---|---|
| `specs/calendar/` | `CAL` | Lịch âm, can chi, tiết khí, ngày lễ, đổi ngày, widget tháng, sáng/tối, cập nhật trong app |

## Quy ước riêng

- Lịch âm theo **múi giờ +7** (khác lịch Trung Quốc ở vài năm), kiểm bằng `android/app/src/test/resources/lunar-cases.json` (R-LUNAR-01).
- Logic thuần (`LunarCalendar`, `Holidays`, `MonthGrid`, `DayText`) tách khỏi giao diện để test JUnit (R-LOGIC-01).
- Chỉ SDK chuẩn; thêm thư viện, mạng hay server phải hỏi user trước (R-SDK-01). Vùng bấm ≥ 48dp, màu chỉ lấy từ `AppColors` (R-UI-*).
- Máy dev không biên dịch được Kotlin: đọc kỹ code trước khi push, xem kết quả CI rồi mới báo xong.

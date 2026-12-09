# mylunarcalendar — ARCHITECTURE

> Đường dẫn tính từ gốc repo. Kiểm ở commit `4b4c080` (nhánh `main`, 2026-12-09).
> Chỉ ghi điều KHÔNG suy ra được nhanh từ code. Mỗi khẳng định có `file:line` thật.

## 1. Tổng quan

npm workspaces, TypeScript, Node 22, cùng khung với GoldFolio. Chỉ còn lịch âm và đổi ngày (user chốt 2026-12-09 bỏ tử vi, hoàng đạo, AI):

| Phần | Vai trò |
|---|---|
| `shared/` | Lịch âm thuần, không I/O: `lunar.ts` (thuật toán Hồ Ngọc Đức, can chi, tiết khí), `holidays.ts`, `day.ts` (thông tin một ngày cho tab Lịch, `shared/src/day.ts:7`). Web import thẳng mã TS |
| `server/` | Express 4, **chỉ trả giao diện** `web/dist` (`server/src/app.ts:13`): không API, không database, không biến môi trường ngoài `PORT` |
| `web/` | React 18 + Vite 6 + Tailwind 4, mobile-first, tính hết trên máy. Route ở `web/src/App.tsx:11`: 3 tab trong `AppShell` (`/` Lịch, `/tien-ich` đổi ngày, `/cai-dat` Cài đặt); đường dẫn khác (kể cả link cũ `/tu-vi`, `/ho-so`) về Lịch |
| `android/` | App Kotlin chỉ dùng SDK chuẩn: widget tháng `MonthWidgetProvider` (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:21`) tính offline; mở app là web trong webview (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:24`, cấu hình `android/app/src/main/java/app/mylunarcalendar/WebScreen.kt:24`), địa chỉ web nhập một lần ở `SetupActivity` |

| Kho | Dùng cho | Bắt buộc |
|---|---|---|
| localStorage của trình duyệt (`web/src/lib/storage.ts:5`) | lựa chọn sáng/tối | không; mất thì về "Theo hệ thống" |

## 4. Luồng tiêu biểu: mở một ngày từ widget

1. Widget vẽ lưới tháng và hai dòng cuối bằng bản Kotlin, không cần mạng (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:170`).
2. Chạm một ô ngày: app mở web với `/?ngay=YYYY-MM-DD`; `CalendarPage` chọn sẵn ngày đó (`web/src/pages/CalendarPage.tsx:16`).
3. Chi tiết ngày lấy từ `dayInfo` (`shared/src/day.ts:7`): ngày âm, can chi, tiết khí, ngày lễ. Không gọi server.

## 5. Luật bắt buộc

| ID | Luật |
|---|---|
| R-LUNAR-01 | Lịch âm tính theo múi giờ +7 (`shared/src/lunar.ts:144`). Bản Kotlin (`android/app/src/main/java/app/mylunarcalendar/LunarCalendar.kt:130`) là bản dịch 1-1; sửa công thức hay thêm/bỏ hàm thì sửa cả hai. Cả hai kiểm bằng `shared/test/lunar-cases.json` (test Kotlin đọc file này ở `android/app/src/test/java/app/mylunarcalendar/LunarCalendarTest.kt:27`). Số liệu kiểm tra lấy từ ngày thật, không sinh từ chính thuật toán. |
| R-LOCAL-01 | Không có database, không API: thứ cần nhớ chỉ lưu trên máy qua `load`/`save` (`web/src/lib/storage.ts:5`), luôn bọc try/catch (chế độ riêng tư, bị chặn lưu). Thêm khoá mới thì khai trong `KEYS` (`web/src/lib/storage.ts:30`); bỏ một khoá thì thêm vào danh sách dọn `removeOldData` (`web/src/lib/storage.ts:40`). |
| R-TIME-01 | "Hôm nay" theo `Asia/Ho_Chi_Minh` qua `vnDate` (`shared/src/time.ts:22`). |
| R-UI-03..05 | Như GoldFolio: mobile-first, vùng bấm ≥ 44px, màu chỉ dùng token trong `web/src/index.css` (`bg`, `surface`, `surface-2`, `line`, `ink`, `muted`, `gold`, `gold-deep`, `gold-soft`, `bad`, `sat`). Có hai bộ giá trị: tối (mặc định) và sáng (`web/src/index.css:35`, gắn bằng `data-theme` trên `<html>`); thêm token mới thì khai báo cả hai. |
| R-BRIDGE-01 | Web nói chuyện với app Android chỉ qua `window.AndroidApp` (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:53`), luôn kiểm có cầu nối và bọc try/catch (mở bằng trình duyệt hay app bản cũ thì không có). Cầu nối chỉ nhận giá trị trong danh sách cho phép (`AppTheme.MODES`). |

## 6. Bẫy âm thầm

1. **Thuật toán gốc ra ngày âm "0":** bản Hồ Ngọc Đức chỉ lùi một lần sóc khi ước lượng chỉ số tuần trăng, nên sai ở vài ngày sát sóc (vd 07/05/2054). Bản này lùi tới khi đúng (`shared/src/lunar.ts:151`). Test đổi qua lại mọi ngày 1900–2100 bắt lỗi này.
2. **Tết khác Trung Quốc:** 1985, 2007, 2030. Sóc rơi vào 23h–24h giờ VN là đã sang ngày sau giờ Trung Quốc. Đừng "sửa" số liệu theo lịch Trung Quốc.
3. **Android chưa build được trên máy dev:** chỉ CI build. Kotlin `/` trên `Int` cắt về 0, còn TS dùng `Math.floor`: bản Kotlin dùng `floor` trên `Double` ở mọi chỗ TS dùng `INT`.
4. **Widget đổi ngày lúc 0 giờ** bằng `AlarmManager.setWindow` (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:209`). `DATE_CHANGED` có thể không tới trên Android 8+; báo thức và `updatePeriodMillis` 3 giờ là lưới an toàn.
5. **Địa chỉ web trong app chỉ giữ gốc** (`android/app/src/main/java/app/mylunarcalendar/WebScreen.kt:84`): người dùng chép địa chỉ từ thanh trình duyệt lúc đang ở `/cai-dat` (nơi có hướng dẫn cài app); giữ cả đường dẫn thì mở app luôn vào tab Cài đặt (gặp thật 2026-11-18). Địa chỉ đã lưu từ bản cũ cũng được cắt khi đọc (`android/app/src/main/java/app/mylunarcalendar/SetupActivity.kt:80`).
6. **Service worker giữ bản cũ một lần** (`web/public/sw.js:1`): trả giao diện đã lưu trước rồi mới lấy bản mới ở nền, nên lần mở đầu sau khi deploy vẫn là bản cũ. Đổi cách lưu (đổi file tĩnh, đường dẫn) thì tăng tên cache `mlc-shell-vN` để xoá bộ nhớ cũ. Sau này có thêm API thì phải cho nó đi mạng, không qua bộ nhớ đệm.
7. **Icon đổi theo ngày bằng activity-alias** (`android/app/src/main/java/app/mylunarcalendar/AppTheme.kt:44`): bật bí danh mới trước rồi mới tắt cái cũ để lúc nào cũng có icon; một số launcher xoá lối tắt trên màn hình chính hoặc đóng app khi đổi. MainActivity không có intent-filter LAUNCHER, chỉ các bí danh có; thêm bí danh mới phải đủ cả 31 ngày.
8. **Khoá ký APK** (`.github/workflows/android.yml:34`): chỉ cài đè (và cập nhật trong app, `android/app/src/main/java/app/mylunarcalendar/Updater.kt:27`) được khi mọi bản ký cùng khoá `android/release-key.p12` (CI tạo một lần, mật khẩu là Secret `ANDROID_KEYSTORE_PASSWORD` nếu có, không thì mật khẩu ghi sẵn trong workflow (khoá công khai, user chốt 2026-11-18); đặt Secret sau khi khoá đã tạo là build lỗi vì sai mật khẩu). Đổi mật khẩu hay xoá file là mọi máy phải gỡ app. Updater so tag `android-v<n>` với versionCode (= số lần build).
9. **Webview Android chỉ chạy offline sau lần mở đầu:** `LOAD_CACHE_ELSE_NETWORK` khi mất mạng (`android/app/src/main/java/app/mylunarcalendar/WebScreen.kt:27`) dùng bộ nhớ đệm HTTP của webview, không phải service worker; chưa từng mở thì hiện trang lỗi "Thử lại". Widget thì luôn offline.

## 7. Test

- `shared`: `npx vitest run` (lịch âm, can chi, tiết khí, ngày lễ, thông tin một ngày). Test đổi qua lại mọi ngày 1900–2100 nặng, lần chạy đầu khi máy nguội có thể quá 5 giây.
- `server`: supertest, bản build web giả trong thư mục tạm.
- `web`: jsdom + Testing Library, không có API để giả; chỉ giả `Date` (`vi.useFakeTimers({ toFake: ["Date"] })`) để userEvent vẫn chạy.
- `android`: JUnit 4 trong CI.

## 8. Checklist thêm tính năng

Spec trước (`specs/<domain>/`), test theo SC, sửa công thức lịch thì sửa cả Kotlin và chạy CI, cập nhật README (cài widget, deploy) và file này. Thêm thứ cần server (API, AI, database) là đổi kiến trúc: hỏi user trước.

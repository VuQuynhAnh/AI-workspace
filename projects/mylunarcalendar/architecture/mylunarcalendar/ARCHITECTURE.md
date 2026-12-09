# mylunarcalendar — ARCHITECTURE

> Đường dẫn tính từ gốc repo. Kiểm ở commit `cf7008f` (nhánh `main`, 2026-12-09).
> Chỉ ghi điều KHÔNG suy ra được nhanh từ code. Mỗi khẳng định có `file:line` thật.

## 1. Tổng quan

App Android thuần, Kotlin, chỉ dùng SDK chuẩn (không AndroidX, không thư viện ngoài), minSdk 26, targetSdk 35. User chốt 2026-12-09: bỏ webview, bỏ bản web và server; chỉ còn lịch âm và đổi ngày. Mã nguồn ở `android/app/src/main/java/app/mylunarcalendar/`:

| File | Vai trò |
|---|---|
| `LunarCalendar.kt`, `Holidays.kt` | Lịch âm thuần, không I/O: thuật toán Hồ Ngọc Đức, can chi, tiết khí; ngày lễ |
| `MonthGrid.kt`, `DayText.kt` | Dữ liệu 42 ô của tháng và chữ hiển thị (chi tiết ngày `android/app/src/main/java/app/mylunarcalendar/DayText.kt:24`, đổi ngày `android/app/src/main/java/app/mylunarcalendar/DayText.kt:43`); dùng chung cho màn hình app và widget, test JUnit được |
| `MainActivity.kt` | Toàn bộ màn hình app, View dựng trong code (không layout XML): 3 tab (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:252`), lịch, đổi ngày, cài đặt |
| `MonthWidgetProvider.kt`, `WidgetCells.kt`, `res/layout/widget.xml` | Widget tháng 4x4 (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:21`) |
| `AppTheme.kt`, `AppColors.kt` | Lựa chọn sáng/tối, icon theo ngày (`DayIcon`), bảng màu app |
| `Updater.kt` | Cập nhật từ GitHub Releases |
| `LegacyCleanup.kt` | Xoá dữ liệu webview của bản cũ một lần (`android/app/src/main/java/app/mylunarcalendar/LegacyCleanup.kt:16`) |

| Kho | Dùng cho |
|---|---|
| SharedPreferences `app` | lựa chọn sáng/tối, cờ đã dọn dữ liệu cũ |
| SharedPreferences của widget, `updater` | tháng đang xem của từng widget; ngày kiểm tra cập nhật gần nhất |

Build, test, phát hành chỉ ở GitHub Actions (`.github/workflows/android.yml`).

## 4. Luồng tiêu biểu: mở một ngày từ widget

1. Widget vẽ lưới tháng và hai dòng cuối, không cần mạng (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:170`).
2. Chạm một ô: `PendingIntent` mở `MainActivity` kèm năm/tháng/ngày (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:185`). App đang chạy thì `onNewIntent` (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:127`) chuyển tới ngày đó; chưa chạy thì `onCreate` đọc ngày từ intent (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:715`).
3. Tab Lịch vẽ lại 42 ô và chi tiết ngày bằng `DayText.detail` (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:396`).

## 5. Luật bắt buộc

| ID | Luật |
|---|---|
| R-LUNAR-01 | Lịch âm tính theo múi giờ +7 (`android/app/src/main/java/app/mylunarcalendar/LunarCalendar.kt:130`). Kiểm bằng bộ số liệu ngày thật `android/app/src/test/resources/lunar-cases.json` (test đọc ở `android/app/src/test/java/app/mylunarcalendar/LunarCalendarTest.kt:24`); số liệu lấy từ ngày thật, không sinh từ chính thuật toán. |
| R-LOGIC-01 | Logic lịch và chữ hiển thị nằm ở `LunarCalendar`, `Holidays`, `MonthGrid`, `DayText` (không đụng Android API) để JUnit chạy được; `MainActivity` và widget chỉ lấy dữ liệu từ đó rồi vẽ. Thêm tính năng thì thêm test JUnit cho phần logic. |
| R-SDK-01 | Chỉ SDK chuẩn: không thêm AndroidX, Compose hay thư viện ngoài khi user chưa đồng ý (user chốt 2026-12-09). Thêm thứ cần mạng (API, AI, đồng bộ) cũng phải hỏi trước. |
| R-UI-03..05 | Vùng bấm ≥ 48dp, màu chỉ lấy từ `AppColors` (`android/app/src/main/java/app/mylunarcalendar/AppColors.kt:20`, hai bộ sáng/tối cùng tên; thêm màu thì khai cả hai). Widget có bảng riêng cùng tông (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:87`); đổi bộ màu thì sửa cả hai chỗ. |
| R-STATE-01 | Trạng thái màn hình (tab, ngày chọn, tháng xem, chữ đang gõ ở đổi ngày) phải lưu trong `onSaveInstanceState` (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:113`): manifest không chặn đổi cấu hình, nên xoay màn hình hay máy đổi sáng/tối là Android dựng lại activity. |
| R-TIME-01 | "Hôm nay" theo giờ máy (`MonthGrid.todayJd`); app dành cho người dùng ở Việt Nam. |

## 6. Bẫy âm thầm

1. **Thuật toán gốc ra ngày âm "0":** bản Hồ Ngọc Đức chỉ lùi một lần sóc khi ước lượng chỉ số tuần trăng, nên sai ở vài ngày sát sóc (vd 07/05/2054). Bản này lùi tới khi đúng (`android/app/src/main/java/app/mylunarcalendar/LunarCalendar.kt:137`). Test đổi qua lại mọi ngày 1900–2100 bắt lỗi này.
2. **Tết khác Trung Quốc:** 1985, 2007, 2030. Sóc rơi vào 23h–24h giờ VN là đã sang ngày sau giờ Trung Quốc. Đừng "sửa" số liệu theo lịch Trung Quốc.
3. **Máy dev không có JDK/Android SDK:** mọi lỗi biên dịch chỉ lộ ở CI sau khi push; đọc kỹ code trước khi đẩy. Kotlin `/` trên `Int` cắt về 0, còn thuật toán gốc làm tròn xuống: dùng `floor` trên `Double`, `floorDiv`/`mod` cho số âm.
4. **Widget đổi ngày lúc 0 giờ** bằng `AlarmManager.setWindow` (`android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:218`). `DATE_CHANGED` có thể không tới trên Android 8+; báo thức và `updatePeriodMillis` 3 giờ là lưới an toàn.
5. **Android 15 vẽ tràn dưới thanh trạng thái** (targetSdk 35): khung gốc của app đặt `fitsSystemWindows` (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:228`) để chừa chỗ; bỏ đi là tiêu đề và thanh tab bị che.
6. **Vuốt ngang trong ScrollView:** lưới lịch chặn cử chỉ khi đã thấy vuốt ngang rõ ràng và báo cha không chặn (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:731`); không làm vậy thì ô ngày nhận thành chạm hoặc trang cuộn dọc.
7. **Icon đổi theo ngày bằng activity-alias** (`android/app/src/main/java/app/mylunarcalendar/AppTheme.kt:44`): bật bí danh mới trước rồi mới tắt cái cũ để lúc nào cũng có icon; một số launcher xoá lối tắt trên màn hình chính hoặc đóng app khi đổi. MainActivity không có intent-filter LAUNCHER, chỉ các bí danh có; thêm bí danh mới phải đủ cả 31 ngày.
8. **Khoá ký APK** (`.github/workflows/android.yml:36`): chỉ cài đè (và cập nhật trong app, `android/app/src/main/java/app/mylunarcalendar/Updater.kt:27`) được khi mọi bản ký cùng khoá `android/release-key.p12` (CI tạo một lần, mật khẩu là Secret `ANDROID_KEYSTORE_PASSWORD` nếu có, không thì mật khẩu ghi sẵn trong workflow (khoá công khai, user chốt 2026-11-18); đặt Secret sau khi khoá đã tạo là build lỗi vì sai mật khẩu). Đổi mật khẩu hay xoá file là mọi máy phải gỡ app. Updater so tag `android-v<n>` với versionCode (= số lần build).
9. **Quay lại app là về hôm nay** (`android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:140`): `onRestart` chạy cả khi quay về từ màn khác của hệ thống (vd màn cho phép cài bản cập nhật), nên app về tab Lịch; đúng ý user (mở app luôn vào Lịch), đừng "sửa".

## 7. Test

- `android/app/src/test/`: JUnit 4, chạy trong CI (`gradle test`). `LunarCalendarTest` (lịch âm, can chi, tiết khí, ngày lễ, lưới tháng) và `DayTextTest` (chi tiết ngày, đổi ngày). `org.json` thật chỉ có ở test (`android/app/build.gradle.kts`).
- Giao diện app và widget: thử trên máy thật.

## 8. Checklist thêm tính năng

Spec trước (`specs/<domain>/`), logic thuần kèm test JUnit theo SC (R-LOGIC-01), cập nhật README và file này. Push để CI build; xem kết quả Actions trước khi báo xong.

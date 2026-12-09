# PersonalExtension — ARCHITECTURE

> Đường dẫn tính từ gốc repo `repos/gmailassistant/` (remote `VuQuynhAnh/PersonalExtension`). Kiểm ở commit `18ee9cc` (nhánh `main`, 2026-12-09).
> Chỉ ghi điều KHÔNG suy ra được nhanh từ code. Mỗi khẳng định có `file:line` thật.

## 1. Tổng quan

Một APK Android (`com.personalextension.app`, Kotlin, minSdk 26, targetSdk 35), kiểu modular monolith: app chủ gom các tiện ích, mỗi tiện ích một Gradle module (`settings.gradle.kts:19-21`).

| Module | Việc | Phụ thuộc |
|---|---|---|
| `:app` | App chủ: màn Tiện ích / Cài đặt (Compose), bật/tắt tiện ích, cập nhật app (APP-UC01), ghi lỗi gần nhất (APP-UC02) | mọi module |
| `:core:api` | Hợp đồng `Plugin` (`core/api/src/main/java/com/personalextension/core/Plugin.kt:11`), `PluginSwitch` | không |
| `:core:ui` | Theme Material 3 và thành phần Compose dùng chung | Compose |
| `:plugins:gmail` | Gmail Assistant (NTF-UC01, NTF-UC02): Compose, OkHttp, Google Identity, WorkManager | `core` |
| `:plugins:lunarcalendar` | Lịch âm (CAL-UC01..03): **chỉ SDK chuẩn**, View dựng trong code | `:core:api` |
| `:plugins:circlesearch` | Khoanh tìm (CTS-UC01, CTS-UC02): vùng kích hoạt nổi, chụp MediaProjection, khoanh, gửi Lens/Gemini. Màn cài đặt Compose, màn khoanh và vùng nổi là View tự vẽ | `core` |

Danh sách tiện ích khai ở một chỗ: `app/src/main/java/com/personalextension/app/PluginRegistry.kt:13`. Build, test, phát hành chỉ ở GitHub Actions (`.github/workflows/android.yml`); máy dev không có JDK/SDK.

| Kho (SharedPreferences) | Của ai |
|---|---|
| `pex_plugins` | trạng thái bật/tắt tiện ích (`core/api/src/main/java/com/personalextension/core/PluginSwitch.kt:10`) |
| `pex_app` | app chủ: lần kiểm bản mới gần nhất (`app/src/main/java/com/personalextension/app/MainActivity.kt:181`) |
| `gmail` | Gmail Assistant (`plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:11`) |
| `lunar`, `lunar_widget` | Lịch âm: sáng/tối, cỡ ô ngày `day_tile_dp` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:42`); tháng đang xem của từng widget |
| `circlesearch` | Khoanh tìm: bật vùng kích hoạt; cài vùng `zone_shape`, `zone_cx`, `zone_cy`, `zone_width`, `zone_height`, `zone_alpha`, `zone_hold`. Khoá cũ `zone_right`, `zone_center` được chuyển sang dạng mới lúc đọc và xoá khi lưu (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:15`) |

Ngoài SharedPreferences: app bị đóng vì lỗi thì stack trace nằm ở `filesDir/last-crash.txt`, chỉ hiện trong thẻ Lỗi gần nhất (`app/src/main/java/com/personalextension/app/CrashLog.kt:18`).

## 2. Luồng tiêu biểu: tắt một tiện ích

1. Gạt công tắc ở thẻ tiện ích → hỏi lại (PLG-UC01/BR-3) → `PluginRegistry.setEnabled` (`app/src/main/java/com/personalextension/app/PluginRegistry.kt:21`).
2. Gọi `onDisable` của tiện ích **trước** (Gmail huỷ báo thức, dừng dịch vụ, huỷ watchdog: `plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:48`).
3. Tắt mọi thành phần trong `Plugin.components` bằng `PackageManager` (`app/src/main/java/com/personalextension/app/PluginRegistry.kt:33`): widget biến khỏi màn hình chính, receiver không nhận gì nữa. Rồi mới ghi `PluginSwitch`.
4. Process khởi động lại: `PexApp` chỉ gọi `onProcessStart` của tiện ích đang bật (`app/src/main/java/com/personalextension/app/PexApp.kt:7`).

## 2a. Luồng chụp của Khoanh tìm (CTS-UC01)

1. Giữ vùng kích hoạt đủ thời gian (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:272`) hoặc bấm ô Cài đặt nhanh (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureTileService.kt:12`) → mở `ConsentActivity` trong suốt (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:138`).
2. `ConsentActivity` ẩn vùng rồi xin quyền chụp; Android 14+ ép chụp toàn màn hình (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ConsentActivity.kt:36`).
3. Đồng ý → `CaptureService` (FGS `mediaProjection`, khởi động có bắt lỗi `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ConsentActivity.kt:22`): `startForeground` (bị từ chối thì chạy nổi `shortService` rồi dừng, báo lý do) → `getMediaProjection` → `registerCallback` → `createVirtualDisplay` (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:37`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:92`).
4. Chờ 350ms cho hộp thoại tắt, lấy một khung hình, bỏ đệm `rowStride`, loại ảnh đen, dừng chụp ngay, mở `SelectActivity` (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:122`).
5. Ảnh nằm trong bộ nhớ (`CaptureStore`), chỉ ghi PNG vào `cache/capture/` lúc gửi; gửi qua `FileProvider` (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:40`, `plugins/circlesearch/src/main/AndroidManifest.xml:93`). Đóng màn khoanh thì hiện lại vùng (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:66`).

## 3. Luật bắt buộc

| ID | Luật |
|---|---|
| R-MOD-01 | Tiện ích chỉ phụ thuộc `core`, không phụ thuộc tiện ích khác hay `:app`. Thứ cần chung (theme, thành phần UI, hợp đồng) đưa lên `core`. Thêm tiện ích: module mới + một dòng trong `PluginRegistry` + spec domain riêng. |
| R-RES-01 | Tài nguyên của module thư viện **phải có tiền tố** id tiện ích (`resourcePrefix`, `plugins/gmail/build.gradle.kts:11`, `plugins/lunarcalendar/build.gradle.kts:10`; Khoanh tìm dùng tiền tố ngắn `circle_`, `plugins/circlesearch/build.gradle.kts:11`): Android gộp tài nguyên mọi module vào một namespace, trùng tên (`app_name`, `ic_launcher`, `widget_bg`) là đè nhau âm thầm. |
| R-PREF-01 | Tên SharedPreferences của tiện ích bắt đầu bằng id tiện ích (`GmailPlugin.ID`, `LunarPlugin.ID`, `CirclePlugin.ID`); app chủ dùng `pex_*`. |
| R-COMP-01 | Mọi receiver/widget/service của tiện ích phải nằm trong `Plugin.components` (`core/api/src/main/java/com/personalextension/core/Plugin.kt:29`), nếu không thì tắt tiện ích vẫn còn chạy. Widget phải có `android:label` riêng: không có thì mọi widget hiện cùng tên app. |
| R-LUNAR-01 | Lịch âm tính theo múi giờ +7 (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:130`). Kiểm bằng số liệu ngày thật `plugins/lunarcalendar/src/test/resources/lunar-cases.json` (đọc qua classpath: `plugins/lunarcalendar/src/test/java/com/personalextension/lunarcalendar/LunarCalendarTest.kt:25`); không sinh số liệu từ chính thuật toán. |
| R-LOGIC-01 | Logic lịch và chữ hiển thị ở `LunarCalendar`, `Holidays`, `MonthGrid`, `DayText` (không đụng Android API) để JUnit chạy được; màn lịch và widget chỉ lấy dữ liệu từ đó rồi vẽ. Logic mới của tiện ích nào cũng tách khỏi UI và có test. |
| R-SDK-01 | Tiện ích Lịch âm chỉ SDK chuẩn: không thêm AndroidX, Compose hay thư viện ngoài, không thêm thứ cần mạng khi user chưa đồng ý (user chốt 2026-12-09). |
| R-UI-01 | Lịch âm: vùng bấm ≥ 48dp; màu chỉ lấy từ `AppColors` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/AppColors.kt:20`, hai bộ sáng/tối cùng tên); widget có bảng riêng cùng tông (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:86`, ô ngày `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:63`): đổi bộ màu thì sửa cả ba. |
| R-STATE-01 | Màn lịch lưu tab, ngày chọn, tháng xem, chữ đang gõ trong `onSaveInstanceState` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:111`): xoay màn hình hay đổi sáng/tối là Android dựng lại activity. |
| R-UPD-01 | Chỉ app chủ cập nhật app (APP-UC01). versionCode = số lần build CI (`app/build.gradle.kts:24`), khớp đuôi tag `pex-v<n>`. |

## 4. Bẫy âm thầm

1. **Khoá ký APK** (`.github/workflows/android.yml:50`): repo công khai nên khoá `release-key.p12` chỉ ở Secret `ANDROID_KEYSTORE_BASE64`, mật khẩu ở `ANDROID_KEYSTORE_PASSWORD`; CI không bao giờ tự tạo khoá mới và dừng nếu SHA-1 khác SHA-1 đã đăng ký. Bản khoá cũ còn trong lịch sử git (repo từng private), an toàn nhờ mật khẩu mạnh (user chốt giữ khoá, 2026-12-09). Đổi khoá là mọi máy phải gỡ app **và** OAuth client Android của Google (đăng ký theo package + SHA-1) không còn khớp: thêm Gmail lỗi.
2. **Đổi package = OAuth client mới:** Google nhận app theo package + SHA-1. Bản PEX đầu tiên thêm tài khoản báo mã 8 (không phải 10 như khi sai SHA-1), nghi do chưa tạo client cho `com.personalextension.app` (chưa xác nhận trên máy), nên câu báo mã 8 nhắc kiểm OAuth client trước (`plugins/gmail/src/main/java/com/personalextension/gmail/AuthError.kt:36`).
3. **Launcher ColorOS không hiện icon thứ hai** của cùng app (activity-alias của tiện ích): icon "Lịch âm" theo ngày của app cũ không dùng được trong PEX; thay bằng ô ngày 1x1 (CAL-UC03). Đừng thêm lại launcher alias cho tiện ích.
4. **Thuật toán gốc ra ngày âm "0"** ở vài ngày sát sóc (vd 07/05/2054): bản này lùi tới khi đúng (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:137`). Tết Việt Nam khác Trung Quốc năm 1985, 2007, 2030: đừng "sửa" theo lịch Trung Quốc.
5. **Widget sang ngày** bằng `AlarmManager.setWindow` lúc 0 giờ (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:216`), dùng chung cho lịch tháng và ô ngày; chỉ huỷ khi không còn widget nào của cả hai loại (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:204`). `DATE_CHANGED` có thể không tới trên Android 8+.
6. **Android 15 vẽ tràn dưới thanh trạng thái:** màn lịch đặt `fitsSystemWindows` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:226`). Lưới lịch chặn cử chỉ khi thấy vuốt ngang rõ ràng (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:761`).
7. **Compose (Gmail, app chủ):** mỗi tab đọc `a.tick` rồi tính mọi giá trị từ Prefs thành biến cục bộ trước các lambda nội dung; lambda chỉ bắt `MainActivity` bị bỏ qua khi vẽ lại nên đọc Prefs bên trong sẽ ra dữ liệu cũ.
8. **Máy dev không biên dịch được:** lỗi Kotlin/manifest/tài nguyên chỉ lộ ở CI. Kotlin `/` trên `Int` cắt về 0: thuật toán lịch dùng `floor`, `floorDiv`/`mod`.
9. **Màn lịch có task riêng** (`plugins/lunarcalendar/src/main/AndroidManifest.xml:17`): mở từ widget không nhảy vào màn Personal Extension đang mở.
10. **Thứ tự FGS mediaProjection** (Android 14+): chỉ được `startForeground` loại `mediaProjection` **sau** khi người dùng đồng ý, và phải gọi nó **trước** `getMediaProjection`; `registerCallback` phải trước `createVirtualDisplay`, sai là `SecurityException`/`IllegalStateException` (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:37`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:77`). Token đồng ý dùng một lần: mỗi lần chụp phải hỏi lại.
11. **`startForeground` trước mọi lối ra** của dịch vụ đã khởi động bằng `startForegroundService`, kể cả khi quyết định dừng ngay: dừng trước là Android đóng app (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:42`).
12. **`ImageReader` có đệm cuối dòng:** `rowStride` lớn hơn `pixelStride * width` trên nhiều máy; tạo bitmap rộng theo `rowStride` rồi cắt, không thì ảnh xiên (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:138`).
13. **Mở activity từ dịch vụ nền** (vùng kích hoạt) chỉ được nhờ miễn trừ của quyền "Hiển thị trên ứng dụng khác"; ColorOS có thể chặn thêm (cần bật "Hiện cửa sổ bật lên khi chạy nền"). Ô Cài đặt nhanh trên Android 14+ phải mở bằng `PendingIntent` (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureTileService.kt:12`).
14. **Cửa sổ nổi ăn mọi chạm** trong vùng của nó (không chuyển xuống app bên dưới): để vùng ở chỗ ít dùng; góc ngoài hình tròn, bầu dục cũng chặn chạm (CTS-UC02/BR-4). Lúc chụp phải gỡ vùng khỏi màn hình, có hẹn tự hiện lại sau 60 giây phòng khi luồng chụp không quay lại (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:155`).
15. **App Gmail Android không mở thẳng một thư** cho app khác: link `mail.google.com` (kể cả `#all/<id>`) bị Android chuyển sang app Gmail và app chỉ mở hộp thư đến. Muốn mở đúng thư thì phải chỉ đích danh trình duyệt (`setPackage`) và khai `<queries>` cho trình duyệt (`plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:288`, `plugins/gmail/src/main/AndroidManifest.xml:19`).
16. **`startForeground` loại `mediaProjection` có thể bị từ chối** ngay cả sau khi người dùng đã đồng ý (nghi trên ColorOS, chưa xác nhận): bắt lỗi rồi `stopSelf` vẫn bị Android đóng app như bẫy 11. Dịch vụ chụp khai thêm loại `shortService` (Android 14+, không cần quyền) để chạy nổi bằng loại đó trước khi dừng (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:49`, `plugins/circlesearch/src/main/AndroidManifest.xml:70`). Bỏ `shortService` khỏi manifest là lối thoát này ném lỗi tiếp.
17. **Cửa sổ nổi `TYPE_APPLICATION_OVERLAY` nằm dưới thanh trạng thái:** đặt được hình lên vùng camera (`layoutInDisplayCutoutMode`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:122`) nhưng chạm ở đó có thể vào thanh trạng thái, trừ khi app đang toàn màn hình. Muốn chắc nhận chạm trên thanh trạng thái chỉ có cửa sổ của dịch vụ Trợ năng: chưa làm, user quyết (CTS-UC02, Câu hỏi mở). Toạ độ vùng tính trên cỡ thật của màn hình (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ScreenInfo.kt:10`), không dùng `displayMetrics` (thiếu thanh điều hướng, vùng khuyết).

## 5. Test

- JUnit 4 ở `src/test/` của từng module, CI chạy `gradle testReleaseUnitTest`: `UpdateVersionTest`, `CrashLogTest` (app chủ); `AuthErrorTest`, `MailFilterTest`, `NotifyScheduleTest`… (Gmail); `LunarCalendarTest`, `DayTextTest` (Lịch âm, `org.json` thật chỉ ở test); `ZoneGeometryTest`, `CropMathTest` (Khoanh tìm).
- Giao diện, widget, bật/tắt tiện ích, chạy nền: thử trên máy thật.

## 6. Checklist thêm tiện ích

Spec domain mới → module `plugins/<id>` với `resourcePrefix = "<id>_"` (R-RES-01) → lớp `Plugin` khai đủ `components` (R-COMP-01) → thêm vào `PluginRegistry` → README (bảng tiện ích, Mã nguồn chính) và file này. Push, xem CI xanh trước khi báo xong.

# PersonalExtension — ARCHITECTURE

> Đường dẫn tính từ gốc repo `repos/gmailassistant/` (remote `VuQuynhAnh/PersonalExtension`). Kiểm ở commit `4fbd46e` (nhánh `main`, 2026-12-21).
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
| `:plugins:navrelay` | Chỉ đường lên đồng hồ (NAV-UC01): đọc thông báo dẫn đường của Google Maps (`NotificationListenerService`), phát lại cho app đồng hồ; cảnh báo quá tốc độ bằng GPS khi đang dẫn đường. Compose | `core` |
| `:plugins:swapplan` | Chặng đổi pin (SWP-UC01): tìm đường xe máy (Valhalla), chỉ ra khoảng nào trên tuyến phải đổi pin xe máy điện. Một màn Compose, không có việc nền, gọi mạng bằng `HttpURLConnection` | `core` |

Danh sách tiện ích khai ở một chỗ: `app/src/main/java/com/personalextension/app/PluginRegistry.kt:15`. Build, test, phát hành chỉ ở GitHub Actions (`.github/workflows/android.yml`); máy dev không có JDK/SDK.

| Kho (SharedPreferences) | Của ai |
|---|---|
| `pex_plugins` | trạng thái bật/tắt tiện ích (`core/api/src/main/java/com/personalextension/core/PluginSwitch.kt:10`) |
| `pex_app` | app chủ: lần kiểm bản mới gần nhất (`app/src/main/java/com/personalextension/app/MainActivity.kt:188`) |
| `gmail` | Gmail Assistant (`plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:173`) |
| `lunar`, `lunar_widget` | Lịch âm: sáng/tối, cỡ ô ngày `day_tile_dp` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:42`); tháng đang xem của từng widget |
| `navrelay` | Chỉ đường lên đồng hồ: bật chuyển, mốc báo, ngưỡng tốc độ (`plugins/navrelay/src/main/java/com/personalextension/navrelay/NavSettings.kt:6`); chỉ dẫn, tốc độ gần nhất chỉ trong bộ nhớ, vị trí không lưu |
| `swapplan` | Chặng đổi pin: tầm đi, ngưỡng đổi, chuyến gần nhất dạng JSON (`plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapSettings.kt:7`); điểm đi/đến, chữ đang gõ chỉ trong bộ nhớ |
| `circlesearch` | Khoanh tìm: bật và cài thanh kích hoạt `zone_*`; khoá bản đầu `zone_right`, `zone_center` chuyển sang dạng mới lúc đọc (`plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:15`) |

Ngoài SharedPreferences: app bị đóng vì lỗi thì stack trace nằm ở `filesDir/last-crash.txt`, chỉ hiện trong thẻ Lỗi gần nhất (`app/src/main/java/com/personalextension/app/CrashLog.kt:18`).

## 2. Luồng tiêu biểu: tắt một tiện ích

1. Gạt công tắc ở thẻ tiện ích → hỏi lại (PLG-UC01/BR-3) → `PluginRegistry.setEnabled` (`app/src/main/java/com/personalextension/app/PluginRegistry.kt:23`).
2. Gọi `onDisable` của tiện ích **trước** (Gmail huỷ báo thức, dừng dịch vụ, huỷ watchdog: `plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:56`).
3. Tắt mọi thành phần trong `Plugin.components` bằng `PackageManager` (`app/src/main/java/com/personalextension/app/PluginRegistry.kt:35`): widget biến khỏi màn hình chính, receiver không nhận gì nữa. Rồi mới ghi `PluginSwitch`.
4. Process khởi động lại: `PexApp` chỉ gọi `onProcessStart` của tiện ích đang bật (`app/src/main/java/com/personalextension/app/PexApp.kt:7`).

## 3. Luật bắt buộc

| ID | Luật |
|---|---|
| R-MOD-01 | Tiện ích chỉ phụ thuộc `core`, không phụ thuộc tiện ích khác hay `:app`. Thứ cần chung (theme, thành phần UI, hợp đồng) đưa lên `core`. Thêm tiện ích: module mới + một dòng trong `PluginRegistry` + spec domain riêng. |
| R-RES-01 | Tài nguyên của module thư viện **phải có tiền tố** id tiện ích (`resourcePrefix`, `plugins/gmail/build.gradle.kts:11`, `plugins/lunarcalendar/build.gradle.kts:10`; Khoanh tìm dùng tiền tố ngắn `circle_`, `plugins/circlesearch/build.gradle.kts:11`; `navrelay_`, `plugins/navrelay/build.gradle.kts:11`; `swapplan_`, `plugins/swapplan/build.gradle.kts:11`): Android gộp tài nguyên mọi module vào một namespace, trùng tên (`app_name`, `ic_launcher`, `widget_bg`) là đè nhau âm thầm. |
| R-PREF-01 | Tên SharedPreferences của tiện ích bắt đầu bằng id tiện ích (`GmailPlugin.ID`, `LunarPlugin.ID`, `CirclePlugin.ID`, `NavRelayPlugin.ID`, `SwapPlanPlugin.ID`); app chủ dùng `pex_*`. |
| R-COMP-01 | Mọi receiver/widget/service của tiện ích phải nằm trong `Plugin.components` (`core/api/src/main/java/com/personalextension/core/Plugin.kt:29`), nếu không thì tắt tiện ích vẫn còn chạy. Widget phải có `android:label` riêng: không có thì mọi widget hiện cùng tên app. |
| R-LUNAR-01 | Lịch âm tính theo múi giờ +7 (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:130`). Kiểm bằng số liệu ngày thật `plugins/lunarcalendar/src/test/resources/lunar-cases.json` (đọc qua classpath: `plugins/lunarcalendar/src/test/java/com/personalextension/lunarcalendar/LunarCalendarTest.kt:25`); không sinh số liệu từ chính thuật toán. |
| R-LOGIC-01 | Logic lịch và chữ hiển thị ở `LunarCalendar`, `Holidays`, `MonthGrid`, `DayText` (không đụng Android API) để JUnit chạy được; màn lịch và widget chỉ lấy dữ liệu từ đó rồi vẽ. Logic mới của tiện ích nào cũng tách khỏi UI và có test. |
| R-SDK-01 | Tiện ích Lịch âm chỉ SDK chuẩn: không thêm AndroidX, Compose hay thư viện ngoài, không thêm thứ cần mạng khi user chưa đồng ý (user chốt 2026-12-09). |
| R-UI-01 | Lịch âm: vùng bấm ≥ 48dp; màu chỉ lấy từ `AppColors` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/AppColors.kt:20`, hai bộ sáng/tối cùng tên); widget có bảng riêng cùng tông (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:86`, ô ngày `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:63`): đổi bộ màu thì sửa cả ba. |
| R-STATE-01 | Màn lịch lưu tab, ngày chọn, tháng xem, chữ đang gõ trong `onSaveInstanceState` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:111`): xoay màn hình hay đổi sáng/tối là Android dựng lại activity. |
| R-UPD-01 | Chỉ app chủ cập nhật app (APP-UC01). versionCode = số lần build CI (`app/build.gradle.kts:24`), khớp đuôi tag `pex-v<n>`. Tiêu đề commit `feat`/`fix`/`perf` thành dòng "Có gì mới" người dùng đọc trong app (CI `.github/workflows/android.yml:83`, app đọc `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:79`): viết bằng câu người dùng hiểu, phạm vi là id tiện ích (`gmail`, `circlesearch`, `lunarcalendar`, `navrelay`, `swapplan`; khác là "Ứng dụng"; tiện ích mới thêm tên vào bảng `names` của CI `.github/workflows/android.yml:99`). Việc chỉ cho dev (test, CI, tài liệu, tái cấu trúc) dùng `test`/`ci`/`docs`/`refactor`/`chore`. |
| R-SEC-* | Bảo mật: `ARCHITECTURE-SECURITY.md`. |

## 4. Bẫy âm thầm

1. **Khoá ký APK** (`.github/workflows/android.yml:50`): repo công khai nên khoá chỉ ở Secret `ANDROID_KEYSTORE_BASE64`, mật khẩu ở `ANDROID_KEYSTORE_PASSWORD`; CI không tự tạo khoá và dừng nếu SHA-1 khác bản đã đăng ký. Khoá cũ còn trong lịch sử git, an toàn nhờ mật khẩu mạnh (user chốt). Đổi khoá là phải gỡ app và OAuth client Android hết khớp.
2. **Đổi package = OAuth client mới:** bản PEX đầu tiên thêm tài khoản báo mã 8 (sai SHA-1 là mã 10), nghi do chưa tạo client cho `com.personalextension.app`, nên câu báo mã 8 nhắc kiểm OAuth client trước (`plugins/gmail/src/main/java/com/personalextension/gmail/AuthError.kt:36`).
3. **Launcher ColorOS không hiện icon thứ hai** của cùng app (activity-alias): icon "Lịch âm" theo ngày thay bằng ô ngày 1x1 (CAL-UC03). Đừng thêm launcher alias cho tiện ích.
4. **Thuật toán gốc ra ngày âm "0"** ở vài ngày sát sóc (vd 07/05/2054): lùi tới khi đúng (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:137`). Tết Việt Nam khác Trung Quốc (1985, 2007, 2030): đừng "sửa" theo lịch Trung Quốc.
5. **Widget sang ngày** bằng `AlarmManager.setWindow` lúc 0 giờ (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:216`), dùng chung cho lịch tháng và ô ngày; chỉ huỷ khi không còn widget nào của cả hai loại (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:204`). `DATE_CHANGED` có thể không tới.
6. **Android 15 vẽ tràn dưới thanh trạng thái:** màn lịch đặt `fitsSystemWindows` (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:226`). Lưới lịch chặn cử chỉ khi thấy vuốt ngang rõ ràng (`plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:761`).
7. **Compose:** mỗi tab đọc `a.tick` rồi tính mọi giá trị từ Prefs trước các lambda nội dung; lambda chỉ bắt `MainActivity` bị bỏ qua khi vẽ lại nên đọc Prefs bên trong ra dữ liệu cũ.
8. **Máy dev không biên dịch được:** lỗi Kotlin/manifest/tài nguyên chỉ lộ ở CI. Kotlin `/` trên `Int` cắt về 0: thuật toán lịch dùng `floor`, `floorDiv`/`mod`. Tên test (backtick) không chứa `:` `.` `;` `/` `<` `>` `[` `]` (JVM cấm).
9. **Màn lịch có task riêng** (`plugins/lunarcalendar/src/main/AndroidManifest.xml:17`): mở từ widget không nhảy vào màn Personal Extension đang mở.
10. **Khoanh tìm** (thứ tự FGS chụp màn hình, `startForegroundService`, `ImageReader`, mở activity từ nền, cửa sổ nổi, ColorOS, nén ảnh gửi đi): xem `ARCHITECTURE-SEARCH.md`.
11. **Gmail Assistant** (mở thẳng một thư, Buộc dừng, kênh thông báo tắt, mốc đồng bộ, giới hạn tần suất): xem `ARCHITECTURE-GMAIL.md`.
12. **Đọc thông báo app khác** (Chỉ đường lên đồng hồ): app cài từ tệp APK trên Android 13+ bị "cài đặt bị hạn chế", nút cho phép đọc thông báo mờ cho tới khi người dùng mở Cài đặt app → ⋮ → Cho phép cài đặt bị hạn chế (hướng dẫn ngay trên màn: `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:241`). Hệ thống giữ kết nối với dịch vụ đọc thông báo nên tiến trình sống lâu hơn: không dựa vào đó cho Gmail; tắt chuyển chỉ dẫn thì `requestUnbind` (`plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:122`). Định dạng thông báo Maps không công bố: khoảng cách dò ở đầu mọi trường (`plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:43`).
13. **GPS khi app không mở màn hình** (cảnh báo tốc độ): Android 10+ cần quyền vị trí "Luôn cho phép", và phải xin sau quyền vị trí thường (Android 11+ chuyển sang trang cài đặt, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:109`). App đọc GPS ngay trong dịch vụ đọc thông báo, chỉ giữa lúc Maps dẫn đường và lúc kết thúc, tự thôi khi 5 phút không có chỉ dẫn (`plugins/navrelay/src/main/java/com/personalextension/navrelay/SpeedWatch.kt:94`); chưa thử ColorOS có bóp GPS nền không. `LocationListener` phải viết đủ `onStatusChanged`, `onProviderEnabled/Disabled`, máy Android 10 trở xuống gọi chúng (`plugins/navrelay/src/main/java/com/personalextension/navrelay/SpeedWatch.kt:54`).
14. **Máy chủ bản đồ miễn phí** (Chặng đổi pin): OSRM công cộng chỉ có tuyến ô tô (đi cao tốc, xe máy cấm), nên dùng Valhalla `motor_scooter` của FOSSGIS (`plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:78`). FOSSGIS, Nominatim: ≤ 1 truy vấn/giây, User-Agent hợp lệ, ghi nguồn OSM: mọi lần gọi qua một khoá chung (`plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmClient.kt:50`). Valhalla báo không có đường bằng HTTP 400 kèm `error_code`. Toạ độ trong URL dùng `Double.toString`, không theo locale. Curl từ máy dev Windows cần `--ssl-no-revoke`.

## 5. Test

- JUnit 4 ở `src/test/` của từng module, CI chạy `gradle testReleaseUnitTest`: `UpdateVersionTest`, `CrashLogTest` (app chủ); `AuthErrorTest`, `MailFilterTest`, `NotifyScheduleTest`, `SyncRulesTest`… (Gmail); `LunarCalendarTest`, `DayTextTest` (Lịch âm, `org.json` thật chỉ ở test); `ZoneGeometryTest`, `CropMathTest`, `ShareRouteTest` (Khoanh tìm); `NavParserTest`, `RelayRulesTest`, `SpeedRulesTest` (Chỉ đường); `SwapPlannerTest`, `RouteLineTest`, `OsmJsonTest` (Chặng đổi pin, `org.json` thật chỉ ở test).
- Giao diện, widget, bật/tắt tiện ích, chạy nền: thử trên máy thật.

## 6. Checklist thêm tiện ích

Spec domain mới → module `plugins/<id>` với `resourcePrefix = "<id>_"` (R-RES-01) → lớp `Plugin` khai đủ `components` (R-COMP-01) → thêm vào `PluginRegistry` → README (bảng tiện ích, Mã nguồn chính) và file này. Push, xem CI xanh trước khi báo xong.

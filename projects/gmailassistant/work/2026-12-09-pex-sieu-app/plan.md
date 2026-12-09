# Plan: PEX bước 1: siêu app gộp Gmail Assistant + Lịch âm

> Trạng thái: **chờ duyệt**. Kiến trúc: `../2026-12-09-personal-assistant-kien-truc/notes.md`.
> Repo: `VuQuynhAnh/PersonalExtension` (đổi tên từ GmailAssistant; remote trong workspace vẫn là tên cũ).

## Mục tiêu

Một APK **PERSONAL EXTENSION (PEX)**, `applicationId = com.personalextension.app`, gồm:
- **Vỏ app (host):** màn Home liệt kê tiện ích (mở, bật/tắt), màn Cài đặt (cập nhật app, phiên bản).
- **Plugin Gmail:** toàn bộ Gmail Assistant hiện tại, giữ nguyên tính năng, kể cả widget trạng thái.
- **Plugin Lịch âm:** toàn bộ MyLunarCalendar, giữ nguyên tính năng: lịch, đổi ngày, sáng/tối, widget tháng, icon đổi theo ngày.

Repo MyLunarCalendar ngừng dùng; code chuyển vào repo PersonalExtension.

## Không làm ở bước này (theo kiến trúc, để bước sau)

Circle to Search; trang Quyền và Nhật ký dùng chung; nhóm kênh thông báo theo plugin; bắt lỗi ở ranh giới và tự khoá plugin; Room; viết lại giao diện lịch bằng Compose. Mỗi plugin giữ **Activity và giao diện riêng như hiện tại**; host chỉ mở chúng.

## Quyết định mặc định (nói ra để user sửa nếu khác ý)

- **Một bộ cập nhật cho cả app**, đặt ở Cài đặt của PEX. Bỏ phần cập nhật trong màn Lịch và tab Tổng quan của Gmail; APP-UC01 chuyển thành của host. Đây là thay đổi quan sát được duy nhất ở hai app cũ.
- **Phiên bản** `0.2.<số build>`. Số build CI của repo đã đổi tên tiếp tục tăng.
- **Dữ liệu bắt đầu lại**, vì package mới: Gmail đăng nhập lại; Lịch chỉ mất lựa chọn sáng/tối; widget phải thêm lại. Bỏ `LegacyCleanup` (chỉ dọn dữ liệu bản webview cũ, package mới không có).
- **Gmail Assistant bản cũ** vẫn cài được song song (khác package) để PoC đo chạy nền đo tiếp. Chỉ bật theo dõi ở **một** trong hai app để không báo trùng.
- **Tắt plugin** thì tắt luôn component của nó: Lịch tắt thì mất icon Lịch và widget lịch; Gmail tắt thì ngừng theo dõi (dùng lại đường "tắt theo dõi" có sẵn) và tắt widget, receiver.

## Cần user chốt

1. Icon Lịch âm trên màn hình chính (xem chat).
2. Xử lý repo và thư mục workspace của MyLunarCalendar.
3. Repo phát hành công khai cho bộ cập nhật.

## Checklist

### A. Workspace và git
- [x] Repo con: `git remote set-url origin https://github.com/VuQuynhAnh/PersonalExtension.git`
- [ ] ~~Đổi `projects/gmailassistant` thành `projects/personalextension`~~: Windows báo Permission denied (VSCode đang giữ thư mục), **giữ tên thư mục cũ**; đã đổi URL submodule sang PersonalExtension.git và bảng dự án trong `CLAUDE.md` gốc
- [x] Chuyển `specs/calendar/` (CAL-UC01, CAL-UC02) và glossary của Lịch vào dự án mới
- [x] Gỡ submodule `mylunarcalendar` và thư mục `projects/mylunarcalendar` (theo câu trả lời câu 2)

### B. Gradle nhiều module
- [x] `settings.gradle.kts`: `rootProject.name = "personalextension"`; include `:app`, `:core:api`, `:core:ui`, `:plugins:gmail`, `:plugins:lunarcalendar`
- [x] `build.gradle.kts` gốc: thêm plugin `com.android.library` 8.7.3
- [x] `:app`: `applicationId`/`namespace` = `com.personalextension.app`, giữ khoá ký `release-key.p12`
- [x] Mỗi module library: compileSdk 35, minSdk 26, Java 17, **`resourcePrefix`** (`core_`, `gmail_`, `lunar_`) để Gradle báo khi tài nguyên trùng tên
- [x] `:plugins:lunarcalendar` chỉ dùng SDK chuẩn (giữ luật R-SDK-01 của Lịch)

### C. `:core:api` (hợp đồng plugin, tối thiểu)
- [x] `Plugin`: `id`, tên, mô tả, icon, `launchIntent(ctx)`, danh sách tên component để bật/tắt, `onProcessStart`, `onEnable`, `onDisable`
- [x] `PluginSwitch`: đọc/ghi trạng thái bật của plugin (SharedPreferences `pex_plugins`)

### D. `:core:ui`
- [x] Chuyển theme Compose của Gmail (`ui/Theme.kt`) vào đây; host và Gmail cùng dùng

### E. `:plugins:gmail`
- [x] Chuyển code sang package `com.personalextension.gmail`; manifest của module giữ service, receiver, widget, `queries`, quyền của Gmail
- [x] Phần trong `App.onCreate` (kênh thông báo, RunLog, watchdog) chuyển thành `GmailPlugin.onProcessStart`
- [x] Bỏ `Updater`, `InstallReceiver`, `UpdateVersion` và UI cập nhật khỏi plugin (chuyển sang `:app`)
- [x] Đổi tên tài nguyên theo `gmail_`, tên SharedPreferences theo id plugin
- [x] `onDisable` dùng lại hàm tắt theo dõi có sẵn (đọc kỹ trước khi nối)
- [x] Test chuyển theo, chạy được trong module

### F. `:plugins:lunarcalendar`
- [x] Chuyển code sang package `com.personalextension.lunarcalendar`; manifest giữ MainActivity, 32 activity-alias, widget provider
- [x] ~~**Sửa DayIcon:** tên component lấy theo package của class trong module, không theo `ctx.packageName` (đổi package thì `packageName` là `com.personalextension.app`, không phải tên lớp)
- [x] Mỗi alias có `android:label` "Lịch âm"~~ → sau phản hồi trên máy (icon Lịch không ra màn hình chính): **bỏ 32 alias và DayIcon, thay bằng ô ngày 1x1** `DayWidgetProvider` (CAL-UC03)
- [x] Bỏ `Updater`, `LegacyCleanup` và khối "Kiểm tra cập nhật" trong màn Cài đặt của Lịch
- [x] Đổi tên tài nguyên theo `lunar_`, tên SharedPreferences theo id plugin
- [x] Tắt: app chủ tắt `MonthWidgetProvider`, `DayWidgetProvider`; `onEnable` hẹn lại báo thức 0 giờ
- [x] Test `LunarCalendarTest`, `DayTextTest`, `lunar-cases.json` chuyển theo (junit, org.json)

### G. `:app` (host)
- [x] `PexApp`: gọi `onProcessStart` của các plugin đang bật
- [x] `MainActivity` (Compose): Home (thẻ mỗi tiện ích: icon, tên, mô tả, Mở, công tắc), Cài đặt (cập nhật app, phiên bản)
- [x] `PluginRegistry` (danh sách viết tay), bật/tắt component bằng `setComponentEnabledSetting`
- [x] Bộ cập nhật (từ Gmail, đầy đủ hơn): file `personalextension.apk`, repo phát hành theo câu 3; `InstallReceiver`; quyền `REQUEST_INSTALL_PACKAGES`, `UPDATE_PACKAGES_WITHOUT_USER_ACTION`
- [x] Icon PEX: bản đầu bị chê xấu → vẽ lại (nền chàm-tím, mảnh ghép trắng, sao vàng, lớp đơn sắc), xem trước bằng Chrome headless

### H. CI (`.github/workflows/android.yml`)
- [x] Tag `pex-v<n>`, file `personalextension.apk`, tiêu đề "Personal Extension 0.2.<n>", ghi chú kèm package mới + SHA-1
- [x] `PUBLIC_REPO` theo câu 3; link tải trong README
- [x] `gradle testReleaseUnitTest` chạy test mọi module

### I. Tài liệu
- [x] `projects/gmailassistant/CLAUDE.md` viết lại cho PEX (≤ 3 KB)
- [x] `architecture/gmailassistant/ARCHITECTURE.md`: module, hợp đồng plugin, luật mới (R-MOD-01 plugin không import plugin; R-RES-01 tiền tố tài nguyên; R-PREF-01 tên prefs theo plugin; R-COMP-01 không dựng tên component từ `packageName`), luật cũ của Lịch (R-LUNAR-01, R-LOGIC-01, R-SDK-01, R-UI-*)
- [x] Spec: thêm domain `PLG` + `PLG-UC01` (Home, bật/tắt tiện ích); APP-UC01 chuyển sang host; CAL-UC01/02 sửa phần cập nhật, bỏ BR-9 icon và BR-14 dọn dữ liệu; thêm CAL-UC03 ô ngày; NTF-UC02/BR-3 mã 8; glossary gộp
- [x] README repo viết lại: cài đặt, **tạo OAuth client Android mới** (package mới, cùng SHA-1)
- [x] `node tools/check-docs.mjs` sạch

### J. Kiểm tra
- [x] Đọc kỹ toàn bộ diff (máy dev không biên dịch được)
- [x] Push → CI test và build xanh: 0.2.14 (f9ce902), 0.2.15 (b309cce)
- [ ] Trên máy (user, Find X5 Pro trước): mở Home, mở từng tiện ích, thêm lịch tháng 4x4 và ô ngày 1x1, đăng nhập Gmail sau khi tạo OAuth client mới, Gửi thử, tắt/bật từng tiện ích, Cập nhật. Lần thử 0.2.14: icon Lịch không ra màn hình chính (đã thay bằng ô ngày), thêm Gmail lỗi mã 8 (đã sửa câu báo, cần tạo OAuth client), icon PEX xấu (đã vẽ lại)

## Việc user tự làm

1. Google Cloud: Clients → Create client → Android, package `com.personalextension.app`, **cùng SHA-1** đang dùng.
2. Repo phát hành (câu 3). Nếu đổi tên `GmailAssistant-releases`, kiểm Secret `RELEASES_TOKEN` còn ghi được không.
3. Archive repo `MyLunarCalendar` trên GitHub.
4. Khi PEX chạy ổn: tắt theo dõi ở Gmail Assistant cũ, gỡ app Lịch cũ.

## Rủi ro

- Không biên dịch được trên máy dev: lỗi chỉ lộ ở CI, có thể mất vài vòng push.
- Đổi package hàng loạt (khoảng 50 file Kotlin) và tài nguyên: dễ sót `import ...R`. Kiểm bằng grep tên package cũ phải ra 0.
- Một số launcher xoá icon trên màn hình chính khi alias đổi (đã có từ app Lịch cũ).

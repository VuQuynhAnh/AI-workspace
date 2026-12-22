# Kiến trúc — Bảo mật (Personal Extension)

> Phần bảo mật chống tấn công từ bên ngoài (app độc hại trên máy, nghe lén mạng, bản cập nhật giả), tách từ `ARCHITECTURE.md` vì ngân sách 15 KB. Không có khoá app với người dùng (user chốt 2026-12-10: chỉ chống hacker). Đường dẫn tính từ gốc repo `repos/gmailassistant/`. Kiểm ở commit `02783d4` (nhánh `main`, 2026-12-22).

## Luật

| ID | Luật |
|---|---|
| R-SEC-01 | Không lưu bí mật trên máy hay trong repo: token do Play services giữ, khoá ký chỉ ở Secret CI; nhật ký, bản ghi lỗi không chứa email, token (`app/src/main/java/com/personalextension/app/CrashLog.kt:44`). Dữ liệu app không sao lưu, không chuyển sang máy mới (`app/src/main/AndroidManifest.xml:15`). |
| R-SEC-02 | Chỉ HTTPS, chỉ tin CA hệ thống (`app/src/main/AndroidManifest.xml:17`). Không ghim chứng chỉ Google/GitHub (họ đổi không báo trước). |
| R-SEC-03 | Thành phần mới mặc định `exported="false"`, `PendingIntent` `FLAG_IMMUTABLE` (trừ callback trình cài đặt). Tệp cập nhật phải qua kiểm trước khi cài (APP-UC01/BR-6). |

## Bề mặt tấn công đã soát (2026-12-10)

- Lộ ra ngoài chỉ có: màn chính (launcher), widget Gmail (launcher cần gửi `APPWIDGET_UPDATE`; nhận vào chỉ vẽ lại), ô Cài đặt nhanh (cần quyền hệ thống `BIND_QUICK_SETTINGS_TILE`), dịch vụ đọc thông báo của tab Chỉ đường (Chặng đổi pin; cần quyền hệ thống `BIND_NOTIFICATION_LISTENER_SERVICE` và người dùng cho phép: `plugins/swapplan/src/main/AndroidManifest.xml:37`; chỉ xét thông báo Google Maps, không lưu, không log; vị trí GPS cho cảnh báo tốc độ chỉ trong bộ nhớ, chỉ khi Maps dẫn đường, không gửi đi). Mọi receiver, service, provider khác `exported="false"`.
- Dữ liệu gửi ra ngoài của Chặng đổi pin: chữ người dùng gõ để tìm nơi (tới Photon của komoot, tự gửi sau 1 giây ngừng gõ, từ 2 ký tự), toạ độ điểm đi, điểm đến và các điểm đổi pin (tới Nominatim và Valhalla của OpenStreetMap/FOSSGIS), chỉ qua HTTPS, kèm User-Agent tên app (không email, không đường dẫn repo: `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:94`). Nút Dẫn đường chỉ chuyển toạ độ điểm cho Google Maps trên máy. Vị trí hiện tại chỉ đọc khi bấm nút, quyền lúc đang dùng app. Chuyến gần nhất lưu trong kho riêng của app, không sao lưu (R-SEC-01).
- FileProvider của Khoanh tìm chỉ mở `cache/capture/`, cấp quyền đọc tạm từng lần (`plugins/circlesearch/src/main/res/xml/circle_file_paths.xml`).
- Tệp cập nhật nằm trong bộ nhớ đệm riêng của app (app khác không tráo được), kiểm package, số bản, khoá ký, kích thước, mã băm trước khi cài (`app/src/main/java/com/personalextension/app/update/Updater.kt:169`).

## Chưa làm, có lý do

- Ghim chứng chỉ: Google/GitHub đổi chứng chỉ không báo trước, app sẽ mất kết nối; CA giả đã bị chặn ở R-SEC-02.
- Làm rối mã (R8): mã nguồn công khai, không thêm được gì.
- Ghim GitHub Actions theo SHA (chống chuỗi cung ứng CI): nên làm; máy dev không gọi được GitHub API để lấy SHA chắc đúng, sai là CI hỏng.
- Khoá ký cũ còn trong lịch sử git: user chấp nhận (mật khẩu mạnh); đổi khoá buộc gỡ app và làm lại OAuth client.

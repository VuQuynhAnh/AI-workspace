# Plan — Bảo mật chống tấn công từ bên ngoài (Personal Extension)

> Nguồn: user 2026-12-10 "thêm tính năng bảo mật", chốt: chống hacker (app độc hại, mạng, bản cập nhật giả), không cần khoá với người dùng (không vân tay, không chặn chụp màn hình). Commit gộp với bản sửa chấm đỏ (`2026-12-10-cham-do-sau-khi-them-tai-khoan`).
> Repo: `repos/gmailassistant/`. Spec: APP-UC01, APP-UC02; luật mới trong ARCHITECTURE.

## Đã soát, không phải sửa

- Thành phần lộ ra ngoài: chỉ màn chính (launcher), widget Gmail (bắt buộc để launcher gửi `APPWIDGET_UPDATE`; nhận vào chỉ vẽ lại), ô Cài đặt nhanh (cần quyền hệ thống `BIND_QUICK_SETTINGS_TILE`). Mọi receiver, service, provider khác `exported="false"`.
- `PendingIntent` đều `FLAG_IMMUTABLE`, trừ callback của trình cài đặt (Android bắt buộc `MUTABLE`, intent đích là receiver nội bộ).
- FileProvider của Khoanh tìm chỉ mở `cache/capture/`, cấp quyền đọc tạm từng lần.
- Token Gmail/Chat do Google Play services giữ, app không lưu; nhật ký đo không ghi email, token.
- `allowBackup="false"`; repo không chứa khoá ký (`.gitignore`), khoá cũ trong lịch sử git đã được user chấp nhận (mật khẩu mạnh).

## Việc

1. **Kiểm tệp cập nhật trước khi cài** (APP-UC01/BR-6). Tải xong, trước khi giao trình cài đặt:
   - kích thước khớp bản phát hành; mã băm SHA-256 khớp `digest` GitHub ghi cho tệp (có thì kiểm);
   - đúng package `com.personalextension.app`, số bản lớn hơn bản đang cài (chống cài bản cũ có lỗ hổng);
   - cùng chứng chỉ ký với bản đang cài (đọc được thì kiểm; không đọc được thì để Android tự kiểm như trước).
   Sai một điều → xoá tệp, không cài, báo lý do.
2. **Chặn sao chép dữ liệu sang máy khác:** Android 12+ vẫn cho "chuyển dữ liệu sang điện thoại mới" dù `allowBackup="false"`. Thêm `dataExtractionRules` loại trừ mọi dữ liệu (danh sách tài khoản, thư đã báo, nhật ký).
3. **Chỉ HTTPS, chỉ tin chứng chỉ hệ thống:** `networkSecurityConfig` cấm HTTP thường và không tin CA do người dùng/app khác cài (chặn nghe lén bằng CA giả). Android 9+ đã mặc định như vậy; ghi rõ để không ai vô tình mở ra.
4. **Bản ghi lỗi không lộ email, token** (APP-UC02/BR-3): che địa chỉ email và chuỗi giống access token Google trước khi lưu, vì người dùng chép bản ghi gửi đi.

## Không làm (nêu lý do)

- Ghim chứng chỉ (certificate pinning) Google/GitHub: hai bên đổi chứng chỉ không báo trước → app mất kết nối; CA giả đã bị chặn ở việc 3.
- Làm rối mã (R8): mã nguồn công khai trên GitHub, không thêm được gì.
- Ghim GitHub Actions theo SHA: nên làm, nhưng máy dev không gọi được GitHub API để lấy SHA chắc chắn đúng; sai là CI hỏng. Để việc sau.

## File

- [x] `app/.../update/UpdateVersion.kt`: `rejectReason`, `sha256FromDigest` (logic thuần); test `UpdateVersionTest.kt`.
- [x] `app/.../update/Updater.kt`: đọc `digest`, băm khi tải, `verify` (package, số bản, chứng chỉ); `MainActivity.kt` gọi trước khi cài.
- [x] `app/src/main/res/xml/data_extraction_rules.xml`, `network_security_config.xml`; `app/src/main/AndroidManifest.xml`.
- [x] `app/.../CrashLog.kt`: `redact`; test `CrashLogTest.kt`.
- [x] Spec APP-UC01 (BR-6, SC4), APP-UC02 (BR-3, SC3); luật R-SEC-01..03 ở `ARCHITECTURE-SECURITY.md` (tách vì ARCHITECTURE.md chạm 15 KB).

## Rủi ro

- Không biên dịch được trên máy dev: lỗi chỉ lộ ở CI.
- GitHub không trả `digest` cho tệp cũ hoặc đổi định dạng: bỏ qua kiểm băm (vẫn còn kiểm package, số bản, chứng chỉ, và Android tự kiểm khoá ký).
- Đọc chứng chỉ của tệp APK chưa cài có thể trả rỗng trên vài máy: khi đó không chặn, để Android kiểm.

## Kiểm tra

- [ ] CI xanh.
- [x] `node tools/check-docs.mjs`: 0 lỗi; cảnh báo chỉ là sha cũ, hết khi cập nhật sha sau commit.
- [ ] Trên máy: cập nhật bình thường vẫn cài được (bản kế tiếp sau bản này).

# APP-UC01 — Cập nhật app lên bản mới nhất ngay trong app

> Trạng thái: implemented (chưa build ở CI, chưa thử trên máy) · Việc: 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-giao-dien-lich-thu-chat · Cập nhật: 2026-12-09

## Mục tiêu
Chủ máy cập nhật Gmail Assistant lên bản CI vừa phát hành bằng một nút trong app. Không phải mở GitHub, tải APK rồi tìm file để cài.

## Phạm vi
- Vai trò: chủ máy.
- Nguồn bản mới: GitHub Releases của repo **công khai** `VuQuynhAnh/GmailAssistant-releases` (chỉ chứa APK), file `gmailassistant.apk` của bản mới nhất. Mã nguồn và khoá ký vẫn ở repo private `VuQuynhAnh/GmailAssistant`.
- Nút cập nhật nằm ở tab Tổng quan; người dùng không phải nhập gì.
- Ngoài phạm vi: tự kiểm bản mới chạy nền (khi app đóng), tự cài không hỏi lần đầu, quay về bản cũ.

## Quy tắc nghiệp vụ
- BR-1: App không cần token: chỉ đọc bản phát hành công khai. CI build xong thì đẩy APK sang repo công khai bằng Secret `RELEASES_TOKEN` (token fine-grained chỉ cho repo đó, quyền ghi), token này chỉ nằm ở CI. Chưa đặt Secret thì CI bỏ qua bước đó và cảnh báo. Token GitHub của bản trước còn lưu trong máy thì app tự xoá.
- BR-2: App hỏi GitHub khi người dùng bấm **Kiểm tra bản mới**, và tự hỏi khi mở app (tối đa 6 giờ một lần, không hỏi lại khi đang tải/cài hoặc đã thấy bản mới). Số bản lấy từ đuôi tag `poc-v<n>`. Chỉ khi n lớn hơn versionCode đang cài mới là bản mới; không đọc được số thì coi như không có bản mới.
- BR-3: Có bản mới thì hiện tên bản và ghi chú thay đổi (rút gọn). Bấm **Cập nhật** thì:
  - tải APK, hiện phần trăm;
  - giao cho trình cài đặt của Android cài đè. Cùng khoá ký nên dữ liệu, tài khoản và quyền giữ nguyên.
- BR-4: Ràng buộc Android:
  - lần đầu phải cho phép app "cài ứng dụng không rõ nguồn";
  - hệ thống có thể hỏi xác nhận mỗi lần cài; từ khi chính app đã là bên cài, Android 12+ có thể cho cài thẳng.
- BR-5: Repo công khai chưa có bản phát hành nào (404 lúc kiểm) thì báo thường "Chưa có bản mới", không coi là lỗi (2026-12-09). Lỗi khác hiện bằng chữ thường (không tô đỏ) kèm nút Thử lại và cách xử lý:
  - 404 lúc tải: không tìm thấy tệp APK;
  - 403 / 429: GitHub giới hạn số lần hỏi (60 lần/giờ mỗi địa chỉ mạng khi không đăng nhập);
  - mất mạng;
  - bản phát hành không có APK;
  - máy chặn cài, khác khoá ký, đã huỷ.

## Scenario
```gherkin
Scenario: APP-UC01-SC1 Có bản mới
  Given đang cài bản build 12
  When bấm Kiểm tra bản mới và bản mới nhất trên GitHub là poc-v13
  Then app hiện "Có bản mới" kèm ghi chú và nút Cập nhật

Scenario: APP-UC01-SC2 Đang dùng bản mới nhất
  Given đang cài bản build 12
  When bản mới nhất trên GitHub là poc-v12
  Then app báo đang dùng bản mới nhất, không có nút Cập nhật

Scenario: APP-UC01-SC3 Chưa có bản phát hành công khai
  Given repo GmailAssistant-releases chưa có bản nào
  When bấm Kiểm tra bản mới
  Then app báo thường "Chưa có bản mới", không hiện lỗi đỏ
```

## Cài đặt
Chưa build được ở máy dev: test và build chạy ở CI khi push.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 không token, repo công khai | `app/src/main/java/app/gmailassistant/Updater.kt:22`, `app/src/main/java/app/gmailassistant/Updater.kt:56`; xoá token cũ `app/src/main/java/app/gmailassistant/Prefs.kt:111`, `app/src/main/java/app/gmailassistant/MainActivity.kt:106`; CI đẩy APK `.github/workflows/android.yml` (bước "Phát hành công khai") | — |
| BR-2 so phiên bản | `app/src/main/java/app/gmailassistant/UpdateVersion.kt:13`, `app/src/main/java/app/gmailassistant/Updater.kt:56`, `app/src/main/java/app/gmailassistant/MainActivity.kt:380`; tự hỏi khi mở app `app/src/main/java/app/gmailassistant/MainActivity.kt:371`; nút ở Tổng quan `app/src/main/java/app/gmailassistant/ui/Components.kt:155` | `UpdateVersionTest.kt` (SC1, SC2) |
| BR-3 tải và cài | `app/src/main/java/app/gmailassistant/Updater.kt:84`, `app/src/main/java/app/gmailassistant/Updater.kt:115`, `app/src/main/java/app/gmailassistant/MainActivity.kt:402` | — |
| BR-4 quyền cài, xác nhận | `app/src/main/java/app/gmailassistant/MainActivity.kt:402`, `app/src/main/java/app/gmailassistant/InstallReceiver.kt:11`, `app/src/main/AndroidManifest.xml:16` | — |
| BR-5 câu lỗi | 404 lúc kiểm báo thường `app/src/main/java/app/gmailassistant/MainActivity.kt:380`, chữ thường không tô đỏ `app/src/main/java/app/gmailassistant/ui/Components.kt:155`; câu lỗi `app/src/main/java/app/gmailassistant/UpdateVersion.kt:16`, `app/src/main/java/app/gmailassistant/InstallReceiver.kt:11` | `UpdateVersionTest.kt` (câu lỗi); SC3 kiểm trên máy |

## Câu hỏi mở
- [ ] ColorOS bản Trung Quốc có chặn cài từ app (không phải trình quản lý file) không: chỉ biết khi thử trên máy.

# APP-UC01 — Cập nhật app lên bản mới nhất ngay trong app

> Trạng thái: implemented (chưa build ở CI, chưa thử trên máy) · Việc: 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-giao-dien-lich-thu-chat · Cập nhật: 2026-12-09

## Mục tiêu
Chủ máy cập nhật Gmail Assistant lên bản CI vừa phát hành bằng một nút trong app. Không phải mở GitHub, tải APK rồi tìm file để cài.

## Phạm vi
- Vai trò: chủ máy.
- Nguồn bản mới: GitHub Releases của repo `VuQuynhAnh/GmailAssistant` (private), file `gmailassistant.apk` của bản mới nhất.
- Nút cập nhật nằm ở tab Tổng quan; ô dán token ở tab Tài khoản.
- Ngoài phạm vi: tự kiểm bản mới chạy nền (khi app đóng), tự cài không hỏi lần đầu, quay về bản cũ.

## Quy tắc nghiệp vụ
- BR-1: Repo private nên app cần token GitHub **chỉ đọc**:
  - loại fine-grained, chỉ repo GmailAssistant, quyền Contents: Read-only;
  - người dùng dán vào app một lần;
  - lưu dạng mã hoá bằng khoá trong Android Keystore;
  - không ghi vào nhật ký, không hiện lại;
  - xoá được bất cứ lúc nào.
- BR-2: App hỏi GitHub khi người dùng bấm **Kiểm tra bản mới**, và tự hỏi khi mở app (đã có token, tối đa 6 giờ một lần, không hỏi lại khi đang tải/cài hoặc đã thấy bản mới). Số bản lấy từ đuôi tag `poc-v<n>`. Chỉ khi n lớn hơn versionCode đang cài mới là bản mới; không đọc được số thì coi như không có bản mới.
- BR-3: Có bản mới thì hiện tên bản và ghi chú thay đổi (rút gọn). Bấm **Cập nhật** thì:
  - tải APK, hiện phần trăm;
  - giao cho trình cài đặt của Android cài đè. Cùng khoá ký nên dữ liệu, tài khoản và quyền giữ nguyên.
- BR-4: Ràng buộc Android:
  - lần đầu phải cho phép app "cài ứng dụng không rõ nguồn";
  - hệ thống có thể hỏi xác nhận mỗi lần cài; từ khi chính app đã là bên cài, Android 12+ có thể cho cài thẳng.
- BR-5: Lỗi hiện kèm cách xử lý:
  - 401: token sai hoặc hết hạn;
  - 404: token không được đọc repo, hoặc chưa có bản phát hành;
  - 403: bị chặn tạm thời;
  - mất mạng;
  - bản phát hành không có APK;
  - máy chặn cài, khác khoá ký, đã huỷ.

## Scenario
```gherkin
Scenario: APP-UC01-SC1 Có bản mới
  Given đang cài bản build 12 và đã lưu token
  When bấm Kiểm tra bản mới và bản mới nhất trên GitHub là poc-v13
  Then app hiện "Có bản mới" kèm ghi chú và nút Cập nhật

Scenario: APP-UC01-SC2 Đang dùng bản mới nhất
  Given đang cài bản build 12
  When bản mới nhất trên GitHub là poc-v12
  Then app báo đang dùng bản mới nhất, không có nút Cập nhật

Scenario: APP-UC01-SC3 Token hết hạn
  Given token đã lưu bị thu hồi
  When bấm Kiểm tra bản mới
  Then app báo token sai hoặc hết hạn và gợi ý tạo token mới
```

## Cài đặt
Chưa build được ở máy dev: test và build chạy ở CI khi push.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 token mã hoá | `app/src/main/java/app/gmailassistant/SecretStore.kt:36`, `app/src/main/java/app/gmailassistant/Prefs.kt:85`, ô nhập `app/src/main/java/app/gmailassistant/ui/AccountsTab.kt:125` | — |
| BR-2 so phiên bản | `app/src/main/java/app/gmailassistant/UpdateVersion.kt:13`, `app/src/main/java/app/gmailassistant/Updater.kt:55`, `app/src/main/java/app/gmailassistant/MainActivity.kt:346`; tự hỏi khi mở app `app/src/main/java/app/gmailassistant/MainActivity.kt:337`; nút ở Tổng quan `app/src/main/java/app/gmailassistant/ui/Components.kt:117` | `UpdateVersionTest.kt` (SC1, SC2) |
| BR-3 tải và cài | `app/src/main/java/app/gmailassistant/Updater.kt:86`, `app/src/main/java/app/gmailassistant/Updater.kt:117`, `app/src/main/java/app/gmailassistant/MainActivity.kt:371` | — |
| BR-4 quyền cài, xác nhận | `app/src/main/java/app/gmailassistant/MainActivity.kt:371`, `app/src/main/java/app/gmailassistant/InstallReceiver.kt:11`, `app/src/main/AndroidManifest.xml:16` | — |
| BR-5 câu lỗi | `app/src/main/java/app/gmailassistant/UpdateVersion.kt:16`, `app/src/main/java/app/gmailassistant/InstallReceiver.kt:11` | `UpdateVersionTest.kt` (SC3) |

## Câu hỏi mở
- [ ] ColorOS bản Trung Quốc có chặn cài từ app (không phải trình quản lý file) không: chỉ biết khi thử trên máy.

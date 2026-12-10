# APP-UC01 — Cập nhật app lên bản mới nhất ngay trong app

> Trạng thái: implemented (CI xanh, chưa thử cập nhật trên máy) · Việc: 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-pex-sieu-app, 2026-12-10-bao-mat-chong-tan-cong (BR-6, SC4) · Cập nhật: 2026-12-10 · Kiểm ở commit `56ebfcd` (nhánh `main`, 2026-12-10)

## Mục tiêu
Chủ máy cập nhật Personal Extension (cả app chủ lẫn mọi tiện ích, vì cùng một APK) lên bản CI vừa phát hành bằng một nút trong app. Không phải mở GitHub, tải APK rồi tìm file để cài.

## Phạm vi
- Vai trò: chủ máy.
- Nguồn bản mới: GitHub Releases của chính repo mã nguồn `VuQuynhAnh/PersonalExtension` (công khai từ 2026-12-09, user chốt bỏ repo phát hành riêng), file `personalextension.apk` của bản mới nhất. Khoá ký chỉ ở Secret CI, không nằm trong repo.
- Nút cập nhật ở tab **Cài đặt** của màn Personal Extension (app chủ). Tiện ích không tự cập nhật riêng (user chốt 2026-12-09: một bộ cập nhật chung).
- Ngoài phạm vi: tự kiểm bản mới chạy nền (khi app đóng), tự cài không hỏi lần đầu, quay về bản cũ.

## Quy tắc nghiệp vụ
- BR-1: App không cần token: chỉ đọc bản phát hành công khai. CI build xong tạo bản phát hành ở chính repo bằng token mặc định của CI, không cần Secret riêng. Bản cài 0.2.19 trở về trước còn hỏi repo `PersonalExtension-releases` (không có) nên phải cài tay một lần.
- BR-2: App hỏi GitHub khi người dùng bấm **Kiểm tra bản mới**, và tự hỏi khi mở màn Personal Extension (tối đa 6 giờ một lần, không hỏi lại khi đang tải/cài hoặc đã thấy bản mới). Số bản lấy từ đuôi tag `pex-v<n>`. Chỉ khi n lớn hơn versionCode đang cài mới là bản mới; không đọc được số thì coi như không có bản mới.
- BR-3: Có bản mới thì hiện tên bản và ghi chú thay đổi (rút gọn). Bấm **Cập nhật** thì:
  - tải APK, hiện phần trăm;
  - giao cho trình cài đặt của Android cài đè. Cùng khoá ký nên dữ liệu, tài khoản, quyền và trạng thái bật/tắt tiện ích giữ nguyên.
- BR-4: Ràng buộc Android:
  - lần đầu phải cho phép app "cài ứng dụng không rõ nguồn";
  - hệ thống có thể hỏi xác nhận mỗi lần cài; từ khi chính app đã là bên cài, Android 12+ có thể cho cài thẳng.
- BR-5: Repo công khai chưa có bản phát hành nào (404 lúc kiểm) thì báo thường "Chưa có bản mới", không coi là lỗi. Lỗi khác hiện bằng chữ thường (không tô đỏ) kèm nút Thử lại và cách xử lý:
  - 404 lúc tải: không tìm thấy tệp APK;
  - 403 / 429: GitHub giới hạn số lần hỏi (60 lần/giờ mỗi địa chỉ mạng khi không đăng nhập);
  - mất mạng;
  - bản phát hành không có APK;
  - máy chặn cài, khác khoá ký, đã huỷ.
- BR-6: Tải xong, **kiểm tệp trước khi cài**, sai một điều thì xoá tệp, không cài, báo lý do (2026-12-10, chống bản cập nhật giả hoặc bị tráo trên đường tải):
  - kích thước khớp bản phát hành; mã băm SHA-256 khớp mã GitHub ghi cho tệp (GitHub không ghi thì bỏ qua);
  - đúng package `com.personalextension.app`, số bản lớn hơn bản đang cài (không cài lại bản cũ có lỗ hổng);
  - cùng chứng chỉ ký với bản đang cài; máy không đọc được chứng chỉ của tệp thì không chặn, Android vẫn tự từ chối bản khác khoá ký.

## Scenario
```gherkin
Scenario: APP-UC01-SC1 Có bản mới
  Given đang cài bản build 12
  When bấm Kiểm tra bản mới và bản mới nhất trên GitHub là pex-v13
  Then app hiện "Có bản mới" kèm ghi chú và nút Cập nhật

Scenario: APP-UC01-SC2 Đang dùng bản mới nhất
  Given đang cài bản build 12
  When bản mới nhất trên GitHub là pex-v12
  Then app báo đang dùng bản mới nhất, không có nút Cập nhật

Scenario: APP-UC01-SC3 Chưa có bản phát hành công khai
  Given repo PersonalExtension chưa có bản phát hành nào
  When bấm Kiểm tra bản mới
  Then app báo thường "Chưa có bản mới", không hiện lỗi đỏ

Scenario: APP-UC01-SC4 Tệp cập nhật bị tráo
  Given có bản mới pex-v13, bản đang cài pex-v12
  When tệp tải về sai mã băm GitHub ghi, hoặc khác package, hoặc số bản không lớn hơn 12, hoặc khác khoá ký
  Then app xoá tệp, không mở trình cài đặt và báo lý do
  When tệp tải về đúng mọi điều trên
  Then app giao tệp cho trình cài đặt như bình thường
```

## Cài đặt
Chưa build được ở máy dev: test và build chạy ở CI khi push.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 không token, repo công khai | `app/src/main/java/com/personalextension/app/update/Updater.kt:25`, `app/src/main/java/com/personalextension/app/update/Updater.kt:70`; CI phát hành `.github/workflows/android.yml:82` | — |
| BR-2 so phiên bản | `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:13`, `app/src/main/java/com/personalextension/app/MainActivity.kt:127`; tự hỏi khi mở `app/src/main/java/com/personalextension/app/MainActivity.kt:119`; nút ở tab Cài đặt `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:207` | `UpdateVersionTest.kt` (SC1, SC2) |
| BR-3 tải và cài | `app/src/main/java/com/personalextension/app/update/Updater.kt:104`, `app/src/main/java/com/personalextension/app/update/Updater.kt:179`, `app/src/main/java/com/personalextension/app/MainActivity.kt:149` | — |
| BR-4 quyền cài, xác nhận | `app/src/main/java/com/personalextension/app/MainActivity.kt:149`, `app/src/main/java/com/personalextension/app/update/InstallReceiver.kt:11`, `app/src/main/AndroidManifest.xml:8` | — |
| BR-5 câu lỗi | 404 lúc kiểm báo thường `app/src/main/java/com/personalextension/app/MainActivity.kt:127`, chữ thường không tô đỏ `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:207`; câu lỗi `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:16`, `app/src/main/java/com/personalextension/app/update/InstallReceiver.kt:11` | `UpdateVersionTest.kt` (câu lỗi); SC3 kiểm trên máy |
| BR-6 kiểm tệp trước khi cài | quy tắc `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:39`, mã băm GitHub `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:60`, `app/src/main/java/com/personalextension/app/update/Updater.kt:85`; đọc tệp và bản đang cài `app/src/main/java/com/personalextension/app/update/Updater.kt:142`, chặn `app/src/main/java/com/personalextension/app/update/Updater.kt:133`; báo lỗi `app/src/main/java/com/personalextension/app/MainActivity.kt:166` | `UpdateVersionTest.kt` (SC4) |

## Câu hỏi mở
- [ ] ColorOS bản Trung Quốc có chặn cài từ app (không phải trình quản lý file) không: chỉ biết khi thử trên máy.
- [x] Nút cập nhật luôn báo "Chưa có bản mới" vì repo `PersonalExtension-releases` chưa từng được tạo (404 bị coi là chưa có bản mới, BR-5). Đã chuyển nguồn về chính repo `PersonalExtension` (2026-12-09).

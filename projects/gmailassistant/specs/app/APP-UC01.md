# APP-UC01 — Cập nhật app lên bản mới nhất ngay trong app

> Trạng thái: implemented (CI xanh, chưa thử cập nhật trên máy) · Việc: 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-pex-sieu-app, 2026-12-10-bao-mat-chong-tan-cong (BR-6, SC4), 2026-12-11-ghi-chu-cap-nhat (BR-3 Có gì mới, SC5, SC6) · Cập nhật: 2026-12-11 · Kiểm ở commit `9e1917a` (nhánh `main`, 2026-12-11)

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
- BR-3: Có bản mới thì hiện tên bản và mục **Có gì mới**, sửa ngày 2026-12-11 (trước đó hiện ghi chú phát hành, toàn cách cài và SHA-1):
  - gộp thay đổi của **mọi bản từ sau bản đang cài tới bản mới nhất** (30 bản phát hành gần nhất), bản mới trước, bỏ dòng trùng, mỗi dòng mở đầu bằng tên tiện ích ("Gmail: …", "Khoanh tìm: …", "Lịch âm: …", "Ứng dụng: …");
  - tối đa 8 dòng, nhiều hơn thì thêm "…và N thay đổi khác";
  - không hiện thông số kỹ thuật (cách cài APK, SHA-1, link commit): những thứ này chỉ ở trang GitHub;
  - nguồn: CI lấy tiêu đề commit `feat`/`fix`/`perf` kể từ bản trước, ghi vào khối "Có gì mới" đầu ghi chú bản phát hành. Bản 0.2.46 trở về trước không có khối này nên không góp dòng nào;
  - không đọc được danh sách bản phát hành thì dùng tóm tắt của bản mới nhất; không có tóm tắt nào thì chỉ hiện tên bản và nút Cập nhật, **không chặn cập nhật**.

  Bấm **Cập nhật** thì:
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

Scenario: APP-UC01-SC5 Có gì mới gộp từ bản đang dùng
  Given đang cài bản build 12
  And bản 13 có "Lịch âm: Ô ngày rõ hơn", "Gmail: Thử cho đồng hồ"; bản 14 có "Khoanh tìm: Gửi cả màn hình không còn văng"
  When app thấy bản mới pex-v14
  Then mục Có gì mới lần lượt là dòng của bản 14 rồi hai dòng của bản 13
  And không có dòng nào của bản 12

Scenario: APP-UC01-SC6 Không hiện thông số kỹ thuật
  Given ghi chú bản phát hành có cách cài APK và SHA-1 khoá ký
  When app hiện thẻ Có bản mới
  Then thẻ không có cách cài APK hay SHA-1
  And bản không có khối Có gì mới thì không góp dòng nào, nút Cập nhật vẫn dùng được
```

## Cài đặt
Chưa build được ở máy dev: test và build chạy ở CI khi push.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 không token, repo công khai | `app/src/main/java/com/personalextension/app/update/Updater.kt:28`, `app/src/main/java/com/personalextension/app/update/Updater.kt:73`; CI phát hành `.github/workflows/android.yml:83` | — |
| BR-2 so phiên bản | `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:13`, `app/src/main/java/com/personalextension/app/MainActivity.kt:128`; tự hỏi khi mở `app/src/main/java/com/personalextension/app/MainActivity.kt:120`; nút ở tab Cài đặt `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:206` | `UpdateVersionTest.kt` (SC1, SC2) |
| BR-3 Có gì mới | CI ghi khối tóm tắt `.github/workflows/android.yml:83`; đọc danh sách bản phát hành `app/src/main/java/com/personalextension/app/update/Updater.kt:108`; gộp, lọc, cắt `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:79`, `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:89`; gọi khi có bản mới `app/src/main/java/com/personalextension/app/MainActivity.kt:137`; hiện `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:224` | `UpdateVersionTest.kt` (SC5, SC6, trùng dòng, tối đa 8 dòng) |
| BR-3 tải và cài | `app/src/main/java/com/personalextension/app/update/Updater.kt:131`, `app/src/main/java/com/personalextension/app/update/Updater.kt:206`, `app/src/main/java/com/personalextension/app/MainActivity.kt:154` | — |
| BR-4 quyền cài, xác nhận | `app/src/main/java/com/personalextension/app/MainActivity.kt:154`, `app/src/main/java/com/personalextension/app/update/InstallReceiver.kt:11`, `app/src/main/AndroidManifest.xml:8` | — |
| BR-5 câu lỗi | 404 lúc kiểm báo thường `app/src/main/java/com/personalextension/app/MainActivity.kt:145`, chữ thường không tô đỏ `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:242`; câu lỗi `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:16`, `app/src/main/java/com/personalextension/app/update/InstallReceiver.kt:11` | `UpdateVersionTest.kt` (câu lỗi); SC3 kiểm trên máy |
| BR-6 kiểm tệp trước khi cài | quy tắc `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:39`, mã băm GitHub `app/src/main/java/com/personalextension/app/update/UpdateVersion.kt:60`, `app/src/main/java/com/personalextension/app/update/Updater.kt:88`; đọc tệp và bản đang cài `app/src/main/java/com/personalextension/app/update/Updater.kt:169`, chặn `app/src/main/java/com/personalextension/app/update/Updater.kt:160`; báo lỗi `app/src/main/java/com/personalextension/app/MainActivity.kt:171` | `UpdateVersionTest.kt` (SC4) |

## Câu hỏi mở
- [ ] ColorOS bản Trung Quốc có chặn cài từ app (không phải trình quản lý file) không: chỉ biết khi thử trên máy.
- [x] Nút cập nhật luôn báo "Chưa có bản mới" vì repo `PersonalExtension-releases` chưa từng được tạo (404 bị coi là chưa có bản mới, BR-5). Đã chuyển nguồn về chính repo `PersonalExtension` (2026-12-09).

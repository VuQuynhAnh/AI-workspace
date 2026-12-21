# Plan: Chỉ đường lên đồng hồ (tiện ích mới)

> Nguồn: user yêu cầu 2026-12-21 ("làm đi, code luôn và cài luôn version mới"). Máy đeo: Huawei Band 11 qua Huawei Health.
> Spec: `specs/navigation/NAV-UC01.md`. Repo: `repos/gmailassistant/` (PersonalExtension).

## Bối cảnh

Band 11 không có Maps/Navigation và không cài được app đồng hồ kiểu Gnavi (chỉ dòng Watch FIT 3+, GT 4+). Các app chạy được trên Band (BandNav, Huawei Band Maps) đều chuyển thông báo: đọc thông báo dẫn đường của Google Maps rồi phát lại thành thông báo thường để app đồng hồ chuyển sang. Thông báo dẫn đường của Maps là thông báo thường trực, app đồng hồ thường bỏ qua.

## Quyết định (tự chọn, có mặc định hợp lý)

- Tiện ích mới id `navrelay`, tên "Chỉ đường lên đồng hồ", module `:plugins:navrelay`, tiền tố tài nguyên `navrelay_`, domain spec `NAV`.
- Đọc thông báo bằng `NotificationListenerService` (dùng đúng mục đích: đọc thông báo của Google Maps). Chỉ xét gói `com.google.android.apps.maps`, bỏ qua mọi app khác ngay; không lưu, không ghi log nội dung.
- Phát lại: mỗi chỉ dẫn một thông báo **id mới** (ghi đè chỉ là cập nhật, đồng hồ có thể không nhận lại), huỷ thông báo trước để điện thoại chỉ giữ chỉ dẫn hiện tại. Kênh mức mặc định, không tiếng, không rung trên điện thoại (Maps đã đọc chỉ dẫn), đồng hồ tự rung.
- Chống rung liên tục: chỉ phát khi có chỉ dẫn mới, hoặc khoảng cách tới chỗ rẽ vừa xuống dưới một mốc (mặc định 500 m, 200 m, 50 m; người dùng chọn).
- Mũi tên chữ (← → ↖ ↗ ↑ ↩ ↻ ●) đầu tiêu đề, tắt được nếu đồng hồ hiện ô vuông.
- Logic tách khỏi Android (`NavParser`, `RelayRules`) có JUnit (R-LOGIC-01).

## Việc

- [x] Spec NAV-UC01 + glossary + PLG-UC01 (thêm tiện ích thứ tư).
- [x] Module `plugins/navrelay`: build.gradle.kts, manifest (listener `exported=true` có quyền `BIND_NOTIFICATION_LISTENER_SERVICE`), strings, icon.
- [x] `NavParser` (tách khoảng cách / chỉ dẫn / mũi tên) + test.
- [x] `RelayRules` (khi nào phát) + test.
- [x] `NavListenerService`, `RelayNotify`, `NavSettings`, `NavRelayPlugin`, `MainActivity` (Compose: quyền đọc thông báo, bật/tắt, mốc, mũi tên, thử cho đồng hồ, chỉ dẫn gần nhất).
- [x] Đăng ký: `settings.gradle.kts`, `app/build.gradle.kts`, `PluginRegistry`.
- [x] README (bảng tiện ích, cách dùng, mã nguồn chính), ARCHITECTURE (module, kho, R-SEC ngoại lệ exported, bẫy).
- [x] Commit `feat(navrelay)` theo R-UPD-01, push `main`, chờ CI xanh (commit README `[skip ci]`).
- [x] check-docs sạch, workspace commit con trỏ.

## Rủi ro

- Chưa biết chính xác trường nào của thông báo Maps chứa khoảng cách (tiêu đề hay nội dung, đổi theo phiên bản/ngôn ngữ): parser dò mọi trường; màn tiện ích hiện "chỉ dẫn gần nhất đọc được" để kiểm trên máy.
- Huawei Health có thể chỉ chuyển khi điện thoại khoá màn hình, và có thể bỏ thông báo kênh không tiếng: có nút Thử cho đồng hồ; không tới thì bật tiếng kênh trong cài đặt.
- Listener được hệ thống giữ kết nối nên tiến trình app sống lâu hơn: không dùng điều này để giữ Gmail chạy (luật dự án); tắt chuyển chỉ dẫn thì `requestUnbind`.
- Chưa build được ở máy dev: lỗi biên dịch chỉ lộ ở CI.

## Kết quả

- Commit `bc006ab` (repo con) → CI xanh, bản 0.2.48 (`pex-v48`), CI ghi README `32c235d`.
- Chưa thử trên máy: SC1, SC4, SC6, SC7 và các câu hỏi mở của NAV-UC01.

## Vòng 2 (user 2026-12-21: muốn có bản đồ; Band 11 không có AppGallery → không làm được; chọn thêm mũi tên và thanh tiến độ)

- [x] Kiểu mũi tên Mảnh / Đậm / Tắt (chuyển cài đặt bật/tắt của 0.2.48), thanh tiến độ 5 ô × 200 m, kiểu ■□ / ●○ / ▰▱ / Tắt (NAV-UC01/BR-3, BR-8), test.
- [x] Thử cho đồng hồ gửi ba mẫu, mỗi mẫu một kiểu (BR-5).
- [x] Spec, README, ARCHITECTURE; commit `8c9cea7`, push.
- [x] CI xanh: bản 0.2.49 (README `4d46f10`).
- [ ] User chọn kiểu hiện đúng trên Band 11.

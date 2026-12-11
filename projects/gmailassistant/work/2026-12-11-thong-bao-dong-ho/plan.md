# Plan — Thông báo thư/tin Chat tới đồng hồ không sót (Gmail Assistant)

> Nguồn: user báo 2026-12-11. Điện thoại nhận thông báo của Personal Extension nhưng đồng hồ Huawei Band 10 (qua Huawei Health trên OPPO) không nhận, trong khi app khác vẫn tới khi khoá màn hình; trước khi gộp siêu app thì đồng hồ nhận đều. Yêu cầu: tối ưu và tương thích nhất có thể, **không sót thông báo thư và tin Chat nào**.
> Repo: `repos/gmailassistant/` (nhánh `main`). Spec: NTF-UC01 (BR-1, BR-5), NTF-UC02 (BR-7 thông báo thử).

## Chẩn đoán (đọc code, chưa có kết quả thử trên máy)

- Mã gói đổi `app.gmailassistant` → `com.personalextension.app` (commit `f9ce902`, `app/build.gradle.kts:19`). Huawei Health giữ danh sách app theo mã gói. User đã bật Personal Extension trong danh sách, nhưng đồng hồ vẫn chưa nhận.
- Cách dựng thông báo gần như giữ nguyên so với bản cũ (đã diff `Notifier.kt`; chỉ thêm nút "Xem thư"). Nghi vấn còn lại:
  1. Kênh "Thư mới" / "Tin Chat mới" của app mới đang **im lặng** (ColorOS tắt sẵn âm thanh, thông báo nổi cho app mới cài). Bộ chuyển thông báo của đồng hồ thường bỏ qua thông báo im lặng. `Notifier.channelOn` (`Notifier.kt:78`) chỉ chặn khi kênh tắt hẳn (`IMPORTANCE_NONE`), không phát hiện kênh im lặng.
  2. Báo gộp: thư lẻ im lặng (`GROUP_ALERT_SUMMARY`, `Notifier.kt:279`), chỉ tóm tắt kêu (`Notifier.kt:326`). Bộ chuyển thông báo nào bỏ qua thông báo im lặng và thông báo tóm tắt thì **mất cả lô thư**. Đây là chỗ sót thật, áp cho mọi hãng đồng hồ.
  3. Thông báo thử dùng cùng một id (`messageId = "test"`, `Notifier.kt:235`). Thử lại khi thông báo cũ còn trên thanh thông báo chỉ là cập nhật, nên đồng hồ có thể không nhận lại.
  4. Huawei Health có thể không chuyển khi điện thoại đang được dùng (chưa xác minh). Thư báo lúc bật màn hình (BR-14) thì user đang nhìn điện thoại nên không tính là sót.

## Quyết định của user

- 2026-12-11: không cần mỗi thư kêu riêng, chỉ cần đồng hồ nhận ổn định → mỗi lô vẫn kêu một lần, nhưng kêu ở thông báo của thư/tin mới nhất thay vì ở tóm tắt.
- Lớp 2 (Wear Engine gửi thẳng tới đồng hồ Huawei) tạm gác. Rủi ro chặn: `Notification.Builder.setPackageName` là "tên gói app trên thiết bị đeo", có thể cần app chạy trên đồng hồ, mà chưa thấy tài liệu xác nhận Band 10 cài được app bên thứ ba. Tài liệu Huawei dựng bằng JavaScript, công cụ không đọc được.

## Việc lớp 1 (đã làm, chưa build CI)

- [x] `NotifyRules.kt` (mới, thuần): `loudIndex` chọn thư/tin mới nhất để kêu, `quiet` nhận ra kênh im lặng. Test `NotifyRulesTest.kt` (NTF-UC01-SC22, NTF-UC02-SC11).
- [x] `Notifier.kt`: thư và tin Chat chỉ thư/tin mới nhất kêu, phát sau cùng; tóm tắt luôn `GROUP_ALERT_CHILDREN` (im). Thông báo thử id mới mỗi lần. `channelQuiet`. `WATCH_TESTS` + `watchTest` (4 kiểu: đầy đủ, không nhóm, không ẩn màn khoá, tối giản).
- [x] `MainActivity.kt`: `sendWatchTest` chờ 8 giây rồi phát 4 kiểu cách nhau 6 giây.
- [x] Giao diện: cảnh báo kênh im lặng ở Cần xử lý (không làm chấm tổng đỏ); nút "Thử cho đồng hồ" ở tab Thiết lập và bước 5 tab Hướng dẫn, kèm hướng dẫn cho đồng hồ.
- [x] Tài liệu: NTF-UC01 BR-1, SC22; NTF-UC02 BR-2, BR-7, BR-8, SC11, SC12; ARCHITECTURE-GMAIL bẫy 11; README; cập nhật `file:line` lệch dòng.
- [ ] Push để CI chạy test và build (chờ user cho commit), rồi cập nhật mốc commit của ARCHITECTURE-GMAIL.
- [ ] Thử trên máy: Thử cho đồng hồ khi khoá màn hình, ghi kiểu nào tới Band 10.

## Đề xuất thêm từ tài liệu nghiên cứu của user (user chốt 2026-12-11: làm 3 mục áp dụng được)

Đã đọc mã nguồn Noti Keeper (GPL-3.0) và Heartbeat Fixer for FCM (Apache-2.0). Cả hai gửi broadcast nội bộ, không công khai, tới Google Play services (`GCM_RECONNECT`, `MCS_HEARTBEAT`, `GTALK_HEARTBEAT`) bằng báo thức `setExactAndAllowWhileIdle` mỗi 5–30 phút; không có quyền INTERNET, không NotificationListener. Chúng chỉ giúp thông báo đẩy (FCM) của app Gmail gốc, app ngân hàng; Gmail Assistant tự hỏi Gmail API nên không dùng FCM.

- Áp dụng được, API công khai, ít rủi ro:
  - [x] Cảnh báo "Hệ thống hạn chế chạy nền" khi `ActivityManager.isBackgroundRestricted()`.
  - [x] Cảnh báo "Trình tiết kiệm dữ liệu chặn dữ liệu nền" khi `ConnectivityManager.restrictBackgroundStatus` = bật.
  - [x] Nút mở thẳng trang Tự khởi động của ColorOS (thử lần lượt component `com.coloros.safecenter` / `com.oplus.safecenter`, lỗi thì mở trang thông tin app).
- Không làm trong PEX lúc này:
  - Heartbeat FCM: không liên quan tới thư của Gmail Assistant; dựa vào broadcast nội bộ của Play services; mã Noti Keeper là GPL-3.0 nên không chép vào được. Nếu muốn cải thiện app Gmail gốc / ngân hàng: cài riêng Noti Keeper (13 KB, không mạng, đọc được mã) và đo trước/sau; hiệu quả rõ mới cân nhắc tiện ích riêng tự viết.
  - Notification Assistant đọc thông báo ngân hàng (NotificationListener): không sửa được thông báo đẩy không tới máy, chỉ thêm quyền nhạy cảm.

## Giới hạn của "không sót"

- App chỉ báo được thư nó kiểm thấy: nếu ColorOS chặn chạy nền thì thư tới chậm (đã có BR-13, nhật ký). Mỗi lần kiểm báo riêng tối đa 20 thư mỗi tài khoản, phần dư gộp "Còn n thư mới khác" (BR-11).
- Lớp 1 không biết đồng hồ có nhận hay không: việc chuyển do Huawei Health quyết định. Chỉ lớp 2 có kết quả gửi để thử lại.

## Rủi ro

- Lớp 1: điện thoại kêu nhiều lần khi về một lô thư (sau giờ nghỉ dồn thư, kết thúc mất mạng). Giảm nhờ cooldown của Android 15; nếu vẫn phiền thì cân nhắc kêu tối đa vài thư rồi im.
- Lớp 2 có thể **không làm được với Band 10** (cần app trên đồng hồ). Cần tài khoản Huawei Developer, chờ duyệt quyền; chỉ thử được trên máy thật, CI chỉ build.
- Không biên dịch được trên máy dev: lỗi chỉ lộ ở CI.

## Vòng 2: tìm thành phần làm Band 10 bỏ thông báo (2026-12-11)

Kết quả thử trên máy với bản 0.2.42: Band 10 chỉ nhận kiểu 4/4 (tối giản). Kiểu 3/4 chỉ hơn kiểu 4/4 ở 5 thành phần: màu (`setColor`), ảnh lớn (`setLargeIcon`, chữ cái đầu), dòng phụ (`setSubText`), kiểu chữ dài (`BigTextStyle`), loại thư (`CATEGORY_EMAIL`). Một trong số đó (hoặc vài cái cùng lúc) làm Huawei Health bỏ thông báo. Thông báo thật còn thêm nhóm và ẩn trên màn khoá, nên cũng phải kiểm hai thứ này riêng.

- [x] `Notifier.watchTest`: đổi sang dò từng thành phần. Kiểu 1 là kiểu tối giản (đối chứng). Mỗi kiểu sau là kiểu tối giản cộng đúng một thành phần: màu, ảnh lớn, dòng phụ, kiểu chữ dài, loại thư, nhóm, ẩn trên màn khoá (8 kiểu, mất khoảng 50 giây).
- [x] Spec NTF-UC02 BR-7, SC12; README; `file:line`. Push để CI build.
- [x] Thử trên máy (0.2.43): Band 10 nhận cả 8 kiểu, không thành phần nào bị lọc khi đứng riêng. Lần thử trước (0.2.42) chỉ kiểu 4/4 tới: có thể do tổ hợp nhiều thành phần, hoặc do lúc đó màn hình chưa khoá kịp (kiểu 1–3 tới ở giây 8–20, kiểu 4 ở giây 26).
- [ ] Vòng 3: bỏ hoặc thay thành phần đó trong thông báo thư, tin Chat và tóm tắt. Giữ nguyên những thành phần đồng hồ nhận được.

## Vòng 3: thử cộng dồn (2026-12-11)

User xác nhận lần thử đầu đã khoá màn hình. Nghi vấn còn lại: Huawei Health bỏ thông báo khi gộp nhiều thành phần.

- [x] `Notifier.watchTest`: 8 kiểu cộng dồn: tối giản, + màu, + ảnh lớn, + dòng phụ, + chữ mở rộng, + loại email và giờ, + ẩn màn khoá, + nhóm và nút (giống thư thật). Spec NTF-UC02 BR-7, SC12; ARCHITECTURE-GMAIL bẫy 11.
- [ ] Thử trên máy: kiểu đầu tiên không tới Band 10 chỉ ra thành phần cần bỏ hoặc thay trong thông báo thư, tin Chat. Cả 8 đều tới thì xét lại cách thử lần đầu và hỏi thư thật có tới không.
- [x] Kết quả (0.2.44): về màn hình chính rồi khoá máy thì Band 10 nhận cả 8 kiểu, kể cả kiểu 8 giống thư thật → cách dựng thông báo không có lỗi, không cần sửa. Vuốt app khỏi đa nhiệm thì không có thông báo thử nào: hẹn giờ thử nằm trong tiến trình app, ColorOS tắt tiến trình.
- [x] Hướng dẫn thử: "về màn hình chính rồi khoá máy, đừng vuốt app khỏi đa nhiệm" (thông báo nhỏ, tab Hướng dẫn, README, spec BR-7, SC12, bẫy 11).
- [ ] Thử trên máy: vuốt app khỏi đa nhiệm rồi tự gửi một thư, xem điện thoại có báo không (lịch kiểm có sống sau khi vuốt không). Không báo thì khoá thẻ đa nhiệm là bắt buộc (đã có ở bước 4 tab Hướng dẫn).

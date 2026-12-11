# CTS-UC01 — Khoanh vùng trên ảnh màn hình rồi tìm bằng Google Lens hoặc Gemini

> Trạng thái: implemented (CI xanh, đã thử trên Find X5 Pro: chụp, khoanh, tìm chạy được) · Việc: 2026-12-09-circle-to-search, 2026-12-09-khoanh-tim-vung-tuy-chinh (sửa app bị đóng sau Bắt đầu), 2026-12-11-khoanh-tim-van-khi-khong-khoanh (ghi ảnh trên luồng nền, SC3, SC7) · Cập nhật: 2026-12-11 · Kiểm ở commit `f832040` (repo PersonalExtension, nhánh `main`, 2026-12-11)

## Mục tiêu
Máy đích (Find X8, ColorOS 15 bản Trung Quốc) không có Circle to Search của Google; tính năng khoanh tìm của OPPO/小布 dùng dịch vụ Trung Quốc. Tiện ích **Khoanh tìm** cho phép: kích hoạt → ảnh màn hình hiện lên → khoanh vùng cần tìm → gửi vùng đó sang Google Lens hoặc Gemini (user chốt 2026-12-09).

## Phạm vi
- Kích hoạt từ vùng kích hoạt (CTS-UC02), ô Cài đặt nhanh "Khoanh tìm", hoặc nút "Thử ngay" trong tiện ích.
- Chụp bằng MediaProjection, mỗi lần một phiên (phương án A, user chốt 2026-12-09): Android 14+ bắt người dùng bấm đồng ý mỗi lần.
- Ngoài phạm vi bước này: phương án B (giữ phiên chụp dài), C (trợ lý số mặc định), nhận dạng chữ trên máy, lịch sử tìm.

## Quy tắc nghiệp vụ
- BR-1: **Chụp:** hộp thoại đồng ý của Android (chọn toàn màn hình nếu máy hỏi). Đồng ý xong app lấy **một** khung hình đúng kích thước điểm ảnh của màn hình rồi dừng chụp ngay; biểu tượng chia sẻ màn hình chỉ hiện trong lúc đó. Vùng kích hoạt được ẩn trước khi chụp để không lọt vào ảnh. Từ chối thì không làm gì thêm.
- BR-2: **Khoanh:** ảnh hiện toàn màn hình, khớp 1:1 với màn hình vừa chụp. Vẽ một nét tự do quanh vùng cần tìm; nhấc tay thì lấy khung chữ nhật bao nét vẽ, nới thêm lề 16 điểm ảnh, giới hạn trong ảnh. Nét quá nhỏ (khung dưới 48 điểm ảnh một chiều) thì báo "Khoanh rộng hơn" và coi như chưa khoanh. Chưa khoanh thì câu nhắc nói rõ có thể bấm thẳng nút để tìm cả màn hình. Vẽ nét mới là xoá nét cũ (không có nút Khoanh lại, user bỏ 2026-12-09).
- BR-3: **Tìm:** sau khi khoanh, thanh dưới có **Google Lens**, **Gemini**, **Chia sẻ…**. Lens: gửi ảnh vùng khoanh tới màn "Lens" của app Google. Gemini: gửi tới màn nhận ảnh của app Gemini; không có thì tới màn nhận ảnh mang tên Gemini trong app Google (Gemini thường nằm ở đó); không nơi nào nhận ảnh mà app Gemini có trên máy thì **chép ảnh vào bộ nhớ tạm rồi mở Gemini**, báo "giữ ô nhập rồi chọn Dán". Không có app nào nhận thì nút đó mờ kèm lý do, vẫn còn "Chia sẻ…" (bảng chia sẻ của hệ thống). Không khoanh mà bấm thì gửi cả màn hình. Bấm nút thì app chuẩn bị ảnh ở nền, câu nhắc đổi thành "Đang chuẩn bị ảnh…"; trong lúc đó bấm thêm nút hay vẽ nét mới đều bị bỏ qua (gửi đúng một lần, ảnh đang gửi không bị xoá). Màn khoanh đóng trước khi ảnh xong thì không mở app nào.
- BR-4: **Ảnh tạm:** ảnh chụp và vùng cắt chỉ lưu trong bộ nhớ tạm riêng của app, chia sẻ qua đường dẫn cấp quyền đọc tạm (không cần quyền bộ nhớ); lần chụp sau xoá ảnh cũ. Không gửi ảnh đi đâu ngoài app người dùng chọn.
- BR-5: **Không chụp được** màn hình có bảo vệ (ngân hàng, video có bản quyền: ảnh ra đen) hay máy dừng chụp giữa chừng: báo lỗi ngắn, không mở màn khoanh. Không đủ bộ nhớ để ghi ảnh gửi đi thì báo "Không đủ bộ nhớ để gửi ảnh. Thử khoanh vùng nhỏ hơn.", màn khoanh vẫn mở, không đóng app. Android từ chối chụp (sau khi đã bấm Bắt đầu) thì báo kèm **lý do thật** (tên lỗi và câu của Android) và **không đóng app**; lỗi làm app bị đóng thì có ở thẻ "Lỗi gần nhất" (APP-UC02).

## Scenario
```gherkin
Scenario: CTS-UC01-SC1 Khoanh tìm bằng Lens
  Given app Google đã cài
  When tôi kích hoạt Khoanh tìm và bấm Bắt đầu trên hộp thoại của Android
  Then ảnh màn hình hiện toàn màn hình
  When tôi khoanh quanh một đôi giày và bấm Google Lens
  Then app Google mở với ảnh vùng đôi giày

Scenario: CTS-UC01-SC2 Khung bao nét khoanh
  Given ảnh 1080x2400
  When nét khoanh đi qua các điểm (100,200), (300,250), (250,400)
  Then vùng cắt là (84,184)–(316,416)
  When nét khoanh sát mép trái trên (5,5)–(60,60)
  Then vùng cắt bắt đầu từ (0,0)

Scenario: CTS-UC01-SC3 Nét quá nhỏ
  When nét khoanh chỉ là một chấm
  Then app báo "Khoanh rộng hơn" và coi như chưa khoanh
  When tôi bấm Google Lens
  Then app Google mở với cả ảnh màn hình

Scenario: CTS-UC01-SC4 Chưa có app Gemini
  Given máy không cài Gemini
  Then nút Gemini mờ kèm "Chưa cài Gemini", Chia sẻ… vẫn dùng được

Scenario: CTS-UC01-SC5 Gemini nằm trong app Google
  Given app Gemini không nhận ảnh, app Google có màn nhận ảnh tên "Gemini"
  When tôi khoanh rồi bấm Gemini
  Then ảnh được gửi tới màn Gemini của app Google

Scenario: CTS-UC01-SC6 Gemini không nhận ảnh chia sẻ
  Given app Gemini có trên máy nhưng không app nào nhận ảnh cho Gemini
  When tôi khoanh rồi bấm Gemini
  Then ảnh được chép vào bộ nhớ tạm, app Gemini mở và app báo "giữ ô nhập rồi chọn Dán"

Scenario: CTS-UC01-SC7 Không khoanh, bấm gửi liền hai lần
  Given màn khoanh đang mở, chưa khoanh
  When tôi bấm Google Lens hai lần liền
  Then câu nhắc là "Đang chuẩn bị ảnh…" cho tới khi ảnh xong
  And app Google mở đúng một lần với cả ảnh màn hình
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 chụp một khung hình | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ConsentActivity.kt:36`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:37`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:88`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:118`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:155`; màn khoanh ẩn thanh hệ thống sau khi dựng cửa sổ `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:68` | (thử trên máy thật, SC1) |
| BR-2 khoanh, khung bao | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CropMath.kt:27`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CropMath.kt:38`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:313`; câu nhắc `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:218` | `CropMathTest.kt` (SC2, SC3 phần khung) |
| BR-3 gửi Lens, Gemini, Chia sẻ | chọn nơi nhận `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareRoute.kt:27`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareRoute.kt:35`; tìm màn nhận ảnh trên máy `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:28`; nút theo nơi nhận `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:111`; gửi `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:138`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:78`; chép rồi mở app `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:120`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:49`; ghi ảnh trên luồng nền, gửi một lần `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:154`, khoá nét khoanh `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:295`; `plugins/circlesearch/src/main/AndroidManifest.xml:16` | `ShareRouteTest.kt` (SC4, SC5, SC6); thử trên máy thật (SC1, SC3 phần gửi, SC7) |
| BR-4 ảnh tạm | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:62`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:73`, `plugins/circlesearch/src/main/AndroidManifest.xml:93` | — |
| BR-5 không chụp được | khởi động dịch vụ chụp không hứa chạy nổi, bị từ chối thì dừng êm và báo lý do `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:221`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:37`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:172`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ConsentActivity.kt:23`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ConsentActivity.kt:91`; thiếu bộ nhớ khi ghi ảnh gửi đi `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:168`; ảnh đen, máy dừng chụp `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:163`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:175`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CropMath.kt:44` | `CropMathTest.kt` (ảnh đen) |

## Câu hỏi mở
- [x] Bản 0.2.22–0.2.24 trên Find X5 Pro: bấm Bắt đầu thì app bị đóng. Thẻ Lỗi gần nhất (APP-UC02) chỉ ra màn khoanh gọi `window.insetsController` trước `setContentView` (ColorOS ném NullPointerException); đã sửa ở 0.2.25. Dịch vụ chụp cũng chuyển sang `startService` để Android từ chối chạy nổi không kéo cả app (ARCHITECTURE-SEARCH bẫy 2, 6). Từ 0.2.25 khoanh tìm chạy được trên máy.
- [x] Lens chạy được trên Find X5 Pro (0.2.25). Gemini ở 0.2.30 bị mờ vì chỉ tìm app Gemini; từ bản sau tìm cả app Google, không có thì chép ảnh rồi mở Gemini (SC5, SC6). Chờ thử lại trên máy.
- [ ] Bản 0.2.45 trở về trước thỉnh thoảng văng khi không khoanh mà bấm gửi (2026-12-11). Chưa có log; nghi nén PNG cả màn hình trên luồng giao diện làm app không phản hồi, bấm thêm thì lần ghi sau xoá ảnh vừa gửi. Đã chuyển ghi ảnh sang luồng nền và chặn gửi hai lần; chờ thử trên máy, còn văng thì lấy thẻ Lỗi gần nhất (APP-UC02).
- [ ] Hộp thoại chụp của ColorOS có lựa chọn "Một ứng dụng" không; ép toàn màn hình chỉ có từ Android 14.

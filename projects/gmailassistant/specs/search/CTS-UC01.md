# CTS-UC01 — Khoanh vùng trên ảnh màn hình rồi tìm bằng Google Lens hoặc Gemini

> Trạng thái: implemented (CI xanh, chưa thử trên máy) · Việc: 2026-12-09-circle-to-search, 2026-12-09-khoanh-tim-vung-tuy-chinh (sửa crash sau Bắt đầu) · Cập nhật: 2026-12-09 · Kiểm ở commit `18ee9cc` (repo PersonalExtension, nhánh `main`, 2026-12-09)

## Mục tiêu
Máy đích (Find X8, ColorOS 15 bản Trung Quốc) không có Circle to Search của Google; tính năng khoanh tìm của OPPO/小布 dùng dịch vụ Trung Quốc. Tiện ích **Khoanh tìm** cho phép: kích hoạt → ảnh màn hình hiện lên → khoanh vùng cần tìm → gửi vùng đó sang Google Lens hoặc Gemini (user chốt 2026-12-09).

## Phạm vi
- Kích hoạt từ vùng kích hoạt (CTS-UC02), ô Cài đặt nhanh "Khoanh tìm", hoặc nút "Thử ngay" trong tiện ích.
- Chụp bằng MediaProjection, mỗi lần một phiên (phương án A, user chốt 2026-12-09): Android 14+ bắt người dùng bấm đồng ý mỗi lần.
- Ngoài phạm vi bước này: phương án B (giữ phiên chụp dài), C (trợ lý số mặc định), nhận dạng chữ trên máy, lịch sử tìm.

## Quy tắc nghiệp vụ
- BR-1: **Chụp:** hộp thoại đồng ý của Android (chọn toàn màn hình nếu máy hỏi). Đồng ý xong app lấy **một** khung hình đúng kích thước điểm ảnh của màn hình rồi dừng chụp ngay; biểu tượng chia sẻ màn hình chỉ hiện trong lúc đó. Vùng kích hoạt được ẩn trước khi chụp để không lọt vào ảnh. Từ chối thì không làm gì thêm.
- BR-2: **Khoanh:** ảnh hiện toàn màn hình, khớp 1:1 với màn hình vừa chụp. Vẽ một nét tự do quanh vùng cần tìm; nhấc tay thì lấy khung chữ nhật bao nét vẽ, nới thêm lề 16 điểm ảnh, giới hạn trong ảnh. Nét quá nhỏ (khung dưới 48 điểm ảnh một chiều) thì báo "Khoanh rộng hơn". Khoanh lại thì xoá nét cũ.
- BR-3: **Tìm:** sau khi khoanh, thanh dưới có **Google Lens**, **Gemini**, **Chia sẻ…**, **Khoanh lại**. Lens: gửi ảnh vùng khoanh cho app Google; Gemini: gửi cho app Gemini. App không có trên máy hoặc không nhận ảnh thì nút đó mờ kèm lý do, vẫn còn "Chia sẻ…" (bảng chia sẻ của hệ thống). Không khoanh mà bấm thì gửi cả màn hình.
- BR-4: **Ảnh tạm:** ảnh chụp và vùng cắt chỉ lưu trong bộ nhớ tạm riêng của app, chia sẻ qua đường dẫn cấp quyền đọc tạm (không cần quyền bộ nhớ); lần chụp sau xoá ảnh cũ. Không gửi ảnh đi đâu ngoài app người dùng chọn.
- BR-5: **Không chụp được** màn hình có bảo vệ (ngân hàng, video có bản quyền: ảnh ra đen) hay máy dừng chụp giữa chừng: báo lỗi ngắn, không mở màn khoanh. Android từ chối chụp (sau khi đã bấm Bắt đầu) thì báo kèm **lý do thật** (tên lỗi và câu của Android) và **không đóng app**; lỗi làm app bị đóng thì có ở thẻ "Lỗi gần nhất" (APP-UC02).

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
  Then app báo "Khoanh rộng hơn", không gửi

Scenario: CTS-UC01-SC4 Chưa có app Gemini
  Given máy không cài Gemini
  Then nút Gemini mờ kèm "Chưa cài Gemini", Chia sẻ… vẫn dùng được
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 chụp một khung hình | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ConsentActivity.kt:36`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:37`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:92`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:122`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:155` | (thử trên máy thật, SC1) |
| BR-2 khoanh, khung bao | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CropMath.kt:27`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CropMath.kt:38`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:235` | `CropMathTest.kt` (SC2, SC3) |
| BR-3 gửi Lens, Gemini, Chia sẻ | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:107`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/SelectActivity.kt:123`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:25`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:56`, `plugins/circlesearch/src/main/AndroidManifest.xml:16` | (thử trên máy thật, SC1, SC4) |
| BR-4 ảnh tạm | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:40`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ShareTargets.kt:51`, `plugins/circlesearch/src/main/AndroidManifest.xml:93` | — |
| BR-5 không chụp được | bị từ chối thì dừng êm, báo lý do `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:37`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:176`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ConsentActivity.kt:22`, `plugins/circlesearch/src/main/AndroidManifest.xml:70`; `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:167`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureService.kt:179`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CropMath.kt:44` | `CropMathTest.kt` (ảnh đen) |

## Câu hỏi mở
- [ ] Bản 0.2.22 trên Find X5 Pro: bấm Bắt đầu thì app bị đóng ("tiếp tục dừng"). Nghi Android từ chối chạy nổi loại mediaProjection rồi dịch vụ dừng trước khi chạy nổi (chưa xác nhận). Chờ câu báo lý do hoặc thẻ Lỗi gần nhất từ máy để sửa nguyên nhân gốc.
- [ ] Lens và Gemini trên máy có nhận ảnh qua chia sẻ trực tiếp không (notes §4 mục 1, 4b): thử trên Find X5 Pro.
- [ ] Hộp thoại chụp của ColorOS có lựa chọn "Một ứng dụng" không; ép toàn màn hình chỉ có từ Android 14.

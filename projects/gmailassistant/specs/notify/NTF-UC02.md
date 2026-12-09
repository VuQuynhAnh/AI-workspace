# NTF-UC02 — Xem trạng thái theo dõi trong app và trên tiện ích màn hình chính

> Trạng thái: implemented (chưa build ở CI, chưa thử trên máy) · Việc: 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-giao-dien-lich-thu-chat · Cập nhật: 2026-12-09

## Mục tiêu
Chủ máy liếc nhanh biết app còn đang theo dõi không, đang trong hay ngoài giờ thông báo, lần kiểm gần nhất lúc nào và có ổn không, mà không phải đọc bảng số đo.

## Phạm vi
- Vai trò: chủ máy.
- Màn hình app chia 3 tab: Tổng quan, Tài khoản (gồm mọi cài đặt), Hướng dẫn. Giao diện theo Material You (màu lấy từ hình nền, Android 12+).
- Tiện ích (widget) trên màn hình chính Android.
- Ngoài phạm vi: hiện nội dung thư trong app hay tiện ích (NTF-UC01/BR-6); hiện package, SHA-1 hay thông tin kỹ thuật trong app (chỉ ở README).

## Quy tắc nghiệp vụ
- BR-1: Tab Tổng quan hiện:
  - đang theo dõi hay đã tắt, và trạng thái giờ thông báo bằng lời ("Trong giờ thông báo, tới 12:00" / "Ngoài giờ thông báo, kiểm lại lúc 07:00 ngày mai");
  - lần kiểm gần nhất: thời điểm, kết quả từng tài khoản bằng lời, số thư mới và số đã báo; lần kiểm kế tiếp;
  - trạng thái mỗi tài khoản (Gmail, Chat) là **Đã kết nối** hoặc **Chưa kết nối**, lỗi thì kèm lý do sau dấu "·"; chưa kiểm lần nào là Chưa kết nối (2026-12-09);
  - nút Kiểm ngay và khối phiên bản (APP-UC01).
  Không hiện bảng số đo.
- BR-2: Thiếu quyền hệ thống cần cho việc báo thư (thông báo, báo thức chính xác), có tài khoản cần cấp lại quyền, hoặc chưa đặt giờ thông báo nào: tab Tổng quan hiện cảnh báo kèm đường tới chỗ xử lý.
- BR-3: Thêm tài khoản thất bại thì hiện lý do và cách xử lý (cấu hình Google Cloud, đã huỷ, không có mạng…), không chỉ báo "chưa cấp quyền".
- BR-4: Tiện ích màn hình chính hiện:
  - trạng thái: Đang theo dõi / Đã tắt / Có tài khoản lỗi;
  - giờ lần kiểm gần nhất và số thư đã báo;
  - giờ kiểm kế tiếp.
  Bấm nút làm mới thì kiểm ngay; bấm chỗ khác thì mở app.
- BR-5: Tiện ích tự cập nhật sau mỗi lần kiểm, khi bật/tắt theo dõi và khi đổi giờ thông báo. Nó không tự đánh thức máy để cập nhật.
- BR-6: Nhật ký đo vẫn ghi mỗi lần kiểm (số đếm, thời điểm, mã lỗi, nguồn kích hoạt) để phân tích khả năng chạy nền, nhưng không có tab riêng: chỉ có nút Xuất CSV và Xoá ở tab Tài khoản. Lần do người dùng bấm (trong app hay trên tiện ích) được ghi nguồn kích hoạt để loại khỏi phân tích chu kỳ. Nhật ký tự xoá bản ghi quá 7 ngày, dọn tối đa một lần mỗi ngày.
- BR-7: Có nút gửi thông báo thử, để kiểm cách hiển thị và quyền thông báo mà không cần thư thật.
- BR-8: Tab Hướng dẫn chỉ có các bước quan trọng, theo thứ tự:
  - Google Cloud: các nút mở thẳng trang bật Gmail API, tạo màn đồng ý, thêm Test users, tạo client Android (giá trị package/SHA-1 xem README);
  - thêm tài khoản; cấp quyền (thông báo, báo thức chính xác, bỏ tối ưu pin) gộp một bước;
  - giữ app chạy nền trên ColorOS; thông báo nổi + gửi thử;
  - bật theo dõi;
  - tuỳ chọn: tiện ích màn hình chính.

  Bước app kiểm được thì tự hiện ✓. Lần đầu mở app (chưa có tài khoản) vào thẳng tab này.

## Scenario
```gherkin
Scenario: NTF-UC02-SC1 Tổng quan hiện trạng thái giờ thông báo và lần kiểm gần nhất
  Given giờ thông báo 07:00–12:00, bây giờ là 10:02
  And lần kiểm lúc 10:02 có tài khoản 1 ổn với 1 thư đã báo và tài khoản 2 cần cấp lại quyền
  When mở tab Tổng quan
  Then thấy "Trong giờ thông báo, tới 12:00", "10:02", tài khoản 1 "Đã kết nối · 1 thư đã báo", tài khoản 2 "Chưa kết nối · Cần cấp lại quyền"
  And không thấy bảng số đo

Scenario: NTF-UC02-SC2 Thêm tài khoản lỗi cấu hình Google Cloud
  Given OAuth client Android trong Google Cloud sai SHA-1
  When thêm một tài khoản
  Then app báo lỗi mã 10 và gợi ý kiểm package và SHA-1 trong Google Cloud

Scenario: NTF-UC02-SC3 Tiện ích sau một lần kiểm
  Given tiện ích đã đặt trên màn hình chính và đang theo dõi
  When lần kiểm lúc 10:04 xong
  Then tiện ích hiện "Đang theo dõi" và giờ 10:04

Scenario: NTF-UC02-SC4 Nhật ký chỉ giữ 7 ngày
  Given nhật ký có dòng ghi 8 ngày trước và dòng ghi hôm qua
  When app dọn nhật ký
  Then chỉ còn dòng tiêu đề và dòng hôm qua
```

## Cài đặt
Chưa build được ở máy dev: test và build chạy ở CI khi push.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 tổng quan | lưu tóm tắt `app/src/main/java/app/gmailassistant/CheckRunner.kt:121`, `app/src/main/java/app/gmailassistant/RunSummary.kt:25`; lời `app/src/main/java/app/gmailassistant/RunSummary.kt:167`; trạng thái giờ `app/src/main/java/app/gmailassistant/NotifySchedule.kt:79`; tab `app/src/main/java/app/gmailassistant/ui/OverviewTab.kt:35` | `RunSummaryTest.kt`, `NotifyScheduleTest.kt` (SC1) |
| BR-2 cảnh báo cần xử lý | `app/src/main/java/app/gmailassistant/ui/OverviewTab.kt:55` | — |
| BR-3 lý do thêm tài khoản lỗi | `app/src/main/java/app/gmailassistant/AuthError.kt:21`, `app/src/main/java/app/gmailassistant/MainActivity.kt:236` | `AuthErrorTest.kt` (SC2) |
| BR-4 tiện ích | `app/src/main/java/app/gmailassistant/StatusWidget.kt:40`, `app/src/main/java/app/gmailassistant/RunSummary.kt:199`, `app/src/main/java/app/gmailassistant/RunSummary.kt:207`; nút kiểm `app/src/main/java/app/gmailassistant/CheckReceiver.kt:28` | `RunSummaryTest.kt` (SC3) |
| BR-5 cập nhật tiện ích, không tự đánh thức | `app/src/main/java/app/gmailassistant/CheckRunner.kt:150`, `app/src/main/res/xml/widget_status_info.xml:14` | — |
| BR-6 nhật ký đo, giữ 7 ngày | ghi nguồn kích hoạt `app/src/main/java/app/gmailassistant/CheckRunner.kt:130`; dọn `app/src/main/java/app/gmailassistant/RunLog.kt:65`, `app/src/main/java/app/gmailassistant/RunLog.kt:77`; nút ở `app/src/main/java/app/gmailassistant/ui/AccountsTab.kt:38` | `RunLogTest.kt` (SC4) |
| BR-7 thông báo thử | `app/src/main/java/app/gmailassistant/Notifier.kt:134` | — |
| BR-8 hướng dẫn | `app/src/main/java/app/gmailassistant/ui/GuideTab.kt:34`, mở tab đầu `app/src/main/java/app/gmailassistant/ui/AppScreen.kt:36` | — |

## Câu hỏi mở
- [x] "Theo dõi nhiều email cùng lúc": user xác nhận là hệ quả của lỗi cấp quyền (thêm email nào cũng lỗi), code đã kiểm mọi tài khoản mỗi lần.
- [ ] Launcher ColorOS có cho đặt tiện ích bằng nút trong app (`requestPinAppWidget`) không.

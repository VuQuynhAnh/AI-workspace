# NTF-UC02 — Xem trạng thái theo dõi trong app và trên tiện ích màn hình chính

> Trạng thái: implemented (chưa build ở CI, chưa thử trên máy) · Việc: 2026-12-09-giao-dien-va-cap-quyen · Cập nhật: 2026-12-09

## Mục tiêu
Chủ máy liếc nhanh biết app còn đang theo dõi không, lần kiểm gần nhất lúc nào và có ổn không, mà không phải đọc bảng số đo. Số đo chi tiết của PoC vẫn còn nhưng nằm riêng ở nhật ký.

## Phạm vi
- Vai trò: chủ máy.
- Màn hình app chia 5 tab: Tổng quan, Tài khoản, Thiết lập, Nhật ký, Hướng dẫn.
- Tiện ích (widget) trên màn hình chính Android.
- Ngoài phạm vi: hiện nội dung thư trong app hay tiện ích (NTF-UC01/BR-6).

## Quy tắc nghiệp vụ
- BR-1: Tab Tổng quan chỉ hiện lần kiểm gần nhất:
  - thời điểm;
  - kết quả từng tài khoản bằng lời;
  - số thư mới và số đã báo;
  - lần kiểm kế tiếp.
  Số đo khác (số lần kiểm, khoảng cách theo nhóm, process chết, dữ liệu) chỉ ở tab Nhật ký.
- BR-2: Thiếu quyền hệ thống cần cho việc báo thư (thông báo, báo thức chính xác) hoặc có tài khoản cần cấp lại quyền: tab Tổng quan hiện cảnh báo kèm đường tới chỗ xử lý.
- BR-3: Thêm tài khoản thất bại thì hiện lý do và cách xử lý (cấu hình Google Cloud, đã huỷ, không có mạng…), không chỉ báo "chưa cấp quyền".
- BR-4: Tiện ích màn hình chính hiện:
  - trạng thái: Đang theo dõi / Đã tắt / Có tài khoản lỗi;
  - giờ lần kiểm gần nhất và số thư đã báo;
  - giờ kiểm kế tiếp.
  Bấm nút làm mới thì kiểm ngay; bấm chỗ khác thì mở app.
- BR-5: Tiện ích tự cập nhật sau mỗi lần kiểm và khi bật/tắt theo dõi. Nó không tự đánh thức máy để cập nhật.
- BR-6: Lần kiểm do người dùng bấm (trong app hay trên tiện ích) không tính vào số đo chu kỳ thực tế.
- BR-7: Có nút gửi thông báo thử, để kiểm cách hiển thị và quyền thông báo mà không cần thư thật.
- BR-8: Tab Hướng dẫn liệt kê các bước thiết lập đơn giản nhất, theo thứ tự:
  - Google Cloud: hiện sẵn package và SHA-1 của app để chép;
  - thêm tài khoản; quyền thông báo, báo thức chính xác, bỏ tối ưu pin;
  - cài đặt chạy nền của ColorOS; khoá app ở đa nhiệm; thông báo nổi + gửi thử;
  - bật theo dõi;
  - tuỳ chọn: tiện ích, token cập nhật.

  Bước app kiểm được thì tự hiện ✓; bước không kiểm được thì ghi rõ và có nút mở đúng trang. Lần đầu mở app (chưa có tài khoản) vào thẳng tab này.

## Scenario
```gherkin
Scenario: NTF-UC02-SC1 Tổng quan chỉ hiện lần kiểm gần nhất
  Given lần kiểm lúc 10:02 có tài khoản 1 ổn với 1 thư đã báo và tài khoản 2 cần cấp lại quyền
  When mở tab Tổng quan
  Then thấy "10:02", tài khoản 1 "Ổn · 1 thư đã báo", tài khoản 2 "Cần cấp lại quyền"
  And không thấy bảng khoảng cách giữa các lần kiểm

Scenario: NTF-UC02-SC2 Thêm tài khoản lỗi cấu hình Google Cloud
  Given OAuth client Android trong Google Cloud sai SHA-1
  When thêm một tài khoản
  Then app báo lỗi mã 10 và gợi ý kiểm package và SHA-1 trong Google Cloud

Scenario: NTF-UC02-SC3 Tiện ích sau một lần kiểm
  Given tiện ích đã đặt trên màn hình chính và đang theo dõi
  When lần kiểm lúc 10:04 xong
  Then tiện ích hiện "Đang theo dõi" và giờ 10:04

Scenario: NTF-UC02-SC4 Kiểm từ tiện ích không vào số đo
  Given đang theo dõi
  When bấm nút làm mới trên tiện ích
  Then một lần kiểm chạy và không được tính vào khoảng cách giữa các lần kiểm
```

## Cài đặt
Chưa build được ở máy dev: test và build chạy ở CI khi push.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 tổng quan chỉ lần kiểm gần nhất | lưu tóm tắt `app/src/main/java/app/gmailassistant/CheckRunner.kt:87`, `app/src/main/java/app/gmailassistant/RunSummary.kt:15`; lời `app/src/main/java/app/gmailassistant/RunSummary.kt:68`; tab `app/src/main/java/app/gmailassistant/ui/OverviewTab.kt:31`; số đo ở `app/src/main/java/app/gmailassistant/ui/LogTab.kt:25` | `RunSummaryTest.kt` (SC1) |
| BR-2 cảnh báo cần xử lý | `app/src/main/java/app/gmailassistant/ui/OverviewTab.kt:31` | — |
| BR-3 lý do thêm tài khoản lỗi | `app/src/main/java/app/gmailassistant/AuthError.kt:14`, `app/src/main/java/app/gmailassistant/MainActivity.kt:209` | `AuthErrorTest.kt` (SC2) |
| BR-4 tiện ích | `app/src/main/java/app/gmailassistant/StatusWidget.kt:40`, `app/src/main/java/app/gmailassistant/RunSummary.kt:93`, `app/src/main/java/app/gmailassistant/RunSummary.kt:101`; nút kiểm `app/src/main/java/app/gmailassistant/CheckReceiver.kt:28` | `RunSummaryTest.kt` (SC3) |
| BR-5 cập nhật tiện ích, không tự đánh thức | `app/src/main/java/app/gmailassistant/CheckRunner.kt:116`, `app/src/main/res/xml/widget_status_info.xml:14` | — |
| BR-6 bấm tay không vào số đo | `app/src/main/java/app/gmailassistant/RunLog.kt:72` | `RunLogTest.kt` (SC4) |
| BR-7 thông báo thử | `app/src/main/java/app/gmailassistant/Notifier.kt:74` | — |
| BR-8 hướng dẫn | `app/src/main/java/app/gmailassistant/ui/GuideTab.kt:38`, SHA-1 `app/src/main/java/app/gmailassistant/SigningInfo.kt:14`, mở tab đầu `app/src/main/java/app/gmailassistant/ui/AppScreen.kt:36` | `SigningInfoTest.kt` |

## Câu hỏi mở
- [x] "Theo dõi nhiều email cùng lúc": user xác nhận là hệ quả của lỗi cấp quyền (thêm email nào cũng lỗi), code đã kiểm mọi tài khoản mỗi lần.
- [ ] Launcher ColorOS có cho đặt tiện ích bằng nút trong app (`requestPinAppWidget`) không.

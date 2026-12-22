# PLG-UC01 — Màn Tiện ích: mở và bật/tắt từng tiện ích

> Trạng thái: implemented (CI xanh, chưa thử trên máy) · Việc: 2026-12-09-pex-sieu-app, 2026-12-21-chang-doi-pin (tiện ích thứ năm), 2026-12-22-gop-chi-duong-tim-khi-go (Chỉ đường gộp vào Chặng đổi pin, còn bốn tiện ích) · Cập nhật: 2026-12-22 · Kiểm ở commit `02783d4` (nhánh `main`, 2026-12-22)

## Mục tiêu
Một app Personal Extension (PEX) gom các tiện ích cá nhân (Gmail Assistant, Lịch âm, Khoanh tìm, Chặng đổi pin kèm Chỉ đường lên đồng hồ, sau này thêm nữa) vào một APK, một icon. Chủ máy mở tiện ích từ một màn chung và tắt hẳn tiện ích không dùng mà không phải gỡ app (user chốt 2026-12-09).

## Phạm vi
- Màn chính của app chủ, hai tab ở thanh dưới: **Tiện ích** (danh sách tiện ích) và **Cài đặt** (phiên bản, cập nhật app: APP-UC01; giới thiệu).
- Mỗi tiện ích là một module riêng, cài sẵn trong APK. Ngoài phạm vi: tải tiện ích từ ngoài, sắp xếp lại, cấp quyền riêng cho từng tiện ích.

## Quy tắc nghiệp vụ
- BR-1: **Thẻ tiện ích:** mỗi tiện ích một thẻ gồm biểu tượng, tên, mô tả một dòng và công tắc bật/tắt. Bấm thẻ thì mở màn của tiện ích; tiện ích đang tắt thì báo "Bật … để mở", không mở.
- BR-2: **Mới cài thì mọi tiện ích đều bật.** Trạng thái bật/tắt nhớ trên máy, giữ qua cập nhật app.
- BR-3: **Tắt phải hỏi lại** (bật thì làm ngay): hộp thoại nói tiện ích sẽ ngừng mọi việc chạy nền và widget của nó bị gỡ khỏi màn hình chính; cài đặt và dữ liệu vẫn giữ, bật lại là dùng tiếp.
- BR-4: **Tắt là tắt hẳn:** tiện ích dừng việc nền của nó trước (Gmail: huỷ lịch kiểm, dừng dịch vụ ban ngày, huỷ watchdog; Khoanh tìm: gỡ vùng kích hoạt, xoá ảnh tạm; Chặng đổi pin: ngắt đọc thông báo của phần Chỉ đường, gỡ chỉ dẫn đang hiện), rồi app chủ tắt các thành phần của tiện ích trong hệ thống (receiver, widget, dịch vụ), nên widget biến khỏi màn hình chính và không còn báo thức nào đánh thức tiện ích. Lựa chọn bên trong tiện ích giữ nguyên (vd Gmail vẫn nhớ "Theo dõi" đang bật).
- BR-5: **Bật lại:** app chủ bật lại các thành phần như khai trong manifest, rồi tiện ích tự chạy lại việc của mình (Gmail: hẹn lại lịch kiểm nếu "Theo dõi" đang bật; Lịch âm: hẹn vẽ lại widget lúc 0 giờ; Khoanh tìm: hiện lại vùng kích hoạt nếu đang bật; Chặng đổi pin: đọc lại thông báo Maps nếu công tắc chuyển chỉ dẫn đang bật). Widget đã bị gỡ thì phải thêm lại.
- BR-6: **Khởi động lại process** (máy khởi động lại, Android đóng app): chỉ tiện ích đang bật được khởi động lại.

## Scenario
```gherkin
Scenario: PLG-UC01-SC1 Mở tiện ích
  Given mới cài Personal Extension
  When tôi mở app
  Then tab Tiện ích có thẻ Gmail Assistant, Lịch âm, Khoanh tìm và Chặng đổi pin, cả bốn đang bật
  When tôi bấm thẻ Lịch âm
  Then màn lịch mở ở hôm nay

Scenario: PLG-UC01-SC2 Tắt tiện ích
  Given Lịch âm đang bật và có widget lịch tháng trên màn hình chính
  When tôi gạt tắt Lịch âm
  Then app hỏi lại
  When tôi đồng ý
  Then widget lịch tháng biến khỏi màn hình chính, thẻ Lịch âm ghi "Đã tắt", bấm thẻ thì báo "Bật Lịch âm để mở"

Scenario: PLG-UC01-SC3 Tắt rồi bật Gmail Assistant
  Given Gmail Assistant đang theo dõi
  When tôi tắt rồi bật lại Gmail Assistant
  Then lúc tắt không còn thông báo thư mới; bật lại thì app tự kiểm lại theo lịch, không phải bấm Bật theo dõi
```

## Cài đặt
Kiểm trên máy thật: chưa (CI chỉ build và chạy unit test).

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 thẻ, mở | `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:91`, `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:128`, `app/src/main/java/com/personalextension/app/MainActivity.kt:97`; hợp đồng tiện ích `core/api/src/main/java/com/personalextension/core/Plugin.kt:32` | (thử trên máy thật, SC1) |
| BR-2 mặc định bật, nhớ | `core/api/src/main/java/com/personalextension/core/PluginSwitch.kt:12` | — |
| BR-3 hỏi khi tắt | `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:101` | (thử trên máy thật, SC2) |
| BR-4 tắt hẳn | `app/src/main/java/com/personalextension/app/PluginRegistry.kt:23`, `app/src/main/java/com/personalextension/app/PluginRegistry.kt:35`; Gmail `plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:56`; thành phần Lịch âm `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarPlugin.kt:17` | (thử trên máy thật, SC2, SC3) |
| BR-5 bật lại | `plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:44`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarPlugin.kt:22` | (thử trên máy thật, SC3) |
| BR-6 khởi động process | `app/src/main/java/com/personalextension/app/PexApp.kt:7`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:27` | — |

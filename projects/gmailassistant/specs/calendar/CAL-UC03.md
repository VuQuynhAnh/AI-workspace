# CAL-UC03 — Ô ngày 1x1 trên màn hình chính

> Trạng thái: implemented (CI xanh, chưa thử trên máy) · Việc: 2026-12-09-pex-sieu-app, 2026-12-09-khoanh-tim-vung-tuy-chinh (chỉnh cỡ ô) · Cập nhật: 2026-12-09 · Kiểm ở commit `18ee9cc` (repo PersonalExtension, nhánh `main`, 2026-12-09)

## Mục tiêu
Nhìn màn hình chính là biết hôm nay thứ mấy, ngày dương và ngày âm, chạm một cái là mở lịch. Thay cho icon "Lịch âm" đổi theo ngày của app cũ: trong Personal Extension, launcher ColorOS không đưa được icon của tiện ích ra màn hình chính (user báo và chốt 2026-12-09).

## Phạm vi
- Widget 1x1 của tiện ích Lịch âm, tên "Lịch âm hôm nay" trong danh sách widget. Không kéo giãn được.
- Ngoài phạm vi: xem ngày khác trên ô ngày, chuyển tháng (dùng widget lịch tháng CAL-UC01/BR-6).

## Quy tắc nghiệp vụ
- BR-1: **Cỡ bằng icon app** (user chốt 2026-12-09: ô kín cả ô lưới trông to hơn icon): tờ lịch 56dp (chỉnh được, BR-6) bo góc như icon, giữa ô lưới, bên dưới có nhãn "Lịch âm" chữ trắng có bóng như tên icon, để thẳng hàng với icon bên cạnh; phần còn lại trong suốt. **Dạng tờ lịch:** gáy đỏ ghi thứ (chữ hoa, "THỨ BA", "CHỦ NHẬT"), giữa là số ngày dương to, dưới là ngày âm kèm tháng ("9/10 ÂL", tháng nhuận "9/6n ÂL").
- BR-2: **Màu:** Chủ nhật hoặc ngày nghỉ lễ (CAL-UC01/BR-3) thì số ngày dương đỏ; mùng 1 và rằm thì ngày âm đỏ (cùng ý với bộ màu CAL-UC01/BR-2). Nền và chữ theo giao diện sáng/tối đã chọn (CAL-UC02).
- BR-3: **Sang ngày mới tự đổi:** dùng chung báo thức 0 giờ với widget lịch tháng; đổi giờ, đổi múi giờ, mở màn lịch cũng vẽ lại. Báo thức chỉ huỷ khi không còn widget lịch tháng lẫn ô ngày nào.
- BR-4: **Chạm ô ngày** mở màn lịch ở hôm nay (CAL-UC01/BR-7).
- BR-5: **Thêm ô ngày:** tab Cài đặt của màn lịch → "Thêm ô ngày 1x1", hoặc thêm bằng tay từ danh sách widget. Tắt tiện ích Lịch âm thì ô ngày bị gỡ như mọi widget của tiện ích (PLG-UC01/BR-4).
- BR-6: **Chỉnh cỡ ô** (user yêu cầu sau khi thử bản 0.2.22: icon ColorOS đổi cỡ theo cài đặt lưới): tab Cài đặt của màn lịch có thanh "Cỡ ô ngày" 40–72dp (mặc định 56), kéo là mọi ô ngày đổi ngay. Chữ thứ và ngày âm co giãn theo tỉ lệ (ở 56dp là 15dp và 12dp). Chỉ có trên Android 12+ (Android 8–11 không đổi được cỡ phần tử widget, giữ 56dp, không hiện thanh).

## Scenario
```gherkin
Scenario: CAL-UC03-SC1 Ô ngày ngày thường
  Given hôm nay 17/11/2026
  Then ô ngày ghi "THỨ BA", "17", "9/10 ÂL", không chữ nào đỏ

Scenario: CAL-UC03-SC2 Ngày tô đỏ
  Then 22/11/2026 (Chủ nhật) và 02/09/2026 (nghỉ Quốc khánh) có số ngày dương đỏ
  And 09/11/2026 ghi "1/10 ÂL" đỏ, 23/11/2026 (rằm) ngày âm đỏ nhưng số ngày dương không đỏ

Scenario: CAL-UC03-SC3 Sang ngày và chạm
  Given ô ngày đang ở màn hình chính
  When qua 0 giờ
  Then ô ngày đổi sang ngày mới (Android có thể trễ vài phút)
  When tôi chạm ô ngày
  Then màn lịch mở ở hôm nay

Scenario: CAL-UC03-SC4 Chỉnh cỡ ô
  When tôi kéo Cỡ ô ngày tới 40dp
  Then tờ lịch 40dp, chữ thứ 11dp, ngày âm 9dp
  When tôi kéo tới 72dp
  Then tờ lịch 72dp, chữ thứ 19dp, ngày âm 15dp
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1, BR-2 chữ và màu | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayText.kt:52`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:63`, `plugins/lunarcalendar/src/main/res/layout/lunar_day_widget.xml:4` | `DayTextTest.kt` (SC1, SC2) |
| BR-3 sang ngày | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:61`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:204`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:86` | (thử trên máy thật, SC3) |
| BR-4 chạm mở lịch | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:88` | (thử trên máy thật, SC3) |
| BR-6 chỉnh cỡ ô | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayText.kt:73`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:42`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:45`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:78`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:666`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:673` | `DayTextTest.kt` (SC4, kẹp khoảng); đổi cỡ thật thử trên máy |
| BR-5 thêm, gỡ | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:698`, `plugins/lunarcalendar/src/main/AndroidManifest.xml:24`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarPlugin.kt:17` | — |

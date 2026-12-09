# CAL-UC02 — Cài đặt giao diện sáng / tối

> Trạng thái: implemented · Việc: 2026-12-09-android-thuan, 2026-12-09-pex-sieu-app · Cập nhật: 2026-12-09 · Kiểm ở commit `ae92802` (repo PersonalExtension, nhánh `main`, 2026-12-09)

## Mục tiêu
Chọn giao diện sáng hay tối cho màn lịch của tiện ích Lịch âm và widget (lịch tháng, ô ngày) trên màn hình chính (user chốt 2026-11-17).

## Phạm vi
- Tab **Cài đặt** của màn lịch: giao diện, thêm widget. Cập nhật app ở Personal Extension (APP-UC01).
- Ngoài phạm vi: chọn màu nhấn, cỡ chữ.

## Quy tắc nghiệp vụ
- BR-1: **3 lựa chọn:** Sáng, Tối, Theo hệ thống (mặc định). Chọn là áp ngay, nhớ trên máy; "Theo hệ thống" đổi theo chế độ sáng/tối của điện thoại, kể cả khi đang mở (Android dựng lại màn hình, giữ tab và ngày đang xem).
- BR-2: **Widget ăn theo:** chọn xong là vẽ lại widget lịch tháng và ô ngày với bảng màu sáng/tối. Widget "Theo hệ thống" đổi màu ở lần vẽ lại kế tiếp (mở app, 0 giờ, bấm ‹ ›), không đổi tức thì khi máy chuyển chế độ.
- BR-3: **Không nháy màu:** app áp lựa chọn đã lưu trước khi vẽ màn hình; hộp thoại, lịch chọn ngày của Android cũng theo.
- BR-4: Tab Cài đặt có "Thêm lịch tháng 4x4" và "Thêm ô ngày 1x1" (máy không hỗ trợ thì hướng dẫn thêm bằng tay: Tiện ích → Personal Extension → Lịch âm / Lịch âm hôm nay).

## Scenario

```gherkin
Scenario: CAL-UC02-SC1 Chọn sáng tối
  When tôi chọn "Sáng" rồi "Tối" ở tab Cài đặt
  Then app đổi màu ngay, vẫn ở tab Cài đặt, máy nhớ lựa chọn
  And widget trên màn hình chính đổi màu theo
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 lựa chọn, áp, nhớ | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/AppTheme.kt:20`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:630`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:649`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/AppColors.kt:24` | (thử trên máy thật, SC1) |
| BR-2 widget ăn theo | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:121`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayWidgetProvider.kt:46` | (thử trên máy thật) |
| BR-3 không nháy màu | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:79`, `plugins/lunarcalendar/src/main/res/values/styles.xml:4` | — |
| BR-4 thêm widget | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:670` | (thử trên máy thật) |

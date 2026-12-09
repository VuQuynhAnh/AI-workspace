# CAL-UC02 — Cài đặt giao diện sáng / tối

> Trạng thái: implemented · Việc: 2026-12-09-android-thuan · Cập nhật: 2026-12-09 · Kiểm ở commit `cf7008f` (nhánh `main`, 2026-12-09)

## Mục tiêu
Chọn giao diện sáng hay tối cho app Android và widget lịch tháng trên màn hình chính (user chốt 2026-11-17).

## Phạm vi
- Tab **Cài đặt** của app: giao diện, thêm widget, kiểm tra cập nhật (CAL-UC01/BR-8).
- Ngoài phạm vi: chọn màu nhấn, cỡ chữ.

## Quy tắc nghiệp vụ
- BR-1: **3 lựa chọn:** Sáng, Tối, Theo hệ thống (mặc định). Chọn là áp ngay, nhớ trên máy; "Theo hệ thống" đổi theo chế độ sáng/tối của điện thoại, kể cả khi đang mở (Android dựng lại màn hình, giữ tab và ngày đang xem).
- BR-2: **Widget ăn theo:** chọn xong là vẽ lại widget với bảng màu sáng/tối. Widget "Theo hệ thống" đổi màu ở lần vẽ lại kế tiếp (mở app, 0 giờ, bấm ‹ ›), không đổi tức thì khi máy chuyển chế độ.
- BR-3: **Không nháy màu:** app áp lựa chọn đã lưu trước khi vẽ màn hình; hộp thoại, lịch chọn ngày của Android cũng theo.
- BR-4: Tab Cài đặt có "Thêm widget ra màn hình chính" (máy không hỗ trợ thì hướng dẫn thêm bằng tay) và "Kiểm tra cập nhật" kèm số bản đang dùng.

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
| BR-1 lựa chọn, áp, nhớ | `android/app/src/main/java/app/mylunarcalendar/AppTheme.kt:22`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:633`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:652`, `android/app/src/main/java/app/mylunarcalendar/AppColors.kt:24` | (thử trên máy thật, SC1) |
| BR-2 widget ăn theo | `android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:122` | (thử trên máy thật) |
| BR-3 không nháy màu | `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:79`, `android/app/src/main/res/values/styles.xml:4` | — |
| BR-4 widget, cập nhật | `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:677`, `android/app/src/main/java/app/mylunarcalendar/Updater.kt:52` | (thử trên máy thật) |

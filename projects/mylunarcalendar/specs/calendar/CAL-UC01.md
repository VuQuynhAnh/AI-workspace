# CAL-UC01 — Lịch âm dương (app Android và widget)

> Trạng thái: implemented · Việc: 2026-12-09-android-thuan · Cập nhật: 2026-12-09 · Kiểm ở commit `cf7008f` (nhánh `main`, 2026-12-09)

## Mục tiêu
Xem lịch dương kèm ngày âm, can chi, tiết khí, ngày lễ như lịch treo tường, đổi ngày âm ↔ dương; có widget lịch tháng trên màn hình chính Android. Không phí, không quảng cáo (user chốt 2026-11-17).

## Phạm vi
- **App Android thuần** (user chốt 2026-12-09: bỏ webview, bỏ bản web và server): mọi thứ tính trên máy, không cần mạng (trừ kiểm tra bản cập nhật). Giao diện bằng View của SDK chuẩn, không thêm thư viện.
- Widget tháng 4x4 (**chỉ widget tháng**, user chốt) chạy offline.
- Ngoài phạm vi: nhắc lịch, đồng bộ với Google Calendar, lịch các nước khác; tử vi, hồ sơ ngày sinh, ngày/giờ hoàng đạo, ngũ hành, AI (user chốt 2026-12-09 bỏ hẳn); xem trên trình duyệt.

## Quy tắc nghiệp vụ
- BR-1: **Ngày âm theo lịch Việt Nam:** thuật toán thiên văn Hồ Ngọc Đức, múi giờ +7 (khác lịch Trung Quốc ở năm 1985, 2007, 2030…). Đúng cho 1900–2100. Có tháng nhuận.
- BR-2: **Lưới tháng:** tuần bắt đầu thứ Hai, 6 hàng × 7 ô. Mỗi ô có ngày dương và ngày âm nhỏ; mùng 1 ghi kèm tháng ("1/10", tháng nhuận "1/6n"). Ngày ngoài tháng mờ đi. **Bộ màu** (user chốt 2026-11-18, app và widget giống nhau): hôm nay nền vàng đặc (nổi nhất); ngày đang chọn có viền; ngày nghỉ lễ nền đỏ nhạt chữ đỏ; lễ khác chữ vàng; Chủ nhật đỏ, thứ Bảy xanh; mùng 1 và rằm ngày âm đỏ đậm.
- BR-3: **Ngày lễ** (user chốt):
  - Dương lịch: 1/1, 3/2, 14/2, 8/3, 30/4, 1/5, 19/5, 1/6, 27/7, 1/9 (từ 2021), 2/9, 20/10, 20/11, 22/12, 24/12, 25/12.
  - Âm lịch, chỉ tính trong tháng thường, không tính tháng nhuận: mùng 1–3 Tết, rằm tháng Giêng, 3/3, 10/3, 15/4, 5/5, 15/7, 15/8, 23/12, Giao thừa (ngày cuối tháng Chạp).
  - Ngày nghỉ theo luật lao động tô **đỏ** (nền đỏ nhạt), ngày lễ khác tô vàng (BR-2).
- BR-4: **Chi tiết một ngày** (dưới lưới tháng): thứ, ngày dương, ngày âm kèm năm can chi; ngày lễ; can chi ngày và tháng; tiết khí (ghi "bắt đầu hôm nay" nếu đúng ngày chuyển tiết). Không có hoàng đạo/hắc đạo, ngũ hành, giờ tốt (user chốt 2026-12-09).
- BR-5: **Đổi ngày âm ↔ dương** trong tab **Tiện ích**, gọn một khung (user chốt 2026-11-18): đầu khung "Dương ⇄ Âm" với nút mũi tên 2 chiều đảo chiều đổi (mặc định Dương → Âm); ô nhập đổi theo chiều; kết quả một dòng.
  - Dương → âm: chọn ngày bằng lịch chọn ngày của Android (31/01/1900 – 31/12/2100), ra ngày tháng âm (nhuận) kèm năm can chi.
  - Âm → dương: ô ngày, tháng, năm (1900–2100), ô "Tháng nhuận". Ô trống, ngày không tồn tại (tháng nhuận sai năm, ngày 30 của tháng thiếu) thì báo "Ngày âm không tồn tại".
  - Đổi được thì có "Xem trên lịch": sang tab Lịch ở đúng ngày đó.
- BR-10: **3 tab** Lịch / Tiện ích / Cài đặt ở thanh dưới, luôn hiện (user chốt 2026-12-09). Tiện ích chỉ có đổi ngày (BR-5); Cài đặt xem CAL-UC02. Nút back: đang ở tab khác thì về tab Lịch, rồi mới thoát app.
- BR-11: **Vuốt ngang trên lưới lịch** để chuyển tháng (vuốt sang trái là tháng sau), chỉ tính khi vuốt ngang rõ ràng (≥ 50dp, ngang nhiều hơn dọc) để không lẫn với cuộn trang hay chạm ô ngày. Widget màn hình chính không vuốt được (Android không cho), dùng ‹ ›.
- BR-12: **Chọn tháng, năm:** chạm tiêu đề "Tháng 11 · 2026 ▾" mở hộp chọn năm (1900–2100) và 12 ô tháng, có nút "Hôm nay". Đang xem tháng khác hoặc ngày khác hôm nay thì có nút "Về hôm nay". Không chuyển tháng ra ngoài 1900–2100.
- BR-13: **Mở là thấy lịch ngay:** app tính lịch trên máy, không chờ mạng (thay cho bộ nhớ đệm của bản web cũ).
- BR-14: **Dọn dữ liệu bản cũ:** lần mở đầu sau khi nâng từ bản webview, app xoá dữ liệu của webview (hồ sơ ngày sinh, tử vi đã xem, mật khẩu chung trong localStorage) và địa chỉ web đã lưu; giữ lựa chọn sáng/tối. Không còn dùng, không giữ dữ liệu cá nhân vô ích.
- BR-6: **Widget Android:**
  - ‹ › chuyển tháng; chạm tiêu đề về tháng hiện tại; sang ngày mới thì tự về tháng hiện tại.
  - Hai dòng cuối: hôm nay âm lịch, tiết khí, ngày lễ; can chi ngày và tháng ("Ngày Mậu Ngọ, tháng Bính Tý").
  - Chạm một ngày thì mở app ở tab Lịch, chọn sẵn ngày đó.
  - Tự đổi ngày lúc 0 giờ (Android có thể trễ vài phút). Widget không cần mạng.
- BR-7: **Mở app:** luôn vào tab Lịch ở hôm nay (user chốt 2026-11-18), kể cả khi quay lại app đang chạy nền (bấm icon) hay đã qua ngày mới. Riêng mở từ ô ngày trên widget thì vào đúng ngày đó. Xoay màn hình, máy đổi sáng/tối thì giữ tab và ngày đang xem.
- BR-9: **Icon app hiện ngày dương hôm nay** (user chốt 2026-11-17, đã biết rủi ro): tờ lịch gáy đỏ, số ngày ở giữa. 31 bí danh icon (Day1..Day31), mỗi ngày bật đúng một, đổi lúc mở app và lúc 0 giờ. Mới cài (chưa mở app lần nào) là icon trăng khuyết. Một số launcher xoá icon trên màn hình chính hoặc đóng app khi icon đổi; icon vẫn có trong danh sách ứng dụng.
- BR-8: **Cập nhật trong app:** mở app thì kiểm tra bản mới trên GitHub Releases mỗi ngày một lần (hoặc tab Cài đặt → "Kiểm tra cập nhật"); có bản mới thì hỏi, bấm Cập nhật là tải APK và mở màn cài của Android, không phải gỡ app. Lần đầu Android hỏi cho phép app cài ứng dụng.

## Scenario

```gherkin
Scenario: CAL-UC01-SC1 Tết theo lịch Việt Nam
  Then mùng 1 Tết 1985 là 21/01/1985, 2007 là 17/02/2007, 2030 là 02/02/2030
  And hôm trước Tết là ngày thuộc tháng Chạp năm trước

Scenario: CAL-UC01-SC2 Tháng nhuận
  Then năm 2023 nhuận tháng 2, 2025 nhuận tháng 6, 2024 không nhuận

Scenario: CAL-UC01-SC3 Tiết khí
  Then 03/02/2025 bắt đầu tiết Lập xuân, 21/12/2024 bắt đầu tiết Đông chí

Scenario: CAL-UC01-SC4 Ngày lễ
  Then 30/04 là ngày nghỉ, Trung thu 2025 (06/10/2025) là lễ âm lịch không nghỉ
  And 16/02/2026 là Giao thừa

Scenario: CAL-UC01-SC5 Tab Lịch
  Given hôm nay 17/11/2026
  Then lịch tháng 11/2026 bắt đầu từ ô 26/10, chi tiết ghi "Ngày 9 tháng 10 năm Bính Ngọ"
  When tôi chạm ngày 20/11
  Then chi tiết ghi "Nhà giáo Việt Nam"

Scenario: CAL-UC01-SC6 Chọn tháng, năm và màu
  When tôi chạm tiêu đề, chọn năm 1990, tháng 3
  Then lịch hiện tháng 3/1990
  And ô hôm nay nền vàng, 30/4 nền đỏ nhạt

Scenario: CAL-UC01-SC7 Đổi ngày âm dương
  When tôi đổi 06/10/2025 sang âm
  Then kết quả "Ngày 15 tháng 8 năm Ất Tỵ (âm lịch)" kèm "Xem trên lịch"
  When tôi đảo chiều, nhập 1/1/2027
  Then kết quả "Thứ Bảy, 06/02/2027 (dương lịch)"
  When tôi đánh dấu "Tháng nhuận" rồi đổi
  Then báo "Ngày âm không tồn tại"

Scenario: CAL-UC01-SC8 Nâng từ bản webview
  Given máy cài bản webview cũ có hồ sơ, tử vi đã xem và lựa chọn "Sáng"
  When tôi cập nhật lên bản app thuần rồi mở app
  Then dữ liệu webview và địa chỉ web bị xoá, app vẫn giao diện "Sáng"
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 ngày âm | `android/app/src/main/java/app/mylunarcalendar/LunarCalendar.kt:130`, `android/app/src/main/java/app/mylunarcalendar/LunarCalendar.kt:167` | `LunarCalendarTest.kt` (SC1, SC2) |
| BR-2 lưới tháng, bộ màu | `android/app/src/main/java/app/mylunarcalendar/MonthGrid.kt:49`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:396`, `android/app/src/main/java/app/mylunarcalendar/AppColors.kt:20`; widget `android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:87`, `android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:155` | `LunarCalendarTest.kt` (SC5); màu: thử trên máy thật (SC6) |
| BR-3 ngày lễ | `android/app/src/main/java/app/mylunarcalendar/Holidays.kt:47` | `LunarCalendarTest.kt` (SC4) |
| BR-4 chi tiết ngày | `android/app/src/main/java/app/mylunarcalendar/DayText.kt:24`, `android/app/src/main/java/app/mylunarcalendar/LunarCalendar.kt:220`, `android/app/src/main/java/app/mylunarcalendar/LunarCalendar.kt:224` | `DayTextTest.kt` (SC5), `LunarCalendarTest.kt` (SC3) |
| BR-5 đổi âm ↔ dương | `android/app/src/main/java/app/mylunarcalendar/DayText.kt:43`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:508`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:604` | `DayTextTest.kt` (SC7) |
| BR-10 3 tab, nút back | `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:205`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:252`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:151` | (thử trên máy thật) |
| BR-11 vuốt chuyển tháng | `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:731` | (thử trên máy thật) |
| BR-12 chọn tháng, năm | `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:447` | (thử trên máy thật, SC6) |
| BR-13 mở nhanh | `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:75` | (thử trên máy thật) |
| BR-14 dọn dữ liệu cũ | `android/app/src/main/java/app/mylunarcalendar/LegacyCleanup.kt:16`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:82` | (thử trên máy thật, SC8) |
| BR-6 widget | `android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:120`, `android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:170`, `android/app/src/main/java/app/mylunarcalendar/MonthGrid.kt:75`, `android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:185`, `android/app/src/main/java/app/mylunarcalendar/MonthWidgetProvider.kt:209` | `LunarCalendarTest.kt` (dòng can chi); widget: thử trên máy thật |
| BR-7 mở app | `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:127`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:140`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:113`, `android/app/src/main/java/app/mylunarcalendar/MainActivity.kt:715` | (thử trên máy thật) |
| BR-9 icon theo ngày | `android/app/src/main/java/app/mylunarcalendar/AppTheme.kt:44`, `android/app/src/main/AndroidManifest.xml:26` | (thử trên máy thật) |
| BR-8 cập nhật trong app | `android/app/src/main/java/app/mylunarcalendar/Updater.kt:27`, `.github/workflows/android.yml:36` | (thử trên máy thật) |

Chưa kiểm: toàn bộ giao diện app và widget trên điện thoại thật; code Android chỉ được build và test ở GitHub Actions.

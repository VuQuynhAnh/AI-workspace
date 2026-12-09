# CAL-UC01 — Lịch âm dương (tiện ích Lịch âm và widget)

> Trạng thái: implemented · Việc: 2026-12-09-android-thuan, 2026-12-09-pex-sieu-app · Cập nhật: 2026-12-09 · Kiểm ở commit `18ee9cc` (repo PersonalExtension, nhánh `main`, 2026-12-09)

## Mục tiêu
Xem lịch dương kèm ngày âm, can chi, tiết khí, ngày lễ như lịch treo tường, đổi ngày âm ↔ dương; có widget lịch tháng trên màn hình chính Android. Không phí, không quảng cáo (user chốt 2026-11-17).

## Phạm vi
- **Tiện ích Lịch âm trong Personal Extension** (user chốt 2026-12-09: chuyển từ app MyLunarCalendar riêng sang, giữ nguyên tính năng): mọi thứ tính trên máy, không cần mạng. Màn lịch bằng View của SDK chuẩn, không thêm thư viện. Mở từ màn Tiện ích của Personal Extension (PLG-UC01) hoặc chạm widget.
- Widget tháng 4x4 và ô ngày 1x1 (CAL-UC03) chạy offline. Cập nhật app do app chủ lo (APP-UC01).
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
- BR-6: **Widget Android:**
  - ‹ › chuyển tháng; chạm tiêu đề về tháng hiện tại; sang ngày mới thì tự về tháng hiện tại.
  - Hai dòng cuối: hôm nay âm lịch, tiết khí, ngày lễ; can chi ngày và tháng ("Ngày Mậu Ngọ, tháng Bính Tý").
  - Chạm một ngày thì mở app ở tab Lịch, chọn sẵn ngày đó.
  - Tự đổi ngày lúc 0 giờ (Android có thể trễ vài phút). Widget không cần mạng.
- BR-7: **Mở lịch:** luôn vào tab Lịch ở hôm nay (user chốt 2026-11-18), kể cả khi quay lại lịch đang chạy nền (mở từ Personal Extension, chạm ô ngày 1x1) hay đã qua ngày mới. Riêng mở từ ô ngày trên widget thì vào đúng ngày đó. Xoay màn hình, máy đổi sáng/tối thì giữ tab và ngày đang xem.
- BR-9: *(bỏ 2026-12-09)* Icon "Lịch âm" đổi theo ngày: launcher ColorOS không đưa được icon của tiện ích ra màn hình chính; thay bằng ô ngày 1x1 (CAL-UC03, user chốt 2026-12-09).
- BR-8: **Cập nhật:** tiện ích không tự kiểm bản mới; cập nhật cả app ở tab Cài đặt của Personal Extension (APP-UC01, user chốt 2026-12-09).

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

```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 ngày âm | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:130`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:167` | `LunarCalendarTest.kt` (SC1, SC2) |
| BR-2 lưới tháng, bộ màu | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthGrid.kt:49`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:394`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/AppColors.kt:20`; widget `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:86`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:154` | `LunarCalendarTest.kt` (SC5); màu: thử trên máy thật (SC6) |
| BR-3 ngày lễ | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/Holidays.kt:47` | `LunarCalendarTest.kt` (SC4) |
| BR-4 chi tiết ngày | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayText.kt:38`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:220`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/LunarCalendar.kt:224` | `DayTextTest.kt` (SC5), `LunarCalendarTest.kt` (SC3) |
| BR-5 đổi âm ↔ dương | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/DayText.kt:86`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:506`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:602` | `DayTextTest.kt` (SC7) |
| BR-10 3 tab, nút back | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:203`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:250`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:149` | (thử trên máy thật) |
| BR-11 vuốt chuyển tháng | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:752` | (thử trên máy thật) |
| BR-12 chọn tháng, năm | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:445` | (thử trên máy thật, SC6) |
| BR-13 mở nhanh | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:76` | (thử trên máy thật) |
| BR-6 widget | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:119`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:169`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthGrid.kt:75`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:184`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MonthWidgetProvider.kt:216` | `LunarCalendarTest.kt` (dòng can chi); widget: thử trên máy thật |
| BR-7 mở app | `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:125`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:138`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:111`, `plugins/lunarcalendar/src/main/java/com/personalextension/lunarcalendar/MainActivity.kt:736` | (thử trên máy thật) |
| BR-8 cập nhật | xem APP-UC01 | — |

Chưa kiểm: giao diện tiện ích và widget trong Personal Extension trên điện thoại thật; code Android chỉ được build và test ở GitHub Actions. Bản MyLunarCalendar riêng trước đó đã thử trên máy.

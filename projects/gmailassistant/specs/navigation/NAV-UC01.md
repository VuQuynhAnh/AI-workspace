# NAV-UC01 — Chỉ đường lên đồng hồ: chuyển chỉ dẫn rẽ của Google Maps sang đồng hồ

> Trạng thái: implemented (bản 0.2.48 đã thử trên Band 11: thông báo tới, user muốn rõ hơn → thêm kiểu mũi tên, thanh tiến độ; chờ thử lại) · Việc: 2026-12-21-chi-duong-dong-ho · Cập nhật: 2026-12-21 · Kiểm ở commit `8c9cea7` (repo PersonalExtension, nhánh `main`, 2026-12-21)

## Mục tiêu
Đang dẫn đường bằng Google Maps trên điện thoại thì liếc đồng hồ là biết sắp rẽ hướng nào, còn bao xa, và đồng hồ rung khi sắp tới chỗ rẽ. Đồng hồ của user (Huawei Band 11) không có bản đồ, không cài được app đồng hồ kiểu Gnavi (chỉ dòng Watch FIT 3+, GT 4+), chỉ nhận thông báo qua Huawei Health. Thông báo dẫn đường của Maps là thông báo thường trực nên app đồng hồ bỏ qua (user yêu cầu 2026-12-21).

## Phạm vi
- Một tiện ích mới trong Personal Extension, id `navrelay`. Chỉ đọc thông báo của Google Maps (`com.google.android.apps.maps`), phát lại thành thông báo của chính app; app đồng hồ nào chuyển thông báo (Huawei Health, Mi Fitness…) cũng dùng được.
- Ngoài phạm vi: bản đồ hay ảnh mũi tên trên đồng hồ (cần app chạy trên đồng hồ; Band 11 của user không có AppGallery, không cài được app nào: user xác nhận 2026-12-21), app dẫn đường khác Google Maps, gửi thẳng tới đồng hồ bằng Wear Engine, giờ tới nơi trên đồng hồ.

## Quy tắc nghiệp vụ
- BR-1: **Bật/tắt và quyền.** Màn tiện ích có công tắc **Chuyển chỉ dẫn lên đồng hồ** (mặc định bật). Cần quyền **đọc thông báo** của Android: chưa có thì công tắc dẫn tới trang cấp quyền, có câu giải thích app chỉ đọc thông báo của Google Maps. App cài từ tệp APK trên Android 13+ có thể bị mờ nút cho phép: hướng dẫn Cài đặt app → ⋮ → Cho phép cài đặt bị hạn chế. Cần cả quyền thông báo. Tắt công tắc thì app xin hệ thống ngắt việc đọc thông báo và gỡ chỉ dẫn đang hiện; dịch vụ không chạy khi không dùng (không lấy nó giữ app sống).
- BR-2: **Đọc chỉ dẫn.** Chỉ xét thông báo của Google Maps; thông báo của app khác bị bỏ qua ngay, không lưu, không ghi log. Chỉ nhận thông báo dẫn đường: loại "navigation", hoặc thông báo thường trực có khoảng cách (thông báo khác của Maps như chia sẻ vị trí không bị chuyển). Khoảng cách là số + đơn vị (m, km, ft, mi, dặm) ở **đầu** tiêu đề hoặc nội dung (Maps đổi chỗ theo phiên bản, ngôn ngữ); phần còn lại là câu chỉ dẫn. "1,2 km" là 1200 m; "1,200 ft" là 1200 ft. Tiêu đề, nội dung trống thì thử dòng chữ chạy (ticker).
- BR-3: **Thông báo cho đồng hồ.** Tiêu đề là mũi tên chữ và khoảng cách (**← 200 m**), dòng dưới là câu chỉ dẫn. Không có khoảng cách thì câu chỉ dẫn lên tiêu đề. Mũi tên đoán từ câu chỉ dẫn tiếng Việt / tiếng Anh: ← rẽ trái, → rẽ phải, ↖ ↗ chếch / giữ bên, ↑ đi thẳng / tiếp tục / đi về hướng, ↩ quay đầu, ↻ vòng xuyến, ● điểm đến; không đoán được thì không có mũi tên. Kiểu **Mũi tên**: Mảnh (← → ↑ ↖ ↗, mặc định), Đậm (⬅ ➡ ⬆ ⬉ ⬈; quay đầu, vòng xuyến, điểm đến dùng chung ký tự mảnh) hoặc Tắt, vì phông chữ mỗi đồng hồ hiện được ký tự khác nhau (user muốn mũi tên rõ hơn, 2026-12-21). Bản 0.2.48 đã tắt mũi tên thì vẫn tắt. Mỗi chỉ dẫn một thông báo **id mới** (ghi đè chỉ là cập nhật, đồng hồ có thể không nhận lại) và gỡ thông báo trước, nên điện thoại chỉ giữ chỉ dẫn hiện tại. Kênh **Chỉ dẫn rẽ** mức mặc định (kênh im lặng thì app đồng hồ có thể bỏ qua), không tiếng, không rung trên điện thoại (Maps đã đọc chỉ dẫn); người dùng đổi được trong cài đặt kênh. Chỉ dẫn tự biến mất sau 15 phút; bấm vào mở Google Maps.
- BR-4: **Khi nào báo.** Maps cập nhật thông báo mỗi giây; chỉ phát khi (a) câu chỉ dẫn đổi, hoặc (b) khoảng cách vừa xuống tới một **mốc** người dùng chọn: 1 km, 500 m, 200 m, 50 m (mặc định 500, 200, 50). Mốc đã ở phía sau lúc chỉ dẫn mới xuất hiện coi như đã báo. Một lần cập nhật nhảy qua nhiều mốc chỉ báo một lần. Khoảng cách tăng lên gấp đôi mốc (đi lạc) thì mốc đó được báo lại; dao động nhỏ quanh mốc không báo lặp. Maps gỡ thông báo dẫn đường (kết thúc) thì chuyến sau báo lại từ đầu và chỉ dẫn đang hiện bị gỡ.
- BR-5: **Thử cho đồng hồ.** Nút phát ba chỉ dẫn mẫu "Rẽ trái" còn 200 m sau 8 giây, cách nhau 6 giây, mỗi mẫu một kiểu mũi tên và một kiểu thanh (mảnh + ■□, đậm + ●○, mảnh + ▰▱), dòng dưới ghi kiểu của mẫu, để người dùng kịp về màn hình chính, khoá máy và chọn kiểu đồng hồ hiện đúng; rồi gỡ. Hẹn giờ nằm trong tiến trình app: vuốt app khỏi đa nhiệm là mất. Có nút mở cài đặt kênh Chỉ dẫn rẽ.
- BR-6: **Chỉ dẫn gần nhất.** Màn tiện ích hiện chữ của thông báo Maps gần nhất đọc được và chữ đã gửi, chỉ giữ trong bộ nhớ (tắt app là mất), để kiểm trên máy khi đồng hồ hiện sai.
- BR-8: **Thanh tiến độ** tới chỗ rẽ đứng sau khoảng cách trên tiêu đề (**← 200 m ■■■■□**, user yêu cầu 2026-12-21): 5 ô, mỗi ô 200 m; còn 1 km trở lên thì rỗng, càng gần càng đầy (làm tròn: 500 m ba ô, 200 m bốn ô, 50 m đầy). Kiểu ô: ■□ (mặc định), ●○, ▰▱ hoặc Tắt. Thanh chỉ đổi khi có lần báo (BR-4), không cập nhật liên tục, vì cập nhật thông báo cũ không tới đồng hồ còn phát thông báo mới thì đồng hồ rung. Không đọc được khoảng cách thì không có thanh.
- BR-7: Tắt tiện ích trong Personal Extension thì dịch vụ đọc thông báo bị ngắt và tắt (PLG-UC01/BR-4), chỉ dẫn đang hiện bị gỡ; bật lại thì đọc lại nếu công tắc chuyển chỉ dẫn đang bật.

## Scenario
```gherkin
Scenario: NAV-UC01-SC1 Chỉ dẫn lên đồng hồ
  Given chuyển chỉ dẫn đang bật, đã cho phép đọc thông báo, Huawei Health chuyển thông báo của Personal Extension
  When Google Maps hiện thông báo dẫn đường tiêu đề "200 m", nội dung "Rẽ trái vào Đường Láng"
  Then đồng hồ hiện "← 200 m ■■■■□" và dòng "Rẽ trái vào Đường Láng", đồng hồ rung

Scenario: NAV-UC01-SC2 Không rung liên tục
  Given chỉ dẫn "Rẽ trái" vừa được báo ở 800 m, mốc 500, 200, 50
  When Maps cập nhật lần lượt 700, 500, 450, 200, 120, 50, 20 m
  Then chỉ có thêm ba lần báo: ở 500 m, 200 m và 50 m

Scenario: NAV-UC01-SC3 Bỏ chọn mọi mốc
  Given không chọn mốc nào
  Then chỉ báo khi có chỉ dẫn mới

Scenario: NAV-UC01-SC4 Thông báo khác của Maps
  When Maps hiện thông báo chia sẻ vị trí (không phải dẫn đường, không có khoảng cách)
  Then không có gì gửi sang đồng hồ

Scenario: NAV-UC01-SC5 Đồng hồ không hiện được mũi tên, thanh
  Given chọn Mũi tên Tắt, Thanh tiến độ Tắt
  When có chỉ dẫn "Rẽ trái vào Đường Láng" còn 200 m
  Then tiêu đề chỉ còn "200 m"

Scenario: NAV-UC01-SC6 Thử cho đồng hồ
  When tôi bấm Thử cho đồng hồ, về màn hình chính rồi khoá máy
  Then trong khoảng 20 giây đồng hồ nhận "← 200 m ■■■■□", "⬅ 200 m ●●●●○", "← 200 m ▰▰▰▰▱"

Scenario: NAV-UC01-SC7 Chưa cho phép đọc thông báo
  Given chưa cho phép đọc thông báo
  When tôi bật Chuyển chỉ dẫn lên đồng hồ
  Then trang quyền đọc thông báo của Android mở ra

Scenario: NAV-UC01-SC8 Thanh tiến độ
  Given thanh kiểu ô vuông
  When chỉ dẫn được báo ở 1 km, 500 m, 200 m, 50 m
  Then thanh lần lượt là □□□□□, ■■■□□, ■■■■□, ■■■■■
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 bật/tắt, quyền | `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:77`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:104`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:219`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:19`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:105`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:119`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavSettings.kt:10`, `plugins/navrelay/src/main/AndroidManifest.xml:23` | (thử trên máy thật, SC7) |
| BR-2 đọc chỉ dẫn | `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:39`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:71`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:59` | `NavParserTest.kt` (SC1, đơn vị, dấu phẩy); SC4 thử trên máy |
| BR-3 nội dung, mũi tên, kênh | `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:19`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:32`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:97`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:133`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/RelayNotify.kt:35`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/RelayNotify.kt:47`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavSettings.kt:15`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:93`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:242` | `NavParserTest.kt` (SC1, SC5, hướng rẽ, mũi tên đậm) |
| BR-4 khi nào báo | `plugins/navrelay/src/main/java/com/personalextension/navrelay/RelayRules.kt:18`, mốc mặc định `plugins/navrelay/src/main/java/com/personalextension/navrelay/RelayRules.kt:16`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavSettings.kt:29`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:87`, kết thúc `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:60` | `RelayRulesTest.kt` (SC2, SC3, nhảy mốc, sai số GPS, đi lạc) |
| BR-5 thử cho đồng hồ | `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:143`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/RelayNotify.kt:75` | (thử trên máy thật, SC6) |
| BR-6 chỉ dẫn gần nhất | `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavListenerService.kt:93`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:269` | — |
| BR-7 tắt/bật tiện ích | `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavRelayPlugin.kt:17`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavRelayPlugin.kt:22`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavRelayPlugin.kt:27` | — |
| BR-8 thanh tiến độ | `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:22`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:123`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavParser.kt:133`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/NavSettings.kt:24`, `plugins/navrelay/src/main/java/com/personalextension/navrelay/MainActivity.kt:242` | `NavParserTest.kt` (SC8, tắt, không khoảng cách) |

## Câu hỏi mở
- [ ] Trên máy của user, Maps để khoảng cách ở tiêu đề hay nội dung, có gắn loại "navigation" không (xem thẻ Chỉ dẫn gần nhất khi đang dẫn đường).
- [x] Huawei Health chuyển thông báo kênh không tiếng: thông báo thử tới Band 11 (2026-12-21).
- [ ] Band 11 hiện được kiểu mũi tên, kiểu thanh nào (bấm Thử cho đồng hồ ở bản mới).
- [ ] Gắn điện thoại lên xe, màn hình sáng: Huawei Health có chuyển không (thường chỉ chuyển khi khoá máy).

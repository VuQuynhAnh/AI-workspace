# NAV-UC01 — Chỉ đường lên đồng hồ: chuyển chỉ dẫn rẽ của Google Maps sang đồng hồ

> Trạng thái: implemented (bản 0.2.48 đã thử trên Band 11: thông báo tới; mũi tên, thanh tiến độ có ở 0.2.49, nay bỏ, thay bằng chữ gọn "200 m rẽ trái"; chờ thử lại) · Việc: 2026-12-21-chi-duong-dong-ho, 2026-12-21-canh-bao-toc-do (BR-9 cảnh báo quá tốc độ, SC9–SC12), 2026-12-21-chi-dan-don-gian (BR-3, BR-5 gọn lại, bỏ BR-8) , 2026-12-22-gop-chi-duong-tim-khi-go (BR-10 gộp vào Chặng đổi pin) · Cập nhật: 2026-12-22 · Kiểm ở commit `02783d4` (repo PersonalExtension, nhánh `main`, 2026-12-22)

## Mục tiêu
Đang dẫn đường bằng Google Maps trên điện thoại thì liếc đồng hồ là biết còn bao xa và rẽ hướng nào (một dòng chữ to: "200 m rẽ trái"), và đồng hồ rung khi sắp tới chỗ rẽ hoặc khi đi quá tốc độ đã chọn. Đồng hồ của user (Huawei Band 11) không có bản đồ, không cài được app đồng hồ kiểu Gnavi (chỉ dòng Watch FIT 3+, GT 4+), chỉ nhận thông báo qua Huawei Health. Thông báo dẫn đường của Maps là thông báo thường trực nên app đồng hồ bỏ qua (user yêu cầu 2026-12-21).

## Phạm vi
- Phần **Chỉ đường lên đồng hồ** (tab Chỉ đường) của tiện ích Chặng đổi pin (id `swapplan`, SWP-UC01); trước 2026-12-22 là tiện ích riêng id `navrelay` (BR-10). Chỉ đọc thông báo của Google Maps (`com.google.android.apps.maps`), phát lại thành thông báo của chính app; app đồng hồ nào chuyển thông báo (Huawei Health, Mi Fitness…) cũng dùng được.
- Cảnh báo quá tốc độ bằng GPS của điện thoại trong lúc Maps dẫn đường (BR-9); ý tưởng học từ một app cho Samsung Galaxy Fit3 (app đó thay firmware đồng hồ, ở đây chỉ dùng thông báo).
- Ngoài phạm vi: giới hạn tốc độ theo từng đoạn đường (cần gửi vị trí tới máy chủ bản đồ, dữ liệu ở Việt Nam còn thưa: user chọn ngưỡng tự đặt 2026-12-21), chuyển cuộc gọi Zalo/Messenger, bản đồ, ảnh hay ký tự mũi tên, thanh tiến độ trên đồng hồ (bản đồ, ảnh cần app chạy trên đồng hồ; Band 11 của user không có AppGallery, không cài được app nào: user xác nhận 2026-12-21; ký tự mũi tên, thanh tiến độ bỏ vì user muốn chữ gọn nhất, 2026-12-21), app dẫn đường khác Google Maps, gửi thẳng tới đồng hồ bằng Wear Engine, giờ tới nơi trên đồng hồ.

## Quy tắc nghiệp vụ
- BR-1: **Bật/tắt và quyền.** Tab Chỉ đường có công tắc **Chuyển chỉ dẫn lên đồng hồ** (mặc định bật). Cần quyền **đọc thông báo** của Android: chưa có thì công tắc dẫn tới trang cấp quyền, có câu giải thích app chỉ đọc thông báo của Google Maps. App cài từ tệp APK trên Android 13+ có thể bị mờ nút cho phép: hướng dẫn Cài đặt app → ⋮ → Cho phép cài đặt bị hạn chế. Cần cả quyền thông báo. Tắt công tắc thì app xin hệ thống ngắt việc đọc thông báo và gỡ chỉ dẫn đang hiện; dịch vụ không chạy khi không dùng (không lấy nó giữ app sống).
- BR-2: **Đọc chỉ dẫn.** Chỉ xét thông báo của Google Maps; thông báo của app khác bị bỏ qua ngay, không lưu, không ghi log. Chỉ nhận thông báo dẫn đường: loại "navigation", hoặc thông báo thường trực có khoảng cách (thông báo khác của Maps như chia sẻ vị trí không bị chuyển). Khoảng cách là số + đơn vị (m, km, ft, mi, dặm) ở **đầu** tiêu đề hoặc nội dung (Maps đổi chỗ theo phiên bản, ngôn ngữ); phần còn lại là câu chỉ dẫn. "1,2 km" là 1200 m; "1,200 ft" là 1200 ft. Tiêu đề, nội dung trống thì thử dòng chữ chạy (ticker).
- BR-3: **Thông báo cho đồng hồ** (user muốn gọn nhất, chữ to, 2026-12-21). Tiêu đề (dòng chữ to nhất trên đồng hồ) là khoảng cách và hành động ngắn: **200 m rẽ trái**. Hành động đoán từ câu chỉ dẫn tiếng Việt / tiếng Anh: rẽ trái, rẽ phải, chếch trái / chếch phải (chếch, giữ bên), đi thẳng (đi thẳng, tiếp tục, đi về hướng), quay đầu, vòng xuyến, tới nơi (điểm đến). Dòng nhỏ bên dưới là câu đầy đủ của Maps (tên đường, lối ra vòng xuyến); câu chỉ có đúng hành động thì không có dòng dưới. Không đoán được hành động thì câu của Maps lên tiêu đề, không có dòng dưới. Không có khoảng cách thì tiêu đề chỉ là hành động ("Tới nơi"). Cỡ chữ do đồng hồ quyết định: app chỉ giữ tiêu đề thật ngắn, không ký tự đặc biệt. Mỗi chỉ dẫn một thông báo **id mới** (ghi đè chỉ là cập nhật, đồng hồ có thể không nhận lại) và gỡ thông báo trước, nên điện thoại chỉ giữ chỉ dẫn hiện tại. Kênh **Chỉ dẫn rẽ** mức mặc định (kênh im lặng thì app đồng hồ có thể bỏ qua), không tiếng, không rung trên điện thoại (Maps đã đọc chỉ dẫn); người dùng đổi được trong cài đặt kênh. Chỉ dẫn tự biến mất sau 15 phút; bấm vào mở Google Maps.
- BR-4: **Khi nào báo.** Maps cập nhật thông báo mỗi giây; chỉ phát khi (a) câu chỉ dẫn đổi, hoặc (b) khoảng cách vừa xuống tới một **mốc** người dùng chọn: 1 km, 500 m, 200 m, 50 m (mặc định 500, 200, 50). Mốc đã ở phía sau lúc chỉ dẫn mới xuất hiện coi như đã báo. Một lần cập nhật nhảy qua nhiều mốc chỉ báo một lần. Khoảng cách tăng lên gấp đôi mốc (đi lạc) thì mốc đó được báo lại; dao động nhỏ quanh mốc không báo lặp. Maps gỡ thông báo dẫn đường (kết thúc) thì chuyến sau báo lại từ đầu và chỉ dẫn đang hiện bị gỡ.
- BR-5: **Thử cho đồng hồ.** Nút phát một chỉ dẫn mẫu "200 m rẽ trái" (dòng dưới "Rẽ trái vào Đường Láng") sau 8 giây, để người dùng kịp về màn hình chính và khoá máy, rồi gỡ sau 10 giây. Hẹn giờ nằm trong tiến trình app: vuốt app khỏi đa nhiệm là mất. Có nút mở cài đặt kênh Chỉ dẫn rẽ.
- BR-6: **Chỉ dẫn gần nhất.** Tab Chỉ đường hiện chữ của thông báo Maps gần nhất đọc được và chữ đã gửi, chỉ giữ trong bộ nhớ (tắt app là mất), để kiểm trên máy khi đồng hồ hiện sai.
- BR-8: (bỏ 2026-12-21) Thanh tiến độ trên tiêu đề; cùng với kiểu mũi tên, thay bằng chữ gọn ở BR-3.
- BR-7: Tắt tiện ích **Chặng đổi pin** trong Personal Extension thì dịch vụ đọc thông báo bị ngắt và tắt (PLG-UC01/BR-4), chỉ dẫn và cảnh báo tốc độ đang hiện bị gỡ, thôi đọc GPS; bật lại thì đọc lại nếu công tắc chuyển chỉ dẫn đang bật.
- BR-9: **Cảnh báo quá tốc độ** (user chọn 2026-12-21: chỉ GPS, ngưỡng tự đặt).
  - Ngưỡng: Tắt (mặc định), 40, 50, 60, 70, 80, 90, 100, 120 km/h. Chọn ngưỡng thì app xin quyền vị trí chính xác rồi "Luôn cho phép" (lúc lái app không mở màn hình nào); tab Chỉ đường hiện thiếu quyền nào, vị trí của máy đang tắt, hoặc tốc độ GPS đang đọc.
  - Chỉ đọc GPS (mỗi giây) khi chuyển chỉ dẫn đang bật và Google Maps đang dẫn đường; Maps gỡ thông báo dẫn đường, tắt chuyển, tắt tiện ích, chọn Tắt, hay quá 5 phút không có chỉ dẫn mới thì thôi đọc.
  - Tốc độ lớn hơn hẳn ngưỡng 3 lần đọc liền nhau (~3 giây) mới báo; lần đọc không có tốc độ hay sai số tốc độ trên 2,5 m/s bị bỏ qua, không ngắt chuỗi. Còn quá tốc độ thì nhắc lại sau mỗi 60 giây. Giảm xuống từ ngưỡng − 5 km/h trở xuống mới hết quá tốc độ (lần vượt sau báo ngay sau 3 lần đọc); dao động quanh ngưỡng không báo lặp.
  - Thông báo kênh riêng **Cảnh báo tốc độ** (mức mặc định, không tiếng, không rung trên điện thoại như kênh chỉ dẫn): tiêu đề "Quá tốc độ: 62 km/h", dòng dưới "Giới hạn 60 km/h", không ký tự đặc biệt; mỗi lần một id mới, gỡ cảnh báo trước, tự biến mất sau 30 giây; bấm vào mở Google Maps. Nút **Thử cảnh báo tốc độ** phát một cảnh báo mẫu sau 8 giây.
  - Vị trí chỉ dùng trong bộ nhớ: không lưu, không ghi log, không gửi đi; tốc độ gần nhất chỉ hiện trên tab Chỉ đường.

- BR-10: **Gộp vào Chặng đổi pin** (user yêu cầu 2026-12-22).
  - Chỉ đường không còn là thẻ riêng trên màn Tiện ích. Màn Chặng đổi pin có hai tab: **Lập chặng** và **Chỉ đường**; tab Chỉ đường có đủ nội dung BR-1, BR-4, BR-5, BR-6, BR-9.
  - Nút **Dẫn đường** của Chặng đổi pin mở Google Maps dẫn đường (SWP-UC01/BR-5), chỉ dẫn lên đồng hồ theo các BR trên.
  - Cập nhật từ bản có tiện ích riêng: quyền đọc thông báo phải cấp lại một lần (Android gắn quyền với tên lớp dịch vụ, lớp đã đổi gói); bật chuyển, mốc báo, ngưỡng tốc độ trở về mặc định (cài đặt chuyển sang kho của Chặng đổi pin). Kênh **Chỉ dẫn rẽ**, **Cảnh báo tốc độ** giữ id nên cài đặt kênh không mất.
  - Mã spec `NAV` giữ nguyên để không vỡ lịch sử việc đã làm.

## Scenario
```gherkin
Scenario: NAV-UC01-SC1 Chỉ dẫn lên đồng hồ
  Given chuyển chỉ dẫn đang bật, đã cho phép đọc thông báo, Huawei Health chuyển thông báo của Personal Extension
  When Google Maps hiện thông báo dẫn đường tiêu đề "200 m", nội dung "Rẽ trái vào Đường Láng"
  Then đồng hồ hiện chữ to "200 m rẽ trái" và dòng nhỏ "Rẽ trái vào Đường Láng", đồng hồ rung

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

Scenario: NAV-UC01-SC5 Chỉ dẫn chỉ có hành động
  When Google Maps hiện thông báo dẫn đường "50 m", "Rẽ phải"
  Then đồng hồ chỉ hiện "50 m rẽ phải", không có dòng dưới

Scenario: NAV-UC01-SC6 Thử cho đồng hồ
  When tôi bấm Thử cho đồng hồ, về màn hình chính rồi khoá máy
  Then sau khoảng 8 giây đồng hồ nhận "200 m rẽ trái"

Scenario: NAV-UC01-SC7 Chưa cho phép đọc thông báo
  Given chưa cho phép đọc thông báo
  When tôi bật Chuyển chỉ dẫn lên đồng hồ
  Then trang quyền đọc thông báo của Android mở ra

Scenario: NAV-UC01-SC8 Không đoán được hành động
  When Google Maps hiện "200 m", "Đường Láng"
  Then đồng hồ hiện "200 m Đường Láng"

Scenario: NAV-UC01-SC9 Quá tốc độ
  Given ngưỡng 60 km/h, đã cho phép vị trí "Luôn cho phép", Google Maps đang dẫn đường
  When GPS đọc lần lượt 55, 61, 62, 63, 64 km/h
  Then đồng hồ rung một lần với "Quá tốc độ: 63 km/h" · "Giới hạn 60 km/h"

Scenario: NAV-UC01-SC10 GPS nhảy số
  Given ngưỡng 60 km/h
  When GPS đọc 55, 75, 55 km/h
  Then không có cảnh báo

Scenario: NAV-UC01-SC11 Vẫn quá tốc độ
  Given vừa cảnh báo ở 70 km/h
  When vẫn đi 70 km/h
  Then 60 giây sau đồng hồ được nhắc lại một lần

Scenario: NAV-UC01-SC12 Tắt cảnh báo hay hết dẫn đường
  Given ngưỡng Tắt, hoặc Google Maps đã kết thúc dẫn đường
  Then app không đọc GPS và không cảnh báo
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 bật/tắt, quyền | `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:73`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:122`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:230`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:19`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:111`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:125`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavSettings.kt:11`, `plugins/swapplan/src/main/AndroidManifest.xml:37` | (thử trên máy thật, SC7) |
| BR-2 đọc chỉ dẫn | `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:43`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:77`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavParser.kt:43` | `NavParserTest.kt` (SC1, đơn vị, dấu phẩy); SC4 thử trên máy |
| BR-3 tiêu đề gọn, kênh | hành động ngắn `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavParser.kt:22`, đoán hướng `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavParser.kt:81`, dựng tiêu đề, dòng dưới `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavParser.kt:104`; kênh, thông báo `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/RelayNotify.kt:45`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/RelayNotify.kt:57` | `NavParserTest.kt` (SC1, SC5, SC8, hướng rẽ, không khoảng cách) |
| BR-4 khi nào báo | `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/RelayRules.kt:18`, mốc mặc định `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/RelayRules.kt:16`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavSettings.kt:16`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:83`, kết thúc `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:65` | `RelayRulesTest.kt` (SC2, SC3, nhảy mốc, sai số GPS, đi lạc) |
| BR-5 thử cho đồng hồ | `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:160`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:286`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/RelayNotify.kt:126` | (thử trên máy thật, SC6) |
| BR-6 chỉ dẫn gần nhất | `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:99`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:295` | — |
| BR-7 tắt/bật tiện ích | `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanPlugin.kt:23`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanPlugin.kt:28`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanPlugin.kt:33`; tiện ích đang tắt thì dịch vụ không nghe `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:21` | — |
| BR-9 cảnh báo quá tốc độ | quy tắc `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/SpeedRules.kt:37`, đổi đơn vị và bỏ lần đọc kém `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/SpeedRules.kt:30`, chữ `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/SpeedRules.kt:51`; đọc GPS `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/SpeedWatch.kt:54`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/SpeedWatch.kt:94`, thôi đọc `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/SpeedWatch.kt:84`, gọi từ `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:54`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavListenerService.kt:70`; thông báo `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/RelayNotify.kt:81`; ngưỡng `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavSettings.kt:24`, tab `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:90`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:96`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:253`, thử `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:109`; quyền `plugins/swapplan/src/main/AndroidManifest.xml:17` | `SpeedRulesTest.kt` (SC9–SC12); GPS nền trên ColorOS thử trên máy |
| BR-10 gộp vào Chặng đổi pin | tab `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:82`, nội dung tab `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavTab.kt:181`; kho chung `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/NavSettings.kt:7`; kênh giữ id cũ `plugins/swapplan/src/main/java/com/personalextension/swapplan/nav/RelayNotify.kt:22` | — |

## Câu hỏi mở
- [ ] Trên máy của user, Maps để khoảng cách ở tiêu đề hay nội dung, có gắn loại "navigation" không (xem thẻ Chỉ dẫn gần nhất khi đang dẫn đường).
- [x] Huawei Health chuyển thông báo kênh không tiếng: thông báo thử tới Band 11 (2026-12-21).
- [x] Band 11 hiện được kiểu mũi tên, kiểu thanh nào: bỏ hẳn, user chọn chữ gọn "200 m rẽ trái" (2026-12-21).
- [ ] Gắn điện thoại lên xe, màn hình sáng: Huawei Health có chuyển không (thường chỉ chuyển khi khoá máy).
- [ ] ColorOS có bóp GPS của app chạy nền không (cảnh báo tốc độ đến trễ hay không đến): xem dòng "Đang đọc GPS" trên tab Chỉ đường khi đang dẫn đường. Không ổn thì cân nhắc dịch vụ tiền cảnh loại vị trí.

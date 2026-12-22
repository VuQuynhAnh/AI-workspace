# SWP-UC01 — Chặng đổi pin: biết trước khoảng nào trên đường phải đổi pin xe máy điện

> Trạng thái: implemented (bản 0.2.53 đã dùng thử; vòng 2, vòng 3 có ở bản 0.2.56, chưa thử trên máy) · Việc: 2026-12-21-chang-doi-pin (vòng 2: giao diện lộ trình dọc), 2026-12-22-gop-chi-duong-tim-khi-go (vòng 3: tự tìm sau 1 giây, Photon, Dẫn đường, tab Chỉ đường) · Cập nhật: 2026-12-22 · Kiểm ở commit `02783d4` (repo PersonalExtension, nhánh `main`, 2026-12-22)

## Mục tiêu
Chủ xe máy điện VinFast thuê pin thỉnh thoảng đi xa trên tuyến lạ. Họ không biết trước phải đổi pin ở đâu, mà dò từng tủ trên bản đồ của app VinFast E-Scooter thì mất thời gian. Trước chuyến, người dùng nhập điểm đi, điểm đến và tình trạng pin. Tiện ích lấy đường ngắn nhất cho xe máy, rồi chỉ ra **khoảng nào trên tuyến phải đổi pin**. Người dùng chỉ còn xem tủ còn pin quanh 2–3 chỗ đó trong E-Scooter (user chốt 2026-12-21).

## Phạm vi
- Tiện ích mới trong Personal Extension, id `swapplan`, tên **Chặng đổi pin**.
- Phần trước chuyến: nhập chuyến, lập chặng, xem lại chuyến gần nhất.
- Dẫn đường: mở Google Maps dẫn tới điểm đổi hay điểm đến; chỉ dẫn rẽ lên đồng hồ do tab **Chỉ đường** (NAV-UC01, gộp vào tiện ích này 2026-12-22, BR-9).
- Ngoài phạm vi:
  - Biết tủ nào còn pin. Không có nguồn công khai: vgreen.net không có danh sách tủ, còn đọc API nội bộ của E-Scooter thì vi phạm điều khoản và cần root (user chốt 2026-12-21).
  - Danh sách vị trí tủ.
  - Nhắc trong lúc đi bằng GPS: làm sau, ở SWP-UC02.
  - Đọc % pin thật của xe.
  - Nhiều điểm dừng giữa đường.
  - Chọn điểm trên bản đồ.

## Quy tắc nghiệp vụ
- BR-1: **Điểm đi, điểm đến.**
  - Mỗi điểm nhập được theo hai cách: gõ tên hoặc địa chỉ, hoặc gõ toạ độ "vĩ độ, kinh độ" (vd `21.0245, 105.8412`).
  - Gõ tên, **ngừng gõ 1 giây** thì tự tìm và hiện tối đa 5 nơi trong Việt Nam để chọn (user chốt 2026-12-22). Gõ tiếp thì bỏ lượt tìm cũ, kết quả cũ không đè kết quả mới. Dưới 2 ký tự thì không tìm và xoá danh sách.
  - Chữ chỉ gồm số và dấu (toạ độ đang gõ dở) thì không tự tìm. Bấm **Tìm** hay phím tìm trên bàn phím thì tìm ngay, và nhận toạ độ.
  - Đang tìm thì ô đó hiện vòng xoay thay nút Tìm; màn không bị khoá.
  - Nơi chốn (thành phố, phường, xã) đứng trước, rồi tới địa điểm, đường; nơi trùng tên hiển thị chỉ giữ một.
  - Riêng điểm đi có nút **Dùng vị trí hiện tại**: xin quyền vị trí khi đang mở màn hình (không cần "Luôn cho phép").
  - Hai điểm xếp chồng như app bản đồ (chấm đặc là điểm đi, vòng đỏ là điểm đến). Nơi đã chọn hiện tên, nút **Đổi** để chọn lại.
  - Nút **⇅** đảo điểm đi và điểm đến (cả chữ đang gõ và kết quả tìm), dùng cho chuyến về (user chọn giao diện 2026-12-21).
  - Chưa chọn đủ hai điểm thì nút Lập chặng mờ.
- BR-2: **Thông số pin.**
  - **Pin hiện tại**: 0–100 %, mặc định 100, chỉnh bằng thanh trượt.
  - **Tầm đi khi pin đầy**: 10–300 km, mặc định 70. Người dùng đặt theo xe mình (một hay hai pin, chở nặng).
  - **Đổi khi còn**: 5–50 %, mặc định 20.
  - Tầm đi và ngưỡng đổi ít khi đổi nên chỉ hiện một dòng "Tầm đi 70 km · Đổi khi còn 20 %". Bấm **Sửa** thì mở ô nhập, bấm **Xong** để thu lại.
  - Ngoài khoảng cho phép thì báo ngay dưới ô, không thu lại được và không lập chặng.
  - Tầm đi và ngưỡng đổi được nhớ cho lần sau.
- BR-3: **Tuyến.**
  - Đường ngắn nhất cho xe máy, không đi đường cao tốc, theo dữ liệu OpenStreetMap.
  - Tìm đường qua máy chủ Valhalla công cộng của FOSSGIS (kiểu xe `motor_scooter`, ưu tiên ngắn nhất).
  - Tìm địa điểm qua Photon của komoot (máy chủ OpenStreetMap làm cho tìm khi đang gõ; Nominatim cấm tự tìm khi gõ). Mỗi lượt tìm hai truy vấn: nơi chốn, rồi mọi thứ (Photon xếp đường, cầu mang tên thành phố lên trước chính thành phố).
  - Tên nơi gần điểm đổi qua Nominatim.
  - Màn tiện ích ghi nguồn "© OpenStreetMap", có liên kết báo lỗi bản đồ (điều kiện dùng máy chủ).
  - Tuyến có thể khác tuyến Google Maps gợi ý.
- BR-4: **Chia chặng.**
  - Quãng đi được trước lần đổi đầu = tầm × (pin hiện tại − ngưỡng đổi) / 100.
  - Sau mỗi lần đổi, pin coi như đầy, nên mỗi chặng sau dài tầm × (100 − ngưỡng đổi) / 100.
  - Điểm đổi lần n nằm ở km cộng dồn trên tuyến. Phần đường còn lại tới điểm đến không quá quãng đi được thì không cần đổi thêm.
  - Pin hiện tại không cao hơn ngưỡng đổi thì lần đổi đầu ở km 0 ("Đổi ngay gần điểm đi").
  - Kết quả ghi tổng quãng đường, số lần đổi và % pin ước còn khi tới nơi (làm tròn tới đơn vị).
  - Mỗi chặng (từ điểm đi hoặc lần đổi trước tới lần đổi kế hoặc điểm đến) có độ dài và pin ước đầu → cuối chặng. Chặng đầu bắt đầu ở pin hiện tại, các chặng sau ở 100 %. Đổi ngay ở km 0 thì không hiện chặng 0 km.
- BR-5: **Lộ trình dọc và mỗi lần đổi.**
  - Kết quả là lộ trình dọc từ điểm đi (kèm pin hiện tại) tới điểm đến (kèm pin ước còn). Giữa là các chặng, mỗi chặng một thanh pin: phần đậm là pin còn cuối chặng, phần nhạt là pin dùng trên chặng. Các lần đổi là mốc có dấu ⚡.
  - Lập chặng xong thì màn hình tự cuộn tới lộ trình.
  - Dòng chính của mốc: "Lần n · đổi trước km X". Khoảng nên tìm tủ là từ km X − 10 (không trước điểm đổi trước đó và không trước km 0) tới km X.
  - Kèm tên nơi gần điểm đó: xã hoặc phường, tỉnh hoặc thành phố. Không lấy được tên thì hiện toạ độ.
  - Nút **Dẫn đường**: mở Google Maps dẫn đường tới điểm đó, kiểu xe hai bánh. Điểm đến có nút **Dẫn đường tới điểm đến**. Chưa cài Google Maps thì báo "Máy chưa cài Google Maps"; chuyển chỉ dẫn đang tắt hay chưa có quyền đọc thông báo thì nhắc "Chỉ dẫn chưa lên đồng hồ: bật ở tab Chỉ đường" (user chọn 2026-12-22).
  - Nút **Bản đồ**: mở điểm đó trong app bản đồ của máy.
  - Nút **E-Scooter**: mở app VinFast E-Scooter. Chưa cài thì báo "Chưa cài VinFast E-Scooter".
  - Câu nhắc chung: số km chỉ ước theo quãng đường; xem số pin của tủ trong E-Scooter khi sắp tới.
- BR-6: **Chuyến gần nhất.**
  - Kết quả lập chặng gần nhất được lưu trên máy, mở lại màn tiện ích là thấy, kể cả khi mất mạng giữa đường.
  - Lập chặng mới thì thay chuyến cũ.
  - Ngoài các truy vấn ở BR-1, BR-3, BR-5, dữ liệu chuyến không gửi đi đâu.
- BR-7: **Lỗi và giới hạn máy chủ.**
  - Không có mạng, không tìm thấy địa điểm, không có đường cho xe máy, hay máy chủ không trả lời thì báo câu rõ ràng và giữ nguyên dữ liệu đã nhập.
  - Đang lập chặng hay lấy vị trí hiện tại thì ô nhập và các nút bị khoá. Mỗi ô chỉ một lượt tìm nơi.
  - Các truy vấn tới Nominatim và Valhalla cách nhau ít nhất 1 giây (chính sách FOSSGIS và Nominatim). Photon không đặt giới hạn đó, chỉ cần dùng vừa phải: chỉ tìm sau khi ngừng gõ.
  - Truy vấn gửi kèm tên app, không có thông tin cá nhân.
- BR-8: Tắt tiện ích trong Personal Extension thì không còn việc gì chạy. Việc nền duy nhất là đọc thông báo dẫn đường của tab Chỉ đường (NAV-UC01/BR-7); cài đặt và chuyến gần nhất được giữ (PLG-UC01/BR-4).
- BR-9: **Hai tab.** Màn tiện ích có tab **Lập chặng** (BR-1 … BR-7) và tab **Chỉ đường** (NAV-UC01). Sang tab Chỉ đường rồi quay lại thì Lập chặng vẫn ở chỗ đang xem.

## Scenario
```gherkin
Scenario: SWP-UC01-SC1 Chuyến ngắn không cần đổi pin
  Given tầm đi khi pin đầy 70 km, đổi khi còn 20 %, pin hiện tại 90 %
  When tôi lập chặng cho tuyến dài 40 km
  Then kết quả ghi "Không cần đổi pin" và pin ước còn khi tới nơi 33 %

Scenario: SWP-UC01-SC2 Chuyến xa cần đổi hai lần
  Given tầm đi khi pin đầy 70 km, đổi khi còn 20 %, pin hiện tại 80 %
  When tôi lập chặng cho tuyến dài 150 km
  Then có hai lần đổi: lần 1 trước km 42 (tìm tủ từ km 32), lần 2 trước km 98 (tìm tủ từ km 88)
  And lộ trình có ba chặng: 42 km pin 80 % → 20 %, 56 km pin 100 % → 20 %, 52 km pin 100 % → 26 %
  And pin ước còn khi tới nơi 26 %
  And mỗi lần đổi có tên nơi gần đó, nút Bản đồ và nút E-Scooter

Scenario: SWP-UC01-SC3 Pin đã tới ngưỡng đổi
  Given đổi khi còn 20 %, pin hiện tại 15 %
  When tôi lập chặng
  Then lần đổi đầu là "Đổi ngay gần điểm đi" ở km 0

Scenario: SWP-UC01-SC4 Tìm địa điểm theo tên
  When tôi gõ "Phủ Lý" ở điểm đến rồi ngừng gõ 1 giây
  Then hiện tối đa 5 nơi ở Việt Nam, thành phố Phủ Lý đứng trước cầu Phủ Lý
  When tôi chọn một nơi
  Then điểm đến là nơi đó

Scenario: SWP-UC01-SC5 Mất mạng
  Given máy không có mạng
  When tôi bấm Lập chặng
  Then app báo không kết nối được máy chủ bản đồ, các ô đã nhập giữ nguyên
  And chuyến gần nhất đã lập trước đó vẫn hiện

Scenario: SWP-UC01-SC6 Thông số ngoài khoảng
  When tôi bấm Sửa và nhập tầm đi khi pin đầy 5 km
  Then dưới ô báo "Từ 10 đến 300 km", nút Xong và nút Lập chặng mờ

Scenario: SWP-UC01-SC7 Chưa cài E-Scooter
  Given máy chưa cài VinFast E-Scooter
  When tôi bấm nút E-Scooter ở một lần đổi
  Then app báo "Chưa cài VinFast E-Scooter"

Scenario: SWP-UC01-SC8 Đảo điểm cho chuyến về
  Given điểm đi là Hà Nội, điểm đến là Phủ Lý
  When tôi bấm ⇅
  Then điểm đi là Phủ Lý, điểm đến là Hà Nội

Scenario: SWP-UC01-SC9 Tự tìm khi ngừng gõ
  When tôi gõ "P" ở điểm đến
  Then không tìm
  When tôi gõ tiếp thành "Phủ" rồi "Phủ Lý" không ngừng quá 1 giây
  Then chỉ tìm "Phủ Lý", 1 giây sau lần gõ cuối
  When tôi gõ "21.02, 105.8" rồi ngừng
  Then không tự tìm; bấm Tìm thì nhận toạ độ đó làm điểm đến

Scenario: SWP-UC01-SC10 Dẫn đường tới lần đổi
  Given đã lập chặng có lần đổi 1, tab Chỉ đường đang bật và có quyền đọc thông báo
  When tôi bấm Dẫn đường ở lần đổi 1
  Then Google Maps dẫn đường xe hai bánh tới điểm đó, chỉ dẫn rẽ lên đồng hồ
```

## Cài đặt
Kiểm trên máy thật: bản 0.2.53 user đã dùng thử (chạy được, giao diện chưa trực quan → vòng 2); vòng 2, vòng 3 chưa thử. Unit test chạy ở CI.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 điểm đi, điểm đến | nhập `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:151`, vòng xoay trong ô `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:181`; tự tìm sau 1 giây `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:116`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:360`; bấm Tìm hoặc nhận toạ độ `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:171`; lượt tìm `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:182`; vị trí hiện tại `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:202`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/CurrentLocation.kt:39`; đảo ⇅ `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:155`; khi nào tự tìm `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:51`; đọc toạ độ `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:36`; đọc kết quả `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:61`, gộp `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:84` | `OsmJsonTest` (SC4, SC9, nhãn Photon, gộp, đọc toạ độ); SC8 thử trên máy |
| BR-2 thông số pin | thanh trượt, dòng tóm tắt, Sửa `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:231`; kiểm `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanner.kt:41`; ghi `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:229`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapSettings.kt:10` | `SwapPlannerTest` (SC6) |
| BR-3 tuyến xe máy ngắn nhất, nguồn | `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:108`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:123`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/RouteLine.kt:63`; tìm nơi bằng Photon `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmClient.kt:32`; nguồn OSM `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:125` | `OsmJsonTest`, `RouteLineTest` |
| BR-4 chia chặng, pin từng chặng | `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanner.kt:54`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanner.kt:81` | `SwapPlannerTest` (SC1, SC2, SC3) |
| BR-5 lộ trình dọc, mỗi lần đổi | lộ trình `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:286`, chặng `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:338`, mốc đổi `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:355`, tự cuộn `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:76`; khoảng tìm `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanner.kt:35`; điểm trên tuyến `plugins/swapplan/src/main/java/com/personalextension/swapplan/RouteLine.kt:27`; tên nơi `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmJson.kt:93`; Dẫn đường `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:373`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:310`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:308`; Bản đồ, E-Scooter `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:294`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:323` | `SwapPlannerTest` (SC2), `RouteLineTest`, `OsmJsonTest`; SC7, SC10 thử trên máy |
| BR-6 chuyến gần nhất | `plugins/swapplan/src/main/java/com/personalextension/swapplan/Trip.kt:18`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/Trip.kt:42`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapSettings.kt:20` | `OsmJsonTest` (lưu và đọc lại) |
| BR-7 lỗi, giới hạn máy chủ | cách nhau 1 giây `plugins/swapplan/src/main/java/com/personalextension/swapplan/OsmClient.kt:59`; câu báo `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:340`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:345`; tên app `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:94` | SC5 thử trên máy |
| BR-8 tắt tiện ích | `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanPlugin.kt:23`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapPlanPlugin.kt:33` | — |
| BR-9 hai tab | `plugins/swapplan/src/main/java/com/personalextension/swapplan/SwapScreen.kt:82`, tab Chỉ đường `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:47`, `plugins/swapplan/src/main/java/com/personalextension/swapplan/MainActivity.kt:106` | — |

## Câu hỏi mở
- [ ] Tên gói `vn.vinfast.ecosystem` của VinFast E-Scooter lấy từ trang tìm kiếm Google Play, chưa xác nhận trên máy.
- [ ] Pin nhận ở tủ có luôn đầy không. Nếu thường dưới 100 % thì cần thêm ô "pin sau khi đổi".
- [ ] Tuyến `motor_scooter` trên dữ liệu OpenStreetMap ở Việt Nam có tránh đủ các đường cấm xe máy không. Cần thử vài tuyến thật.
- [ ] Photon xếp hạng tên nơi ở Việt Nam có đủ tốt không (đã thử "Phủ Lý", "Chợ Đồng Xuân" từ máy dev). Cần thử vài tên quen trên máy.

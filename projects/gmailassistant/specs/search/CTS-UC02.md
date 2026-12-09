# CTS-UC02 — Thanh kích hoạt: giữ một thanh trên màn hình vài giây để khoanh tìm

> Trạng thái: implemented (CI xanh, đã thử trên Find X5 Pro: giữ thanh → chụp → khoanh → tìm chạy được) · Việc: 2026-12-09-circle-to-search, 2026-12-09-khoanh-tim-vung-tuy-chinh · Cập nhật: 2026-12-09 · Kiểm ở commit `b9f1098` (repo PersonalExtension, nhánh `main`, 2026-12-09)

## Mục tiêu
Kích hoạt Khoanh tìm (CTS-UC01) ở bất kỳ màn hình nào mà không cần nút nổi chiếm chỗ: giữ ngón tay trên một thanh nhỏ đã cài sẵn vài giây (user chốt 2026-12-09). Thanh đặt ở đâu cũng được bằng toạ độ cách trái, cách trên.

## Phạm vi
- Một thanh nổi trên mọi app, cài trong màn của tiện ích Khoanh tìm. Cần quyền "Hiển thị trên ứng dụng khác" và quyền thông báo (thông báo thường trực của dịch vụ giữ thanh).
- Ngoài phạm vi: nhiều thanh, hình tròn hay bầu dục (đã có ở bản 0.2.23, user bỏ 2026-12-09), mẫu đặt quanh lỗ camera, toạ độ tính từ mép phải, thanh nằm trên thanh trạng thái bằng dịch vụ Trợ năng.

## Quy tắc nghiệp vụ
- BR-1: **Bật/tắt** thanh kích hoạt trong màn Khoanh tìm. Bật mà thiếu quyền thì dẫn tới trang cấp quyền, chưa bật. Đang bật thì có thông báo thường trực "Khoanh tìm đang sẵn sàng" (Android bắt buộc để giữ thanh), bấm vào mở màn Khoanh tìm. Máy khởi động lại thì thanh tự bật lại nếu đang bật.
- BR-2: **Cài thanh** (phần "Thanh kích hoạt" của màn Khoanh tìm), đổi là áp ngay lên thanh đang bật:
  - **Hình:** Thanh dài (bo tròn hai đầu, mặc định) hoặc Chữ nhật (bo góc nhỏ). Hình khác lưu từ bản trước (tròn, bầu dục) đọc thành thanh dài cùng cỡ.
  - **Toạ độ:** ô **Cách trái**, **Cách trên** tính bằng dp từ góc trên trái màn hình; gõ số rồi bấm Xong (hoặc rời ô) mới áp. Số quá lớn thì thanh nằm sát mép phải / mép dưới, không tràn khỏi màn hình.
  - **Cỡ:** ô **Rộng**, **Cao** 12–600dp (mặc định 20 × 120dp); đổi cỡ giữ nguyên góc trên trái. **Xoay thành dọc/ngang** đổi rộng và cao cho nhau, giữ tâm.
  - **Căn giữa:** dời thanh ra giữa theo chiều ngang (cách trái bằng cách phải), giữ cách trên và cỡ.
  - **Kéo thả trên màn hình:** thanh hiện đè lên màn hình thật, kéo để dời, kéo nút tròn ở góc để đổi cỡ, **Xoay**, **Huỷ**, **Lưu**; có dòng hiện cách trái, cách trên, rộng, cao đang kéo. Trong lúc kéo thả, thanh thật tạm ẩn.
  - **Độ hiện** 0–100% (mặc định 15%: một thanh mờ để biết chỗ).
  - Mặc định: thanh dài sát mép phải, tâm ở 35% chiều cao. Cài đặt bản đầu (mép trái/phải + vị trí dọc theo %) tự chuyển sang dạng mới, thanh vẫn ở đúng chỗ cũ.
- BR-3: **Giữ để kích hoạt:** giữ 1–6 giây (mặc định 4). Trong lúc giữ, phần sáng chạy dần **từ trái sang phải** trên thanh theo tiến trình (cả khi thanh dựng dọc); đủ thời gian thì rung nhẹ và kích hoạt Khoanh tìm. Nhấc tay hay kéo ngón ra xa (quá 24dp) trước khi đủ thời gian thì huỷ.
- BR-4: **Chạm thường** (nhả hay kéo đi trước khi đủ thời gian giữ): thanh tạm trong suốt và cho chạm xuyên xuống app bên dưới trong 3 giây, rồi hiện lại. Cú chạm đầu bị thanh nhận (Android không cho cửa sổ nổi chuyển cú chạm sang app khác, và không cho vừa nhận cú giữ vừa cho chạm xuyên); chạm tiếp mới tới app. User muốn thanh xuyên hẳn, đây là cách gần nhất làm được (2026-12-09). Thanh sát mép trên (chồng lên thanh trạng thái) có thể không nhận chạm, trừ khi app đang mở toàn màn hình. App không hiện cảnh báo về việc này (user bỏ 2026-12-09).
- BR-5: Tắt tiện ích Khoanh tìm trong Personal Extension thì thanh biến mất, dịch vụ và ô Cài đặt nhanh bị tắt (PLG-UC01/BR-4); bật lại thì thanh hiện lại nếu trước đó đang bật.

## Scenario
```gherkin
Scenario: CTS-UC02-SC1 Giữ đủ thời gian
  Given thanh kích hoạt đang bật, giữ 4 giây
  When tôi giữ ngón tay trên thanh 4 giây
  Then máy rung nhẹ và hộp thoại chụp màn hình hiện ra

Scenario: CTS-UC02-SC2 Nhả sớm
  When tôi giữ 2 giây rồi nhấc tay
  Then không có gì xảy ra, thanh về độ hiện ban đầu

Scenario: CTS-UC02-SC3 Cài đặt bản đầu vẫn đúng chỗ
  Given cài đặt cũ: mép phải, vị trí 35%, cao 120dp, rộng 20dp
  And màn hình 1080x2400 điểm ảnh, mật độ 3
  When app chuyển sang cài đặt dạng mới
  Then thanh dài ở x = 1020, y = 660, rộng 60, cao 360 điểm ảnh

Scenario: CTS-UC02-SC4 Nhập toạ độ
  Given màn hình 1080x2400 điểm ảnh, mật độ 3, thanh chữ nhật rộng 100dp, cao 60dp
  When tôi nhập Cách trái 10, Cách trên 50
  Then thanh ở x = 30, y = 150, rộng 300, cao 180 điểm ảnh

Scenario: CTS-UC02-SC5 Số quá lớn
  Given màn hình 1080x2400 điểm ảnh, mật độ 3, thanh 20 × 120dp
  When tôi nhập Cách trái 1000, Cách trên 5000
  Then thanh nằm sát góc dưới phải: x = 1020, y = 2040

Scenario: CTS-UC02-SC6 Đổi cỡ giữ góc trên trái
  Given thanh 20 × 120dp ở cách trái 10, cách trên 50
  When tôi đổi Rộng thành 100
  Then thanh vẫn ở cách trái 10, cách trên 50, rộng 100dp

Scenario: CTS-UC02-SC7 Xoay
  Given thanh chữ nhật rộng 100dp, cao 60dp
  When tôi bấm Xoay thành dọc
  Then thanh rộng 60dp, cao 100dp, tâm không đổi

Scenario: CTS-UC02-SC8 Giữ 1 giây
  When tôi kéo Giữ trong về 1 giây
  Then giữ thanh 1 giây là kích hoạt

Scenario: CTS-UC02-SC9 Chạm xuyên qua thanh
  Given thanh che một nút của app đang mở
  When tôi chạm nhanh vào thanh
  Then thanh biến mất 3 giây
  When tôi chạm lại chỗ đó trong 3 giây
  Then nút của app nhận cú chạm
  And sau 3 giây thanh hiện lại, giữ lâu vẫn kích hoạt

Scenario: CTS-UC02-SC10 Căn giữa
  Given màn hình 1080x2400 điểm ảnh, mật độ 3, thanh 20 × 120dp ở cách trái 10, cách trên 50
  When tôi bấm Căn giữa
  Then thanh cách trái 170, cách phải 170, cách trên vẫn 50
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 bật/tắt, thông báo, khởi động lại | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:87`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:42`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleNotify.kt:27`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/BootReceiver.kt:12`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:10` | — |
| BR-2 hình | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:6`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:206`, đọc hình cũ `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:31`, vẽ `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:284` | — |
| BR-2 toạ độ, cỡ, xoay | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:198`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:212`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:216`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:266`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:98`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:84`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:74`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:41`, căn giữa `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:44`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:221`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:28`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:99`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:80` | `ZoneGeometryTest.kt` (SC4, SC5, SC6, SC7, SC10, kẹp khoảng) |
| BR-2 kéo thả | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:105`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:38`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:240`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:213`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:128`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:135`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:112`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:232` | `ZoneGeometryTest.kt` (lưu rồi đặt lại đúng chỗ) |
| BR-2 chuyển cài đặt bản đầu | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:61`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:15` | `ZoneGeometryTest.kt` (SC3) |
| BR-3 giữ để kích hoạt | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:310`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:138`, tiến trình trái sang phải `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:304`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:229`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:54` | `ZoneGeometryTest.kt` (SC8); SC1, SC2 thử trên máy thật |
| BR-4 chạm xuyên qua, thanh trạng thái | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:310`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:174`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:122` | (thử trên máy thật, SC9) |
| BR-5 tắt/bật tiện ích | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:28`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:33`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:38` | — |
| Ô Cài đặt nhanh (kích hoạt thay thanh) | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureTileService.kt:12`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:130` | — |

## Câu hỏi mở
- [ ] Thanh sát mép trên có nhận chạm trên Find X8 không; không nhận thì chỉ còn cách dùng dịch vụ Trợ năng (quyền mạnh, **user quyết**).
- [ ] Thanh ở mép có tranh với cử chỉ Back và thanh bên thông minh của ColorOS không (notes §4 mục 4c).
- [ ] ColorOS có tự tắt dịch vụ giữ thanh khi dọn nền không; nếu có thì cần cho phép chạy nền như Gmail.

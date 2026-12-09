# CTS-UC02 — Vùng kích hoạt: giữ một vùng trên màn hình vài giây để khoanh tìm

> Trạng thái: implemented (CI xanh, chưa thử trên máy) · Việc: 2026-12-09-circle-to-search, 2026-12-09-khoanh-tim-vung-tuy-chinh (hình, vị trí tự do, màn đặt vùng) · Cập nhật: 2026-12-09 · Kiểm ở commit `18ee9cc` (repo PersonalExtension, nhánh `main`, 2026-12-09)

## Mục tiêu
Kích hoạt Khoanh tìm (CTS-UC01) ở bất kỳ màn hình nào mà không cần nút nổi chiếm chỗ: giữ ngón tay trên một vùng nhỏ đã cài sẵn khoảng 4 giây (user chốt 2026-12-09). Vùng đặt được ở bất kỳ đâu, kể cả quanh lỗ camera, với hình tròn, bầu dục, dải hay chữ nhật (user yêu cầu sau khi thử bản 0.2.22).

## Phạm vi
- Một vùng nổi trên mọi app, cài trong màn của tiện ích Khoanh tìm. Cần quyền "Hiển thị trên ứng dụng khác" và quyền thông báo (thông báo thường trực của dịch vụ giữ vùng).
- Ngoài phạm vi: nhiều vùng, cử chỉ vẽ, vùng hình tự do (vẽ tay), vùng nằm trên thanh trạng thái bằng dịch vụ Trợ năng (xem Câu hỏi mở).

## Quy tắc nghiệp vụ
- BR-1: **Bật/tắt** vùng kích hoạt trong màn Khoanh tìm. Bật mà thiếu quyền thì dẫn tới trang cấp quyền, chưa bật vùng. Đang bật thì có thông báo thường trực "Khoanh tìm đang sẵn sàng" (Android bắt buộc để giữ vùng), bấm vào mở màn Khoanh tìm. Máy khởi động lại thì vùng tự bật lại nếu đang bật.
- BR-2: **Cài vùng:**
  - **Hình:** Dải (bo tròn hai đầu, mặc định), Tròn, Bầu dục, Chữ nhật (bo góc). Hình tròn: chiều cao luôn bằng chiều rộng.
  - **Vị trí tự do:** tâm vùng tính theo phần vạn chiều rộng và chiều cao màn hình (giữ đúng chỗ khi xoay hay đổi độ phân giải); vùng không tràn khỏi màn hình. Mặc định sát mép phải, tâm ở 35% chiều cao.
  - **Cỡ:** rộng 12–400dp (mặc định 20dp), cao 12–600dp (mặc định 120dp); độ hiện 0–100% (mặc định 15%: một dải mờ để biết chỗ).
  - **Màn đặt vùng** (nút "Đặt vùng trên màn hình"): vùng hiện đè lên màn hình thật; kéo vùng để dời, kéo nút tròn ở góc để đổi cỡ, chọn hình, **Quanh camera**, **Huỷ**, **Lưu**. Trong lúc đặt, vùng thật tạm ẩn.
  - **Quanh camera:** hình tròn tâm ở giữa lỗ camera (vùng khuyết gần mép trên nhất), rộng hơn lỗ 12dp mỗi phía; máy không có vùng khuyết thì tròn 40dp ở giữa mép trên, tâm cách mép 20dp.
  - Trong màn Khoanh tìm còn có nút **Sát mép trái/phải** và thanh trượt cỡ, độ hiện. Đổi là áp ngay lên vùng đang bật.
  - Cài đặt cũ (mép trái/phải và vị trí dọc theo phần trăm) tự chuyển sang dạng mới, vùng vẫn ở đúng chỗ cũ.
- BR-3: **Giữ để kích hoạt:** giữ 2–6 giây (mặc định 4). Trong lúc giữ vùng sáng dần theo tiến trình; đủ thời gian thì rung nhẹ và kích hoạt Khoanh tìm. Nhấc tay hay kéo ngón ra xa (quá 24dp) trước khi đủ thời gian thì huỷ. Chạm bắt đầu ở góc ngoài hình tròn, bầu dục thì không tính.
- BR-4: **Chạm thường** vào vùng không tới app bên dưới (giới hạn của cửa sổ nổi chữ nhật, kể cả góc ngoài hình tròn, bầu dục), nên để vùng ở chỗ ít dùng. Vùng chồng lên **thanh trạng thái** (vd Quanh camera) có thể **không nhận chạm**, trừ khi app đang mở toàn màn hình: màn đặt vùng cảnh báo khi vùng chồng lên thanh trạng thái.
- BR-5: Tắt tiện ích Khoanh tìm trong Personal Extension thì vùng biến mất, dịch vụ và ô Cài đặt nhanh bị tắt (PLG-UC01/BR-4); bật lại thì vùng hiện lại nếu trước đó đang bật.

## Scenario
```gherkin
Scenario: CTS-UC02-SC1 Giữ đủ thời gian
  Given vùng kích hoạt đang bật ở mép phải, giữ 4 giây
  When tôi giữ ngón tay trên vùng 4 giây
  Then máy rung nhẹ và hộp thoại chụp màn hình hiện ra

Scenario: CTS-UC02-SC2 Nhả sớm
  When tôi giữ 2 giây rồi nhấc tay
  Then không có gì xảy ra, vùng về độ hiện ban đầu

Scenario: CTS-UC02-SC3 Cài đặt cũ vẫn đúng chỗ
  Given cài đặt cũ: mép phải, vị trí 35%, cao 120dp, rộng 20dp
  And màn hình 1080x2400 điểm ảnh, mật độ 3
  When app chuyển sang cài đặt dạng mới
  Then vùng là hình Dải ở x = 1020, y = 660, rộng 60, cao 360 điểm ảnh

Scenario: CTS-UC02-SC4 Bầu dục giữa màn hình
  Given màn hình 1080x2400 điểm ảnh, mật độ 3
  When tôi chọn Bầu dục, tâm giữa màn hình, rộng 100dp, cao 60dp
  Then vùng ở x = 390, y = 1110, rộng 300, cao 180 điểm ảnh

Scenario: CTS-UC02-SC5 Quanh camera
  Given màn hình 1440x3216 điểm ảnh, mật độ 3,5, lỗ camera ở x = 700, y = 40, cỡ 40x40 điểm ảnh
  When tôi bấm Quanh camera
  Then vùng là hình Tròn rộng 35dp, tâm ở giữa chiều ngang và 1,87% chiều cao màn hình
  And độ hiện, thời gian giữ giữ như đang cài
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 bật/tắt, thông báo, khởi động lại | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:80`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:42`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleNotify.kt:27`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/BootReceiver.kt:12`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:10` | — |
| BR-2 hình, vị trí, cỡ | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:6`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:28`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:70`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:15`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:92`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:188`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:80` | `ZoneGeometryTest.kt` (SC4, kẹp cỡ) |
| BR-2 màn đặt vùng | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:98`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:39`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:297`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:189`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:80`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:198` | `ZoneGeometryTest.kt` (lưu rồi đặt lại đúng chỗ) |
| BR-2 Quanh camera | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:155`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:92` | `ZoneGeometryTest.kt` (SC5, máy không có vùng khuyết) |
| BR-2 chuyển cài đặt cũ | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:54`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:15` | `ZoneGeometryTest.kt` (SC3) |
| BR-3 giữ để kích hoạt | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:272`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:138`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:245`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:116` | `ZoneGeometryTest.kt` (chạm ngoài hình); SC1, SC2 thử trên máy thật |
| BR-4 chạm thường bị chặn, thanh trạng thái | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:80`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:122`, cảnh báo `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/EditZoneActivity.kt:174` | — |
| BR-5 tắt/bật tiện ích | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:28`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:33`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:38` | — |
| Ô Cài đặt nhanh (kích hoạt thay vùng) | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureTileService.kt:12`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:123` | — |

## Câu hỏi mở
- [ ] Vùng Quanh camera có nhận chạm trên Find X5 Pro / Find X8 không (cửa sổ nổi nằm dưới thanh trạng thái). Không nhận thì chỉ còn cách dùng dịch vụ Trợ năng (cửa sổ Trợ năng nằm trên thanh trạng thái): quyền mạnh, dùng Trợ năng cho việc không phải trợ năng, **user quyết**.
- [ ] Vùng ở mép có tranh với cử chỉ Back và thanh bên thông minh của ColorOS không (notes §4 mục 4c).
- [ ] ColorOS có tự tắt dịch vụ giữ vùng khi dọn nền không; nếu có thì cần cho phép chạy nền như Gmail.

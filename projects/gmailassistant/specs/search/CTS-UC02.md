# CTS-UC02 — Vùng kích hoạt: giữ một vùng trên màn hình vài giây để khoanh tìm

> Trạng thái: implemented (CI xanh, chưa thử trên máy) · Việc: 2026-12-09-circle-to-search · Cập nhật: 2026-12-09 · Kiểm ở commit `4576dda` (repo PersonalExtension, nhánh `main`, 2026-12-09)

## Mục tiêu
Kích hoạt Khoanh tìm (CTS-UC01) ở bất kỳ màn hình nào mà không cần nút nổi chiếm chỗ: giữ ngón tay trên một vùng nhỏ đã cài sẵn khoảng 4 giây (user chốt 2026-12-09).

## Phạm vi
- Một vùng nổi trên mọi app, cài trong màn của tiện ích Khoanh tìm. Cần quyền "Hiển thị trên ứng dụng khác" và quyền thông báo (thông báo thường trực của dịch vụ giữ vùng).
- Ngoài phạm vi: nhiều vùng, cử chỉ vẽ, kéo thả vùng trực tiếp trên màn hình.

## Quy tắc nghiệp vụ
- BR-1: **Bật/tắt** vùng kích hoạt trong màn Khoanh tìm. Bật mà thiếu quyền thì dẫn tới trang cấp quyền, chưa bật vùng. Đang bật thì có thông báo thường trực "Khoanh tìm đang sẵn sàng" (Android bắt buộc để giữ vùng), bấm vào mở màn Khoanh tìm. Máy khởi động lại thì vùng tự bật lại nếu đang bật.
- BR-2: **Cài vùng:** mép **Trái/Phải** (mặc định Phải), vị trí dọc là tâm vùng tính theo phần trăm chiều cao màn hình (mặc định 35%), vùng không tràn khỏi màn hình, cao 60–300dp (mặc định 120dp), rộng 12–48dp (mặc định 20dp), độ hiện 0–60% (mặc định 15%: một dải mờ để biết chỗ). Đổi là áp ngay lên vùng đang bật.
- BR-3: **Giữ để kích hoạt:** giữ 2–6 giây (mặc định 4). Trong lúc giữ vùng sáng dần theo tiến trình; đủ thời gian thì rung nhẹ và kích hoạt Khoanh tìm. Nhấc tay hay kéo ngón ra xa (quá 24dp) trước khi đủ thời gian thì huỷ.
- BR-4: **Chạm thường** vào vùng không tới app bên dưới (giới hạn của cửa sổ nổi), nên vùng mặc định hẹp và đặt ở mép.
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

Scenario: CTS-UC02-SC3 Vị trí vùng
  Given màn hình 1080x2400 điểm ảnh, mật độ 3, mép phải, vị trí 35%, cao 120dp, rộng 20dp
  Then vùng nằm ở x = 1020, y = 660, rộng 60, cao 360 điểm ảnh
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 bật/tắt, thông báo, khởi động lại | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:80`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:41`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleNotify.kt:27`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/BootReceiver.kt:12`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CircleSettings.kt:10` | — |
| BR-2 cài vùng | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:18`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:45`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:92`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:79` | `ZoneGeometryTest.kt` (SC3) |
| BR-3 giữ để kích hoạt | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:263`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:145` | (thử trên máy thật, SC1, SC2) |
| BR-4 chạm thường bị chặn | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/TriggerZoneService.kt:79` (mặc định hẹp ở `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/ZoneGeometry.kt:36`) | — |
| BR-5 tắt/bật tiện ích | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:28`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:33`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CirclePlugin.kt:38` | — |
| Ô Cài đặt nhanh (kích hoạt thay vùng) | `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/CaptureTileService.kt:12`, `plugins/circlesearch/src/main/java/com/personalextension/circlesearch/MainActivity.kt:118` | — |

## Câu hỏi mở
- [ ] Vùng ở mép có tranh với cử chỉ Back và thanh bên thông minh của ColorOS không (notes §4 mục 4c).
- [ ] ColorOS có tự tắt dịch vụ giữ vùng khi dọn nền không; nếu có thì cần cho phép chạy nền như Gmail.

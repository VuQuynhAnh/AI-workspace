# Cảnh báo quá tốc độ lên đồng hồ (học ý tưởng Fit3-Map, không đụng firmware)

> Spec: `specs/navigation/NAV-UC01.md` (BR-9 mới, BR-1, BR-7) · Trạng thái: đã code, chờ commit, CI, thử trên máy · Tạo: 2026-12-21

## Yêu cầu

Fit3-Map (app của bên thứ ba cho Samsung Galaxy Fit3) cảnh báo quá tốc độ bằng GPS + giới hạn tốc độ OSM. Band 11
không cài được app đồng hồ, nhưng nhận thông báo: lấy ý tưởng cảnh báo, phát thành thông báo để đồng hồ rung.

User chốt 2026-12-21: chỉ làm cảnh báo tốc độ bằng GPS (không làm chuyển cuộc gọi Zalo/Messenger); giới hạn là
**ngưỡng tự đặt**, không gửi vị trí ra ngoài (không dùng máy chủ OSM).

## Quy tắc (mặc định tự chọn, ghi vào spec)

- Ngưỡng: Tắt (mặc định), 40, 50, 60, 70, 80, 90, 100, 120 km/h.
- Chỉ chạy khi Google Maps đang dẫn đường (có thông báo dẫn đường), chuyển chỉ dẫn bật, có quyền vị trí.
- Vượt ngưỡng (lớn hơn hẳn) 3 lần đọc GPS liên tiếp (~3 giây) mới báo: tránh nhảy số GPS.
- Đang quá tốc độ: nhắc lại sau mỗi 60 giây. Giảm xuống dưới ngưỡng − 5 km/h thì lần vượt sau báo ngay (sau 3 lần
  đọc); dao động quanh ngưỡng không báo lặp.
- Lần đọc không có tốc độ hoặc sai số tốc độ > 2,5 m/s bị bỏ qua.
- Thông báo kênh riêng "Cảnh báo tốc độ": tiêu đề "Quá tốc độ: 62 km/h", dòng dưới "Giới hạn 60 km/h"; không
  ký tự đặc biệt (Band hiện phông khác nhau); id mới mỗi lần, gỡ cảnh báo trước, tự biến mất sau 30 giây.
- Không có thông báo dẫn đường quá 5 phút (Maps bị giết mà không gỡ thông báo) thì tự thôi đọc GPS.
- Vị trí chỉ dùng trong bộ nhớ, không lưu, không ghi log, không gửi đi.

## Kỹ thuật

- Đọc GPS ngay trong `NavListenerService` (hệ thống nối dịch vụ này như dịch vụ tiền cảnh) bằng
  `LocationManager.GPS_PROVIDER` mỗi giây; cần `ACCESS_FINE_LOCATION` + `ACCESS_BACKGROUND_LOCATION`
  ("Luôn cho phép"), vì app không hiện màn hình nào khi đang lái. Không thêm dịch vụ tiền cảnh mới.
- Rủi ro: ColorOS có thể bóp GPS của app nền → thử trên máy; nếu không chạy thì cân nhắc dịch vụ tiền cảnh loại
  location (hỏi lại user).

## Việc

- [x] `SpeedRules` (logic thuần) + `SpeedRulesTest`.
- [x] `SpeedWatch`: bật/tắt GPS theo dẫn đường, gọi `SpeedRules`, phát cảnh báo.
- [x] `RelayNotify`: kênh và thông báo cảnh báo tốc độ.
- [x] `NavSettings.speedLimit`; manifest quyền vị trí.
- [x] `NavListenerService`: bật khi có chỉ dẫn, tắt khi kết thúc / tắt chuyển / tắt tiện ích.
- [x] `MainActivity`: khối Cảnh báo quá tốc độ (ngưỡng, xin quyền vị trí hai bước, trạng thái, tốc độ gần nhất,
  nút Thử cảnh báo).
- [x] Spec NAV-UC01 BR-9, SC9–SC12; ARCHITECTURE bẫy; `check-docs`.
- [x] Commit `85fdd00`, mốc commit NAV-UC01, ARCHITECTURE.
- [ ] CI, thử trên máy (ColorOS có bóp GPS nền không, Band 11 có rung không).

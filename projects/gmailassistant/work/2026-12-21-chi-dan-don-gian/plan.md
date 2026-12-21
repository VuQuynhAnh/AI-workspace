# Chỉ dẫn trên đồng hồ đơn giản: "200 m rẽ trái"

> Spec: `specs/navigation/NAV-UC01.md` (BR-3, BR-5 đổi; BR-8 bỏ; SC1, SC5, SC6, SC8 đổi/bỏ) · Trạng thái: đã code, chờ commit, CI, thử trên máy · Tạo: 2026-12-21

## Yêu cầu

User (2026-12-21): đồng hồ không vẽ được như các app chỉ đường có sẵn thì làm thông báo đơn giản nhất, chữ to, kiểu
"20 m… rẽ trái"; không cần thanh tiến độ.

## Quy tắc mới

- Tiêu đề (dòng chữ to nhất trên đồng hồ) là khoảng cách + hành động ngắn: **200 m rẽ trái**. Hành động đoán từ câu
  chỉ dẫn của Maps (tiếng Việt / tiếng Anh): rẽ trái, rẽ phải, chếch trái, chếch phải, đi thẳng, quay đầu, vòng xuyến,
  tới nơi. Không đoán được thì dùng nguyên câu của Maps.
- Không có khoảng cách thì tiêu đề chỉ là hành động ("Tới nơi").
- Bỏ mũi tên chữ, thanh tiến độ và hai mục chọn kiểu trên màn tiện ích (BR-8 bỏ hẳn). Cỡ chữ do đồng hồ quyết định,
  app chỉ làm tiêu đề thật ngắn để vừa một dòng chữ to.
- Dòng dưới (user chọn 2026-12-21): giữ câu đầy đủ của Maps, chữ nhỏ, để thấy tên đường, lối ra vòng xuyến; câu chỉ
  có đúng hành động ("Rẽ phải") hay không đoán được hướng thì không có dòng dưới.
- Thử cho đồng hồ: một mẫu "200 m rẽ trái" sau 8 giây (không còn ba kiểu để so).
- Không đổi: khi nào báo (mốc 1 km / 500 / 200 / 50 m), cảnh báo tốc độ, kênh, id mới mỗi lần.

## Việc

- [x] `NavParser`: bỏ `ArrowStyle`, `BarStyle`, `progressBar`; `Turn` mang chữ hành động; `content(step)`.
- [x] `NavParserTest`: test mới trước (SC1, SC5, không khoảng cách, không đoán được), bỏ test mũi tên, thanh.
- [x] `NavSettings`: bỏ `arrowStyle`, `barStyle` (khoá cũ trong máy bỏ qua, không đọc).
- [x] `NavListenerService`, `MainActivity`: gọi `content(step)`; bỏ khối Hiển thị trên đồng hồ; Thử một mẫu; câu mô tả.
- [x] Spec NAV-UC01, README, ARCHITECTURE; `check-docs`.
- [x] Commit `26732b9`, mốc commit NAV-UC01, ARCHITECTURE.
- [ ] CI, thử trên Band 11.

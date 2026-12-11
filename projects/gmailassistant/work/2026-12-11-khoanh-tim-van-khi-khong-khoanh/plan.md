# Plan: Khoanh tìm thỉnh thoảng văng khi không khoanh mà bấm gửi

> Spec: `specs/search/CTS-UC01.md` (BR-3, BR-4, SC3). Cập nhật: 2026-12-11. Phản hồi của user: "thỉnh thoảng nếu không khoanh thì bị văng app". Chưa có log từ máy.

## Phân tích (đọc code ở commit `71d8ada`)
Không khoanh thì `send()` / `copyAndOpen()` ghi **cả ảnh màn hình** ra PNG (`ShareTargets.kt:65-67`); có khoanh thì chỉ ghi vùng nhỏ. Mọi lỗi `Exception` trong hai hàm đã được bắt, nên lỗi văng không đến từ đó. Còn ba khả năng:

1. **Treo luồng giao diện (nghi phạm chính).** Mã hoá PNG cả màn hình (Find X5 Pro 1440x3216 ≈ 4,6 triệu điểm ảnh) chạy trên luồng giao diện (`SelectActivity.kt:143`, `:119`). Màn nhiều ảnh, nhiều chi tiết thì nén lâu: màn hình đứng, không phản hồi; lâu quá thì Android đóng app ("không phản hồi"). Vùng khoanh nhỏ nén nhanh nên ít gặp. Điều này khớp với "thỉnh thoảng".
2. **Bấm lại trong lúc đứng.** Thấy không có gì xảy ra nên người dùng bấm thêm. Lần bấm sau chạy khi lần đầu vừa xong: `write()` xoá file ảnh lần đầu vừa gửi (`ShareTargets.kt:64`) rồi mở thêm một màn Lens/Gemini. Màn đầu không đọc được ảnh nên app Google có thể báo lỗi hoặc đóng.
3. **Hết bộ nhớ** (`OutOfMemoryError` là `Error`, không phải `Exception`): `catch (e: Exception)` không bắt được nên app bị đóng.

Cách phân biệt trên máy: (3) để lại bản ghi ở thẻ **Lỗi gần nhất** (APP-UC02). (1) không để lại bản ghi, có thể hiện hộp thoại "không phản hồi". (2) là app Google đóng, Personal Extension không đóng.

## Làm
- [x] `SelectActivity`: ghi ảnh (cắt + nén PNG) trên **luồng nền**, xong mới quay về luồng giao diện để mở app tìm. Trong lúc ghi: câu nhắc "Đang chuẩn bị ảnh…", các nút gửi không nhận bấm, bỏ qua lần bấm thứ hai. Màn đã đóng (`isFinishing`/`isDestroyed`) khi ghi xong thì không mở gì.
- [x] Bắt cả `OutOfMemoryError` khi ghi ảnh: báo "Không đủ bộ nhớ để gửi ảnh", không đóng app.
- [x] Câu nhắc màn khoanh: "Khoanh quanh thứ cần tìm, hoặc bấm nút dưới để tìm cả màn hình" (để biết bấm thẳng là gửi cả màn hình).
- [x] Spec CTS-UC01: BR-3 thêm "đang chuẩn bị ảnh thì nút không nhận bấm lần hai"; BR-5 thêm lỗi thiếu bộ nhớ; sửa SC3 cho khớp code (nét quá nhỏ: báo "Khoanh rộng hơn"; bấm nút thì gửi cả màn hình); thêm SC7 (không khoanh, bấm Lens hai lần nhanh → chỉ mở một lần, cả màn hình). Cập nhật bảng Cài đặt (`file:line` mới).
- [x] ARCHITECTURE: bẫy mới "nén ảnh cả màn hình trên luồng giao diện làm app không phản hồi". `ARCHITECTURE.md` vượt 15 KB nên tách luồng chụp và bẫy Khoanh tìm sang `ARCHITECTURE-SEARCH.md` (bẫy 8 là bẫy mới).
- [x] Commit `f832040`, đẩy `main`, CI xanh: bản 0.2.46. - [ ] User thử trên máy (SC3, SC7).

## Không đổi
Vẫn gửi PNG, không đổi định dạng (JPEG nén nhanh, nhẹ hơn nhưng là thay đổi hành vi, chỉ làm nếu user muốn).

## Rủi ro
Chưa có log nên chưa xác nhận chắc nguyên nhân. Nếu bản mới vẫn văng thì cần bản ghi ở thẻ Lỗi gần nhất.

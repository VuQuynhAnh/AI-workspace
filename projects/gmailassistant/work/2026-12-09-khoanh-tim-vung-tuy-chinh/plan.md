# Plan: sửa crash Khoanh tìm, vùng kích hoạt tuỳ hình dạng và vị trí, chỉnh cỡ ô ngày

> Spec: `specs/search/CTS-UC01.md`, `specs/search/CTS-UC02.md`, `specs/calendar/CAL-UC03.md`, mới `specs/app/APP-UC02.md`.
> Cập nhật: 2026-12-09. Phản hồi của user sau khi thử bản 0.2.22 trên Find X5 Pro.

## Mục tiêu
1. Bấm "Bắt đầu" trên hộp thoại chụp làm app crash ("Personal Extension tiếp tục dừng"): tìm đúng nguyên nhân và hết crash.
2. Vùng kích hoạt tuỳ chỉnh nhiều hơn: đặt ở bất kỳ đâu (kể cả quanh camera), hình tròn, bầu dục, dải, chữ nhật bo góc; kéo thả để đặt.
3. Ô ngày Lịch âm 1x1 chỉnh được cỡ cho khớp icon trên máy.

## 1. Crash sau "Bắt đầu" (CTS-UC01/BR-1, BR-5)
Nghi phạm (chưa có log, chưa xác nhận):
- `CaptureService.kt:37`: Android từ chối `startForeground` loại mediaProjection → code bắt lỗi rồi `stopSelf`.
  Dịch vụ khởi động bằng `startForegroundService` mà dừng trước khi chạy nổi là Android đóng app.
- `ConsentActivity.kt:22`: `startForegroundService` không bắt lỗi.

Làm:
- [x] **Ghi lỗi gần nhất** (app chủ, APP-UC02): crash thì lưu giờ, phiên bản, stack trace (tối đa 8 KB) vào bộ nhớ riêng; tab Cài đặt có thẻ "Lỗi gần nhất" với nút Chép, Xoá. Chỉ stack trace, không gửi đi đâu.
- [x] `CaptureService`: khai thêm loại `shortService` (Android 14+, không cần quyền). `startForeground` mediaProjection bị từ chối thì chạy nổi bằng `shortService` rồi mới dừng (không crash) và báo **lý do thật** (tên lỗi + câu của Android).
- [x] `ConsentActivity`: bắt lỗi khi khởi động dịch vụ chụp, báo lý do.
- [x] Có log từ máy → sửa đúng nguyên nhân gốc: màn khoanh gọi `window.insetsController` trước `setContentView` (0.2.25); dịch vụ chụp chuyển sang `startService` (0.2.24).

## 2. Vùng kích hoạt tuỳ chỉnh (CTS-UC02/BR-2, BR-4 đổi)
- [x] `ZoneConfig` mới: **hình** (Dải bo tròn, Tròn, Bầu dục, Chữ nhật bo góc), **tâm X, Y** theo phần vạn màn hình (đặt tự do, không bắt sát mép), **rộng 12–400dp, cao 12–600dp** (Tròn: rộng = cao), độ hiện 0–100%, giữ 2–6 giây.
- [x] Chuyển cài đặt cũ (mép trái/phải + vị trí dọc) sang dạng mới, không mất cài đặt.
- [x] Mẫu đặt nhanh: **Mép phải**, **Mép trái**, **Quanh camera** (hình tròn ôm lỗ camera, tính từ vùng khuyết màn hình; máy không có vùng khuyết thì giữa mép trên).
- [x] **Màn đặt vùng** (bấm "Đặt vùng trên màn hình"): vùng hiện đè lên màn hình thật; kéo để dời, kéo nút góc để đổi cỡ, chọn hình, Quanh camera, Lưu / Huỷ.
- [x] `ZoneView` vẽ theo hình; tiến trình giữ vẽ thành viền chạy quanh hình.
- [x] Logic thuần có test: đặt vùng theo tâm và kẹp trong màn hình, mẫu Quanh camera từ khung vùng khuyết, chuyển cài đặt cũ.
- [x] Màn Khoanh tìm: thay "Mép Trái/Phải + vị trí dọc" bằng nút Đặt vùng, chọn hình, mẫu đặt nhanh, thanh trượt cỡ.

**Rủi ro lớn, cần thử trên máy:** vùng nổi của app (loại `TYPE_APPLICATION_OVERLAY`) nằm **dưới thanh trạng thái**. Lỗ camera nằm trong thanh trạng thái, nên vùng "Quanh camera" có thể **không nhận chạm** (chạm đi vào thanh trạng thái), trừ app toàn màn hình. Màn đặt vùng sẽ cảnh báo khi vùng chồng lên thanh trạng thái.
Nếu thử trên máy thấy không nhận chạm thì chỉ còn cách dùng dịch vụ Trợ năng (cửa sổ Trợ năng nằm trên thanh trạng thái). Đó là quyết định riêng của user (quyền mạnh, dùng Trợ năng cho việc không phải trợ năng), không làm ở bước này.

Cũng vì là cửa sổ chữ nhật: góc ngoài hình tròn/bầu dục vẫn chặn chạm xuống app bên dưới (CTS-UC02/BR-4).

## 3. Cỡ ô ngày 1x1 (CAL-UC03 thêm BR)
- [x] Tab Cài đặt của Lịch âm: thanh "Cỡ ô ngày" 40–72dp (mặc định 56), áp ngay cho mọi ô ngày.
- [x] Android 12+ đổi cỡ bằng `RemoteViews.setViewLayoutWidth/Height`; Android 8–11 giữ 56dp (thanh trượt ẩn). Máy đích Android 14/15 nên dùng được.

## 4. Tài liệu, kiểm tra
- [x] Spec: CTS-UC01 (BR-5 câu lỗi), CTS-UC02 (BR-2, BR-4, SC mới), CAL-UC03, APP-UC02 mới; ARCHITECTURE (bẫy FGS shortService, thanh trạng thái che vùng nổi), README, glossary.
- [x] Push → CI xanh (bản 0.2.23, commit `18ee9cc`).
- [x] User thử trên máy: khoanh tìm chạy được từ 0.2.25.
- [ ] User thử cỡ ô ngày 1x1.

## 5. Đổi sau khi thử trên máy (user chốt 2026-12-09)
- [x] Vị trí bằng toạ độ: ô Cách trái, Cách trên, Rộng, Cao (dp); đổi cỡ giữ góc trên trái; nút Xoay (CTS-UC02/BR-2, SC4–SC7).
- [x] Chỉ còn hình Thanh dài, Chữ nhật; gỡ tròn, bầu dục, Quanh camera, toạ độ tính từ mép phải, cảnh báo thanh trạng thái.
- [x] Giữ trong 1–6 giây (CTS-UC02/BR-3, SC8). Màn khoanh bỏ nút Khoanh lại (CTS-UC01/BR-2, BR-3).
- [x] Spec CTS-UC01, CTS-UC02, ARCHITECTURE (bẫy 11, 16, 17), glossary, README; `check-docs` sạch.

## 6. Căn giữa, tiến trình, Gemini (user chốt 2026-12-09)
- [x] Nút Căn giữa: cách trái bằng cách phải, giữ cách trên (CTS-UC02/BR-2, SC10).
- [x] Tiến trình giữ chạy từ trái sang phải (CTS-UC02/BR-3).
- [x] Gemini: tìm màn nhận ảnh ở app Gemini rồi app Google; không có thì chép ảnh và mở Gemini để dán. Logic ở `ShareRoute` có test (CTS-UC01/BR-3, SC4–SC6).
- [x] Hộp thoại "chia sẻ màn hình" của Android giữ nguyên (user chọn).
- [x] Push → CI xanh (bản 0.2.31, commit `b9f1098`). Spec CTS-UC01, CTS-UC02, ARCHITECTURE, README; `check-docs` sạch.
- [ ] User thử trên máy: Căn giữa, hướng tiến trình, nút Gemini.

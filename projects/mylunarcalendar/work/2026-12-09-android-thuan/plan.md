# App Android thuần, bỏ web/server

## Yêu cầu (user, 2026-12-09)
App đang trắng màn (webview). Không còn AI nên chuyển sang app Android thuần, không webview.

User chốt:
- Xoá `web/`, `server/`, `shared/` và khung npm; repo chỉ còn Android. Service Render user tự xoá.
- Giao diện bằng View của SDK chuẩn, không thêm thư viện.

## Cách làm
- [x] Màn hình app (Kotlin, View tự dựng trong code, cùng kiểu `SetupActivity` cũ):
  - Thanh 3 tab dưới: Lịch / Tiện ích / Cài đặt; mở app luôn vào Lịch hôm nay, mở từ ô widget thì vào ngày đó.
  - Lịch: ‹ tiêu đề › , chạm tiêu đề mở hộp chọn năm (1900–2100) + 12 tháng + "Hôm nay"; "Về hôm nay"; lưới 7 × 6 cùng bộ màu với widget; vuốt ngang chuyển tháng; chi tiết ngày (thứ, ngày dương, ngày âm kèm năm can chi, ngày lễ, can chi ngày/tháng, tiết khí).
  - Tiện ích: đổi Dương ⇄ Âm (nút đảo chiều; dương chọn bằng lịch của Android; âm nhập ngày/tháng/năm + tháng nhuận); "Xem trên lịch".
  - Cài đặt: Sáng / Tối / Theo hệ thống (áp ngay cả app và widget), "Thêm widget ra màn hình chính", "Kiểm tra cập nhật".
  - Bỏ menu ⋮ (đã đưa vào Cài đặt).
- [x] Logic tách khỏi giao diện để test JUnit: chữ chi tiết ngày, đổi ngày (`DayText`, `DateConvert`).
- [x] Xoá `MainActivity` webview, `WebScreen`, `SetupActivity`; dọn dữ liệu webview bản cũ (localStorage có ngày sinh, địa chỉ web đã lưu) một lần.
- [x] `lunar-cases.json` chuyển vào `android/app/src/test/resources/`; CI bỏ đường dẫn `shared/`.
- [x] Xoá `web/`, `server/`, `shared/`, `package.json`, `package-lock.json`, `tsconfig.base.json`, `.nvmrc`.
- [x] Tài liệu: CAL-UC01, CAL-UC02, ARCHITECTURE, README, CLAUDE.md dự án và gốc, glossary.

## Spec đổi
- CAL-UC01: BR-5, BR-7, BR-10, BR-12, BR-13, BR-14 viết lại cho app thuần; bỏ phần web; scenario theo app.
- CAL-UC02: BR-2, BR-3, BR-4 theo app thuần.

## Rủi ro
- Máy dev không có JDK/Android SDK và không gọi được API GitHub: code chỉ được biên dịch, test ở GitHub Actions sau khi push. Lỗi biên dịch chỉ lộ ở đó.
- Giao diện chưa thử trên máy thật.
- Trắng màn ở bản webview: không điều tra tiếp vì bỏ webview.

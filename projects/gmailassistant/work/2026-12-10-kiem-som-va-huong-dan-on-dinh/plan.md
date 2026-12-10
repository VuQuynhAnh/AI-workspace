# Plan — Kiểm sớm khi bật màn hình / có mạng lại, hướng dẫn bỏ hạn 7 ngày và tối ưu khi ngủ (Gmail Assistant)

> Nguồn: user 2026-12-10 "làm mục 1, 3 và 4" (đề xuất cải thiện nhận thông báo đều đặn). Spec: NTF-UC01 (BR-14 mới, SC19, SC20), NTF-UC02 (BR-8 hướng dẫn).

## Việc

1. **Bỏ hạn 7 ngày của quyền Google (README):** chế độ Testing làm quyền hết hạn sau 7 ngày (Google: "Manage App Audience"); Publish app sang In production thì hết hạn này không còn, đổi lại có màn "Google chưa xác minh ứng dụng này" và trần 100 người dùng. Nút Publish từng bị khoá với câu "must complete your configuration on the Branding page" — nhiều người cùng gặp (diễn đàn Google, 10/2026), chưa có cách sửa chính thức. README: đưa Publish lên thành bước nên làm, ghi cách thử và cách sống tạm với Testing.
2. **Kiểm sớm (chỉ khi dịch vụ nền đang chạy, tức cách chạy Ưu tiên thông báo chính xác trong giờ thông báo):**
   - bật màn hình mà lần kiểm cuối đã cách ≥ 30 giây → kiểm ngay;
   - có mạng (mạng mặc định mới) mà lần kiểm gần nhất có lỗi mạng (`no_net`, `io_*`) và đã cách ≥ 10 giây → kiểm ngay;
   - lần kiểm sớm thay lượt chu kỳ: chu kỳ tính lại từ lần đó, không chạy chồng (vòng lặp của dịch vụ nhận tín hiệu qua kênh, không gọi kiểm song song).
   - Cách chạy Ưu tiên tối ưu pin không có: Android 8+ không cho đăng ký nhận bật màn hình trong manifest, mà process lúc đó thường không sống.
3. **Hướng dẫn ColorOS:** bước "Giữ app chạy nền" thêm: tắt Pin → Cài đặt khác → Tối ưu hoá chế độ chờ khi ngủ (cắt mạng, đóng băng app khi máy đoán đang ngủ).

## File

- [x] `SyncRules.kt`: `checkOnScreenOn`, `isNetworkError`, `checkOnNetwork`; test `SyncRulesTest.kt` (SC19, SC20).
- [x] `RunSummary.kt`: `hasNetworkError`, nhãn nguồn kích hoạt `screen_on`, `network`; test `RunSummaryTest.kt`.
- [x] `DayService.kt`: nhận bật màn hình, theo dõi mạng, vòng lặp chờ tín hiệu.
- [x] `ui/GuideTab.kt` bước 4.
- [x] README (OAuth, nhật ký đo: cột `trigger` có thêm `screen_on`, `network`), spec NTF-UC01, NTF-UC02.

## Rủi ro

- Bật màn hình nhiều lần → tối đa một lần kiểm mỗi 30 giây; mạng chập chờn → tối đa một lần mỗi 10 giây và chỉ khi lần trước lỗi mạng.
- Không build được trên máy dev; CI build.

## Kiểm tra

- [ ] CI xanh.
- [x] `node tools/check-docs.mjs`: 0 lỗi; 3 cảnh báo mốc commit ARCHITECTURE-GMAIL (số dòng đã ánh xạ lại), cập nhật sau khi commit repo con.
- [ ] Trên máy: tắt màn hình > 30 giây, gửi thư, bật màn hình → thông báo tới trong vài giây; tắt Wi-Fi/4G qua một lượt kiểm rồi bật lại → kiểm ngay.

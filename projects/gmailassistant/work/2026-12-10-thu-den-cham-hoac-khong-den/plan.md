# Plan — Thư báo chậm hoặc không báo (Gmail Assistant)

> Nguồn: user báo 2026-12-10 "không nhận được, nhận rất chậm". Chẩn đoán từ đọc code (bản `bfb9c34`), **chưa có nhật ký máy thật** để xác nhận.
> Repo: `repos/gmailassistant/` (nhánh `main`). Spec: NTF-UC01 (BR-13).

## Chẩn đoán

Mặc định là chế độ B (dịch vụ nền) chu kỳ 1 phút, nên lúc khoẻ thư phải tới trong khoảng 1 phút. Chậm hàng chục phút hoặc mất hẳn khớp với hai chỗ code để vòng kiểm **đứng im mà không tự gỡ**:

1. **Lấy token không có giới hạn thời gian.** `GoogleAuth.silentToken` chờ Play services (`authorize(...).await()`, `GoogleAuth.kt:49`) không có timeout. Play services treo (hay gặp trên ROM CN khi Play services bị hạn chế chạy nền) thì lần kiểm treo mãi, giữ khoá `CheckRunner` (`CheckRunner.kt:58`): mọi lần sau chỉ ghi `busy`, không kiểm. HTTP thì có `callTimeout` 12 giây, chỉ bước token là không.
2. **Báo thức dự phòng chỉ hỏi "dịch vụ còn sống không", không hỏi "còn kiểm không".** Khi dịch vụ còn (`DayService.running`) nhưng vòng lặp đứng (treo ở mục 1, hoặc ColorOS thu wake lock / đóng băng process, nên `withTimeoutOrNull` ở `DayService.kt:110` đếm theo thời gian CPU thức và giãn ra rất lâu), báo thức dự phòng chỉ tự hẹn lại rồi thoát (`CheckReceiver.kt:52`). Bộ gác cũng vậy: hẹn báo thức 5 giây (`WatchdogWorker.kt:38`) → lại vào đúng nhánh đó. Kết quả: chỉ có thông báo "Lâu chưa kiểm được thư" sau 30 phút, không tự kiểm lại.

Nguyên nhân phụ cần loại trừ bằng nhật ký:

3. Chưa cấp **báo thức chính xác** (Android 14+ mặc định tắt): báo thức dự phòng và chế độ A thành báo thức không chính xác, khi Doze có thể dời hàng chục phút (sự kiện `inexact_alarm`).
4. ColorOS tắt sẵn thông báo nổi / màn khoá của kênh "Thư mới": thư có báo nhưng chỉ nằm im trong khay (cột `notified` > 0 mà user không thấy).

## Cần từ user

Thiết lập → **Xuất CSV** sau một lần thấy chậm. Dấu hiệu: chuỗi `busy` liên tiếp (mục 1); `gap_s` giữa các dòng `run` lớn hơn nhiều chu kỳ khi `screen=off` mà không có `service_stop` (mục 2); `inexact_alarm` (mục 3); `stale`.

## Việc (khi user đồng ý)

- [x] `GoogleAuth.kt`: `silentToken` giới hạn 15 giây; quá hạn → `Token.Failed("timeout")`, lần sau thử lại.
- [x] `CheckRunner.kt`: giới hạn cả lần kiểm của mỗi tài khoản (vd 60 giây) để khoá luôn được nhả kể cả khi một bước khác treo.
- [x] `SyncRules.kt`: hàm thuần `serviceStalled(lastRunAt, nowMs, intervalMs)` = đã quá chu kỳ + 30 giây mà không có lần kiểm.
- [x] `CheckReceiver.kt`: dự phòng kêu, dịch vụ còn sống nhưng `serviceStalled` → ghi `service_stalled`, kiểm thay ngay trong báo thức (như chế độ A), rồi đặt lại dự phòng.
- [x] Test: `SyncRulesTest.kt` cho `serviceStalled` (vừa kiểm / quá hạn / chưa kiểm lần nào).
- [x] Spec NTF-UC01/BR-13 + scenario mới; `ARCHITECTURE-GMAIL.md` thêm bẫy "dịch vụ sống ≠ còn kiểm" và "token Play services không tự hết hạn chờ".

## Quy tắc nghiệp vụ đổi

- NTF-UC01/BR-13: dịch vụ nền còn chạy mà quá một chu kỳ cộng 30 giây chưa kiểm được thì báo thức dự phòng kiểm thay. Một bước kiểm treo không được chặn các lần kiểm sau.

## Rủi ro

- Không biên dịch được trên máy dev: lỗi chỉ lộ ở CI.
- Kiểm thay trong báo thức chạy trong `goAsync` (giới hạn thời gian broadcast): giữ ngân sách 40 giây có sẵn.
- Nếu nguyên nhân thật là ColorOS đóng băng process thì sửa này chỉ rút chậm từ "tới khi mở app" xuống "theo nhịp báo thức dự phòng" (Doze giới hạn báo thức allow-while-idle); hết hẳn phải nhờ cài đặt chạy nền trên máy.

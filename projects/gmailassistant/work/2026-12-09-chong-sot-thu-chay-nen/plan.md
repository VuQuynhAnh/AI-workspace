# Plan — Chống sót thư và tự hồi phục chạy nền (Gmail Assistant)

> Nguồn: đối chiếu bộ 50 câu kiểm tra hệ thống với code (2026-12-09); user đồng ý sửa 6 lỗ hổng.
> Repo: `repos/gmailassistant/` (nhánh `main`, chưa commit). Spec: NTF-UC01, NTF-UC02.

## Việc

1. **Không mất thư khi chưa phát được thông báo** (câu 28, 33). Chưa cho phép thông báo hoặc kênh "Thư mới" / "Tin Chat mới" bị tắt → không xét thư/tin, không dời mốc; cho phép lại thì lần kiểm sau báo đủ. Mã kết quả mới `notify_off`.
2. **Thư vượt giới hạn và mốc hết hạn không bị bỏ im lặng** (câu 20, 41). Báo từng thư cho 20 thư **mới nhất** (trước đây 20 thư cũ nhất), phần còn lại một thông báo "Còn n thư mới khác". Đồng bộ lại mốc (Google trả 404) → thông báo trạng thái "Có thể đã bỏ lỡ thư".
3. **Báo khi lâu không kiểm được** (câu 36, 48). Trong giờ thông báo quá 30 phút không có lần kiểm: bộ gác phát thông báo trạng thái, cập nhật widget ("Lâu chưa kiểm được"); tab Tổng quan cảnh báo, nút Xử lý đặt lại lịch kiểm. Lần kiểm kế tiếp gỡ thông báo.
4. **Tự hồi phục sau Buộc dừng** (câu 8). Process khởi động lại mà lý do chết trước đó là người dùng dừng (`USER_REQUESTED`, `USER_STOPPED`) → đặt lại chuỗi kiểm sau 5 giây.
5. **Giãn lần thử khi Google giới hạn / lỗi máy chủ** (câu 12, 45). 429, 5xx, 403 `rateLimitExceeded` / `userRateLimitExceeded`: lần tự kiểm sau của nguồn đó (Gmail, Chat riêng) chờ 2, 4, 8, 16, tối đa 30 phút; theo `Retry-After` nếu Google gửi (không quá 30 phút). Bấm tay bỏ qua giãn. Kiểm được bình thường thì về chu kỳ cũ. Mã kết quả `backoff`.
6. **Cảnh báo quyền còn thiếu** (câu 32, 33). Tổng quan cảnh báo "Chưa bỏ tối ưu pin", "Kênh thông báo … đang tắt" (nút mở đúng kênh). Kênh Thư mới tắt tính như chưa cho thông báo (chấm tổng đỏ).

## File

- [x] `SyncRules.kt` (mới, logic thuần có test): giới hạn và phần vượt, nhận lỗi giới hạn, thời gian giãn, bỏ qua khi đang giãn, lâu không kiểm được, người dùng dừng app.
- [x] `CheckRunner.kt`: chặn khi kênh tắt, 20 thư mới nhất + phần vượt, thông báo đồng bộ lại, giãn lần thử Gmail/Chat, gỡ thông báo lâu không kiểm.
- [x] `GmailApi.kt`, `ChatApi.kt`: `HttpError.retryAfterMs` từ header `Retry-After`.
- [x] `Notifier.kt`: `channelOn`, `moreMails`, `resynced`, `stale` / `cancelStale`, `channelSettingsIntent(channel)`.
- [x] `Prefs.kt`: trạng thái giãn theo nguồn; xoá khi xoá tài khoản.
- [x] `RunSummary.kt` (`ResultText`): mã `notify_off`, `backoff`, 403 giới hạn tần suất → `http_429`, chú thích, tiêu đề widget "Lâu chưa kiểm được".
- [x] `RunLog.kt`: `recordExitReasons` trả về lý do mới; `GmailPlugin.kt`: đặt lại chuỗi sau khi bị dừng.
- [x] `WatchdogWorker.kt`: phát hiện lâu không kiểm được → thông báo + widget.
- [x] `StatusWidget.kt`, `ui/OverviewTab.kt`, `MainActivity.kt`: cảnh báo, nút đặt lại lịch kiểm, mở cài đặt đúng kênh.
- [x] Test: `SyncRulesTest.kt` (mới), `RunSummaryTest.kt`, `AdminBlockTest.kt`.
- [x] Spec NTF-UC01 (BR-7, BR-8, BR-11..13, SC11–SC15), NTF-UC02 (BR-1, BR-2, BR-4, SC8); glossary; README; ARCHITECTURE tách phần Gmail sang `ARCHITECTURE-GMAIL.md` (file chính chạm 15 KB), dò lại `file:line` bị lệch ở NTF-UC01/02, PLG-UC01.

## Quy tắc nghiệp vụ đổi

- NTF-UC01/BR-7: thêm "chưa phát được thông báo thì chưa xét, không dời mốc".
- NTF-UC01/BR-8: đồng bộ lại vẫn không báo dồn, nhưng phát một thông báo trạng thái "có thể đã bỏ lỡ thư".
- NTF-UC01/BR-11 (mới): giới hạn 20 thư/tài khoản/lần, báo thư mới nhất, phần vượt báo chung.
- NTF-UC01/BR-12 (mới): giãn lần thử.
- NTF-UC01/BR-13 (mới): tự hồi phục sau Buộc dừng, báo khi lâu không kiểm được.
- NTF-UC02/BR-1, BR-2, BR-4: cảnh báo, chấm tổng, widget.

## Mặc định tự chọn

- Ngưỡng "lâu không kiểm được": 30 phút trong giờ thông báo (chế độ A khi Doze có thể giãn ~10 phút là bình thường).
- Giãn: bắt đầu 2 phút, nhân đôi, tối đa 30 phút.
- "Chưa bỏ tối ưu pin" chỉ là cảnh báo, không làm chấm tổng đỏ (app vẫn chạy được, chỉ kém tin cậy hơn).

## Rủi ro

- Không biên dịch được trên máy dev: lỗi chỉ lộ ở CI khi push.
- ColorOS dọn đa nhiệm có thể ghi lý do `OTHER` chứ không phải `USER_REQUESTED` → mục 4 không bắt được; lưới an toàn là mục 3.
- Bộ gác (WorkManager) cũng có thể bị ColorOS đóng băng → không phát được thông báo "lâu không kiểm"; tab Tổng quan vẫn cảnh báo khi mở app.

## Kiểm tra

- [x] CI: `testReleaseUnitTest`, `assembleRelease` xanh ở commit `4034520`, phát hành bản 0.2.35 (CI ghi README ở `97ae988`).
- [x] `node tools/check-docs.mjs`.
- [ ] Trên máy: tắt kênh Thư mới rồi gửi thư → bật lại → thư được báo; Buộc dừng rồi mở app → lần kiểm chạy lại trong vài giây; để máy nằm yên > 30 phút trong giờ.

# Plan — Tự kiểm ổn định hơn, không máy chủ (Gmail Assistant)

> Nguồn: hỏi đáp 2026-12-10. User đặt thứ tự ưu tiên **ổn định > free > pin > nhẹ máy**, không gắn thẻ, nên không dùng đẩy tin (Pub/Sub bắt tài khoản thanh toán); chọn hướng B: giữ tự kiểm, làm cho ổn định nhất có thể.
> Repo: `repos/gmailassistant/` (nhánh `main`). Spec: NTF-UC01, NTF-UC02.

## Việc

1. **Mặc định ưu tiên ổn định.** Người chưa tự chọn: cách chạy nền mặc định là **Ưu tiên thông báo chính xác** (chế độ B, dịch vụ nền trong giờ thông báo) thay cho Ưu tiên tối ưu pin; chu kỳ mặc định **1 phút** thay cho 2 phút. Người đã chọn giữ nguyên lựa chọn.
2. **Kiểm song song các tài khoản.** Mỗi lần kiểm hỏi mọi tài khoản cùng lúc (trong mỗi tài khoản vẫn Gmail trước, Chat sau), thay cho lần lượt. Với 5 tài khoản, lần kiểm dài bằng tài khoản chậm nhất chứ không bằng tổng; tài khoản cuối danh sách không còn bị bỏ (`skip_time`) chỉ vì các tài khoản đầu chậm.

Không đổi: chu kỳ chỉ 1 hoặc 2 phút (không có 30 giây); giờ thông báo, lọc, giãn lần thử, bộ gác.

## File

- [x] `Prefs.kt`: mặc định `mode` = `MODE_DAY_SERVICE`, `dayMinutes` = 1 (chỉ áp khi chưa lưu).
- [x] `SeenIds.kt`: an toàn khi nhiều tài khoản cùng ghi (`add`, `contains`, `serialize`, `size` đồng bộ).
- [x] `CheckRunner.kt`: kiểm các tài khoản song song (`coroutineScope` + `async`), gom kết quả theo đúng thứ tự tài khoản cho nhật ký; ngân sách thời gian tính cho từng tài khoản (Chat bỏ khi tài khoản đó đã quá ngân sách). `Prefs.saveSeen` khoá theo danh sách để bản cũ không đè bản mới; lưu thêm một lần sau khi mọi tài khoản xong.
- [x] Test: `SeenIdsTest.kt` (nhiều luồng cùng thêm, mỗi id chỉ nhận một lần).
- [x] Spec NTF-UC01 (BR-1 mặc định 1 phút; BR-9 các tài khoản kiểm song song), NTF-UC02 (BR-10 mặc định Ưu tiên thông báo chính xác); `ARCHITECTURE-GMAIL.md`; README nếu có nêu mặc định.

## Quy tắc nghiệp vụ đổi

- NTF-UC01/BR-1: chưa chọn chu kỳ thì 1 phút.
- NTF-UC01/BR-9: thêm "các tài khoản được kiểm cùng lúc; tài khoản chậm không làm trễ tài khoản khác".
- NTF-UC02/BR-10: chưa chọn cách chạy nền thì Ưu tiên thông báo chính xác.

## Mặc định tự chọn

- Không giới hạn số tài khoản chạy song song: số tài khoản do người dùng thêm tay, thường ≤ 5; HTTP/2 dùng chung kết nối.
- Phần Chat trong một tài khoản vẫn đọc lần lượt từng phòng (tối đa 15 phòng × 3 request): song song thêm tầng này làm lần kiểm phức tạp, để sau nếu nhật ký cho thấy Chat chậm.

## Rủi ro

- Không biên dịch được trên máy dev: lỗi chỉ lộ ở CI khi push.
- Chế độ B có thông báo thường trực và tốn pin hơn chế độ A (đúng thứ tự ưu tiên user đặt). ColorOS vẫn có thể giết dịch vụ: lưới an toàn là báo thức dự phòng (2 × chu kỳ + 1 phút) và bộ gác.
- Bật dịch vụ nền từ báo thức có thể bị từ chối: code đã có nhánh `fgs_denied` kiểm như chế độ A.

## Phần 2 — Hợp với thói quen vuốt app khỏi đa nhiệm, xử lý việc còn lại (2026-12-10)

User hay vuốt app khỏi đa nhiệm (không dùng Buộc dừng). Vuốt thì ColorOS thường giết process, kể cả dịch vụ nền; báo thức vẫn còn (khác Buộc dừng) nên app tự dậy được, nhưng trước đây phải chờ báo thức dự phòng 3 phút.

3. **Vuốt khỏi đa nhiệm → chạy lại sau ~5 giây.** `DayService.onTaskRemoved` đặt báo thức 5 giây: process bị giết thì báo thức bật lại dịch vụ; dịch vụ còn sống thì báo thức thấy đang chạy và bỏ qua.
4. **Báo thức dự phòng sát hơn:** chu kỳ + 30 giây (1 phút → 90 giây) thay cho 2 × chu kỳ + 1 phút (3 phút). Vòng lặp đặt lại báo thức này mỗi lượt nên lúc dịch vụ khoẻ nó không kêu; kêu trùng thì thấy dịch vụ đang chạy và bỏ qua.
5. **Chat đọc các phòng cùng lúc** (tối đa 5 phòng một lúc): tài khoản nhiều phòng không còn quá 40 giây rồi bị dời Chat sang lần sau.
6. **Hướng dẫn bước 4:** nói rõ hay vuốt app khỏi đa nhiệm thì nên khoá thẻ; không khoá app vẫn tự chạy lại sau vài giây.

Không giải được bằng code: ColorOS coi vuốt như Buộc dừng (huỷ cả báo thức) → app chỉ chạy lại khi mở app (đã có, BR-13); lưới an toàn là khoá thẻ.

- [x] `SyncRules.kt`: `backupDelayMs`, `TASK_REMOVED_DELAY_MS`; test `SyncRulesTest.kt`.
- [x] `DayService.kt`: báo thức dự phòng mới, `onTaskRemoved`.
- [x] `CheckRunner.kt`: Chat đọc phòng song song có giới hạn; tìm "mình là ai" trước vòng phòng.
- [x] `ui/GuideTab.kt`: câu bước 4.
- [x] Spec NTF-UC01 (BR-4, BR-7, BR-13, SC17, SC18), ARCHITECTURE-GMAIL (bẫy 6, 7), README.
- [x] Tự soát thêm: `CheckReceiver` đặt lại báo thức dự phòng khi dịch vụ còn sống (báo thức 5 giây thay chỗ dự phòng); ghi "đã báo" chỉ khi đọc xong cả tài khoản (lỗi có từ trước, chạy song song làm dễ lộ hơn).

## Kiểm tra

- [ ] CI: `testReleaseUnitTest`, `assembleRelease` xanh.
- [x] `node tools/check-docs.mjs`: 0 lỗi; 13 cảnh báo sha (file đổi sau commit `4034520`, dòng đã dò lại tay) hết khi commit và cập nhật sha.
- [ ] Trên máy: cài mới → tab Tài khoản hiện "Ưu tiên thông báo chính xác", "1 phút"; 5 tài khoản, nhật ký không còn `skip_time`; `duration_ms` của lần kiểm.

# PoC: đo khả năng chạy nền trên OPPO Find X8 (ColorOS 15 bản Trung Quốc)

Việc: 2026-12-08-poc-chay-nen · Spec: specs/notify/NTF-UC01.md (draft) · Repo: gmailassistant · Branch: main (commit đầu của repo)

## Bối cảnh
- Giai đoạn 1 (khả thi) kết luận: làm được không cần máy chủ, không tốn phí.
- Nhưng **không có tài liệu nào cho biết ColorOS 15 bản Trung Quốc để app chạy nền tới đâu**, và Doze của Android chỉ cho khoảng 7 báo thức while-idle mỗi giờ khi máy nằm yên.
- Vì vậy chưa chốt kiến trúc. PoC là một app tối giản, chạy 2–3 ngày trên chính máy của user để **đo**: chu kỳ thực tế, số lần bị dừng, pin, dữ liệu. Số đo quyết định kiến trúc ở Giai đoạn 2.
- Nghiệp vụ đã chốt: NTF-UC01 (khung giờ 06:30–22:00 kiểm 1–2 phút, ban đêm 30 phút; lọc tab; Chat theo cài đặt phòng; mỗi tin báo một lần).

## PoC phải trả lời
1. **Chế độ A (báo thức chính xác)** giữ được chu kỳ 1–2 phút ban ngày không, kể cả khi máy nằm yên trên bàn (Doze sâu)?
2. Nếu A không đạt, **chế độ B (dịch vụ nền ban ngày + giữ CPU thức)** có đạt không, và tốn thêm bao nhiêu pin?
3. ColorOS có dừng/đóng băng app không, **khi đã cấp đủ quyền**? Vuốt khỏi đa nhiệm có bị buộc dừng (mất mọi báo thức) không? Khởi động lại máy app có tự chạy lại không?
4. Lấy token Google **im lặng từ nền** (AuthorizationClient, không mở giao diện) có chạy suốt ≥ 24 giờ không?
5. Pin và dữ liệu di động thực tế mỗi ngày là bao nhiêu?
6. (Chỉ khi IT công ty đồng ý) Tìm tin Chat trên mọi phòng (`spaces/-`) có chạy với tài khoản công ty không, có bị quản trị viên chặn không?

## Phạm vi PoC
- **Có:** 1–2 tài khoản Gmail; chế độ A và B chuyển được trong app; lịch theo khung giờ; thông báo thư mới (lọc tab, bỏ thư đã đọc, không báo trùng ở mức đơn giản); nhật ký đo; màn tóm tắt; xuất CSV; nút mở các trang cài đặt quyền.
- **Không:** Room, nhiều màn hình, giao diện đẹp, cài đặt âm thanh/rung, đa tài khoản đầy đủ, Chat đầy đủ theo cài đặt phòng (chỉ thử gọi API). Phần nào giữ lại cho app thật sẽ viết lại theo kiến trúc chốt ở Giai đoạn 2.
- Nhật ký đo **không ghi** địa chỉ email, tiêu đề, người gửi, token: chỉ thời điểm, số đếm, mã lỗi, trạng thái máy.

## Việc user làm (trước hoặc song song)
- [ ] **Bước 0, không code:** trong cài đặt ColorOS, cấp cho Gmail, Google Chat, Google Play services: chạy nền đầy đủ, tự khởi động, không tối ưu pin, khoá ở đa nhiệm. Theo dõi 1–2 ngày xem thông báo của chính Gmail có ổn lên không. Chụp lại các màn cài đặt (tên menu thật trên máy) gửi lại để viết hướng dẫn.
- [ ] **Hỏi IT công ty:** app cá nhân chưa được Google xác minh có được đọc Gmail/Chat tài khoản công ty không. Chưa có câu trả lời thì PoC chỉ dùng Gmail cá nhân.
- [ ] ~~Tạo repo~~ đã có `VuQuynhAnh/GmailAssistant`; còn **thêm Secret** `ANDROID_KEYSTORE_PASSWORD` (mật khẩu tự đặt). Private vì app đọc thư; khoá ký không dùng mật khẩu công khai như app lịch âm.
- [ ] **Google Cloud** (hướng dẫn từng bước khi tới lúc):
  - Tạo project, bật Gmail API (bật Chat API chỉ khi IT đồng ý).
  - OAuth consent: External → In production (không để Testing: quyền hết hạn sau 7 ngày).
  - Tên app trên màn đồng ý đặt trung tính, không chứa "Google"/"Gmail".
  - Tạo OAuth client loại Android: package `app.gmailassistant` + SHA-1 lấy từ log CI.

## Thiết kế PoC

**Stack:** Kotlin, compileSdk/targetSdk 35 (khớp Android 15 của máy, để chịu đúng luật FGS của Android 15), minSdk 26, Jetpack Compose (1 màn hình), OkHttp (HTTP/2, gộp mọi request một lần kiểm trên một kết nối), Google Identity `AuthorizationClient`, WorkManager (chỉ cho bộ gác). Build ở GitHub Actions theo mẫu workflow Android của dự án lịch âm (Java 17, Gradle 8.11.1, AGP 8.7.3, Kotlin 2.1.0); cần bật AndroidX vì có Compose và WorkManager.

**Luồng một lần kiểm (chế độ A):**
1. Báo thức chính xác (`setExactAndAllowWhileIdle`) kêu, `CheckReceiver` nhận và gọi `goAsync()`.
2. **Đặt báo thức kế tiếp trước tiên**, theo khung giờ: chuỗi không đứt dù lần này bị giết giữa chừng.
3. Ghi trạng thái máy, rồi kiểm từng tài khoản (timeout tổng khoảng 9 giây):
   - lấy token im lặng;
   - gọi `history.list` (INBOX, `messageAdded`, từ historyId đã lưu);
   - có thư mới thì gọi `messages.get` (format=metadata, chỉ From/Subject + labelIds + internalDate);
   - lọc tab và UNREAD, chống trùng, phát thông báo.
4. Ghi một dòng nhật ký.

**Chế độ B:** lúc 06:30, báo thức khởi động `DayService` (FGS loại `specialUse`, có thông báo thường trực). Service giữ partial wake lock và tự lặp lần kiểm mỗi 1–2 phút. Lúc 22:00 nó tự dừng và trả về chuỗi báo thức 30 phút. Chỉ hợp lệ vì app không lên Play Store (đã chốt).

**Phục hồi:**
- `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, thay đổi quyền báo thức chính xác: đặt lại báo thức. Android 15 cấm khởi động FGS `dataSync` từ boot, nên đi qua báo thức.
- Bộ gác WorkManager mỗi 15 phút: lần kiểm cuối quá cũ thì đặt lại chuỗi và ghi nhật ký "chuỗi đứt".
- Lúc khởi động process, đọc `ActivityManager.getHistoricalProcessExitReasons` để ghi lý do process bị chết lần trước. Đây là cách đo ColorOS dừng app: buộc dừng, thiếu bộ nhớ, hay lý do của hãng.

**Nhật ký đo** (một dòng CSV mỗi lần kiểm, file trong bộ nhớ riêng của app):
- giờ dự kiến, giờ chạy, giờ xong, khoảng cách với lần trước;
- chế độ, nguồn kích hoạt (báo thức/service/gác/boot), khung giờ;
- màn hình bật/tắt, Doze sâu, Doze nhẹ, tiết kiệm pin, standby bucket;
- pin %, đang sạc, mạng (Wi-Fi/di động/không);
- kết quả từng tài khoản (ok/không mạng/lỗi quyền/HTTP xxx/timeout), số thư mới, số đã báo, độ trễ báo lớn nhất;
- byte nhận/gửi của app (TrafficStats).

## Checklist

### Repo và build
- [x] Khung dự án Android (`settings.gradle.kts`, `build.gradle.kts`, `app/build.gradle.kts`, `gradle.properties`) theo phiên bản ở trên, package `app.gmailassistant`
- [x] `.github/workflows/android.yml`: test, build APK release ký bằng khoá cố định (tạo một lần, mật khẩu từ Secret), **in SHA-1 của khoá ra log** để đăng ký OAuth client, đính APK vào Releases
- [x] `README.md`: cài APK, cấp quyền, chạy đo, xuất CSV

### Lịch và chạy nền
- [x] `CheckWindow.kt` — tính lần kiểm kế tiếp theo khung giờ (06:30–22:00: 1 hoặc 2 phút theo lựa chọn; còn lại 30 phút; qua nửa đêm) (NTF-UC01/BR-1)
- [x] `AlarmScheduler.kt` — đặt báo thức chính xác; không có quyền thì dùng `setAndAllowWhileIdle` và ghi nhật ký
- [x] `CheckReceiver.kt` — `goAsync`, đặt báo thức kế tiếp trước, chạy lần kiểm có timeout
- [x] `DayService.kt` — chế độ B: FGS `specialUse` + mô tả subtype, wake lock, vòng lặp, tự dừng lúc 22:00
- [x] `RecoveryReceiver.kt` — boot, cập nhật app, đổi quyền báo thức → đặt lại báo thức
- [x] `WatchdogWorker.kt` — gác 15 phút

### Google
- [x] `GoogleAuth.kt` — thêm tài khoản bằng AuthorizationClient (scope `gmail.readonly`); lấy token im lặng; cần giao diện thì đánh dấu tài khoản "cần đăng nhập lại" và báo một thông báo
- [x] `GmailApi.kt` + `CheckRunner.kt` (thay cho `GmailProbe.kt`) — `getProfile` lấy historyId lần đầu (không báo thư cũ, BR-8); `history.list`; `messages.get` metadata; historyId hết hạn (404) thì lấy lại mốc, không báo dồn
- [x] Lọc: chỉ INBOX, bỏ `CATEGORY_SOCIAL`/`CATEGORY_PROMOTIONS`/SPAM, chỉ thư còn UNREAD (BR-2, BR-3)
- [ ] `ChatProbe.kt` — **chỉ khi IT đồng ý:** một lần tìm tin `spaces/-` với `create_time >` mốc trước. Ghi kết quả và mã lỗi, chưa áp cài đặt phòng. Đối chiếu đường dẫn REST của phương thức search lúc viết.

### Thông báo và nhật ký
- [x] `Notifier.kt` — kênh thông báo thư; nội dung người gửi + tiêu đề, bản ẩn cho màn khoá; bấm mở app Gmail (BR-5, BR-6); chống trùng bằng danh sách messageId đã báo (lưu bền, giữ 1.000 id gần nhất) (BR-7)
- [x] `RunLog.kt` — ghi CSV; đọc lý do process chết lần trước
- [x] `Stats.kt` — số lần kiểm, trung vị / p90 / lớn nhất của khoảng cách, chia theo khung giờ × màn hình × Doze; số lần chuỗi đứt; byte/ngày

### Màn hình (một màn, tiếng Việt)
- [x] Tài khoản: thêm, trạng thái
- [x] Chế độ A/B, chu kỳ ban ngày 1/2 phút
- [x] Trạng thái quyền: thông báo, báo thức chính xác, bỏ tối ưu pin, standby bucket; có nút mở đúng trang cài đặt
- [x] Tóm tắt số đo; nút xuất CSV (chia sẻ file)

### Kiểm tra
- [x] Unit test `CheckWindow` (biên 06:29/06:30/21:59/22:00, qua nửa đêm, đổi chu kỳ 1/2 phút) — NTF-UC01-SC5
- [x] Unit test lọc thư từ labelIds (Chính/Cập nhật/Diễn đàn báo; Quảng cáo/Mạng xã hội/Spam/đã đọc không báo) — SC1, SC2
- [x] Unit test chống trùng: cùng messageId hai lần chỉ báo một lần, kể cả sau khi nạp lại danh sách từ bộ nhớ — SC4
- [x] Unit test `Stats` (trung vị, p90, chia nhóm)
- [ ] CI xanh, APK cài được trên Find X8 — code đã push (`aabf35d`); máy dev không build được và không gọi được GitHub API, chưa biết kết quả CI

### Đo trên máy (user làm, khoảng 2–3 ngày)
- [ ] Ngày 1, chế độ A, đã cấp đủ quyền ColorOS: dùng bình thường; trong ngày để máy nằm yên trên bàn ≥ 2 giờ; tối không sạc; đêm sạc
- [ ] Ngày 2, chế độ B, cùng kịch bản
- [ ] Chen trong 2 ngày: đổi Wi-Fi ↔ 4G/5G; bật chế độ máy bay 10 phút; bật tiết kiệm pin 1 giờ; khởi động lại máy 1 lần; cuối ngày 2 vuốt app khỏi đa nhiệm 1 lần
- [ ] Ghi pin % đầu/cuối mỗi ngày, chụp màn dùng pin và dữ liệu của app trong cài đặt; xuất CSV gửi lại
- [ ] (Tuỳ chọn) nửa ngày chế độ A **chưa** cấp quyền ColorOS, để biết quyền nào thật sự cần

### Tổng kết
- [ ] `results.md` trong thư mục việc: bảng số đo, lý do process chết, pin, dữ liệu, kết luận theo tiêu chí dưới
- [ ] Cập nhật NTF-UC01 (câu hỏi mở), CLAUDE.md dự án (lệnh build đã kiểm), viết ARCHITECTURE sơ bộ
- [ ] `node tools/check-docs.mjs`

## Tiêu chí quyết định (đề xuất, user chỉnh được)
- **Chọn A** nếu trong khung giờ ngày: p90 khoảng cách ≤ 3 phút và lớn nhất ≤ 10 phút (trừ lúc mất mạng / máy bay / ngay sau buộc dừng); ban đêm p90 ≤ 35 phút.
- **Chọn B cho ban ngày** nếu A chỉ trượt ở các dòng Doze sâu mà B đạt, và pin tốn thêm của B nằm trong mức user chấp nhận (đề xuất ≤ 10%/ngày).
- **Dừng lại xem xét** nếu cả A lẫn B đều bị ColorOS dừng process dù đã cấp đủ quyền (lý do chết là của hãng hoặc buộc dừng), hoặc nếu token im lặng hỏng trong 24 giờ (khi đó chuyển phương án đăng nhập AppAuth + refresh token mã hoá bằng Keystore).

## Rủi ro
- ColorOS có thể bỏ qua cả quyền đã cấp. PoC đo được điều đó nhưng không sửa được.
- Vuốt khỏi đa nhiệm có thể là buộc dừng: mọi báo thức và job bị huỷ, chỉ mở lại app mới phục hồi. Cách duy nhất là khoá app ở đa nhiệm.
- Màn đồng ý OAuth hiện cảnh báo "chưa xác minh"; tài khoản Workspace có thể bị quản trị viên chặn.
- Tên app chứa thương hiệu Google có thể bị màn cấu hình OAuth từ chối, nên đặt tên trung tính.
- GitHub Actions cho repo private có hạn mức phút miễn phí mỗi tháng; một lần build Android vài phút nên đủ.

## Câu hỏi mở
- [ ] IT công ty trả lời về tài khoản công ty (quyết định có `ChatProbe` hay không).
- [ ] Mức pin tối đa chấp nhận được mỗi ngày cho chế độ B.

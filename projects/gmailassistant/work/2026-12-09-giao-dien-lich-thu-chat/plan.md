# Giao diện theo chuẩn, lịch thông báo theo thứ/khung giờ, gọn hướng dẫn, nút cập nhật ở Tổng quan, Google Chat

Việc: 2026-12-09-giao-dien-lich-thu-chat · Spec: NTF-UC01 (BR-1 đổi), NTF-UC02 (tab, BR-8), APP-UC01 (nút ở Tổng quan) · Repo: gmailassistant · Branch: main

## Bối cảnh (phản hồi lần 2, 2026-12-09, bản 0.1.4)
Đã chạy được: 3 tài khoản "Ổn", thư được báo, chế độ B mỗi 1 phút.
1. Giao diện xấu: dùng màu và bố cục theo một hệ thiết kế nổi tiếng, phổ biến.
2. Bước tài khoản Google trong tab Hướng dẫn quá dài: chỉ giữ các bước quan trọng nhất, kèm link thẳng tới từng trang.
3. Chưa nhận được thông báo Google Chat, chỉ có email.
4. Gộp Thiết lập vào Tài khoản.
5. Package, SHA-1… chỉ để ở README, bỏ khỏi app.
6. Nhật ký có thật sự cần không, có làm nặng máy không.
7. Thêm nút cập nhật bản mới ngay ở Tổng quan.
8. Thiết lập giờ thông báo theo thứ trong tuần và theo khoảng thời gian.

## Chẩn đoán
- (3) **Chat chưa từng được làm.** PoC chỉ làm Gmail (`ChatProbe` để dành tới khi IT đồng ý). Có ba ràng buộc:
  - Google Chat API chỉ có cho tài khoản Workspace (ở đây là tài khoản công ty).
  - Phải bật Chat API và cấu hình Chat app trong Google Cloud. Quản trị viên Workspace có thể chặn app chưa xác minh.
  - Quy ước dự án: chỉ đọc dữ liệu công ty khi IT công ty đồng ý.

  Ngoài ra, ảnh chụp cho thấy **tài khoản công ty đang được theo dõi Gmail**, mà quy ước dự án cũng yêu cầu IT đồng ý cho việc này.
- (6) Nhật ký ghi nối một dòng CSV mỗi lần kiểm: khoảng 300 byte × khoảng 930 lần/ngày ≈ 0,3 MB/ngày, tăng mãi không giới hạn.
  - Phần nặng là **tab Nhật ký đọc lại toàn bộ file mỗi 5 giây** khi đang mở.
  - Nhật ký vẫn là dữ liệu để PoC quyết chế độ A hay B.
- (8) Lịch hiện cố định 06:30–22:00 / ban đêm 30 phút (`CheckWindow.kt`). Có 6 chỗ gọi `CheckWindow.isDay` (AlarmScheduler, CheckReceiver, CheckRunner, DayService, MainActivity, WatchdogWorker).

## Đề xuất (chờ user chốt các câu hỏi)
- **Bố cục 3 tab:**
  - Tổng quan: trạng thái, việc cần xử lý, lần kiểm gần nhất, Kiểm ngay, **thẻ Cập nhật** (tự kiểm bản mới khi mở app, tối đa 1 lần/6 giờ nếu đã có token).
  - Tài khoản: tài khoản + lịch thông báo + chế độ chạy nền + quyền + thông báo thử + token cập nhật + xuất nhật ký.
  - Hướng dẫn.
- **Màu:** theo câu hỏi 1. Bỏ khối màu đậm; bề mặt trung tính, màu nhấn chỉ dùng cho trạng thái và nút chính.
- **Hướng dẫn rút gọn:**
  - Bước Google Cloud còn 4 dòng, mỗi dòng một link mở thẳng trang cần làm: bật Gmail API, Branding, Audience (Test users), tạo Client Android.
  - Package/SHA-1: "xem README". Bỏ mục Thông tin khỏi app.
- **Lịch thông báo (NTF-UC01/BR-1 đổi):**
  - Mỗi thứ trong tuần có 0..n khung giờ (vd T2–T6 07:00–12:00, 13:00–22:00; T7–CN 08:00–21:00).
  - Trong khung: kiểm mỗi 1/2 phút và báo.
  - Ngoài khung: theo câu hỏi 2.
  - Mặc định giữ như cũ: mọi ngày 06:30–22:00.
  - Giao diện: chọn thứ bằng chip, mỗi khung một dòng giờ bắt đầu–kết thúc (TimePicker), nút "Áp dụng cho các ngày khác".
- **Nhật ký:** theo câu hỏi 3.
- **Chat:** theo câu hỏi 4.

## Câu hỏi cho user
1. Phong cách màu.
2. Ngoài khung giờ thông báo thì app làm gì.
3. Nhật ký: giữ, gọn, hay bỏ.
4. Google Chat và tài khoản công ty: IT đã đồng ý chưa, làm ngay hay để sau.

## Đã chốt (2026-12-09)
1. Màu: **Material You** (màu động theo hình nền, Android 12+; máy cũ dùng bảng màu xanh Google).
2. Ngoài khung giờ: **không kiểm, không báo**; đầu khung kế tiếp kiểm ngay, báo gộp thư chưa đọc và chỉ kêu một lần.
3. Nhật ký: **giữ ghi, bỏ tab**; chỉ còn Xuất CSV / Xoá, tự xoá bản ghi quá 7 ngày.
4. Chat / tài khoản công ty: user hỏi lại "có thể bị IT chặn sao?" → giải thích, chưa làm Chat.

## Checklist
- [x] `NotifySchedule.kt` + test (thay `CheckWindow.kt`): khung giờ theo thứ, lần kiểm kế tiếp, trạng thái bằng lời, lưu/đọc chuỗi.
- [x] Thay 6 chỗ gọi `CheckWindow.isDay`; ngoài giờ không kiểm (`CheckReceiver`), `DayService` dừng khi hết khung, watchdog theo khung.
- [x] Báo gộp: nhiều thư một lần kiểm thì thông báo con im lặng, tóm tắt kêu một lần (`Notifier.mails`).
- [x] Nhật ký: bỏ `Stats.kt`, `LogTab.kt`; `RunLog.pruneIfDue` giữ 7 ngày + test.
- [x] Bỏ `SigningInfo.kt` + test và mục Thông tin.
- [x] Theme Material You; 3 tab; Tổng quan có trạng thái giờ + khối phiên bản/cập nhật; tự hỏi bản mới khi mở app (≤ 1 lần/6 giờ).
- [x] Tab Tài khoản gộp cài đặt, bộ chỉnh giờ theo thứ (chip thứ, TimePicker, thêm/xoá khung, chép sang T2–T6 / mọi ngày).
- [x] Hướng dẫn rút gọn, nút mở thẳng trang Google Cloud và trang tạo token.
- [x] Tiện ích dùng màu Material You (`values-v31`, `values-night-v31`).
- [x] Spec NTF-UC01 (BR-1, SC5–SC7), NTF-UC02 (3 tab, BR-1, BR-2, BR-6, BR-8, SC1, SC4), APP-UC01 (BR-2, vị trí nút), glossary, README.
- [ ] CI: test + build xanh (chạy khi push).
- [ ] Kiểm trên máy thật: giao diện, chỉnh giờ, ngoài giờ không báo, vào giờ báo gộp, cập nhật từ Tổng quan.
- [ ] Google Chat: chờ quyết định sau khi giải thích rủi ro IT chặn.

## Phần 2: báo khi bị IT chặn (yêu cầu 2026-12-09)
User: "nếu thực sự bị IT chặn thì cho tôi biết vào hệ thống". Spec: NTF-UC01 BR-10 (mới), SC8.

Tín hiệu nhận ra được:
- Gmail API trả 403 lý do `domainPolicy` (quản trị viên tắt truy cập Gmail cho app). Hiện `GmailApi.HttpError` chỉ giữ mã HTTP nên mọi 403 đều thành "Gmail API chưa bật hoặc bị chặn".
- Màn đồng ý của Google ghi `admin_policy_enforced` khi IT chặn app; app chỉ nhận về "đóng không kết quả", nên chỉ nhắc được bằng lời cho tài khoản không phải @gmail.com.
- Token hết hiệu lực vì bị chặn và vì Testing 7 ngày trông giống nhau (cần cấp lại quyền): không phân biệt được, giữ như cũ.

Bổ sung của user: mỗi tài khoản có dấu * cạnh địa chỉ, bấm vào hiện chú thích (tooltip).

Checklist:
- [x] `GmailApi.HttpError` thêm `reason` (chỉ mã lý do của Google, không ghi nội dung lỗi); 403 `domainPolicy` → kết quả `admin_blocked` + test.
- [x] `ResultText`: "Bị IT công ty chặn", `accountNotice` cho chú thích dấu * + test.
- [x] `Prefs` cờ bị chặn theo tài khoản; `Notifier.adminBlocked` báo một lần trên kênh trạng thái; kiểm thành công thì xoá cờ và gỡ thông báo.
- [x] Tổng quan: cảnh báo "<tài khoản> bị IT công ty chặn"; dấu * + tooltip ở Tổng quan và Tài khoản.
- [x] `AuthError`: tài khoản không phải @gmail.com thì thêm câu nhắc `admin_policy_enforced` + test.
- [x] Bị chặn thì ngừng tự kiểm tài khoản đó (tránh gọi thất bại liên tục trong nhật ký IT); bấm Kiểm ngay / Cấp lại quyền thì thử lại, vẫn bị chặn thì báo lại + test (SC9).
- [ ] Google Chat (khi làm): 403 của Chat API cũng đi qua cùng đường này.

## Phần 3: giờ thông báo chỉ chọn giờ (yêu cầu 2026-12-09)
User: "giờ thông báo, tôi chọn giờ thôi, bỏ chọn ngày đi". NTF-UC01 BR-1: một bộ khung giờ dùng chung cho mọi ngày; SC6 đổi thành "mọi ngày cùng giờ".

- [x] `NotifySchedule` còn một danh sách khung giờ; lịch theo thứ đã lưu ở bản trước được chuyển sang khung của ngày đầu tiên có giờ; xoá hết khung lưu là `none` (khác "chưa lưu") + test.
- [x] Tab Tài khoản bỏ chip thứ và nút chép sang ngày khác.
- [x] README, glossary, NTF-UC01, NTF-UC02.

## Phần 4: cập nhật không cần token (yêu cầu 2026-12-09)
User: "phần tải version mới nhất mong muốn không cần điền gì, mà có button click vào là tự cập nhật". Đã chốt: repo công khai chỉ chứa APK (`VuQuynhAnh/GmailAssistant-releases`), mã nguồn và khoá ký vẫn private. APP-UC01 BR-1, BR-2, BR-5, SC3 đổi.

- [x] `Updater` đọc bản phát hành công khai, tải bằng link công khai, bỏ token; `UpdateVersion.errorMessage` đổi câu 404/403 + test.
- [x] Bỏ ô token (tab Tài khoản), bước token (Hướng dẫn), khối "Thêm token" (Tổng quan); xoá `SecretStore.kt`; token cũ còn lưu trong máy được xoá khi mở app.
- [x] CI: bước "Phát hành công khai" dùng Secret `RELEASES_TOKEN`, chưa đặt thì bỏ qua và cảnh báo; link APK trong README trỏ sang repo công khai.
- [x] README (hướng dẫn thiết lập một lần), APP-UC01, NTF-UC02, glossary, CLAUDE.md dự án.
- [ ] User: tạo repo công khai, tạo token ghi, đặt Secret `RELEASES_TOKEN`, chạy lại workflow.

## Phần 5: đọc Google Chat (yêu cầu 2026-12-09)
User: "làm phần đọc chat, sau đó commit và push". Quy ước dự án đổi: tài khoản công ty được thử đọc, IT chặn thì app báo và ngừng tự kiểm. NTF-UC01 BR-4 (cách đọc), BR-10 (Chat).

- [x] `ChatFilter` (lọc theo DM / cài đặt phòng / tắt tiếng / tin mình gửi / mốc đã đọc) + test.
- [x] `ChatApi`: danh sách phòng, tin sau mốc, mình là ai, cài đặt thông báo, mốc đã đọc.
- [x] Quyền Chat xin riêng (`GoogleAuth.CHAT`), nút Cấp quyền Chat; lần kiểm Chat độc lập với Gmail, lần đầu chỉ lấy mốc.
- [x] Kênh thông báo "Tin Chat mới", báo gộp; bấm mở app Google Chat.
- [x] Mã kết quả Chat (chưa cấp quyền, chưa cấu hình Chat app, chưa bật API, bị chặn) + dấu * + ngừng tự kiểm Chat khi bị chặn; tóm tắt lần kiểm lưu thêm kết quả Chat + test.
- [x] README Bước 3 (bật Chat API, cấu hình Chat app), spec, CLAUDE.md dự án.
- [ ] Kiểm trên máy thật: cấp quyền Chat cho tài khoản công ty, tin DM / phòng / @nhắc, tin đã đọc trên máy tính không báo.

## Phần 6: bỏ lỗi đỏ khi chưa có bản phát hành (yêu cầu 2026-12-09)
User: "nếu không có thì không báo đỏ release trông rất xấu. chỉ cần báo thông thường thôi". APP-UC01 BR-5, SC3.

- [x] Kiểm bản mới gặp 404 → "Chưa có bản mới" như khi đang dùng bản mới nhất.
- [x] Lỗi khác của khối cập nhật hiện chữ thường, không tô đỏ, kèm Thử lại.
- [ ] Kiểm trên máy thật (SC3).

## Phần 7: link tải APK trong README ra 404 (2026-12-09)
Link "Tải APK" trỏ sang repo công khai trong khi chưa đặt Secret `RELEASES_TOKEN` (repo công khai chưa có bản nào).

- [x] CI chỉ ghi link repo công khai khi bước phát hành công khai đã chạy; chưa có thì trỏ về bản trong repo private.
- [x] Sửa tay link đang 404 trong README một lần.

## Phần 8: trạng thái tài khoản là Đã kết nối / Chưa kết nối (2026-12-09)
User: "không để trạng thái là ổn. mà là đã kết nối/ chưa kết nối". NTF-UC02 BR-1, SC1.

- [x] Dòng Gmail và Chat của từng tài khoản (tab Tổng quan, tab Tài khoản): "Đã kết nối" / "Chưa kết nối", lỗi kèm lý do sau "·"; chưa kiểm lần nào là "Chưa kết nối". Test cập nhật.

## Phần 9: bấm thông báo Chat mở Gmail (2026-12-09)
User: "tất cả chat và gmail khi có thông báo, click vào sẽ mở ứng dụng email, chứ không mở ứng dụng chat. có thể thêm cài đặt." NTF-UC01 BR-6.

- [x] Thông báo tin Chat (lẻ và tóm tắt) mặc định mở app Gmail; cài đặt "Bấm thông báo Chat thì mở: Gmail / Google Chat" ở tab Tài khoản (chỉ hiện khi có tài khoản công ty). Không có app đã chọn thì mở app còn lại.
- [ ] Kiểm trên máy thật: bấm thông báo Chat mở Gmail, đổi cài đặt thì mở Google Chat.

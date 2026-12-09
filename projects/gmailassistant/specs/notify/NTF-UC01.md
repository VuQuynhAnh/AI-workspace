# NTF-UC01 — Thông báo thư Gmail và tin Google Chat mới

> Trạng thái: draft · Việc: 2026-12-08-poc-chay-nen, 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-giao-dien-lich-thu-chat, 2026-12-09-pex-sieu-app (chuyển thành tiện ích của Personal Extension), 2026-12-09 bấm thông báo thư (BR-6, SC10) · Cập nhật: 2026-12-09

## Mục tiêu
Chủ máy (một người, OPPO Find X8 ColorOS 15 bản Trung Quốc) không nhận được thông báo của app Gmail/Chat một cách đáng tin. App tự kiểm định kỳ các tài khoản đã thêm và phát thông báo Android riêng khi có thư hoặc tin mới, để không bỏ lỡ tin quan trọng, nhất là Google Chat của tài khoản công ty.

## Phạm vi
- Vai trò: chủ máy, cũng là người dùng duy nhất. App tự build, tự cài, không lên Play Store.
- Tài khoản: Gmail cá nhân (@gmail.com) và tài khoản công ty (Google Workspace).
- Nguồn: Gmail API (mọi tài khoản), Google Chat API (chỉ tài khoản Workspace: tìm tin trên mọi phòng chỉ hỗ trợ Workspace Business/Enterprise).
- Ngoài phạm vi: đọc, trả lời, sửa, xoá thư/tin; tải nội dung đầy đủ hay tệp đính kèm; đọc thông báo của app khác; máy chủ hoặc dịch vụ trả phí.

## Quy tắc nghiệp vụ
- BR-1: Giờ thông báo do người dùng đặt: 0..n khung giờ (giờ máy), dùng chung cho mọi ngày trong tuần, không chọn theo thứ. Chưa đặt thì 06:30–22:00.
  - Trong khung giờ: kiểm mục tiêu mỗi 1 hoặc 2 phút (người dùng chọn).
  - Ngoài khung giờ: không kiểm, không báo. Xoá hết khung thì app không tự kiểm.
  - Tới đầu khung giờ kế tiếp: kiểm ngay; thư mới chưa đọc tích lại từ lần kiểm trước được báo gộp, chỉ kêu một lần (BR-3 vẫn áp: thư đã đọc ở nơi khác thì không báo).
  - Bấm "Kiểm ngay" ngoài khung giờ vẫn kiểm và báo.
  - Đây là mục tiêu; giờ chạy thật do Android/ColorOS quyết định, app ghi lại và hiển thị chu kỳ thực tế.
- BR-2: Gmail chỉ báo thư mới vào Hộp thư đến thuộc tab Chính, Nội dung cập nhật, Diễn đàn. Không báo tab Mạng xã hội, Quảng cáo, và không bao giờ báo thư rác.
- BR-3: Không báo thư/tin đã được đọc (ở thiết bị khác) trước lần kiểm phát hiện ra nó.
- BR-4: Google Chat theo cài đặt thông báo từng phòng của người dùng trong Google Chat:
  - tin nhắn riêng: luôn báo;
  - phòng nhóm: «Tất cả» báo mọi tin, «Chỉ khi nhắc tới bạn» chỉ báo tin @nhắc mình, «Tắt» không báo;
  - phòng đã tắt tiếng: không báo, bất kể cài đặt trên;
  - tin do chính mình gửi: không báo.
  - Cách đọc (2026-12-09): chỉ tài khoản Workspace; quyền Chat xin riêng với quyền Gmail (chưa cấp thì Gmail vẫn chạy, tài khoản hiện "Chat: Chưa kết nối"). Mỗi lần kiểm lấy danh sách phòng, chỉ đọc tin ở phòng có hoạt động sau mốc (tối đa 15 phòng, 30 tin mỗi phòng). Cài đặt «Cuộc trò chuyện chính» chỉ báo tin mở chủ đề, trả lời trong chủ đề thì khi được nhắc. Không đọc được cài đặt của phòng thì vẫn báo. Tin đã đọc lấy theo mốc đã đọc của phòng (BR-3).
  - Chat không có tên người gửi khi app đọc bằng quyền người dùng: thông báo lấy tên phòng làm tiêu đề, tin nhắn riêng ghi "Tin nhắn riêng".
- BR-5: Nội dung thông báo: ưu tiên phát được thông báo. Có thì hiện người gửi, tiêu đề (Chat: tên phòng) và vài dòng đầu; không lấy được thì vẫn báo "Có thư/tin mới – <tài khoản>". Màn hình khoá theo cài đặt ẩn nội dung nhạy cảm của Android.
- BR-6: Bấm thông báo thư (kể cả thông báo gộp "n thư mới") mở app Gmail **từ đầu**, ở danh sách thư (thư mới trên cùng), không mở lại màn đang xem dở. Thông báo thư có nút **Xem thư** mở đúng thư đó trên Gmail web bằng trình duyệt mặc định (chưa chọn mặc định thì Chrome), đúng tài khoản nhận; vì app Gmail Android không cho app khác mở thẳng một thư, link Gmail giao cho app Gmail chỉ ra hộp thư đến (user chốt 2026-12-09). Bấm thông báo tin Chat mặc định cũng mở app Gmail (Gmail có sẵn mục Chat của tài khoản công ty); cài đặt ở tab Tài khoản cho chọn mở app Google Chat (2026-12-09). Máy không có app đã chọn thì mở app còn lại. Gmail Assistant không tự hiển thị nội dung.
- BR-7: Mỗi thư/tin chỉ báo một lần, kể cả khi app bị dừng giữa chừng rồi chạy lại. Chấp nhận việc app Gmail/Chat cũng tự báo cùng tin (báo 2 lần).
- BR-8: Lần kiểm đầu tiên của một tài khoản, và lần đồng bộ lại khi mốc đồng bộ hết hạn, không báo dồn thư/tin cũ.
- BR-9: Một tài khoản lỗi (mất quyền, hết hạn, bị quản trị viên chặn) không làm dừng các tài khoản khác; tài khoản lỗi được báo cho người dùng kèm cách xử lý.
- BR-10: Bị quản trị viên (IT) công ty chặn thì báo rõ là do IT, không báo chung chung "lỗi quyền":
  - Google trả lỗi chặn theo chính sách tên miền (Gmail: 403 lý do `domainPolicy`): phát thông báo hệ thống "IT công ty đã chặn …", tab Tổng quan có cảnh báo, tab Tài khoản và tiện ích hiện tài khoản lỗi;
  - bị chặn thì **ngừng tự kiểm** tài khoản đó (không gọi Google), để không để lại hàng trăm lần gọi thất bại trong nhật ký của IT. Chỉ khi người dùng bấm Kiểm ngay (trong app hay trên tiện ích) hoặc Cấp lại quyền thì thử lại; vẫn bị chặn thì báo lại;
  - thêm hoặc cấp lại quyền cho tài khoản không phải @gmail.com mà thất bại: câu lỗi nhắc trường hợp màn Google ghi "bị quản trị viên chặn" (`admin_policy_enforced`), chỉ IT mở được;
  - mỗi tài khoản có vấn đề cần người dùng biết (bị IT chặn, cần cấp lại quyền, Google từ chối): ở tab Tổng quan có dấu * cạnh địa chỉ, bấm vào hiện chú thích lý do và cách xử lý; ở tab Tài khoản chấm vàng hoặc đỏ, lý do và cách xử lý nằm trong popup của tài khoản (NTF-UC02/BR-9). Lỗi thoáng qua (mạng, Google lỗi tạm) không có dấu *;
  - lần thử lại thành công thì hết bị chặn: bỏ cảnh báo, dấu * và thông báo, tự kiểm lại như thường.
  - Google Chat: Chat API trả 403 dù đã bật API và đã cấp quyền thì coi là bị chặn (thường do IT), xử lý như trên nhưng chỉ ngừng phần Chat; 404 là chưa cấu hình Chat app, 403 `SERVICE_DISABLED` là chưa bật Chat API, thiếu quyền thì nhắc Cấp quyền Chat.

## Scenario
```gherkin
Scenario: NTF-UC01-SC1 Thư mới tab Chính trong giờ ngày
  Given tài khoản cá nhân đang được theo dõi và bây giờ là 10:00
  When có thư mới vào tab Chính
  Then trong lần kiểm kế tiếp app phát một thông báo có người gửi và tiêu đề

Scenario: NTF-UC01-SC2 Bỏ qua tab Quảng cáo
  Given tài khoản đang được theo dõi
  When có thư mới vào tab Quảng cáo
  Then app không phát thông báo

Scenario: NTF-UC01-SC3 Chat phòng chỉ báo khi nhắc tới
  Given tài khoản công ty có phòng X cài «Chỉ khi nhắc tới bạn»
  When có tin trong phòng X không nhắc tới mình, rồi một tin @nhắc mình
  Then app chỉ báo tin @nhắc mình

Scenario: NTF-UC01-SC4 Không báo lại sau khi app bị dừng
  Given app đã báo thư A rồi bị hệ thống dừng
  When app chạy lại và kiểm lại
  Then không báo lại thư A

Scenario: NTF-UC01-SC5 Hết khung giờ thì nghỉ tới khung kế tiếp
  Given giờ thông báo 07:00–12:00 và 13:00–22:00, chu kỳ 2 phút
  When lúc 11:59 app lên lịch lần kiểm kế tiếp
  Then lần kiểm kế tiếp là 13:00, không kiểm trong 12:00–13:00

Scenario: NTF-UC01-SC6 Mọi ngày cùng giờ
  Given giờ thông báo 07:00–12:00 và 13:00–22:00
  When bây giờ là 10:00 thứ Bảy
  Then app đang trong giờ thông báo, như ngày thường

Scenario: NTF-UC01-SC7 Vào giờ báo gộp thư tích lại
  Given ngoài giờ thông báo có 3 thư mới vào tab Chính và chưa đọc
  When tới đầu khung giờ kế tiếp app kiểm
  Then app báo 3 thư trong một nhóm và chỉ kêu một lần

Scenario: NTF-UC01-SC8 IT công ty chặn đọc Gmail
  Given tài khoản công ty đang được theo dõi
  When Gmail API trả 403 lý do domainPolicy
  Then app phát một thông báo "IT công ty đã chặn quyền đọc thư" cho tài khoản đó
  And các tài khoản khác vẫn được kiểm bình thường

Scenario: NTF-UC01-SC9 Ngừng tự kiểm tài khoản bị chặn, bấm tay thì thử lại
  Given tài khoản công ty đã bị IT chặn
  When tới lần tự kiểm kế tiếp
  Then app không gọi Google cho tài khoản đó và không báo lại
  When người dùng bấm Kiểm ngay mà vẫn bị chặn
  Then app báo lại "IT công ty đã chặn quyền đọc thư"

Scenario: NTF-UC01-SC10 Bấm thông báo thư
  Given đang xem dở một thư cũ trong app Gmail và có thông báo thư mới của an.nguyen+work@example.com, id 18c2f0a1b2c3d4e5
  When bấm vào thông báo
  Then app Gmail mở ở danh sách thư, không mở lại thư cũ
  When bấm nút Xem thư
  Then trình duyệt mở https://mail.google.com/mail/?authuser=an.nguyen%2Bwork%40example.com#all/18c2f0a1b2c3d4e5
```

## Cài đặt
Code PoC. Bổ sung 2026-12-09 cho BR-1, BR-4 (Google Chat), BR-5, BR-10:

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 giờ thông báo | lịch, mặc định, lần kiểm kế tiếp `plugins/gmail/src/main/java/com/personalextension/gmail/NotifySchedule.kt:66`, `plugins/gmail/src/main/java/com/personalextension/gmail/NotifySchedule.kt:98`; lên lịch `plugins/gmail/src/main/java/com/personalextension/gmail/AlarmScheduler.kt:28`; ngoài giờ không kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/CheckReceiver.kt:42`; báo gộp kêu một lần `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:86`; bộ chỉnh giờ `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AccountsTab.kt` (`ScheduleCard`) | `NotifyScheduleTest.kt` (SC5, SC6); SC7 kiểm trên máy thật |
| BR-4 Google Chat | lọc tin `plugins/gmail/src/main/java/com/personalextension/gmail/ChatFilter.kt:39`, tài khoản Workspace `plugins/gmail/src/main/java/com/personalextension/gmail/ChatFilter.kt:55`; gọi Chat API `plugins/gmail/src/main/java/com/personalextension/gmail/ChatApi.kt:27`, `plugins/gmail/src/main/java/com/personalextension/gmail/ChatApi.kt:74`; quyền xin riêng `plugins/gmail/src/main/java/com/personalextension/gmail/GoogleAuth.kt:29`; lần kiểm Chat `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:185`; thông báo `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:99`; nút Cấp quyền Chat `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:177` | `ChatFilterTest.kt` (SC3), `RunSummaryTest.kt` |
| BR-6 bấm thông báo | app mở cho tin Chat `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:265`, mở app (thư: mở từ đầu) `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:273`; nút Xem thư `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:192`, link web `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:49`, chọn trình duyệt `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:288`, `plugins/gmail/src/main/AndroidManifest.xml:19`; cài đặt `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:26`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AccountsTab.kt:105` | `MailTextTest.kt` (link SC10); mở app, trình duyệt kiểm trên máy |
| BR-10 báo IT chặn | mã lý do lỗi `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:21`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:113`; mã kết quả, ngừng tự kiểm, chú thích dấu * `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:77`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:108`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:117`; bỏ qua khi tự kiểm, báo, tự gỡ `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:75`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:158`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:320`; cấp lại quyền `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:232`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:240`; câu lỗi khi thêm tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/AuthError.kt:21`; dấu * `plugins/gmail/src/main/java/com/personalextension/gmail/ui/Components.kt:125`, popup tab Tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AccountsTab.kt:181`, cảnh báo `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:59` | `AdminBlockTest.kt` (SC8, SC9) |
| BR-5 nội dung thông báo | tên người gửi, đoạn trích `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:9`, `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:28`; đoạn trích lấy kèm request metadata `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:82`; dựng thông báo, gom theo tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:148`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:202` | `MailTextTest.kt` |

## Câu hỏi mở
- [x] IT công ty có cho app cá nhân đọc Gmail/Chat của tài khoản công ty không: user chọn thử luôn (2026-12-09); bị chặn thì app báo và ngừng tự kiểm (BR-10).
- [ ] Mức pin tiêu hao tối đa chấp nhận được mỗi ngày (quyết sau khi có số đo PoC).

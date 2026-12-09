# NTF-UC01 — Thông báo thư Gmail và tin Google Chat mới

> Trạng thái: draft · Việc: 2026-12-08-poc-chay-nen, 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-giao-dien-lich-thu-chat, 2026-12-09-pex-sieu-app (chuyển thành tiện ích của Personal Extension), 2026-12-09 bấm thông báo thư (BR-6, SC10), 2026-12-09-chong-sot-thu-chay-nen (BR-7, BR-8, BR-11..13, SC11–SC15) · Cập nhật: 2026-12-09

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
  - App ghi "đã báo" trước rồi mới phát: bị giết đúng giữa hai bước thì thà sót một thông báo còn hơn báo lặp.
  - Thông báo chưa hiện được (chưa cho phép thông báo, thông báo của app bị tắt, hoặc kênh "Thư mới" / "Tin Chat mới" bị tắt) thì **chưa xét** thư/tin của kênh đó và **không dời mốc đồng bộ**; tài khoản hiện "Thông báo đang tắt". Cho phép lại thì lần kiểm sau báo các thư/tin đang chờ (2026-12-09). Trước đây thư bị ghi "đã báo" dù người dùng không thấy, và mất hẳn.
- BR-8: Lần kiểm đầu tiên của một tài khoản, và lần đồng bộ lại khi mốc đồng bộ hết hạn, không báo dồn thư/tin cũ.
  - Đồng bộ lại (Gmail trả 404 vì mốc quá cũ, tức app lâu không kiểm được tài khoản): phát một thông báo trạng thái "Có thể đã bỏ lỡ thư", bấm vào mở app Gmail, vì app không còn biết thư nào tới trong khoảng đó (2026-12-09).
- BR-9: Một tài khoản lỗi (mất quyền, hết hạn, bị quản trị viên chặn) không làm dừng các tài khoản khác; tài khoản lỗi được báo cho người dùng kèm cách xử lý.
- BR-10: Bị quản trị viên (IT) công ty chặn thì báo rõ là do IT, không báo chung chung "lỗi quyền":
  - Google trả lỗi chặn theo chính sách tên miền (Gmail: 403 lý do `domainPolicy`): phát thông báo hệ thống "IT công ty đã chặn …", tab Tổng quan có cảnh báo, tab Tài khoản và tiện ích hiện tài khoản lỗi;
  - bị chặn thì **ngừng tự kiểm** tài khoản đó (không gọi Google), để không để lại hàng trăm lần gọi thất bại trong nhật ký của IT. Chỉ khi người dùng bấm Kiểm ngay (trong app hay trên tiện ích) hoặc Cấp lại quyền thì thử lại; vẫn bị chặn thì báo lại;
  - thêm hoặc cấp lại quyền cho tài khoản không phải @gmail.com mà thất bại: câu lỗi nhắc trường hợp màn Google ghi "bị quản trị viên chặn" (`admin_policy_enforced`), chỉ IT mở được;
  - mỗi tài khoản có vấn đề cần người dùng biết (bị IT chặn, cần cấp lại quyền, Google từ chối): tab Tổng quan và tab Tài khoản hiện chấm vàng hoặc đỏ, lý do và cách xử lý nằm trong popup của tài khoản (NTF-UC02/BR-9). Lỗi thoáng qua (mạng, Google lỗi tạm) vẫn đỏ nhưng không có lời giải thích, lần kiểm sau tự hết;
  - lần thử lại thành công thì hết bị chặn: bỏ cảnh báo và thông báo, chấm về xanh, tự kiểm lại như thường.
  - Google Chat: Chat API trả 403 dù đã bật API và đã cấp quyền thì coi là bị chặn (thường do IT), xử lý như trên nhưng chỉ ngừng phần Chat; 404 là chưa cấu hình Chat app, 403 `SERVICE_DISABLED` là chưa bật Chat API, thiếu quyền thì nhắc Cấp quyền Chat.
- BR-11: Mỗi lần kiểm, mỗi tài khoản báo từng thư cho tối đa **20 thư mới nhất** (lấy metadata của chừng ấy thư). Nhiều hơn (vd sau khi mất mạng lâu) thì phần còn lại, cũ hơn, báo chung **một** thông báo "Còn n thư mới khác" trong nhóm thư của tài khoản, bấm vào mở app Gmail; n đếm cả thư chưa lọc theo tab (BR-2). Thông báo này chỉ kêu khi lần đó không có thư lẻ nào được báo (2026-12-09).
- BR-12: Google giới hạn tần suất (429, hoặc 403 lý do `rateLimitExceeded` / `userRateLimitExceeded`) hay máy chủ Google lỗi (5xx): **giãn lần tự kiểm** của nguồn đó (Gmail và Chat của mỗi tài khoản giãn riêng) 2, 4, 8, 16 rồi tối đa 30 phút theo số lần lỗi liền nhau; Google gửi `Retry-After` dài hơn thì theo Google, cũng không quá 30 phút. Trong lúc giãn, tài khoản hiện "Google giới hạn hoặc đang lỗi · tạm giãn lần kiểm". Bấm Kiểm ngay (trong app hay trên tiện ích) vẫn gọi Google. Một lần kiểm được bình thường thì về chu kỳ cũ; lỗi khác (mạng…) không đổi trạng thái giãn (2026-12-09).
- BR-13: Tự hồi phục và báo khi chạy nền hỏng (2026-12-09):
  - process khởi động lại mà lần chết trước do người dùng dừng app (Android ghi `USER_REQUESTED` / `USER_STOPPED`: Buộc dừng, trình quản lý tác vụ, một số máy cả khi dọn khỏi đa nhiệm) thì Android đã huỷ mọi báo thức: đặt lại chuỗi kiểm sau 5 giây, không đợi bộ gác;
  - trong giờ thông báo mà **quá 30 phút** không có lần kiểm nào (tính từ lần kiểm cuối, hoặc từ đầu khung giờ nếu muộn hơn): bộ gác phát một thông báo trạng thái "Lâu chưa kiểm được thư" (chỉ kêu lần đầu), widget hiện "Lâu chưa kiểm được"; tab Tổng quan cảnh báo (NTF-UC02/BR-2). Lần kiểm kế tiếp gỡ thông báo;
  - giới hạn: bộ gác cũng có thể bị hệ thống đóng băng, khi đó chỉ thấy cảnh báo lúc mở app.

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

Scenario: NTF-UC01-SC11 Thông báo đang tắt thì giữ thư tới khi cho phép
  Given kênh thông báo "Thư mới" đang tắt
  When có thư mới A vào tab Chính và tới lần kiểm
  Then app không đánh dấu thư A đã báo, không dời mốc, tài khoản hiện "Thông báo đang tắt"
  When người dùng bật lại kênh "Thư mới" và tới lần kiểm kế tiếp
  Then app báo thư A

Scenario: NTF-UC01-SC12 Quá 20 thư mới trong một lần kiểm
  Given app mất mạng lâu, trong lúc đó có 25 thư mới
  When có mạng lại và tới lần kiểm
  Then app báo từng thư cho 20 thư mới nhất
  And một thông báo "Còn 5 thư mới khác"

Scenario: NTF-UC01-SC13 Google giới hạn tần suất thì giãn lần kiểm
  Given Gmail API trả 429 ở lần kiểm lúc 10:00
  When tới lần tự kiểm lúc 10:01
  Then app không gọi Gmail của tài khoản đó, tài khoản hiện "tạm giãn lần kiểm"
  When người dùng bấm Kiểm ngay lúc 10:01
  Then app vẫn gọi Gmail

Scenario: NTF-UC01-SC14 Lâu không kiểm được trong giờ thông báo
  Given giờ thông báo 07:00–22:00 và lần kiểm cuối lúc 09:00
  When bộ gác chạy lúc 10:00
  Then app phát thông báo "Lâu chưa kiểm được thư" và widget hiện "Lâu chưa kiểm được"
  When lần kiểm kế tiếp chạy xong
  Then thông báo đó được gỡ

Scenario: NTF-UC01-SC15 Mở app sau khi bị Buộc dừng
  Given đang theo dõi và người dùng Buộc dừng app trong Cài đặt
  When người dùng mở lại app
  Then sau khoảng 5 giây app kiểm thư và chuỗi báo thức chạy tiếp
```

## Cài đặt
Code PoC. Bổ sung 2026-12-09 cho BR-1, BR-4 (Google Chat), BR-5, BR-10:

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 giờ thông báo | lịch, mặc định, lần kiểm kế tiếp `plugins/gmail/src/main/java/com/personalextension/gmail/NotifySchedule.kt:66`, `plugins/gmail/src/main/java/com/personalextension/gmail/NotifySchedule.kt:98`; lên lịch `plugins/gmail/src/main/java/com/personalextension/gmail/AlarmScheduler.kt:28`; ngoài giờ không kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/CheckReceiver.kt:42`; báo gộp kêu một lần `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:181`; bộ chỉnh giờ `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AccountsTab.kt` (`ScheduleCard`) | `NotifyScheduleTest.kt` (SC5, SC6); SC7 kiểm trên máy thật |
| BR-4 Google Chat | lọc tin `plugins/gmail/src/main/java/com/personalextension/gmail/ChatFilter.kt:39`, tài khoản Workspace `plugins/gmail/src/main/java/com/personalextension/gmail/ChatFilter.kt:55`; gọi Chat API `plugins/gmail/src/main/java/com/personalextension/gmail/ChatApi.kt:27`, `plugins/gmail/src/main/java/com/personalextension/gmail/ChatApi.kt:74`; quyền xin riêng `plugins/gmail/src/main/java/com/personalextension/gmail/GoogleAuth.kt:29`; lần kiểm Chat `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:216`; thông báo `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:194`; nút Cấp quyền Chat `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:188` | `ChatFilterTest.kt` (SC3), `RunSummaryTest.kt` |
| BR-6 bấm thông báo | app mở cho tin Chat `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:360`, mở app (thư: mở từ đầu) `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:368`; nút Xem thư `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:287`, link web `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:49`, chọn trình duyệt `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:383`, `plugins/gmail/src/main/AndroidManifest.xml:19`; cài đặt `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:26`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AccountsTab.kt:105` | `MailTextTest.kt` (link SC10); mở app, trình duyệt kiểm trên máy |
| BR-10 báo IT chặn | mã lý do lỗi `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:25`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:125`; mã kết quả, ngừng tự kiểm, chú thích dấu * `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:89`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:123`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:132`; bỏ qua khi tự kiểm, báo, tự gỡ `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:79`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:189`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:415`; cấp lại quyền `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:243`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:251`; câu lỗi khi thêm tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/AuthError.kt:21`; popup `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AccountsTab.kt:182`, cảnh báo `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:67` | `AdminBlockTest.kt` (SC8, SC9) |
| BR-5 nội dung thông báo | tên người gửi, đoạn trích `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:9`, `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:28`; đoạn trích lấy kèm request metadata `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:94`; dựng thông báo, gom theo tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:243`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:297` | `MailTextTest.kt` |
| BR-7 thông báo tắt thì giữ thư | kênh hiện được không `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:78`; chặn trước khi xét thư / tin `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:303`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:239`; mã `notify_off` `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:80` | `RunSummaryTest.kt` (SC11); bật/tắt kênh kiểm trên máy |
| BR-8 đồng bộ lại thì báo có thể bỏ lỡ | `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:312`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:125` | — |
| BR-11 giới hạn 20 thư, phần vượt | `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:15`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:18`; `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:325`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:342`; thông báo `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:100` | `SyncRulesTest.kt` (SC12) |
| BR-12 giãn lần thử | nhận lỗi, thời gian giãn, bỏ qua khi tự kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:21`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:30`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:37`; 403 giới hạn tần suất `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:86`; `Retry-After` `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:28`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:32`; Gmail, Chat `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:85`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:110`, ghi/xoá `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:175`, `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:81` | `SyncRulesTest.kt` (SC13), `RunSummaryTest.kt` |
| BR-13 hồi phục, lâu không kiểm được | người dùng dừng app `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:62`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunLog.kt:109`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:34`; lâu không kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:47`, bộ gác `plugins/gmail/src/main/java/com/personalextension/gmail/WatchdogWorker.kt:42`, thông báo `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:148`, gỡ `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:165`, widget `plugins/gmail/src/main/java/com/personalextension/gmail/StatusWidget.kt:47` | `SyncRulesTest.kt` (SC14, SC15); Buộc dừng, nằm yên > 30 phút kiểm trên máy |

## Câu hỏi mở
- [x] IT công ty có cho app cá nhân đọc Gmail/Chat của tài khoản công ty không: user chọn thử luôn (2026-12-09); bị chặn thì app báo và ngừng tự kiểm (BR-10).
- [ ] Mức pin tiêu hao tối đa chấp nhận được mỗi ngày (quyết sau khi có số đo PoC).

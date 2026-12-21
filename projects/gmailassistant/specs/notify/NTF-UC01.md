# NTF-UC01 — Thông báo thư Gmail và tin Google Chat mới

> Trạng thái: draft · Việc: 2026-12-08-poc-chay-nen, 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-giao-dien-lich-thu-chat, 2026-12-09-pex-sieu-app (chuyển thành tiện ích của Personal Extension), 2026-12-09 bấm thông báo thư (BR-6, SC10), 2026-12-09-chong-sot-thu-chay-nen (BR-7, BR-8, BR-11..13, SC11–SC15), 2026-12-10-on-dinh-tu-kiem (BR-1 mặc định 1 phút, BR-4 đọc phòng cùng lúc, BR-7 ghi "đã báo" khi đọc xong, BR-9 kiểm song song, BR-13 vuốt khỏi đa nhiệm, SC16, SC17), 2026-12-10-kiem-som-va-huong-dan-on-dinh (BR-14, SC19, SC20), 2026-12-10-thu-den-cham-hoac-khong-den (BR-13 dịch vụ đứng, bước kiểm treo, SC21), 2026-12-11-thong-bao-dong-ho (BR-1 tiếng kêu ở thư mới nhất, SC22), 2026-12-21-thong-bao-chat-nguoi-gui (BR-4, BR-5 người gửi trên thông báo Chat, SC23, SC24) · Cập nhật: 2026-12-21

## Mục tiêu
Chủ máy (một người, OPPO Find X8 ColorOS 15 bản Trung Quốc) không nhận được thông báo của app Gmail/Chat một cách đáng tin. App tự kiểm định kỳ các tài khoản đã thêm và phát thông báo Android riêng khi có thư hoặc tin mới, để không bỏ lỡ tin quan trọng, nhất là Google Chat của tài khoản công ty.

## Phạm vi
- Vai trò: chủ máy, cũng là người dùng duy nhất. App tự build, tự cài, không lên Play Store.
- Tài khoản: Gmail cá nhân (@gmail.com) và tài khoản công ty (Google Workspace).
- Nguồn: Gmail API (mọi tài khoản), Google Chat API (chỉ tài khoản Workspace: tìm tin trên mọi phòng chỉ hỗ trợ Workspace Business/Enterprise).
- Ngoài phạm vi: đọc, trả lời, sửa, xoá thư/tin; tải nội dung đầy đủ hay tệp đính kèm; đọc thông báo của app khác; máy chủ hoặc dịch vụ trả phí.

## Quy tắc nghiệp vụ
- BR-1: Giờ thông báo do người dùng đặt: 0..n khung giờ (giờ máy), dùng chung cho mọi ngày trong tuần, không chọn theo thứ. Chưa đặt thì 06:30–22:00.
  - Trong khung giờ: kiểm mục tiêu mỗi 1 hoặc 2 phút (người dùng chọn); chưa chọn thì 1 phút, vì thông báo ổn định được ưu tiên hơn pin (user chốt thứ tự ưu tiên 2026-12-10: ổn định > free > pin > nhẹ máy). Không có chu kỳ ngắn hơn 1 phút; không dùng kênh đẩy tin vì cần máy chủ và tài khoản thanh toán Google Cloud.
  - Ngoài khung giờ: không kiểm, không báo. Xoá hết khung thì app không tự kiểm.
  - Tới đầu khung giờ kế tiếp: kiểm ngay; thư mới chưa đọc tích lại từ lần kiểm trước được báo gộp, chỉ kêu một lần (BR-3 vẫn áp: thư đã đọc ở nơi khác thì không báo).
  - Bấm "Kiểm ngay" ngoài khung giờ vẫn kiểm và báo.
  - Báo gộp (nhiều thư/tin của một tài khoản trong một lần kiểm): tiếng kêu nằm ở thông báo của thư/tin **mới nhất**, các thông báo khác và thông báo tóm tắt "n thư mới" im lặng. Không để tóm tắt kêu thay vì app đồng hồ (Huawei Health, Mi Fitness…) thường bỏ qua thông báo tóm tắt và thông báo im lặng, cả lô sẽ không sang đồng hồ (user chốt 2026-12-11: không cần mỗi thư kêu riêng, chỉ cần đồng hồ nhận ổn định).
  - Đây là mục tiêu; giờ chạy thật do Android/ColorOS quyết định, app ghi lại và hiển thị chu kỳ thực tế.
- BR-2: Gmail chỉ báo thư mới vào Hộp thư đến thuộc tab Chính, Nội dung cập nhật, Diễn đàn. Không báo tab Mạng xã hội, Quảng cáo, và không bao giờ báo thư rác.
- BR-3: Không báo thư/tin đã được đọc (ở thiết bị khác) trước lần kiểm phát hiện ra nó.
- BR-4: Google Chat theo cài đặt thông báo từng phòng của người dùng trong Google Chat:
  - tin nhắn riêng: luôn báo;
  - phòng nhóm: «Tất cả» báo mọi tin, «Chỉ khi nhắc tới bạn» chỉ báo tin @nhắc mình, «Tắt» không báo;
  - phòng đã tắt tiếng: không báo, bất kể cài đặt trên;
  - tin do chính mình gửi: không báo.
  - Cách đọc (2026-12-09): chỉ tài khoản Workspace; quyền Chat xin riêng với quyền Gmail (chưa cấp thì Gmail vẫn chạy, tài khoản hiện "Chat: Chưa kết nối"). Mỗi lần kiểm lấy danh sách phòng, chỉ đọc tin ở phòng có hoạt động sau mốc (tối đa 15 phòng, 30 tin mỗi phòng), đọc tối đa 5 phòng cùng lúc (2026-12-10). Cài đặt «Cuộc trò chuyện chính» chỉ báo tin mở chủ đề, trả lời trong chủ đề thì khi được nhắc. Không đọc được cài đặt của phòng thì vẫn báo. Tin đã đọc lấy theo mốc đã đọc của phòng (BR-3).
  - Chat API đọc bằng quyền người dùng chỉ trả mã người gửi, không trả tên. Tên tra qua People API bằng quyền chỉ đọc danh bạ công ty, xin cùng màn **Cấp quyền Chat**; Google từ chối quyền danh bạ (vd IT chặn) thì app xin lại chỉ quyền Chat. Tên đã tra nhớ lại theo tài khoản, mỗi người chỉ tra một lần (2026-12-21).
- BR-5: Nội dung thông báo: ưu tiên phát được thông báo. Có thì hiện người gửi, tiêu đề và vài dòng đầu; không lấy được thì vẫn báo "Có thư/tin mới – <tài khoản>". Màn hình khoá theo cài đặt ẩn nội dung nhạy cảm của Android.
  - Tin Chat là tin của từng người nên người gửi phải thấy ngay (user chốt 2026-12-21): tin nhắn riêng có tiêu đề là **tên người gửi**, dòng chính là nội dung; phòng và nhóm chat có tiêu đề là **tên phòng** (nhóm chat không đặt tên thì "Nhóm chat"), dòng chính là "**Người gửi**: nội dung".
  - Chưa tra được tên người gửi (chưa cấp quyền danh bạ, IT chặn, người ngoài danh bạ, lỗi mạng, tra quá 6 giây): tin nhắn riêng ghi "Tin nhắn riêng", phòng chỉ hiện nội dung; vẫn báo, không làm hỏng lần kiểm Chat.
- BR-6: Bấm thông báo thư (kể cả thông báo gộp "n thư mới") mở app Gmail **từ đầu**, ở danh sách thư (thư mới trên cùng), không mở lại màn đang xem dở. Thông báo thư có nút **Xem thư** mở đúng thư đó trên Gmail web bằng trình duyệt mặc định (chưa chọn mặc định thì Chrome), đúng tài khoản nhận; vì app Gmail Android không cho app khác mở thẳng một thư, link Gmail giao cho app Gmail chỉ ra hộp thư đến (user chốt 2026-12-09). Bấm thông báo tin Chat mặc định cũng mở app Gmail (Gmail có sẵn mục Chat của tài khoản công ty); cài đặt ở tab Thiết lập cho chọn mở app Google Chat (2026-12-09). Máy không có app đã chọn thì mở app còn lại. Gmail Assistant không tự hiển thị nội dung.
- BR-7: Mỗi thư/tin chỉ báo một lần, kể cả khi app bị dừng giữa chừng rồi chạy lại. Chấp nhận việc app Gmail/Chat cũng tự báo cùng tin (báo 2 lần).
  - App ghi "đã báo" trước rồi mới phát: bị giết đúng giữa hai bước thì thà sót một thông báo còn hơn báo lặp.
  - Chỉ ghi "đã báo" khi đã đọc xong mọi thư (metadata) hoặc mọi phòng Chat của tài khoản trong lần đó. Lỗi giữa chừng (mạng, Google) thì lần đó không ghi gì và không dời mốc, lần sau đọc lại đủ (2026-12-10). Trước đây thư/tin đọc được trước chỗ lỗi bị ghi "đã báo" mà không phát, và mất hẳn.
  - Thông báo chưa hiện được (chưa cho phép thông báo, thông báo của app bị tắt, hoặc kênh "Thư mới" / "Tin Chat mới" bị tắt) thì **chưa xét** thư/tin của kênh đó và **không dời mốc đồng bộ**; tài khoản hiện "Thông báo đang tắt". Cho phép lại thì lần kiểm sau báo các thư/tin đang chờ (2026-12-09). Trước đây thư bị ghi "đã báo" dù người dùng không thấy, và mất hẳn.
- BR-8: Lần kiểm đầu tiên của một tài khoản, và lần đồng bộ lại khi mốc đồng bộ hết hạn, không báo dồn thư/tin cũ.
  - Đồng bộ lại (Gmail trả 404 vì mốc quá cũ, tức app lâu không kiểm được tài khoản): phát một thông báo trạng thái "Có thể đã bỏ lỡ thư", bấm vào mở app Gmail, vì app không còn biết thư nào tới trong khoảng đó (2026-12-09).
- BR-9: Một tài khoản lỗi (mất quyền, hết hạn, bị quản trị viên chặn) không làm dừng các tài khoản khác; tài khoản lỗi được báo cho người dùng kèm cách xử lý. Mỗi lần kiểm hỏi mọi tài khoản cùng lúc (trong một tài khoản: Gmail trước, Chat sau), nên tài khoản chậm không làm trễ hay làm mất lượt của tài khoản khác; phần Chat của tài khoản nào đã quá 40 giây tính từ đầu lần kiểm thì để lần sau (2026-12-10).
- BR-10: Bị quản trị viên (IT) công ty chặn thì báo rõ là do IT, không báo chung chung "lỗi quyền":
  - Google trả lỗi chặn theo chính sách tên miền (Gmail: 403 lý do `domainPolicy`): phát thông báo hệ thống "IT công ty đã chặn …", tab Tổng quan có cảnh báo và hiện tài khoản lỗi ở khối Tài khoản, tiện ích cũng hiện;
  - bị chặn thì **ngừng tự kiểm** tài khoản đó (không gọi Google), để không để lại hàng trăm lần gọi thất bại trong nhật ký của IT. Chỉ khi người dùng bấm Kiểm ngay (trong app hay trên tiện ích) hoặc Cấp lại quyền thì thử lại; vẫn bị chặn thì báo lại;
  - thêm hoặc cấp lại quyền cho tài khoản không phải @gmail.com mà thất bại: câu lỗi nhắc trường hợp màn Google ghi "bị quản trị viên chặn" (`admin_policy_enforced`), chỉ IT mở được;
  - mỗi tài khoản có vấn đề cần người dùng biết (bị IT chặn, cần cấp lại quyền, Google từ chối): khối Tài khoản ở tab Tổng quan hiện chấm vàng hoặc đỏ, lý do và cách xử lý nằm trong popup của tài khoản (NTF-UC02/BR-9). Lỗi thoáng qua (mạng, Google lỗi tạm) vẫn đỏ nhưng không có lời giải thích, lần kiểm sau tự hết;
  - lần thử lại thành công thì hết bị chặn: bỏ cảnh báo và thông báo, chấm về xanh, tự kiểm lại như thường.
  - Google Chat: Chat API trả 403 dù đã bật API và đã cấp quyền thì coi là bị chặn (thường do IT), xử lý như trên nhưng chỉ ngừng phần Chat; 404 là chưa cấu hình Chat app, 403 `SERVICE_DISABLED` là chưa bật Chat API, thiếu quyền thì nhắc Cấp quyền Chat.
- BR-11: Mỗi lần kiểm, mỗi tài khoản báo từng thư cho tối đa **20 thư mới nhất** (lấy metadata của chừng ấy thư). Nhiều hơn (vd sau khi mất mạng lâu) thì phần còn lại, cũ hơn, báo chung **một** thông báo "Còn n thư mới khác" trong nhóm thư của tài khoản, bấm vào mở app Gmail; n đếm cả thư chưa lọc theo tab (BR-2). Thông báo này chỉ kêu khi lần đó không có thư lẻ nào được báo (2026-12-09).
- BR-12: Google giới hạn tần suất (429, hoặc 403 lý do `rateLimitExceeded` / `userRateLimitExceeded`) hay máy chủ Google lỗi (5xx): **giãn lần tự kiểm** của nguồn đó (Gmail và Chat của mỗi tài khoản giãn riêng) 2, 4, 8, 16 rồi tối đa 30 phút theo số lần lỗi liền nhau; Google gửi `Retry-After` dài hơn thì theo Google, cũng không quá 30 phút. Trong lúc giãn, tài khoản hiện "Google giới hạn hoặc đang lỗi · tạm giãn lần kiểm". Bấm Kiểm ngay (trong app hay trên tiện ích) vẫn gọi Google. Một lần kiểm được bình thường thì về chu kỳ cũ; lỗi khác (mạng…) không đổi trạng thái giãn (2026-12-09).
- BR-13: Tự hồi phục và báo khi chạy nền hỏng (2026-12-09):
  - process khởi động lại mà lần chết trước do người dùng dừng app (Android ghi `USER_REQUESTED` / `USER_STOPPED`: Buộc dừng, trình quản lý tác vụ, một số máy cả khi dọn khỏi đa nhiệm) thì Android đã huỷ mọi báo thức: đặt lại chuỗi kiểm sau 5 giây, không đợi bộ gác;
  - trong giờ thông báo mà **quá 30 phút** không có lần kiểm nào (tính từ lần kiểm cuối, hoặc từ đầu khung giờ nếu muộn hơn): bộ gác phát một thông báo trạng thái "Lâu chưa kiểm được thư" (chỉ kêu lần đầu), widget hiện "Lâu chưa kiểm được"; tab Tổng quan cảnh báo (NTF-UC02/BR-2). Lần kiểm kế tiếp gỡ thông báo;
  - người dùng vuốt app khỏi đa nhiệm (thói quen của chủ máy, 2026-12-10) trong lúc dịch vụ nền đang chạy: hẹn báo thức 5 giây để dịch vụ chạy lại nếu process bị giết theo; dịch vụ còn sống thì báo thức bỏ qua và đặt lại báo thức dự phòng. Máy coi vuốt là Buộc dừng (ghi `USER_REQUESTED` / `USER_STOPPED`) thì báo thức bị huỷ, app chỉ chạy lại khi mở app (ý trên); hướng dẫn khuyên khoá thẻ app trong đa nhiệm;
  - dịch vụ nền bị giết vì lý do khác (ColorOS dọn): báo thức dự phòng bật lại sau một chu kỳ cộng 30 giây (1 phút → 90 giây; trước 2026-12-10 là 3 phút);
  - dịch vụ nền còn chạy nhưng đã quá một chu kỳ cộng 30 giây không có lần kiểm nào (vòng lặp đứng: một bước kiểm treo, hoặc hệ thống cho máy ngủ dù dịch vụ giữ máy thức): báo thức dự phòng, hay báo thức do bộ gác đặt, **kiểm thay ngay** rồi đặt lại dự phòng, nhật ký ghi `service_stalled`. Dịch vụ vừa kiểm trong chu kỳ thì báo thức chỉ đặt lại dự phòng (2026-12-10);
  - một bước kiểm treo không được chặn các lần kiểm sau: Google Play services quá **15 giây** không trả quyền thì bỏ lượt tài khoản đó ("Google Play services chậm trả quyền · thử lại lần sau", chấm đỏ như lỗi mạng, không nhắc cấp lại quyền); kiểm một tài khoản quá **60 giây** thì bỏ tài khoản đó ở lần này ("Quá lâu chưa xong · thử lại lần sau"). Lần kiểm sau tự thử lại (2026-12-10);
  - giới hạn: bộ gác cũng có thể bị hệ thống đóng băng, khi đó chỉ thấy cảnh báo lúc mở app.
- BR-14: Kiểm sớm hơn chu kỳ khi dịch vụ nền đang chạy (cách chạy Ưu tiên thông báo chính xác, trong giờ thông báo) (2026-12-10):
  - bật màn hình mà lần kiểm cuối đã cách **≥ 30 giây**: kiểm ngay, để thư tới giữa hai lượt hiện lúc cầm máy lên;
  - có mạng (bật Wi-Fi, chuyển 4G…) mà lần kiểm gần nhất có tài khoản lỗi mạng (Gmail hay Chat), đã cách **≥ 10 giây**: kiểm ngay. Lần trước kiểm được bình thường thì đổi mạng không kiểm thêm;
  - lần kiểm sớm thay lượt chu kỳ, chu kỳ tính lại từ lần đó; không chạy chồng lần kiểm. Nhật ký ghi nguồn kích hoạt `screen_on` / `network`;
  - cách chạy Ưu tiên tối ưu pin không có kiểm sớm: Android 8+ chỉ cho nhận tín hiệu bật màn hình khi app đang chạy, mà lúc đó app thường không chạy.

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

Scenario: NTF-UC01-SC16 Nhiều tài khoản kiểm cùng lúc
  Given theo dõi 5 tài khoản, tài khoản thứ nhất mạng chậm 30 giây
  And tài khoản thứ năm có thư mới ở tab Chính
  When tới lần kiểm
  Then thư của tài khoản thứ năm được báo ngay, không chờ tài khoản thứ nhất
  And nếu hai tài khoản cùng xét một lúc thì mỗi thư vẫn chỉ được báo một lần

Scenario: NTF-UC01-SC17 Vuốt app khỏi đa nhiệm trong giờ thông báo
  Given đang theo dõi ở cách chạy Ưu tiên thông báo chính xác, chu kỳ 1 phút
  When người dùng vuốt Personal Extension khỏi màn đa nhiệm và ColorOS giết process
  Then khoảng 5 giây sau dịch vụ nền chạy lại và kiểm thư
  When dịch vụ nền bị ColorOS giết mà không có thao tác vuốt
  Then chậm nhất 90 giây sau dịch vụ chạy lại

Scenario: NTF-UC01-SC18 Lỗi mạng giữa lúc đọc thư không làm mất thư
  Given tài khoản có 3 thư mới ở tab Chính
  When đọc được metadata thư 1 nhưng thư 2 lỗi mạng
  Then lần đó không báo thư nào và không ghi thư nào là đã báo
  When lần kiểm sau đọc được cả 3 thư
  Then cả 3 thư được báo

Scenario: NTF-UC01-SC19 Bật màn hình thì kiểm ngay
  Given đang theo dõi ở cách chạy Ưu tiên thông báo chính xác, chu kỳ 1 phút, trong giờ thông báo
  And lần kiểm cuối cách đây 40 giây và có thư mới tới sau lần đó
  When người dùng bật màn hình
  Then app kiểm ngay và báo thư đó, lượt kế tiếp sau 1 phút tính từ lần này
  When người dùng tắt rồi bật lại màn hình sau 10 giây
  Then app không kiểm thêm

Scenario: NTF-UC01-SC20 Có mạng lại sau lần kiểm lỗi mạng
  Given lần kiểm gần nhất lỗi mạng ở một tài khoản
  When máy có mạng trở lại sau 15 giây
  Then app kiểm ngay, không chờ hết chu kỳ
  Given lần kiểm gần nhất bình thường
  When máy chuyển từ Wi-Fi sang 4G
  Then app không kiểm thêm

Scenario: NTF-UC01-SC21 Dịch vụ nền còn chạy nhưng đã ngừng kiểm
  Given cách chạy Ưu tiên thông báo chính xác, chu kỳ 1 phút, trong giờ thông báo
  And dịch vụ nền vẫn chạy nhưng lần kiểm cuối đã cách 91 giây (Google Play services không trả quyền)
  When báo thức dự phòng kêu
  Then app kiểm thay ngay và đặt lại báo thức dự phòng
  And Play services quá 15 giây không trả quyền thì tài khoản hiện "Google Play services chậm trả quyền · thử lại lần sau", không nhắc cấp lại quyền
  And các lần kiểm sau vẫn chạy
  Given lần kiểm cuối mới cách 60 giây
  When báo thức dự phòng kêu
  Then app chỉ đặt lại báo thức dự phòng, không kiểm thêm

Scenario: NTF-UC01-SC22 Báo gộp vẫn sang được đồng hồ
  Given tài khoản có 3 thư mới tới lúc 09:01, 09:02, 09:03 trong cùng một lần kiểm
  When app phát thông báo
  Then điện thoại kêu một lần, bằng thông báo của thư 09:03
  And thông báo của thư 09:01, 09:02 và thông báo tóm tắt "3 thư mới" im lặng
  And app đồng hồ bỏ qua thông báo tóm tắt và thông báo im lặng thì đồng hồ vẫn rung với thư 09:03

Scenario: NTF-UC01-SC23 Thông báo Chat hiện người gửi
  Given tài khoản công ty đã cấp quyền Chat kèm quyền danh bạ
  When Nguyễn Văn A nhắn riêng "Chiều nay họp nhé"
  And Trần Thị B nhắn "Họp lúc 3h" trong phòng "Nhóm Dự án"
  Then thông báo tin riêng có tiêu đề "Nguyễn Văn A", dòng chính "Chiều nay họp nhé"
  And thông báo tin phòng có tiêu đề "Nhóm Dự án", dòng chính "Trần Thị B: Họp lúc 3h"

Scenario: NTF-UC01-SC24 Không tra được tên người gửi vẫn báo
  Given tài khoản công ty có quyền Chat nhưng IT chặn quyền danh bạ
  When Nguyễn Văn A nhắn riêng "Chiều nay họp nhé"
  Then thông báo có tiêu đề "Tin nhắn riêng", dòng chính "Chiều nay họp nhé"
  And lần kiểm Chat vẫn ghi kết quả bình thường
```

## Cài đặt
Code PoC. Bổ sung 2026-12-09 cho BR-1, BR-4 (Google Chat), BR-5, BR-10:

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 giờ thông báo | lịch, mặc định, lần kiểm kế tiếp `plugins/gmail/src/main/java/com/personalextension/gmail/NotifySchedule.kt:66`, `plugins/gmail/src/main/java/com/personalextension/gmail/NotifySchedule.kt:98`; lên lịch `plugins/gmail/src/main/java/com/personalextension/gmail/AlarmScheduler.kt:28`; ngoài giờ không kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/CheckReceiver.kt:42`; báo gộp kêu một lần `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:188`; bộ chỉnh giờ `plugins/gmail/src/main/java/com/personalextension/gmail/ui/SettingsTab.kt:125` | `NotifyScheduleTest.kt` (SC5, SC6); SC7 kiểm trên máy thật |
| BR-1 báo gộp kêu ở thư/tin mới nhất | chọn thư `plugins/gmail/src/main/java/com/personalextension/gmail/NotifyRules.kt:17`; thư `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:188`, tin Chat `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:204`; tóm tắt im lặng `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:349` | `NotifyRulesTest.kt` (SC22); đồng hồ thật kiểm trên máy |
| BR-4 Google Chat | lọc tin `plugins/gmail/src/main/java/com/personalextension/gmail/ChatFilter.kt:39`, tài khoản Workspace `plugins/gmail/src/main/java/com/personalextension/gmail/ChatFilter.kt:55`; gọi Chat API `plugins/gmail/src/main/java/com/personalextension/gmail/ChatApi.kt:27`, `plugins/gmail/src/main/java/com/personalextension/gmail/ChatApi.kt:74`; quyền xin riêng `plugins/gmail/src/main/java/com/personalextension/gmail/GoogleAuth.kt:30`; lần kiểm Chat `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:303`; thông báo `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:204`; nút Cấp quyền Chat `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:216` | `ChatFilterTest.kt` (SC3), `RunSummaryTest.kt` |
| BR-4 đọc phòng cùng lúc | `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:344`, một phòng `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:272` | (thời gian lần kiểm: `duration_ms` trên máy) |
| BR-6 bấm thông báo | app mở cho tin Chat `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:412`, mở app (thư: mở từ đầu) `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:420`; nút Xem thư `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:302`, link web `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:49`, chọn trình duyệt `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:435`, `plugins/gmail/src/main/AndroidManifest.xml:19`; cài đặt `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:30`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/SettingsTab.kt:75` | `MailTextTest.kt` (link SC10); mở app, trình duyệt kiểm trên máy |
| BR-10 báo IT chặn | mã lý do lỗi `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:25`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:125`; mã kết quả, ngừng tự kiểm, chú thích dấu * `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:102`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:136`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:145`; bỏ qua khi tự kiểm, báo, tự gỡ `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:170`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:244`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:467`; cấp lại quyền `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:284`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:294`; câu lỗi khi thêm tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/AuthError.kt:21`; popup `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:212`, cảnh báo `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:72` | `AdminBlockTest.kt` (SC8, SC9) |
| BR-5 nội dung thông báo | tên người gửi, đoạn trích `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:9`, `plugins/gmail/src/main/java/com/personalextension/gmail/MailText.kt:28`; đoạn trích lấy kèm request metadata `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:94`; dựng thông báo, gom theo tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:258`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:349` | `MailTextTest.kt` |
| BR-5 người gửi trên thông báo Chat | dựng chữ `plugins/gmail/src/main/java/com/personalextension/gmail/ChatText.kt:16`, dùng ở `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:217`; tra tên `plugins/gmail/src/main/java/com/personalextension/gmail/PeopleApi.kt:15`, lần kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:353`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:369`; nhớ tên `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:128`, `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:137`; quyền danh bạ `plugins/gmail/src/main/java/com/personalextension/gmail/GoogleAuth.kt:42`, xin kèm quyền Chat, từ chối thì xin lại chỉ Chat `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:220`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:78` | `ChatTextTest.kt` (SC23, SC24) |
| BR-7 thông báo tắt thì giữ thư | kênh hiện được không `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:78`; chặn trước khi xét thư / tin `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:416`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:326`; mã `notify_off` `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:84` | `RunSummaryTest.kt` (SC11); bật/tắt kênh kiểm trên máy |
| BR-7 ghi "đã báo" khi đọc xong | thư `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:452`, tin Chat `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:356` | (SC18: cần giả lỗi mạng, kiểm bằng nhật ký trên máy) |
| BR-9 kiểm song song, mặc định 1 phút | các tài khoản cùng lúc `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:93`, một tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:159`; danh sách đã báo dùng chung có khoá `plugins/gmail/src/main/java/com/personalextension/gmail/SeenIds.kt:18`, `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:162`; mặc định 1 phút `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:35` | `SeenIdsTest.kt` (SC16: mỗi thư một lần khi nhiều tài khoản cùng ghi); thời gian lần kiểm xem `duration_ms` trong nhật ký trên máy |
| BR-8 đồng bộ lại thì báo có thể bỏ lỡ | `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:425`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:132` | — |
| BR-11 giới hạn 20 thư, phần vượt | `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:15`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:18`; `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:438`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:456`; thông báo `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:107` | `SyncRulesTest.kt` (SC12) |
| BR-12 giãn lần thử | nhận lỗi, thời gian giãn, bỏ qua khi tự kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:21`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:30`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:37`; 403 giới hạn tần suất `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:99`; `Retry-After` `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:28`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailApi.kt:32`; Gmail, Chat `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:175`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:200`, ghi/xoá `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:230`, `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:86` | `SyncRulesTest.kt` (SC13), `RunSummaryTest.kt` |
| BR-13 hồi phục, lâu không kiểm được | người dùng dừng app `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:83`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunLog.kt:109`, `plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:34`; lâu không kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:47`, bộ gác `plugins/gmail/src/main/java/com/personalextension/gmail/WatchdogWorker.kt:42`, thông báo `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:155`, gỡ `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:144`, widget `plugins/gmail/src/main/java/com/personalextension/gmail/StatusWidget.kt:47` | `SyncRulesTest.kt` (SC14, SC15); Buộc dừng, nằm yên > 30 phút kiểm trên máy |
| BR-13 vuốt khỏi đa nhiệm, dự phòng chu kỳ + 30 giây | `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:121`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:73`; dự phòng `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:59`, `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:105`; báo thức trùng lúc dịch vụ còn sống `plugins/gmail/src/main/java/com/personalextension/gmail/CheckReceiver.kt:54`; hướng dẫn khoá thẻ `plugins/gmail/src/main/java/com/personalextension/gmail/ui/GuideTab.kt:90` | `SyncRulesTest.kt` (SC17); vuốt app khỏi đa nhiệm kiểm trên máy |
| BR-13 dịch vụ đứng, bước kiểm treo | điều kiện `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:66`, kiểm thay `plugins/gmail/src/main/java/com/personalextension/gmail/CheckReceiver.kt:55`; giới hạn chờ quyền `plugins/gmail/src/main/java/com/personalextension/gmail/GoogleAuth.kt:70`, lưới mỗi tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:97`; mã kết quả `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:93`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:96`, không bắt cấp quyền `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:172` | `SyncRulesTest.kt`, `RunSummaryTest.kt` (SC21); Play services treo, CPU ngủ khi tắt màn hình kiểm bằng nhật ký trên máy (`service_stalled`, `auth_timeout`) |
| BR-14 kiểm sớm khi bật màn hình, có mạng lại | điều kiện `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:96`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:99`, `plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:105`, lỗi mạng của lần kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:39`; tín hiệu `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:49`, `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:55`, đăng ký `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:89`, vòng lặp chờ tín hiệu `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:111`, gỡ `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:130`; nhãn nguồn `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:273` | `SyncRulesTest.kt` (SC19, SC20), `RunSummaryTest.kt` (SC20); bật màn hình, mất mạng kiểm trên máy |

## Câu hỏi mở
- [x] IT công ty có cho app cá nhân đọc Gmail/Chat của tài khoản công ty không: user chọn thử luôn (2026-12-09); bị chặn thì app báo và ngừng tự kiểm (BR-10).
- [ ] Mức pin tiêu hao tối đa chấp nhận được mỗi ngày (quyết sau khi có số đo PoC).

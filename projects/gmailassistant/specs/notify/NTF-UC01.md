# NTF-UC01 — Thông báo thư Gmail và tin Google Chat mới

> Trạng thái: draft · Việc: 2026-12-08-poc-chay-nen, 2026-12-09-giao-dien-va-cap-quyen · Cập nhật: 2026-12-09

## Mục tiêu
Chủ máy (một người, OPPO Find X8 ColorOS 15 bản Trung Quốc) không nhận được thông báo của app Gmail/Chat một cách đáng tin. App tự kiểm định kỳ các tài khoản đã thêm và phát thông báo Android riêng khi có thư hoặc tin mới, để không bỏ lỡ tin quan trọng, nhất là Google Chat của tài khoản công ty.

## Phạm vi
- Vai trò: chủ máy, cũng là người dùng duy nhất. App tự build, tự cài, không lên Play Store.
- Tài khoản: Gmail cá nhân (@gmail.com) và tài khoản công ty (Google Workspace).
- Nguồn: Gmail API (mọi tài khoản), Google Chat API (chỉ tài khoản Workspace: tìm tin trên mọi phòng chỉ hỗ trợ Workspace Business/Enterprise).
- Ngoài phạm vi: đọc, trả lời, sửa, xoá thư/tin; tải nội dung đầy đủ hay tệp đính kèm; đọc thông báo của app khác; máy chủ hoặc dịch vụ trả phí.

## Quy tắc nghiệp vụ
- BR-1: Lịch kiểm theo khung giờ (giờ máy):
  - 06:30–22:00: mục tiêu mỗi 1–2 phút.
  - 22:00–06:30: mục tiêu mỗi 30 phút.
  - Đây là mục tiêu; giờ chạy thật do Android/ColorOS quyết định, app ghi lại và hiển thị chu kỳ thực tế.
- BR-2: Gmail chỉ báo thư mới vào Hộp thư đến thuộc tab Chính, Nội dung cập nhật, Diễn đàn. Không báo tab Mạng xã hội, Quảng cáo, và không bao giờ báo thư rác.
- BR-3: Không báo thư/tin đã được đọc (ở thiết bị khác) trước lần kiểm phát hiện ra nó.
- BR-4: Google Chat theo cài đặt thông báo từng phòng của người dùng trong Google Chat:
  - tin nhắn riêng: luôn báo;
  - phòng nhóm: «Tất cả» báo mọi tin, «Chỉ khi nhắc tới bạn» chỉ báo tin @nhắc mình, «Tắt» không báo;
  - phòng đã tắt tiếng: không báo, bất kể cài đặt trên;
  - tin do chính mình gửi: không báo.
- BR-5: Nội dung thông báo: ưu tiên phát được thông báo. Có thì hiện người gửi, tiêu đề (Chat: tên phòng) và vài dòng đầu; không lấy được thì vẫn báo "Có thư/tin mới – <tài khoản>". Màn hình khoá theo cài đặt ẩn nội dung nhạy cảm của Android.
- BR-6: Bấm thông báo mở app Gmail (thư) hoặc Google Chat (tin). Gmail Assistant không tự hiển thị nội dung.
- BR-7: Mỗi thư/tin chỉ báo một lần, kể cả khi app bị dừng giữa chừng rồi chạy lại. Chấp nhận việc app Gmail/Chat cũng tự báo cùng tin (báo 2 lần).
- BR-8: Lần kiểm đầu tiên của một tài khoản, và lần đồng bộ lại khi mốc đồng bộ hết hạn, không báo dồn thư/tin cũ.
- BR-9: Một tài khoản lỗi (mất quyền, hết hạn, bị quản trị viên chặn) không làm dừng các tài khoản khác; tài khoản lỗi được báo cho người dùng kèm cách xử lý.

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

Scenario: NTF-UC01-SC5 Ban đêm kiểm thưa
  Given bây giờ là 23:00
  When app lên lịch lần kiểm kế tiếp
  Then mục tiêu là sau 30 phút
```

## Cài đặt
Code PoC, chưa đủ mọi BR (Chat chưa làm). Bổ sung 2026-12-09 cho BR-5:

| Quy tắc | Code | Test |
|---|---|---|
| BR-5 nội dung thông báo | tên người gửi, đoạn trích `app/src/main/java/app/gmailassistant/MailText.kt:9`, `app/src/main/java/app/gmailassistant/MailText.kt:29`; đoạn trích lấy kèm request metadata `app/src/main/java/app/gmailassistant/GmailApi.kt:74`; dựng thông báo, gom theo tài khoản `app/src/main/java/app/gmailassistant/Notifier.kt:84`, `app/src/main/java/app/gmailassistant/Notifier.kt:127` | `MailTextTest.kt` |

## Câu hỏi mở
- [ ] IT công ty có cho app cá nhân (chưa được Google xác minh) đọc Gmail/Chat của tài khoản công ty không.
- [ ] Mức pin tiêu hao tối đa chấp nhận được mỗi ngày (quyết sau khi có số đo PoC).

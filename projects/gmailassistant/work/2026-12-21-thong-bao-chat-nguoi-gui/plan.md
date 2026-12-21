# Thông báo Chat dạng "người gửi: nội dung"

> Spec: `specs/notify/NTF-UC01.md` (BR-4, BR-5) · Trạng thái: đã code, chờ CI và thử trên máy · Tạo: 2026-12-21

## Yêu cầu

Tin Chat là tin của từng người, nên thông báo cần hiện **người gửi** làm tiêu đề và **nội dung tin** ở dòng chính
(giống thông báo thư đang lấy tên người gửi làm tiêu đề). Hiện tại tiêu đề là tên phòng, tin nhắn riêng thì là
"Tin nhắn riêng" (`Notifier.kt:209-215`).

## Vướng mắc kỹ thuật

Chat API gọi bằng quyền người dùng chỉ trả mã người gửi (`sender.name = users/<id>`), không trả tên hiển thị (đã ghi
ở NTF-UC01/BR-4). Muốn có tên thì phải tra thêm:

- People API `GET people/<id>?personFields=names` (mã `users/<id>` của Chat trùng `people/<id>`), quyền
  `https://www.googleapis.com/auth/directory.readonly` (đọc danh bạ công ty, chỉ đọc).
- Cần: bật **People API** trong Google Cloud project của app; xin thêm quyền này cùng nhóm quyền Chat → người dùng
  bấm **Cấp lại quyền Chat** một lần. IT công ty có thể chặn quyền danh bạ.
- Tra không được (chưa cấp, bị chặn, lỗi mạng) → giữ cách cũ (tên phòng / "Tin nhắn riêng"), không bỏ thông báo
  (BR-5 ưu tiên phát được thông báo).

## Quyết định (user chốt 2026-12-21)

- Dùng People API, quyền `directory.readonly`.
- Tin nhắn riêng: tiêu đề = người gửi, dòng chính = nội dung. Phòng/nhóm: tiêu đề = tên phòng, dòng chính
  "Người gửi: nội dung".
- Quyền danh bạ xin cùng màn Cấp quyền Chat nhưng lấy token riêng; Google từ chối thì xin lại chỉ quyền Chat.

## Việc

- [x] Spec NTF-UC01: BR-4 bỏ câu "không có tên người gửi"; BR-5 ghi dạng mới + nhánh thiếu tên; thêm scenario.
- [x] `GoogleAuth.CHAT_NAMES` (`directory.readonly`) riêng với `CHAT`; `MainActivity` xin kèm khi Cấp quyền Chat, Google từ chối thì xin lại chỉ `CHAT`.
- [x] `PeopleApi` (mới, cùng kiểu `ChatApi`): tra tên theo `users/<id>`, gom nhiều mã một lần (`people:batchGet`).
- [x] `Prefs`: nhớ tên theo mã người gửi của từng tài khoản (không đổi thường xuyên), chỉ tra mã chưa có.
- [x] `CheckRunner.checkChat`: sau khi lọc tin cần báo, tra tên các người gửi chưa nhớ; lỗi tra tên không làm hỏng
  lần kiểm.
- [x] `ChatText` (logic thuần, có test): dựng tiêu đề/nội dung từ tên người gửi, loại phòng, tên phòng.
- [x] `Notifier.chats`: dùng `ChatText`; ảnh đại diện theo tiêu đề (tin riêng: người gửi; phòng: tên phòng).
- [x] Test `ChatTextTest` (tin riêng, phòng nhóm, thiếu tên, tin không chữ).
- [x] ARCHITECTURE-GMAIL bẫy 13, README bước 8 bật People API; dò lại số dòng tham chiếu; `check-docs` 0 lỗi.
- [ ] CI: `testReleaseUnitTest`, `assembleRelease` (chạy khi push).
- [ ] Thử trên máy: bật People API, Cấp lại quyền Chat, nhận tin riêng và tin phòng (SC23); bỏ quyền danh bạ (SC24).
- [x] Commit `dc2742f`, mốc commit ở ARCHITECTURE, ARCHITECTURE-GMAIL.

## Rủi ro

- Thiếu bước bật People API trong Cloud Console → tra tên luôn lỗi 403, thông báo quay về tên phòng (không hỏng).
- Người dùng phải cấp lại quyền Chat một lần sau khi cập nhật.
- Không ghi tên người gửi vào nhật ký (quy ước dự án).

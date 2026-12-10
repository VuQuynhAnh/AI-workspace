# APP-UC02 — Ghi lỗi gần nhất để chép gửi người sửa

> Trạng thái: implemented (đã dùng trên Find X5 Pro: chép được lỗi làm app đóng ở bản 0.2.24) · Việc: 2026-12-09-khoanh-tim-vung-tuy-chinh, 2026-12-10-bao-mat-chong-tan-cong (BR-3, SC3) · Cập nhật: 2026-12-10 · Kiểm ở commit `27ae4ef` (nhánh `main`, 2026-12-10)

## Mục tiêu
Khi app bị Android đóng vì lỗi ("Personal Extension tiếp tục dừng"), chủ máy chép được vị trí lỗi gửi người sửa. Máy dev không cắm được điện thoại để đọc log, nên không có cách nào khác biết app hỏng ở đâu (user đồng ý 2026-12-09).

## Phạm vi
- Vai trò: chủ máy. Áp cho mọi tiện ích (cùng một process).
- Ngoài phạm vi: gửi lỗi tự động lên máy chủ, giữ nhiều lỗi, lỗi không làm app bị đóng (đã bắt và báo bằng câu thường).

## Quy tắc nghiệp vụ
- BR-1: App bị đóng vì lỗi thì lưu **một** bản ghi vào bộ nhớ riêng của app: giờ, phiên bản, tên luồng, stack trace; tối đa 8.000 ký tự (dài hơn thì cắt, ghi "(đã cắt bớt)"). Lỗi sau đè lỗi trước. Ghi xong vẫn để Android đóng app như bình thường.
- BR-2: Có bản ghi thì tab **Cài đặt** của Personal Extension có thẻ **Lỗi gần nhất**: 12 dòng đầu, nút **Chép** (chép cả bản ghi vào bộ nhớ tạm) và **Xoá**. Không có bản ghi thì không có thẻ.
- BR-3: Bản ghi chỉ có vị trí lỗi trong code, không gửi đi đâu; chủ máy tự quyết có gửi hay không. Địa chỉ email và chuỗi giống access token Google (`ya29.…`, `Bearer …`) trong lời lỗi được che thành `<email>`, `<token>` trước khi lưu (2026-12-10), vì lời lỗi của thư viện có thể kèm chúng.

## Scenario
```gherkin
Scenario: APP-UC02-SC1 Lỗi làm app bị đóng
  Given app bị đóng vì lỗi SecurityException lúc 10:00 ở bản 0.2.23
  When tôi mở lại Personal Extension, tab Cài đặt
  Then có thẻ Lỗi gần nhất, dòng đầu "2026-12-09 10:00:00 · bản 0.2.23 · luồng main"
  When tôi bấm Chép
  Then cả bản ghi nằm trong bộ nhớ tạm

Scenario: APP-UC02-SC2 Stack trace quá dài
  Given stack trace dài 20.000 ký tự
  Then bản ghi không quá 8.000 ký tự và kết thúc bằng "(đã cắt bớt)"

Scenario: APP-UC02-SC3 Lời lỗi có email hoặc token
  Given lời lỗi chứa một địa chỉ email và một access token Google
  Then bản ghi hiện <email> và <token> thay cho chúng, vị trí lỗi trong code giữ nguyên
```

## Cài đặt

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 ghi lỗi | `app/src/main/java/com/personalextension/app/CrashLog.kt:18`, `app/src/main/java/com/personalextension/app/CrashLog.kt:47`, gắn lúc khởi động `app/src/main/java/com/personalextension/app/PexApp.kt:10` | `CrashLogTest.kt` (SC1 dòng đầu, SC2) |
| BR-2 thẻ Lỗi gần nhất | `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:172`, `app/src/main/java/com/personalextension/app/ui/PexScreen.kt:186`, `app/src/main/java/com/personalextension/app/MainActivity.kt:78`, `app/src/main/java/com/personalextension/app/MainActivity.kt:80` | (thử trên máy thật) |
| BR-3 không gửi đi | `app/src/main/java/com/personalextension/app/CrashLog.kt:52` (chỉ đọc file riêng của app); che email, token `app/src/main/java/com/personalextension/app/CrashLog.kt:44` | `CrashLogTest.kt` (SC3) |

## Câu hỏi mở
- (không có)

# PersonalExtension — ARCHITECTURE: Gmail Assistant (chạy nền, thông báo)

> Phần riêng của tiện ích Gmail, tách từ `ARCHITECTURE.md` khi file đó chạm ngân sách 15 KB. Đường dẫn tính từ gốc repo `repos/gmailassistant/`. Kiểm ở commit `56ebfcd` (nhánh `main`, 2026-12-10).
> Luật chung (R-*) và bẫy chung vẫn ở `ARCHITECTURE.md`.

## Luồng một lần kiểm

1. Báo thức chính xác (chế độ A, `plugins/gmail/src/main/java/com/personalextension/gmail/AlarmScheduler.kt:45`) hoặc vòng lặp dịch vụ nền (chế độ B) gọi `CheckRunner.run`; lần trùng bị bỏ (`plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:58`).
2. Mọi tài khoản chạy cùng lúc (`async` trong `coroutineScope`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:80`); trong một tài khoản Gmail trước, Chat sau, Chat bỏ khi đã quá 40 giây từ đầu lần kiểm (NTF-UC01/BR-9). Mỗi tài khoản: bỏ qua nếu IT chặn hoặc đang giãn lần thử (NTF-UC01/BR-10, BR-12); kênh thông báo tắt thì dừng trước khi xét thư (BR-7); `history.list` từ mốc → metadata 20 thư mới nhất → lọc tab → ghi "đã báo" → phát (BR-11).
3. Ghi nhật ký CSV, tóm tắt cho tab Tổng quan và widget; gỡ thông báo "Lâu chưa kiểm được".
4. Bộ gác WorkManager 15 phút: chuỗi đứt thì đặt lại, quá 30 phút trong giờ thì báo người dùng (`plugins/gmail/src/main/java/com/personalextension/gmail/WatchdogWorker.kt:42`).

Logic thuần (giới hạn, giãn, ngưỡng, lý do bị dừng) ở `SyncRules` để JUnit chạy được (`plugins/gmail/src/main/java/com/personalextension/gmail/SyncRules.kt:10`, R-LOGIC-01).

## Bẫy

1. **App Gmail không mở thẳng một thư** cho app khác: link `mail.google.com` bị chuyển sang app Gmail và chỉ mở hộp thư đến. Mở đúng thư phải chỉ đích danh trình duyệt (`setPackage`) và khai `<queries>` (`plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:383`, `plugins/gmail/src/main/AndroidManifest.xml:19`).
2. **Buộc dừng huỷ mọi báo thức và job** của app; process chỉ chạy lại khi người dùng mở app (hay bấm widget). `onProcessStart` đọc lý do chết lần trước (`ApplicationExitInfo` `USER_REQUESTED` / `USER_STOPPED`) để đặt lại chuỗi kiểm ngay (`plugins/gmail/src/main/java/com/personalextension/gmail/GmailPlugin.kt:34`). ColorOS dọn đa nhiệm có thể ghi lý do khác (`OTHER`): lưới an toàn là bộ gác báo "Lâu chưa kiểm được".
3. **Thông báo chưa hiện được thì đừng ghi "đã báo":** có quyền nhưng kênh "Thư mới" bị tắt (ColorOS hay tắt sẵn) thì `notify` không lỗi mà cũng không hiện. Kiểm `Notifier.channelOn` trước khi xét thư và không dời mốc (`plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:78`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:366`).
4. **Mốc đồng bộ chỉ dời sau khi xử lý xong** (`plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:413`): đổi thứ tự là sót thư khi app bị giết giữa chừng. Thư vượt 20 bị mốc dời qua nên phải báo chung "Còn n thư mới khác" (`plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:406`).
5. **Danh sách "đã báo" dùng chung giữa các tài khoản chạy song song:** `SeenIds` khoá mọi thao tác, `Prefs.saveSeen` khoá theo chính danh sách khi ghi (`plugins/gmail/src/main/java/com/personalextension/gmail/SeenIds.kt:18`, `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:138`). Bỏ khoá là có thể báo trùng hoặc bản ghi cũ đè bản mới (BR-7). Trạng thái khác trong `Prefs` theo khoá riêng từng tài khoản nên không cần khoá.
6. **Chỉ ghi "đã báo" khi đọc xong cả tài khoản** (`plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:402`, `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:336`): ghi từng thư trong vòng đọc thì lỗi ở thư sau làm các thư trước bị ghi mà không phát, rồi lần lưu sau (của tài khoản khác hay cuối lần kiểm) làm chúng mất hẳn (BR-7).
7. **Một báo thức chờ cho cả app** (cùng requestCode): báo thức vuốt-khỏi-đa-nhiệm 5 giây thay chỗ báo thức dự phòng, nên `CheckReceiver` thấy dịch vụ còn sống phải đặt lại dự phòng (`plugins/gmail/src/main/java/com/personalextension/gmail/CheckReceiver.kt:53`, `plugins/gmail/src/main/java/com/personalextension/gmail/DayService.kt:121`).
8. **`Retry-After` và 403 giới hạn tần suất:** Google có lúc trả 403 lý do `rateLimitExceeded` thay vì 429; xử lý như 429, đừng coi là "IT chặn" (`plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:93`).

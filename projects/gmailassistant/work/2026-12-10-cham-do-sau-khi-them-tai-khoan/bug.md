# Bug — Tài khoản vừa thêm đỏ tới khi mở lại app

> Báo: user, 2026-12-10, bản 0.2.37. Spec: NTF-UC02/BR-9.

## Hiện tượng

Thêm tài khoản Gmail, cấp quyền thành công, chấm trạng thái của tài khoản vẫn đỏ. Chỉ chuyển xanh khi tắt app mở lại hoặc thêm một tài khoản khác.

## Nguyên nhân gốc

1. `MainActivity.finishAdd` lưu tài khoản và mốc đồng bộ nhưng không kiểm. Tóm tắt lần kiểm gần nhất (`Prefs.lastSummary`) chưa có dòng cho tài khoản mới → `ResultText.accountStatus(outcome = null)` = Chưa kết nối (đỏ) (`plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:173`).
2. Lần kiểm nền (dịch vụ, báo thức) có ghi tóm tắt mới, nhưng màn hình chỉ đọc lại Prefs khi `tick` tăng: `onResume` hoặc thao tác của người dùng (thêm tài khoản khác gọi `refresh()`). Vì vậy chấm đứng ở trạng thái cũ.

## Sửa

- `finishAdd` gọi `checkNow()` sau khi thêm thành công.
- `MainActivity` theo dõi khoá `Prefs.KEY_LAST_SUMMARY` (đăng ký ở `onStart`, gỡ ở `onStop`) → `refresh()` mỗi khi một lần kiểm bất kỳ ghi tóm tắt.
- `Prefs.storage(context)` dùng chung tên kho cài đặt cho Prefs và listener.

## Test

Logic nằm ở Activity (Compose, SharedPreferences), không có test JUnit. Kiểm trên máy theo NTF-UC02-SC9: thêm tài khoản → chấm xanh trong vài giây; để app mở qua một lần kiểm nền → chấm cập nhật.

## Kiểm tra

- [ ] CI xanh.
- [x] `node tools/check-docs.mjs`: 0 lỗi (2 cảnh báo sha, hết khi commit).
- [ ] Trên máy: SC9.

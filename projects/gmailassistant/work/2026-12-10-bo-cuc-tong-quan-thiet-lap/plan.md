# Plan — Bố cục: tài khoản ra Tổng quan, tab Thiết lập, sửa icon dấu hỏi (Gmail Assistant)

> Nguồn: user 2026-12-10 "đẩy phần thêm tài khoản ra trang chủ, bỏ ở trong tài khoản đi; đổi tên tab thành Thiết lập; icon tooltip lệch xuống dưới". Spec: NTF-UC02 (BR-1, BR-9, BR-10).

## Việc

1. **Tổng quan (trang chủ) quản lý tài khoản:** thẻ "Tài khoản" gồm danh sách (chấm + địa chỉ + số thư/tin vừa báo), chú thích ba màu, nút **Thêm tài khoản Gmail**, thẻ lỗi khi thêm không được. Bấm dòng → popup có cả **Xoá tài khoản**. Việc cần xử lý của một tài khoản (cấp lại quyền, IT chặn) bấm Xử lý là mở popup của tài khoản đó. Thẻ "Lần kiểm gần nhất" chỉ còn giờ kiểm, lần kế tiếp, nút Kiểm ngay (danh sách tài khoản không lặp hai lần).
2. **Tab Thiết lập** (thay tab Tài khoản, icon bánh răng): giờ thông báo, cách kiểm thư, quyền và thông báo, nhật ký đo. Không còn danh sách hay nút thêm tài khoản.
3. **Icon dấu hỏi lệch xuống:** chữ "?" thừa hưởng chiều cao dòng 24sp của kiểu chữ mặc định trong vòng tròn 18dp nên bị đẩy xuống. Đặt chiều cao dòng bằng cỡ chữ, căn giữa, cắt phần thừa.
4. Chữ hướng dẫn trỏ tới "tab Tài khoản" (thông báo cần cấp lại quyền, tab Hướng dẫn, README) đổi theo bố cục mới.

Mặc định tự chọn: chuyển **cả** danh sách và thao tác xoá ra Tổng quan (không chỉ nút thêm), để tab Thiết lập chỉ còn thiết lập và danh sách không bị lặp.

## File

- [x] `ui/AppScreen.kt` (tab `SETTINGS`), `res/drawable/gmail_ic_tab_settings.xml` (mới), bỏ `gmail_ic_tab_person.xml`.
- [x] `ui/AccountsTab.kt` → `ui/SettingsTab.kt`; `AccountDialog` chuyển sang `ui/OverviewTab.kt`.
- [x] `ui/OverviewTab.kt`: thẻ Tài khoản, popup có Xoá, hành động cảnh báo.
- [x] `ui/Components.kt`: `HelpMark`.
- [x] Chữ: `Notifier.kt`, `ui/GuideTab.kt`; comment `CheckRunner.kt`, `RunSummary.kt`.
- [x] Spec NTF-UC02 (BR-1, BR-9, BR-10, SC), NTF-UC01 (chỗ nhắc tab), glossary, README.

## Rủi ro

- Không biên dịch được trên máy dev; giao diện chỉ thấy được trên máy.

## Kiểm tra

- [ ] CI xanh.
- [x] `node tools/check-docs.mjs`: 0 lỗi; cảnh báo sha ở ARCHITECTURE-GMAIL (CheckRunner, Notifier, RunSummary chỉ đổi chữ một dòng, số dòng giữ nguyên) cập nhật sau khi commit repo con.
- [ ] Trên máy: Tổng quan có thẻ Tài khoản và nút thêm; tab dưới cùng ghi Thiết lập; icon "?" nằm giữa vòng tròn, ngang hàng chữ.

# Plan: tab Tài khoản gọn bằng chấm trạng thái, popup thao tác; giải thích cách chạy nền

> Dự án `gmailassistant` · Repo `repos/gmailassistant/` (`plugins/gmail`) · Lập: 2026-12-09 · Trạng thái: đã duyệt, đã code (2026-12-09)

## Yêu cầu (user, 2026-12-09)
- Hỏi: cách chạy nền "Báo thức chính xác" và "Dịch vụ nền trong giờ thông báo" khác nhau thế nào.
- Gmail đã cấp thì nút "Cấp lại quyền", Chat đã cấp vẫn hiện "Cấp quyền Chat": không thống nhất.
- Trạng thái nhiều chữ: đổi thành chấm màu trước mỗi tài khoản (xanh lá: chạy bình thường, đỏ: chưa kết nối,
  vàng: cần cấp lại quyền). Bấm tài khoản mới hiện popup: trạng thái, cấp lại quyền, xoá.

## Quy tắc nghiệp vụ đổi
- NTF-UC02 thêm BR-9 (tab Tài khoản):
  - Mỗi tài khoản một dòng: chấm màu + địa chỉ. Chấm gộp Gmail và Chat (tài khoản công ty), lấy trạng thái xấu nhất:
    - **Vàng** (cần cấp quyền): Gmail cần cấp lại quyền (hết hạn 7 ngày, `auth_ui`, `auth_*`, 401) hoặc Chat chưa cấp/thiếu quyền (`chat_grant`).
    - **Đỏ** (chưa kết nối): chưa kiểm lần nào, hoặc lỗi không tự cấp quyền được (IT chặn, 403, chưa bật API, mạng, Google lỗi).
    - **Xanh lá**: còn lại (đọc được bình thường).
    - Đỏ xấu hơn vàng, vàng xấu hơn xanh.
  - Dưới danh sách một dòng chú thích ba màu.
  - Bấm dòng tài khoản → popup: dòng Gmail, dòng Chat (nếu có) bằng lời như cũ, lời giải thích + cách xử lý (nội dung dấu * cũ);
    nút **Cấp lại quyền Gmail**, nút Chat **Cấp quyền Chat** (chưa từng cấp / thiếu quyền) hoặc **Cấp lại quyền Chat** (đã cấp),
    **Xoá tài khoản** (vẫn hỏi lại), **Đóng**.
- NTF-UC01/BR-10: dấu * ở tab Tài khoản thay bằng chấm + popup; tab Tổng quan giữ như cũ.
- NTF-UC02/BR-10 (Cách kiểm thư): đổi tên "Hẹn giờ từng lần", "Chạy liên tục trong giờ" (user chọn cách 1), dấu ! bấm vào hiện giải thích cụ thể; tab Tổng quan dùng cùng tên.

## Việc
- [x] Logic thuần `ResultText.accountStatus(...)` → xanh/vàng/đỏ, `ResultText.chatGranted(...)`; test `RunSummaryTest`.
- [x] `ui/AccountsTab.kt`: danh sách chấm + địa chỉ, chú thích, popup; bỏ dòng chữ và hàng nút cũ.
- [x] Tên cách chạy nền + dấu ! (`ui/Components.kt`, `ui/AccountsTab.kt`, `ui/OverviewTab.kt`).
- [x] Spec NTF-UC01 (BR-10), NTF-UC02 (BR-9, BR-10, SC5–SC7), README, glossary; ARCHITECTURE không tham chiếu file đã đổi.
- [x] Push → CI xanh (bản 0.2.32, commit `b9493ae`); `check-docs` sạch.
- [ ] User thử trên máy.

## Rủi ro
- Tài khoản công ty không muốn dùng Chat sẽ luôn vàng. Nếu thấy phiền: thêm tuỳ chọn "Không dùng Chat" (chưa làm).

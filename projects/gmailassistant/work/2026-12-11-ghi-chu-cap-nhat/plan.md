# Plan: thẻ cập nhật tóm tắt thay đổi thay vì thông số kỹ thuật

> Spec: `specs/app/APP-UC01.md` (BR-3, thêm SC). Cập nhật: 2026-12-11. Yêu cầu của user: "phần cập nhật ứng dụng, sẽ tóm tắt phần thay đổi nếu update version mới nhất chứ không phải ghi thông số kỹ thuật".

## Hiện trạng (commit `f832040`)
- Thẻ "Có bản mới" hiện 300 ký tự đầu của ghi chú bản phát hành (`app/src/main/java/com/personalextension/app/ui/PexScreen.kt:222`).
- Ghi chú đó do CI viết (`.github/workflows/android.yml:89`): câu "Tải personalextension.apk… cài đè…", **SHA-1 khoá ký**, rồi phần GitHub tự sinh (`--generate-notes`). Repo không dùng PR nên phần tự sinh chỉ có link "Full Changelog". Người dùng chỉ thấy thông số kỹ thuật, không thấy bản mới có gì.
- Chỉ đọc bản mới nhất (`Updater.kt:70`): đang ở 0.2.40 mà bản mới là 0.2.45 thì cũng chỉ thấy ghi chú của 0.2.45.

## Quy tắc mới (APP-UC01/BR-3)
- Thẻ "Có bản mới" hiện **Có gì mới**: danh sách thay đổi của **mọi bản từ sau bản đang cài tới bản mới nhất**, mới trước, mỗi dòng mở đầu bằng tên tiện ích (vd "Khoanh tìm: …", "Gmail: …", "Lịch âm: …", "Ứng dụng: …"). Tối đa 8 dòng, nhiều hơn thì thêm "…và N thay đổi khác".
- Không hiện thông số kỹ thuật (SHA-1, cách cài APK, link changelog). Các thông số này vẫn nằm trên trang GitHub.
- Không lấy được danh sách (mạng, giới hạn GitHub) hoặc các bản không có tóm tắt (bản 0.2.45 trở về trước) thì chỉ hiện tên bản và nút Cập nhật, **không chặn cập nhật**.

## Nguồn tóm tắt (mặc định, chờ user đồng ý)
Tóm tắt lấy **tự động từ tiêu đề commit**. Không thêm bước viết tay mỗi lần phát hành.
- CI: lấy commit từ tag bản trước tới commit đang build. Chỉ giữ `feat`, `fix`, `perf`; bỏ `docs`, `test`, `ci`, `chore`, `refactor` và commit `[skip ci]`. Phạm vi commit đổi thành tên tiện ích: `gmail` → Gmail, `circlesearch` → Khoanh tìm, `lunarcalendar` → Lịch âm, `app` hoặc không có → Ứng dụng. Ghi vào đầu ghi chú bản phát hành, giữa hai dấu `<!-- PEX:CHANGES -->` … `<!-- /PEX:CHANGES -->`. SHA-1 và cách cài để phía dưới, chỉ cho trang GitHub.
- Từ nay tiêu đề commit `feat`/`fix`/`perf` viết theo câu người dùng hiểu được, vì nó thành dòng "Có gì mới". Ghi luật này vào ARCHITECTURE.

## Làm
- [x] `UpdateVersion` (logic thuần, có test): `changesSince(releases, installedCode, max = 8)`: lọc bản có số > bản đang cài, lấy dòng trong khối `PEX:CHANGES`, mới trước, bỏ dòng trùng, cắt theo `max` và trả số dòng còn lại. Bỏ `shortNotes`.
- [x] `Updater`: thêm hàm đọc danh sách bản phát hành (`/releases?per_page=30`), chỉ gọi khi đã thấy có bản mới. Lỗi thì trả rỗng.
- [x] `MainActivity`/`UpdateUi.Available`: mang thêm danh sách thay đổi. `PexScreen`: tiêu đề "Có gì mới", gạch đầu dòng, "…và N thay đổi khác".
- [x] CI `android.yml`: script tạo khối `PEX:CHANGES` từ `git log <tag trước>..HEAD`, bỏ `--generate-notes`. Script đổi tiêu đề commit thành dòng tóm tắt viết bằng Python ngay trong bước CI, như bước README.
- [x] Test `UpdateVersionTest`: SC5 gộp nhiều bản; SC6 bản cũ không có khối; trùng dòng; quá 8 dòng.
- [x] Spec APP-UC01: BR-3 mới, SC5–SC6, bảng Cài đặt. ARCHITECTURE: luật tiêu đề commit thành ghi chú cập nhật.
- [x] `check-docs` sạch, commit `9e1917a`, đẩy `main`, CI xanh: bản 0.2.47 (ghi chú của bản này là bản đầu có khối Có gì mới).
- [ ] User thử trên máy: cập nhật từ 0.2.47 lên bản sau thấy mục Có gì mới.

## Rủi ro
- Lần đầu cập nhật sau thay đổi này, các bản cũ chưa có tóm tắt nên thẻ chỉ có tóm tắt của bản mới.
- Giới hạn 60 lần hỏi GitHub mỗi giờ: thêm một lần hỏi, chỉ khi có bản mới.

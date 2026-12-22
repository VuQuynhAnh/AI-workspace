# Plan: Gộp Chỉ đường vào Chặng đổi pin, tìm điểm khi ngừng gõ 1 giây

> Nguồn: user yêu cầu 2026-12-22: "gộp chỉ đường vào chặng đổi pin. Chặng đổi pin, phần tìm điểm đến mong muốn là khi search sau 1s không nhập nữa sẽ phải filter luôn".
> Spec: `specs/swap/SWP-UC01.md`, `specs/navigation/NAV-UC01.md`, `specs/plugin/PLG-UC01.md`. Repo: `repos/gmailassistant/` (PersonalExtension).
> Trạng thái: user duyệt 2026-12-22 (Photon; hai tab + nút Dẫn đường). Xong: CI xanh, bản 0.2.56; chờ user thử trên máy.

## Bối cảnh đã kiểm (2026-12-22)

- Hai tiện ích là hai module riêng: `:plugins:navrelay` (9 file Kotlin, dịch vụ đọc thông báo `NavListenerService`, kho `navrelay`) và `:plugins:swapplan` (không có việc nền). R-MOD-01 cấm tiện ích phụ thuộc nhau, nên gộp phải là **chuyển code navrelay vào module swapplan**, không thể để swapplan gọi navrelay.
- Quyền đọc thông báo của Android gắn với tên lớp đầy đủ của dịch vụ. Lớp đổi gói (`com.personalextension.navrelay` → `com.personalextension.swapplan`) thì **phải cấp lại quyền đọc thông báo một lần**; quyền cũ trỏ vào lớp không còn tồn tại.
- **Nominatim cấm tự tìm khi đang gõ** (chính sách Nominatim: "Auto-complete search … you must not implement such a service on the client side using the API"). Tìm sau 1 giây ngừng gõ chính là kiểu đó: làm trên Nominatim thì có thể bị chặn theo tên app, kéo theo hỏng cả tra tên nơi đổi pin.
- **Photon** (`photon.komoot.io`, dữ liệu OpenStreetMap, miễn phí, không khoá) làm riêng cho tìm khi gõ; điều kiện: dùng vừa phải. Thử từ máy dev "phủ l" trong khung Việt Nam: ra Cầu Phủ Lý, đường tránh Đồng Văn - Phủ Lý (tỉnh mới Ninh Bình); khung chữ nhật lẫn cả nơi ở Thái Lan nên phải lọc `countrycode = VN`.

## Quyết định (user duyệt 2026-12-22)

### A. Gộp Chỉ đường
- Một tiện ích **Chặng đổi pin** trên màn Tiện ích (bỏ dòng Chỉ đường). Màn tiện ích có hai tab: **Lập chặng** | **Chỉ đường lên đồng hồ** (nội dung tab sau giữ nguyên như màn Chỉ đường hiện tại).
- Chuyển 9 file navrelay sang gói con `com.personalextension.swapplan.nav`, test theo; tài nguyên `navrelay_*` → `swapplan_nav_*` (R-RES-01); manifest gộp (quyền thông báo, vị trí nền, dịch vụ đọc thông báo, `<queries>` Google Maps); `SwapPlanPlugin.components` = dịch vụ đọc thông báo, `onEnable`/`onDisable` lấy từ `NavRelayPlugin`. Xoá module navrelay ở `settings.gradle.kts`, `app/build.gradle.kts`, `PluginRegistry`, bảng `names` của CI.
- Cài đặt chỉ đường chuyển sang kho `swapplan` (khoá tiền tố `nav_`). Không chép giá trị cũ: chỉ có 3 lựa chọn (bật chuyển, mốc báo, ngưỡng tốc độ), đằng nào cũng phải cấp lại quyền đọc thông báo.
- Kênh thông báo giữ id cũ nếu được, để cài đặt kênh trên máy không mất.
- Nút **Dẫn đường** (user chọn) ở mỗi lần đổi và điểm đến: mở Google Maps dẫn đường kiểu xe hai bánh (`google.navigation:q=<toạ độ>&mode=l`), chỉ dẫn tự lên đồng hồ. Nút Bản đồ giữ nguyên.

### B. Tìm khi ngừng gõ
- Gõ ở ô điểm đi/điểm đến, ngừng 1 giây thì tự tìm và hiện danh sách (tối đa 5 nơi ở Việt Nam). Gõ tiếp thì huỷ lượt tìm cũ, kết quả cũ không đè kết quả mới. Dưới 2 ký tự thì không tìm, xoá danh sách.
- Nút Tìm / phím Enter vẫn tìm ngay. Toạ độ "vĩ độ, kinh độ" chỉ nhận khi bấm Tìm (đang gõ dở toạ độ thì không tự nhận).
- Tự tìm không khoá cả màn như Lập chặng: chỉ hiện vòng xoay nhỏ trong ô đang gõ.
- Tìm nơi chuyển sang Photon (user chọn). Photon xếp đường, cầu mang tên thành phố lên trước chính thành phố (thử "Phủ Lý" không ra thành phố), nên mỗi lượt tìm gọi hai truy vấn: `osm_tag=place` (3) rồi mọi thứ (8), gộp, bỏ nhãn trùng, tối đa 5. Photon không qua khoá 1 giây; tra tên nơi gần điểm đổi vẫn Nominatim (một lần mỗi điểm, được phép). Khoá chung cách nhau ≥ 1 giây giữ cho mọi máy chủ.

## Việc

- [x] Spec: SWP-UC01 BR-1 (tự tìm 1 giây, Photon), BR-3 (nguồn), BR-7, BR-8 (có dịch vụ nền phần chỉ đường), SC4 + SC mới tự tìm, (nút Dẫn đường nếu chọn); NAV-UC01 phạm vi (thành phần của Chặng đổi pin, giữ mã NAV vì lịch sử việc), BR-7; PLG-UC01 (bốn tiện ích); glossary nếu cần; `CLAUDE.md` dự án.
- [x] Logic thuần có test: `OsmJson.parsePhoton` (lọc VN, ghép nhãn, tối đa 5); quy tắc khi nào tự tìm (độ dài, bỏ toạ độ) tách hàm thuần có test.
- [x] `OsmClient.search` → Photon; `MainActivity`: hẹn tìm 1 giây bằng coroutine `Job` huỷ được; `SwapScreen`: vòng xoay trong ô.
- [x] Chuyển code navrelay (gói `nav`, tài nguyên, manifest, test), hai tab, xoá module navrelay, sửa registry, Gradle, CI.
- [x] Tài liệu: README (bảng tiện ích, cách dùng, cấp lại quyền đọc thông báo), ARCHITECTURE (module, R-PREF-01, R-COMP-01, bẫy 13/14: Nominatim cấm tự tìm, dùng Photon), ARCHITECTURE-SECURITY (chữ đang gõ gửi Photon), `file:line` mới trong spec. Bẫy của Chặng đổi pin tách sang `ARCHITECTURE-SWAP.md` (ARCHITECTURE chạm 15 KB). `node tools/check-docs.mjs` sạch.
- [x] Commit `feat(swapplan)` `02783d4` (R-UPD-01), push `main`. CI lần đầu đỏ ở Unit test: tên test có `:` và `;` (bẫy 8), sửa ở `dcce461`; CI xanh, bản 0.2.56. Workspace `81c0c20` (user bảo push).

## Rủi ro

- Cấp lại quyền đọc thông báo sau khi cập nhật: ghi trong ghi chú cập nhật và README.
- Photon là máy chủ thiện chí của komoot, không cam kết: lỗi thì báo như máy chủ bản đồ khác; vẫn nhập được toạ độ.
- Photon xếp hạng khác Nominatim (dễ ra tên đường trước tên thành phố); thử vài tên quen trên máy.
- Máy dev không build: lỗi biên dịch chỉ lộ ở CI (bẫy 8); việc chuyển gói nhiều file dễ sót import.

## Kết quả

- Repo con: chuyển 7 file + 3 test navrelay sang `plugins/swapplan/.../nav/`, `MainActivity` cũ thành `NavTab.kt`; xoá module `:plugins:navrelay`; `SwapPlanPlugin.components` = dịch vụ đọc thông báo; dịch vụ tự kiểm `PluginSwitch` khi nối (tiện ích đang tắt từ trước). Kênh thông báo giữ id `navrelay_*`. Bảng `names` của CI giữ `navrelay` để đọc commit cũ.
- Test mới (`OsmJsonTest`): SC4 Photon gộp nơi chốn trước, nhãn Photon và lọc VN, gộp tối đa 5, SC9 khi nào tự tìm. Chạy ở CI (máy dev không có JDK).
- `node tools/check-docs.mjs`: 0 lỗi; 2 cảnh báo mốc commit trong ARCHITECTURE-SECURITY, hết khi thay `<chờ>` bằng mã commit.
- CI xanh ở `dcce461`: unit test pass, build APK bản 0.2.56. `check-docs` sạch.
- Còn lại: user thử trên máy: cấp lại quyền đọc thông báo, SC4/SC9/SC10, Photon với tên quen.

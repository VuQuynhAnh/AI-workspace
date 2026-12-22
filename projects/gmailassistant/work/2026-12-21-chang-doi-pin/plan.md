# Plan: Chặng đổi pin (tiện ích mới, phần trước chuyến)

> Nguồn: user yêu cầu 2026-12-21. Họ đi xa trên tuyến lạ, không biết đổi pin ở tủ nào, dò từng tủ trên E-Scooter thì mất thời gian. User chọn hướng "chỉ ra khoảng cần đổi pin", nguồn tìm đường miễn phí, làm phần trước chuyến trước.
> Spec: `specs/swap/SWP-UC01.md`. Repo: `repos/gmailassistant/` (PersonalExtension).

## Bối cảnh đã kiểm (2026-12-21)

- **Không có nguồn công khai về tủ đổi pin:** vgreen.net chỉ có thông số và giá; trang bản đồ `/vi/ban-do-tram-sac` chuyển về trang chủ, không có API hay danh sách. App E-Scooter có số pin từng tủ (user xác nhận), nhưng đọc API nội bộ thì vi phạm điều khoản và cần root.
- **OSRM công cộng chỉ có kiểu xe ô tô, xe đạp, đi bộ** (routing.openstreetmap.de/about.html). Thử Hà Nội → Phủ Lý: OSRM ô tô 59,8 km; Valhalla `auto` 60,0 km có `has_highway: true` (đi cao tốc, xe máy cấm); Valhalla `motor_scooter` 56,6 km `has_highway: false`, có tuỳ chọn `shortest`. Valhalla trả tuyến dạng polyline độ chính xác 6 (đã giải mã thử: 795 điểm, cộng khoảng cách 56,57 km, khớp `summary.length`).
- **Nominatim:** tìm "Phủ Lý", "Chợ Đồng Xuân", "Vinh, Nghệ An" ra đúng (dữ liệu đã theo tỉnh mới). Tra ngược `zoom=14` ra xã/phường và tỉnh.
- **Chính sách FOSSGIS và Nominatim:** tối đa 1 truy vấn/giây, gửi User-Agent hợp lệ, ghi nguồn OpenStreetMap và liên kết sửa bản đồ, không dùng nặng.
- **VinFast E-Scooter:** gói `vn.vinfast.ecosystem`, lấy từ trang tìm kiếm Google Play; trang chi tiết không đọc được.

## Quyết định

- **Đổi từ OSRM sang Valhalla `motor_scooter`** (cùng là máy chủ OpenStreetMap miễn phí, không khoá, của FOSSGIS). OSRM chỉ có tuyến ô tô, sẽ đi cao tốc mà xe máy cấm. User đồng ý 2026-12-21.
- Ưu tiên đường ngắn nhất (`shortest: true`), đúng câu hỏi ban đầu của user.
- Tiện ích id `swapplan`, module `:plugins:swapplan`, tiền tố tài nguyên `swapplan_`, kho `swapplan`, domain spec `SWP`.
- Mạng dùng `HttpURLConnection` và `org.json` của SDK, không thêm OkHttp. Chạy nền bằng coroutines (đã có trong app). Test dùng `org.json` thật (`testImplementation`) như Lịch âm.
- User-Agent `PersonalExtension-Android/<versionName>`: không email, không đường dẫn repo.
- Mặc định tầm đi 70 km, ngưỡng đổi 20 %, khoảng tìm tủ 10 km trước điểm đổi. Ngưỡng đổi đã gánh phần sai số do ước theo quãng đường và do pin ở tủ có thể không đầy 100 %.

## Việc

- [x] Spec SWP-UC01 (draft → approved khi user duyệt), glossary (chặng đổi pin, điểm đổi pin, tầm đi khi pin đầy, ngưỡng đổi), PLG-UC01 (tiện ích thứ năm, SC1, BR-4), `CLAUDE.md` dự án (bảng domain).
- [x] Logic thuần, có JUnit (R-LOGIC-01):
  - [x] `SwapPlanner`: chia chặng, km tìm tủ, pin còn khi tới nơi, kiểm khoảng thông số (BR-2, BR-4, BR-5; SC1–SC3, SC6).
  - [x] `RouteLine`: giải mã polyline6, cộng khoảng cách haversine, lấy điểm ở km X bằng nội suy.
  - [x] `OsmJson`: đọc kết quả tìm và tra ngược của Nominatim, tuyến Valhalla (độ dài, shape, mã lỗi "không có đường"); đọc ô toạ độ "vĩ độ, kinh độ".
- [x] Android:
  - [x] `OsmClient`: HTTPS, User-Agent, timeout, cách nhau ≥ 1 giây, phân loại lỗi (mất mạng, máy chủ, không thấy).
  - [x] `SwapSettings`: kho `swapplan`, gồm thông số và chuyến gần nhất dạng JSON.
  - [x] `SwapPlugin`: không có thành phần nền, `components` rỗng.
  - [x] `MainActivity` (Compose): điểm đi/đến, kết quả tìm, Vị trí hiện tại, thông số, Lập chặng, danh sách lần đổi kèm nút Bản đồ (`geo:`) và E-Scooter, nguồn OSM, câu nhắc.
- [x] Module: `build.gradle.kts`, manifest (INTERNET, vị trí thường, `<queries>` gói E-Scooter và intent `geo`), strings, icon. Đăng ký ở `settings.gradle.kts`, `app/build.gradle.kts`, `PluginRegistry`, bảng `names` của CI (`swapplan: "Chặng đổi pin"`).
- [x] Tài liệu: README (bảng tiện ích, cách dùng, mã nguồn chính), ARCHITECTURE (module, kho, bẫy: OSRM chỉ có ô tô, chính sách FOSSGIS/Nominatim, lỗi chứng chỉ khi gọi từ máy dev), ARCHITECTURE-SECURITY (dữ liệu gửi ra ngoài: chữ tìm kiếm, toạ độ điểm đi/đến tới FOSSGIS/Nominatim), spec sang `implemented` kèm `file:line`.
- [x] Commit `feat(swapplan)` viết theo câu người dùng đọc (R-UPD-01), push `main`. Chạy `check-docs` cho sạch.
- [x] CI xanh: bản 0.2.53 (`pex-v53`), CI ghi README `b3efb3b`.
- [x] Workspace commit con trỏ (`ccae388`, user bảo 2026-12-21).

## Rủi ro

- Máy chủ công cộng không cam kết luôn chạy. Khi đó báo lỗi rõ ràng, chuyến đã lập vẫn còn (BR-6).
- Dữ liệu OSM ở Việt Nam có thể thiếu biển cấm xe máy ở vài đoạn, hoặc thiếu số nhà. Tìm theo tên nơi, phường, xã vẫn tốt.
- Số km chỉ là ước: chở nặng, lên dốc, gió làm tầm đi ngắn hơn. Người dùng chỉnh tầm đi hoặc ngưỡng đổi.
- Tên gói E-Scooter chưa xác nhận trên máy. Sai thì nút báo "chưa cài", sửa một hằng số.
- Máy dev không build được: lỗi biên dịch chỉ lộ ở CI (bẫy 8).

## Kết quả

- Commit `4e9ebbc` (repo con), push `main`. CI xanh (unit test pass, build APK): bản 0.2.53.
- `node tools/check-docs.mjs`: 1062 tham chiếu, 0 lỗi, 0 cảnh báo.
- Chưa thử trên máy: SC4, SC5, SC7 và các câu hỏi mở của SWP-UC01 (tên gói E-Scooter, pin ở tủ có đầy không, tuyến xe máy thật).

## Vòng 2: giao diện (user 2026-12-21: "giao diện hơi xấu, không trực quan"; chọn lộ trình dọc, không bản đồ)

- [x] `SwapPlanner.legs`: chặng kèm pin đầu → cuối (BR-4), test SC2 và chặng 0 km.
- [x] `SwapScreen.kt`: điểm đi/đến kiểu app bản đồ, nút ⇅ (BR-1, SC8), pin hiện tại bằng thanh trượt, tầm đi/ngưỡng đổi một dòng + Sửa (BR-2), lộ trình dọc có thanh pin từng chặng, mốc ⚡, tự cuộn tới kết quả (BR-5).
- [x] Spec SWP-UC01 (BR-1, BR-2, BR-4, BR-5, SC2, SC6, SC8, bảng Cài đặt), README, SECURITY dòng trích.
- [x] Commit `feat(swapplan)` `4fbd46e`, push `main`, CI xanh: bản 0.2.54; mốc commit trong tài liệu; workspace `e7c89af`.
- [ ] User thử giao diện mới trên máy.

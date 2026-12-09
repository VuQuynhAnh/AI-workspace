# Sửa lỗi cấp quyền, chia tab, tiện ích màn hình chính, làm đẹp thông báo

Việc: 2026-12-09-giao-dien-va-cap-quyen · Spec: specs/notify/NTF-UC01.md (BR-5), specs/notify/NTF-UC02.md (mới, draft) · Repo: gmailassistant · Branch: main

## Bối cảnh (phản hồi sau khi cài lên máy thật, 2026-12-09)
1. Đã cài được APK lên Find X8.
2. Giao diện xấu, một màn dài: cần chia tab (thiết lập, thông tin…).
3. Chưa theo dõi được nhiều email cùng lúc.
4. Chưa nhận được thông báo nào.
5. Chọn một email thì báo "Chưa cấp quyền đọc thư cho …".
6. Phần thống kê quá nhiều: màn chính chỉ cần lần kiểm gần nhất; còn lại đưa vào nhật ký.
7. Chưa có tiện ích (widget) trên màn hình chính.
8. Thông báo trên thanh thông báo còn xấu.

## Chẩn đoán từ code
- **(5) là lỗi gốc, kéo theo (3) và (4):** chưa thêm được tài khoản nào thì không có lần kiểm nào báo thư.
  - Câu báo đến từ `MainActivity.kt:68`: màn đồng ý của Google trả `resultCode != RESULT_OK`.
  - Code bỏ luôn `data` trong trường hợp này, nên **mất mã lỗi thật** của Google. Với AuthorizationClient, cấu hình sai (OAuth client Android chưa có hoặc sai package/SHA-1, chưa bật Gmail API) thường trả về đúng nhánh này kèm `ApiException` mã 10 (DEVELOPER_ERROR) trong `data`. Người dùng bấm huỷ thì mã 16 (CANCELED).
  - Chưa khẳng định được nguyên nhân khi chưa có mã lỗi. Bản này hiện mã lỗi và gợi ý cách xử lý để lần thử sau biết chính xác.
  - Phụ: `pendingEmail` không lưu qua lúc Activity bị tạo lại (ColorOS dọn bộ nhớ khi đang ở màn Google) → kết quả bị bỏ im lặng.
- **(3) nhiều tài khoản:** `CheckRunner` đã kiểm mọi tài khoản trong `Prefs.accounts` (`CheckRunner.kt:59`), tài khoản lỗi không chặn tài khoản khác. Không thấy giới hạn một tài khoản trong code; nghi là hệ quả của (5). Xem câu hỏi 1.
- **(4) thông báo:** ngoài (5), ColorOS bản Trung Quốc thường tắt sẵn thông báo nổi (banner) và thông báo màn khoá cho app mới cài. Chưa có cách nào thử thông báo mà không cần thư thật.
- **(8) thông báo xấu:** tiêu đề là nguyên chuỗi `From` (`"Tên" <địa chỉ>`), không có màu, không giờ nhận, không gom theo tài khoản, không có đoạn trích.

9. (Thêm 2026-12-09) Cần nút cập nhật lên bản mới nhất ngay trong app, không phải tải APK tay.

## Cập nhật trong app (yêu cầu 9)
- Luồng:
  1. Tab Thiết lập → **Kiểm tra bản mới**: app hỏi GitHub Releases bản mới nhất, so `versionCode` (lấy từ số trong tag `poc-v<n>`).
  2. Có bản mới thì hiện số bản + ghi chú thay đổi → **Cập nhật**.
  3. App tải `gmailassistant.apk` vào bộ nhớ riêng → gọi `PackageInstaller` cài đè.
- Ràng buộc Android (không né được):
  - phải cho phép app "Cài ứng dụng không rõ nguồn" một lần (`REQUEST_INSTALL_PACKAGES`);
  - mỗi lần cập nhật hệ thống vẫn hỏi xác nhận một lần;
  - cùng khoá ký nên dữ liệu và quyền giữ nguyên.
- ColorOS bản Trung Quốc có thể lại hiện màn "bảo vệ cài đặt" như lần cài đầu.
- **Vướng:** repo private, tải bản phát hành cần đăng nhập GitHub. Hai cách; **user chọn (a)**:
  - **(a) Token GitHub chỉ đọc** (fine-grained, chỉ repo này, quyền Contents: read) dán vào app một lần. Lưu mã hoá bằng Android Keystore, không ghi nhật ký. Repo vẫn private, CI không đổi.
  - **(b) Repo phát hành công khai** riêng, chỉ chứa APK; CI đẩy bản sang đó (cần thêm một Secret token ở CI). App không cần token, nhưng ai có link cũng tải được APK.
- Nghiệp vụ: `specs/app/APP-UC01.md` (domain mới `app`, prefix `APP`).
- Code: `Updater.kt` (GitHub API + tải + PackageInstaller), `UpdateVersion.kt` (so phiên bản, test), receiver nhận kết quả cài, Manifest thêm quyền; CI ghi `versionCode` vào tag như hiện tại (`poc-v<run_number>` = `VERSION_CODE`, cần đối chiếu lại workflow lúc làm).

10. (Thêm 2026-12-09) Có hẳn một tab **Hướng dẫn** thiết lập đơn giản nhất trong app → NTF-UC02/BR-8.

## Câu trả lời của user (2026-12-09)
1. Lỗi cấp quyền: **chưa làm Bước 3 (Google Cloud)**. Đây là nguyên nhân gốc của (3), (4), (5); code chỉ thêm hiện mã lỗi và hướng dẫn.
2. "Nhiều email": thêm email nào cũng lỗi → hệ quả của (5), không làm thêm gì.
3. Đoạn trích trên thông báo: **có**.
4. Cập nhật trong app: **token GitHub chỉ đọc**.

## Thay đổi nghiệp vụ / spec
- NTF-UC01 BR-5: giữ nguyên quy tắc; cài đặt thêm "vài dòng đầu" = đoạn trích (`snippet`) Gmail trả kèm `messages.get` dạng metadata (không tốn thêm request, không tải nội dung thư). Chỉ hiện trên thông báo, không ghi vào nhật ký. User đồng ý (2026-12-09); quy ước dự án đã sửa.
- NTF-UC02 (mới): xem trạng thái theo dõi trong app và trên tiện ích màn hình chính:
  - màn chính chỉ hiện lần kiểm gần nhất;
  - số đo chi tiết ở tab Nhật ký;
  - tiện ích hiện trạng thái và lần kiểm gần nhất, có nút kiểm ngay;
  - lỗi cấp quyền hiện mã lỗi và cách xử lý.

## Thiết kế

**Bố cục 5 tab** (thanh điều hướng dưới, Material 3, màu chủ đạo xanh của icon `#1A73E8`):

| Tab | Nội dung |
|---|---|
| Tổng quan | Công tắc theo dõi; cảnh báo nổi bật khi thiếu quyền hoặc có tài khoản cần cấp lại (bấm chuyển tab); thẻ **Lần kiểm gần nhất**: giờ + "cách đây x phút", kết quả từng tài khoản bằng lời (Ổn · Cần cấp lại quyền · Không có mạng · Lỗi Google 5xx…), số thư mới / đã báo; lần kiểm kế tiếp; nút Kiểm ngay |
| Tài khoản | Danh sách tài khoản kèm trạng thái lần kiểm gần nhất; Cấp lại; Xoá (hỏi xác nhận); Thêm tài khoản; lỗi cấp quyền hiện mã và gợi ý |
| Thiết lập | Chế độ A/B, chu kỳ ban ngày; quyền hệ thống (thông báo, báo thức chính xác, bỏ tối ưu pin, standby bucket, cài đặt app ColorOS); **Gửi thông báo thử**, **Mở cài đặt thông báo** (bật banner/màn khoá trên ColorOS); thông tin app (phiên bản, gói) |
| Hướng dẫn | Các bước thiết lập theo thứ tự, tự đánh dấu ✓; hiện package + SHA-1 để chép cho Google Cloud; lần đầu (chưa có tài khoản) mở thẳng tab này |
| Nhật ký | Toàn bộ số đo hiện có (số lần kiểm, process chết, chuỗi đứt, dữ liệu, bảng khoảng cách theo nhóm, lý do chết) + 30 sự kiện gần nhất dạng đọc được; Xuất CSV, Xoá nhật ký |

**Tóm tắt lần kiểm gần nhất:** `CheckRunner` lưu vào `Prefs` (bộ nhớ riêng của app): thời điểm, nguồn kích hoạt, mã kết quả theo từng tài khoản, số thư mới / đã báo. Địa chỉ email chỉ nằm trong Prefs (đã có sẵn ở đó), **không** vào nhật ký CSV.

**Tiện ích màn hình chính** (AppWidget + RemoteViews, không thêm thư viện):
- Cỡ 3×1 co giãn được.
- Hiện trạng thái (Đang theo dõi / Đã tắt / Có tài khoản lỗi), giờ lần kiểm gần nhất, số thư đã báo, giờ kiểm kế tiếp.
- Nút ↻ kiểm ngay: gửi tới `CheckReceiver`, trigger `widget`, không tính vào số đo chu kỳ giống `manual`. Bấm phần còn lại mở app.
- Cập nhật sau mỗi lần kiểm và khi bật/tắt theo dõi. Không dùng `updatePeriodMillis`, để không đánh thức máy thêm.

**Thông báo:**
- Tiêu đề = tên người gửi (bỏ `<địa chỉ>`; không có tên thì dùng địa chỉ); dòng chính = tiêu đề thư; mở rộng = tiêu đề + đoạn trích (nếu câu hỏi 3 đồng ý).
- Dòng phụ = tài khoản nhận; giờ = giờ thư tới (`internalDate`); màu nhấn xanh; ảnh lớn = vòng tròn chữ cái đầu người gửi.
- Gom theo tài khoản: từ 2 thư trở lên có thông báo tóm tắt "n thư mới".
- Màn khoá: bản ẩn giữ như cũ (BR-5).
- Thông báo trạng thái (cần cấp lại, dịch vụ ban ngày) viết lại gọn, cùng kiểu.

**Cấp quyền:**
- Luôn đọc `data` của màn Google, kể cả khi `resultCode` không OK.
- Bắt `ApiException` → mã trạng thái → câu tiếng Việt kèm cách xử lý: 10 = cấu hình Google Cloud sai package/SHA-1 hoặc chưa bật Gmail API; 16/12501 = đã huỷ; 7 = không có mạng; còn lại hiện mã.
- Lưu `pendingEmail` vào `savedInstanceState`.
- Ghi sự kiện `auth_error` vào nhật ký chỉ với mã số, không có email.

## Checklist

### Spec và tài liệu
- [x] `specs/notify/NTF-UC02.md` → `implemented` (chưa build) + mục Cài đặt có `file:line`; thêm BR-8 tab Hướng dẫn
- [x] `specs/app/APP-UC01.md` (mới) + domain `app` trong CLAUDE.md dự án
- [x] NTF-UC01 BR-5: mục Cài đặt ghi nguồn đoạn trích; sửa quy ước "chỉ metadata" trong `projects/gmailassistant/CLAUDE.md`
- [x] Glossary: `lần kiểm gần nhất`, `tiện ích màn hình chính`, `đoạn trích`, `token GitHub chỉ đọc`
- [x] README repo: Bước 5 theo tab mới, bảng mã lỗi, màn hình app, tiện ích, cập nhật trong app, bảng mã nguồn
- [x] `node tools/check-docs.mjs`

### Code (TDD với phần thuần logic)
- [x] `AuthError.kt` + `AuthErrorTest`
- [x] `MailText.kt` (tên người gửi, chữ cái đầu, màu, giải mã đoạn trích) + `MailTextTest`
- [x] `RunSummary.kt` (tóm tắt, lời cho mã kết quả, chữ tiện ích) + `RunSummaryTest`
- [x] `UpdateVersion.kt` + `UpdateVersionTest`; `SigningInfo.kt` + `SigningInfoTest`; `RunLogTest` (bỏ trigger `widget`)
- [x] `CheckRunner.kt` lưu tóm tắt, cập nhật tiện ích; `GmailApi.kt` lấy `snippet`
- [x] `Notifier.kt` viết lại (tên người gửi, ảnh chữ cái, màu, giờ, đoạn trích, gom theo tài khoản, thông báo thử, kênh cài đặt)
- [x] `MainActivity.kt` (hành động, sửa luồng cấp quyền) + `ui/` (`AppScreen`, `Theme`, `Components`, 5 tab)
- [x] `StatusWidget.kt` + layout/xml/drawable + Manifest; `CheckReceiver` nhận trigger `widget`
- [x] `Updater.kt`, `InstallReceiver.kt`, `SecretStore.kt`, quyền cài trong Manifest

### Kiểm tra
- [ ] Unit test và build ở CI: máy dev không có JDK/Android SDK. Chỉ chạy được khi push lên `main` (**chưa push, chờ user cho phép**).
- [ ] Trên máy (user):
  - làm Bước 3 Google Cloud (package + SHA-1 chép từ tab Hướng dẫn);
  - cài đè APK mới → thêm tài khoản (lỗi thì chụp mã);
  - Gửi thông báo thử; thêm tiện ích; gửi thư thử;
  - lưu token → Kiểm tra bản mới.

## Rủi ro
- Không build được ở máy dev: lỗi biên dịch Compose/RemoteViews chỉ lộ ra ở CI, có thể cần một hai vòng sửa.
- Nếu mã lỗi là 10, phải sửa cấu hình Google Cloud (user làm), code không sửa được.
- ColorOS có thể giới hạn tiện ích của app ngoài cửa hàng hoặc đặt nó trong mục riêng; tên menu chưa kiểm.
- Đổi bố cục không đụng lịch kiểm và nhật ký đo, nên không ảnh hưởng số đo PoC đang chạy.

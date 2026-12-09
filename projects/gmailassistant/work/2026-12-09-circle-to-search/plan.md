# Plan: tiện ích Khoanh tìm (Circle to Search), phương án A

> Spec: `specs/search/CTS-UC01.md`, `specs/search/CTS-UC02.md` (implemented, commit `4576dda`, CI xanh bản 0.2.18). Kiến trúc: `work/2026-12-09-personal-assistant-kien-truc/notes.md` §2.12, §3a.
> Cập nhật: 2026-12-09

## Mục tiêu
Module mới `:plugins:circlesearch` trong Personal Extension: giữ vùng kích hoạt ~4 giây (hoặc ô Cài đặt nhanh) → hộp thoại đồng ý chụp → ảnh màn hình hiện toàn màn hình → khoanh → gửi vùng khoanh sang Google Lens / Gemini / bảng chia sẻ.

## Không làm ở bước này
Phương án B (phiên chụp dài), C (trợ lý số mặc định), OCR, lịch sử tìm, Room/DataStore (giữ SharedPreferences như các tiện ích khác).

## Quyết định mặc định (nói ra để user sửa)
- Tên tiện ích **"Khoanh tìm"**, id `circlesearch`, tiền tố tài nguyên `circle_`, package `com.personalextension.circlesearch`.
- Giao diện cài đặt bằng Compose + `:core:ui` như Gmail (màn khoanh vẽ bằng View tự vẽ cho nhanh và khớp điểm ảnh).
- Vùng mặc định: mép phải, tâm ở 35% chiều cao, 20×120dp, mờ 15%, giữ 4 giây.
- Gửi Lens bằng `ACTION_SEND` + `setPackage("com.google.android.googlequicksearchbox")`, Gemini `com.google.android.apps.bard`; kiểm `resolveActivity` trước, không được thì mờ nút. Luôn có "Chia sẻ…".
- Ảnh tạm trong `cache/capture/`, chia sẻ qua `FileProvider` (`${applicationId}.circlesearch.files`).

## Checklist

### A. Module
- [x] `settings.gradle.kts` include `:plugins:circlesearch`; `plugins/circlesearch/build.gradle.kts` (library, compose, `resourcePrefix = "circle_"`, core:api, core:ui, junit)
- [x] `:app` phụ thuộc module mới; `PluginRegistry.all` thêm `CirclePlugin`

### B. Logic thuần + test (TDD trước)
- [x] `ZoneGeometry`: từ cài đặt + kích thước màn hình (px, mật độ) → toạ độ cửa sổ vùng, kẹp trong màn hình (CTS-UC02-SC3)
- [x] `CropMath`: khung bao các điểm nét khoanh + lề 16px, kẹp trong ảnh, báo quá nhỏ (< 48px) (CTS-UC01-SC2, SC3); đổi toạ độ view → ảnh
- [x] `CircleSettings`: đọc/ghi SharedPreferences `circlesearch`, kẹp giá trị trong khoảng BR-2/BR-3

### C. Vùng kích hoạt (CTS-UC02)
- [x] `TriggerZoneService` (FGS `specialUse`): cửa sổ `TYPE_APPLICATION_OVERLAY`, view tự vẽ dải mờ + tiến trình; giữ đủ thời gian → rung → mở `ConsentActivity`; nhả/kéo xa > 24dp thì huỷ; thông báo thường trực
- [x] Ẩn vùng trước khi chụp, hiện lại sau khi màn khoanh mở
- [x] `BootReceiver`: khởi động lại vùng nếu đang bật
- [x] `CaptureTileService`: ô Cài đặt nhanh "Khoanh tìm" (Android 14+ mở bằng PendingIntent)

### D. Chụp (CTS-UC01/BR-1, BR-5)
- [x] `ConsentActivity` trong suốt: `createScreenCaptureIntent` (Android 14+ ép toàn màn hình bằng `MediaProjectionConfig.createConfigForDefaultDisplay()`); đồng ý → `CaptureService`
- [x] `CaptureService` (FGS `mediaProjection`, khởi động **sau** khi đồng ý): đăng ký callback, `VirtualDisplay` + `ImageReader` đúng kích thước thật, chờ khung hình sau khi hộp thoại tắt (~300ms), bỏ đệm `rowStride`, lưu PNG, dừng chụp ngay, mở `SelectActivity`; lỗi/ảnh đen → báo

### E. Khoanh và gửi (CTS-UC01/BR-2..4)
- [x] `SelectActivity` toàn màn hình, tràn vùng khuyết; `CircleView` vẽ ảnh + nét khoanh; nhấc tay → khung bao (CropMath) → thanh dưới: Google Lens, Gemini, Chia sẻ…, Khoanh lại
- [x] `ShareTargets`: dựng Intent gửi ảnh, kiểm app có nhận không; `FileProvider` + `res/xml/circle_file_paths.xml` chỉ `cache/capture/`; `<queries>` cho hai package Google
- [x] Xoá ảnh cũ khi chụp mới

### F. Màn tiện ích (Compose)
- [x] `MainActivity`: công tắc vùng kích hoạt (kiểm quyền nổi + thông báo, dẫn tới trang cấp quyền), các thanh trượt BR-2/BR-3, "Thử ngay", trạng thái app Google/Gemini, hướng dẫn thêm ô Cài đặt nhanh
- [x] `CirclePlugin`: components = service vùng, service chụp, tile, boot receiver; `onEnable` hiện lại vùng nếu đang bật, `onDisable` dừng vùng
- [x] Manifest: quyền `SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`, `POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`; icon tiện ích

### G. Tài liệu
- [x] Spec CTS-UC01/02 → implemented + bảng Cài đặt `file:line`; glossary (vùng kích hoạt, khoanh tìm)
- [x] ARCHITECTURE: module, luồng chụp, bẫy (thứ tự FGS mediaProjection, rowStride, mở activity từ nền nhờ quyền nổi)
- [x] README: bảng tiện ích, mục Khoanh tìm (cấp quyền, cài vùng, ô Cài đặt nhanh); CLAUDE.md dự án (domain CTS)
- [x] `node tools/check-docs.mjs` sạch

### H. Kiểm tra
- [x] Push → CI xanh
- [ ] Trên máy (user, Find X5 Pro): bật vùng, giữ 4 giây, đồng ý, khoanh, Lens/Gemini/Chia sẻ; thử ô Cài đặt nhanh; vùng ở mép có tranh cử chỉ Back không; khởi động lại máy

## Rủi ro
- Mở activity từ dịch vụ nền: dựa vào miễn trừ của quyền "Hiển thị trên ứng dụng khác"; ColorOS có thể chặn thêm → khi đó cần bật "Hiện cửa sổ bật lên khi chạy nền" trong cài đặt ColorOS.
- Lens/Gemini có thể không nhận ảnh qua chia sẻ trực tiếp → dùng "Chia sẻ…".
- Máy dev không biên dịch được: nhiều API mới (MediaProjection, overlay, tile), lỗi chỉ lộ ở CI.

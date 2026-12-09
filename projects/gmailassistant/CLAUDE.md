# Personal Extension (PEX)

App Android cá nhân, một APK `com.personalextension.app`, gom các **tiện ích**: Gmail Assistant (tự kiểm Gmail/Chat, phát thông báo), Lịch âm (chuyển từ MyLunarCalendar, 2026-12-09), Khoanh tìm (thay Circle to Search). Máy đích OPPO Find X8 ColorOS 15 CN, thử trước trên Find X5 Pro quốc tế. Không máy chủ, không phí, không root. Tài liệu, comment, giao diện viết **tiếng Việt**. Thư mục vẫn tên `gmailassistant` (cũ).

**Giai đoạn:** siêu app đã chạy CI (2026-12-09), chưa thử trên máy. Gmail vẫn là PoC chạy nền. Khoanh tìm phương án A đã qua CI, chờ thử máy (B, C: `work/2026-12-09-personal-assistant-kien-truc/notes.md`).

## Repo

| Thư mục | Remote · branch | Stack | Kiến trúc |
|---|---|---|---|
| `repos/gmailassistant/` | `VuQuynhAnh/PersonalExtension` · `main` | Kotlin · SDK 35 · Gradle đa module (`:app`, `:core:*`, `:plugins:*`) · Compose (app chủ, Gmail) · SDK chuẩn (Lịch âm) | `architecture/gmailassistant/ARCHITECTURE.md` |

## Lệnh

Máy dev không có JDK/Android SDK và không gọi được GitHub API: test và build chỉ chạy ở GitHub Actions (`.github/workflows/android.yml`).

| Việc | Lệnh (CI, gốc repo) |
|---|---|
| Unit test mọi module | `gradle --no-daemon testReleaseUnitTest` |
| Build APK | `gradle --no-daemon assembleRelease` |

Push `main` (trừ chỉ `.md`) → test → build → bản `pex-v<n>` → CI ghi "Bản mới nhất" vào README (commit `[skip ci]`; thấy commit đó là CI xanh). `git pull` repo con trước khi sửa tiếp.

## Domain spec

| Thư mục | Prefix | Phạm vi |
|---|---|---|
| `specs/plugin/` | `PLG` | Màn Tiện ích, bật/tắt tiện ích |
| `specs/app/` | `APP` | Cập nhật app ngay trong app |
| `specs/notify/` | `NTF` | Gmail Assistant: tài khoản, lịch kiểm, lọc, thông báo, widget trạng thái |
| `specs/calendar/` | `CAL` | Lịch âm, đổi ngày, widget tháng, ô ngày 1x1, sáng/tối |
| `specs/search/` | `CTS` | Khoanh tìm: chụp, khoanh, gửi Lens/Gemini; vùng kích hoạt |

## Quy ước riêng

- Tiện ích chỉ phụ thuộc `core`; tài nguyên có tiền tố id tiện ích; mọi receiver/widget khai trong `Plugin.components` (R-MOD-01, R-RES-01, R-COMP-01).
- Gmail: chỉ scope đọc, chỉ metadata; đoạn trích chỉ trên thông báo. Không ghi token, email, tiêu đề, nội dung vào log. Chu kỳ kiểm là mục tiêu, không phải cam kết.
- Không dùng API sai mục đích để né giới hạn hệ điều hành (`setAlarmClock`, NotificationListener giữ app sống, hạ targetSdk).
- Lịch âm: múi giờ +7, chỉ SDK chuẩn, logic thuần có test (R-LUNAR-01, R-SDK-01, R-LOGIC-01).
- Khoanh tìm: chụp một khung hình rồi dừng; ảnh chỉ ở `cache/capture/`, chỉ gửi tới app người dùng chọn.
- Repo công khai: không commit khoá, secret; khoá ký chỉ ở Secret CI. App cập nhật từ Releases của chính repo.

# Gmail Assistant

App Android cá nhân (chỉ cài trên OPPO Find X8, ColorOS 15 bản Trung Quốc) tự kiểm Gmail và Google Chat rồi phát thông báo, vì thông báo của Gmail trên máy này không đáng tin. Không máy chủ, không phí dịch vụ, không root, chỉ quyền đọc. Tài liệu, comment và giao diện viết **tiếng Việt**.

**Giai đoạn:** đã phân tích khả thi và chốt nghiệp vụ (2026-12-08). Đang ở bước PoC đo khả năng chạy nền (`work/2026-12-08-poc-chay-nen/`, đã cài lên máy thật); sửa theo phản hồi ở `work/2026-12-09-giao-dien-va-cap-quyen/`, `work/2026-12-09-giao-dien-lich-thu-chat/`. Chưa chốt kiến trúc.

## Repo

| Thư mục | Remote · branch | Stack | Kiến trúc |
|---|---|---|---|
| `repos/gmailassistant/` | `VuQuynhAnh/GmailAssistant` · `main` | Kotlin · Android SDK 35 · Jetpack Compose · OkHttp · Google Identity (AuthorizationClient) · WorkManager | chưa có, viết sau PoC (tạm xem `README.md` của repo, cả bẫy Compose ở mục Build) |

## Lệnh

Máy dev không có JDK/Android SDK và không gọi được GitHub API: test và build chỉ chạy ở GitHub Actions (`.github/workflows/android.yml`, Java 17, Gradle 8.11.1, AGP 8.7.3, Kotlin 2.1.0), **chưa kiểm được từ máy này**.

| Việc | Lệnh (CI chạy ở gốc repo) |
|---|---|
| Unit test | `gradle --no-daemon testReleaseUnitTest` |
| Build APK | `gradle --no-daemon assembleRelease` (cần Secret `ANDROID_KEYSTORE_PASSWORD`) |

CI/CD: push lên `main` (trừ chỉ sửa `.md`) → test → build → bản phát hành `poc-v<n>` → CI tự ghi mục "Bản mới nhất" vào README (commit `[skip ci]`). Sau khi CI chạy phải `git pull` repo con trước khi sửa tiếp.

## Domain spec

| Thư mục | Prefix | Phạm vi |
|---|---|---|
| `specs/notify/` | `NTF` | Theo dõi tài khoản Gmail/Chat, lịch kiểm theo khung giờ, lọc thư/tin, phát thông báo, chống trùng, màn trạng thái, tiện ích |
| `specs/app/` | `APP` | Cập nhật app ngay trong app |

## Quy ước riêng

- **Chu kỳ là mục tiêu, không phải cam kết:** Android/ColorOS quyết định giờ chạy thật; app luôn đo và hiển thị chu kỳ thực tế.
- Chỉ scope đọc: `gmail.readonly`, `chat.messages.readonly`, `chat.spaces.readonly`, `chat.users.spacesettings`. Không tải nội dung thư hay tệp đính kèm, chỉ metadata. Đoạn trích (`snippet`) chỉ hiện trên thông báo (đồng ý 2026-12-09).
- Không ghi token, địa chỉ email, tiêu đề hay nội dung thư vào log/nhật ký đo; nhật ký chỉ ghi số đếm, thời điểm, mã lỗi.
- Token GitHub chỉ lưu mã hoá bằng Keystore (`SecretStore`), không ghi log.
- Không dùng API sai mục đích để né giới hạn hệ điều hành (`setAlarmClock`, NotificationListener để giữ app sống, hạ targetSdk).
- Tài khoản công ty (Workspace): chỉ làm phần đọc dữ liệu công ty khi IT công ty đồng ý.

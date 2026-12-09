# Personal Assistant: phân tích và đề xuất kiến trúc (Giai đoạn 1–2)

> Trạng thái: **nháp, chờ duyệt**. Chưa viết code, chưa tạo project mới.
> Ngày: 2026-12-09. Phạm vi: app chủ dạng plugin + plugin Circle to Search, Gmail Assistant thành plugin đầu tiên.
> Ký hiệu: ✅ khả thi bằng API chính thức · ⚠️ có điều kiện, phải thử trên máy · ❌ không làm được hoặc không nên làm.

## 0. Tóm tắt

- **Khả thi**, không cần root, không cần máy chủ, không tốn phí. Mọi bước của Circle to Search đều có API chính thức. Riêng bước **sang Google Lens không có API công khai**: chỉ đi được qua Sharesheet, và việc Lens có hiện trong đó hay không phải thử trên máy.
- **Nên gộp vào một app**, theo kiểu **Modular Monolith**: một APK, mỗi plugin là một Gradle module, bật/tắt lúc chạy. **Không** làm plugin tải động.
- Hai điểm phải giải quyết trước khi code:
  1. **Cách chụp màn hình.** Từ Android 14 mỗi phiên MediaProjection cần người dùng đồng ý lại, nên luồng thành "nhấn nút nổi → **bấm Bắt đầu trên hộp thoại** → khoanh". Có hai cách bỏ được bước này (xem §2.12), cả hai đều phải PoC.
  2. **Gộp với Gmail Assistant thế nào.** Đề xuất phát triển tiếp repo hiện có và giữ `applicationId`, nhưng chỉ tách module sau khi PoC đo chạy nền của Gmail có kết luận (§3).

---

## 1. Giai đoạn 1: Phân tích

### 1.1 Hiện trạng liên quan

- Gmail Assistant đang là PoC: một module `:app`, khoảng 2.900 dòng Kotlin, `applicationId = app.gmailassistant`, minSdk 26, targetSdk 35, Compose + WorkManager + OkHttp, không DI, không Room.
- OAuth client Android của Google Cloud gắn với **package + SHA-1**. Đổi package thì phải tạo client mới và đăng nhập lại mọi tài khoản.
- Đã có sẵn: cập nhật trong app (cài đè APK từ GitHub Releases), CI build/ký/phát hành, FGS `specialUse` (`DayService`), chuỗi báo thức, watchdog WorkManager, nhật ký đo `RunLog`.
- PoC đo chạy nền (`work/2026-12-08-poc-chay-nen/`) **chưa có kết luận**.
- Máy dev không có JDK/Android SDK: mọi lần build đều chạy CI (5–10 phút), không có emulator trên máy này.

### 1.2 Plugin App

| | Nội dung |
|---|---|
| Ưu | Một app, một lần whitelist nền trên ColorOS, một bộ cập nhật, một CI, một hệ thiết kế. Thêm tiện ích không phải dựng lại khung (quyền, log, cập nhật, thông báo). |
| Nhược | Mọi plugin chạy chung một process: plugin này crash là cả app crash (giảm thiểu được, không loại bỏ được, xem §2.9). Quyền khai trong manifest là của cả app: plugin tắt vẫn để lại quyền đã khai. |
| Rủi ro | Dựng khung quá tay so với 2–3 plugin. Cách tránh: hợp đồng plugin tối thiểu, không DI framework, không tải động. |

### 1.3 Circle to Search

| | Nội dung |
|---|---|
| Ưu | Thay được Circle to Search của Google, vốn có trên Find X8 bản quốc tế nhưng bản Trung Quốc không có (bản CN có tính năng khoanh tìm riêng của OPPO/小布, dùng dịch vụ khác). Không tự làm AI: giao cho Lens. |
| Nhược | Nhanh nhất vẫn kém tính năng gốc: có hộp thoại đồng ý (Android 14+, phương án A), hoặc phải giữ phiên chụp/đổi trợ lý mặc định (B, C). Không chụp được màn có `FLAG_SECURE` (ngân hàng, video DRM): ảnh ra đen. |
| Rủi ro | Lens không xuất hiện trong bảng chia sẻ của ColorOS; ColorOS thu hồi quyền nổi hoặc giết service nút nổi; ColorOS tuỳ biến hộp thoại chụp màn hình. |

### 1.4 Gộp hai ý tưởng vào một app

**Nên gộp.** Circle to Search là ví dụ điển hình của một plugin: có quyền riêng (nổi, chụp màn hình), service riêng, màn riêng. Gộp vào giúp:
- ColorOS chỉ cần cho phép chạy nền, tự khởi động và quyền nổi **một lần** cho một package.
- Dùng lại bộ cập nhật, CI, hệ thiết kế, trang quyền, nhật ký.

Cái giá phải trả:
- **Số đo PoC Gmail bị méo.** Service nút nổi (FGS) giữ process sống, khiến Gmail trông ổn định hơn thực tế. Vì vậy phải đo PoC Gmail xong, hoặc đo khi đã tắt nút nổi, rồi mới gộp.
- Crash của một plugin kéo theo cả app (§2.9).

### 1.5 Bảng khả thi

| Chức năng | Mức | Ghi chú |
|---|---|---|
| Plugin là module trong APK, bật/tắt lúc chạy | ✅ | Tắt plugin thì tắt luôn Service/Receiver của nó bằng `PackageManager.setComponentEnabledSetting`, để hệ thống không đánh thức plugin đã tắt |
| Nút nổi (`TYPE_APPLICATION_OVERLAY`) kéo thả, ẩn/hiện | ✅ | Người dùng tự cấp "Hiển thị trên ứng dụng khác" trong Cài đặt |
| Nút nổi sống lâu trên ColorOS | ⚠️ | Cần FGS giữ process sống và cần whitelist nền. ColorOS có thể tự thu hồi quyền nổi |
| Ô Cài đặt nhanh (`TileService`) để gọi khoanh tìm | ✅ | Không cần quyền nổi hay FGS thường trực. Đề xuất làm thêm cùng nút nổi |
| Chụp màn hình bằng MediaProjection | ✅ | Đồng ý **mỗi phiên**. Token và Intent đồng ý chỉ dùng một lần (Android 14+) |
| Chụp không có hộp thoại mỗi lần | ⚠️ | Chỉ qua phương án B (giữ một phiên dài) hoặc C (trợ lý mặc định), §2.12 |
| Ép "Toàn màn hình" thay vì "Một ứng dụng" | ⚠️ | `MediaProjectionConfig.createConfigForDefaultDisplay()`. Android 16 có override có thể bỏ lựa chọn này (mặc định tắt). Hộp thoại của ColorOS cần thử |
| Màn chọn vùng, khoanh tự do/chữ nhật, crop đúng toạ độ | ✅ | Logic thuần, test được bằng unit test |
| Lưu cache + `FileProvider` + Sharesheet | ✅ | |
| Google Lens trong Sharesheet | ⚠️ | Lens là đích chia sẻ của app Google từ 2018, theo báo chí; tài liệu cho dev không ghi. Cần app Google đã cài. ColorOS dùng bảng chia sẻ riêng |
| Mở thẳng Lens bằng Intent/API công khai | ❌ | Không có API công khai có tài liệu. Không gọi theo tên Activity nội bộ |
| Gửi thẳng tới app Google (`ACTION_SEND` + `setPackage`) | ⚠️ | Cơ chế Intent công khai, nhưng màn nhận là chi tiết nội bộ của Google, có thể đổi. Luôn kiểm `resolveActivity`, không có thì quay về Sharesheet |
| Truyền `Bitmap` qua Intent | ❌ | Giới hạn Binder khoảng 1 MB. Luôn dùng content URI |
| Chụp màn `FLAG_SECURE` | ❌ | Không vượt. Phát hiện ảnh toàn đen thì báo người dùng |
| Cách ly lỗi tuyệt đối giữa plugin | ❌ | Cùng process. Chỉ chặn được lỗi ở ranh giới và tự khoá plugin crash lặp lại |
| Plugin tải động từ ngoài | ❌ (không nên) | §2.1 |

### 1.6 ColorOS 15 bản Trung Quốc: điểm khác Android gốc

| Vấn đề | Ảnh hưởng | Cách xử lý |
|---|---|---|
| Quản lý nền (tự khởi động, chạy nền, khoá thẻ đa nhiệm) | Nút nổi và lịch Gmail bị dừng | Trang Quyền có hướng dẫn và nút mở cài đặt app. Gộp thì chỉ cần làm một lần |
| Quyền nổi (悬浮窗) nằm trong trình quản lý quyền riêng, có thể bị "tối ưu" thu hồi | Nút nổi biến mất | Kiểm lại mỗi lần app về foreground. Mất quyền thì báo trạng thái "Thiếu quyền" |
| Hộp thoại chụp màn hình có thể bị tuỳ biến | Lựa chọn "toàn màn hình" khác Android gốc | PoC chụp ảnh từng bước trên máy |
| Bảng chia sẻ của ColorOS thay `Intent.createChooser` | Lens có thể không hiện, xếp hạng khác | PoC; dự phòng ở §2.12 |
| Có tính năng khoanh tìm riêng (小布) dùng cử chỉ hệ thống | Có thể trùng cử chỉ | Không giành cử chỉ hệ thống, chỉ dùng nút nổi và ô Cài đặt nhanh |
| Trợ lý mặc định là 小布 | Phương án C phải thay trợ lý mặc định | Hỏi người dùng (§3) |
| Chế độ bảo vệ cài đặt chặn APK ngoài cửa hàng | Mỗi lần cài hoặc cập nhật | Đã gặp ở Gmail Assistant; giữ hướng dẫn cũ |
| Restricted settings (Android 13+, mở rộng ở Android 15) với app cài ngoài | Chặn Accessibility; có thể chặn cả một số vai trò như trợ lý mặc định | Không dùng Accessibility. Phương án C phải thử |

---

## 2. Giai đoạn 2: Kiến trúc

### 2.1 Cách đóng gói plugin

| Tiêu chí | ① Module tích hợp trong APK | ② Tải động (dex/APK từ ngoài) | ③ Module quản lý như tiện ích độc lập trong cùng app | ④ Mỗi plugin một APK riêng |
|---|---|---|---|---|
| Khai Service/Receiver/loại FGS/quyền | Gộp manifest lúc build | ❌ Code tải động không thêm được thành phần manifest. Gmail và Circle đều cần | Như ① | Mỗi APK tự khai |
| Bảo mật | Code mình build, ký một khoá | ❌ Code ngoài chạy với toàn quyền của app (đọc được token Gmail). Android 14+ buộc file nạp động phải chỉ đọc | Như ① | Tách hẳn |
| Cập nhật plugin | Cài đè APK (đã có updater) | Không cần cài lại, nhưng lợi gần bằng 0 vì cài đè đã chỉ một chạm | Như ① | Từng APK |
| ColorOS | Một whitelist | Một whitelist | Một whitelist | ❌ Mỗi APK một whitelist, quyền, OAuth riêng |
| Cách ly lỗi | Cùng process | Cùng process | Cùng process, có chặn lỗi ở ranh giới + tự khoá | Tốt nhất |
| Play Feature Delivery | Không áp dụng | Chỉ hoạt động khi phân phối qua Play Store, app này không lên Store | | |
| Độ phức tạp | Thấp | Cao | Thấp–vừa | Cao (IPC) |

**Chọn ③**, tức ① cộng thêm quản lý vòng đời riêng cho từng plugin: bật/tắt, trạng thái, quyền, lỗi, tắt component khi plugin tắt. Phương án ④ để ngỏ cho plugin sau này rủi ro cao hoặc rất nặng.

### 2.2 Sơ đồ tổng thể

```
┌───────────────────────────── APK (một process) ─────────────────────────────┐
│  :app  (host)                                                               │
│   Home · Quản lý plugin · Cài đặt · Quyền · Nhật ký · Cập nhật              │
│   PluginRegistry (danh sách tĩnh) · PluginHost (bật/tắt, trạng thái,       │
│   tự khoá) · triển khai EventLog (Room) · PermissionCenter                 │
│        │ gọi qua hợp đồng                     ▲ trạng thái, log, quyền      │
│        ▼                                      │                             │
│  ┌────────────────┐   ┌──────────────────────┐   ┌──────────────────┐      │
│  │ :plugins:gmail │   │ :plugins:circlesearch│   │ :plugins:<mới>   │      │
│  │ lịch, FGS ngày │   │ nút nổi, ô CĐ nhanh, │   │                  │      │
│  │ API Gmail/Chat │   │ chụp, chọn vùng, chia│   │                  │      │
│  └───────┬────────┘   └──────────┬───────────┘   └────────┬─────────┘      │
│          └──────────── chỉ phụ thuộc ─────────────────────┘                │
│                    :core:api (hợp đồng)  ·  :core:ui (hệ thiết kế)         │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Luật phụ thuộc:** plugin chỉ phụ thuộc `:core:*`; plugin **không** phụ thuộc plugin khác; chỉ `:app` biết mọi plugin. Gradle tự chặn import sai hướng.

### 2.3 Module và trách nhiệm

| Module | Trách nhiệm | Không làm |
|---|---|---|
| `:core:api` | Hợp đồng plugin (§2.4), `PluginContext`, kiểu trạng thái, khai báo quyền, giao diện ghi log, kho cài đặt riêng theo plugin, tiện ích nhỏ (clock, dispatcher) | Không chứa logic nghiệp vụ, không chứa UI |
| `:core:ui` | Theme Material 3, màu, chữ, component dùng chung (thẻ trạng thái, dòng quyền, nút, thẻ hướng dẫn) | Không biết plugin nào tồn tại |
| `:app` | Vỏ app: `Application`, `MainActivity`, điều hướng, các màn chung, `PluginRegistry`, `PluginHost`, triển khai log (Room), trung tâm quyền, cập nhật trong app, ghi crash | Không chứa logic riêng của plugin |
| `:plugins:gmail` | Toàn bộ Gmail Assistant hiện tại: tài khoản, lịch kiểm, API, lọc, thông báo, widget | |
| `:plugins:circlesearch` | Nút nổi, ô Cài đặt nhanh, phiên chụp, màn chọn vùng, cắt ảnh, chia sẻ, dọn cache | |

Chỉ tách 2 module core vì với 2–3 plugin, tách nhỏ hơn (permissions, notifications, logging riêng) chỉ thêm file build mà không thêm ranh giới có ích. Phần triển khai nằm ở `:app`; plugin chỉ thấy giao diện.

### 2.4 Hợp đồng plugin

Mỗi plugin cung cấp cho host các phần sau (mô tả, chưa phải code):

| Thành phần | Ý nghĩa |
|---|---|
| `id` | Chuỗi cố định (`gmail`, `circlesearch`), dùng làm tiền tố cho dữ liệu, kênh thông báo, log. Không bao giờ đổi |
| Tên, mô tả, icon | Hiện ở Home và Quản lý plugin |
| Danh sách quyền | Mỗi quyền kèm **lý do** (câu tiếng Việt) và mức bắt buộc/tuỳ chọn |
| Danh sách component | Service/Receiver/Activity của plugin. Host bật/tắt chúng theo trạng thái plugin |
| `trạng thái` (Flow) | Trạng thái riêng của plugin (vd "Đang theo dõi 2 tài khoản", "Nút nổi đang hiện") |
| `onEnable` / `onDisable` | Plugin tự bắt đầu hoặc dừng việc nền của mình (đặt lịch, mở/đóng service) |
| `clearData` | Xoá dữ liệu riêng khi người dùng bấm "Xoá dữ liệu tiện ích" |
| Màn hình | Các route Compose của plugin dưới `plugin/<id>/…`; giao diện tuỳ plugin, dùng `:core:ui` |
| Thao tác nhanh (tuỳ chọn) | Nút trên Home, vd "Kiểm ngay", "Khoanh tìm" |

Host truyền cho plugin một `PluginContext` đã gắn sẵn `id`: log đã gắn plugin, kho cài đặt riêng, nhóm kênh thông báo riêng, `Context` của app. Plugin không tự tạo các thứ đó, nhờ vậy dữ liệu tự tách theo plugin.

**Đăng ký plugin:** `PluginRegistry` trong `:app` là danh sách viết tay. Không dùng reflection hay ServiceLoader: rõ ràng, R8 không làm mất class, và thêm plugin chỉ cần thêm một dòng.

### 2.5 Giao tiếp giữa module

- Host → plugin: chỉ qua hợp đồng §2.4.
- Plugin → host: qua `PluginContext` (log, cài đặt, thông báo, báo trạng thái).
- Plugin ↔ plugin: **không có** ở MVP. Sau này cần (vd "Text Recognition" dùng ảnh từ Circle to Search) thì định nghĩa giao diện trong `:core:api`, plugin cung cấp đăng ký với host, plugin dùng tìm qua host. Không import chéo.
- Thành phần hệ thống (Service, Receiver, TileService) của plugin khai trong manifest của chính module đó; Gradle tự gộp vào APK.

### 2.6 Dùng chung và tách riêng

| Thành phần | Dùng chung? | Lý do |
|---|---|---|
| Hệ thiết kế (theme, component) | Dùng chung | Yêu cầu "một hệ thiết kế chung" |
| Khai báo + kiểm + xin quyền | Dùng chung (cơ chế); plugin khai nhu cầu | Quyền là của cả app. Một chỗ cho thấy "quyền X đang được plugin nào dùng". Thu hồi một quyền ảnh hưởng mọi plugin dùng nó |
| Thông báo | Chung phần **nhóm kênh** (`NotificationChannelGroup` theo plugin, kênh có tiền tố `<id>.`, `tag` = id để không trùng mã) | Người dùng chỉnh thông báo theo từng tiện ích trong Cài đặt hệ thống. Nội dung và kênh cụ thể do plugin tự quyết |
| Cài đặt | Chung **cơ chế** (DataStore, mỗi plugin một file `plugin_<id>`); cài đặt chung của app riêng một file | Tách dữ liệu, xoá được theo plugin |
| CSDL | **Không dùng chung.** Host có DB riêng (log, trạng thái plugin); plugin cần DB thì tự mở DB của mình | Dùng chung schema thì plugin dính nhau qua migration |
| Nhật ký | Dùng chung | Màn Nhật ký lọc theo plugin |
| Foreground Service | **Không dùng chung** | Mỗi việc một service, đúng loại FGS (§2.8) |
| Cập nhật app | Host | Là việc của cả APK |
| OAuth/Google Identity | Riêng Gmail | Chỉ Gmail dùng |
| Lịch nền (AlarmManager, WorkManager) | Riêng từng plugin | Mỗi plugin có nhịp riêng |

### 2.7 Vòng đời plugin

```
 Tắt ──bật──▶ Thiếu quyền ──đủ quyền──▶ Đang chạy ◀──▶ Có lỗi (lỗi gần nhất, mã lỗi)
  ▲               │                        │
  └──────tắt──────┴────────────tắt─────────┘
 Tạm khoá (crash ≥3 lần/30 phút) ──người dùng bấm "Bật lại"──▶ Thiếu quyền / Đang chạy
```

- **Bật:** host bật component của plugin → kiểm quyền bắt buộc → đủ thì gọi `onEnable`.
- **Tắt:** gọi `onDisable` (huỷ lịch, dừng service) → tắt component. Hệ thống không đánh thức plugin đã tắt, kể cả lúc khởi động máy.
- **Khởi động máy / cập nhật app:** mỗi plugin tự có Receiver riêng (đang bật thì mới nhận); không gom về host.
- **Thu hồi quyền:** host kiểm lại quyền mỗi khi app về foreground và mỗi lần plugin báo lỗi quyền, rồi chuyển trạng thái.

### 2.8 Service theo plugin

| Plugin | Thành phần | Loại | Sống khi nào |
|---|---|---|---|
| Gmail | Chuỗi báo thức + `CheckReceiver` | Receiver | Theo lịch kiểm |
| Gmail | `DayService` | FGS `specialUse` (như hiện tại) | Trong khung giờ ngày người dùng bật |
| Gmail | `WatchdogWorker` | WorkManager | Định kỳ |
| Circle | `BubbleService` | FGS `specialUse` | Chỉ khi bật nút nổi. Giữ process để nút không biến mất; không có loại FGS chuẩn nào hợp với việc này, app không lên Store nên dùng `specialUse` và ghi rõ mục đích |
| Circle | `CaptureService` | FGS `mediaProjection` | Chỉ trong một phiên chụp (phương án A: dưới vài giây); khởi động **sau** khi người dùng đồng ý, đúng thứ tự Android 14 yêu cầu |
| Circle | `CaptureTileService` | TileService | Hệ thống bind khi mở bảng Cài đặt nhanh |
| Circle | `ConsentActivity` (trong suốt), `SelectActivity` | Activity | Mỗi lần khoanh tìm |
| Host | Dọn nhật ký cũ | WorkManager, mỗi ngày | |

Vài điểm Android áp đặt:
- Bấm nút nổi rồi mở Activity: app có quyền nổi được miễn hạn chế mở Activity từ nền (theo tài liệu). Cần thử trên ColorOS.
- Android 15: muốn khởi FGS từ nền nhờ quyền nổi thì cửa sổ nổi phải **đang hiện**. Luồng A khởi `CaptureService` khi Activity đồng ý đang ở foreground nên không vướng.
- Màn chọn vùng là **Activity** chứ không phải cửa sổ nổi: xử lý nút Back, insets, Compose đầy đủ, không cần giữ cửa sổ nổi to.

### 2.9 Cách ly lỗi

Cùng một process thì không cách ly tuyệt đối được. Ba lớp giảm thiểu:
1. **Chặn ở ranh giới:** mọi điểm hệ thống gọi vào plugin (Receiver, Worker, callback Service, coroutine của plugin) chạy trong một bộ bắt lỗi của host. Lỗi được ghi log kèm `id` plugin, plugin chuyển "Có lỗi", app không chết.
2. **Ghi crash:** `UncaughtExceptionHandler` của host ghi lại tên lớp lỗi và vài frame trong package của app để quy cho plugin. Không ghi `message` vì có thể chứa dữ liệu.
3. **Tự khoá:** một plugin crash ≥ 3 lần trong 30 phút thì lần mở app sau nó ở trạng thái "Tạm khoá" và không được khởi động. Người dùng xem nhật ký rồi bấm bật lại.

Không làm được: crash native, hết bộ nhớ, treo main thread (ANR) vẫn ảnh hưởng cả app. Plugin nặng hoặc rủi ro sau này có thể chạy Service ở `android:process` riêng, hoặc tách APK (④).

### 2.10 Dữ liệu, nhật ký, quyền riêng tư

- **Nhật ký có cấu trúc:** thời điểm, `id` plugin, mức, **mã sự kiện** (hằng số), vài trường số. API ghi log không nhận chuỗi tự do, nên về cấu trúc đã không ghi được tiêu đề thư, email hay token. Giữ 7 ngày hoặc tối đa vài nghìn dòng. `RunLog` của Gmail chuyển sang đây.
- **Ảnh chụp:** chỉ nằm trong `cache/capture/`, xoá khi chia sẻ xong hoặc khi quá 1 giờ (dọn ở lần chụp sau). Không ghi ảnh hay toạ độ vào log, không tải lên đâu ngoài app người dùng chọn.
- **Xin quyền đúng lúc:** chỉ xin khi người dùng bật plugin hoặc tính năng cần quyền đó. Màn xin quyền nói rõ lý do do plugin khai.
- `allowBackup=false` như hiện tại.

### 2.11 Thêm plugin mới

1. Tạo module `:plugins:<id>`, thêm vào `settings.gradle.kts`.
2. Cài đặt hợp đồng plugin; manifest của module khai Service/Receiver/quyền.
3. Thêm một dòng vào `PluginRegistry`.
4. Viết spec UC theo domain mới; thêm dòng domain vào `CLAUDE.md` của dự án.

Không phải sửa host, core hay plugin khác. Chỉ sửa `:core:api` khi cần khả năng chung mới.

### 2.12 Circle to Search: đủ để thấy kiến trúc chứa được (Giai đoạn 3 đi sâu)

**Luồng chung:** nút nổi hoặc ô Cài đặt nhanh → ẩn nút nổi → lấy ảnh màn hình → `SelectActivity` toàn màn hình (vẽ tràn cả vùng khuyết, ảnh khớp 1:1 với điểm ảnh màn hình) → khoanh tự do hoặc chữ nhật → khung bao của đường khoanh, cộng lề → cắt → PNG vào `cache/capture/` → `FileProvider` URI + `ClipData` + `FLAG_GRANT_READ_URI_PERMISSION` → Sharesheet.

**Bốn cách lấy ảnh màn hình:**

| | Cách | Thao tác | Đánh giá |
|---|---|---|---|
| **A** | MediaProjection, mỗi lần nhấn một phiên: Activity trong suốt xin đồng ý (ép toàn màn hình) → `CaptureService` → `VirtualDisplay` + `ImageReader` lấy **một** khung hình → dừng ngay | Nhấn → **Bắt đầu** → khoanh | ✅ Đúng thiết kế Android 14+, không có service chụp thường trực. Chậm hơn một chạm. **Phương án nền chắc chắn chạy** |
| **B** | MediaProjection, một phiên dài: đồng ý một lần khi bật "Sẵn sàng tìm", giữ phiên; lúc rảnh tách surface khỏi `VirtualDisplay` để không vẽ khung, nhấn nút thì gắn `ImageReader` lấy một khung | Nhấn → khoanh | ⚠️ Hợp lệ nhưng biểu tượng chia sẻ màn hình hiện suốt. Hệ thống hoặc ColorOS có thể dừng phiên (khoá màn, dọn nền: cần thử), mất thì phải xin lại. Phải đo pin |
| **C** | App làm **trợ lý số mặc định** (`VoiceInteractionService`): hệ thống đưa ảnh màn hình vào `onHandleScreenshot` khi mở phiên trợ lý; nút nổi gọi `showSession` | Nhấn → khoanh | ⚠️ API chính thức, cũng là cơ chế Circle to Search của Google dùng. Nhưng phải **thay 小布/Gemini** làm trợ lý mặc định; ColorOS CN có cho chọn trợ lý bên thứ ba không, và restricted settings có chặn app cài ngoài không: chưa rõ. Không cần FGS chụp |
| **D** | `AccessibilityService.takeScreenshot` | Nhấn → khoanh | ❌ Dùng Accessibility sai mục đích (đi ngược quy ước đã có của dự án), restricted settings chặn app cài ngoài, ColorOS hay tắt service này |

**Google Lens: điều đã xác minh**
- Không có Intent hay API công khai có tài liệu để đưa ảnh thẳng vào Lens.
- Lens là **đích chia sẻ** (`ACTION_SEND`, `image/*`) của app Google. Nguồn là báo chí từ 2018 và hướng dẫn 2025, không phải tài liệu cho dev, nên coi là hành vi có thể đổi.
- Truyền bằng content URI qua `ACTION_SEND` là cách chuẩn; không truyền `Bitmap`.

**Thứ tự dự phòng:**
1. Sharesheet (mặc định).
2. Tuỳ chọn "Gửi thẳng tới Google": `setPackage` app Google, kiểm `resolveActivity` trước, không có thì quay về 1.
3. Không có app nào nhận: lưu ảnh vào `Pictures/PersonalAssistant` (MediaStore) + hướng dẫn mở Lens và chọn ảnh. App tự xoá ảnh mình tạo sau 24 giờ.

**Toạ độ:** lấy kích thước thật của màn hình mặc định khi bắt đầu phiên (đúng hướng xoay), tạo `VirtualDisplay` đúng kích thước và mật độ đó để ảnh khớp 1:1 với điểm ảnh. Khi đọc `ImageReader` phải bỏ phần đệm cuối mỗi dòng (`rowStride`). `SelectActivity` vẽ tràn cả thanh trạng thái, thanh điều hướng và vùng khuyết, đổi toạ độ chạm sang toạ độ ảnh bằng vị trí view trên màn hình, nên không phải tự cộng trừ chiều cao các thanh. Phần này là logic thuần, có unit test.

### 2.13 Công nghệ

| Chọn | Dùng cho | Không chọn, vì |
|---|---|---|
| Kotlin, Compose M3, Navigation Compose | Toàn bộ UI | |
| DataStore (Preferences) | Cài đặt chung và theo plugin | SharedPreferences: thay dần khi chuyển code Gmail |
| Room | DB host (log, trạng thái plugin); plugin dùng khi cần | Thêm KSP vào CI; chấp nhận được |
| WorkManager | Watchdog Gmail, dọn log | Không dùng cho việc cần đúng giờ |
| FGS đúng loại | §2.8 | Không có FGS chung |
| MediaProjection, WindowManager overlay, TileService, FileProvider, Sharesheet | Circle to Search | |
| DI viết tay (host dựng `PluginContext`) | | Hilt/Koin quá tay với 2–3 plugin, thêm annotation processing |
| Version catalog `gradle/libs.versions.toml` | Đồng bộ phiên bản giữa các module | Convention plugin: chỉ thêm khi file build lặp nhiều |
| | | Play Feature Delivery: chỉ chạy khi phân phối qua Play Store |

minSdk: Find X8 chạy Android 15. Máy thử khác chưa rõ phiên bản. Giữ minSdk 26 như hiện tại; tính năng nào cần API mới hơn thì kiểm phiên bản và báo "máy không hỗ trợ".

### 2.14 Cấu trúc thư mục dự kiến

```
<repo>/                         (đề xuất: repo GmailAssistant hiện có, đổi tên hiển thị)
  settings.gradle.kts           include :app, :core:api, :core:ui, :plugins:gmail, :plugins:circlesearch
  gradle/libs.versions.toml
  app/
    src/main/AndroidManifest.xml          Application, MainActivity
    src/main/java/<pkg>/
      App.kt · MainActivity.kt
      plugin/   PluginRegistry · PluginHost · CrashGuard
      nav/      điều hướng chung + route của plugin
      home/ · plugins/ · settings/ · permissions/ · logs/
      log/      EventLog (Room) · dọn log
      update/   cập nhật trong app (chuyển từ Updater hiện tại)
  core/
    api/      Plugin · PluginContext · PluginStatus · PermissionRequirement · EventLogger · PluginSettings
    ui/       Theme · màu · component chung
  plugins/
    gmail/
      src/main/AndroidManifest.xml        DayService, CheckReceiver, widget, receiver khởi động
      src/main/java/<pkg>/gmail/…         code Gmail Assistant hiện tại
      src/test/…                          test hiện có chuyển theo
    circlesearch/
      src/main/AndroidManifest.xml        BubbleService, CaptureService, CaptureTileService,
                                          ConsentActivity, SelectActivity, FileProvider
      src/main/res/xml/file_paths.xml     chỉ cache/capture/
      src/main/java/<pkg>/circlesearch/
        bubble/ · capture/ · select/ · share/
      src/test/…                          đổi toạ độ, khung bao đường khoanh, cắt, dọn cache
```

Phía workspace: đổi `projects/gmailassistant` thành dự án chung (vd `personalassistant`). Domain spec mới: `PLG` (nền tảng plugin) và `CTS` (Circle to Search), giữ `NTF` và `APP`.

---

## 3a. Đã chốt (2026-12-09)

- **Tên app:** **PERSONAL EXTENSION** (viết tắt **PEX**), mô tả "A Personal Android Extension Platform". Trong tài liệu này, "Personal Assistant" và "app chủ" đều chỉ PEX.
- **Repo:** người dùng đổi tên repo `GmailAssistant` và dùng làm app chính. Sau khi đổi tên trên GitHub phải sửa URL submodule và đổi tên dự án trong workspace (`personalextension`).
- **Package:** `applicationId = com.personalextension.app`, thay cho `app.gmailassistant`.
  - Kiểm 2026-12-09: đúng cú pháp (các đoạn bắt đầu bằng chữ cái, viết thường, không phải từ khoá Java); tìm trên web không thấy app nào đã dùng. Chỉ là tìm kiếm, chưa tra trực tiếp Play Store. Với app cài tay, chỉ cần không trùng app nào trên máy.
  - Hệ quả, chỉ một lần:
    1. Google Cloud: tạo thêm một OAuth client Android trong **cùng project**, package mới, **cùng SHA-1** (giữ khoá ký `release-key.p12`); xoá client cũ sau. Consent screen và test users giữ nguyên.
    2. Đăng nhập lại các tài khoản Gmail/Chat.
    3. Android coi đây là app mới: cấp lại quyền (thông báo, báo thức chính xác, bỏ tối ưu pin), ColorOS cho chạy nền/tự khởi động lại. Bản cũ không tự nâng cấp sang bản mới, phải gỡ tay.
    4. Bộ cập nhật trong app trỏ sang repo phát hành mới.
  - Làm việc đổi package **cùng lúc** với bước tách module, sau khi PoC đo chạy nền của Gmail có kết luận, để chỉ phải cấu hình lại một lần.
  - Tên package trong code (`namespace`, thư mục Kotlin) cũng đổi theo `com.personalextension.app`.
- **Kích hoạt Circle to Search:** người dùng **giữ một vùng đã cài sẵn trên màn hình khoảng 4–5 giây** → ảnh màn hình hiện lên → khoanh → tìm. Nút nổi trong §2.12 đổi thành **vùng kích hoạt**:
  - Cửa sổ nổi nhỏ, vị trí và kích thước người dùng tự cài (vd một dải ở mép màn hình), có thể gần như trong suốt.
  - Thời gian giữ cài được, mặc định 4 giây. Trong lúc giữ có vòng tiến trình; đủ thời gian thì rung nhẹ rồi kích hoạt.
  - Chạm thường hay vuốt vào vùng này sẽ không tới app bên dưới, nên vùng phải nhỏ và đặt ở chỗ ít dùng.
  - Phải thử trên máy xem vùng ở mép có tranh với cử chỉ Back và thanh bên thông minh của ColorOS không.
  - Vẫn cần quyền nổi + FGS `specialUse` (đổi tên `BubbleService` thành `TriggerZoneService`). Ô Cài đặt nhanh giữ làm đường phụ.
- **Nơi tìm:** Google (Lens trong app Google) hoặc Gemini; **không** dùng tính năng khoanh tìm của OPPO/小布. Gemini có nhận ảnh qua bảng chia sẻ không: thêm vào danh sách kiểm (§4).
- **Cách chụp:** làm A trước để chắc chắn có tính năng (giữ vùng → hộp thoại đồng ý → ảnh hiện lên). Sau đó PoC B và C trên Find X5 Pro và Find X8, chọn theo trải nghiệm thật. Kiến trúc chứa được cả ba: chúng chỉ khác nhau ở cách lấy ảnh trong `capture/`; vùng kích hoạt, màn chọn vùng và phần chia sẻ dùng chung.
- **Máy thử:** OPPO Find X5 Pro bản quốc tế, cũng là ColorOS và có sẵn GMS. Gần điều kiện của máy đích, nhưng không kiểm được hành vi Android gốc và khác bản Trung Quốc ở phần GMS và trợ lý mặc định.

## 3. Quyết định cần chốt

1. **Gộp với Gmail Assistant.** Đề xuất: phát triển tiếp repo `GmailAssistant`, **giữ `applicationId = app.gmailassistant`** (người dùng không thấy giá trị này), đổi tên hiển thị. Như vậy giữ được OAuth client, khoá ký, dữ liệu đã đăng nhập, bộ cập nhật và CI. Thứ tự: chốt kết quả PoC đo chạy nền của Gmail **trước**, rồi mới tách module, để số đo không bị FGS nút nổi làm méo.
   Cách khác: repo và package mới. Khi đó phải tạo OAuth client mới, đăng nhập lại, whitelist ColorOS lại, và chạy hai app song song một thời gian.
2. **Phương án chụp cho MVP.** Đề xuất: làm **A** trước (chắc chắn chạy), PoC **B** và **C** trên cả hai máy rồi chọn cách nhanh hơn làm tuỳ chọn. Riêng C cần người dùng chấp nhận thay 小布 làm trợ lý mặc định.
3. **Máy thử thứ hai:** model và phiên bản Android, để biết có kiểm được hành vi Android gốc (Sharesheet AOSP, hộp thoại chụp gốc) hay không.

## 4. Cần kiểm trên máy trước khi chốt thiết kế chi tiết

| # | Kiểm | Trên |
|---|---|---|
| 1 | Chia sẻ một ảnh PNG từ app bất kỳ: Lens có trong bảng chia sẻ không, tên mục là gì, mở ra có tìm ngay không | Cả hai máy (làm tay, chưa cần code) |
| 2 | App Google đã cài chưa, phiên bản bao nhiêu | Find X8 |
| 3 | Hộp thoại chụp màn hình (thử bằng một app ghi màn hình bất kỳ): có lựa chọn "Một ứng dụng / Toàn màn hình" không | Find X8 |
| 4 | Cài đặt → Ứng dụng mặc định → Trợ lý: có chọn được app bên thứ ba không | Find X8 |
| 4b | Chia sẻ một ảnh: Gemini có trong bảng chia sẻ không, có nhận ảnh để hỏi không | Cả hai máy |
| 4c | Giữ lâu ở mép màn hình có kích hoạt cử chỉ hay thanh bên của ColorOS không | Cả hai máy |
| 5 | PoC nhỏ cho A, B, C: thời gian từ nhấn tới màn chọn vùng, phiên B sống được bao lâu, pin | Sau khi duyệt kiến trúc |

Mục 1–4 làm tay được ngay và giúp bỏ bớt phương án trước khi viết dòng code nào.

## Nguồn

- Media projection (đồng ý mỗi phiên, FGS `mediaProjection`, app screen sharing): https://developer.android.com/media/grow/media-projection
- Thay đổi hành vi Android 14 (token dùng một lần, nạp mã động chỉ đọc): https://developer.android.com/about/versions/14/behavior-changes-14
- `MediaProjectionConfig`: https://developer.android.com/reference/android/media/projection/MediaProjectionConfig
- Thay đổi compat Android 16 (`OVERRIDE_DISABLE_MEDIA_PROJECTION_SINGLE_APP_OPTION`): https://developer.android.com/about/versions/16/reference/compat-framework-changes
- Android 15: khởi FGS từ nền với quyền nổi: https://developer.android.com/about/versions/15/behavior-changes-15
- Hạn chế mở Activity từ nền: https://developer.android.com/guide/components/activities/background-starts
- `VoiceInteractionSession.onHandleScreenshot`: https://developer.android.com/reference/android/service/voice/VoiceInteractionSession
- Lens trong bảng chia sẻ (báo chí, không phải tài liệu dev): https://9to5google.com/2018/09/24/google-lens-1-1-apk-insight-teardown/ · https://www.androidpolice.com/2018/09/26/can-now-share-image-app-google-lens-apk-download/
- Restricted settings với app cài ngoài: https://www.androidauthority.com/android-13-sideloading-apps-restrictions-3161162 · https://androidauthority.com/android-15-restricted-settings-sideloading-3481098
- ColorOS 15 bản CN có khoanh tìm riêng; bản quốc tế có Circle to Search của Google: https://www.gsmarena.com/oppo_announces_coloros_15_with_new_design_language_focus_on_ai-news-64966.php · https://www.talkandroid.com/494545-coloros15-google-ai/

# NTF-UC02 — Xem trạng thái theo dõi trong app và trên tiện ích màn hình chính

> Trạng thái: implemented (chưa build ở CI, chưa thử trên máy) · Việc: 2026-12-09-giao-dien-va-cap-quyen, 2026-12-09-giao-dien-lich-thu-chat, 2026-12-09-pex-sieu-app, 2026-12-09-tab-tai-khoan-gon (BR-9, BR-10), 2026-12-09-chong-sot-thu-chay-nen (BR-1, BR-2, BR-4, SC8), 2026-12-10-on-dinh-tu-kiem (BR-10 mặc định), 2026-12-10 sửa chấm đỏ sau khi thêm tài khoản (BR-9, SC9), 2026-12-10-bo-cuc-tong-quan-thiet-lap (BR-1, BR-2, BR-6, BR-9, BR-10, SC5, SC9, SC10), 2026-12-10-kiem-som-va-huong-dan-on-dinh (BR-8), 2026-12-11-thong-bao-dong-ho (BR-2 kênh im lặng, hạn chế chạy nền, tiết kiệm dữ liệu; BR-7 thử cho đồng hồ; BR-8 Tự khởi động; SC11–SC13) · Cập nhật: 2026-12-11

## Mục tiêu
Chủ máy liếc nhanh biết app còn đang theo dõi không, đang trong hay ngoài giờ thông báo, lần kiểm gần nhất lúc nào và có ổn không, mà không phải đọc bảng số đo.

## Phạm vi
- Vai trò: chủ máy.
- Màn hình app chia 3 tab: Tổng quan (gồm danh sách và thao tác tài khoản), Thiết lập (mọi cài đặt), Hướng dẫn. Giao diện theo Material You (màu lấy từ hình nền, Android 12+).
- Tiện ích (widget) trên màn hình chính Android.
- Ngoài phạm vi: hiện nội dung thư trong app hay tiện ích (NTF-UC01/BR-6); hiện package, SHA-1 hay thông tin kỹ thuật trong app (chỉ ở README).

## Quy tắc nghiệp vụ
- BR-1: Tab Tổng quan hiện:
  - đang theo dõi hay đã tắt, và trạng thái giờ thông báo bằng lời ("Trong giờ thông báo, tới 12:00" / "Ngoài giờ thông báo, kiểm lại lúc 07:00 ngày mai");
  - lần kiểm gần nhất: thời điểm, kết quả từng tài khoản bằng lời, số thư mới và số đã báo; lần kiểm kế tiếp;
  - chấm tổng ở đầu tab, cùng bảng màu với BR-9: tắt theo dõi thì xám; chưa có tài khoản, chưa đặt giờ, chưa cho thông báo (kể cả kênh "Thư mới" bị tắt), chưa cho báo thức chính xác, hay lâu không kiểm được (NTF-UC01/BR-13) thì đỏ; còn lại lấy tài khoản xấu nhất;
  - khối **Tài khoản**: mỗi tài khoản một dòng: chấm trạng thái (BR-9) + địa chỉ + số thư/tin vừa báo; bấm vào mở popup tài khoản (BR-9), trong đó trạng thái Gmail, Chat là **Đã kết nối** / **Chưa kết nối** kèm lý do; chưa kiểm lần nào là Chưa kết nối (2026-12-09). Dưới danh sách là chú thích ba màu và nút **Thêm tài khoản Gmail**; lỗi thêm tài khoản (BR-3) hiện ngay trên khối này. Thêm, xoá tài khoản chỉ làm ở đây (user chốt 2026-12-10);
  - nút Kiểm ngay và khối phiên bản (APP-UC01).
  Không hiện bảng số đo.
- BR-2: Thiếu quyền hệ thống cần cho việc báo thư (thông báo, báo thức chính xác), có tài khoản cần cấp lại quyền, hoặc chưa đặt giờ thông báo nào: tab Tổng quan hiện cảnh báo kèm đường tới chỗ xử lý. Cảnh báo của một tài khoản (cần cấp lại quyền, IT chặn, Chat bị chặn) mở thẳng popup của tài khoản đó; chưa có tài khoản thì mở luồng thêm tài khoản; chưa đặt giờ thì sang tab Thiết lập (2026-12-10). Thêm (2026-12-09):
  - kênh "Thư mới" tắt (hoặc "Tin Chat mới" tắt khi có tài khoản công ty): "Thông báo … đang tắt", Xử lý mở đúng trang cài đặt kênh đó;
  - kênh "Thư mới" (hoặc "Tin Chat mới" khi có tài khoản công ty) bật nhưng im lặng (không âm thanh, không rung): "… đang im lặng, đồng hồ có thể không nhận", Xử lý mở đúng trang cài đặt kênh; chỉ cảnh báo, không làm chấm tổng đỏ vì thông báo vẫn hiện trên điện thoại (2026-12-11);
  - pin của app bị đặt "Hạn chế" (Android chặn chạy nền): "Hệ thống đang hạn chế chạy nền của app", Xử lý mở trang thông tin app; làm chấm tổng đỏ vì app gần như không tự kiểm được (2026-12-11);
  - Trình tiết kiệm dữ liệu chặn dữ liệu nền của app: "Tiết kiệm dữ liệu đang chặn dữ liệu nền", Xử lý mở trang cho phép dữ liệu không hạn chế; chỉ cảnh báo vì dịch vụ nền đang chạy vẫn có mạng (2026-12-11);
  - chưa bỏ tối ưu pin: "Chưa bỏ tối ưu pin", chỉ cảnh báo, không làm chấm tổng đỏ (app vẫn chạy, chỉ dễ bị dồn lần kiểm);
  - lâu không kiểm được (NTF-UC01/BR-13): "Đã n phút chưa kiểm được thư", Xử lý đặt lại lịch kiểm ngay và nhắc xem bước Giữ app chạy nền nếu còn lặp lại.
- BR-3: Thêm tài khoản thất bại thì hiện lý do và cách xử lý (cấu hình Google Cloud, đã huỷ, không có mạng…), không chỉ báo "chưa cấp quyền". Mã 8 (Play services "lỗi nội bộ") cũng nhắc kiểm OAuth client trước rồi mới bảo thử lại: user gặp mã 8 khi thêm tài khoản ở bản Personal Extension đầu tiên (package mới `com.personalextension.app`, 2026-12-09); nguyên nhân hay gặp nhất của mã 8 lúc này là chưa có OAuth client cho package mới (chưa xác nhận trên máy).
- BR-4: Tiện ích màn hình chính hiện:
  - trạng thái: Đang theo dõi / Đã tắt / Lâu chưa kiểm được (NTF-UC01/BR-13, do bộ gác vẽ lại) / Có tài khoản lỗi;
  - giờ lần kiểm gần nhất và số thư đã báo;
  - giờ kiểm kế tiếp.
  Bấm nút làm mới thì kiểm ngay; bấm chỗ khác thì mở app.
- BR-5: Tiện ích tự cập nhật sau mỗi lần kiểm, khi bật/tắt theo dõi và khi đổi giờ thông báo. Nó không tự đánh thức máy để cập nhật.
- BR-6: Nhật ký đo vẫn ghi mỗi lần kiểm (số đếm, thời điểm, mã lỗi, nguồn kích hoạt) để phân tích khả năng chạy nền, nhưng không có tab riêng: chỉ có nút Xuất CSV và Xoá ở tab Thiết lập. Lần do người dùng bấm (trong app hay trên tiện ích) được ghi nguồn kích hoạt để loại khỏi phân tích chu kỳ. Nhật ký tự xoá bản ghi quá 7 ngày, dọn tối đa một lần mỗi ngày.
- BR-7: Có nút gửi thông báo thử, để kiểm cách hiển thị và quyền thông báo mà không cần thư thật. Mỗi lần bấm là một thông báo mới, không ghi đè lần trước (ghi đè chỉ là cập nhật, đồng hồ có thể không nhận lại). Nút **Thử cho đồng hồ** (tab Thiết lập và bước thông báo ở tab Hướng dẫn, 2026-12-11): chờ 8 giây để người dùng khoá màn hình rồi phát lần lượt 8 kiểu, cách nhau 6 giây, tiêu đề ghi số kiểu. Kiểu 1 tối giản (chỉ tiêu đề, nội dung, hiện trên màn khoá); các kiểu sau cộng dồn, mỗi kiểu giữ mọi thành phần của kiểu trước và thêm một: 2 màu, 3 ảnh lớn, 4 dòng phụ, 5 chữ mở rộng, 6 loại email và giờ, 7 ẩn nội dung trên màn khoá, 8 nhóm và nút (giống thư thật). Kiểu đầu tiên không tới đồng hồ chỉ ra thành phần làm app đồng hồ bỏ thông báo. Thông báo thử hẹn giờ trong tiến trình app: vuốt app khỏi đa nhiệm thì không phát. Kết quả trên Band 10 (2026-12-11): về màn hình chính rồi khoá máy thì cả 8 kiểu cộng dồn đều tới, tức thông báo thư thật sang được đồng hồ.
- BR-8: Tab Hướng dẫn chỉ có các bước quan trọng, theo thứ tự:
  - Google Cloud: các nút mở thẳng trang bật Gmail API, tạo màn đồng ý, thêm Test users, tạo client Android (giá trị package/SHA-1 xem README);
  - thêm tài khoản; cấp quyền (thông báo, báo thức chính xác, bỏ tối ưu pin) gộp một bước;
  - giữ app chạy nền trên ColorOS (cho chạy nền, tự khởi động, khoá thẻ đa nhiệm; tắt "Tối ưu hoá chế độ chờ khi ngủ" để máy không cắt mạng của app khi đoán người dùng đang ngủ, 2026-12-10; nút **Tự khởi động** mở thẳng trang Tự khởi động của ColorOS, máy không mở được thì về trang thông tin app, 2026-12-11); thông báo nổi + gửi thử; đồng hồ: bật Personal Extension trong app đồng hồ rồi mở lại app đồng hồ, kênh phải có âm thanh, nhiều đồng hồ chỉ nhận khi điện thoại khoá màn hình, nút Thử cho đồng hồ (2026-12-11);
  - bật theo dõi;
  - tuỳ chọn: tiện ích màn hình chính.

  Bước app kiểm được thì tự hiện ✓. Lần đầu mở app (chưa có tài khoản) vào thẳng tab này.
- BR-9: Danh sách tài khoản gọn, nằm ở tab Tổng quan (user chốt 2026-12-09; chuyển từ tab Tài khoản cũ ra Tổng quan 2026-12-10):
  - mỗi tài khoản một dòng: **chấm trạng thái** + địa chỉ, không có chữ trạng thái và hàng nút. Chấm gộp Gmail và Chat (tài khoản công ty), lấy bên xấu hơn (đỏ > vàng > xanh lá):
    - **vàng** (cần cấp quyền): đang chờ cấp lại quyền Gmail, Google không trả quyền (hết hạn 7 ngày, `auth_*`, 401), hoặc Chat chưa cấp / thiếu quyền;
    - **đỏ** (chưa kết nối): chưa kiểm lần nào, hoặc lỗi cấp quyền không gỡ được (IT chặn, 403, chưa bật API hay chưa cấu hình Chat app, mất mạng, Google lỗi);
    - **xanh lá**: đọc được bình thường.
  - dưới danh sách một dòng chú thích ba màu;
  - thêm tài khoản thành công thì kiểm ngay tài khoản đó, và mọi lần kiểm (kể cả chạy nền) xong thì màn hình tự cập nhật chấm, không phải mở lại app (2026-12-10). Trước đây tài khoản vừa thêm đỏ "chưa kiểm lần nào" tới khi mở lại app hoặc thêm tài khoản khác;
  - bấm dòng tài khoản → popup: dòng Gmail và dòng Chat bằng lời như BR-1, lý do và cách xử lý (nội dung dấu * của NTF-UC01/BR-10), nút **Cấp lại quyền Gmail**, nút Chat **Cấp quyền Chat** (chưa cấp hoặc thiếu quyền) hay **Cấp lại quyền Chat** (lần kiểm gần nhất đã đọc được Chat hoặc lỗi khác thiếu quyền), **Xoá tài khoản** (vẫn hỏi lại), **Đóng**.
  - Tài khoản công ty không dùng Chat sẽ luôn vàng (chấp nhận; cần thì thêm tuỳ chọn "Không dùng Chat").
  - Tab Tài khoản cũ đổi tên thành **Thiết lập** (icon bánh răng), chỉ còn giờ thông báo, cách kiểm thư, quyền và thông báo, nhật ký đo; không còn danh sách tài khoản (user chốt 2026-12-10).
- BR-10: Cách chạy nền (mục "Cách kiểm thư") có tên theo điều được ưu tiên, mỗi tên có icon tròn dấu hỏi (dấu hỏi nằm giữa vòng tròn, 2026-12-10) bấm vào hiện giải thích cụ thể (user chốt 2026-12-09); tab Tổng quan dùng cùng tên:
  - **Ưu tiên tối ưu pin** (PoC chế độ A): mỗi lần kiểm hẹn Android đánh thức máy, không thông báo thường trực, ít tốn pin; máy nằm yên lâu thì Android giới hạn số lần đánh thức nên kiểm thưa hơn chu kỳ; cần quyền Báo thức chính xác.
  - **Ưu tiên thông báo chính xác** (PoC chế độ B): trong giờ thông báo chạy liên tục, kiểm đều hơn, có thông báo thường trực, tốn pin hơn; hết giờ tự dừng.
  - Chưa chọn thì mặc định **Ưu tiên thông báo chính xác**, vì thông báo ổn định được ưu tiên hơn pin (user chốt 2026-12-10). Người đã chọn giữ nguyên lựa chọn.
  - Dòng quyền "Báo thức chính xác" giữ tên vì đó là tên quyền trong Cài đặt Android.

## Scenario
```gherkin
Scenario: NTF-UC02-SC1 Tổng quan hiện trạng thái giờ thông báo và lần kiểm gần nhất
  Given giờ thông báo 07:00–12:00, bây giờ là 10:02
  And lần kiểm lúc 10:02 có tài khoản 1 ổn với 1 thư đã báo và tài khoản 2 cần cấp lại quyền
  When mở tab Tổng quan
  Then thấy "Trong giờ thông báo, tới 12:00", "10:02", tài khoản 1 "Đã kết nối · 1 thư đã báo", tài khoản 2 "Chưa kết nối · Cần cấp lại quyền"
  And không thấy bảng số đo

Scenario: NTF-UC02-SC2 Thêm tài khoản lỗi cấu hình Google Cloud
  Given OAuth client Android trong Google Cloud sai SHA-1
  When thêm một tài khoản
  Then app báo lỗi mã 10 và gợi ý kiểm package và SHA-1 trong Google Cloud
  When Google trả mã 8
  Then app cũng gợi ý kiểm OAuth client (package, SHA-1) trước, rồi mới bảo thử lại sau ít phút

Scenario: NTF-UC02-SC3 Tiện ích sau một lần kiểm
  Given tiện ích đã đặt trên màn hình chính và đang theo dõi
  When lần kiểm lúc 10:04 xong
  Then tiện ích hiện "Đang theo dõi" và giờ 10:04

Scenario: NTF-UC02-SC4 Nhật ký chỉ giữ 7 ngày
  Given nhật ký có dòng ghi 8 ngày trước và dòng ghi hôm qua
  When app dọn nhật ký
  Then chỉ còn dòng tiêu đề và dòng hôm qua

Scenario: NTF-UC02-SC5 Chấm trạng thái tài khoản
  Given tài khoản 1 lần kiểm gần nhất đọc được Gmail
  And tài khoản 2 cần cấp lại quyền Gmail
  And tài khoản công ty 3 đọc được Gmail nhưng chưa cấp quyền Chat
  And tài khoản 4 vừa thêm, chưa kiểm lần nào
  When mở tab Tổng quan
  Then tài khoản 1 chấm xanh lá, tài khoản 2 và 3 chấm vàng, tài khoản 4 chấm đỏ

Scenario: NTF-UC02-SC6 Nút Chat thống nhất với Gmail
  Given tài khoản công ty đã cấp quyền Chat và lần kiểm gần nhất đọc được Chat
  When bấm vào tài khoản đó
  Then popup có nút "Cấp lại quyền Gmail" và "Cấp lại quyền Chat"

Scenario: NTF-UC02-SC7 Giải thích cách chạy nền
  When bấm icon dấu hỏi cạnh "Ưu tiên thông báo chính xác"
  Then hiện giải thích: chạy liên tục trong giờ thông báo, có thông báo thường trực, tốn pin hơn

Scenario: NTF-UC02-SC8 Cảnh báo khi kênh thông báo tắt hoặc lâu không kiểm được
  Given đang theo dõi, giờ thông báo 07:00–22:00, kênh "Thư mới" đang tắt
  And lần kiểm cuối lúc 09:00, bây giờ là 10:00
  When mở tab Tổng quan
  Then mục Cần xử lý có "Thông báo Thư mới đang tắt" và "Đã 60 phút chưa kiểm được thư", chấm tổng đỏ
  And widget hiện "Lâu chưa kiểm được"

Scenario: NTF-UC02-SC9 Tài khoản vừa thêm xanh ngay
  Given app đang mở ở tab Tổng quan
  When thêm một tài khoản Gmail và cấp quyền thành công
  Then app kiểm ngay tài khoản đó và chấm của nó chuyển xanh lá mà không phải mở lại app
  When một lần kiểm chạy nền xong trong lúc app đang mở
  Then chấm trạng thái mọi tài khoản cập nhật theo lần kiểm đó

Scenario: NTF-UC02-SC10 Thêm, xoá tài khoản ở Tổng quan; tab Thiết lập chỉ có thiết lập
  When mở app
  Then thanh dưới có ba tab Tổng quan, Thiết lập, Hướng dẫn
  And tab Tổng quan có khối Tài khoản với nút "Thêm tài khoản Gmail"
  When bấm một tài khoản, chọn "Xoá tài khoản" rồi xác nhận
  Then app thôi kiểm tài khoản đó và dòng của nó biến mất
  And tab Thiết lập không có danh sách tài khoản

Scenario: NTF-UC02-SC11 Cảnh báo kênh im lặng
  Given đang theo dõi, kênh "Thư mới" bật nhưng đã tắt âm thanh
  When mở tab Tổng quan
  Then mục Cần xử lý có "Thư mới đang im lặng, đồng hồ có thể không nhận"
  And chấm tổng không đỏ vì lý do này
  When bấm Xử lý
  Then mở trang cài đặt của kênh "Thư mới"

Scenario: NTF-UC02-SC12 Thử cho đồng hồ
  Given đã cho phép thông báo
  When bấm "Thử cho đồng hồ", về màn hình chính rồi khoá máy
  Then sau khoảng 8 giây có lần lượt 8 thông báo "Thử đồng hồ 1/8 · tối giản" tới "8/8 · + nhóm, nút", cách nhau 6 giây
  And kiểu 1 chỉ có tiêu đề, nội dung; mỗi kiểu sau giữ mọi thành phần của kiểu trước và thêm một
  And bấm Gửi thử hai lần thì có hai thông báo thử riêng

Scenario: NTF-UC02-SC13 Cảnh báo hạn chế chạy nền, tiết kiệm dữ liệu
  Given đang theo dõi, pin của app đặt "Hạn chế" và Trình tiết kiệm dữ liệu đang bật
  When mở tab Tổng quan
  Then mục Cần xử lý có "Hệ thống đang hạn chế chạy nền của app" và "Tiết kiệm dữ liệu đang chặn dữ liệu nền"
  And chấm tổng đỏ vì hạn chế chạy nền
  When ở tab Hướng dẫn bấm "Tự khởi động"
  Then mở trang Tự khởi động của ColorOS, hoặc trang thông tin app nếu máy không có trang đó
```

## Cài đặt
Chưa build được ở máy dev: test và build chạy ở CI khi push.

| Quy tắc | Code | Test |
|---|---|---|
| BR-1 tổng quan | lưu tóm tắt `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:109`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:31`; lời `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:244`; trạng thái giờ `plugins/gmail/src/main/java/com/personalextension/gmail/NotifySchedule.kt:79`; tab `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:49` | `RunSummaryTest.kt`, `NotifyScheduleTest.kt` (SC1) |
| BR-1 chấm tổng, dòng tài khoản | `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:199`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:107`, khối Tài khoản `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:143`, dòng `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:147`, số thư/tin vừa báo `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:254`, nút thêm `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:160`, popup `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:179` | `RunSummaryTest.kt` (SC1, SC5) |
| BR-2 cảnh báo cần xử lý | `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:69`, cảnh báo tài khoản mở popup `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:71`; kênh tắt `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:82`, kênh im lặng `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:86`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:87`, `plugins/gmail/src/main/java/com/personalextension/gmail/NotifyRules.kt:28`, mở đúng kênh `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:349`; tối ưu pin `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:96`; hạn chế chạy nền `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:99`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:323`; tiết kiệm dữ liệu `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:101`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:327`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:331`; lâu không kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:104`, đặt lại lịch `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:195`; chấm tổng `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:107` | ngưỡng: `SyncRulesTest.kt` (NTF-UC01-SC14); giao diện thử trên máy (SC8) |
| BR-3 lý do thêm tài khoản lỗi | `plugins/gmail/src/main/java/com/personalextension/gmail/AuthError.kt:21`, `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:237` | `AuthErrorTest.kt` (SC2) |
| BR-4 tiện ích | `plugins/gmail/src/main/java/com/personalextension/gmail/StatusWidget.kt:41`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:289`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:298`; nút kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/CheckReceiver.kt:28`; lâu chưa kiểm được `plugins/gmail/src/main/java/com/personalextension/gmail/StatusWidget.kt:47` | `RunSummaryTest.kt` (SC3, SC8) |
| BR-5 cập nhật tiện ích, không tự đánh thức | `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:140`, `plugins/gmail/src/main/res/xml/gmail_widget_status_info.xml:14` | — |
| BR-6 nhật ký đo, giữ 7 ngày | ghi nguồn kích hoạt `plugins/gmail/src/main/java/com/personalextension/gmail/CheckRunner.kt:118`; dọn `plugins/gmail/src/main/java/com/personalextension/gmail/RunLog.kt:65`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunLog.kt:77`; nút ở `plugins/gmail/src/main/java/com/personalextension/gmail/ui/SettingsTab.kt:91` | `RunLogTest.kt` (SC4) |
| BR-7 thông báo thử | `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:246`; thử cho đồng hồ `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:312`, `plugins/gmail/src/main/java/com/personalextension/gmail/Notifier.kt:317`, hẹn giờ `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:370`, nút `plugins/gmail/src/main/java/com/personalextension/gmail/ui/SettingsTab.kt:88`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/GuideTab.kt:120` | `NotifyRulesTest.kt` (SC11 ngưỡng im lặng); SC12 kiểm trên máy |
| BR-8 nút Tự khởi động | `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:337`, danh sách màn `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:421`, nút `plugins/gmail/src/main/java/com/personalextension/gmail/ui/GuideTab.kt:102` | (SC13 kiểm trên máy) |
| BR-9 danh sách tài khoản gọn | chọn màu `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:185`, `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:24`; nhãn nút Chat `plugins/gmail/src/main/java/com/personalextension/gmail/RunSummary.kt:203`; danh sách `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:143`, chú thích `plugins/gmail/src/main/java/com/personalextension/gmail/ui/Components.kt:90`, màu `plugins/gmail/src/main/java/com/personalextension/gmail/ui/Components.kt:79`; popup `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:212`, xoá hỏi lại `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:189`; tab Thiết lập `plugins/gmail/src/main/java/com/personalextension/gmail/ui/SettingsTab.kt:39`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AppScreen.kt:29` | `RunSummaryTest.kt` (SC5, SC6) |
| BR-9 thêm tài khoản rồi kiểm ngay, tự cập nhật chấm | `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:275`; theo dõi tóm tắt lần kiểm `plugins/gmail/src/main/java/com/personalextension/gmail/MainActivity.kt:116`, `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:146` | (SC9 kiểm trên máy: logic nằm ở Activity) |
| BR-10 tên cách chạy nền, icon dấu hỏi | `plugins/gmail/src/main/java/com/personalextension/gmail/ui/Components.kt:65`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/Components.kt:68`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/Components.kt:56`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/SettingsTab.kt:65`, `plugins/gmail/src/main/java/com/personalextension/gmail/ui/OverviewTab.kt:65`; dấu hỏi căn giữa `plugins/gmail/src/main/java/com/personalextension/gmail/ui/Components.kt:128`; mặc định Ưu tiên thông báo chính xác `plugins/gmail/src/main/java/com/personalextension/gmail/Prefs.kt:22` | (thử trên máy, SC7) |
| BR-8 hướng dẫn | `plugins/gmail/src/main/java/com/personalextension/gmail/ui/GuideTab.kt:36`, tối ưu khi ngủ `plugins/gmail/src/main/java/com/personalextension/gmail/ui/GuideTab.kt:95`, mở tab đầu `plugins/gmail/src/main/java/com/personalextension/gmail/ui/AppScreen.kt:36` | — |

## Câu hỏi mở
- [x] "Theo dõi nhiều email cùng lúc": user xác nhận là hệ quả của lỗi cấp quyền (thêm email nào cũng lỗi), code đã kiểm mọi tài khoản mỗi lần.
- [ ] Launcher ColorOS có cho đặt tiện ích bằng nút trong app (`requestPinAppWidget`) không.

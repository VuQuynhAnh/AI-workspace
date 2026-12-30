# Giữ server GoldFolio sống và giá không bị cũ

Việc: 2026-12-30-giu-server-song · Trạng thái: đã lên main (95d2ca1), widget lo việc đánh thức; cron-job.org là dự phòng tuỳ chọn · Spec: PRICE-BR-009, PRICE-BR-010 (mới), HOLD-UC02/BR-5, SC7 · Repo: goldfolio · Branch: `feat/giu-server-song`

## Bối cảnh
- Render Free ngủ sau 15 phút không có request từ ngoài. Lúc ngủ thì lịch lấy giá 15 phút/lần (`server/src/prices/scheduler.ts:11`) cũng dừng.
- Supabase Free tạm dừng project khi khoảng 7 ngày không có hoạt động trong DB, phải vào bấm Restore. Server không kết nối được DB thì thoát lúc khởi động (`server/src/index.ts:13`).
- Widget gọi 30 phút/lần. Mỗi lần gọi đánh thức server, nhưng `/api/widget` trả giá trong DB ngay, không chờ lượt lấy giá đang chạy, nên widget hiện giá của lần thức trước.

## Cách làm
Server đang ngủ không tự đánh thức được, nên cần lịch gọi từ ngoài: cron-job.org gọi `GET /api/health` mỗi giờ, 6:00–22:00, phút 0 và phút 2 (user chốt 2026-12-30: miễn phí 100%, gọi thưa, chấp nhận lúc khác server ngủ). Server thức thì lịch lấy giá sẵn có tự chạy, và các truy vấn của nó cũng là hoạt động cho Supabase.

Không dùng GitHub Actions: lịch hay chạy trễ, và tự tắt sau 60 ngày repo public không có hoạt động.

## Checklist
- [x] Test trước: `server/test/health.test.ts` (không cần đăng nhập, có truy vấn DB, DB lỗi thì 503, không lộ dữ liệu, không gọi nguồn giá)
- [x] Test trước: `price-service.test.ts`, `widget.test.ts` (giá quá hạn thì chờ lấy mới; còn mới thì không gọi nguồn; nhiều lượt gọi cùng lúc chỉ lấy một lần; quá 10 giây hoặc lỗi thì trả giá cũ)
- [x] `server/src/prices/service.ts`: nhớ lần kiểm giá gần nhất, gộp các lượt `refreshLive` trùng nhau, thêm hàm chờ giá mới có giới hạn thời gian
- [x] `server/src/app.ts`: `GET /api/health` trả `{ ok, priceCheckedAt }`
- [x] `server/src/widget/routes.ts`: chờ giá mới trước khi dựng số liệu; tắt lấy giá (`PRICE_FETCH_ENABLED=0`) thì không chờ
- [x] README mục Deploy (cách tạo lịch cron-job.org), bảng API; ARCHITECTURE (§6.12 và endpoint mới; file sát 15 KB nên phải gọn), ARCHITECTURE-WIDGET; spec phần Cài đặt; glossary nếu cần
- [x] `npm test`, `npm run lint`, `node tools/check-docs.mjs`
- [x] Push GoldFolio lên `main`
- [x] App: lịch nền mỗi giờ, dòng "Tự cập nhật", nút "Cho phép chạy nền" (HOLD-UC02/BR-9; user báo widget chỉ đổi khi bấm tay)
- [ ] User: cập nhật app lên 1.0.7, kiểm dòng "Tự cập nhật" sau 1–2 tiếng không bấm
- [ ] User: kiểm bản deploy trên Render (`/api/health`), cho GoldFolio chạy nền trên điện thoại; tuỳ chọn: tạo lịch cron-job.org

## Rủi ro
- Render cho 750 giờ Free/tháng cho cả workspace; lịch này tốn khoảng 150 giờ, cộng lúc widget và web gọi (tối đa 744 giờ nếu thức suốt). GoldFolio là service duy nhất. Có thêm service Free khác thì hết giờ và mọi service Free bị dừng tới đầu tháng sau.
- Nhân viên Render từng viết trên diễn đàn rằng ping để giữ service Free thức là lạm dụng. Lịch mỗi giờ vẫn để service ngủ giữa các lượt nên nhẹ hơn nhiều.
- cron-job.org ngừng chạy thì server lại ngủ; phần chờ giá mới của widget vẫn giữ giá đúng.
- `/api/health` công khai: chỉ chạy một truy vấn nhẹ, không kích hoạt gọi Phú Quý.

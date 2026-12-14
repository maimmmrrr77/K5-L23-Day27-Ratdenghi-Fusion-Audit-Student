# Báo cáo cá nhân — NguyenAnhTien-2A202603120

## 1. Thông tin thành viên

- Họ tên: Nguyễn Anh Tiến
- MSSV: 2A202603120
- Email: tiennguyeniotd22@gmail.com
- Bí danh & vai trò trong nhóm: P1 — Trưởng guideline (Nhánh A)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ:
  - `calib_deg: 0.5` (giữ nguyên tiêu chí lô, tương đương ~9 px ở tâm ảnh với `fx = 1000 px`).
  - `calib_min_frames: 3` (camera sạch 01–04 có 0 frame > 0,5°; lỗi thật kéo dài liên tiếp 12 frame ở `sequence_01/cam03` f8–19 và 10 frame ở `sequence_03/cam05` f0–9).
  - `moving_px: 6.0` (11/12 cặp camera sạch có hiệu `xe_chay - xe_do ≤ +4,5 px`, cao nhất tại `sequence_02/cam03` f01; lỗi đồng bộ tại `sequence_03/cam05` f0–9 đạt `+6,3..+13,8 px`, trung vị theo frame `+9,7 px`).
  - `moving_speed_ms: 1.0` (tách rõ 25 track xe đỗ trong khoảng `0,00–0,75 m/s` khỏi 16 track xe chạy trong khoảng `6,77–13,36 m/s`).
  - `size_cv: 0.05` (38/41 track có `size_cv = 0,0` và 2/41 track ≤ `0,021` là `sequence_03` track `4, 6`; tách rõ outlier `sequence_01` track `3` đạt `0,1111` với biến dạng chiều dài 25% từ f10–19).
  - `yaw_jump_deg: 90` (40/41 track có `max_yaw_jump_deg = 0,0°`, tách rõ outlier `sequence_03` track `2` nhảy `180,0°` ở f6–9).
  - `v_max_car_ms: 35` (tốc độ cặp frame bình thường trên toàn bộ 41 track ≤ `14,07 m/s`, tách rõ 2 trường hợp nhảy ID `84,46 m/s` và `84,44 m/s` ở `sequence_03` track `4` và `6` tại f11→12).
  - `no_support_frames: 3` (40/41 track luôn có ≥ 25 điểm LiDAR trên mặt đường; tách rõ box ma `sequence_04` track `90` có 0 điểm liên tiếp 8 frame f4–11).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): Đối chiếu kết quả xác nhận trên CVAT trong `ket-qua/audit_log.csv`: cờ `calib_step` tại `sequence_01` / f8 / track `4` / `cam03` (**đúng** — xe đỗ và xe chạy trên ảnh cùng lệch ~20 px, khớp số đo `18,7 px` vs `20,5 px`); cờ `size_drift` tại `sequence_01` / f15 / track `3` / `cam01` (**sai** — hộp vẫn ôm vừa thân xe trên ảnh, cho ra precision tập thực hành là `7/8`).
- Một lần đổi ý khi thấy số liệu mới: Sau khi phân tích đầy đủ `track_health_01..04.csv` và tốc độ từng cặp frame, nhận thấy tốc độ bình thường tối đa chỉ `14,07 m/s` và góc quay từng bước đều `0,0°` ngoài 1 ca lật `180°`, nên đã siết chặt `v_max_car_ms` từ `50` xuống `35 m/s` và `yaw_jump_deg` từ `120°` xuống `90°`, đồng thời kiểm chứng lại trên `sequence_02` sạch vẫn ra `0` cờ giả.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch trung vị (px) giữa nhóm **xe đỗ** và **xe chạy** trên cùng camera, cùng đoạn frame. Trên `sequence_01/cam03` đoạn f8–19, cả xe đỗ (`18,7 px`, track `5`: `29,9 px`) và xe chạy (`20,5 px`, track `7`: `21,7 px`) lệch gần như nhau (`+1,8 px`) → **calibration (`SNS`)**. Ngược lại, trên `sequence_03/cam05` đoạn f0–9, xe đỗ vẫn khớp (`1,9 px`, track `1`: `4,0 px`) còn xe chạy lệch mạnh (`12,5 px`, track `8`: `20,1 px`, hiệu `+10,6 px`, hệ số dốc `+1,98 px/(m/s)`) → **đồng bộ thời gian (`SNS`/`PRC`)**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - Hoàn thiện `ket-qua/thresholds.yaml` đủ 6 ngưỡng kèm `# lý do:` bằng số và giữ nguyên `calib_deg: 0.5`.
  - Xuất và phân tích phân bố 41 track từ `ket-qua/track_health_01..04.csv`.
  - Bàn giao bảng so sánh xe đỗ / xe chạy 12 cặp `(sequence × camera)` và cập nhật chứng minh `sequence_02` sạch cùng số đo đồng bộ `sequence_03/cam05` f0–9 (`1,9 px` vs `12,5 px`, hiệu `+10,6 px`, slope `+1,98 px/(m/s)`) vào `ket-qua/check_report.md`.
  - Đọc kết quả hold-out `ket-qua/flags_holdout.csv` trên `sequence_05` với ngưỡng đã khóa tại tag `lock-d27`: phát hiện 3 cờ đều đúng — `calib_step` `cam01` f12–19 (`0,75°`, `calib_log.json` đổi `0° → 0,7°` tại f12, xe đỗ và xe chạy cùng lệch `11–16 px`, hiệu `-5,2..+0,3 px` → lỗi calibration `SNS`) và `implied_speed` track `3` (`95 m/s`), track `8` (`91 m/s`) tại f14→15 (tráo tọa độ `(18,91; -6,07) ↔ (14,28; 1,79)` → tráo ID `LBL`). Chuẩn bị số liệu cho Slide 1 và Slide 3.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là lỗi **đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn. Xe đỗ có vận tốc ≈ 0 nên lệch thời gian Δt không gây lệch vị trí chiếu, còn xe chạy dịch chuyển thêm quãng đường `v · Δt` khiến cuboid trượt khỏi thân xe. Mã nguyên nhân gốc hợp lệ là `SNS` (cảm biến/đồng bộ phần cứng) hoặc `PRC` (quy trình đồng bộ/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` làm tập kiểm tra độc lập (hold-out), tránh việc nhìn kết quả lỗi trên tập kiểm tra rồi chỉnh ngược ngưỡng cho vừa khít (overfitting / rò rỉ dữ liệu), đảm bảo đánh giá khách quan bộ ngưỡng trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là (1) **nhảy/nhầm track ID (ID switch)** khiến cùng một `track_id` ở frame kế tiếp gán sang một xe khác ở xa, hoặc (2) **lỗi đặt vị trí cuboid 3D đột ngột** (`LBL`/`MDL`) khiến box nhảy vọt ra khỏi xe thật ở một frame. Một lượt mở ảnh để phân biệt: mở **1 frame và 1 camera** ngay tại cặp frame xảy ra bước nhảy (gắn với `track_id` đó) — nếu cuboid mới vẫn khớp khít thân một chiếc xe khác trong khi xe ban đầu đổi ID/mất nhãn thì là **ID switch**; nếu cuboid nhảy vào khoảng trống không khớp xe nào trên ảnh thì là **lỗi đặt box đơn lẻ**.

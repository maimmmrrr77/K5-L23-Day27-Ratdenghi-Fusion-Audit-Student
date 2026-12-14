# Báo cáo cá nhân — LeTrungSang-2A202603125

## 1. Thông tin thành viên

- Họ tên: Lê Trung Sang
- MSSV: 2A202603125
- Email: trungsangle123@gmail.com
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (Nhánh A)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ:
  - `calib_deg: 0.5` (giữ tiêu chí lô, tương đương ~9 px tại tâm ảnh với `fx = 1000 px`).
  - `calib_min_frames: 3` (camera sạch 01–04 có 0 frame > 0.5°; lỗi thật kéo 12 frame ở `sequence_01/cam03` f8–19 và 10 frame ở `sequence_03/cam05` f0–9).
  - `moving_px: 6.0` (11/12 cặp sequence × camera có hiệu xe chạy − xe đỗ ≤ +4.5 px; lỗi đồng bộ `sequence_03/cam05` f0–9 đạt +6.3…+13.8 px, trung vị +9.7 px).
  - `moving_speed_ms: 1.0` (25 track xe đỗ 0.00–0.75 m/s tách khỏi 16 track xe chạy 6.77–13.36 m/s).
  - `size_cv: 0.05` (38/41 track = 0.0, 2/41 ≤ 0.021; outlier `sequence_01/track 3` = 0.111 vì dài thêm 25% từ f10).
  - `yaw_jump_deg: 90` (40/41 track = 0.0°; outlier `sequence_03/track 2` lật 180° f6–9).
  - `v_max_car_ms: 35` (tốc độ bình thường ≤ 14.07 m/s; 2 nhảy ID 84.44–84.46 m/s ở `sequence_03/track 4, 6` f11→12).
  - `no_support_frames: 3` (40/41 track có ≥ 25 điểm LiDAR; box ma `sequence_04/track 90` = 0 điểm liên tiếp 8 frame f4–11).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): Nhật ký P3 xác nhận cờ `calib_step` tại `sequence_01/cam03` f8, track 4 — **đúng**: xe đỗ và xe chạy đều lệch khoảng 20 px như nhau nên là lệch calibration. Số liệu khớp: `calib_log.json` đổi 0.01° → 0.90° đúng tại f8 và giữ tới f19; độ lệch trung vị 19.0 px (xe đỗ) và 20.6 px (xe chạy), hiệu +1.6 px.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_03/cam05` f0–9 lệch 9.7 px nên nghi calibration; sau khi tách xe đỗ (1.9 px) khỏi xe chạy (12.5 px) và thấy `calib_log.json` giữ 0.01° suốt 20 frame, đổi kết luận sang **đồng bộ thời gian (SNS/PRC)**. Tương tự, cờ `size_drift` seq01/track 3 ban đầu đánh giá đúng theo `size_cv`; P3 mở `cam01` f15 thấy hộp vẫn vừa xe nên đổi sang **cờ sai**, precision toàn bộ còn 7/8.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So trung vị độ lệch của **xe đỗ** và **xe chạy** trên cùng camera, cùng đoạn frame. Calibration làm cả hai nhóm lệch như nhau; đồng bộ chỉ làm xe chạy lệch và lệch tăng theo tốc độ. `sequence_01/cam03` f8–19: 19.0 px vs 20.6 px (+1.6) → calibration. `sequence_03/cam05` f0–9: 1.9 px vs 12.5 px (+10.6) → đồng bộ.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - Chạy `python -m labkit --health sequence_01..04` để tái tạo 4 bảng `track_health_01..04.csv` (41 track) làm căn cứ chốt ngưỡng.
  - Sinh `ket-qua/flags_01..04.csv` bằng `scripts/fusion_checks_l2.py` với `ket-qua/thresholds.yaml`: 8 cờ (seq01: 2, seq02: 0, seq03: 4, seq04: 2). P3 đã xác nhận trên CVAT 7/8 cờ đúng; riêng `size_drift` seq01/track 3 là cờ sai nên `flags_01.csv` ghi `checked=yes, correct=no`.
  - Điền `ket-qua/check_report.md`: precision 7/8, nêu `sequence_02` sạch (0 cờ, hiệu lớn nhất +4.5 px < 6.0) và cặp số xe đỗ/xe chạy cho calibration và đồng bộ.
  - Chạy hold-out đúng **một lần** trên `data/sequence_05` với ngưỡng đã chốt, ghi `ket-qua/flags_holdout.csv`: 3 cờ — `calib_step` cam01 f12–19 (0.75°), `implied_speed` track 3 và 8 f14→15 (95 và 91 m/s). `calib_log.json` của cam01 đổi 0° → 0.7° tại f12, còn xe đỗ và xe chạy cùng lệch 11–16 px (hiệu −5.2…+0.3 px) nên đây là calibration, không phải đồng bộ. Track 3 đổi từ (18.91, −6.07) sang (13.63, 1.77) đúng lúc track 8 đổi từ (14.28, 1.79) sang (18.88, −6.05) tại f15, xác nhận nhầm ID.
  - Không sửa `audit_log.csv`, `qc6.csv`, `decision.md`, `present.pdf` vì thuộc P3/P4/P5. Hold-out chạy đúng một lần với ngưỡng đã chốt ở `06c1f4a`; sau khi pull, tag `lock-d27` đã có tại `b95876e`, và `flags_holdout.csv` được commit sau tag.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi **đồng bộ thời gian** giữa ảnh camera và LiDAR/nhãn. Xe đỗ có vận tốc ≈ 0 nên sai lệch thời gian Δt không làm đổi vị trí chiếu; xe chạy dịch thêm `v · Δt`, nên càng nhanh càng lệch. Mã nguyên nhân gốc: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để `sequence_05` là tập kiểm tra độc lập. Nếu xem kết quả 05 rồi chỉnh ngưỡng cho vừa thì là overfitting/rò rỉ dữ liệu; khóa trước giúp coach chấm đúng năng lực bộ ngưỡng trên dữ liệu chưa thấy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: (1) **nhầm/nhảy track ID** khi cùng `track_id` bị gán sang xe khác ở xa; (2) **đặt cuboid sai đột ngột** (`LBL`/`MDL`) làm tâm box nhảy ra khỏi xe. Một lượt mở ảnh: mở đúng camera và cặp frame xảy ra bước nhảy; nếu cuboid khớp thân một xe khác trong khi xe cũ đổi ID thì là nhầm ID, nếu cuboid nằm giữa khoảng trống không khớp xe nào thì là lỗi đặt box.

# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` f8–19, 1.10°; `calib_log.json` đổi 0.01° → 0.90° đúng tại f8 và giữ tới f19 |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` f0–9, hiệu xe chạy − xe đỗ = +9.7 px (ngưỡng 6.0); calibration giữ 0.01° suốt 20 frame |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | track 5: `l=9.50 m` ngoài khoảng [3.0, 6.0]; thân xe chỉ dài 4.77 m, sai suốt f0–19 |
| size_drift | 01, 03 | 2 | 2 | 2 | 0 | 2/2 | seq01/t3 dài 4.35 → 5.44 m (+25%) f10–19; seq03/t2 lật yaw 180° f6–9 (`yaw_flip`) |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | seq03/t4 và t6: 84 m/s ở f11→12, x nhảy 23.0 → 31.5 m = nhầm ID |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | seq04/t90: 0 điểm LiDAR trong box f4–11 (8 frame), detection gần nhất 148 px |
| **Tổng** | 01–04 | **8** | **8** | **8** | **0** | **8/8** | 0 cờ sai; sequence 02 không có cờ |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: `sequence_02` sạch trên cả 3 camera — 0 cờ; hiệu xe chạy − xe đỗ lớn nhất +4.5 px < `moving_px 6.0`. Không chỉnh ngưỡng sau khi gặp sequence sạch. seq04/cam01 f17 có xe chạy 9.7 px, xe đỗ 2.9 px, hiệu +6.8 px nhưng chỉ 1 frame < `calib_min_frames 3` nên không báo cờ.

Phân biệt đồng bộ và calibration: xe đỗ trung vị **19.0 px** (6 track, n=60) và xe chạy **20.6 px** (4 track, n=40) trên `sequence_01/cam03` f8–19 → lệch như nhau (+1.6 px) = **calibration (SNS)**. Xe đỗ **1.9 px** (n=50) và xe chạy **12.5 px** (n=35) trên `sequence_03/cam05` f0–9 → xe chạy lệch thêm +10.6 px = **đồng bộ thời gian (SNS/PRC)**. Đối chứng `sequence_02`: xe đỗ 2.2 px, xe chạy 2.8 px, hiệu +0.3 px.

Ghi chú xác nhận: 8 cờ được đối chiếu bằng `calib_log.json`, `labels.json`, point cloud PCD và `detections_2d.json` (chạy script, không dùng lượt mở ảnh). P3 ghi `audit_log.csv` cho các lượt mở CVAT tương ứng; P4 dùng các số trên cho `qc6.csv` và `decision.md`.

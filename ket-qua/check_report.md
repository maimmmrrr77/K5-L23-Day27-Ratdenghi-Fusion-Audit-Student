# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03 f8–19, 1,10° |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05 f0–9, xe chạy − xe đỗ 9,7 px |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | track 5 f0–19, l = 9,50 m |
| size_drift | 01 | 1 | 1 | 0 | 1 | 0/1 | track 3 f10–19, trôi 25%; xem cam01 f15 thấy hộp vẫn vừa xe → báo nhầm |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6 f11–12, 84 m/s |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | track 90 f4–11, < 10 điểm; xem cam01 f6 thấy đường trống → box ma |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | track 2 f6–9, quay đầu |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: sequence_02 không có cờ nào với ngưỡng hiện tại (0/6 luật báo).

Phân biệt đồng bộ và calibration: xe đỗ track 4 lệch 18,9 px, xe chạy track 7 lệch 21,7 px trên cam03 frame 8–19 (sequence_01; độ lệch trung vị mỗi track qua 12 frame).

- Trước frame 8, cả hai track đều khớp: track 4 lệch 1,1 px, track 7 lệch 2,8 px. Từ frame 8, độ lệch nhảy bậc lên khoảng 19–22 px rồi giữ nguyên đến frame 19.
- Track 4 chạy 0,36 m/s, track 7 chạy 13,05 m/s. Tốc độ chênh nhau hơn 36 lần mà độ lệch gần như bằng nhau (chênh 2,8 px, dưới ngưỡng `moving_px` = 6 px). Vậy độ lệch không phụ thuộc vận tốc, đây là **lệch calibration** chứ không phải lệch đồng bộ.
- Tính trên cả camera: trung vị là 19,2 px, đổi ra atan(19,2 / 1000) ≈ 1,10°, vượt tiêu chí lô `calib_deg` = 0,5°. Mã nguyên nhân: `SNS`.

Nhánh C: recall = … / … (mẫu số = số lỗi nhóm đã xác nhận; đây là ước lượng).

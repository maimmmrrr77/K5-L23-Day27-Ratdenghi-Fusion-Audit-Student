# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | | | | | | | |
| moving_only | | | | | | | |
| size_plausible | | | | | | | |
| size_drift | | | | | | | |
| implied_speed | | | | | | | |
| no_support | | | | | | | |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:

Phân biệt đồng bộ và calibration: xe đỗ track 4 lệch 18,9 px, xe chạy track 7 lệch 21,7 px trên cam03 frame 8–19 (sequence_01; độ lệch trung vị mỗi track qua 12 frame).

- Trước frame 8, cả hai track đều khớp: track 4 lệch 1,1 px, track 7 lệch 2,8 px. Từ frame 8, độ lệch nhảy bậc lên khoảng 19–22 px rồi giữ nguyên đến frame 19.
- Track 4 chạy 0,36 m/s, track 7 chạy 13,05 m/s. Tốc độ chênh nhau hơn 36 lần mà độ lệch gần như bằng nhau (chênh 2,8 px, dưới ngưỡng `moving_px` = 6 px). Vậy độ lệch không phụ thuộc vận tốc, đây là **lệch calibration** chứ không phải lệch đồng bộ.
- Tính trên cả camera: trung vị là 19,2 px, đổi ra atan(19,2 / 1000) ≈ 1,10°, vượt tiêu chí lô `calib_deg` = 0,5°. Mã nguyên nhân: `SNS`.

Nhánh C: recall = … / … (mẫu số = số lỗi nhóm đã xác nhận; đây là ước lượng).

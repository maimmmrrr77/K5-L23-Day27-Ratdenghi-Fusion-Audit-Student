# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Nhóm Ratdenghi (01), Level L2, nhánh A (Cơ bản).
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Nhóm khóa bộ ngưỡng tại `lock-d27` (`b95876e`) sau khi phân tích 41 track của sequence 01–04. Nhóm giữ ngưỡng calibration `0,5°`, đặt chênh lệch xe chạy–xe đỗ ở `6,0 px` và đặt tốc độ tối đa ở `35 m/s`. Tốc độ giữa hai frame của các track chuyển động bình thường tối đa `14,07 m/s`, còn hai ca tráo ID ở sequence 03 đạt khoảng `84 m/s`. [Bảng ngưỡng](../../ket-qua/thresholds.yaml)

| Sequence | Cờ đã xem | Đúng | Sai | Kết quả chính |
| --- | ---: | ---: | ---: | --- |
| 01 | 2 | 1 | 1 | Calibration `cam03` f8–19 lệch `1,10°`. Cờ `size_drift` track `3` báo tăng chiều dài `25%`, nhưng ảnh `cam01` f15 cho thấy cuboid vẫn ôm thân xe. |
| 02 | 0 | 0 | 0 | Không có cờ trên 3 camera và 10 track. |
| 03 | 4 | 4 | 0 | Lệch đồng bộ `cam05`, lật yaw track `2` và tráo ID track `4`/`6`. |
| 04 | 2 | 2 | 0 | Cuboid track `5` dài `9,50 m`. Track `90` có `0` điểm LiDAR trong 8 frame liên tiếp. |
| **Tổng** | **8** | **7** | **1** | **Precision `7/8` (`87,5%`) trên tập thực hành.** |

Nhật ký ghi **8/30 lượt mở ảnh**, còn 22 lượt theo sổ. [Nhật ký](../../ket-qua/audit_log.csv) · [Bảng xác nhận cờ](../../ket-qua/check_report.md)

Trên `sequence_01/cam03` f8–19, track xe đỗ `4` lệch `18,9 px` còn track xe chạy `7` lệch `21,7 px`. Cả hai cùng lệch mạnh, phù hợp với lỗi calibration (`SNS`). Trên `sequence_03/cam05` f0–9, độ lệch trung vị theo nhóm là `1,9 px` với xe đỗ và `12,5 px` với xe chạy. Trung vị chênh lệch tính theo từng frame là `+9,7 px`, vượt ngưỡng `6,0 px` và phù hợp với lỗi đồng bộ thời gian (`PRC` hoặc `SNS`). [Phân tích hai trường hợp](../../ket-qua/check_report.md)

## 3. Kết quả sequence kiểm tra (sequence 05)

P2 ghi nhận một lần chạy với bộ ngưỡng đã khóa. Tệp kết quả được commit sau `lock-d27`, có 3 cờ và cả 3 đều được đánh dấu `checked=yes, correct=yes`. [Báo cáo P2](2A202603125_LeTrungSang.md) · [Kết quả hold-out](../../ket-qua/flags_holdout.csv)

| Đơn vị | Cờ và số đo | Kết luận |
| --- | --- | --- |
| `cam01` f12–19 | `calib_step` `0,75°`, vượt `0,5°`. Xe đỗ và xe chạy cùng lệch `11–16 px`. | Lệch calibration (`SNS`). |
| Track `3` và `8` f14–15 | `implied_speed` lần lượt `95 m/s` và `91 m/s`. Tâm hai cuboid đổi vị trí cho nhau ở f15. | Tráo ID (`LBL`). |

## 4. Quyết định bàn giao và điều kiện

| Sequence | Phạm vi Rework | Điều kiện kiểm lại và phạm vi Release |
| --- | --- | --- |
| 01 | `cam03` f8–19 (`SNS`) | Hiệu chuẩn lại đến khi độ lệch trung vị của cả xe đỗ và xe chạy ≤ `0,5°`. Release `cam01`, `cam05` và các track còn lại, gồm track `3`. |
| 02 | Không có | Release toàn sequence với `0` cờ và góc lệch tối đa `0,24°`. |
| 03 | `cam05` f0–9 (`PRC`/`SNS`), track `2` f6–9 và cặp `4`/`6` f11–12 (`LBL`) | Đồng bộ lại timestamp cho đến khi chênh lệch ≤ `6,0 px` và hết cờ `moving_only`. Sửa hướng và ID cho đến khi hết cờ `yaw_flip`, `implied_speed`. Phần cảm biến `cam01` và `cam03` đủ điều kiện Release, việc phát hành dữ liệu gắn với các track lỗi chờ sửa nhãn. |
| 04 | Track `5` f0–19 (`LBL`) và track `90` f4–11 (`LBL`/`MDL`) | Chỉnh cuboid track `5` theo thân xe, xóa hộp ma track `90`, kiểm lại còn `0` cờ `size_plausible` và `no_support`. Phần còn lại đủ điều kiện Release sau khi sửa nhãn. |
| 05 | `cam01` f12–19 (`SNS`) và cặp track `3`/`8` tại f14–15 (`LBL`) | Hiệu chuẩn lại đến ≤ `0,5°`, sửa ID từ f15, kiểm lại `0` cờ `implied_speed` và xác nhận trực quan. Release `cam03`, `cam05` và các track còn lại. |

[Phiếu QC 6](../../ket-qua/qc6.csv) · [Quyết định chi tiết](../../ket-qua/decision.md)

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- [P1 · Tiến](2A202603120_NguyenAnhTien.md) chốt ngưỡng và phân tích độ lệch theo hai nhóm xe.
- [P2 · Sang](2A202603125_LeTrungSang.md) chạy bộ kiểm tra và ghi kết quả hold-out.
- [P3 · Trinh](2A202603164_VuTuyetTrinh.md) xác nhận cờ và ghi nhật ký mở ảnh.
- [P4 · Trân](2A202603077_LuongHoangBaoTran.md) lập phiếu QC và quyết định bàn giao.
- [P5 · Mai](2A202603188_NguyenThiNgocMai.md) phụ trách hồ sơ nhóm, mốc khóa và [5 slide trình bày](../../ket-qua/present.pdf).

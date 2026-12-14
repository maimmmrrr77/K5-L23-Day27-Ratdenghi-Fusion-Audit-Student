# Báo cáo cá nhân · Nguyễn Thị Ngọc Mai

## 1. Thông tin thành viên

- MSSV: `2A202603188`.
- Bí danh và vai trò: P5, Điều phối nhóm Ratdenghi (01), Level L2, nhánh A.

## 2. Phần việc phụ trách

- Phụ trách hồ sơ nhóm và mốc khóa. Commit `b95876e` hoàn thiện [TEAM.md](../../TEAM.md), ghi đủ 5 thành viên và phân vai. Tag `lock-d27` trỏ vào commit này.
- Tổng hợp kết quả kiểm định vào [báo cáo nhóm](group_report.md) và [5 slide trình bày](../../ket-qua/present.pdf). Phần thực hành có `7/8` cờ đúng và nhật ký ghi `8/30` lượt mở ảnh. CSV hold-out ghi `3/3` cờ đúng theo trạng thái xác nhận.
- Ngưỡng dùng khi đối chiếu bàn giao là `0,5°` cho calibration, `6,0 px` cho chênh lệch xe chạy–xe đỗ và `35 m/s` cho tốc độ giữa hai frame. Ví dụ, `sequence_05/cam01` f12–19 đo `0,75°`, đủ căn cứ để đưa riêng đoạn camera này vào Rework. [Ngưỡng khóa](../../ket-qua/thresholds.yaml) · [Quyết định bàn giao](../../ket-qua/decision.md)

## 3. Đối chiếu bằng chứng

- Một kết luận của nhóm thay đổi sau lượt xem của P3. Cờ `size_drift` báo track `3` của `sequence_01` dài thêm `25%`. Tại `cam01` f15, P3 ghi cuboid vẫn vừa thân xe, nên cờ được ghi là sai và track được đưa vào phần Release. [Nhật ký lượt xem](../../ket-qua/audit_log.csv) · [CSV xác nhận](../../ket-qua/flags_01.csv)
- So xe đỗ và xe chạy trên cùng camera, cùng đoạn frame. Trên `sequence_01/cam03` f8–19, track xe đỗ `4` lệch `18,9 px` và track xe chạy `7` lệch `21,7 px`, phù hợp với lệch calibration. Trên `sequence_03/cam05` f0–9, độ lệch trung vị của hai nhóm lần lượt là `1,9 px` và `12,5 px`, phù hợp với lệch đồng bộ. [Bảng đối chiếu](../../ket-qua/check_report.md)

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Nhiều khả năng camera và LiDAR/nhãn bị lệch thời gian. Xe đang chạy đổi vị trí trong khoảng lệch đó nên hình chiếu cuboid bị trượt. Mã `SNS` nếu nguyên nhân ở đồng bộ phần cứng, hoặc `PRC` nếu nằm ở quy trình ghép timestamp.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Sequence 05 cần là tập kiểm tra độc lập. Tag lưu đúng phiên bản mã và ngưỡng đã chốt từ sequence 01–04, để kết quả trên dữ liệu mới có thể đối chiếu với cùng một cấu hình.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Có thể ID bị gán sang xe khác, hoặc tâm cuboid bị đặt sai đột ngột. Chọn camera thấy rõ hai xe và mở đúng frame sau bước nhảy. Nếu cuboid bám thân xe bên cạnh, đối chiếu vị trí track trước bước nhảy để xem có tráo ID. Nếu cuboid rơi vào khoảng trống hoặc lệch khỏi thân xe, kiểm tra lỗi đặt cuboid.

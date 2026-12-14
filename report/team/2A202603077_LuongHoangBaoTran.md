# Báo cáo cá nhân — LuongHoangBaoTran-2A202603077

## 1. Thông tin thành viên

- Họ tên: Lương Hoàng Bảo Trân
- MSSV: 2A202603077
- Email: lhbtran2003@gmail.com
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (`qc6.csv`, `decision.md`, kiểm mỗi nhận định có một con số)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Dùng bộ ngưỡng đã khóa tại tag `lock-d27` (`calib_deg: 0.5`, `calib_min_frames: 3`, `moving_px: 6.0`, `size_cv: 0.05`, `yaw_jump_deg: 90`, `v_max_car_ms: 35`, `no_support_frames: 3`) làm chuẩn kiểm định QC cho cả 15 cặp camera × sequence (`01–05`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): Đối chiếu từ nhật ký CVAT `ket-qua/audit_log.csv` — cờ `no_support` tại `sequence_04` / f6 / track `90` / `cam01` (**đúng**, đường trống không có xe, `< 10` điểm LiDAR f4–11 → box ma `LBL`/`MDL`); và cờ `moving_only` tại `sequence_03` / f5 / track `8` / `cam05` (**đúng**, xe đỗ khớp, xe chạy bị hộp trượt ra sau thân xe → đồng bộ `PRC`/`SNS`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_01` track `3` báo `size_drift` 25% nên dự kiến đưa vào danh sách Rework; sau khi P3 mở `cam01` f15 thấy hộp vẫn ôm vừa xe và `sequence_01/cam01` sạch (chỉ `cam03` f8–19 lệch `1,10°`), đã tách `cam01`/`cam05` thành **Release** và chỉ đánh **Rework** đúng `cam03` từ frame 8–19.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Đối chiếu độ lệch px của xe đỗ và xe chạy trên cùng camera/đoạn frame — `sequence_01/cam03` f8–19 cả hai nhóm cùng lệch (`18,7 px` vs `20,5 px`) và `sequence_05/cam01` f12–19 cùng lệch `11–16 px` (`SNS`); trong khi `sequence_03/cam05` f0–9 chỉ xe chạy lệch (`1,9 px` vs `12,5 px`, hiệu `+10,6 px`, slope `+1,98 px/(m/s)`, `PRC`/`SNS`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/qc6.csv`: hoàn thiện đủ 15 dòng `sequence × camera` cho `sequence_01..05`, khớp với `flags_01..04.csv`, `flags_holdout.csv` và `audit_log.csv`.
  - `ket-qua/decision.md`: ghi quyết định `Release / Rework` ở đơn vị nhỏ nhất (`cam03` f8–19, `cam05` f0–9, `cam01` f12–19, các track `2, 4, 6, 5, 90, 3, 8`) kèm số đo và điều kiện kiểm lại.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi **đồng bộ thời gian** giữa camera và LiDAR/nhãn vì xe đỗ đứng yên không bị trượt theo `v · Δt`, còn xe chạy lệch tỷ lệ theo tốc độ. Mã nguyên nhân: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` làm tập kiểm tra độc lập (hold-out), tránh chỉnh ngưỡng theo kết quả kiểm tra gây overfitting và giúp đánh giá khách quan bộ ngưỡng trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: (1) **tráo/nhầm track ID** sang xe khác ở xa, hoặc (2) **lỗi đặt cuboid 3D sai vị trí đột ngột**. Mở 1 ảnh ngay tại frame xảy ra bước nhảy: nếu cuboid khớp thân một chiếc xe khác trong khi xe cũ đổi ID là tráo ID (`LBL`), nếu cuboid nằm ở khoảng trống không có xe là lỗi đặt box.

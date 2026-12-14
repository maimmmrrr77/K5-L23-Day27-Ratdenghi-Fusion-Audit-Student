# Báo cáo cá nhân — VuTuyetTrinh-2A202603164

## 1. Thông tin thành viên

- Họ tên: Vũ Tuyết Trinh
- MSSV: 2A202603164
- Email: vutuyettrinh2004@gmail.com
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (giữ `audit_log.csv` và quỹ 30 lượt mở ảnh; xác nhận cờ trên CVAT)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Không phụ trách chốt ngưỡng (P1 chốt). Phần của tôi là kiểm chứng `calib_min_frames: 3` bằng số liệu: trên `sequence_01/cam03`, độ lệch trung vị ở f0–7 chỉ từ 1,2 đến 3,0 px, sang f8 nhảy lên 20,3 px rồi giữ ở mức 17,9–20,3 px liên tục 12 frame (f8–19). Lỗi thật kéo dài hơn nhiều so với nhiễu 1–2 frame, nên 3 frame liên tiếp vừa lọc được nhiễu vừa bắt lỗi sớm.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_04` / f6 / track 90 / cam01, cờ `no_support` **đúng**. Hộp nằm trên mặt đường trống, không có xe nào bên trong, khớp với việc track này có dưới 10 điểm LiDAR suốt f4–11. Đây là box ma. Ngoài ra, tôi đã xác nhận đủ 8/8 cờ của sequence 01–04: đúng 7, sai 1, precision 7/8.
- Một lần đổi ý khi thấy số liệu mới: Lúc đầu nhìn ảnh `sequence_01/cam03` thu nhỏ, tôi không thấy hộp lệch nên nghĩ cờ `calib_step` báo nhầm. Sau khi đo từng frame, độ lệch là 19 px trên ảnh rộng 1920 px (khoảng 1% bề ngang), nhỏ đến mức xem cả ảnh thì khó thấy. Khi phóng to và so frame 7 với frame 8 thì thấy rõ cả hộp nhảy sang một bên. Tôi đổi ý và xác nhận cờ đúng. Từ đó tôi rút ra cách làm: đo bằng script trước, rồi mở ảnh đúng chỗ script chỉ ra.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So độ lệch của xe đỗ với xe chạy trên cùng camera, cùng đoạn frame. Trên `sequence_01/cam03` f8–19, track 4 (xe đỗ, 0,36 m/s) lệch 18,9 px, còn track 7 (xe chạy, 13,05 m/s) lệch 21,7 px. Hai xe chênh tốc độ hơn 36 lần mà độ lệch gần như bằng nhau, nên đây là **calibration (`SNS`)**. Trên `sequence_03/cam05` f0–9 thì ngược lại: xe đỗ vẫn khớp, chỉ xe chạy bị hộp trượt ra sau thân xe (chênh 9,7 px), nên đây là **đồng bộ thời gian**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/audit_log.csv`: 8 dòng (reviewer `P3`), mỗi cờ một lượt. Nhóm đã dùng 8/30 lượt; sequence_01 dùng 2, sequence_03 dùng 4, sequence_04 dùng 2.
  - `ket-qua/flags_01..04.csv`: chạy `fusion_checks_l2.py` với ngưỡng của nhóm (8 cờ, sequence_02 không có cờ) và điền cột `checked`/`correct`.
  - `ket-qua/check_report.md`: bảng precision theo luật, dòng sequence sạch, và đoạn phân biệt calibration với đồng bộ có số px.
  - Cờ duy nhất sai là `size_drift` (`sequence_01` track 3): xem ở cam01 f15 thấy hộp vẫn vừa xe.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian giữa ảnh và nhãn/LiDAR. Xe đỗ đứng yên nên lệch thời gian không làm nó dời đi. Xe chạy thì đã đi thêm một đoạn trong khoảng lệch đó, nên hộp trượt khỏi thân xe, và xe càng nhanh càng lệch nhiều. Đây không phải calibration, vì lệch calibration làm xe đỗ lệch y như xe chạy. Mã nguyên nhân là `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là bài kiểm tra mà nhóm chưa được nhìn thấy. Nếu chạy trước rồi mới chỉnh ngưỡng cho khớp kết quả, ngưỡng sẽ chỉ hợp với đúng dữ liệu đó, và con số đo được sẽ đẹp hơn thực tế. Khóa ngưỡng trước giúp biết bộ kiểm tra hoạt động thế nào trên dữ liệu mới thật sự.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) Tráo ID: cùng một `track_id` bị gán sang một xe khác ở xa, nên tính ra tốc độ vô lý. (2) Hộp bị đặt sai chỗ ở một frame, nhảy ra khỏi xe. Để phân biệt, mở một ảnh ngay tại frame xảy ra cú nhảy. Nếu hộp mang ID đó nằm khít trên một chiếc xe khác thì là tráo ID. Nếu hộp rơi vào chỗ trống thì là đặt hộp sai. Ví dụ ở `sequence_03` f12, cam01, tôi thấy ID 4 và ID 6 đổi chỗ cho nhau, tức là tráo ID (`LBL`).

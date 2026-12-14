# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Ratdenghi (01)
- Lớp / Level: L2
- Nhánh thực hiện: A (Cơ bản)
- Repo nhóm: [K5-L23-Day27-Ratdenghi-Fusion-Audit-Student](https://github.com/maimmmrrr77/K5-L23-Day27-Ratdenghi-Fusion-Audit-Student)

## Thành viên

Dùng bí danh `P1` đến `P5` trong cột `reviewer` của `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Anh Tiến | 2A202603120 | tiennguyeniotd22@gmail.com | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Lê Trung Sang | 2A202603125 | trungsangle123@gmail.com | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Vũ Tuyết Trinh | 2A202603164 | vutuyettrinh2004@gmail.com | P3 | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) |
|   4 | Lương Hoàng Bảo Trân | 2A202603077 | Chưa xác nhận | P4 | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |
|   5 | Nguyễn Thị Ngọc Mai | 2A202603188 | Chưa xác nhận | P5 | Điều phối (giữ giờ, 5 slide) |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ: track `4`, tốc độ trung vị `0,36 m/s`.
- Xe chạy: track `7`, tốc độ trung vị `13,05 m/s`.
- Trên `cam03`, báo cáo kiểm định ghi nhận hình chiếu cuboid của hai track khớp với ảnh trước frame 8 (độ lệch lần lượt `1,1 px` và `2,8 px`). Ghi nhận trực quan riêng tại frame 0 giữa ảnh, điểm LiDAR và cuboid chưa được xác nhận trong hồ sơ.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.

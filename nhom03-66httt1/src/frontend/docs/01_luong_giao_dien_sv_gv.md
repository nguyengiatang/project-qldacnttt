# Thiết Kế Luồng & Giao Diện Web – Phân Hệ Sinh Viên & Giảng Viên (WBS 1.2.3)

- **Issue liên kết:** `#10` (`WBS 1.2.3`)
- **Người thực hiện:** Trần Đức Thiện (`@thien2451160828`)
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay

---

## 1. Luồng Giao Diện Phân Hệ Sinh Viên (Student)

```text
[Đăng nhập (JWT)]
       │
       ▼
[Trang chủ / Thời khóa biểu]
       ├──► [Danh sách Lớp học phần] ──► [Chi tiết môn & Lịch sử điểm danh (% chuyên cần)]
       └──► [Gửi đơn xin nghỉ / Phản hồi điểm danh] *(Could-have)*
```

### Danh sách màn hình chính:
1. **Màn hình Đăng nhập (`/login`):** Nhập MSSV/Email & Mật khẩu, nút đăng nhập, thông báo lỗi xác thực.
2. **Màn hình Thời khóa biểu (`/student/schedule`):** Hiển thị lịch học theo tuần, phòng học, ca học và trạng thái buổi học.
3. **Màn hình Lịch sử & Chuyên cần (`/student/attendance`):**
   - Thống kê tổng quan theo từng môn: Số buổi *Có mặt*, *Đi muộn*, *Vắng* và **tỷ lệ % chuyên cần**.
   - Cảnh báo trực quan (màu vàng/đỏ) khi số buổi vắng tiệm cận ngưỡng cấm thi.
4. **Màn hình Đơn xin nghỉ / Phản hồi (`/student/requests` – *Could-have*):** Chọn buổi học, nhập lý do, đính kèm minh chứng và theo dõi trạng thái duyệt.

---

## 2. Luồng Giao Diện Phân Hệ Giảng Viên (Lecturer)

```text
[Đăng nhập (JWT)]
       │
       ▼
[Danh sách Lớp học phần giảng dạy]
       ├──► [Tạo / Mở phiên điểm danh] ──► [Theo dõi điểm danh Real-time] ──► [Đóng phiên]
       ├──► [Điểm danh bù / Ngoại lệ] (Cập nhật thủ công trạng thái SV)
       └──► [Thống kê & Xuất báo cáo] (Xuất Excel / PDF)
```

### Danh sách màn hình chính:
1. **Màn hình Lớp học phần (`/lecturer/classes`):** Danh sách lớp được phân công theo học kỳ, sĩ số và số buổi đã dạy.
2. **Màn hình Quản lý phiên điểm danh (`/lecturer/sessions/:id`):**
   - Form **Mở phiên điểm danh**: Chọn ca học, thiết bị Kiosk phòng học, giờ bắt đầu, mốc phút tính *Đi muộn*, giờ đóng phiên.
   - **Bảng điểm danh Real-time**: Tự động cập nhật danh sách sinh viên vừa quét mặt + vân tay tại Kiosk (Họ tên, MSSV, giờ điểm danh, trạng thái).
   - Nút **Điểm danh bù / Ngoại lệ**: Cho phép chỉnh sửa trạng thái (*Có mặt / Đi muộn / Có phép / Vắng*) kèm ghi chú lý do.
3. **Màn hình Thống kê & Xuất báo cáo (`/lecturer/reports`):** Bảng tổng hợp chuyên cần cả lớp và nút **Xuất Excel / PDF**.

# Thiết Kế Luồng & Giao Diện Web Admin & Trạm Kiosk (WBS 1.2.4)

- **Issue liên kết:** `#11` (`WBS 1.2.4`)
- **Người thực hiện:** Trần Đức Thiện (`@thien2451160828`)
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay

---

## 1. Luồng Giao Diện Phân Hệ Admin / Giáo Vụ

```text
[Đăng nhập (Admin - JWT)]
       │
       ▼
[Dashboard Tổng quan]
       ├──► [Quản lý Người dùng & Phân quyền] (SV, GV, Admin - RBAC)
       ├──► [Quản lý Đào tạo] (Môn học, Lớp học phần, Lịch học, Import Excel)
       ├──► [Đăng ký Sinh trắc học (Enrollment)] (Chụp mặt + Quét vân tay)
       └──► [Quản lý Thiết bị Kiosk] (Khai báo trạm, gán phòng học, trạng thái)
```

### Danh sách màn hình chính:
1. **Dashboard (`/admin/dashboard`):** Thống kê nhanh số lượng SV, GV, lớp học phần, thiết bị Kiosk đang hoạt động.
2. **Quản lý Tài khoản & Phân quyền (`/admin/users`):** CRUD tài khoản, gán vai trò (`Admin`, `Lecturer`, `Student`), khóa/mở khóa tài khoản.
3. **Quản lý Môn học, Lớp HP & Lịch học (`/admin/academics`):** Tạo/sửa môn học, lớp học phần, thời khóa biểu và nút **Import Excel/CSV** danh sách sinh viên.
4. **Màn hình Đăng ký Sinh trắc học – Enrollment (`/admin/enrollment`):**
   - Tìm kiếm sinh viên theo MSSV.
   - Khung Camera chụp nhiều góc độ khuôn mặt (thẳng, trái, phải) $\rightarrow$ trích xuất & lưu vector khuôn mặt.
   - Khung hướng dẫn đặt ngón tay lên cảm biến vân tay (2–3 lần xác nhận) $\rightarrow$ lưu mẫu vân tay gắn với MSSV.
5. **Quản lý Thiết bị Kiosk (`/admin/kiosks`):** Thêm/sửa trạm Kiosk, gán phòng học và kiểm tra trạng thái kết nối.

---

## 2. Luồng Giao Diện Trạm Điểm Danh (Kiosk)

```text
[Màn hình chờ Kiosk (Chọn/Hiển thị ca học đang mở)]
       │
       ▼
[Bước 1: Quét khuôn mặt qua Live Camera] ──(Thất bại)──► [Thông báo thử lại]
       │ (Nhận diện thành công)
       ▼
[Bước 2: Quét vân tay trên cảm biến] ──────(Không khớp)─► [Cảnh báo xác thực thất bại]
       │ (Khớp MSSV)
       ▼
[Hiển thị kết quả tức thì] (Họ tên, MSSV, Ảnh, Giờ, Đúng giờ/Đi muộn + Âm thanh)
```

### Yêu cầu giao diện Kiosk (`/kiosk`):
- **Bố cục 2 cột rõ ràng, dễ nhìn từ khoảng cách 0.5–1m:**
  - **Cột trái:** Khung Live Camera kèm khung căn chỉnh khuôn mặt và trạng thái nhận diện (*Đang tìm khuôn mặt... / Đã nhận diện MSSV*).
  - **Cột phải:** Hướng dẫn bước quét vân tay, thông tin sinh viên vừa điểm danh và **thông báo kết quả tức thì** (nền xanh lá: *Có mặt*, nền vàng: *Đi muộn*, nền đỏ: *Thất bại / Sai người*).
- Tự động reset về trạng thái chờ sau **3–5 giây** để sinh viên tiếp theo điểm danh liên tục.

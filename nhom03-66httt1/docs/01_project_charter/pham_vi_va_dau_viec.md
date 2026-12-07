# PHÂN TÍCH PHẠM VI VÀ LIỆT KÊ ĐẦU VIỆC DỰ ÁN NCKH

**Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay  
**Nhóm thực hiện:** `nhom03-66httt1`  

---

## 1. Phân Tích Phạm Vi Dự Án

### 1.1. Trong phạm vi (In-scope)
- Thu thập, trích xuất đặc trưng và lưu trữ mẫu sinh trắc học (khuôn mặt và vân tay) gắn với thông tin sinh viên.
- Điểm danh tự động tại trạm điểm danh (Kiosk) sử dụng xác thực kép (**khuôn mặt + vân tay**), ghi nhận trạng thái *Có mặt / Đi muộn*.
- Quản lý tài khoản và phân quyền người dùng: **Admin / Giáo vụ**, **Giảng viên**, **Sinh viên**.
- Quản lý danh mục đào tạo: Sinh viên, Giảng viên, Môn học, Lớp học phần, Lịch học, Thiết bị điểm danh.
- Quản lý phiên điểm danh theo ca học (mở/đóng phiên, theo dõi trực tiếp, điểm danh bù/ngoại lệ) và thống kê, xuất báo cáo chuyên cần.

### 1.2. Ngoài phạm vi (Out-of-scope)
- Chưa tích hợp đồng bộ dữ liệu trực tiếp với hệ thống quản lý đào tạo/tín chỉ chính thức của nhà trường (chỉ hỗ trợ nhập/xuất file).
- Không xử lý nhận dạng đám đông cùng lúc qua camera hành lang/CCTV góc rộng (chỉ nhận dạng tuần tự từng sinh viên trước trạm điểm danh).
- Không tự thiết kế mạch phần cứng; sử dụng camera và module cảm biến vân tay thương mại có sẵn.

---

## 2. Danh Sách Các Đầu Việc, Nhiệm Vụ Cụ Thể

### Giai đoạn 1: Khởi tạo & Phân tích nghiệp vụ
1. **T1.1 – Lập Tôn chỉ dự án (Project Charter):** Xác định mục tiêu, phạm vi, các bên liên quan và các mốc chính của dự án.
2. **T1.2 – Thu thập & Đặc tả yêu cầu hệ thống (SRS):** Phân tích yêu cầu chức năng theo từng vai trò (Admin, Giảng viên, Sinh viên, Trạm Kiosk) và các yêu cầu phi chức năng.
3. **T1.3 – Xây dựng cấu trúc phân rã công việc (WBS) & Lập kế hoạch tiến độ:** Phân chia đầu việc, ước lượng thời gian và nguồn lực thực hiện.
4. **T1.4 – Lập sổ đăng ký rủi ro & Ước lượng chi phí:** Nhận diện rủi ro kỹ thuật (ánh sáng, góc mặt, vân tay) và dự trù chi phí thiết bị/hạ tầng.

### Giai đoạn 2: Thiết kế Hệ thống & Cơ sở dữ liệu
5. **T2.1 – Thiết kế kiến trúc tổng thể:** Thiết kế mô hình kết nối giữa Trạm điểm danh (Camera + Cảm biến vân tay), Backend Server và Web quản lý.
6. **T2.2 – Thiết kế Cơ sở dữ liệu (ERD & Script SQL):** Thiết kế các bảng dữ liệu (`Users`, `Students`, `Courses`, `Classes`, `Sessions`, `Attendance`, `Biometrics`).
7. **T2.3 – Thiết kế giao diện (Wireframe / Mockup):** Thiết kế giao diện cho Web quản lý (Admin, Giảng viên, Sinh viên) và màn hình Trạm điểm danh Kiosk.
8. **T2.4 – Đặc tả RESTful API:** Định nghĩa các API phục vụ xác thực, quản lý danh mục, đăng ký sinh trắc học, điểm danh và thống kê.

### Giai đoạn 3: Nghiên cứu & Xây dựng Module AI – Phần cứng
9. **T3.1 – Module phát hiện & trích xuất đặc trưng khuôn mặt:** Nghiên cứu, tích hợp thư viện nhận dạng khuôn mặt để phát hiện mặt và trích xuất vector đặc trưng từ Camera.
10. **T3.2 – Module so khớp khuôn mặt:** Xây dựng thuật toán đối chiếu vector khuôn mặt với CSDL và tinh chỉnh ngưỡng nhận dạng.
11. **T3.3 – Tích hợp cảm biến vân tay:** Kết nối thiết bị quét vân tay (USB/Serial), viết chức năng thu nhận và đối chiếu mẫu vân tay.
12. **T3.4 – Xây dựng luồng Đăng ký dữ liệu sinh trắc (Enrollment):** Quy trình chụp nhiều góc khuôn mặt và lấy mẫu vân tay gắn với mã sinh viên.
13. **T3.5 – Xây dựng luồng Điểm danh xác thực kép:** Kết hợp nhận dạng khuôn mặt + vân tay tại Kiosk để ghi nhận kết quả điểm danh.
14. **T3.6 – Chống giả mạo cơ bản (Liveness Detection):** Kiểm tra nháy mắt/chuyển động để hạn chế gian lận bằng ảnh tĩnh.

### Giai đoạn 4: Phát triển Backend & Frontend
15. **T4.1 – Backend: Xác thực & Phân quyền (JWT / RBAC):** Xây dựng chức năng đăng nhập, cấp token và phân quyền truy cập theo vai trò.
16. **T4.2 – Backend: API Quản lý danh mục đào tạo:** Xây dựng API thêm/sửa/xóa và Import danh sách Sinh viên, Giảng viên, Môn học, Lớp học phần, Lịch học.
17. **T4.3 – Backend: API Phiên điểm danh & Xuất báo cáo:** Xây dựng API mở/đóng ca điểm danh, cập nhật điểm danh bù và xuất báo cáo chuyên cần (Excel/PDF).
18. **T4.4 – Frontend: Phân hệ Quản trị (Admin):** Giao diện quản lý danh mục, quản lý thiết bị và màn hình đăng ký sinh trắc học.
19. **T4.5 – Frontend: Phân hệ Giảng viên:** Giao diện mở/đóng buổi điểm danh, theo dõi danh sách điểm danh trực tiếp, xử lý ngoại lệ và xuất báo cáo.
20. **T4.6 – Frontend: Phân hệ Sinh viên:** Giao diện xem thời khóa biểu, lịch sử điểm danh và tỷ lệ chuyên cần theo từng môn.
21. **T4.7 – Frontend/UI: Giao diện Trạm điểm danh (Kiosk):** Màn hình hiển thị Camera trực tiếp, trạng thái quét vân tay và thông báo kết quả tức thì.
22. **T4.8 – Chức năng đơn xin nghỉ / phản hồi điểm danh (Mở rộng):** Cho phép sinh viên gửi lý do vắng và giảng viên phê duyệt trực tuyến.

### Giai đoạn 5: Kiểm thử & Đánh giá hệ thống
23. **T5.1 – Lập kế hoạch & Kịch bản kiểm thử (Test Plan / Test Case):** Xây dựng kịch bản kiểm thử chức năng và kiểm thử điều kiện thực tế (ánh sáng, góc nghiêng, vân tay).
24. **T5.2 – Kiểm thử tích hợp toàn hệ thống (End-to-End):** Kiểm thử xuyên suốt từ khâu đăng ký mẫu $\rightarrow$ điểm danh Kiosk $\rightarrow$ thống kê báo cáo.
25. **T5.3 – Đánh giá độ chính xác & Hiệu năng AI:** Đo lường tỷ lệ nhận dạng đúng/nhầm và thời gian phản hồi trên tập mẫu thử.
26. **T5.4 – Sửa lỗi & Tối ưu hệ thống:** Khắc phục các lỗi phát sinh trong quá trình kiểm thử.

### Giai đoạn 6: Triển khai & Hoàn thiện báo cáo
27. **T6.1 – Đóng gói môi trường chạy Demo & Tài liệu hướng dẫn:** Hoàn thiện hướng dẫn cài đặt và vận hành hệ thống.
28. **T6.2 – Quay video Demo, viết Báo cáo tổng kết & Slide bảo vệ:** Tổng hợp hồ sơ dự án và chuẩn bị bảo vệ trước hội đồng.

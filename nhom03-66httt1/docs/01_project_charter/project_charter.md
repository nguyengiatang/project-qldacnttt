# TÔN CHỈ DỰ ÁN (PROJECT CHARTER)

## 1. Thông Tin Chung Dự Án

- **Tên dự án / đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Mã nhóm:** `nhom03-66httt1`
- **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 2. Lý Do Hình Thành & Mục Tiêu Dự Án

### 2.1. Bối cảnh và vấn đề
Phương pháp điểm danh truyền thống (gọi tên thủ công hoặc ký giấy) tiêu tốn nhiều thời gian trên lớp, dễ xảy ra sai sót khi tổng hợp dữ liệu và tồn tại tình trạng điểm danh hộ. Việc ứng dụng sinh trắc học đa phương thức (**nhận dạng khuôn mặt kết hợp vân tay**) giúp tự động hóa quy trình, nâng cao độ chính xác và minh bạch dữ liệu chuyên cần.

### 2.2. Mục tiêu chính
- Rút ngắn thời gian điểm danh mỗi buổi học thông qua trạm điểm danh (Kiosk) tự động.
- Hạn chế tối đa gian lận (điểm danh hộ) nhờ cơ chế xác thực kép: **Khuôn mặt + Vân tay**.
- Cung cấp hệ thống quản lý tập trung cho Admin, Giảng viên và Sinh viên theo dõi lịch học, trạng thái chuyên cần theo thời gian thực và xuất báo cáo cuối kỳ.

---

## 3. Phạm Vi Dự Án (Project Scope)

### 3.1. Trong phạm vi (In-scope) – Phân loại theo MoSCoW

| Mức độ | Hạng mục / Chức năng |
| :--- | :--- |
| **Must-have (M)** | - Đăng ký và lưu trữ mẫu sinh trắc học (vector khuôn mặt + mẫu vân tay) gắn với MSSV.<br>- Điểm danh xác thực kép tại trạm Kiosk (Camera + Cảm biến vân tay), phân loại *Có mặt / Đi muộn*.<br>- Quản lý tài khoản và phân quyền (Admin, Giảng viên, Sinh viên).<br>- Quản lý danh mục đào tạo (Sinh viên, Giảng viên, Môn học, Lớp học phần, Lịch học).<br>- Mở/đóng phiên điểm danh, theo dõi trực tiếp (Real-time), điểm danh bù/ngoại lệ và xuất báo cáo chuyên cần (Excel/PDF). |
| **Should-have (S)** | - Chống giả mạo cơ bản (Liveness Detection: kiểm tra nháy mắt/chuyển động).<br>- Đo lường độ chính xác (FAR/FRR) và thời gian phản hồi của mô hình nhận dạng. |
| **Could-have (C)** | - Sinh viên gửi đơn xin nghỉ phép hoặc khiếu nại sai sót điểm danh trực tuyến để Giảng viên duyệt. |

### 3.2. Ngoài phạm vi (Out-of-scope / Won't-have)
- Chưa tích hợp đồng bộ trực tiếp với hệ thống quản lý đào tạo/tín chỉ chính thức của nhà trường (sử dụng cơ chế Import/Export file).
- Không xử lý nhận dạng đám đông cùng lúc qua camera hành lang/CCTV góc rộng (chỉ nhận dạng tuần tự từng sinh viên trước trạm Kiosk).
- Không tự thiết kế mạch phần cứng chuyên dụng; sử dụng thiết bị ngoại vi thương mại (Webcam, module cảm biến vân tay USB/Serial).

---

## 4. Đối Tượng Sử Dụng & Các Bên Liên Quan (Stakeholders)

1. **Quản trị viên / Giáo vụ (Admin):** Quản lý người dùng, phân quyền, danh mục lớp/môn học, quản lý thiết bị và thực hiện đăng ký mẫu sinh trắc học (Enrollment).
2. **Giảng viên (Lecturer):** Mở/đóng phiên điểm danh theo ca học, giám sát bảng điểm danh trực tiếp, xử lý trường hợp ngoại lệ và xuất báo cáo.
3. **Sinh viên (Student):** Thực hiện điểm danh tại lớp, tra cứu thời khóa biểu, lịch sử điểm danh và tỷ lệ chuyên cần.
4. **Trạm điểm danh (Kiosk / Edge Device):** Thiết bị ngoại vi (Camera + Cảm biến vân tay) thu nhận dữ liệu sinh trắc và phản hồi kết quả tức thì.
5. **Giảng viên hướng dẫn (Đỗ Oanh Cường):** Phê duyệt phạm vi, theo dõi tiến độ và đánh giá nghiệm thu đồ án.

---

## 5. Tổ Chức Nhóm Dự Án

| STT | Họ và Tên | Mã Sinh Viên | Vai Trò | Trách Nhiệm Chính |
| :-: | :--- | :-: | :--- | :--- |
| 1 | Nguyễn Gia Tăng | 2451160826 | Nhóm trưởng (PM) | Lập Project Charter, WBS, quản lý tiến độ, điều phối nhóm và tổng hợp báo cáo |
| 2 | Đinh Phúc Đông | 2451160758 | Phân tích nghiệp vụ (BA) | Phân tích yêu cầu, quản lý phạm vi, đặc tả SRS và thiết kế Wireframe/UI |
| 3 | Lê Thành Hiển | 2451160774 | Lập trình viên (Dev 1) | Thiết kế CSDL, phát triển Backend API và module AI nhận dạng khuôn mặt |
| 4 | Trần Đức Thiện | 2451160828 | Lập trình viên (Dev 2) | Phát triển Frontend Web/Kiosk và tích hợp phần cứng cảm biến vân tay |
| 5 | Ngọ Thị Thu Hà | 2451160770 | Kiểm thử & Rủi ro (QA) | Ước lượng chi phí, quản lý rủi ro, lập Test Plan/Test Case và kiểm thử hệ thống |

---

## 6. Các Giai Đoạn & Sản Phẩm Bàn Giao Chính (Milestones & Deliverables)

1. **Giai đoạn 1 – Khởi tạo & Quản lý dự án:** Project Charter, SRS, WBS & Gantt (`docs/02_ke_hoach/wbs_github_project_tasks.csv`), Risk Register.
2. **Giai đoạn 2 – Thiết kế hệ thống:** Kiến trúc tổng thể, ERD & Script SQL, Wireframe UI/UX, đặc tả RESTful API.
3. **Giai đoạn 3 – Core AI & Phần cứng:** Module nhận dạng khuôn mặt, tích hợp cảm biến vân tay, luồng Enrollment & Điểm danh Kiosk.
4. **Giai đoạn 4 – Phát triển Backend & Frontend:** Hệ thống Web quản lý (Admin, Giảng viên, Sinh viên) và giao diện Kiosk.
5. **Giai đoạn 5 – Kiểm thử & Tối ưu:** Test Plan, Test Report, báo cáo độ chính xác AI và sửa lỗi.
6. **Giai đoạn 6 – Triển khai & Tổng kết:** Bản chạy Demo, hướng dẫn cài đặt, video demo, báo cáo tổng kết (`baocao_doan.pdf`) và Slide bảo vệ.

---

## 7. Rủi Ro Chính & Ràng Buộc Ban Đầu

- **Rủi ro kỹ thuật:** Độ chính xác nhận dạng khuôn mặt giảm trong điều kiện thiếu sáng hoặc góc nghiêng; cảm biến vân tay bị ảnh hưởng khi tay ướt/trầy xước $\rightarrow$ *Biện pháp:* Tinh chỉnh ngưỡng nhận dạng, chuẩn hóa quy trình thu mẫu nhiều góc độ và bổ sung cơ chế điểm danh ngoại lệ cho Giảng viên.
- **Rủi ro bảo mật:** Dữ liệu sinh trắc học là dữ liệu nhạy cảm $\rightarrow$ *Biện pháp:* Chỉ lưu vector đặc trưng / mẫu vân tay đã mã hóa, áp dụng JWT và phân quyền chặt chẽ (RBAC).
- **Ràng buộc:** Tuân thủ quy trình GitHub Flow (làm việc trên nhánh `nhom03-66httt1`, nộp bài qua Pull Request về `main`).

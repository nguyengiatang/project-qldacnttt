# 03 – WBS VÀ TỪ ĐIỂN WBS
**Người thực hiện:** Ngọ Thị Thu Hà 
**Nhóm thực hiện:** `nhom03-66httt1`  
**Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)  
**Tên đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay  
**Tài liệu đối chiếu:** `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `pham_vi_va_dau_viec.md`

---

## 1. Nguyên Tắc Phân Rã Và Phạm Vi WBS

### 1.1. Nguyên tắc phân rã
* **Quy tắc 100% (100% Rule):** Tổng các gói công việc cấp cuối (`1.x.y`) tại mỗi nhánh bao trùm 100% phạm vi đã chốt trong `01_tong_quan_va_muc_tieu.md` và `02_tuyen_bo_pham_vi.md`; không tự ý thêm chức năng ngoài baseline và không đưa các hạng mục thuộc **Won't-have** (đồng bộ trực tiếp hệ thống tín chỉ nhà trường, nhận dạng đám đông qua CCTV hành lang, tự thiết kế mạch phần cứng) vào gói thực thi.
* **Phân rã 3 cấp theo giai đoạn & đầu ra sản phẩm:** Cấu trúc phân cấp `1. Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay` $\rightarrow$ `1.x Giai đoạn` $\rightarrow$ `1.x.y Gói công việc` (tương ứng với các đầu việc `T1.1`–`T6.2` trong lộ trình dự án).
* **Định danh gói công việc (`1.x.y`) rõ ràng, không trùng lặp:** Mỗi mã `1.x.y` đại diện cho một gói công việc độc lập có đầu ra kiểm chứng được và được thống nhất với thành viên làm RACI trước khi lập ma trận phân công trách nhiệm.
* **Phân tách rõ phần tùy chọn / mở rộng:** Các hạng mục gắn nhãn **[Tùy chọn]** được chỉ rõ để đối chiếu linh hoạt với mức ưu tiên **Should-have**, **Could-have** hoặc phạm vi triển khai MVP/mở rộng theo `02_tuyen_bo_pham_vi.md`.

### 1.2. Phạm vi WBS
Phạm vi WBS bao gồm toàn bộ các đầu việc thuộc 3 nhánh chính trong `02_tuyen_bo_pham_vi.md` và 6 giai đoạn trong `01_tong_quan_va_muc_tieu.md`:
* **Công nghệ, AI & Phần cứng:** Frontend (Web quản lý cho Admin/Giáo vụ, Giảng viên, Sinh viên & giao diện Kiosk), Backend & RESTful API (kèm WebSocket/SSE cho Real-time), CSDL quan hệ (MySQL / PostgreSQL), AI nhận dạng khuôn mặt (OpenCV + InsightFace/FaceNet/`face_recognition` + Liveness Detection cơ bản), Phần cứng trạm Kiosk (Webcam HD 720p/1080p, cảm biến vân tay AS608/R307 hoặc ZKTeco/DigitalPersona, thiết bị điều khiển Edge qua USB/Serial/LAN/Wi-Fi), Bảo mật (JWT Access/Refresh Token, RBAC, mã hóa vector/mẫu sinh trắc, Bcrypt/Argon2).
* **Hạ tầng & Triển khai:** Kiến trúc Client–Server + Edge (Kiosk), môi trường Local Dev (Python/Node.js, MySQL/PostgreSQL/Docker Compose, kết nối thiết bị USB/COM), triển khai VPS/Cloud, HTTPS (SSL/TLS) cho WebRTC/Camera và cấu hình CORS.
* **Giao diện & Chức năng theo vai trò:**
  * **Sinh viên:** Đăng nhập & tài khoản; Xem lịch học / lớp HP; Xem lịch sử & % chuyên cần; Gửi đơn xin nghỉ / phản hồi *(Could-have - Tùy chọn)*.
  * **Giảng viên:** Mở / đóng phiên điểm danh; Theo dõi điểm danh Real-time *(Should-have - Tùy chọn)*; Điểm danh bù / ngoại lệ; Thống kê & xuất báo cáo (Excel/PDF).
  * **Admin / Giáo vụ:** Quản lý SV, GV & phân quyền; Quản lý môn, lớp HP, lịch học (hỗ trợ Import Excel/CSV); Đăng ký mẫu mặt & vân tay (Enrollment); Quản lý thiết bị Kiosk.
  * **Trạm điểm danh (Kiosk):** Quét khuôn mặt (Camera); Quét vân tay (Cảm biến); Hiển thị kết quả tức thì (Họ tên, MSSV, ảnh/thời gian, trạng thái).

---

## 2. Cây Phân Rã Công Việc (WBS 3 Cấp)

* **1. Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay**
  * **1.1. Khởi tạo dự án và xác lập phạm vi**
    * 1.1.1. Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline (`T1.1`, `T1.2`)
    * 1.1.2. Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro (`T1.1`, `T1.3`, `T1.4`)
    * 1.1.3. Thiết lập môi trường Local Dev (Python/Node.js, MySQL/PostgreSQL, Git) và chuẩn bị thiết bị phần cứng (Webcam, cảm biến vân tay, Edge)
  * **1.2. Thiết kế kiến trúc, cơ sở dữ liệu và giao diện**
    * 1.2.1. Thiết kế kiến trúc Client–Server + Edge (Kiosk) và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc (`T2.1`, `T2.4`)
    * 1.2.2. Thiết kế CSDL quan hệ (MySQL / PostgreSQL) cho danh mục, phiên/nhật ký điểm danh và đặc trưng sinh trắc học (`T2.2`)
    * 1.2.3. Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên (`T2.3`)
    * 1.2.4. Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk (`T2.3`)
  * **1.3. Xây dựng Core AI, phần cứng và triển khai MVP**
    * 1.3.1. Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel (`T4.1`, `T4.2`)
    * 1.3.2. Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment (`T3.1`, `T3.2`, `T3.3`, `T3.4`)
    * 1.3.3. Xây dựng giao diện & chức năng Web cho Sinh viên (lịch học, chuyên cần) và Giảng viên (mở/đóng phiên, điểm danh bù, xuất báo cáo Excel/PDF) (`T4.3`, `T4.4`, `T4.6`)
    * 1.3.4. Xây dựng giao diện Admin/Giáo vụ (tài khoản, lớp HP/lịch học, Enrollment, thiết bị Kiosk) và giao diện Kiosk xác thực kép (`T3.5`, `T4.3`, `T4.5`)
    * 1.3.5. Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường chất lượng AI (FAR/FRR) *[Tùy chọn - Should-have]* (`T3.6`, `T4.7`, `T5.3`)
    * 1.3.6. Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến *[Tùy chọn - Could-have]* (`T4.8`)
  * **1.4. Kiểm thử, triển khai và bàn giao**
    * 1.4.1. Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/nhận diện sinh trắc (ánh sáng, góc nghiêng, tay ướt/khô) và sửa lỗi (`T5.1`, `T5.2`, `T5.4`)
    * 1.4.2. Kiểm thử tích hợp End-to-End và triển khai hệ thống lên môi trường chạy thử/VPS/Cloud (cấu hình HTTPS, CORS, kết nối Kiosk) (`T5.3`, `T6.1`)
    * 1.4.3. Hoàn thiện hướng dẫn cài đặt/chạy Demo, báo cáo tổng kết (`docs/baocao_doan.pdf`), Slide bảo vệ, Video Demo và Pull Request nộp bài (`T6.1`, `T6.2`)

---

## 3. Từ Điển WBS (WBS Dictionary)

| Mã | Tên gói công việc | Mô tả chi tiết | Đầu ra dự kiến (Deliverable) |
| :--- | :--- | :--- | :--- |
| **1.1.1** | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | Xây dựng tôn chỉ dự án, phân tích thực trạng/mục tiêu, xác định phạm vi In-scope/Out-of-scope, phân loại MoSCoW và đặc tả yêu cầu nghiệp vụ ban đầu (`T1.1`, `T1.2`). | `project_charter.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `pham_vi_va_dau_viec.md` |
| **1.1.2** | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | Phân rã WBS 3 cấp và từ điển WBS, lập kế hoạch tiến độ các giai đoạn (`T1.1`–`T6.2`), phân công RACI, ước lượng chi phí và quản lý rủi ro (`T1.1`, `T1.3`, `T1.4`). | `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, tài liệu kế hoạch/chi phí/rủi ro tại `docs/02_ke_hoach/`, `docs/03_giam_sat_rui_ro/` |
| **1.1.3** | Thiết lập môi trường Local Dev và chuẩn bị thiết bị phần cứng | Thiết lập môi trường lập trình cục bộ (Python/Node.js, MySQL/PostgreSQL, Git), kiểm tra kết nối Webcam HD, module cảm biến vân tay (AS608/R307 hoặc ZKTeco/DigitalPersona) và thiết bị Edge. | Môi trường Local Dev hoạt động & danh sách/biên bản kiểm tra kết nối phần cứng cơ bản |
| **1.2.1** | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | Thiết kế luồng giao tiếp giữa trạm Kiosk (Edge) và Server trung tâm, đặc tả các nhóm RESTful API, cơ chế cấp/xác thực JWT, phân quyền RBAC và quy chuẩn mã hóa vector khuôn mặt/mẫu vân tay (`T2.1`, `T2.4`). | Tài liệu kiến trúc hệ thống, đặc tả RESTful API & chuẩn bảo mật/mã hóa |
| **1.2.2** | Thiết kế CSDL quan hệ (MySQL / PostgreSQL) | Thiết kế lược đồ thực thể – quan hệ cho các bảng `Users`, `Students`, `Lecturers`, `Courses`, `Classes`, `Schedules`, `AttendanceSessions`, `AttendanceRecords`, `KioskDevices`, `Biometrics` và viết script SQL (`T2.2`). | Sơ đồ ERD, mô tả cấu trúc bảng & script khởi tạo CSDL tại `src/database/` |
| **1.2.3** | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | Thiết kế wireframe/UI và luồng thao tác cho phân hệ Sinh viên (đăng nhập, xem lịch học/lớp HP, xem lịch sử & % chuyên cần, đơn xin nghỉ/phản hồi) và Giảng viên (mở/đóng phiên, theo dõi điểm danh, điểm danh bù/ngoại lệ, thống kê & xuất báo cáo) (`T2.3`). | Bộ Wireframe/UI & mô tả luồng giao diện Sinh viên – Giảng viên |
| **1.2.4** | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | Thiết kế wireframe/UI và luồng thao tác cho Admin/Giáo vụ (quản lý SV/GV & phân quyền, môn/lớp HP/lịch học/Import Excel, đăng ký mẫu mặt & vân tay, thiết bị Kiosk) và giao diện Kiosk (quét mặt, quét vân tay, hiển thị kết quả tức thì) (`T2.3`). | Bộ Wireframe/UI & mô tả luồng giao diện Admin/Giáo vụ – Kiosk |
| **1.3.1** | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | Cài đặt dịch vụ Backend, middleware xác thực JWT và phân quyền RBAC, kết nối MySQL/PostgreSQL, xây dựng API quản lý tài khoản/môn học/lớp HP/lịch học/Kiosk và Import Excel/CSV (`T4.1`, `T4.2`). | Mã nguồn Backend API quản lý & CSDL tại `src/backend/`, `src/database/` |
| **1.3.2** | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | Xây dựng pipeline phát hiện khuôn mặt, trích xuất vector đặc trưng (OpenCV + InsightFace/FaceNet/`face_recognition`), điều khiển Webcam và cảm biến vân tay (USB/Serial), xây dựng API đăng ký & đối chiếu sinh trắc học (`T3.1`, `T3.2`, `T3.3`, `T3.4`). | Mã nguồn module AI nhận dạng khuôn mặt, điều khiển phần cứng & luồng Enrollment tại `src/backend/` |
| **1.3.3** | Xây dựng giao diện & chức năng Web cho Sinh viên và Giảng viên | Phát triển giao diện Web cho Sinh viên (đăng nhập, lịch học/lớp HP, lịch sử & % chuyên cần) và Giảng viên (mở/đóng phiên điểm danh, điểm danh bù/ngoại lệ, thống kê & xuất báo cáo Excel/PDF) (`T4.3`, `T4.4`, `T4.6`). | Mã nguồn giao diện & chức năng Sinh viên, Giảng viên tại `src/frontend/` |
| **1.3.4** | Xây dựng giao diện Admin/Giáo vụ và giao diện Kiosk xác thực kép | Phát triển giao diện quản trị của Admin/Giáo vụ (tài khoản, danh mục/Import Excel, đăng ký mẫu mặt & vân tay, thiết bị Kiosk) và giao diện Kiosk quét khuôn mặt + vân tay hiển thị kết quả tức thì (`T3.5`, `T4.3`, `T4.5`). | Mã nguồn giao diện Admin/Giáo vụ & Kiosk tại `src/frontend/` |
| **1.3.5** | Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường chất lượng AI *[Tùy chọn - Should-have]* | Bổ sung kiểm tra người thật cơ bản (nháy mắt/chuyển động), cập nhật bảng điểm danh trực tiếp (WebSocket/SSE) cho Giảng viên và đo đạc tỷ lệ FAR/FRR, tốc độ phản hồi (`T3.6`, `T4.7`, `T5.3`). | Mã nguồn Liveness Detection, Real-time trên `src/` & bảng số liệu đo lường AI |
| **1.3.6** | Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến *[Tùy chọn - Could-have]* | Xây dựng luồng cho phép sinh viên gửi đơn xin nghỉ phép hoặc phản hồi khiếu nại điểm danh và hỗ trợ giảng viên/quản trị xem/xử lý (`T4.8`). | Chức năng gửi đơn xin nghỉ / phản hồi trên `src/frontend/` & `src/backend/` |
| **1.4.1** | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/nhận diện sinh trắc và sửa lỗi | Lập kế hoạch và kịch bản kiểm thử (UI, API, điều kiện ánh sáng, góc nghiêng, vân tay ướt/khô), thực thi test và xử lý lỗi phát sinh trên mã nguồn (`T5.1`, `T5.2`, `T5.4`). | Test Plan, Test Case, Test Report & bản cập nhật sửa lỗi trên `src/` |
| **1.4.2** | Kiểm thử tích hợp End-to-End và triển khai hệ thống lên môi trường chạy thử/VPS/Cloud | Kiểm thử luồng khép kín từ nhập liệu $\rightarrow$ Enrollment $\rightarrow$ điểm danh Kiosk $\rightarrow$ báo cáo; cấu hình triển khai môi trường chạy thử/VPS/Cloud (HTTPS, CORS) và kết nối Kiosk (`T5.3`, `T6.1`). | Biên bản kiểm thử E2E & hệ thống chạy trên môi trường triển khai (HTTPS, CORS) |
| **1.4.3** | Hoàn thiện hướng dẫn cài đặt/chạy Demo, báo cáo tổng kết, Slide bảo vệ, Video Demo và Pull Request nộp bài | Cập nhật hướng dẫn cài đặt & chạy Demo trong `danhsachnhom.md`, hoàn thiện `docs/baocao_doan.pdf`, Slide bảo vệ, Video Demo và tạo Pull Request từ nhánh `nhom03-66httt1` về `main` (`T6.1`, `T6.2`). | `danhsachnhom.md` cập nhật, `docs/baocao_doan.pdf`, Slide bảo vệ, Video Demo & PR hoàn chỉnh |

---

## 4. Đối Chiếu Deliverable Và Mã MoSCoW Liên Quan

| Mã WBS | Đầu ra chính (Deliverable) | Nhóm phạm vi liên quan (`02_tuyen_bo_pham_vi.md`) | Mã MoSCoW (`02_tuyen_bo_pham_vi.md`) | Trạng thái bắt buộc / Tùy chọn |
| :---: | :--- | :--- | :---: | :--- |
| **1.1.1** | `project_charter.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `pham_vi_va_dau_viec.md` | Khởi tạo dự án & Quản lý phạm vi (`In-scope` / `Out-of-scope`) | **Must-have (M)** | Bắt buộc |
| **1.1.2** | `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, tài liệu kế hoạch/chi phí/rủi ro | Quản lý phạm vi, tiến độ, nguồn lực & rủi ro | **Must-have (M)** | Bắt buộc |
| **1.1.3** | Môi trường Local Dev & biên bản kết nối phần cứng cơ bản | Nhánh 2 (Local Dev) & Nhánh 1 (Phần cứng: Webcam, Vân tay, Edge) | **Must-have (M)** | Bắt buộc |
| **1.2.1** | Tài liệu kiến trúc Client–Server + Edge, đặc tả RESTful API, JWT/RBAC & mã hóa sinh trắc | Nhánh 1 (API, Bảo mật) & Nhánh 2 (Client–Server + Edge) | **Must-have (M)** | Bắt buộc |
| **1.2.2** | Sơ đồ ERD & script CSDL tại `src/database/` | Nhánh 1 (CSDL: MySQL / PostgreSQL) | **Must-have (M)** | Bắt buộc |
| **1.2.3** | Wireframe/UI & luồng giao diện Sinh viên – Giảng viên | Nhánh 1 (Frontend) & Nhánh 3 (Sinh viên, Giảng viên) | **Must-have (M)** *(kèm phần Should/Could theo đặc tả)* | Bắt buộc |
| **1.2.4** | Wireframe/UI & luồng giao diện Admin/Giáo vụ – Kiosk | Nhánh 1 (Frontend, Phần cứng) & Nhánh 3 (Admin/Giáo vụ, Trạm Kiosk) | **Must-have (M)** *(kèm phần Should-have)* | Bắt buộc |
| **1.3.1** | Backend API, JWT/RBAC, CSDL & chức năng quản lý danh mục / Import Excel | Nhánh 1 (Backend & RESTful API, CSDL, Bảo mật) & Nhánh 3 (Admin/Giáo vụ) | **Must-have (M)** | Bắt buộc |
| **1.3.2** | Module AI nhận dạng khuôn mặt, điều khiển Webcam/Vân tay & luồng Enrollment | Nhánh 1 (AI, Phần cứng, Bảo mật) & Nhánh 3 (Admin/Giáo vụ, Kiosk) | **Must-have (M)** | Bắt buộc |
| **1.3.3** | Giao diện & chức năng Web cho Sinh viên và Giảng viên (phiên, điểm danh bù, báo cáo Excel/PDF) | Nhánh 1 (Frontend) & Nhánh 3 (Sinh viên, Giảng viên) | **Must-have (M)** | Bắt buộc |
| **1.3.4** | Giao diện Admin/Giáo vụ & Kiosk xác thực kép (mặt + vân tay, hiển thị kết quả tức thì) | Nhánh 1 (Frontend, Phần cứng) & Nhánh 3 (Admin/Giáo vụ, Trạm điểm danh) | **Must-have (M)** | Bắt buộc |
| **1.3.5** | Liveness Detection cơ bản, theo dõi điểm danh Real-time & đo lường FAR/FRR | Nhánh 1 (AI, API/WebSocket) & Nhánh 3 (Giảng viên, Kiosk) | **Should-have (S)** | **Tùy chọn** *(Nên có)* |
| **1.3.6** | Chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | Nhánh 3 (Sinh viên, Giảng viên) | **Could-have (C)** | **Tùy chọn** *(Nếu còn thời gian)* |
| **1.4.1** | Test Plan, Test Case, Test Report & sửa lỗi trên `src/` | Toàn bộ phạm vi (Chức năng, API/UI, AI/Phần cứng) | **Must-have (M)** | Bắt buộc |
| **1.4.2** | Biên bản kiểm thử E2E & triển khai môi trường chạy thử/VPS/Cloud (HTTPS, CORS) | Nhánh 2 (Client–Server + Edge, Deploy: VPS/Cloud, HTTPS, CORS) | **Must-have / Should-have** *(theo cấu hình triển khai)* | Bắt buộc *(theo lộ trình GĐ 5–6)* |
| **1.4.3** | `danhsachnhom.md` cập nhật, `docs/baocao_doan.pdf`, Slide bảo vệ, Video Demo & PR | Toàn bộ phạm vi & quy chuẩn nộp bài nhánh `nhom03-66httt1` | **Must-have (M)** | Bắt buộc |
# 2. Tuyên Bố Phạm Vi Dự Án (Scope Statement)

- **Nhóm thực hiện:** `nhom03-66httt1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên sử dụng công nghệ nhận dạng khuôn mặt và vân tay
- **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 1. Tổng Quan & Mục Tiêu Phạm Vi

Dự án xây dựng một hệ thống quản lý điểm danh sinh viên tự động hóa quy trình ghi nhận chuyên cần tại lớp học bằng **công nghệ sinh trắc học đa phương thức** (kết hợp **nhận dạng khuôn mặt** và **cảm biến vân tay**), đồng thời cung cấp nền tảng Web quản lý tập trung cho **Admin/Giáo vụ**, **Giảng viên**, **Sinh viên** và **Trạm điểm danh (Kiosk)**.

### 1.1. Trong phạm vi (In-scope)
- Thu thập, trích xuất đặc trưng và lưu trữ mẫu sinh trắc học (vector khuôn mặt và mẫu vân tay) gắn với hồ sơ sinh viên.
- Điểm danh tự động tại trạm Kiosk đặt tại lớp học thông qua xác thực kép (Khuôn mặt + Vân tay), tự động phân loại trạng thái *Có mặt / Đi muộn / Vắng*.
- Quản lý tài khoản, phân quyền người dùng (RBAC) và danh mục đào tạo (Khoa/Lớp, Môn học, Lớp học phần, Thời khóa biểu, Thiết bị Kiosk).
- Quản lý phiên điểm danh theo ca học, theo dõi trực tiếp (Real-time), xử lý điểm danh bù/ngoại lệ và thống kê, xuất báo cáo chuyên cần.

### 1.2. Ngoài phạm vi (Out-of-scope)
- Không tích hợp đồng bộ trực tiếp với hệ thống quản lý đào tạo/tín chỉ chính thức của nhà trường (dữ liệu sinh viên và lịch học được đưa vào qua chức năng Import Excel/CSV hoặc nhập liệu).
- Không xử lý nhận dạng đám đông cùng lúc qua camera hành lang/CCTV góc rộng; hệ thống nhận dạng tuần tự từng sinh viên tại trạm điểm danh Kiosk.
- Không tự thiết kế, chế tạo bo mạch phần cứng chuyên dụng; sử dụng các thiết bị thương mại có sẵn (Webcam/Camera USB và module cảm biến vân tay USB/Serial).

---

## 2. Chi Tiết Phạm Vi Theo 3 Nhánh Hạng Mục

### Nhánh 1: Công Nghệ, AI & Phần Cứng

#### 1.1. Frontend: Web / App quản lý
- **Phạm vi thực hiện:** Xây dựng giao diện Web quản lý cho 3 nhóm người dùng (Admin/Giáo vụ, Giảng viên, Sinh viên) và giao diện hiển thị tại Trạm điểm danh Kiosk.
- **Công nghệ dự kiến:** React / Next.js hoặc Flutter Web; quản lý trạng thái ứng dụng (State Management) và giao tiếp Backend qua HTTP/RESTful API (Axios/Dio).
- **Đầu việc liên quan:** Thiết kế UI/UX, dựng các màn hình nghiệp vụ, tích hợp hiển thị camera WebRTC/luồng video và cập nhật bảng điểm danh trực tiếp.

#### 1.2. Backend & RESTful API
- **Phạm vi thực hiện:** Xây dựng máy chủ xử lý nghiệp vụ quản lý đào tạo, xác thực người dùng, quản lý phiên điểm danh, xuất báo cáo và kết nối với module AI/sinh trắc học.
- **Công nghệ dự kiến:** Python (FastAPI / Flask) hoặc Node.js kết hợp AI Service (Python); chuẩn giao tiếp RESTful API (kèm WebSocket/SSE cho cập nhật Real-time).
- **Đầu việc liên quan:** Thiết kế và cài đặt các nhóm API (Auth, Danh mục, Enrollment, Điểm danh, Thống kê & Xuất Excel/PDF).

#### 1.3. Cơ sở dữ liệu (CSDL): MySQL / PostgreSQL
- **Phạm vi thực hiện:** Lưu trữ dữ liệu quan hệ phục vụ quản lý đào tạo, lịch sử điểm danh và dữ liệu đặc trưng sinh trắc học.
- **Các thực thể chính:** `Users`, `Students`, `Lecturers`, `Courses`, `Classes`, `Schedules`, `AttendanceSessions`, `AttendanceRecords`, `KioskDevices`, `Biometrics` (vector đặc trưng khuôn mặt + mã mẫu vân tay).
- **Đầu việc liên quan:** Thiết kế ERD, chuẩn hóa bảng dữ liệu, viết script khởi tạo SQL và tối ưu truy vấn lịch sử điểm danh.

#### 1.4. AI: Nhận dạng khuôn mặt
- **Phạm vi thực hiện:** Phát hiện khuôn mặt từ luồng hình ảnh camera, trích xuất vector đặc trưng (Face Embedding) và đối chiếu với dữ liệu đã đăng ký để định danh sinh viên.
- **Công nghệ dự kiến:** OpenCV kết hợp InsightFace / FaceNet / `face_recognition` (dlib).
- **Mở rộng (Should-have):** Kiểm tra người thật cơ bản (Liveness Detection / Anti-spoofing như nhận diện nháy mắt, chuyển động) để hạn chế gian lận bằng ảnh tĩnh.
- **Đầu việc liên quan:** Xây dựng pipeline phát hiện – trích xuất – so khớp khuôn mặt, tinh chỉnh ngưỡng nhận dạng (Threshold) và đánh giá độ chính xác (FAR/FRR).

#### 1.5. Phần cứng & Thiết bị ngoại vi (Webcam, Máy quét vân tay)
- **Phạm vi thực hiện:** Trang bị, kết nối và đồng bộ các thiết bị phần cứng tại trạm điểm danh (Kiosk) để thu nhận đồng thời hình ảnh khuôn mặt và mẫu vân tay của sinh viên.
- **Thành phần phần cứng cụ thể:**
  - **Webcam / Camera USB:** Webcam độ phân giải HD (720p/1080p) trở lên, tốc độ khung hình ổn định (30fps) để thu nhận luồng video trực tiếp phục vụ nhận dạng khuôn mặt.
  - **Thiết bị quét vân tay:** Cảm biến vân tay quang học/điện dung (như module **AS608 / R307** kết nối qua USB-TTL / ESP32 / Arduino, hoặc máy quét vân tay USB thương mại như **ZKTeco / DigitalPersona** kèm SDK).
  - **Thiết bị điều khiển trạm Kiosk (Edge Device):** Máy tính/Laptop hoặc bo mạch nhúng (như Raspberry Pi) đóng vai trò kết nối trực tiếp Webcam và đầu đọc vân tay, hiển thị giao diện điểm danh và gửi dữ liệu về Server qua LAN/Wi-Fi.
- **Đầu việc liên quan:** Cài đặt driver/SDK cho cảm biến vân tay và Webcam, viết module đọc/trích xuất mẫu vân tay (Template), đồng bộ quy trình quét 2 lớp (Khuôn mặt + Vân tay) và xử lý lỗi phần cứng (mất kết nối, đọc vân tay thất bại).

#### 1.6. Bảo mật: JWT & Mã hóa sinh trắc
- **Phạm vi thực hiện:** Đảm bảo an toàn thông tin tài khoản và tính riêng tư của dữ liệu sinh trắc học.
- **Cơ chế áp dụng:**
  - Xác thực bằng **JWT (Access/Refresh Token)** và phân quyền chặt chẽ theo vai trò (**RBAC**).
  - Chỉ lưu trữ vector đặc trưng / template đã mã hóa trong CSDL (hạn chế lưu ảnh khuôn mặt thô tràn lan); mã hóa mật khẩu bằng Bcrypt/Argon2.

---

### Nhánh 2: Hạ Tầng & Triển Khai

#### 2.1. Kiến trúc Client–Server + Edge
- **Phạm vi thực hiện:** Vận hành theo mô hình lai:
  - **Edge / Trạm Kiosk tại phòng học:** Kết nối trực tiếp Camera + Cảm biến vân tay để thu nhận dữ liệu sinh trắc học và gửi yêu cầu xác thực.
  - **Server trung tâm:** Xử lý nghiệp vụ, đối chiếu dữ liệu, lưu trữ CSDL và phục vụ giao diện Web quản lý.

#### 2.2. Môi trường phát triển (Local Dev)
- **Phạm vi thực hiện:** Thiết lập môi trường lập trình và kiểm thử cục bộ đồng bộ giữa các thành viên.
- **Thành phần:** Python/Node.js SDK, CSDL MySQL/PostgreSQL chạy local (hoặc Docker Compose), kết nối trực tiếp thiết bị Camera/Cảm biến vân tay qua cổng USB/COM để thử nghiệm.

#### 2.3. Triển khai (Deploy: VPS/Cloud, HTTPS, CORS)
- **Phạm vi thực hiện:** Đưa hệ thống lên môi trường chạy thử nghiệm/Demo.
- **Yêu cầu kỹ thuật:**
  - Frontend triển khai trên Vercel/Netlify hoặc Nginx; Backend & CSDL triển khai trên VPS/Cloud.
  - Bắt buộc cấu hình **HTTPS (SSL/TLS)** để trình duyệt cấp quyền truy cập Camera (WebRTC) tại trạm Kiosk.
  - Cấu hình **CORS** chuẩn xác giữa Frontend và Backend API.

---

### Nhánh 3: Giao Diện & Chức Năng (Theo Vai Trò)

#### 3.1. Sinh viên (Student)
| Chức năng | Mô tả phạm vi chi tiết |
| :--- | :--- |
| **Đăng nhập & tài khoản** | Đăng nhập bằng tài khoản được cấp, đổi mật khẩu, xem thông tin hồ sơ cá nhân. |
| **Xem lịch học / lớp HP** | Tra cứu danh sách các lớp học phần đang theo học, lịch học và phòng học tương ứng. |
| **Xem lịch sử & % chuyên cần** | Xem chi tiết trạng thái từng buổi học (*Có mặt, Đi muộn, Vắng*), thống kê tỷ lệ % chuyên cần và cảnh báo nếu sắp vượt ngưỡng vắng cho phép. |
| **Gửi đơn xin nghỉ / phản hồi** *(Could-have)* | Gửi yêu cầu xin nghỉ phép trước buổi học hoặc gửi phản hồi khi có sai sót dữ liệu điểm danh. |

#### 3.2. Giảng viên (Lecturer)
| Chức năng | Mô tả phạm vi chi tiết |
| :--- | :--- |
| **Mở / đóng phiên điểm danh** | Tạo và kích hoạt phiên điểm danh cho buổi học, thiết lập khung giờ hợp lệ và mốc thời gian tính đi muộn. |
| **Theo dõi điểm danh Real-time** | Quan sát danh sách sinh viên đã điểm danh cập nhật trực tiếp trong giờ học kèm thời gian và phương thức xác thực. |
| **Điểm danh bù / ngoại lệ** | Cập nhật thủ công trạng thái điểm danh cho trường hợp đặc biệt (lỗi thiết bị, sinh viên bị thương ở tay/mặt, duyệt đơn xin phép). |
| **Thống kê & xuất báo cáo** | Xem báo cáo tổng hợp chuyên cần của cả lớp học phần và xuất file Excel/PDF phục vụ xét điều kiện dự thi. |

#### 3.3. Admin / Giáo vụ
| Chức năng | Mô tả phạm vi chi tiết |
| :--- | :--- |
| **Quản lý SV, GV & phân quyền** | Tạo, sửa, khóa tài khoản Sinh viên và Giảng viên; phân quyền truy cập hệ thống (RBAC). |
| **Quản lý môn, lớp HP, lịch học** | Quản lý danh mục môn học, mở lớp học phần, xếp thời khóa biểu, gán sinh viên vào lớp (hỗ trợ Import Excel). |
| **Đăng ký mẫu mặt & vân tay** | Thực hiện quy trình Enrollment: chụp ảnh khuôn mặt nhiều góc độ, lấy mẫu vân tay và liên kết với MSSV trong CSDL. |
| **Quản lý thiết bị Kiosk** | Khai báo mã thiết bị trạm điểm danh, gán phòng học và theo dõi trạng thái hoạt động/kết nối của trạm. |

#### 3.4. Trạm điểm danh (Kiosk)
| Chức năng | Mô tả phạm vi chi tiết |
| :--- | :--- |
| **Quét khuôn mặt (Camera)** | Hiển thị luồng video trực tiếp, tự động phát hiện khuôn mặt và thực hiện nhận dạng danh tính sinh viên. |
| **Quét vân tay (Cảm biến)** | Hướng dẫn sinh viên đặt ngón tay lên cảm biến để đối chiếu xác thực lớp thứ hai. |
| **Hiển thị kết quả tức thì** | Thông báo ngay trên màn hình (kèm âm thanh): Họ tên, MSSV, ảnh đại diện, thời gian điểm danh và trạng thái (*Đúng giờ / Đi muộn / Thất bại*). |

---

## 3. Phân Loại Ưu Tiên Phạm Vi (MoSCoW)

- **Must-have (Bắt buộc):** Đăng ký sinh trắc học (mặt + vân tay), Điểm danh xác thực kép tại Kiosk, Quản lý tài khoản/danh mục, Mở/đóng phiên điểm danh, Điểm danh bù, Thống kê & xuất báo cáo chuyên cần.
- **Should-have (Nên có):** Chống giả mạo Liveness Detection cơ bản, Theo dõi bảng điểm danh Real-time, Đo lường độ chính xác AI (FAR/FRR).
- **Could-have (Có thể có nếu còn thời gian):** Chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến.
- **Won't-have (Không làm trong kỳ này):** Đồng bộ trực tiếp với hệ thống tín chỉ nhà trường, nhận dạng đám đông qua CCTV hành lang, tự thiết kế mạch phần cứng.

# 03 – CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS) VÀ TỪ ĐIỂN WBS

- **Người thực hiện:** Ngọ Thị Thu Hà (`2451160770` – Thành viên 3/QA)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Nhiệm vụ 01 – Xác định phạm vi dự án từ đề tài NCKH (`01-pham-vi-du-an`)
- **Tài liệu đối chiếu:** `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `pham_vi_va_dau_viec.md`, `danhsachnhom.md`

---

## 1. Nguyên Tắc Phân Rã Và Phạm Vi WBS

### 1.1. Nguyên tắc phân rã
* **Quy tắc 100% (100% Rule):** Tổng hợp toàn bộ các gói công việc cấp cuối (`1.x.y`) bao phủ 100% phạm vi **In-scope** đã chốt trong `01_tong_quan_va_muc_tieu.md` và `02_tuyen_bo_pham_vi.md`. Tuyệt đối không đưa các hạng mục thuộc **Won't-have / Out-of-scope** (đồng bộ trực tiếp hệ thống tín chỉ nhà trường, nhận dạng đám đông qua camera hành lang/CCTV, tự thiết kế chế tạo mạch phần cứng) vào cây WBS.
* **Cấu trúc phân rã 3 cấp chuẩn hóa:**
  * **Cấp 1 (`1`):** Tên dự án tổng thể (*Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay*).
  * **Cấp 2 (`1.x`):** Các giai đoạn thực hiện dự án (tương ứng 6 giai đoạn từ `GĐ 1` đến `GĐ 6` trong `01_tong_quan_va_muc_tieu.md`).
  * **Cấp 3 (`1.x.y`):** Các gói công việc cụ thể (Work Packages), ánh xạ trực tiếp với các đầu việc (`T1.1`–`T6.2`) và 3 nhánh kỹ thuật – chức năng trong `02_tuyen_bo_pham_vi.md`.
* **Định danh duy nhất & có thể kiểm chứng:** Mỗi mã `1.x.y` là một gói công việc độc lập, có sản phẩm bàn giao (Deliverable) cụ thể, làm cơ sở trực tiếp để lập ma trận phân công trách nhiệm RACI tại `04_raci_va_kiem_soat_pham_vi.md`.
* **Phân tách rõ mức độ ưu tiên MoSCoW:** Các gói công việc thuộc nhóm **Should-have** hoặc **Could-have** được gắn nhãn rõ ràng để kiểm soát phạm vi linh hoạt theo tiến độ thực tế.

### 1.2. Phạm vi bao phủ của WBS
Cây WBS bao quát đồng bộ **6 giai đoạn triển khai** (`01_tong_quan_va_muc_tieu.md`) và **3 nhánh hạng mục chi tiết** (`02_tuyen_bo_pham_vi.md`):
* **Nhánh 1 – Công nghệ, AI & Phần cứng:** Frontend Web/Kiosk (React/Next.js hoặc Flutter Web); Backend & RESTful API (FastAPI/Flask/Node.js kèm WebSocket/SSE); CSDL quan hệ (MySQL / PostgreSQL); AI nhận dạng khuôn mặt (OpenCV + InsightFace/FaceNet/`face_recognition` + Liveness Detection cơ bản); Phần cứng Kiosk (Webcam HD 720p/1080p 30fps, cảm biến vân tay AS608/R307 hoặc ZKTeco/DigitalPersona, thiết bị Edge); Bảo mật (JWT Access/Refresh Token, RBAC, Bcrypt/Argon2, mã hóa vector/template sinh trắc).
* **Nhánh 2 – Hạ tầng & Triển khai:** Kiến trúc lai Client–Server + Edge (Kiosk); Môi trường Local Dev (Python/Node.js SDK, MySQL/PostgreSQL/Docker Compose, kết nối USB/COM); Triển khai môi trường chạy thử/Demo (VPS/Cloud, Vercel/Netlify/Nginx, bắt buộc HTTPS SSL/TLS cho WebRTC Camera và cấu hình CORS).
* **Nhánh 3 – Giao diện & Chức năng theo 4 vai trò:**
  * **Sinh viên:** Đăng nhập & hồ sơ; Xem lịch học / lớp HP; Xem lịch sử & % chuyên cần; Gửi đơn xin nghỉ / phản hồi *(Could-have)*.
  * **Giảng viên:** Mở / đóng phiên điểm danh; Theo dõi điểm danh Real-time *(Should-have)*; Điểm danh bù / ngoại lệ; Thống kê & xuất báo cáo Excel/PDF.
  * **Admin / Giáo vụ:** Quản lý SV, GV & phân quyền RBAC; Quản lý môn, lớp HP, lịch học (Import Excel); Đăng ký mẫu mặt & vân tay (Enrollment); Quản lý thiết bị Kiosk.
  * **Trạm điểm danh (Kiosk):** Quét khuôn mặt (Camera); Quét vân tay (Cảm biến); Hiển thị kết quả tức thì (Họ tên, MSSV, ảnh, thời gian, trạng thái).

---

## 2. Cây Phân Rã Công Việc (WBS 3 Cấp)

```text
1. Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
├── 1.1. Giai đoạn 1: Khởi tạo dự án & Tài liệu QLDA
│   ├── 1.1.1. Lập hồ sơ khởi tạo, phân tích bối cảnh, mục tiêu và tuyên bố phạm vi dự án (T1.1, T1.2)
│   ├── 1.1.2. Xây dựng cây WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro (T1.1, T1.3, T1.4)
│   └── 1.1.3. Thiết lập môi trường phát triển Local Dev và chuẩn bị thiết bị phần cứng Kiosk cơ bản
├── 1.2. Giai đoạn 2: Thiết kế Hệ thống, CSDL & Giao diện
│   ├── 1.2.1. Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc (T2.1, T2.4)
│   ├── 1.2.2. Thiết kế lược đồ CSDL quan hệ (ERD) và viết script khởi tạo MySQL / PostgreSQL (T2.2)
│   └── 1.2.3. Thiết kế luồng thao tác và Wireframe/UI cho 4 phân hệ (Admin, Giảng viên, Sinh viên, Kiosk) (T2.3)
├── 1.3. Giai đoạn 3: Phát triển Core AI & Tích hợp Phần cứng sinh trắc
│   ├── 1.3.1. Xây dựng pipeline phát hiện khuôn mặt và trích xuất/so khớp vector đặc trưng AI (T3.1, T3.2)
│   ├── 1.3.2. Tích hợp điều khiển Webcam HD và cảm biến vân tay (USB/Serial) trên thiết bị Edge (T3.3)
│   ├── 1.3.3. Xây dựng luồng đăng ký mẫu sinh trắc (Enrollment) và xác thực kép tại Kiosk (T3.4, T3.5)
│   └── 1.3.4. Tích hợp chống giả mạo Liveness Detection cơ bản (nháy mắt/chuyển động) [Should-have] (T3.6)
├── 1.4. Giai đoạn 4: Phát triển Backend API & Frontend Web/Kiosk
│   ├── 1.4.1. Xây dựng Backend lõi: xác thực JWT, phân quyền RBAC và API quản lý danh mục + Import Excel (T4.1, T4.2)
│   ├── 1.4.2. Xây dựng API quản lý phiên điểm danh, xử lý ngoại lệ, thống kê và xuất báo cáo Excel/PDF (T4.3, T4.4)
│   ├── 1.4.3. Phát triển giao diện Web cho Admin/Giáo vụ, Giảng viên và Sinh viên (T4.5, T4.6)
│   ├── 1.4.4. Phát triển giao diện Trạm điểm danh Kiosk hiển thị kết quả tức thì và theo dõi Real-time [Should-have] (T4.7)
│   └── 1.4.5. Phát triển chức năng Sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến [Could-have] (T4.8)
├── 1.5. Giai đoạn 5: Kiểm thử & Đảm bảo chất lượng (QA)
│   ├── 1.5.1. Lập Test Plan, thiết kế Test Case (UI, API, điều kiện ánh sáng, góc nghiêng, vân tay ướt/khô) (T5.1)
│   ├── 1.5.2. Thực thi kiểm thử chức năng, tích hợp End-to-End và đo lường độ chính xác AI (FAR/FRR) [Should-have] (T5.2, T5.3)
│   └── 1.5.3. Tổng hợp lỗi (Bug Log), khắc phục sự cố và kiểm thử hồi quy hoàn thiện hệ thống (T5.4)
└── 1.6. Giai đoạn 6: Triển khai & Tổng kết bàn giao
    ├── 1.6.1. Triển khai hệ thống lên môi trường chạy thử/VPS/Cloud (cấu hình HTTPS, CORS, kết nối Kiosk) (T6.1)
    └── 1.6.2. Hoàn thiện hướng dẫn cài đặt/Demo, báo cáo tổng kết, Slide bảo vệ, Video Demo và Pull Request nộp bài (T6.1, T6.2)
```

---

## 3. Từ Điển WBS (WBS Dictionary)

| Mã WBS | Tên gói công việc | Mô tả chi tiết phạm vi công việc | Đầu ra dự kiến (Deliverable) |
| :---: | :--- | :--- | :--- |
| **1.1.1** | Lập hồ sơ khởi tạo, phân tích bối cảnh, mục tiêu và tuyên bố phạm vi dự án | Xây dựng tôn chỉ dự án (`project_charter.md`), xác định mục tiêu (`OBJ-01`–`OBJ-05`), phân định In-scope/Out-of-scope, phân loại ưu tiên MoSCoW và danh sách đầu việc (`T1.1`, `T1.2`). | `project_charter.md`, `pham_vi_va_dau_viec.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md` |
| **1.1.2** | Xây dựng cây WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | Phân rã WBS 3 cấp và từ điển WBS, lập ma trận RACI và quy trình kiểm soát thay đổi phạm vi, lập kế hoạch tiến độ (Gantt), dự trù chi phí và quản lý rủi ro (`T1.1`, `T1.3`, `T1.4`). | `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, tài liệu tại `docs/02_ke_hoach/`, `docs/03_giam_sat_rui_ro/` |
| **1.1.3** | Thiết lập môi trường phát triển Local Dev và chuẩn bị thiết bị phần cứng Kiosk cơ bản | Cài đặt đồng bộ SDK (Python/Node.js), MySQL/PostgreSQL (hoặc Docker Compose), Git trên nhánh `nhom03-66httt1`; kiểm tra kết nối Webcam HD và module cảm biến vân tay (AS608/R307 hoặc ZKTeco/DigitalPersona). | Môi trường Local Dev hoạt động đồng bộ & biên bản kiểm tra thiết bị phần cứng |
| **1.2.1** | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | Thiết kế luồng giao tiếp giữa trạm Kiosk (Edge) và Server trung tâm; đặc tả nhóm API (Auth, Danh mục, Enrollment, Điểm danh, Báo cáo); quy định cơ chế JWT (Access/Refresh Token), phân quyền RBAC và mã hóa vector/mẫu sinh trắc (`T2.1`, `T2.4`). | Tài liệu kiến trúc hệ thống, đặc tả RESTful API & quy chuẩn bảo mật trong `docs/` |
| **1.2.2** | Thiết kế lược đồ CSDL quan hệ (ERD) và viết script khởi tạo MySQL / PostgreSQL | Thiết kế ERD và cấu trúc bảng (`Users`, `Students`, `Lecturers`, `Courses`, `Classes`, `Schedules`, `AttendanceSessions`, `AttendanceRecords`, `KioskDevices`, `Biometrics`), thiết lập chỉ mục và viết script SQL (`T2.2`). | Sơ đồ ERD & script khởi tạo CSDL tại `src/database/` |
| **1.2.3** | Thiết kế luồng thao tác và Wireframe/UI cho 4 phân hệ (Admin, Giảng viên, Sinh viên, Kiosk) | Thiết kế sơ đồ luồng người dùng (User Flow) và giao diện mẫu (Wireframe/Mockup) cho Admin/Giáo vụ, Giảng viên, Sinh viên và màn hình Trạm điểm danh Kiosk (`T2.3`). | Bộ Wireframe/UI & đặc tả luồng giao diện trong `docs/` |
| **1.3.1** | Xây dựng pipeline phát hiện khuôn mặt và trích xuất/so khớp vector đặc trưng AI | Cài đặt thuật toán phát hiện khuôn mặt, chuẩn hóa ảnh, trích xuất vector đặc trưng (OpenCV + InsightFace/FaceNet/`face_recognition`) và thiết lập ngưỡng so khớp (Threshold) (`T3.1`, `T3.2`). | Mã nguồn dịch vụ AI nhận dạng khuôn mặt tại `src/backend/` |
| **1.3.2** | Tích hợp điều khiển Webcam HD và cảm biến vân tay (USB/Serial) trên thiết bị Edge | Viết module giao tiếp phần cứng thu nhận luồng video Webcam (720p/1080p) và đọc/trích xuất mẫu vân tay (Template) qua cổng USB/COM, kèm cơ chế xử lý lỗi mất kết nối (`T3.3`). | Mã nguồn driver/module giao tiếp Webcam & cảm biến vân tay tại `src/backend/` |
| **1.3.3** | Xây dựng luồng đăng ký mẫu sinh trắc (Enrollment) và xác thực kép tại Kiosk | Xây dựng API và quy trình thu thập đa góc khuôn mặt + mẫu vân tay gắn với MSSV (mã hóa lưu vào `Biometrics`), và luồng quét xác thực 2 lớp (Mặt + Vân tay) tại Kiosk (`T3.4`, `T3.5`). | API & dịch vụ Enrollment + xác thực kép sinh trắc học tại `src/backend/` |
| **1.3.4** | Tích hợp chống giả mạo Liveness Detection cơ bản *(Should-have)* | Bổ sung kiểm tra người thật cơ bản (nhận diện nháy mắt hoặc chuyển động đầu) nhằm hạn chế gian lận bằng ảnh tĩnh hoặc video phát lại (`T3.6`). | Module kiểm tra Liveness Detection tích hợp tại `src/backend/` |
| **1.4.1** | Xây dựng Backend lõi: xác thực JWT, phân quyền RBAC và API quản lý danh mục + Import Excel | Phát triển server Backend (FastAPI/Flask/Node.js), mã hóa mật khẩu Bcrypt/Argon2, middleware JWT & RBAC; xây dựng CRUD Sinh viên, Giảng viên, Môn học, Lớp học phần, Lịch học, Thiết bị Kiosk và chức năng Import Excel (`T4.1`, `T4.2`). | Mã nguồn Backend lõi & quản lý danh mục tại `src/backend/` |
| **1.4.2** | Xây dựng API quản lý phiên điểm danh, xử lý ngoại lệ, thống kê và xuất báo cáo Excel/PDF | Xây dựng API mở/đóng phiên theo ca học, ghi nhận trạng thái (*Có mặt / Đi muộn / Vắng*), điểm danh bù/ngoại lệ, tính % chuyên cần và xuất tệp báo cáo Excel/PDF (`T4.3`, `T4.4`). | Mã nguồn API điểm danh & xuất báo cáo tại `src/backend/` |
| **1.4.3** | Phát triển giao diện Web cho Admin/Giáo vụ, Giảng viên và Sinh viên | Xây dựng giao diện Web (React/Next.js hoặc Flutter Web) đáp ứng đầy đủ các chức năng quản trị, Enrollment, quản lý phiên điểm danh, điểm danh bù, tra cứu lịch học và chuyên cần (`T4.5`, `T4.6`). | Mã nguồn Web Portal (Admin, Giảng viên, Sinh viên) tại `src/frontend/` |
| **1.4.4** | Phát triển giao diện Trạm điểm danh Kiosk hiển thị kết quả tức thì và theo dõi Real-time *(Should-have)* | Xây dựng giao diện Kiosk hiển thị Live Camera + hướng dẫn đặt vân tay, thông báo kết quả tức thì (Họ tên, MSSV, ảnh, thời gian, trạng thái) và đẩy cập nhật Real-time (WebSocket/SSE) sang bảng theo dõi của Giảng viên (`T4.7`). | Mã nguồn giao diện Kiosk & kênh cập nhật Real-time tại `src/frontend/` và `src/backend/` |
| **1.4.5** | Phát triển chức năng Sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến *(Could-have)* | Xây dựng biểu mẫu cho phép sinh viên gửi đơn xin nghỉ phép trước buổi học hoặc khiếu nại sai sót điểm danh, kèm màn hình duyệt cho Giảng viên (`T4.8`). | Chức năng đơn xin nghỉ / phản hồi tại `src/frontend/` và `src/backend/` |
| **1.5.1** | Lập Test Plan, thiết kế Test Case (UI, API, điều kiện ánh sáng, góc nghiêng, vân tay ướt/khô) | Xây dựng kế hoạch kiểm thử và bộ kịch bản kiểm thử bao phủ chức năng Web, bảo mật API/RBAC và các kịch bản biên phần cứng/AI (ánh sáng yếu, góc nghiêng mặt, tay ướt/trầy xước) (`T5.1`). | Tài liệu Test Plan & Test Case trong `docs/03_giam_sat_rui_ro/` |
| **1.5.2** | Thực thi kiểm thử chức năng, tích hợp End-to-End và đo lường độ chính xác AI (FAR/FRR) *(Should-have)* | Chạy kiểm thử toàn bộ luồng khép kín (Import dữ liệu -> Enrollment -> Điểm danh Kiosk -> Xuất báo cáo) và đo lường chỉ số FAR/FRR, tốc độ phản hồi trên tập mẫu thử (`T5.2`, `T5.3`). | Báo cáo kết quả kiểm thử (Test Report) & bảng số liệu đo lường FAR/FRR |
| **1.5.3** | Tổng hợp lỗi (Bug Log), khắc phục sự cố và kiểm thử hồi quy hoàn thiện hệ thống | Ghi nhận, phân loại mức độ nghiêm trọng của lỗi phát sinh, tiến hành sửa lỗi trên mã nguồn và chạy kiểm thử hồi quy đảm bảo hệ thống ổn định (`T5.4`). | Bug Log đã đóng & mã nguồn hoàn thiện ổn định tại `src/` |
| **1.6.1** | Triển khai hệ thống lên môi trường chạy thử/VPS/Cloud (cấu hình HTTPS, CORS, kết nối Kiosk) | Triển khai Frontend (Vercel/Netlify/Nginx) và Backend + CSDL (VPS/Cloud), cấu hình chứng chỉ **HTTPS (SSL/TLS)** để cấp quyền WebRTC Camera tại Kiosk và thiết lập **CORS** (`T6.1`). | Hệ thống vận hành trực tuyến phục vụ Demo (kèm cấu hình HTTPS/CORS) |
| **1.6.2** | Hoàn thiện hướng dẫn cài đặt/Demo, báo cáo tổng kết, Slide bảo vệ, Video Demo và Pull Request nộp bài | Cập nhật hướng dẫn cài đặt & kịch bản chạy Demo vào `danhsachnhom.md` (Mục 4), hoàn thiện báo cáo `docs/baocao_doan.pdf`, Slide bảo vệ, quay Video Demo và tạo Pull Request từ `nhom03-66httt1` về `main` (`T6.1`, `T6.2`). | `danhsachnhom.md` cập nhật, `docs/baocao_doan.pdf`, Slide, Video Demo & PR hoàn chỉnh |

---

## 4. Bảng Đối Chiếu Truy Xuất Phạm Vi & Độ Ưu Tiên (Traceability Matrix)

| Mã WBS | Giai đoạn / Gói công việc | Nhánh phạm vi (`02_tuyen_bo_pham_vi.md`) | Mục tiêu liên quan (`01_tong_quan_va_muc_tieu.md`) | Mã MoSCoW |
| :---: | :--- | :--- | :---: | :---: |
| **1.1.1 – 1.1.3** | GĐ 1: Khởi tạo, lập kế hoạch & chuẩn bị Local Dev/Phần cứng | Nhánh 1 (Phần cứng), Nhánh 2 (Local Dev) | `OBJ-05` | **Must-have (M)** |
| **1.2.1 – 1.2.3** | GĐ 2: Thiết kế kiến trúc, CSDL (ERD/SQL) & Wireframe/UI | Nhánh 1 (API, CSDL, Bảo mật), Nhánh 2 (Client–Server + Edge), Nhánh 3 (4 vai trò) | `OBJ-01`, `OBJ-04` | **Must-have (M)** |
| **1.3.1 – 1.3.3** | GĐ 3: Core AI khuôn mặt, tích hợp Webcam/Vân tay & Enrollment/Kiosk | Nhánh 1 (AI, Phần cứng, Bảo mật), Nhánh 3 (Admin, Kiosk) | `OBJ-01`, `OBJ-02` | **Must-have (M)** |
| **1.3.4** | GĐ 3: Chống giả mạo Liveness Detection cơ bản | Nhánh 1 (AI: Nhận dạng khuôn mặt) | `OBJ-03` | **Should-have (S)** |
| **1.4.1 – 1.4.3** | GĐ 4: Backend JWT/RBAC, API điểm danh/báo cáo & Web Portal | Nhánh 1 (Frontend, Backend, Bảo mật), Nhánh 3 (Admin, GV, SV) | `OBJ-04` | **Must-have (M)** |
| **1.4.4** | GĐ 4: Giao diện Kiosk tức thì (M) & Theo dõi điểm danh Real-time (S) | Nhánh 1 (Frontend, WebSocket/SSE), Nhánh 3 (Giảng viên, Kiosk) | `OBJ-02`, `OBJ-04` | **Must-have (M)** / **Should-have (S)** |
| **1.4.5** | GĐ 4: Sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | Nhánh 3 (Sinh viên, Giảng viên) | `OBJ-04` | **Could-have (C)** |
| **1.5.1 – 1.5.3** | GĐ 5: Kiểm thử chức năng, E2E, sửa lỗi (M) & đo lường FAR/FRR (S) | Toàn bộ 3 nhánh phạm vi | `OBJ-03`, `OBJ-05` | **Must-have (M)** / **Should-have (S)** |
| **1.6.1 – 1.6.2** | GĐ 6: Triển khai (VPS/Cloud, HTTPS, CORS) & Bàn giao đồ án | Nhánh 2 (Deploy: VPS/Cloud, HTTPS, CORS) & Quy chuẩn bàn giao | `OBJ-05` | **Must-have (M)** |
```[cite: 2, 4, 5]
# 2. Bảng Ước Lượng PERT Theo WBS

- **Người thực hiện:** Đinh Phúc Đông (`2451160758` – Phân tích nghiệp vụ BA & UI/UX)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Nhiệm vụ 03 – Ước lượng nguồn lực (`03-uoc-luong-nguon-luc`)
- **Tài liệu đối chiếu:**
  - [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (RBS, Skill Matrix, Available Hours `480.0`h, Hạ tầng & Phân công)
  - `03_wbs_phan_ra_cong_viec.md` (16 gói WBS cấp 3: `1.1.1` – `1.4.3`)
  - `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI)
  - GitHub Project [`[QLDACNTT] nhom3-66httt1`](https://github.com/users/nguyengiatang/projects/5) & [`Issues #1–#16`](https://github.com/nguyengiatang/project-qldacnttt/issues?q=is%3Aissue)

---

## 1. Phương Pháp Ước Lượng PERT ($O, M, P, E, \sigma$)

### 1.1. Quy trình thực hiện theo WBS Cấp 3
1. **Tiếp nhận & kiểm tra 100% WBS Cấp 3:** Đối chiếu toàn bộ **16 gói công việc cấp 3** (`1.1.1` – `1.4.3`) từ `03_wbs_phan_ra_cong_viec.md`, khớp 1-1 với **16 GitHub Issues (`#1`–`#16`)**, bao gồm đầy đủ các công việc ẩn (họp nhóm định kỳ, thu thập mẫu dữ liệu nội bộ 10–15 sinh viên, tích hợp, kiểm thử, sửa lỗi, viết báo cáo, làm slide và quay Video Demo).
2. **Loại trừ Out-of-Scope:** Không đưa các hạng mục ngoài phạm vi (đồng bộ trực tiếp hệ thống tín chỉ nhà trường, nhận dạng đám đông CCTV hành lang, tự thiết kế mạch phần cứng) vào bảng ước lượng.
3. **Đơn vị đo thống nhất:** Giờ công (`person-hours`), đồng bộ với bảng **Available Hours** trong `01_co_cau_va_nang_luc_nguon_luc.md` (khung 8 tuần, `Focus Factor = 0.75`).

### 1.2. Công thức ước lượng 3 điểm (PERT)
Mỗi gói công việc thỏa mãn $O \le M \le P$:
- **$O$ (Optimistic):** Thời gian lạc quan nhất (môi trường & phần cứng chạy thông suốt, ít lỗi).
- **$M$ (Most Likely):** Thời gian khả dĩ nhất trong điều kiện làm việc thực tế của nhóm (có xét tới mức kỹ năng trong **Skill Matrix** ở File `01`).
- **$P$ (Pessimistic):** Thời gian bi quan khi gặp rủi ro kỹ thuật (lỗi driver cảm biến AS608/R307, tinh chỉnh FAR/FRR, lỗi HTTPS/CORS WebRTC).

Công thức tính **Thời gian kỳ vọng ($E$)** và **Độ lệch chuẩn ($\sigma$)**:

$$E = \frac{O + 4M + P}{6}$$

$$\sigma = \frac{P - O}{6}$$

> [!NOTE]
> Các gói có độ bất định cao ($\sigma \ge 2.00$ giờ công, tức $P - O \ge 12$ giờ) được gắn nhãn **Cảnh báo rủi ro tiến độ** để ưu tiên theo dõi trên GitHub Projects.

---

## 2. Bảng Ước Lượng Nguồn Lực Nhân Sự 100% WBS Cấp 3

### 2.1. Bảng ước lượng PERT chi tiết & Tài nguyên cần thiết cho 16 gói WBS

| Mã WBS | Issue | Tên gói công việc (WBS Cấp 3) | MoSCoW | O (h) | M (h) | P (h) | E (h) | $\sigma$ (h) | Cảnh báo ($\sigma \ge 2$) | Nhân sự (theo File 01) & Tài nguyên cần thiết | Cơ sở ước lượng (Basis of Estimates) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **1.1.1** | `#15` | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | Must | 10 | 14 | 18 | **14.00** | 1.33 | — | **PM (8h), BA (6h)**; Laptop, Git/GitHub, Markdown | 4 tài liệu khởi tạo (~18 trang) + họp chốt baseline; PM & BA mức 4 |
| **1.1.2** | `#16` | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | Must | 12 | 16 | 20 | **16.00** | 1.33 | — | **PM (6h), QA (6h), BA (4h)**; GitHub Projects, Excel/MS Project | WBS 16 gói, RACI 16 gói WBS, Risk Register 12 rủi ro & 3 biên bản họp |
| **1.1.3** | `#12` | Thiết lập môi trường Local Dev và chuẩn bị thiết bị phần cứng | Must | 8 | 12 | 22 | **13.00** | 2.33 | **Cảnh báo** | **Dev 1 (6.5h), Dev 2 (6.5h)**; 5 Laptop, Python 3.10+, MySQL/PostgreSQL, Webcam HD, AS608/R307 | Cài SDK/Docker cho Dev + kiểm tra driver USB-TTL cảm biến vân tay (Dev 2 mức 3) |
| **1.2.1** | `#13` | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | Must | 10 | 15 | 26 | **16.00** | 2.67 | **Cảnh báo** | **Dev 1 (12h), BA (4h)**; Draw.io, Markdown, chuẩn JWT/Bcrypt/Argon2 | Kiến trúc Edge Kiosk + ~20 endpoints RESTful API & chuẩn mã hóa vector |
| **1.2.2** | `#14` | Thiết kế CSDL quan hệ (MySQL / PostgreSQL) | Must | 8 | 12 | 16 | **12.00** | 1.33 | — | **Dev 1 (12h)**; MySQL/PostgreSQL, Draw.io | 10 bảng dữ liệu (`Users`, `Students`, `Biometrics`, `AttendanceRecords`...) + SQL; Dev 1 mức 4 |
| **1.2.3** | `#10` | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | Must | 10 | 14 | 18 | **14.00** | 1.33 | — | **BA (10h), Dev 2 (4h)**; Figma (Free), Draw.io | ~8 màn hình (SV: lịch học, chuyên cần; GV: phiên, điểm danh bù, xuất báo cáo); BA mức 4 |
| **1.2.4** | `#11` | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | Must | 10 | 14 | 24 | **15.00** | 2.33 | **Cảnh báo** | **BA (10h), Dev 2 (5h)**; Figma (Free), Draw.io | ~7 màn hình Admin + luồng Kiosk xác thực kép (mặt + vân tay) |
| **1.3.1** | `#1` | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | Must | 20 | 28 | 42 | **29.00** | 3.67 | **Cảnh báo** | **Dev 1 (29h)**; Python FastAPI/Flask, MySQL/PostgreSQL, JWT/RBAC, file Excel mẫu | ~20 API CRUD + RBAC 3 vai trò + parser Import Excel/CSV; Dev 1 mức 4 |
| **1.3.2** | `#2` | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | Must | 24 | 34 | 56 | **36.00** | 5.33 | **Cảnh báo** | **Dev 1 (20h), Dev 2 (16h)**; OpenCV, InsightFace/FaceNet, Webcam HD, AS608/R307, bộ mẫu 10–15 SV | Pipeline AI + giao tiếp Serial/USB vân tay + Enrollment đa góc (Dev 1 & Dev 2 mức 3) |
| **1.3.3** | `#3` | Xây dựng giao diện & chức năng Web cho Sinh viên và Giảng viên | Must | 20 | 26 | 38 | **27.00** | 3.00 | **Cảnh báo** | **Dev 2 (27h)**; React/Flutter Web, thư viện xuất Excel/PDF | 8 màn hình SV/GV + ghép nối API + xuất báo cáo Excel/PDF; Dev 2 mức 4 |
| **1.3.4** | `#4` | Xây dựng giao diện Admin/Giáo vụ và giao diện Kiosk xác thực kép | Must | 22 | 30 | 44 | **31.00** | 3.67 | **Cảnh báo** | **Dev 2 (20h), Dev 1 (11h)**; WebRTC/Camera, màn hình Kiosk, API Enrollment | Giao diện Admin (CRUD, Enrollment) + màn hình Kiosk quét 2 lớp hiển thị tức thì |
| **1.3.5** | `#5` | *[Tùy chọn]* Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường FAR/FRR | Should | 12 | 18 | 30 | **19.00** | 3.00 | **Cảnh báo** | **Dev 1 (15h), QA (4h)**; OpenCV/MediaPipe, WebSocket/SSE, bộ mẫu thử | Skill Gap (Dev 1 cần nghiên cứu Liveness, QA mức 1 AI cần Dev 1 hướng dẫn đo FAR/FRR) |
| **1.3.6** | `#6` | *[Tùy chọn]* Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | Could | 8 | 12 | 16 | **12.00** | 1.33 | — | **Dev 2 (8h), Dev 1 (4h)**; Backend API, Frontend Form & bảng duyệt GV | 2 API gửi/duyệt đơn + 2 màn hình thao tác cho SV và GV |
| **1.4.1** | `#7` | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/nhận diện sinh trắc và sửa lỗi | Must | 18 | 26 | 40 | **27.00** | 3.67 | **Cảnh báo** | **QA (17h), Dev 1 (5h), Dev 2 (5h)**; Test Plan, bộ mẫu 10–15 SV, Webcam & AS608/R307 | ~40 Test Cases (RBAC, ánh sáng yếu, góc nghiêng, tay ướt/khô) + bug fixing; QA mức 4 |
| **1.4.2** | `#8` | Kiểm thử tích hợp End-to-End và triển khai hệ thống lên môi trường chạy thử/VPS/Cloud | Must | 14 | 20 | 32 | **21.00** | 3.00 | **Cảnh báo** | **Dev 1 (9h), Dev 2 (5h), PM (4h), QA (3h)**; Vercel, VPS/Docker, Let's Encrypt SSL, CORS | Test luồng khép kín + cấu hình HTTPS cho WebRTC Camera & CORS |
| **1.4.3** | `#9` | Hoàn thiện hướng dẫn cài đặt/chạy Demo, báo cáo tổng kết, Slide bảo vệ, Video Demo và PR nộp bài | Must | 18 | 24 | 30 | **24.00** | 2.00 | **Cảnh báo** | **PM (12h), QA (6h), BA (4h), Dev 2 (2h)**; Markdown, Word/LaTeX, PowerPoint, OBS, Git | Cập nhật `danhsachnhom.md`, `baocao_doan.pdf`, Slide, Video Demo & PR về `main` |

### 2.2. Tổng hợp Bottom-Up theo Nhánh WBS Cấp 2 và Toàn dự án

| Nhánh WBS Cấp 2 | Số gói | Tổng $O$ (h) | Tổng $M$ (h) | Tổng $P$ (h) | Tổng $E$ (h) | $\sigma_{nhánh} = \sqrt{\sum \sigma_i^2}$ (h) | Ghi chú phạm vi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1. Khởi tạo dự án và xác lập phạm vi** | 3 | 30 | 42 | 60 | **43.00** | 2.99 | 100% Must-have |
| **1.2. Thiết kế kiến trúc, CSDL và giao diện** | 4 | 38 | 55 | 84 | **57.00** | 4.01 | 100% Must-have |
| **1.3. Xây dựng Core AI, phần cứng và MVP** | 6 | 106 | 148 | 226 | **154.00** | 8.67 | Must-have: `123.00`h; Tùy chọn (`1.3.5`, `1.3.6`): `31.00`h |
| **1.4. Kiểm thử, triển khai và bàn giao** | 3 | 50 | 70 | 102 | **72.00** | 5.14 | 100% Must-have |
| **TỔNG NỖ LỰC KỲ VỌNG (BASELINE `E`)** | **16** | **224** | **315** | **472** | **326.00** | **11.25** | Kiểm chứng: $(224 + 4\times 315 + 472)/6 = \mathbf{326.00}$ h |
| **Quỹ dự phòng rủi ro (15% tổng `E`)** | — | — | — | — | **48.90** | — | Tách riêng cho rủi ro cảm biến, AI & sửa lỗi |
| **TỔNG NỖ LỰC DỰ KIẾN (GỒM DỰ PHÒNG)** | **16** | — | — | — | **374.90** | — | So với quỹ khả dụng nhóm `480.0`h trong File `01` (~78.1%) |

### 2.3. Tổng hợp giờ công `E` sơ bộ theo từng thành viên (Đầu vào cho File `03`)

| Thành viên | Vai trò | Tổng `E` được giao (h) | Available Hours (File `01`) | Hệ số sử dụng sơ bộ (`Utilization %`) | Nhận xét sơ bộ |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Nguyễn Gia Tăng** | PM | 30.00 | 96.0 | **31.3%** | Dư tải (`< 60%`) — có thể hỗ trợ Dev 1 phần Backend danh mục (`1.3.1`) |
| **Đinh Phúc Đông** | BA | 38.00 | 84.0 | **45.2%** | Dư tải (`< 60%`) — có thể hỗ trợ Dev 2 giao diện tĩnh/tài liệu (`1.3.3`) |
| **Lê Thành Hiển** | Dev 1 | 123.50 | 108.0 | **114.4%** | **Quá tải (`> 100%`)** — cần cân bằng tải ở File `03` |
| **Trần Đức Thiện** | Dev 2 | 98.50 | 108.0 | **91.2%** | Cận biên (`86%–100%`) — cần theo dõi sát & hỗ trợ cặp |
| **Ngọ Thị Thu Hà** | QA | 36.00 | 84.0 | **42.9%** | Dư tải (`< 60%`) — có thể tăng hỗ trợ test/tài liệu ở GĐ 1.3–1.4 |
| **Tổng cộng** | | **326.00** | **480.0** | **67.9%** | Quỹ chung dư, chỉ lệch tải cục bộ ở **Dev 1** $\rightarrow$ xử lý tại File `03` |

---

## 3. Ước Lượng Tài Nguyên Phi Nhân Sự (Phần Cứng, Hạ Tầng, Phần Mềm & Dữ Liệu)

Đối chiếu trực tiếp từ Mục 1 (RBS) và Mục 4 của [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md):

| Nhóm RBS (theo File `01`) | Tài nguyên cụ thể | Quy mô / Thông số | Gói WBS sử dụng | Tình trạng trang bị |
| :--- | :--- | :--- | :---: | :--- |
| **2.1. Máy tính phát triển** | 5 Laptop cá nhân của thành viên | CPU Core i5/Ryzen 5+, RAM 8–16 GB, SSD | Toàn bộ (`1.1.1`–`1.4.3`) | Sẵn có (`5/5`) |
| **2.2. Trạm Kiosk (Edge)** | 01 Laptop tận dụng làm trạm điểm danh | Kết nối trực tiếp Webcam + Cảm biến vân tay | `1.1.3`, `1.3.2`, `1.3.4`, `1.4.1`, `1.4.2` | Sẵn có (tận dụng) |
| **2.3. Thiết bị sinh trắc** | Webcam Laptop (720p) + 01 Webcam USB HD dự phòng | 30fps, chuẩn USB | `1.1.3`, `1.3.2`, `1.3.4`, `1.4.1`, `1.4.2` | Sẵn có / Dự phòng |
| **2.3. Thiết bị sinh trắc** | Module cảm biến vân tay **AS608 / R307** (+ mạch USB-TTL) hoặc đầu đọc USB | 1 bộ cảm biến quang học | `1.1.3`, `1.3.2`, `1.3.4`, `1.4.1`, `1.4.2` | **Cần trang bị (`1` bộ)** |
| **2.4. Mạng & Server Demo** | Localhost / LAN + Vercel (Frontend) + VPS Demo (1–2 vCPU, 2–4GB RAM) + Let's Encrypt SSL | 1–2 tháng giai đoạn kiểm thử & bảo vệ | `1.4.2`, `1.4.3` | Cần dự toán VPS (hoặc LAN/Ngrok miễn phí) |
| **3. Phần mềm & Thư viện** | VS Code, Git/GitHub, GitHub Projects, Draw.io, Figma Free, Python 3.10+, OpenCV, InsightFace/FaceNet, MySQL/PostgreSQL, Docker | 5 tài khoản miễn phí / Open-source | Toàn bộ (`1.1.1`–`1.4.3`) | Miễn phí (`100%`) |
| **4.1–4.2. Dữ liệu NCKH** | Bộ mẫu khuôn mặt & vân tay nội bộ + File Excel danh mục SV/lớp HP giả lập | 10–15 tình nguyện viên (~100–150 MB) | `1.3.1`, `1.3.2`, `1.3.5`, `1.4.1`, `1.4.2` | Miễn phí (tự thu thập nội bộ) |

---

## 4. Tổng Hợp Dự Toán Nguồn Lực & Chi Phí

### 4.1. Dự toán chi phí trực tiếp (Phi nhân sự thực chi)

| Hạng mục | Đơn vị | Số lượng | Đơn giá ước tính (VNĐ) | Thành tiền (VNĐ) | Phương án tối ưu / Ghi chú |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Module cảm biến vân tay **AS608 / R307** + mạch USB-TTL | Bộ | 1 | 250.000 | 250.000 | Có thể mượn Lab nếu trường hỗ trợ (`0` đ) |
| Webcam USB HD 720p/1080p *(dự phòng nếu cần góc cố định)* | Chiếc | 1 | 350.000 | 350.000 | Tận dụng Webcam laptop sẵn có thì `0` đ |
| Thuê VPS Demo (1–2 vCPU, 2–4GB RAM) | Tháng | 2 | 150.000 | 300.000 | Phương án miễn phí: Docker Local + LAN / Ngrok |
| In ấn báo cáo, tài liệu khảo sát & dây nối phụ kiện | Gói | 1 | 150.000 | 150.000 | Phục vụ buổi bảo vệ đồ án |
| **Tổng chi phí trực tiếp (Base)** | | | | **1.050.000** | Tối ưu còn **~400.000 đ** nếu dùng cam laptop & LAN |
| **Quỹ dự phòng rủi ro chi phí (15%)** | | | | **157.500** | Phòng hư hỏng cảm biến/linh kiện |
| **Tổng chi phí trực tiếp dự kiến** | | | | **1.207.500** | |

### 4.2. Dự toán chi phí nhân công quy đổi giả định (Thực hành dự toán CNTT)

| Thành viên | Vai trò | Định mức giả định (VNĐ/giờ) | Tổng giờ `E` (h) | Thành tiền quy đổi (VNĐ) |
| :--- | :---: | :---: | :---: | :---: |
| Nguyễn Gia Tăng | PM | 120.000 | 30.00 | 3.600.000 |
| Đinh Phúc Đông | BA | 100.000 | 38.00 | 3.800.000 |
| Lê Thành Hiển | Dev 1 (Backend & AI) | 110.000 | 123.50 | 13.585.000 |
| Trần Đức Thiện | Dev 2 (Frontend & Phần cứng) | 110.000 | 98.50 | 10.835.000 |
| Ngọ Thị Thu Hà | QA & Rủi ro | 95.000 | 36.00 | 3.420.000 |
| **Tổng chi phí nhân công quy đổi (Base `326.00`h)** | | | **326.00** | **35.240.000** |
| **Quỹ dự phòng nhân công (15% = `48.90`h)** | — | — | **48.90** | **5.286.000** |
| **Tổng dự toán quy đổi toàn dự án (Nhân công + Trực tiếp + Dự phòng)** | | | **374.90** | **41.733.500** |

# 5. Dự Toán Chi Phí Và Hạ Tầng

- **Người thực hiện:** Nguyễn Gia Tăng (`2451160826` – Nhóm trưởng / PM)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Nhiệm vụ 03 – Ước lượng nguồn lực (`03-uoc-luong-nguon-luc`)
- **Tài liệu đối chiếu đồng bộ:**
  - [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) *(RBS 4 nhóm, Available Hours `480.0 h`, Hạ tầng & Thiết bị hiện có)*
  - [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) *(PERT 16 gói WBS `326.00 h` + Dự phòng `48.90 h`, Tài nguyên phi nhân sự & Dự toán `41.733.500 VNĐ`)*
  - [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) *(Đánh giá khả thi hạ tầng/ngân sách & phân bổ tải sau cân bằng)*
  - [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) *(Phạm vi In-Scope / Out-of-Scope & Yêu cầu triển khai)*
  - [02_chi_phi_evm_va_rui_ro.md](../05-do-an-cuoi-ky/02_chi_phi_evm_va_rui_ro.md) *(Sổ đăng ký rủi ro kỹ thuật, phần cứng, hạ tầng & chi phí `R-01`–`R-12`)*

---

## 1. Yêu Cầu Hạ Tầng Cần Thiết Để Triển Khai Dự Án

### 1.1. Kiến trúc triển khai hệ thống (Client–Server + Edge Kiosk)

Căn cứ phạm vi kỹ thuật tại [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) và cấu trúc RBS trong [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md), hệ thống vận hành theo **mô hình lai Client–Server kết hợp Trạm Kiosk tại phòng học (Edge Device)**:

```mermaid
flowchart LR
    subgraph Edge["Tram Diem Danh Kiosk (Edge - Laptop + Ngoai vi)"]
        CAM["Webcam HD 720p/1080p (30fps)"]
        FP["Cam bien van tay AS608/R307 (USB-TTL)"]
        UIK["Giao dien Kiosk (WebRTC + Serial/SDK)"]
        CAM --> UIK
        FP --> UIK
    end

    subgraph Server["Ha Tang May Chu & Trien Khai (VPS/Docker hoac LAN)"]
        FE["Frontend Web Portal (Vercel / Nginx)"]
        SSL["Reverse Proxy Nginx + HTTPS SSL + CORS"]
        BE["Backend REST API + JWT/RBAC (FastAPI/Flask)"]
        AI["AI Service (OpenCV + InsightFace/FaceNet)"]
        DB[("CSDL Quan He (MySQL / PostgreSQL)")]
    end

    UIK -- "HTTPS / REST API + WebSocket" --> SSL
    FE -- "HTTPS / REST API" --> SSL
    SSL --> BE
    BE <--> AI
    BE <--> DB
```

### 1.2. Yêu cầu kỹ thuật hạ tầng theo từng phân lớp & môi trường

| Phân lớp / Môi trường | Yêu cầu hạ tầng tối thiểu | Yêu cầu phi chức năng & bảo mật | Gói WBS liên quan |
| :--- | :--- | :--- | :---: |
| **1. Môi trường phát triển (Local Dev)** | 5 Laptop cá nhân (CPU Core i5 / Ryzen 5 trở lên, RAM `8–16 GB`, SSD, **GPU tích hợp / onboard hoặc rời `0–4 GB VRAM`**, Windows 10/11), chạy đồng bộ Python 3.10+, Node.js 18+, Docker Compose, MySQL/PostgreSQL local. | Dễ tái lập môi trường giữa 5 thành viên; hỗ trợ kết nối trực tiếp cổng USB/COM để test Webcam và cảm biến vân tay sớm; inference chạy CPU ổn định. | `1.1.3`, `1.3.1`–`1.3.6` |
| **2. Trạm điểm danh Kiosk (Edge Device)** | 01 máy trạm (tận dụng Laptop thành viên) kết nối trực tiếp **Webcam HD (720p/1080p, 30fps)** và **Module cảm biến vân tay AS608/R307** (qua mạch USB-TTL) hoặc đầu đọc USB. | Quét tuần tự từng sinh viên, thời gian phản hồi mục tiêu `< 3 giây/lượt` (`R-05`), chạy inference CPU ổn định `< 1 giây/lượt`, không cần GPU rời. | `1.1.3`, `1.3.2`, `1.3.4`, `1.4.1` |
| **3. Môi trường triển khai Demo (Server / Cloud)** | 01 VPS cấu hình **1–2 vCPU, 2–4 GB RAM, 20–40 GB SSD** chạy Ubuntu/Docker (Backend API + AI Service + CSDL) kết hợp Hosting Frontend (Vercel/Netlify hoặc Nginx). *Có kịch bản dự phòng chạy Docker Localhost + mạng LAN/Ngrok.* | **Bắt buộc có HTTPS (SSL/TLS)** để trình duyệt cấp quyền mở Camera WebRTC tại Kiosk (`R-06`); cấu hình **CORS** chuẩn xác giữa Frontend và Backend. | `1.4.2`, `1.4.3` |
| **4. Mạng, Bảo mật & Lưu trữ dữ liệu** | Mạng LAN/Wi-Fi nội bộ ổn định tại phòng học khi Demo; dung lượng lưu trữ tối thiểu `1–2 GB` cho CSDL, mã nguồn, log và bộ mẫu sinh trắc thử nghiệm (~100–150 MB). | Mã hóa mật khẩu (`Bcrypt/Argon2`), xác thực `JWT` + phân quyền `RBAC`, chỉ lưu **vector đặc trưng khuôn mặt & template vân tay đã mã hóa** (`R-03`), hạn chế lưu ảnh thô. | `1.2.1`, `1.2.2`, `1.3.1`, `1.4.2` |

### 1.3. Ranh giới phạm vi hạ tầng (Loại trừ Out-of-Scope)

Đối chiếu Mục 1.2 của [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) và tiêu chí `C03`:
- **Không đầu tư** máy chủ GPU chuyên dụng (vì hệ thống sử dụng mô hình AI tiền huấn luyện `InsightFace`/`FaceNet`, không huấn luyện lại từ đầu và nhận dạng tuần tự từng sinh viên tại Kiosk).
- **Không đầu tư** hệ thống camera CCTV hành lang góc rộng hay thiết bị nhận dạng đám đông.
- **Không đầu tư** chi phí chế tạo bo mạch phần cứng chuyên dụng (chỉ sử dụng Webcam và module cảm biến vân tay thương mại có sẵn).
- **Không phát sinh** hạ tầng tích hợp API trực tiếp với hệ thống tín chỉ chính thức của nhà trường (dùng Import/Export file Excel/PDF).

---

## 2. Thống Kê Máy Chủ, Hosting, Tên Miền, Cơ Sở Dữ Liệu, Lưu Trữ Và Phần Cứng

### 2.1. Danh sách hạ tầng Máy chủ, Hosting, Tên miền, CSDL và Lưu trữ

| STT | Hạng mục hạ tầng | Giải pháp / Công nghệ dự kiến | Thông số kỹ thuật / Quy mô | Thời gian sử dụng | Tình trạng & Nguồn cung | Gói WBS |
| :-: | :--- | :--- | :--- | :---: | :--- | :---: |
| 1 | **Máy chủ ứng dụng & AI (VPS Demo)** | VPS Linux (Ubuntu 22.04 LTS + Docker Compose) | `1–2 vCPU`, `2–4 GB RAM`, `20–40 GB SSD`, băng thông không giới hạn / `>= 1 TB/tháng` | 2 tháng *(GĐ 3–4: triển khai thử, E2E & bảo vệ)* | Cần thuê dịch vụ *(có phương án thay thế miễn phí: Docker Localhost + LAN / Ngrok)* | `1.4.2`, `1.4.3` |
| 2 | **Cloud thử nghiệm AI (Benchmark)** | **Google Colab / Kaggle** | GPU **Tesla T4** miễn phí (giới hạn phiên/tuần theo chính sách nền tảng; `~12–16 GB VRAM` khi được cấp) | Theo đợt *(GĐ 3–4: đo FAR/FRR hàng loạt)* | Miễn phí (`Free Tier`, `0 VNĐ`) | `1.3.2`, `1.3.5` |
| 3 | **Hosting Frontend (Web Portal & Kiosk UI)** | Vercel / Netlify *(hoặc Nginx trực tiếp trên VPS)* | Gói Hobby / Free: hỗ trợ CI/CD tự động từ GitHub, CDN, `< 100 GB bandwidth/tháng`, tự động cấp HTTPS | 8 tuần *(toàn dự án)* | Miễn phí (`Free Tier`) | `1.3.3`, `1.3.4`, `1.4.2` |
| 4 | **Tên miền (Domain) & Chứng chỉ SSL/TLS** | Subdomain miễn phí (`*.vercel.app`, DuckDNS / `nip.io`) + **Let's Encrypt SSL** | Chứng chỉ HTTPS TLS 1.2/1.3 tự động gia hạn qua Certbot, phục vụ WebRTC Camera (`R-06`) | 2 tháng *(triển khai & bảo vệ)* | Miễn phí (`0 VNĐ`; *không bắt buộc mua tên miền `.com/.vn` trong phạm vi đồ án*) | `1.4.2` |
| 5 | **Cơ sở dữ liệu quan hệ (DBMS)** | **MySQL 8.0** hoặc **PostgreSQL 15** *(chạy container Docker)* | 10 bảng quan hệ (`Users`, `Students`, `Lecturers`, `Courses`, `Classes`, `Schedules`, `AttendanceSessions`, `AttendanceRecords`, `KioskDevices`, `Biometrics`); quy mô ~500–2.000 bản ghi thử nghiệm | 8 tuần *(Local Dev + VPS)* | Mã nguồn mở, miễn phí (`0 VNĐ`) | `1.2.2`, `1.3.1`, `1.4.2` |
| 6 | **Lưu trữ tệp & Sao lưu dữ liệu (Storage)** | Ổ SSD trên VPS/Local + GitHub Repository + Google Drive nội bộ | - Bộ mẫu khuôn mặt & vân tay nội bộ (10–15 SV): `~100–150 MB`<br>- File Excel mẫu, báo cáo PDF/Excel xuất ra & log đo FAR/FRR: `< 50 MB`<br>- Mã nguồn, tài liệu, Slide, Video Demo: `< 1 GB` | 8 tuần | Tích hợp sẵn trong VPS/Laptop & gói miễn phí (`0 VNĐ`) | `1.3.1`, `1.3.2`, `1.4.1`, `1.4.3` |
| 7 | **Hạ tầng mạng & Tunnel dự phòng** | Mạng LAN/Wi-Fi phòng học + **Ngrok** *(dự phòng HTTPS Local)* | Kết nối ổn định giữa Kiosk và Server; hỗ trợ chuyển nhanh về `http://localhost` khi mất mạng (`R-06`) | 8 tuần | Sẵn có / Miễn phí (`Free Tier`) | `1.1.3`, `1.4.2` |

### 2.2. Danh sách Phần cứng & Thiết bị ngoại vi Kiosk (RBS Nhóm 2 – File `01`)

| STT | Nhóm RBS | Thiết bị phần cứng | Thông số kỹ thuật cụ thể | Số lượng | Tình trạng | Mục đích sử dụng |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | `2.1` | **Laptop phát triển cá nhân** | CPU Core i5 / Ryzen 5 trở lên, RAM `8–16 GB`, ổ cứng SSD, **GPU tích hợp (onboard) hoặc GPU rời cơ bản (`0–4 GB VRAM`)**, Windows 10/11 | 5 máy | Sẵn có (`5/5`) | Lập trình Backend, Frontend, chạy AI nhận dạng khuôn mặt trên CPU (`< 1s/lượt`, không cần GPU rời) và kiểm thử |
| 2 | `2.2` | **Thiết bị Trạm Kiosk (Edge)** | Tận dụng 01 Laptop của thành viên làm máy trạm tại lớp | 1 bộ | Sẵn có *(tận dụng)* | Kết nối đồng thời Webcam + Cảm biến vân tay, chạy giao diện điểm danh Kiosk |
| 3 | `2.3` | **Webcam tích hợp Laptop** | Độ phân giải HD `720p`, tốc độ `30fps` | 5 chiếc | Sẵn có | Phát triển và kiểm thử nhận dạng khuôn mặt giai đoạn đầu; dự phòng cho Kiosk |
| 4 | `2.3` | **Webcam USB HD rời** *(dự phòng góc cố định)* | Độ phân giải HD `720p/1080p`, `30fps`, chuẩn cắm USB Plug & Play | 1 chiếc | Cần dự toán *(tùy chọn)* | Cố định góc chụp ổn định tại trạm Kiosk, cải thiện chất lượng ảnh trong buổi bảo vệ |
| 5 | `2.3` | **Module cảm biến vân tay AS608 / R307 + USB-TTL** | Cảm biến quang học AS608 hoặc R307 kèm mạch chuyển đổi USB-TTL (`CH340`/`CP2102`) và dây nối | 1 bộ | **Cần trang bị** | Đăng ký mẫu (Enrollment) và xác thực vân tay lớp 2 tại trạm Kiosk |

---

## 3. Danh Sách Công Cụ Phát Triển, API Và Dữ Liệu Thử Nghiệm

### 3.1. Công cụ phát triển, quản lý mã nguồn, thiết kế và kiểm thử

Đối chiếu Mục 1 (RBS Nhóm 3) và Mục 4.2 của [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md), toàn bộ bộ công cụ của dự án đều là **phần mềm mã nguồn mở hoặc gói miễn phí**, không phát sinh chi phí bản quyền:

| Nhóm công cụ | Tên công cụ / Thư viện cụ thể | Phiên bản / Gói | Mục đích sử dụng chính trong dự án | Đối tượng dùng chính | Chi phí bản quyền |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **1. Phát triển & Lập trình (IDE / Runtime)** | Visual Studio Code (VS Code), Python, Node.js, Docker & Docker Compose | VS Code Free, Python `3.10+`, Node `18+` | Soạn thảo mã nguồn, chạy môi trường phát triển cục bộ và đóng gói container đồng nhất | Dev 1, Dev 2, PM | `0 VNĐ` (Miễn phí) |
| **2. Backend, Web, CSDL & Bảo mật** | FastAPI / Flask, React / Flutter Web, MySQL 8.0 / PostgreSQL 15, JWT, Bcrypt/Argon2, `openpyxl`/`pandas` | Open-source | Xây dựng ~20 RESTful API, phân quyền RBAC, quản trị 10 bảng CSDL, Import Excel và Export báo cáo Excel/PDF | Dev 1, Dev 2, BA | `0 VNĐ` (Mã nguồn mở) |
| **3. AI Sinh trắc & Phần cứng** | OpenCV, InsightFace / FaceNet / `face_recognition`, MediaPipe, `PyFingerprint` / PySerial | Open-source | Phát hiện khuôn mặt, trích xuất vector (Face Embedding), so khớp ngưỡng, Liveness Detection (nháy mắt) và đọc/ghi mẫu vân tay qua Serial/USB | Dev 1, Dev 2 | `0 VNĐ` (Mã nguồn mở) |
| **4. Quản lý mã nguồn & Quản lý dự án** | Git, GitHub, GitHub Projects (`projects/5`), Excel / MS Project | Free / Education | Quản lý nhánh `nhom03-66httt1`, kiểm soát Pull Request, theo dõi 16 Issues (`#1`–`#16`), bảng Kanban, PERT & biểu đồ tiến độ | Toàn nhóm (`5/5`) | `0 VNĐ` (Miễn phí) |
| **5. Thiết kế hệ thống & Tài liệu** | Draw.io, Figma, Markdown, Microsoft Word / LaTeX, PowerPoint, OBS Studio | Free / Bản quyền SV | Vẽ sơ đồ kiến trúc, ERD, Wireframe (~15 màn hình), viết hồ sơ QLDA/báo cáo tổng kết (`baocao_doan.pdf`), Slide và quay Video Demo | BA, PM, QA, Dev 2 | `0 VNĐ` (Miễn phí) |
| **6. Kiểm thử & Triển khai (QA / DevOps)** | Postman, Swagger UI (OpenAPI), `pytest`, Chrome DevTools, Script Python đo FAR/FRR, Nginx, Certbot (Let's Encrypt), Vercel, Ngrok | Open-source / Free Tier | Kiểm thử ~20 API và ~40 Test Cases chức năng/UI/sinh trắc, kiểm tra WebRTC/HTTPS/CORS, thống kê FAR/FRR và triển khai bản Demo | QA, Dev 1, Dev 2 | `0 VNĐ` (Miễn phí) |

### 3.2. Hạn mức API, Request/Token và Tốc độ gọi (Rate Limits)

| Loại API / Dịch vụ | Hạn mức Request / Token | Tốc độ gọi / Băng thông | Ghi chú kiểm soát & Chi phí |
| :--- | :--- | :--- | :--- |
| **API AI bên ngoài trả phí** *(LLM, Cloud Vision, Rekognition...)* | **Không sử dụng** (`0 request`, `0 token`) | N/A | Toàn bộ inference nhận dạng khuôn mặt chạy cục bộ bằng mô hình tiền huấn luyện (`0 VNĐ`, không phụ thuộc quota ngoài). |
| **RESTful API nội bộ** *(FastAPI / Flask – `~20` endpoints)* | Không giới hạn token (tự vận hành trên Local/VPS) | Mục tiêu: AI inference CPU **`< 1 s/lượt`**, toàn luồng Kiosk **`< 3 s/lượt`** | Áp dụng rate-limit cơ bản phía ứng dụng (khuyến nghị `10–30 req/phút` cho `/auth/login`, `2–5 req/s` cho endpoint quét Kiosk) để chống spam (`R-05`). |
| **Vercel / Netlify Free** *(Hosting Frontend)* | Gói Hobby Free (`0 đ`) | Băng thông **`< 100 GB/tháng`**, CDN tự động | Dư sức đáp ứng lưu lượng demo lớp học (~ vài chục người dùng). |
| **Google Colab / Kaggle** *(Cloud GPU thử nghiệm)* | Miễn phí theo quota tuần/phiên của Google/Kaggle | Tối đa theo thời gian phiên cấp phát (GPU T4) | Chỉ dùng khi cần benchmark mô hình hàng loạt; không dùng làm server chạy production. |
| **Ngrok Free & GitHub REST API** *(Tunnel & QLDA)* | Ngrok: giới hạn băng thông/kết nối gói Free; GitHub: `60 req/h` *(chưa xác thực)* / **`5.000 req/h`** *(có token)* | Đủ cho kiểm thử HTTPS cục bộ và đồng bộ Git/GitHub Projects | Chỉ dùng Ngrok làm tunnel dự phòng khi demo ngoài LAN mà không thuê VPS. |

### 3.3. Dung lượng Dataset, Giấy phép hợp pháp (License) và Quyền riêng tư

| Nguồn dữ liệu / Mô hình | Quy mô & Dung lượng | Giấy phép / Cơ sở pháp lý | Biện pháp bảo vệ dữ liệu & Quyền riêng tư |
| :--- | :---: | :--- | :--- |
| **Bộ mẫu sinh trắc nội bộ** *(Dữ liệu chính)* | `10–15` SV tình nguyện (**`~100–150 MB`**) | Thu thập tự nguyện nội bộ phục vụ học tập/NCKH có **xác nhận đồng thuận (Informed Consent)** từ người tham gia | **Không công khai ảnh thô**; chỉ lưu vector đặc trưng khuôn mặt & template vân tay đã mã hóa; xóa dữ liệu ảnh gốc sau khi hoàn tất nghiệm thu/bảo vệ (theo tinh thần **Nghị định 13/2023/NĐ-CP**). |
| **Dữ liệu danh mục mẫu** *(Excel / CSV giả lập)* | File bảng tính (**`< 50 MB`**) | **100% tự tạo giả lập nội bộ**, không phát sinh vấn đề bản quyền | Không chứa thông tin định danh thật từ hệ thống tín chỉ nhà trường (đúng ranh giới Out-of-Scope). |
| **Dataset công khai dự phòng** *(LFW – Labeled Faces in the Wild subset)* | Trích tập con nhỏ khi cần test bổ sung *(bản đầy đủ `~180 MB`)* | Sử dụng cho **mục đích nghiên cứu học thuật / phi thương mại** theo điều khoản công bố của bộ dữ liệu | Chỉ dùng bổ sung khi thiếu mẫu tình nguyện viên trực tiếp để đánh giá ngưỡng FAR/FRR; không tái phân phối thương mại. |
| **Mô hình AI & Thư viện nền** *(`OpenCV`, `MediaPipe`, `FaceNet`, `InsightFace`)* | Trọng số pre-trained (`~100–350 MB` lưu cục bộ) | `OpenCV` / `MediaPipe`: **Apache 2.0**; mã nguồn `FaceNet`: **MIT**; một số trọng số tiền huấn luyện `InsightFace` (vd: `buffalo_l`): **chỉ phi thương mại (non-commercial research)** | Phù hợp hoàn toàn phạm vi đồ án NCKH học thuật; nếu mở rộng thương mại về sau cần thay thế model/trọng số có license thương mại tương ứng. |

---

## 4. Ước Lượng Chi Phí Hạ Tầng, Phần Mềm, Dịch Vụ Và Tài Nguyên Phi Nhân Sự

> **Quy ước quy đổi tiền tệ nhất quán:** Toàn bộ dự toán trong hồ sơ được trình bày và tổng hợp thống nhất bằng đơn vị **`VNĐ`**. Với dịch vụ quốc tế niêm yết theo USD (ví dụ VPS), áp dụng tỷ giá tham chiếu cố định **`1 USD = 25.400 VNĐ`** tại thời điểm lập dự toán *(làm tròn lên theo bội số `10.000 VNĐ` để tạo biên an toàn nhỏ cho chênh lệch tỷ giá/phí thanh toán quốc tế)*.

### 4.1. Chi phí sử dụng hạ tầng (Server, Hosting, Tên miền, CSDL, Lưu trữ)

| Mã HM | Hạng mục hạ tầng | Đơn vị | Số lượng | Đơn giá ước tính (VNĐ) | Thành tiền (VNĐ) | Cơ sở tính toán (Basis of Estimates) |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **HT-01** | Thuê **VPS Demo** (`1–2 vCPU`, `2–4 GB RAM`, `20–40 GB SSD`) | Tháng | 2 | 150.000 | **300.000** | Tham khảo giá VPS phổ thông cho sinh viên (Vietnix, AZDIGI, Vultr, DigitalOcean): gói `5–6 USD/tháng` quy đổi theo tỷ giá `1 USD = 25.400 VNĐ` $\rightarrow$ `127.000–152.400 VNĐ/tháng` $\rightarrow$ chốt đơn giá dự toán **`150.000 VNĐ/tháng`**. Chỉ thuê **2 tháng cuối** (GĐ 3–4) cho tích hợp, kiểm thử E2E (`1.4.2`) và bảo vệ (`1.4.3`). |
| **HT-02** | Hosting Frontend Web & Kiosk (Vercel / Netlify) | Tháng | 2 | 0 | **0** | Sử dụng gói `Hobby / Free Tier`, đủ cho quy mô lớp học thử nghiệm (`< 100 GB bandwidth/tháng`). |
| **HT-03** | Tên miền (Subdomain) & Chứng chỉ SSL/TLS (Let's Encrypt) | Gói | 1 | 0 | **0** | Dùng subdomain miễn phí (`*.vercel.app` / DuckDNS) + chứng chỉ Let's Encrypt miễn phí để kích hoạt HTTPS cho WebRTC Camera. *(Nếu nhóm muốn mua tên miền riêng `.com/.vn` thì phát sinh thêm ~250.000–350.000 VNĐ/năm — không bắt buộc trong đồ án).* |
| **HT-04** | Hệ quản trị CSDL (MySQL 8.0 / PostgreSQL 15) & Lưu trữ | Gói | 1 | 0 | **0** | Cài đặt bằng Docker container trực tiếp trên VPS (`HT-01`) và máy Local; dung lượng dữ liệu thử nghiệm chỉ `~100–150 MB`, không cần thuê Managed Database Cloud riêng. |
| **HT-05** | Mạng LAN/Wi-Fi & Ngrok Tunnel dự phòng | Gói | 1 | 0 | **0** | Tận dụng mạng Internet/Wi-Fi sẵn có của thành viên & phòng học; Ngrok Free Tier dùng làm kênh HTTPS dự phòng khi chạy Local. |
| | **Cộng chi phí hạ tầng (Nhóm A)** | | | | **300.000** | *Giảm về `0 VNĐ` nếu triển khai hoàn toàn bằng Docker Localhost + LAN/Ngrok.* |

### 4.2. Chi phí phần mềm, dịch vụ, thiết bị phần cứng & tài nguyên phi nhân sự khác

| Mã HM | Nhóm tài nguyên phi nhân sự | Đơn vị | Số lượng | Đơn giá ước tính (VNĐ) | Thành tiền (VNĐ) | Cơ sở tính toán (Basis of Estimates) |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **PC-01** | Module cảm biến vân tay **AS608 / R307** + mạch chuyển đổi **USB-TTL** | Bộ | 1 | 250.000 | **250.000** | Tham khảo giá bán lẻ linh kiện điện tử phổ biến tại VN (Shopee/Nshop/Hshop): module AS608/R307 `~180.000–220.000 VNĐ` + mạch USB-TTL `CH340/CP2102` `~30.000–40.000 VNĐ` $\rightarrow$ làm tròn **`250.000 VNĐ`**. |
| **PC-02** | **Webcam USB HD 720p/1080p** *(dự phòng góc cố định tại Kiosk)* | Chiếc | 1 | 350.000 | **350.000** | Tham khảo dòng Webcam USB phổ thông có chân kẹp/đế đặt bàn (Logitech C270 / Rapoo C200 tương đương `300.000–400.000 VNĐ`), lấy mức trung bình **`350.000 VNĐ`**. |
| **PC-03** | 5 Laptop cá nhân & Trạm Kiosk tận dụng | Bộ | 5 | 0 | **0** | Tài sản cá nhân sẵn có (`5/5` thành viên, File `01` Mục `4.1`), không phát sinh chi phí mua mới. |
| **PM-01** | Phần mềm phát triển, thư viện AI, quản lý dự án & kiểm thử *(Mục 3)* | Bộ | 1 | 0 | **0** | 100% mã nguồn mở / Free Tier / bản quyền giáo dục (VS Code, Python, OpenCV, InsightFace, GitHub, Figma Free, Postman, Docker...). Không dùng API trả phí (không có phí LLM/Cloud Vision). |
| **DL-01** | Dữ liệu sinh trắc thử nghiệm (10–15 SV tình nguyện) & Excel danh mục | Bộ | 1 | 0 | **0** | Tự thu thập nội bộ từ thành viên nhóm và bạn cùng lớp (~100–150 MB); file Excel danh mục tự tạo giả lập. |
| **VH-01** | **In ấn báo cáo, tài liệu khảo sát & dây nối phụ kiện** | Gói | 1 | 150.000 | **150.000** | Dự tính in 2–3 cuốn báo cáo đồ án + đóng gáy (~`100.000 VNĐ`) và dây nối Jumper, cáp USB nối dài, hộp bảo vệ cảm biến (~`50.000 VNĐ`). |
| | **Cộng chi phí phần cứng, phần mềm & phi nhân sự khác (Nhóm B+C+D)** | | | | **750.000** | *Tổng trực tiếp phi nhân sự = `300.000 + 750.000 = 1.050.000 VNĐ` (khớp 100% File `02`).* |

---

## 5. Dự Toán Chi Phí Nhân Lực Quy Đổi (Thực Hành Dự Toán CNTT)

### 5.1. Cơ sở tính toán chi phí nhân lực

Để phục vụ mục tiêu thực hành lập dự toán chi phí phần mềm CNTT chuẩn mực (đồng bộ trực tiếp với Mục 3 của [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) và Mục 2 & 4.2 của [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md)):
- **Khối lượng giờ công chuẩn (`Baseline E`):** Tính theo phương pháp PERT 3 điểm trên **16 gói WBS Cấp 3 (`1.1.1`–`1.4.3`)**:
  $$E = \frac{O + 4M + P}{6} \implies \sum E = \frac{224 + 4 \times 315 + 472}{6} = \mathbf{326.00\text{ giờ công}} \quad (\sigma_{\text{tổng}} = 11.25\text{ h})$$
- **Quỹ giờ khả dụng thực tế (Capacity):** `480.0 giờ công` trong 8 tuần với hệ số hiệu suất `Focus Factor = 0.75` (đã trừ `20 h/tuần` lịch học, lịch thi và việc riêng của mỗi sinh viên).
- **Định mức đơn giá nhân công giả định (VNĐ/giờ):** Áp dụng khung quy đổi cho nhóm sinh viên/Junior trong dự án CNTT học thuật (PM: `120.000 đ/h`, Dev 1 & Dev 2: `110.000 đ/h`, BA: `100.000 đ/h`, QA: `95.000 đ/h`). *Lưu ý: Đây là chi phí quy đổi để đánh giá giá trị sức lao động của dự án, không phải tiền mặt nhóm sinh viên phải chi trả.*

### 5.2. Bảng dự toán chi phí nhân công quy đổi theo thành viên (Baseline File `02`)

| STT | Thành viên | Vai trò | Available Hours (File `01`) | Tổng giờ `E` (File `02`) | Định mức giả định (VNĐ/giờ) | Thành tiền quy đổi (VNĐ) | Tỷ trọng (%) |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Nguyễn Gia Tăng | PM | 96.0 h | 30.00 h | 120.000 | **3.600.000** | 10.22% |
| 2 | Đinh Phúc Đông | BA & UI/UX | 84.0 h | 38.00 h | 100.000 | **3.800.000** | 10.78% |
| 3 | Lê Thành Hiển | Dev 1 (Backend & AI) | 108.0 h | 123.50 h | 110.000 | **13.585.000** | 38.55% |
| 4 | Trần Đức Thiện | Dev 2 (Frontend & Phần cứng) | 108.0 h | 98.50 h | 110.000 | **10.835.000** | 30.75% |
| 5 | Ngọ Thị Thu Hà | QA & Rủi ro | 84.0 h | 36.00 h | 95.000 | **3.420.000** | 9.70% |
| | **Tổng chi phí nhân công quy đổi (Base)** | **5 thành viên** | **480.0 h** | **326.00 h** | — | **35.240.000** | **100.00%** |
| | **Quỹ dự phòng rủi ro nhân công (15%)** | — | — | **48.90 h** | — | **5.286.000** | *(+15% Base)* |
| | **Tổng nhân công quy đổi (Gồm dự phòng)** | | | **374.90 h** | — | **40.526.000** | *(78.1% Capacity)* |

> [!NOTE]
> **Đối chiếu sau cân bằng tải (File `03`):** Sau khi thực hiện cân bằng tải ở [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) (giữ nguyên tổng `326.00 h`: Tăng `62.0 h`, Đông `55.0 h`, Hiển `81.5 h`, Thiện `73.5 h`, Hà `54.0 h`), tổng chi phí nhân công quy đổi Base là **`35.120.000 VNĐ`** (thấp hơn `120.000 VNĐ`, tương đương `-0.34%` so với Baseline File `02` do điều chuyển một phần tải từ Dev sang BA/QA). Nhóm giữ nguyên mức Baseline **`35.240.000 VNĐ`** từ File `02` làm trần dự toán an toàn và thống nhất toàn bộ hồ sơ.

### 5.3. Phân bổ chi phí nhân công quy đổi theo 4 giai đoạn WBS Cấp 2

| Nhánh WBS Cấp 2 | Số gói | Tổng giờ `E` (h) | Chi phí nhân công quy đổi (VNĐ) | Tỷ trọng (%) | Trọng tâm sử dụng nguồn lực |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1.1. Khởi tạo dự án và xác lập phạm vi** | 3 | 43.00 | **4.680.000** | 13.28% | PM (`14h`), BA (`10h`), Dev 1 (`6.5h`), Dev 2 (`6.5h`), QA (`6h`) |
| **1.2. Thiết kế kiến trúc, CSDL và giao diện** | 4 | 57.00 | **6.030.000** | 17.11% | BA (`24h`), Dev 1 (`24h`), Dev 2 (`9h`) |
| **1.3. Xây dựng Core AI, phần cứng và MVP** | 6 | 154.00 | **16.880.000** | 47.90% | Dev 1 (`79h`), Dev 2 (`71h`), QA (`4h`) — *trong đó tùy chọn `1.3.5`+`1.3.6` chiếm `3.350.000 VNĐ`* |
| **1.4. Kiểm thử, triển khai và bàn giao** | 3 | 72.00 | **7.650.000** | 21.71% | QA (`26h`), PM (`16h`), Dev 1 (`14h`), Dev 2 (`12h`), BA (`4h`) |
| **Tổng cộng Baseline nhân công** | **16** | **326.00** | **35.240.000** | **100.00%** | Khớp tuyệt đối 100% với Bảng 5.2 và File `02` |

---

## 6. Bảng Dự Toán Chi Phí Theo Từng Hạng Mục Và Tổng Hợp Tổng Chi Phí Dự Kiến

### 6.1. Bảng dự toán chi phí chi tiết theo từng hạng mục (Master Budget Table)

| Mã nhóm | Hạng mục chi phí | Tính chất chi phí | Đơn vị | SL | Đơn giá (VNĐ) | Thành tiền Base (VNĐ) | Dự phòng 15% (VNĐ) | Tổng dự kiến (VNĐ) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A** | **Hạ tầng Server, Hosting, Tên miền, CSDL & Lưu trữ** | **Thực chi** | | | | **300.000** | **45.000** | **345.000** |
| `A.1` | Thuê VPS Demo (1–2 vCPU, 2–4 GB RAM, 20–40 GB SSD) | Thực chi | Tháng | 2 | 150.000 | 300.000 | 45.000 | 345.000 |
| `A.2` | Hosting Frontend (Vercel), Subdomain + Let's Encrypt SSL, Docker DB | Miễn phí | Gói | 1 | 0 | 0 | 0 | 0 |
| **B** | **Phần cứng & Thiết bị ngoại vi Kiosk** | **Thực chi** | | | | **600.000** | **90.000** | **690.000** |
| `B.1` | Module cảm biến vân tay AS608 / R307 + mạch USB-TTL | Thực chi | Bộ | 1 | 250.000 | 250.000 | 37.500 | 287.500 |
| `B.2` | Webcam USB HD 720p/1080p *(dự phòng góc cố định)* | Thực chi | Chiếc | 1 | 350.000 | 350.000 | 52.500 | 402.500 |
| `B.3` | 5 Laptop cá nhân & Trạm Kiosk tận dụng | Sẵn có | Bộ | 5 | 0 | 0 | 0 | 0 |
| **C** | **Phần mềm, Công cụ phát triển, Kiểm thử & Dữ liệu NCKH** | **Miễn phí** | | | | **0** | **0** | **0** |
| `C.1` | IDE, Framework Web/AI, CSDL, GitHub, Figma, Postman, `pytest` | Miễn phí | Bộ | 1 | 0 | 0 | 0 | 0 |
| `C.2` | Bộ dữ liệu mẫu 10–15 SV tình nguyện & file Excel danh mục giả lập | Nội bộ | Bộ | 1 | 0 | 0 | 0 | 0 |
| **D** | **Vận hành, In ấn & Phụ kiện bảo vệ đồ án** | **Thực chi** | | | | **150.000** | **22.500** | **172.500** |
| `D.1` | In ấn báo cáo, tài liệu khảo sát & dây nối/phụ kiện phần cứng | Thực chi | Gói | 1 | 150.000 | 150.000 | 22.500 | 172.500 |
| | **I. TỔNG CHI PHÍ TRỰC TIẾP PHI NHÂN SỰ (A + B + C + D)** | **Thực chi** | | | | **1.050.000** | **157.500** | **1.207.500** |
| **E** | **Chi phí nhân công quy đổi giả định (326.00 h + 48.90 h dự phòng)** | **Quy đổi** | | | | **35.240.000** | **5.286.000** | **40.526.000** |
| `E.1` | Quản lý dự án (`PM` – 30.00 h) | Quy đổi | Giờ | 30.0 | 120.000 | 3.600.000 | 540.000 | 4.140.000 |
| `E.2` | Phân tích nghiệp vụ & UI/UX (`BA` – 38.00 h) | Quy đổi | Giờ | 38.0 | 100.000 | 3.800.000 | 570.000 | 4.370.000 |
| `E.3` | Lập trình Backend & AI (`Dev 1` – 123.50 h) | Quy đổi | Giờ | 123.5 | 110.000 | 13.585.000 | 2.037.750 | 15.622.750 |
| `E.4` | Lập trình Frontend & Phần cứng (`Dev 2` – 98.50 h) | Quy đổi | Giờ | 98.5 | 110.000 | 10.835.000 | 1.625.250 | 12.460.250 |
| `E.5` | Kiểm thử & Quản lý rủi ro (`QA` – 36.00 h) | Quy đổi | Giờ | 36.0 | 95.000 | 3.420.000 | 513.000 | 3.933.000 |
| | **II. TỔNG DỰ TOÁN QUY ĐỔI TOÀN DỰ ÁN (I + E)** | **Tổng hợp** | | | | **36.290.000** | **5.443.500** | **41.733.500** |

### 6.2. Tổng hợp tổng chi phí dự kiến theo 2 góc nhìn quản trị

| Chỉ tiêu tổng hợp | Chi phí cơ sở (Base) | Quỹ dự phòng rủi ro (15%) | **Tổng chi phí dự kiến** | Tỷ trọng / Bình quân đầu người |
| :--- | :---: | :---: | :---: | :--- |
| **1. Chi phí trực tiếp thực chi (Ngân sách tiền mặt của nhóm)** | `1.050.000 VNĐ` | `157.500 VNĐ` | **`1.207.500 VNĐ`** | `2.89%` tổng quy đổi — Bình quân **`241.500 VNĐ/sinh viên`** *(5 TV)* |
| **2. Chi phí nhân công quy đổi (Giá trị giờ công PERT)** | `35.240.000 VNĐ` | `5.286.000 VNĐ` | **`40.526.000 VNĐ`** | `97.11%` tổng quy đổi — Tương ứng **`374.90 giờ công`** |
| **TỔNG DỰ TOÁN QUY ĐỔI TOÀN DỰ ÁN** | **`36.290.000 VNĐ`** | **`5.443.500 VNĐ`** | **`41.733.500 VNĐ`** | **100.00%** *(Khớp tuyệt đối File `02` Mục 4.2)* |

### 6.3. Kế hoạch phân bổ dòng tiền trực tiếp theo 4 giai đoạn (Cash-Flow Plan)

| Giai đoạn (Khung 8 tuần) | Mốc giải ngân & Hạng mục chi dự kiến | Số tiền Base (VNĐ) | Ghi chú kiểm soát |
| :--- | :--- | :---: | :--- |
| **GĐ 1 (`1.1`, Tuần 1–2)** | Trang bị sớm Cảm biến vân tay AS608/R307 + USB-TTL (`250.000 đ`) & dây nối/phụ kiện (`50.000 đ`) tại gói `1.1.3` | **300.000** | Test driver COM/USB sớm để tránh rủi ro `R-02` |
| **GĐ 2 (`1.2`, Tuần 2–3)** | Thiết kế kiến trúc, ERD, Wireframe (100% công cụ miễn phí) | **0** | Không phát sinh chi phí tiền mặt |
| **GĐ 3 (`1.3`, Tuần 4–6)** | Trang bị Webcam USB HD nếu cần góc cố định (`350.000 đ`) + Thuê VPS tháng 1 (`150.000 đ`) | **500.000** | Đánh giá Webcam Laptop trước khi quyết định mua |
| **GĐ 4 (`1.4`, Tuần 7–8)** | Gia hạn VPS tháng 2 (`150.000 đ`) + In ấn báo cáo & tài liệu bảo vệ (`100.000 đ`) | **250.000** | Chỉ gia hạn VPS nếu chọn kịch bản triển khai Cloud |
| **Quỹ dự phòng (Xuyên suốt)** | Giữ tách riêng bởi PM & QA (`15%` chi phí trực tiếp) | **157.500** | Chỉ chi khi phát sinh rủi ro đã phê duyệt (`R-06`, `R-12`) |
| **Tổng ngân sách trực tiếp** | | **1.207.500** | Chia đều quỹ nhóm hoặc đóng theo từng đợt giải ngân |

---

## 7. Phương Án Tối Ưu Chi Phí Và Quản Lý Quỹ Dự Phòng Ngân Sách

### 7.1. So sánh 3 kịch bản tối ưu chi phí thực chi

Để phù hợp tối đa với điều kiện tài chính của sinh viên mà vẫn bảo đảm **100% mục tiêu Must-have**, nhóm xây dựng **3 kịch bản ngân sách trực tiếp**:

| Hạng mục trực tiếp | Kịch bản 1: Tiêu chuẩn *(Baseline File `02`)* | Kịch bản 2: Tối ưu khuyến nghị *(Tiết kiệm ~62%)* | Kịch bản 3: Tối thiểu *(Mượn Lab, tiết kiệm ~86%)* |
| :--- | :---: | :---: | :---: |
| Module cảm biến vân tay AS608/R307 + USB-TTL | `250.000 đ` | `250.000 đ` | `0 đ` *(mượn phòng Lab/Bộ môn)* |
| Webcam USB HD 720p/1080p | `350.000 đ` | `0 đ` *(tận dụng Webcam Laptop)* | `0 đ` *(tận dụng Webcam Laptop)* |
| Thuê VPS Demo (2 tháng) | `300.000 đ` | `0 đ` *(Docker Localhost + LAN / Ngrok)* | `0 đ` *(Docker Localhost + LAN / Ngrok)* |
| In ấn báo cáo, tài liệu & dây nối phụ kiện | `150.000 đ` | `150.000 đ` | `150.000 đ` |
| **Tổng Base trực tiếp** | **`1.050.000 đ`** | **`400.000 đ`** | **`150.000 đ`** |
| **Dự phòng rủi ro (15%)** | `157.500 đ` | `60.000 đ` | `22.500 đ` |
| **Tổng thực chi dự kiến** | **`1.207.500 đ`** | **`460.000 đ`** | **`172.500 đ`** |
| **Chi phí bình quân / thành viên (5 TV)** | `~241.500 đ/người` | **`~92.000 đ/người`** *(Base: `80.000 đ`)* | **`~34.500 đ/người`** *(Base: `30.000 đ`)* |
| **Đánh giá mức độ phù hợp** | Đầy đủ nhất cho Demo từ xa qua Internet và cố định góc quay Kiosk | **Khuyến nghị triển khai chính:** Cân bằng tốt nhất giữa chi phí thấp và trải nghiệm Demo ổn định | Phù hợp nhất nếu mượn được cảm biến vân tay từ Lab trường |

### 7.2. Năm biện pháp tối ưu chi phí kỹ thuật & vận hành

1. **Tận dụng mô hình AI tiền huấn luyện chạy trên CPU thay vì thuê GPU Cloud:** Sử dụng `InsightFace` / `FaceNet` có sẵn cho inference từng sinh viên tuần tự tại Kiosk (tốc độ `< 1s/lượt` trên CPU Laptop Core i5/Ryzen 5), loại bỏ hoàn toàn chi phí thuê máy chủ GPU (`~2–5 triệu VNĐ/tháng`). Nếu cần benchmark hàng loạt bộ dữ liệu, sử dụng **Google Colab / Kaggle (GPU T4 miễn phí)**.
2. **Áp dụng 100% hệ sinh thái mã nguồn mở & gói miễn phí cho sinh viên:** Tận dụng GitHub Education / Free, Vercel Free, Let's Encrypt SSL, Docker, MySQL/PostgreSQL, OpenCV, Figma Free, Postman — duy trì chi phí bản quyền phần mềm bằng **`0 VNĐ`**.
3. **Tối ưu chi phí máy chủ theo đúng giai đoạn sử dụng:** Không thuê VPS ngay từ Tuần 1; phát triển 100% trên môi trường Docker Local ở GĐ 1–2, chỉ thuê VPS trong 2 tháng cuối (hoặc chuyển sang **Docker Localhost + mạng LAN nội bộ / Ngrok** khi bảo vệ trực tiếp tại phòng học để tiết kiệm `300.000 VNĐ`).
4. **Tận dụng thiết bị sẵn có trước khi mua mới:** Kiểm thử độ nét của Webcam tích hợp Laptop ở gói `1.1.3`; chỉ giải ngân `350.000 VNĐ` mua Webcam USB rời nếu thực tế ánh sáng/góc quay của Webcam Laptop không đạt ngưỡng FAR/FRR yêu cầu.
5. **Kiểm soát chặt phạm vi theo MoSCoW để chống đội chi phí giờ công:** Đóng băng hoặc giãn các gói tùy chọn (`1.3.5` *Should-have* – `19.00 h`, `1.3.6` *Could-have* – `12.00 h`) nếu các gói `Must-have` phát sinh lỗi vượt kế hoạch, bảo vệ tổng nỗ lực không vượt trần `374.90 h`.

### 7.3. Cơ cấu và cơ chế quản lý Quỹ dự phòng ngân sách (`15%`)

- **Cơ sở chọn tỷ lệ dự phòng `15%`:** Nằm ở mức trung tâm trong ngưỡng chuẩn quản lý dự án CNTT (`10%–20%`, đáp ứng tiêu chí `C08`), phản ánh hợp lý độ bất định của dự án sinh trắc học đa phương thức ($\sigma_{\text{tổng}} = 11.25$ h, có **10/16 gói WBS** mang cảnh báo rủi ro ở File `02`).
- **Tách bạch hai quỹ dự phòng:**
  1. **Quỹ dự phòng trực tiếp (`157.500 VNĐ` – tiền mặt):** Gắn trực tiếp với các rủi ro trong Sổ đăng ký rủi ro ([02_chi_phi_evm_va_rui_ro.md](../05-do-an-cuoi-ky/02_chi_phi_evm_va_rui_ro.md)):
     - *Rủi ro `R-12` (Hư hỏng phần cứng đột xuất):* Mua bổ sung/thay thế mạch USB-TTL, cáp nối hoặc mượn/thuê cảm biến dự phòng.
     - *Rủi ro `R-06` (Lỗi HTTPS/CORS hoặc quá tải VPS):* Nâng cấp tạm thời gói VPS/băng thông hoặc dịch vụ tunnel trong tuần bảo vệ.
     - *Rủi ro `R-01` (Thiếu sáng phòng học):* Mua phụ kiện hỗ trợ cố định góc Camera hoặc đèn LED mini trợ sáng tại trạm Kiosk.
  2. **Quỹ dự phòng giờ công quy đổi (`48.90 h` = `5.286.000 VNĐ`):** Dùng để hấp thụ biến động ở các gói có độ lệch chuẩn $\sigma$ cao nhất (`1.3.2` $\sigma = 5.33$ h, `1.3.1`/`1.3.4`/`1.4.1` $\sigma = 3.67$ h) liên quan đến `R-01`, `R-02`, `R-04` và `R-08`.
- **Quy trình kiểm soát và phê duyệt giải ngân:**
  - Quỹ dự phòng được tách thành dòng riêng, **tuyệt đối không cộng gộp ngầm** vào đơn giá từng hạng mục.
  - Mọi đề xuất chi từ quỹ dự phòng phải do thành viên phụ trách nêu rõ nguyên nhân và mã rủi ro liên quan, **QA (`Ngọ Thị Thu Hà`)** thẩm định đối chiếu ngân sách và **PM (`Nguyễn Gia Tăng`)** phê duyệt trước khi chi.
  - Cập nhật công khai sổ thu–chi trực tiếp của nhóm trong buổi họp hàng tuần; phần quỹ dự phòng không sử dụng hết sau khi bảo vệ sẽ hoàn trả đều cho 5 thành viên.

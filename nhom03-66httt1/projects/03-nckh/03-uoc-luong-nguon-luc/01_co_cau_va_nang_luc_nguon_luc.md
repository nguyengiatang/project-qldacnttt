# 1. Cơ Cấu Và Năng Lực Nguồn Lực

- **Người thực hiện:** Trần Đức Thiện (`2451160828` – Thành viên 4 / Dev 2)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Nhiệm vụ:** Nhiệm vụ 03 – Ước lượng nguồn lực (`03-uoc-luong-nguon-luc`)
- **Tài liệu đối chiếu:** `danhsachnhom.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS - Resource Breakdown Structure)

Để đảm bảo bao phủ đầy đủ cả nguồn lực **nhân sự** và **phi nhân sự** theo đúng phạm vi dự án (`1.1.1`–`1.4.3`), cấu trúc phân rã nguồn lực (RBS) của dự án được chia thành **4 nhóm chính**:

```text
RBS – Hệ thống quản lý điểm danh sinh viên (Khuôn mặt & Vân tay)
├── 1. Nguồn lực Nhân sự (Human Resources)
│   ├── 1.1. Quản lý dự án (PM) – Nguyễn Gia Tăng
│   ├── 1.2. Phân tích nghiệp vụ & UI/UX (BA) – Đinh Phúc Đông
│   ├── 1.3. Lập trình viên Backend & AI (Dev 1) – Lê Thành Hiển
│   ├── 1.4. Lập trình viên Frontend & Phần cứng (Dev 2) – Trần Đức Thiện
│   └── 1.5. Kiểm thử & Quản lý rủi ro (QA) – Ngọ Thị Thu Hà
├── 2. Hạ tầng & Thiết bị phần cứng (Hardware & Infrastructure)
│   ├── 2.1. Máy tính phát triển (5 Laptop cá nhân của thành viên)
│   ├── 2.2. Thiết bị Trạm điểm danh (Kiosk / Edge Device)
│   ├── 2.3. Thiết bị thu nhận sinh trắc: Webcam HD (720p/1080p) & Cảm biến vân tay (AS608/R307 hoặc USB)
│   └── 2.4. Môi trường mạng & lưu trữ: Mạng LAN/Wi-Fi nội bộ, Localhost / VPS Demo
├── 3. Phần mềm, Công cụ & Thư viện (Software, Tools & APIs)
│   ├── 3.1. Quản lý dự án & Cộng tác: Git, GitHub, GitHub Projects, Draw.io, Excel/MS Project
│   ├── 3.2. Phát triển Web & API: Python (FastAPI/Flask) / Node.js, React/Flutter Web, MySQL/PostgreSQL
│   ├── 3.3. Thư viện AI & Phần cứng: OpenCV, InsightFace/FaceNet/face_recognition, SDK/Serial cảm biến vân tay
│   └── 3.4. Bảo mật & Triển khai: JWT, Bcrypt/Argon2, Docker, HTTPS (Let's Encrypt SSL), CORS
└── 4. Dữ liệu & Ngân sách (Data & Budget)
    ├── 4.1. Dữ liệu thử nghiệm: Bộ mẫu khuôn mặt & vân tay nội bộ (10–15 tình nguyện viên kiểm thử)
    ├── 4.2. Dữ liệu danh mục mẫu: File Excel danh sách SV, lớp học phần, lịch học giả lập
    └── 4.3. Ngân sách dự kiến: Chi phí mua cảm biến vân tay/Webcam (kèm phương án dùng thiết bị sẵn có/miễn phí)
```

---

## 2. Ma Trận Kỹ Năng Và Đánh Giá Năng Lực Thành Viên (Skill Matrix)

### 2.1. Thang đánh giá năng lực (Thang 1–5)
- **1 – Mới biết:** Chưa có kinh nghiệm thực tế, cần thời gian tự học/hướng dẫn.
- **2 – Cơ bản:** Hiểu khái niệm, làm được tác vụ đơn giản khi có tài liệu mẫu.
- **3 – Khá:** Tự thực hiện độc lập các đầu việc tiêu chuẩn trong dự án.
- **4 – Tốt:** Thành thạo, xử lý được các bài toán phức tạp và tối ưu hiệu năng.
- **5 – Chuyên sâu:** Làm chủ công nghệ, có thể thiết kế kiến trúc và hỗ trợ thành viên khác.

### 2.2. Bảng Skill Matrix của 5 thành viên

| STT | Nhóm kỹ năng cốt lõi | Nguyễn Gia Tăng (PM) | Đinh Phúc Đông (BA) | Lê Thành Hiển (Dev 1) | Trần Đức Thiện (Dev 2) | Ngọ Thị Thu Hà (QA) |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **Quản lý dự án & Git/GitHub Projects** (WBS, PERT, RACI, PR) | **4** | 3 | 3 | 3 | 3 |
| 2 | **Phân tích nghiệp vụ & Thiết kế UI/UX** (SRS, Wireframe, ERD) | 3 | **4** | 3 | 3 | 3 |
| 3 | **Backend & RESTful API** (Python FastAPI/Flask, Node.js, JWT) | 3 | 2 | **4** | 3 | 2 |
| 4 | **Cơ sở dữ liệu** (MySQL / PostgreSQL, tối ưu truy vấn) | 3 | 3 | **4** | 3 | 2 |
| 5 | **Frontend Web & Giao diện Kiosk** (React/Flutter Web, WebRTC) | 2 | 3 | 3 | **4** | 2 |
| 6 | **AI Nhận dạng khuôn mặt** (OpenCV, InsightFace/FaceNet, Liveness) | 2 | 1 | **3** | 2 | 1 |
| 7 | **Phần cứng & Cảm biến vân tay** (AS608/R307, USB/UART, SDK) | 2 | 1 | 2 | **3** | 2 |
| 8 | **Kiểm thử & Đảm bảo chất lượng** (Test Plan/Case, E2E, FAR/FRR) | 3 | 3 | 3 | 3 | **4** |
| | **Điểm trung bình năng lực** | **2.75** | **2.50** | **3.13** | **3.00** | **2.38** |

### 2.3. Đánh giá năng lực từng thành viên & Nhận diện khoảng trống kỹ năng (Skill Gap)
1. **Nguyễn Gia Tăng (PM):** Mạnh về điều phối, lập kế hoạch (WBS, GitHub Projects, Git workflow) và nắm tổng quan kỹ thuật (Backend/DB mức 3). Cần hỗ trợ điều phối phân công rõ giữa 2 Dev để tránh chồng chéo.
2. **Đinh Phúc Đông (BA):** Mạnh về phân tích yêu cầu, viết đặc tả phạm vi, thiết kế luồng nghiệp vụ và wireframe giao diện. Ít kinh nghiệm lập trình AI/phần cứng (mức 1), phù hợp tập trung vào tài liệu đặc tả, thiết kế UI và hỗ trợ kiểm thử nghiệp vụ.
3. **Lê Thành Hiển (Dev 1):** Năng lực Backend & CSDL tốt (mức 4), có nền tảng Python/AI nhận dạng khuôn mặt (mức 3). Tuy nhiên, module **Liveness Detection & tinh chỉnh ngưỡng FAR/FRR** vẫn là điểm cần thêm thời gian nghiên cứu và kiểm thử thực tế.
4. **Trần Đức Thiện (Dev 2):** Mạnh về Frontend Web/Kiosk (mức 4) và có khả năng kết nối thiết bị ngoại vi/cảm biến vân tay (mức 3). Cần phối hợp chặt chẽ với Dev 1 trong giai đoạn ghép nối API và xử lý lỗi phần cứng (driver/COM/USB).
5. **Ngọ Thị Thu Hà (QA):** Mạnh về lập kế hoạch kiểm thử, viết Test Case, quản lý rủi ro và kiểm thử E2E (mức 4). Chưa chuyên sâu về thuật toán AI (mức 1), cần được Dev 1 hướng dẫn cách thu thập số liệu đo độ chính xác (FAR/FRR).

> **Lưu ý về Điểm đơn độc (Single Point of Failure – SPOF) & Phương án dự phòng (Backup):**
> - AI nhận dạng khuôn mặt tập trung chủ yếu ở **Lê Thành Hiển** (mức 3) và tích hợp cảm biến vân tay tập trung ở **Trần Đức Thiện** (mức 3).
> - **Phương án Backup hỗ trợ File 03 (Cân bằng tải):** Nếu **Lê Thành Hiển** quá tải ở Backend/DB, **Nguyễn Gia Tăng** (Backend/DB mức 3) có thể hỗ trợ chia sẻ API danh mục; nếu **Trần Đức Thiện** quá tải ở Frontend Web, **Đinh Phúc Đông** (Frontend/UI mức 3) có thể hỗ trợ dựng giao diện tĩnh/tài liệu hóa; đồng thời áp dụng *Pair Work* giữa 2 Dev ở luồng ghép nối Kiosk.

---

## 3. Quỹ Thời Gian Khả Dụng (Available Hours / Capacity)

### 3.1. Giả định khung thời gian & công thức tính
- **Thời gian thực hiện dự án dự kiến:** **8 tuần** (tương ứng tiến độ học phần & triển khai MVP đến kiểm thử/bàn giao).
- **Lịch bận cần khấu trừ:** Mỗi sinh viên có lịch học chính khóa trên lớp (~18–22 giờ/tuần), bài tập các môn khác và **lịch thi giữa kỳ/cuối kỳ** (giảm quỹ giờ rảnh ở giai đoạn ôn thi).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** Áp dụng **`0.75`** (nằm trong khoảng chuẩn `0.70–0.80`) để phản ánh thời gian chuyển đổi ngữ cảnh, họp hành, xử lý sự cố môi trường/cài đặt thư viện, không giả định năng suất 100%.
- **Công thức tính:**
  $$\text{Available Hours} = \text{Số tuần} \times \text{Giờ rảnh ròng/tuần} \times \text{Focus Factor}$$

### 3.2. Bảng quỹ thời gian khả dụng của 5 thành viên (Đơn vị: `giờ công / person-hours`)

| STT | Thành viên | Vai trò | Quỹ giờ rảnh thô/tuần (h) | Giờ trừ lịch học, thi & việc riêng/tuần (h) | Giờ rảnh ròng/tuần (h) | Số tuần | Focus Factor | **Available Hours / tuần (h)** | **Tổng Available Hours (h)** |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Nguyễn Gia Tăng | PM | 36 | 20 | 16 | 8 | 0.75 | **12.0** | **96.0** |
| 2 | Đinh Phúc Đông | BA | 34 | 20 | 14 | 8 | 0.75 | **10.5** | **84.0** |
| 3 | Lê Thành Hiển | Dev 1 | 38 | 20 | 18 | 8 | 0.75 | **13.5** | **108.0** |
| 4 | Trần Đức Thiện | Dev 2 | 38 | 20 | 18 | 8 | 0.75 | **13.5** | **108.0** |
| 5 | Ngọ Thị Thu Hà | QA | 34 | 20 | 14 | 8 | 0.75 | **10.5** | **84.0** |
| | **Tổng cộng cả nhóm** | | **180** | **100** | **80** | **8** | **0.75** | **60.0** | **480.0** |

*Nhận xét:* Tổng quỹ thời gian khả dụng thực tế của toàn nhóm trong 8 tuần là **480.0 giờ công** (trung bình ~60 giờ công thực tế/tuần cho cả 5 thành viên sau khi đã trừ lịch học/thi và nhân `Focus Factor = 0.75`).

---

## 4. Hạ Tầng, Thiết Bị Và Công Cụ Hiện Có

### 4.1. Thống kê phần cứng, thiết bị & Cloud thử nghiệm
| Hạng mục | Thông số / Mô tả hiện có | Tình trạng | Mục đích sử dụng |
| :--- | :--- | :---: | :--- |
| **Laptop cá nhân (5 máy)** | CPU Core i5 / Ryzen 5 trở lên, RAM `8–16 GB`, ổ cứng SSD, **GPU tích hợp (onboard) hoặc GPU rời cơ bản (`0–4 GB VRAM`)**, Windows 10/11 | Sẵn có (`5/5`) | Lập trình Backend, Frontend, chạy inference AI nhận dạng khuôn mặt trên CPU (`< 1s/lượt`, không yêu cầu GPU rời) & kiểm thử |
| **Cloud thử nghiệm (Colab / Kaggle)** | Google Colab / Kaggle (**GPU T4 miễn phí** theo phiên/tuần) | Miễn phí (`Free Tier`) | Benchmark, đánh giá thử nghiệm hàng loạt mô hình/ngưỡng FAR/FRR khi cần GPU tăng tốc |
| **Webcam / Camera** | Webcam tích hợp Laptop (`720p`, `30fps`) + 01 Webcam USB HD rời (nếu cần góc cố định) | Sẵn có / Dự phòng | Thu nhận luồng video khuôn mặt tại Trạm điểm danh Kiosk |
| **Cảm biến vân tay** | Module quang học **AS608 / R307** (kèm mạch USB-TTL `CH340/CP2102`) hoặc đầu đọc vân tay USB | Cần trang bị (`1` bộ) | Lấy mẫu Enrollment và quét vân tay xác thực lớp 2 tại Kiosk |
| **Trạm Kiosk (Edge)** | Dùng 01 Laptop của thành viên kết nối trực tiếp Webcam + Cảm biến vân tay | Sẵn có (tận dụng) | Đóng vai trò trạm điểm danh tại phòng học khi chạy Demo |

*Ghi chú đồng bộ:* Bảng cấu hình chi tiết từng máy (model CPU/RAM/GPU từng thành viên) được rà soát và ghi nhận thực tế khi khởi tạo môi trường ở gói `1.1.3`.

### 4.2. Thống kê phần mềm, nền tảng, API & dữ liệu
| Nhóm công cụ | Công cụ cụ thể | Chi phí / Hạn mức | Mục đích sử dụng |
| :--- | :--- | :---: | :--- |
| **Quản lý dự án & Mã nguồn** | Git, GitHub, GitHub Projects (`projects/5`), VS Code | Miễn phí | Lưu trữ tài liệu/code, quản lý Backlog, Issues, Kanban & PR |
| **Thiết kế & Tài liệu** | Draw.io, Figma (Free), Markdown, Excel / MS Project | Miễn phí | Vẽ sơ đồ kiến trúc, ERD, Wireframe, biểu đồ Gantt & báo cáo |
| **Backend, AI & CSDL** | Python 3.10+, FastAPI/Flask, OpenCV, InsightFace/FaceNet, MySQL/PostgreSQL, Docker | Miễn phí (OSS) | Phát triển API, mô hình nhận dạng khuôn mặt và quản trị CSDL |
| **API & Dịch vụ ngoài** | **Không dùng API AI trả phí (LLM / Cloud Vision)**; chỉ ~20 RESTful API nội bộ | `0 VNĐ` (`0 token`) | Tự chủ hoàn toàn tốc độ gọi & tránh phụ thuộc quota bên thứ 3 *(xem chi tiết tại File `05` Mục `3.2`)* |
| **Triển khai & Bảo mật** | Localhost / LAN, Vercel (Frontend, `< 100 GB/tháng`), Let's Encrypt SSL (HTTPS) | Miễn phí | Chạy thử nghiệm, bảo mật WebRTC Camera qua HTTPS & CORS |
| **Server / Cloud Demo** | VPS (`1–2 vCPU`, `2–4 GB RAM`, `20–40 GB SSD`) hoặc Docker Local/Ngrok dự phòng | Cần dự toán (hoặc miễn phí qua LAN) | Chạy Backend API, AI Service & CSDL khi triển khai Demo từ xa |
| **Dữ liệu kiểm thử** | Bộ mẫu khuôn mặt & vân tay nội bộ (`10–15` SV tình nguyện, `~100–150 MB`) + Excel giả lập (`< 50 MB`) | Miễn phí (nội bộ, tự nguyện) | Thử nghiệm Enrollment, Kiosk và đo FAR/FRR *(giấy phép & đồng thuận chi tiết tại File `05` Mục `3.3`)* |

---

## 5. Vai Trò Và Trách Nhiệm Chi Tiết Của Từng Thành Viên

*(Lưu ý đồng bộ: Nhóm thống nhất rõ phân công kỹ thuật giữa `Lê Thành Hiển` và `Trần Đức Thiện` theo đúng bảng dưới đây để làm cơ sở thống nhất cho bảng PERT `02`, cân bằng tải `03` và GitHub Projects.)*

| STT | Thành viên | Vai trò | Trách nhiệm chính | Nhóm gói WBS phụ trách chính |
| :-: | :--- | :---: | :--- | :--- |
| 1 | **Nguyễn Gia Tăng** | Nhóm trưởng (PM) | - Chủ trì lập Project Charter, cơ cấu nguồn lực (RBS/Skill Matrix/Available Hours), kế hoạch tiến độ & tổng hợp ước lượng PERT.<br>- Điều phối họp nhóm hàng tuần, theo dõi GitHub Projects, kiểm soát quy trình Git/PR và tổng hợp báo cáo/Slide cuối kỳ. | `1.1.1`, `1.1.2`, `1.4.3` |
| 2 | **Đinh Phúc Đông** | Phân tích nghiệp vụ (BA) & UI/UX | - Phân tích yêu cầu chức năng/phi chức năng, viết đặc tả SRS & quản lý phạm vi.<br>- Thiết kế luồng nghiệp vụ và bộ Wireframe/UI cho 4 phân hệ (Sinh viên, Giảng viên, Admin, Kiosk).<br>- Phối hợp hỗ trợ viết tài liệu hướng dẫn và kiểm thử chấp nhận UAT. | `1.1.1`, `1.2.1`, `1.2.3`, `1.2.4` |
| 3 | **Lê Thành Hiển** | Lập trình viên 1 (Backend & AI) | - Thiết kế CSDL quan hệ (ERD, SQL) và đặc tả RESTful API.<br>- Xây dựng Backend API, xác thực JWT/RBAC, mã hóa sinh trắc học.<br>- Phát triển module AI nhận dạng khuôn mặt (Detection, Embedding, Matching, Liveness) và đo lường FAR/FRR. | `1.1.3`, `1.2.1`, `1.2.2`, `1.3.1`, `1.3.2`, `1.3.5` |
| 4 | **Trần Đức Thiện** | Lập trình viên 2 (Frontend & Phần cứng) | - Tích hợp phần cứng trạm Kiosk (Webcam HD, cảm biến vân tay USB/Serial) và xây dựng luồng quét xác thực kép.<br>- Phát triển giao diện Web cho Sinh viên, Giảng viên, Admin/Giáo vụ và màn hình Kiosk.<br>- Cấu hình triển khai Demo (Local/VPS, HTTPS, CORS) và sửa lỗi Frontend/Hardware. | `1.1.3`, `1.3.2`, `1.3.3`, `1.3.4`, `1.3.6`, `1.4.2` |
| 5 | **Ngọ Thị Thu Hà** | Kiểm thử & Rủi ro (QA) | - Lập kế hoạch dự phòng tài nguyên/chi phí, quản lý Sổ đăng ký rủi ro (`Risk Register`) và ghi nhận biên bản họp.<br>- Xây dựng Test Plan, bộ Test Case (chức năng, API, điều kiện ánh sáng/góc mặt/vân tay).<br>- Thực thi kiểm thử tích hợp End-to-End, thống kê kết quả test và rà soát Checklist nghiệm thu. | `1.1.2`, `1.4.1`, `1.4.2`, `1.4.3` |

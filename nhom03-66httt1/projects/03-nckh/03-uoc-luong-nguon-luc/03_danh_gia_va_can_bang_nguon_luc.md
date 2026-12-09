# 3. Đánh Giá Và Cân Bằng Nguồn Lực

- **Người thực hiện:** Ngọ Thị Thu Hà (`2451160770` – Thành viên 3 / QA)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Nhiệm vụ 03 – Ước lượng và đánh giá nguồn lực (`03-uoc-luong-nguon-luc`)
- **Tài liệu đối chiếu đồng bộ:**
  - [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) 
  - [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) 
  - [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) 
  - [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [H2_anh_xa_pham_vi_github_projects.md](../../../docs/02_ke_hoach/H2_anh_xa_pham_vi_github_projects.md), [01_so_dang_ky_rui_ro.md](../../../docs/03_giam_sat_rui_ro/01_so_dang_ky_rui_ro.md), [03_bao_cao_giam_sat_tien_do.md](../../../docs/03_giam_sat_rui_ro/03_bao_cao_giam_sat_tien_do.md)

---

## 1. Đối Chiếu Nhu Cầu (Demand) Và Năng Lực (Capacity) – Tính Toán Utilization (%)

### 1.1. Tổng hợp năng lực cung ứng hiện có (Capacity) từ File `01`

Theo [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 3), dự án triển khai trong khung thời gian **8 tuần** (`2026-11-30` – `2027-01-24`), chia thành **4 giai đoạn (Milestone)** gắn với 4 nhánh WBS Cấp 2:
- **GĐ 1 (`1.1` – Khởi tạo & xác lập phạm vi):** 1 tuần (`2026-11-30` – `2026-12-06`)
- **GĐ 2 (`1.2` – Thiết kế kiến trúc, CSDL & giao diện):** 2 tuần (`2026-12-07` – `2026-12-20`)
- **GĐ 3 (`1.3` – Xây dựng Core AI, phần cứng & MVP):** 3 tuần (`2026-12-21` – `2027-01-10`)
- **GĐ 4 (`1.4` – Kiểm thử, triển khai & bàn giao):** 2 tuần (`2027-01-11` – `2027-01-24`)

Công thức chuẩn hóa:

$$\text{Available Hours (Capacity)} = \text{Số tuần} \times \text{Giờ rảnh ròng/tuần} \times \text{Focus Factor} \quad (\text{với Focus Factor} = 0.75)$$

$$\text{Utilization (\%)} = \frac{\text{Demand}}{\text{Capacity}} \times 100\%$$

| Thành viên | Vai trò (theo File `01`) | Giờ rảnh ròng/tuần *(đã trừ học, thi)* | Focus Factor | Available Hours/tuần | GĐ 1 (1t) | GĐ 2 (2t) | GĐ 3 (3t) | GĐ 4 (2t) | Tổng Capacity (8t) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Nguyễn Gia Tăng** | PM | 16.0 h | 0.75 | 12.0 h | 12.0 h | 24.0 h | 36.0 h | 24.0 h | **96.0 h** |
| **Đinh Phúc Đông** | BA & UI/UX | 14.0 h | 0.75 | 10.5 h | 10.5 h | 21.0 h | 31.5 h | 21.0 h | **84.0 h** |
| **Lê Thành Hiển** | Dev 1 (Backend & AI) | 18.0 h | 0.75 | 13.5 h | 13.5 h | 27.0 h | 40.5 h | 27.0 h | **108.0 h** |
| **Trần Đức Thiện** | Dev 2 (Frontend & Phần cứng) | 18.0 h | 0.75 | 13.5 h | 13.5 h | 27.0 h | 40.5 h | 27.0 h | **108.0 h** |
| **Ngọ Thị Thu Hà** | QA & Rủi ro | 14.0 h | 0.75 | 10.5 h | 10.5 h | 21.0 h | 31.5 h | 21.0 h | **84.0 h** |
| **Tổng cộng cả nhóm** | **5 thành viên** | **80.0 h/tuần** | **0.75** | **60.0 h/tuần** | **60.0 h** | **120.0 h** | **180.0 h** | **120.0 h** | **480.0 h** |

---

### 1.2. Tổng hợp nhu cầu nguồn lực (Demand) từ bảng PERT trong File `02`

Lấy trực tiếp toàn bộ **16 gói WBS Cấp 3 (`1.1.1`–`1.4.3`)** và phân công sơ bộ từ [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (Mục 2.1–2.3):

| Mã WBS | Issue | Gói công việc | MoSCoW | O | M | P | Kỳ vọng `E` (h) | $\sigma$ (h) | Phân bổ sơ bộ từ File `02` (Trước cân bằng) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | `#15` | Hồ sơ khởi tạo, phạm vi, phân tích nghiệp vụ & chốt baseline | Must | 10 | 14 | 18 | **14.00** | 1.33 | Tăng (8.0), Đông (6.0) |
| `1.1.2` | `#16` | WBS, kế hoạch tiến độ, RACI, ước lượng chi phí & sổ rủi ro | Must | 12 | 16 | 20 | **16.00** | 1.33 | Tăng (6.0), Hà (6.0), Đông (4.0) |
| `1.1.3` | `#12` | Thiết lập môi trường Local Dev & chuẩn bị phần cứng | Must | 8 | 12 | 22 | **13.00** | 2.33 | Hiển (6.5), Thiện (6.5) |
| `1.2.1` | `#13` | Kiến trúc Client–Server + Edge, RESTful API, JWT/RBAC, mã hóa | Must | 10 | 15 | 26 | **16.00** | 2.67 | Hiển (12.0), Đông (4.0) |
| `1.2.2` | `#14` | Thiết kế CSDL quan hệ MySQL/PostgreSQL | Must | 8 | 12 | 16 | **12.00** | 1.33 | Hiển (12.0) |
| `1.2.3` | `#10` | Thiết kế luồng & giao diện Web Sinh viên – Giảng viên | Must | 10 | 14 | 18 | **14.00** | 1.33 | Đông (10.0), Thiện (4.0) |
| `1.2.4` | `#11` | Thiết kế luồng & giao diện Admin/Giáo vụ – Kiosk | Must | 10 | 14 | 24 | **15.00** | 2.33 | Đông (10.0), Thiện (5.0) |
| `1.3.1` | `#1` | Backend, JWT/RBAC, CSDL & API danh mục + Import Excel | Must | 20 | 28 | 42 | **29.00** | 3.67 | Hiển (29.0) |
| `1.3.2` | `#2` | Module AI khuôn mặt, tích hợp Webcam/vân tay & Enrollment | Must | 24 | 34 | 56 | **36.00** | **5.33** | Hiển (20.0), Thiện (16.0) |
| `1.3.3` | `#3` | Giao diện & chức năng Web Sinh viên – Giảng viên | Must | 20 | 26 | 38 | **27.00** | 3.00 | Thiện (27.0) |
| `1.3.4` | `#4` | Giao diện Admin/Giáo vụ & giao diện Kiosk xác thực kép | Must | 22 | 30 | 44 | **31.00** | 3.67 | Thiện (20.0), Hiển (11.0) |
| `1.3.5` | `#5` | *[Tùy chọn]* Liveness Detection, Real-time & đo FAR/FRR | Should | 12 | 18 | 30 | **19.00** | 3.00 | Hiển (15.0), Hà (4.0) |
| `1.3.6` | `#6` | *[Tùy chọn]* Chức năng SV gửi đơn xin nghỉ / phản hồi sai sót | Could | 8 | 12 | 16 | **12.00** | 1.33 | Thiện (8.0), Hiển (4.0) |
| `1.4.1` | `#7` | Test Plan/Case, kiểm thử chức năng/API/UI/sinh trắc & sửa lỗi | Must | 18 | 26 | 40 | **27.00** | 3.67 | Hà (17.0), Hiển (5.0), Thiện (5.0) |
| `1.4.2` | `#8` | Kiểm thử tích hợp E2E & triển khai VPS/Cloud (HTTPS, CORS) | Must | 14 | 20 | 32 | **21.00** | 3.00 | Hiển (9.0), Thiện (5.0), Tăng (4.0), Hà (3.0) |
| `1.4.3` | `#9` | Hướng dẫn Demo, báo cáo tổng kết, Slide, Video Demo & PR | Must | 18 | 24 | 30 | **24.00** | 2.00 | Tăng (12.0), Hà (6.0), Đông (4.0), Thiện (2.0) |
| **Tổng** | **16** | **Tổng Baseline Demand (chưa gồm dự phòng 15% = 48.90 h)** | | **224** | **315** | **472** | **326.00** | **11.25** | **Tổng giờ công phân bổ: 326.00 h** |

---

### 1.3. Bảng đối chiếu Demand vs. Capacity & Tính toán Utilization (%) Trước điều chỉnh

| Thành viên | GĐ 1 (`Demand / Cap`) | GĐ 2 (`Demand / Cap`) | GĐ 3 (`Demand / Cap`) | GĐ 4 (`Demand / Cap`) | Tổng `Demand / Cap` (File `02`) | `Utilization %` tổng | Phân loại ngưỡng & Chẩn đoán |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Nguyễn Gia Tăng (PM)** | 14.0 / 12.0 (**116.7%**) | 0.0 / 24.0 (**0.0%**) | 0.0 / 36.0 (**0.0%**) | 16.0 / 24.0 (**66.7%**) | 30.00 / 96.0 | **31.3%** | **Dư tải (`< 60%`)** — Rảnh hoàn toàn ở GĐ 2–3 nhưng dồn GĐ 1 |
| **Đinh Phúc Đông (BA)** | 10.0 / 10.5 (**95.2%**) | 24.0 / 21.0 (**114.3%**) | 0.0 / 31.5 (**0.0%**) | 4.0 / 21.0 (**19.0%**) | 38.00 / 84.0 | **45.2%** | **Dư tải (`< 60%`)** — Quá tải cục bộ GĐ 2 (**114.3%**), rảnh GĐ 3 |
| **Lê Thành Hiển (Dev 1)** | 6.5 / 13.5 (**48.1%**) | 24.0 / 27.0 (**88.9%**) | 79.0 / 40.5 (**195.1%**) | 14.0 / 27.0 (**51.9%**) | 123.50 / 108.0 | **114.4%** | **QUÁ TẢI (`> 100%`)** — Đỉnh GĐ 3 gấp đôi năng lực (**195.1%**) |
| **Trần Đức Thiện (Dev 2)** | 6.5 / 13.5 (**48.1%**) | 9.0 / 27.0 (**33.3%**) | 71.0 / 40.5 (**175.3%**) | 12.0 / 27.0 (**44.4%**) | 98.50 / 108.0 | **91.2%** | **Cận biên (`86%–100%`)** tổng thể, **QUÁ TẢI GĐ 3 (175.3%)** |
| **Ngọ Thị Thu Hà (QA)** | 6.0 / 10.5 (**57.1%**) | 0.0 / 21.0 (**0.0%**) | 4.0 / 31.5 (**12.7%**) | 26.0 / 21.0 (**123.8%**) | 36.00 / 84.0 | **42.9%** | **Dư tải (`< 60%`)** tổng thể, **QUÁ TẢI GĐ 4 (123.8%)** |
| **Tổng cả nhóm** | **43.0 / 60.0 (71.7%)** | **57.0 / 120.0 (47.5%)** | **154.0 / 180.0 (85.6%)** | **72.0 / 120.0 (60.0%)** | **326.00 / 480.0** | **67.9%** | **Chênh lệch Max – Min = 83.1%** *(Vượt xa mức `<= 20%`)* |

> [!WARNING]
> **4 điểm nghẽn nghiêm trọng cần xử lý ngay trước khi triển khai:**
> 1. **Lê Thành Hiển (`114.4%`)** quá tải cả tổng thể lẫn GĐ 3 (**195.1%**) do ôm trọn Backend + Import Excel (`1.3.1`), AI + Enrollment (`1.3.2`), một phần Kiosk (`1.3.4`) và Liveness/FAR-FRR (`1.3.5`) trong 3 tuần GĐ 3.
> 2. **Trần Đức Thiện (`91.2%`)** tuy tổng thể ở mức Cận biên nhưng bị dồn **71.0 h / 40.5 h = 175.3%** trong GĐ 3 (`1.3.2`, `1.3.3`, `1.3.4`, `1.3.6`).
> 3. **Ngọ Thị Thu Hà (`42.9%`)** bị dồn 100% kiểm thử (`1.4.1`) vào 2 tuần cuối gây quá tải cục bộ GĐ 4 (**123.8%**), trong khi gần như trống việc ở GĐ 2–3.
> 4. **PM (`31.3%`) và BA (`45.2%`)** dư tải lớn ở GĐ 3 (`0%`), chưa tận dụng nguồn lực để hỗ trợ 2 Dev như định hướng trong File `01` và File `02`.

---

## 2. Phân Tích Khoảng Trống Kỹ Năng (Skill Gap) & Điểm Nghẽn Đơn Điểm (SPOF)

### 2.1. Đối chiếu Ma trận kỹ năng (từ File `01` Mục 2.2)

Dựa trên 8 nhóm kỹ năng trong `01_co_cau_va_nang_luc_nguon_luc.md` (thang 1–5):

| Nhóm kỹ năng (File `01`) | Mức yêu cầu gói khó nhất | Tăng (PM) | Đông (BA) | Hiển (Dev 1) | Thiện (Dev 2) | Hà (QA) | Gói WBS trọng tâm |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1. Quản lý dự án & Git/GitHub Projects | **3** | **4** | 3 | 3 | 3 | 3 | `1.1.1`, `1.1.2`, `1.4.3` |
| 2. Phân tích nghiệp vụ & UI/UX | **3** | 3 | **4** | 3 | 3 | 3 | `1.1.1`, `1.2.3`, `1.2.4` |
| 3. Backend & RESTful API | **4** | 3 | 2 | **4** | 3 | 2 | `1.2.1`, `1.3.1` |
| 4. Cơ sở dữ liệu (MySQL/PostgreSQL) | **4** | 3 | 3 | **4** | 3 | 2 | `1.2.2`, `1.3.1` |
| 5. Frontend Web & Giao diện Kiosk | **4** | 2 | 3 | 3 | **4** | 2 | `1.3.3`, `1.3.4`, `1.3.6` |
| 6. AI Nhận dạng khuôn mặt & Liveness | **4** | 2 | 1 | **3** | 2 | 1 | `1.3.2`, `1.3.5` |
| 7. Phần cứng & Cảm biến vân tay | **4** | 2 | 1 | 2 | **3** | 2 | `1.1.3`, `1.3.2`, `1.3.4` |
| 8. Kiểm thử & Đảm bảo chất lượng (FAR/FRR) | **4** | 3 | 3 | 3 | 3 | **4** | `1.4.1`, `1.4.2`, `1.3.5` |

---

### 2.2. Danh sách Khoảng trống kỹ năng (Skill Gap) & Biện pháp khắc phục

| Mã Gap | Kỹ năng còn thiếu & Gói WBS ảnh hưởng | Chênh lệch (`Yêu cầu vs. Thực tế`) | Rủi ro liên quan (`Risk Register`) | Biện pháp bù đắp & Đào tạo cụ thể |
| :---: | :--- | :---: | :--- | :--- |
| **GAP-01** | **AI Liveness Detection & Tinh chỉnh ngưỡng FAR/FRR** (`1.3.2`, `1.3.5`) | Yêu cầu **4** vs. Hiển **3** *(-1 bậc)* | `R-01` (ánh sáng/góc nghiêng), `R-04` (giả mạo ảnh tĩnh) | - Sử dụng mô hình tiền huấn luyện (`InsightFace` / `face_recognition`) + OpenCV EAR nháy mắt thay vì tự huấn luyện lại.<br>- Trích **4 h tự học/thử nghiệm trước (Spike)** ở `1.1.3`/`1.3.2` trước khi ghép vào luồng Kiosk. |
| **GAP-02** | **Tích hợp phần cứng cảm biến vân tay AS608/R307 (USB-TTL / Serial)** (`1.1.3`, `1.3.2`, `1.3.4`) | Yêu cầu **4** vs. Thiện **3** *(-1 bậc)* | `R-02` (lỗi driver COM/USB, tay ướt/khô) | - Test tương thích driver ngay từ gói `1.1.3` (Tuần 1–2).<br>- Chuẩn hóa module đọc vân tay bằng thư viện `PyFingerprint`/SDK và thiết kế sẵn chế độ **xác thực dự phòng (Khuôn mặt + MSSV)** theo `R-02`. |
| **GAP-03** | **Đo lường chỉ số sinh trắc FAR/FRR cho QA** (`1.3.5`, `1.4.1`) | Yêu cầu **3** (AI metric) vs. Hà **1** *(chưa có kinh nghiệm AI)* | `R-11` (thiếu dữ liệu đánh giá khách quan) | - Hiển viết script tự động xuất điểm tương đồng (`similarity score`) ra file CSV.<br>- Tổ chức buổi hướng dẫn **2 h Pair Work** giữa Hiển và Hà để Hà trực tiếp chạy đo FAR/FRR trên tập 10–15 tình nguyện viên. |
| **GAP-04** | **Triển khai HTTPS (SSL/TLS) & CORS cho WebRTC Camera** (`1.4.2`) | Yêu cầu **4** vs. Hiển/Thiện **2–3** *(-1 bậc)* | `R-06` (trình duyệt chặn Camera nếu thiếu HTTPS) | - Thực hành cấu hình Nginx + Let's Encrypt trên môi trường thử nghiệm từ cuối GĐ 3.<br>- Luôn chuẩn bị kịch bản Demo dự phòng qua `Docker Localhost / LAN` (`http://localhost`). |

---

### 2.3. Danh sách Điểm nghẽn đơn điểm (Single Point of Failure – SPOF)

Theo File `01` (Mục 2.3) và bảng Skill Matrix, các đầu việc chỉ có **01 thành viên** đủ năng lực dẫn dắt nếu không có dự phòng:

| Mã SPOF | Đầu việc / Gói WBS trọng yếu | Nhân sự đơn điểm | Mức độ rủi ro | Người dự phòng (`Backup`) & Biện pháp giảm thiểu |
| :---: | :--- | :--- | :---: | :--- |
| **SPOF-01** | **AI Nhận dạng khuôn mặt & Liveness** (`1.3.2`, `1.3.5`) | **Lê Thành Hiển** (`AI = 3`, các TV khác `<= 2`) | **Cao** | - **Backup:** **Trần Đức Thiện** (`AI = 2`, `Backend = 3`).<br>- **Giảm thiểu:** Tách AI thành microservice/module Python độc lập với giao diện REST rõ ràng; code walkthrough cuối mỗi tuần để Thiện nắm được cấu trúc hàm inference. |
| **SPOF-02** | **Tích hợp Cảm biến vân tay (AS608/R307)** (`1.1.3`, `1.3.2`, `1.3.4`) | **Trần Đức Thiện** (`Phần cứng = 3`, các TV khác `<= 2`) | **Cao** | - **Backup:** **Lê Thành Hiển** (`Phần cứng = 2`, `Backend = 4`) & **Ngọ Thị Thu Hà** (`Phần cứng = 2`).<br>- **Giảm thiểu:** Áp dụng **Pair Work** giữa Thiện – Hiển ở gói `1.3.2`; viết tài liệu hướng dẫn cắm cổng COM/driver ngay tại `1.1.3`. |
| **SPOF-03** | **Backend Core API & CSDL** (`1.2.2`, `1.3.1`) | **Lê Thành Hiển** (`Backend/DB = 4`) | **Trung bình – Cao** | - **Backup:** **Nguyễn Gia Tăng** (`Backend = 3, DB = 3`) và **Trần Đức Thiện** (`Backend = 3, DB = 3`).<br>- **Giảm thiểu:** Đóng băng Swagger API và script SQL ở GĐ 2; PM (`Tăng`) trực tiếp tham gia chia sẻ nhóm API CRUD danh mục & Import Excel (`1.3.1`). |
| **SPOF-04** | **Kiểm thử hệ thống & Test Plan/Case** (`1.4.1`) | **Ngọ Thị Thu Hà** (`QA = 4`) | **Trung bình** | - **Backup:** **Nguyễn Gia Tăng** (`QA = 3`) & **Đinh Phúc Đông** (`QA = 3`).<br>- **Giảm thiểu:** Tăng & Đông tham gia chuẩn bị dữ liệu Excel đầu vào và chạy kiểm thử UAT theo kịch bản có sẵn. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách (Đối Chiếu File `01` & File `02`)

| Trục đánh giá | Hiện trạng & Nhu cầu từ File `01` và File `02` | Đánh giá tính khả thi | Phương án thay thế miễn phí / dự phòng |
| :--- | :--- | :--- | :--- |
| **1. Dữ liệu NCKH** | Bộ mẫu khuôn mặt & vân tay nội bộ từ **10–15 tình nguyện viên** (~100–150 MB) + file Excel danh mục SV/lớp HP giả lập. | **Khả thi 100%:** Dùng mô hình pre-trained (`InsightFace`/`FaceNet`), không phải tự huấn luyện từ đầu nên không cần hàng nghìn ảnh gán nhãn. Quỹ thời gian thu mẫu chỉ ~`6–7 h`. | Nếu thiếu tình nguyện viên trực tiếp, dùng thêm ảnh thử nghiệm của 5 thành viên dưới nhiều góc/ánh sáng khác nhau kết hợp dữ liệu test công khai hợp lệ (LFW subset). |
| **2. Phần cứng & Compute** | 5 Laptop cá nhân sẵn có (Core i5/Ryzen 5+, RAM 8–16 GB), Webcam Laptop 720p + 01 Webcam USB dự phòng (`350.000 đ`) + 01 Cảm biến AS608/R307 (`250.000 đ`). | **Khả thi 100%:** Inference từng sinh viên tuần tự tại Kiosk chạy tốt trên CPU laptop (`< 1s/lượt`), không cần mua GPU rời. | Tận dụng Webcam tích hợp laptop (`0 đ`), mượn cảm biến từ Lab trường nếu có (`0 đ`), dùng Google Colab/Kaggle (GPU T4 miễn phí) nếu cần benchmark hàng loạt. |
| **3. Phần mềm & Hạ tầng** | 100% công cụ mã nguồn mở/miễn phí (Python, OpenCV, InsightFace, React, MySQL/PostgreSQL, Docker, GitHub, Vercel, Let's Encrypt). Dự toán VPS 2 tháng: `300.000 đ`. | **Khả thi 100%:** Không phát sinh phí bản quyền phần mềm hay phí LLM/API bên thứ ba. | Dùng **Vercel/Netlify (Free)** cho Frontend; **Docker Localhost + mạng LAN / Ngrok** cho Backend & Kiosk khi Demo nếu không thuê VPS (`0 đ` chi phí Server). |
| **4. Ngân sách trực tiếp** | Tổng trực tiếp (File `02` Mục 4.1): **1.050.000 VNĐ** + dự phòng 15% (`157.500 VNĐ`) = **1.207.500 VNĐ** (~`241.500 VNĐ/người`). | **Khả thi với sinh viên:** Nếu tận dụng Webcam laptop & chạy LAN, chi phí thực chi tối ưu chỉ còn **~400.000 VNĐ** (~`80.000 VNĐ/người`). | Chia đều quỹ nhóm; ưu tiên trang bị sớm cảm biến vân tay AS608/R307 (`250.000 đ`) ngay từ Tuần 1–2 (`1.1.3`). |

---

## 4. Kế Hoạch Cân Bằng Tải (Resource Leveling & Smoothing) & Phương Án Hỗ Trợ

### 4.1. Các biện pháp cân bằng tải giữa các thành viên

Giữ nguyên tổng nỗ lực Baseline của 16 gói từ File `02` là **326.00 h** (không cắt giảm chức năng `Must-have`), áp dụng 3 kỹ thuật sau:

1. **Điều chuyển tải theo đúng gợi ý Backup của File `01` & File `02` (Resource Smoothing):**
   - **PM (`Nguyễn Gia Tăng`) hỗ trợ Dev 1 (`Lê Thành Hiển`):** Chia sẻ **10 h** phần Backend API quản lý danh mục & Import Excel (`1.3.1`), **2 h** review đặc tả API (`1.2.1`) và **6 h** điều phối giao diện/nghiệp vụ Admin (`1.3.3`, `1.3.4`), đồng thời giảm tải GĐ 1 của PM từ `14 h` xuống `10 h` bằng cách chuyển `4 h` hoàn thiện WBS/RACI/Rủi ro (`1.1.2`) sang đầu Tuần 2 (GĐ 2 — khớp ngày đóng `#16` là `2026-12-08`).
   - **BA (`Đinh Phúc Đông`) hỗ trợ Dev 2 (`Trần Đức Thiện`):** Tiếp nhận **19 h** hỗ trợ giao diện tĩnh Web SV/GV, template báo cáo Excel/PDF và màn hình quản trị Admin (`1.3.3`, `1.3.4`), **3 h** chuẩn hóa dữ liệu Import Excel (`1.3.1`), đồng thời giảm tải GĐ 2 của BA từ `24 h` xuống `16 h` để đạt mức tối ưu.
   - **QA (`Ngọ Thị Thu Hà`) thực hiện Early QA (Fast-tracking có kiểm soát):** Chuyển phần lập Test Plan khung & bộ Test Case (`1.4.1`) sang chạy song song từ cuối GĐ 1 (`1 h`), GĐ 2 (`11 h`) và GĐ 3 (`10 h`); trực tiếp phụ trách thu thập/gán nhãn bộ mẫu 10–15 sinh viên (`7 h` ở `1.3.2`) và kịch bản đo FAR/FRR (`4 h` ở GĐ 3 + `5 h` ở GĐ 4 của `1.3.5`).
2. **Resource Leveling (Giãn tiến độ sang GĐ 4 cho các gói tùy chọn):**
   - Đẩy phần triển khai kỹ thuật của **`1.3.5` (*Should-have* – 19 h)** (`15 h` cuối) và toàn bộ **`1.3.6` (*Could-have* – 12 h)** từ GĐ 3 sang **tuần đầu GĐ 4** (chỉ thực hiện sau khi các gói Must-have `1.3.1`–`1.3.4` đã thông suốt).
   - Khởi động sớm phần thiết kế kiến trúc (`1.2.1`, `4 h`) cuối Tuần 1 và khởi tạo khung Backend (`1.3.1`, `6 h`) cuối Tuần 3 (GĐ 2) để san phẳng đỉnh tải GĐ 3.
3. **Đồng bộ dứt điểm mâu thuẫn phân công trên GitHub Projects (`C10` trong File `04`):**
   - Chốt thống nhất vai trò giữa `04_raci` + File `01` + File `02` và cập nhật lại `Assignees` trên Issues `#1`–`#16` ở Mục `4.5`: **Hiển** chủ trì CSDL, Backend API & AI (`#13`, `#14`, `#1`, `#2`, `#5`, `#8`); **Thiện** chủ trì Phần cứng vân tay & Frontend Web/Kiosk (`#12`, `#2`, `#3`, `#4`, `#6`).

---

### 4.2. Bảng phân bổ giờ công chi tiết 16 gói WBS sau cân bằng tải (Tổng = `326.00 h`)

| Mã WBS | `E` (h) | GĐ 1 (1t) | GĐ 2 (2t) | GĐ 3 (3t) | GĐ 4 (2t) | Phân công giờ công chi tiết sau điều chỉnh (Tổng = `E`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | **14.0** | 14.0 | — | — | — | Tăng (8.0), Đông (6.0) |
| `1.1.2` | **16.0** | 10.0 | 6.0 | — | — | **GĐ1:** Hà (6.0), Tăng (2.0), Đông (2.0) \| **GĐ2 (đầu Tuần 2):** Tăng (4.0), Đông (2.0) |
| `1.1.3` | **13.0** | 13.0 | — | — | — | Hiển (6.5), Thiện (6.5) |
| `1.2.1` | **16.0** | 4.0 | 12.0 | — | — | **GĐ1:** Hiển (2.0), Thiện (2.0) \| **GĐ2:** Hiển (6.0), Thiện (2.0), Tăng (2.0), Đông (2.0) |
| `1.2.2` | **12.0** | — | 12.0 | — | — | **GĐ2:** Hiển (8.0), Đông (2.0), Thiện (2.0) |
| `1.2.3` | **14.0** | — | 14.0 | — | — | **GĐ2:** Đông (6.0), Thiện (6.0), Tăng (2.0) |
| `1.2.4` | **15.0** | — | 15.0 | — | — | **GĐ2:** Thiện (5.0), Đông (4.0), Tăng (4.0), Hà (2.0) |
| `1.3.1` | **29.0** | — | 6.0 | 23.0 | — | **GĐ2:** Hiển (4.0), Tăng (2.0) \| **GĐ3:** Hiển (12.0), Tăng (8.0), Đông (3.0) |
| `1.3.2` | **36.0** | — | — | 36.0 | — | **GĐ3:** Hiển (15.0 – AI/API), Thiện (14.0 – Cảm biến/Webcam), Hà (7.0 – Mẫu 10–15 SV) |
| `1.3.3` | **27.0** | — | — | 27.0 | — | **GĐ3:** Đông (11.0 – UI tĩnh/Excel-PDF), Thiện (10.0 – Logic/State), Tăng (6.0) |
| `1.3.4` | **31.0** | — | — | 31.0 | — | **GĐ3:** Thiện (10.0), Đông (8.0), Hiển (7.0), Tăng (6.0) |
| `1.3.5` | **19.0** | — | — | 4.0 | 15.0 | **GĐ3:** Hà (4.0) \| **GĐ4:** Hiển (10.0), Hà (5.0) *(Leveling sang GĐ 4)* |
| `1.3.6` | **12.0** | — | — | — | 12.0 | **GĐ4:** Thiện (6.0), Hiển (4.0), Đông (2.0) *(Leveling sang GĐ 4)* |
| `1.4.1` | **27.0** | 1.0 | 11.0 | 10.0 | 5.0 | **GĐ1:** Hà (1.0) \| **GĐ2:** Hà (11.0) \| **GĐ3:** Hà (10.0) \| **GĐ4:** Hiển (2.0), Thiện (2.0), Hà (1.0) |
| `1.4.2` | **21.0** | — | — | — | 21.0 | **GĐ4:** Thiện (7.0), Hiển (5.0), Tăng (5.0), Hà (4.0) |
| `1.4.3` | **24.0** | — | — | 3.0 | 21.0 | **GĐ3:** Tăng (3.0) \| **GĐ4:** Tăng (10.0), Đông (7.0), Hà (3.0), Thiện (1.0) |
| **Tổng** | **326.0** | **42.0** | **76.0** | **134.0** | **74.0** | **Tổng giờ công khớp 100% Baseline File `02`: 326.00 h** |

---

### 4.3. Kết quả Utilization (%) Sau điều chỉnh, So sánh Trước – Sau & Biểu đồ Utilization

#### Bảng A: Chi tiết Utilization (%) từng thành viên theo từng giai đoạn sau cân bằng tải

| Thành viên | GĐ 1 (`Demand / Cap`) | GĐ 2 (`Demand / Cap`) | GĐ 3 (`Demand / Cap`) | GĐ 4 (`Demand / Cap`) | Tổng (`Demand / Cap`) | Trạng thái toàn dự án |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Nguyễn Gia Tăng (PM)** | 10.0 / 12.0 (**83.3%**) | 14.0 / 24.0 (**58.3%**) | 23.0 / 36.0 (**63.9%**) | 15.0 / 24.0 (**62.5%**) | 62.0 / 96.0 (**64.6%**) | **Tối ưu (`60%–85%`)** |
| **Đinh Phúc Đông (BA)** | 8.0 / 10.5 (**76.2%**) | 16.0 / 21.0 (**76.2%**) | 22.0 / 31.5 (**69.8%**) | 9.0 / 21.0 (**42.9%**) | 55.0 / 84.0 (**65.5%**) | **Tối ưu (`60%–85%`)** |
| **Lê Thành Hiển (Dev 1)** | 8.5 / 13.5 (**63.0%**) | 18.0 / 27.0 (**66.7%**) | 34.0 / 40.5 (**84.0%**) | 21.0 / 27.0 (**77.8%**) | 81.5 / 108.0 (**75.5%**) | **Tối ưu (`60%–85%`)** |
| **Trần Đức Thiện (Dev 2)** | 8.5 / 13.5 (**63.0%**) | 15.0 / 27.0 (**55.6%**) | 34.0 / 40.5 (**84.0%**) | 16.0 / 27.0 (**59.3%**) | 73.5 / 108.0 (**68.1%**) | **Tối ưu (`60%–85%`)** |
| **Ngọ Thị Thu Hà (QA)** | 7.0 / 10.5 (**66.7%**) | 13.0 / 21.0 (**61.9%**) | 21.0 / 31.5 (**66.7%**) | 13.0 / 21.0 (**61.9%**) | 54.0 / 84.0 (**64.3%**) | **Tối ưu (`60%–85%`)** |
| **Tổng cả nhóm** | **42.0 / 60.0 (70.0%)** | **76.0 / 120.0 (63.3%)** | **134.0 / 180.0 (74.4%)** | **74.0 / 120.0 (61.7%)** | **326.0 / 480.0 (67.9%)** | **0 điểm quá tải (`> 85%`)** |

#### Bảng B: Bảng so sánh tổng hợp Trước – Sau cân bằng tải

| Chỉ số đánh giá | Trước điều chỉnh (File `02`) | Sau điều chỉnh | Mục tiêu chuẩn (C10) | Kết quả |
| :--- | :---: | :---: | :---: | :---: |
| **Nguyễn Gia Tăng (PM)** | 31.3% *(Dư tải; GĐ 1: 116.7%)* | **64.6%** *(Tối ưu; Đỉnh: 83.3%)* | 60% – 85% | **Đạt** |
| **Đinh Phúc Đông (BA)** | 45.2% *(Dư tải; GĐ 2: 114.3%)* | **65.5%** *(Tối ưu; Đỉnh: 76.2%)* | 60% – 85% | **Đạt** |
| **Lê Thành Hiển (Dev 1)** | 114.4% *(Quá tải; GĐ 3: 195.1%)* | **75.5%** *(Tối ưu; Đỉnh: 84.0%)* | 60% – 85% | **Đạt** |
| **Trần Đức Thiện (Dev 2)** | 91.2% *(Cận biên; GĐ 3: 175.3%)* | **68.1%** *(Tối ưu; Đỉnh: 84.0%)* | 60% – 85% | **Đạt** |
| **Ngọ Thị Thu Hà (QA)** | 42.9% *(Dư tải; GĐ 4: 123.8%)* | **64.3%** *(Tối ưu; Đỉnh: 66.7%)* | 60% – 85% | **Đạt** |
| **Số giai đoạn-người bị `> 100%`** | **5 điểm quá tải cục bộ** | **0 điểm** *(cao nhất chỉ `84.0%`)* | 0 | **Xử lý 100%** |
| **Chênh lệch `Max – Min Utilization %`** | **83.1%** *(114.4% – 31.3%)* | **11.2%** *(75.5% – 64.3%)* | `<= 20%` | **Đạt (`11.2% <= 20%`)** |
| **Tổng tải nếu dùng hết 15% Dự phòng (`+48.90 h`)** | `374.90 / 480.0 = 78.1%` *(nhưng Dev 1 vỡ tải)* | **374.90 / 480.0 = 78.1%** *(phân bổ đều)* | `<= 85%` | **An toàn toàn nhóm** |

#### Biểu đồ Utilization (%) Trước và Sau cân bằng tải

```mermaid
xychart-beta
    title "So sanh Utilization (%) Truoc (cot 1) va Sau (cot 2) can bang tai"
    x-axis ["Tang (PM)", "Dong (BA)", "Hien (Dev1)", "Thien (Dev2)", "Ha (QA)"]
    y-axis "Utilization (%)" 0 --> 125
    bar [31.3, 45.2, 114.4, 91.2, 42.9]
    bar [64.6, 65.5, 75.5, 68.1, 64.3]
```

*Biểu đồ trực quan theo ngưỡng chuẩn (Tối ưu: `60% – 85%`, Cận biên: `86% – 100%`, Quá tải: `> 100%`):*

```text
Thành viên      | Trước điều chỉnh (File 02)                        | Sau điều chỉnh (Cân bằng tải)
----------------+---------------------------------------------------+-----------------------------------------
Tăng (PM)       | ██████░░░░░░░░░░░░░░  31.3% (GĐ1: 116.7%)         | █████████████░░░░░░░  64.6% (Tối ưu)
Đông (BA)       | █████████░░░░░░░░░░░  45.2% (GĐ2: 114.3%)         | █████████████░░░░░░░  65.5% (Tối ưu)
Hiển (Dev 1)    | ███████████████████████  114.4% (QUÁ TẢI!)        | ███████████████░░░░░  75.5% (Tối ưu)
Thiện (Dev 2)   | ██████████████████░░   91.2% (GĐ3: 175.3%!)       | ██████████████░░░░░░  68.1% (Tối ưu)
Hà (QA)         | █████████░░░░░░░░░░░  42.9% (GĐ4: 123.8%!)        | █████████████░░░░░░░  64.3% (Tối ưu)
```

---

### 4.4. Phương án đào tạo, hỗ trợ và phân công lại khi quá tải

| Tình huống / Đối tượng | Phương án đào tạo (`Training / Spike`) | Phương án hỗ trợ (`Support / Pair Work`) | Cơ chế phân công lại khi quá tải thực tế (`Reallocation Trigger`) |
| :--- | :--- | :--- | :--- |
| **Backend, AI khuôn mặt & Liveness (`1.3.1`, `1.3.2`, `1.3.5` – Hiển)** | Dành **4 h Spike** ở cuối GĐ 1 / đầu GĐ 3 đọc tài liệu `InsightFace` và `MediaPipe EAR` để chốt thư viện nhanh. | **PM (`Tăng`)** gánh 10 h Backend CRUD/Import Excel (`1.3.1`); **QA (`Hà`)** hỗ trợ thu mẫu & đo FAR/FRR (`1.3.2`, `1.3.5`). | Nếu `Utilization > 85%` hoặc Issue `#1`/`#2` kẹt `In Progress > 5 ngày`: chuyển tiếp phần API xuất báo cáo sang Thiện hoặc đóng băng `1.3.5` theo MoSCoW. |
| **Cảm biến vân tay & Frontend Kiosk (`1.3.2`, `1.3.3`, `1.3.4` – Thiện)** | Tự học giao thức USB-TTL/Serial (`PyFingerprint`/SDK) ngay từ gói `1.1.3` (Tuần 1), viết hướng dẫn cắm cổng COM chuẩn cho nhóm. | **BA (`Đông`)** gánh 19 h UI tĩnh, biểu mẫu Admin & template xuất Excel/PDF (`1.3.3`, `1.3.4`); **Hiển** Pair Work ghép API Kiosk. | Nếu lỗi phần cứng kéo dài > 2 ngày: kích hoạt cơ chế **Khuôn mặt + MSSV** theo `R-02` và tạm hoãn `1.3.6` (*Could-have*). |
| **Kiểm thử & Đo lường sinh trắc (`1.4.1`, `1.4.2` – Hà)** | **Hiển** hướng dẫn trực tiếp **2 h** cho Hà về cách xuất log điểm tương đồng (`similarity score`) và công thức tính FAR/FRR. | **Early QA** từ GĐ 2; **Tăng (PM)** và **Đông (BA)** hỗ trợ chuẩn bị file Excel dữ liệu mẫu và kiểm thử UAT. | Nếu số lỗi mở đồng thời > 10 bugs ở Tuần 7: PM điều động Đông và Tăng tham gia kiểm thử hồi quy giao diện. |
| **Biến động lịch thi / sự cố cá nhân (`R-08`)** | Lưu trữ đặc tả Swagger API (`1.2.1`) và script Docker/Local Dev chuẩn hóa để thành viên Backup tiếp nhận việc ngay trong ngày. | Họp rà soát tiến độ 2 lần/tuần (thứ 4 & Chủ nhật) theo biên bản họp nhóm. | Thành viên nào có tuần thực tế vượt **100% Capacity** sẽ được PM kích hoạt **Resource Leveling** (dịch `1.3.5`, `1.3.6`) hoặc chuyển task sang thành viên có tải `< 70%`. |

---

### 4.5. Bảng đồng bộ `Estimate` (PERT) và `Start Date` / `Target Date` lên GitHub Projects

Bảng dưới đây dùng để cập nhật đồng bộ trường `Assignees`, `Estimate` (theo `E` của File `02`) và `Start Date` / `Target Date` (sau Resource Leveling trên khung 8 tuần) cho 16 GitHub Issues trên Board **`Quản lý nhiệm vụ`** (`https://github.com/users/nguyengiatang/projects/5`):

| Issue | Mã WBS | Đầu việc tóm tắt | Assignees sau cân bằng | Estimate (`E`) | Start Date | Target Date | Ghi chú đồng bộ & Trạng thái (`2026-12-09`) |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| `#15` | `1.1.1` | Hồ sơ khởi tạo, phạm vi, SRS & chốt baseline | Tăng, Đông | **14.0 h** | `2026-11-30` | `2026-12-04` | `Done` — khớp Baseline File `02` |
| `#16` | `1.1.2` | WBS, kế hoạch tiến độ, RACI, chi phí & rủi ro | Hà, Tăng, Đông | **16.0 h** | `2026-12-02` | `2026-12-08` | `Done` — hoàn thiện đầu Tuần 2 |
| `#12` | `1.1.3` | Môi trường Local Dev & chuẩn bị phần cứng | Hiển, Thiện | **13.0 h** | `2026-12-05` | `2026-12-10` | `In Progress` — test sớm driver vân tay & AI |
| `#13` | `1.2.1` | Kiến trúc Client–Server + Edge, API, JWT/RBAC | Hiển, Thiện, Tăng, Đông | **16.0 h** | `2026-12-06` | `2026-12-14` | `In Progress` — trả chủ trì kiến trúc/API về Hiển (Dev 1) |
| `#14` | `1.2.2` | Thiết kế CSDL quan hệ MySQL/PostgreSQL | Hiển, Đông, Thiện | **12.0 h** | `2026-12-07` | `2026-12-15` | `In Progress` — trả chủ trì DB về Hiển (Dev 1) |
| `#10` | `1.2.3` | Thiết kế luồng & UI Web Sinh viên – Giảng viên | Đông, Thiện, Tăng | **14.0 h** | `2026-12-10` | `2026-12-17` | `To Do` — BA + Dev 2 thiết kế Wireframe/UI |
| `#11` | `1.2.4` | Thiết kế luồng & UI Admin/Giáo vụ – Kiosk | Đông, Thiện, Tăng, Hà | **15.0 h** | `2026-12-12` | `2026-12-20` | `To Do` — bổ sung Hà review tính khả kiểm Kiosk |
| `#1` | `1.3.1` | Backend, JWT/RBAC, CSDL & API + Import Excel | Hiển, Tăng, Đông | **29.0 h** | `2026-12-18` | `2027-01-02` | `Backlog` — PM (Tăng) gánh 10 h API danh mục & Excel |
| `#2` | `1.3.2` | AI khuôn mặt, Webcam/vân tay & Enrollment | Hiển, Thiện, Hà | **36.0 h** | `2026-12-21` | `2027-01-06` | `Backlog` — Pair Work Hiển/Thiện + Hà thu mẫu 10–15 SV |
| `#3` | `1.3.3` | Giao diện & chức năng Web Sinh viên – Giảng viên | Đông, Thiện, Tăng | **27.0 h** | `2026-12-26` | `2027-01-08` | `Backlog` — BA (Đông) hỗ trợ 11 h UI tĩnh/Excel-PDF |
| `#4` | `1.3.4` | Giao diện Admin/Giáo vụ & Kiosk xác thực kép | Thiện, Đông, Hiển, Tăng | **31.0 h** | `2026-12-29` | `2027-01-10` | `Backlog` — Đông hỗ trợ 8 h form Admin, Tăng hỗ trợ 6 h |
| `#5` | `1.3.5` | *[Should]* Liveness Detection, Real-time & FAR/FRR | Hiển, Hà | **19.0 h** | `2027-01-08` | `2027-01-17` | `Backlog` — **Resource Leveling** giãn sang đầu GĐ 4 |
| `#6` | `1.3.6` | *[Could]* Đơn xin nghỉ / phản hồi sai sót trực tuyến | Thiện, Hiển, Đông | **12.0 h** | `2027-01-11` | `2027-01-18` | `Backlog` — **Resource Leveling** giãn sang GĐ 4 |
| `#7` | `1.4.1` | Test Plan/Case, kiểm thử API/UI/sinh trắc & sửa lỗi | Hà, Hiển, Thiện | **27.0 h** | `2026-12-06` | `2027-01-20` | `Backlog` — **Early QA** chạy xuyên suốt GĐ 1–4 |
| `#8` | `1.4.2` | Kiểm thử E2E & triển khai VPS/Cloud (HTTPS, CORS) | Thiện, Hiển, Tăng, Hà | **21.0 h** | `2027-01-16` | `2027-01-22` | `Backlog` — cấu hình HTTPS WebRTC hoặc LAN dự phòng |
| `#9` | `1.4.3` | Hướng dẫn Demo, báo cáo, Slide, Video & PR | Tăng, Đông, Hà, Thiện | **24.0 h** | `2027-01-09` | `2027-01-24` | `Backlog` — khởi tạo khung báo cáo từ cuối GĐ 3 |

---

## 5. Checklist Các Mục Cần Làm & Sản Phẩm Bàn Giao (File `03`)

| STT | Mục công việc / Sản phẩm bàn giao | Trạng thái | Đối chiếu hoàn thành |
| :-: | :--- | :---: | :--- |
| **1** | Tổng hợp nhu cầu nguồn lực (**Demand**) từ bảng PERT của File `02` (`326.00 h`) | [x] | Mục `1.2` |
| **2** | Đối chiếu với năng lực hiện có (**Capacity**) từ File `01` (`480.0 h` trong 8 tuần, `FF = 0.75`) | [x] | Mục `1.1`, `1.3` |
| **3** | Tính toán chính xác `Utilization = (Demand / Capacity) × 100%` & lập **Biểu đồ Utilization** | [x] | Mục `1.3`, `4.3` & Biểu đồ Utilization |
| **4** | Phân tích **Skill Gap** (đối chiếu Skill Matrix 8 nhóm kỹ năng trong File `01`, chỉ ra `GAP-01`–`GAP-04`) | [x] | Mục `2.1`, `2.2` |
| **5** | Xác định **SPOF** (4 điểm nghẽn đơn điểm `SPOF-01`–`SPOF-04` kèm người `Backup`) | [x] | Mục `2.3` |
| **6** | Đánh giá tính khả thi dữ liệu, phần cứng/Cloud & ngân sách dự kiến (`1.050.000`–`1.207.500 VNĐ`) | [x] | Mục `3` |
| **7** | Đề xuất **Kế hoạch cân bằng tải** (xóa hết quá tải, giữ mọi thành viên `64.3%–75.5%`, `Max–Min = 11.2%`) | [x] | Mục `4.1`, `4.2`, `4.3` |
| **8** | Đề xuất phương án **đào tạo (Spike), hỗ trợ (Pair Work) & phân công lại khi quá tải** | [x] | Mục `4.4` |
| **9** | Bảng đồng bộ `Assignees`, `Estimate` (`E`) & `Start/Target Date` lên **GitHub Projects** (`C13`) | [x] | Mục `4.5` |

# 1. Quan Hệ Phụ Thuộc Và Thời Lượng Công Việc

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện:** Lê Thành Hiển (`2451160774` – Dev 1 / Backend & AI)
- **Nhiệm vụ:** Bài thực hành 04 – Lịch biểu và đường găng (`04-lich-bieu-va-duong-gang`) — Tổng hợp **Bước 1** và **Bước 2**
- **Kho Fork (URL):** https://github.com/nguyengiatang/project-qldacnttt
- **Nhánh làm bài:** `nhom03-66httt1`
- **GitHub Project (URL):** https://github.com/users/nguyengiatang/projects/5 (`Quản lý nhiệm vụ`)
- **Ngày bắt đầu dự án (Ngày 0):** `2026-11-30` (Thứ Hai, Tuần 1)
- **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `2027-01-24` (Chủ Nhật, hết Tuần 8 — **Tổng số ngày lịch: `56` ngày**)
- **Tài liệu đối chiếu đầu vào từ TH1–TH3:**
  - TH1: [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) (16 gói WBS Cấp 3: `1.1.1` – `1.4.3`, 100% In-Scope)
  - TH2: [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md) & [H2_anh_xa_pham_vi_github_projects.md](../../../docs/02_ke_hoach/H2_anh_xa_pham_vi_github_projects.md) (16 GitHub Issues `#1`–`#16` khớp 1–1 WBS Cấp 3)
  - TH3: [01_co_cau_va_nang_luc_nguon_luc.md](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md) (`Available Hours`, `Focus Factor = 0.75`, lịch thi)
  - TH3: [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) (Effort kỳ vọng $E$ và độ lệch chuẩn $\sigma_E$, tổng `326.00 h`)
  - TH3: [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) (Phân công sau cân bằng tải `64.3%–75.5%` và khung 8 tuần)

> **Quy ước thống nhất toàn Bài thực hành 04:**
> Sử dụng thống nhất đơn vị **NGÀY LỊCH**, mốc khởi đầu tại **Ngày 0 (`2026-11-30`)**. Làm tròn lên số nguyên ngày cho $D$ (`⌈ D_tuần × 7 ⌉`); giữ **2 chữ số thập phân** cho $E$, $D_{\text{tuần}}$, $\sigma_E$, $\sigma_D$, $\sigma_{\text{CP}}$ và $Z$. Tuyệt đối **không** lấy Effort $E$ chia cho 8 giờ/ngày như nhân sự toàn thời gian.

---

## BƯỚC 1 — Thiết Lập Quy Ước Lịch Và Quy Đổi Effort → Duration

### 1.1. Khai báo khung lịch dự án và các tuần thi / tuần bận

Dự án triển khai trong khung thời gian **8 tuần (`56` ngày lịch)** từ `30/11/2026` đến `24/01/2027`, gắn với 4 giai đoạn (Milestones `M1`–`M4`) của nhánh WBS Cấp 2. Dựa trên TH3 (`01_co_cau_va_nang_luc_nguon_luc.md` Mục `3.1`–`3.2`), nhóm khấu trừ lịch học chính khóa và việc riêng (`20 h/tuần/TV`), áp dụng **`Focus Factor = 0.75`** cho tuần bình thường và giảm xuống **`Focus Factor = 0.50`** *(giảm 1/3 công suất)* ở **2 tuần thi giữa kỳ và cuối kỳ / bảo vệ** để phản ánh đúng rủi ro `R-08` (trùng lịch thi).

| Giai đoạn / Tuần | Khoảng thời gian (từ ngày – đến ngày) | Mốc ngày lịch | Trạng thái (Bình thường / Tuần thi / Nghỉ lễ) | Quỹ giờ khả dụng TB/tuần/TV | Tổng quỹ giờ nhóm/tuần | Ghi chú tác động |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Tuần 1 – Tuần 2** (`GĐ 1` & đầu `GĐ 2`) | `30/11/2026 – 13/12/2026` | Ngày `0 – 13` | **Bình thường** (`FF = 0.75`) | **12.00 h/tuần** | **60.00 h/tuần** | Khởi tạo phạm vi, WBS, thiết lập phần cứng & thiết kế kiến trúc |
| **Tuần 3** (cuối `GĐ 2`) | `14/12/2026 – 20/12/2026` | Ngày `14 – 20` | **Tuần thi giữa kỳ** (`FF = 0.50`) | **8.00 h/tuần** | **40.00 h/tuần** | Giảm 1/3 công suất, giãn Duration cho `1.2.1`, `1.2.2`, `1.2.3`, `1.2.4` |
| **Tuần 4 – Tuần 7** (`GĐ 3` & đầu `GĐ 4`) | `21/12/2026 – 17/01/2027` | Ngày `21 – 48` | **Bình thường** (`FF = 0.75`) | **12.00 h/tuần** | **60.00 h/tuần** | Giai đoạn lõi: Backend, AI khuôn mặt, cảm biến vân tay, Web/Kiosk & kiểm thử |
| **Tuần 8** (cuối `GĐ 4`) | `18/01/2027 – 24/01/2027` | Ngày `49 – 55` | **Tuần thi / Bảo vệ** (`FF = 0.50`) | **8.00 h/tuần** | **40.00 h/tuần** | Giảm 1/3 công suất cá nhân; tập trung chốt E2E, báo cáo, Slide, Video & PR |

#### Quỹ giờ khả dụng chuẩn theo từng thành viên (kế thừa TH3 File `01` Mục `3.2`)

| STT | Thành viên | Vai trò | Giờ rảnh ròng/tuần (h) | Tuần bình thường (`FF = 0.75`) | Tuần thi (`FF = 0.50`) | Tổng quỹ 8 tuần (đã trừ 2 tuần thi) |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **Nguyễn Gia Tăng** (`@nguyengiatang`) | PM | 16.00 | **12.00 h/tuần** | **8.00 h/tuần** | `88.00 h` *(TH3 gốc: `96.0 h`)* |
| 2 | **Đinh Phúc Đông** (`@dongphucdinh`) | BA & UI/UX | 14.00 | **10.50 h/tuần** | **7.00 h/tuần** | `77.00 h` *(TH3 gốc: `84.0 h`)* |
| 3 | **Lê Thành Hiển** (`@Hle272`) | Dev 1 (Backend & AI) | 18.00 | **13.50 h/tuần** | **9.00 h/tuần** | `99.00 h` *(TH3 gốc: `108.0 h`)* |
| 4 | **Trần Đức Thiện** (`@thien2451160828`) | Dev 2 (Frontend & Phần cứng) | 18.00 | **13.50 h/tuần** | **9.00 h/tuần** | `99.00 h` *(TH3 gốc: `108.0 h`)* |
| 5 | **Ngọ Thị Thu Hà** (`@nthuha06`) | QA & Rủi ro | 14.00 | **10.50 h/tuần** | **7.00 h/tuần** | `77.00 h` *(TH3 gốc: `84.0 h`)* |
| | **Tổng cả nhóm** | **5 thành viên** | **80.00** | **60.00 h/tuần** | **40.00 h/tuần** | **`440.00 h`** *(Baseline `E = 326.00 h` ⇒ `74.1%`)* |

> [!NOTE]
> Ngay cả khi đã trừ giảm 1/3 công suất cho **2 tuần thi** (`-40.00 h` so với mức `480.00 h` ở TH3), tổng quỹ khả dụng thực tế của nhóm vẫn đạt **`440.00 h`**, đủ bao phủ **`326.00 h`** Baseline (tỷ lệ sử dụng **`74.1%`**) và **`374.90 h`** khi tính kèm dự phòng rủi ro `15%` (**`85.2%`**).

---

### 1.2. Công thức quy đổi và ví dụ mẫu quy đổi chuẩn

#### Công thức bắt buộc (theo hướng dẫn Bài thực hành 04)
- **Thời lượng theo tuần:**
  $$D_{\text{tuần},i} = \frac{E_i}{Q_i} = \frac{E_i}{\sum(\text{Giờ khả dụng/tuần phân bổ trực tiếp cho gói } i)}$$
- **Thời lượng theo ngày lịch:**
  $$D_i = \lceil D_{\text{tuần},i} \times 7 \rceil \quad (\text{làm tròn lên số nguyên ngày lịch})$$
- **Độ lệch chuẩn quy đổi sang ngày lịch (chuẩn bị đầu vào cho Bước 5 – PERT/CPM):**
  $$\sigma_{D,i} = \frac{\sigma_{E,i}}{Q_i} \times 7 \quad (\text{giữ 2 chữ số thập phân})$$

#### Ví dụ mẫu quy đổi chuẩn trên gói kỹ thuật lõi **`1.3.2` (Issue `#2`)** của nhóm

| Thông số gói WBS `1.3.2` | Giá trị thực tế | Cách tính đúng (theo năng lực sinh viên từ TH3) |
| :--- | :---: | :--- |
| **Effort kỳ vọng ($E$) từ TH3** | **`36.00` giờ công** | Kế thừa trực tiếp từ bảng PERT tệp `02_bang_uoc_luong_pert_wbs.md` ($O=24, M=34, P=56, \sigma_E = 5.33\text{ h}$) |
| **Quỹ giờ khả dụng phân bổ ($Q$)** | **`19.00` giờ/tuần** | **Hiển** `7.50 h/w` *(phần còn lại chạy song song `1.3.1`)* + **Thiện** `7.50 h/w` + **Hà** `4.00 h/w` *(thu mẫu 10–15 SV)* = `19.00 h/tuần` |
| **Thời lượng theo tuần ($D_{\text{tuần}}$)** | **`1.89` tuần** | `36.00 / 19.00 = 1.8947 ≈ 1.89 tuần` (không trùng Tuần 3 và Tuần 8) |
| **Thời lượng ngày lịch ($D$)** | **`14` ngày lịch** | `⌈1.89 × 7⌉ = ⌈13.26⌉ = 14 ngày` (**KHÔNG** lấy `36 / 8 = 4.5 ≈ 5 ngày` như nhân sự toàn thời gian!) |
| **Độ lệch chuẩn quy đổi ($\sigma_D$)** | **`1.96` ngày** | `(5.33 / 19.00) × 7 = 1.9637 ≈ 1.96 ngày` |

---

### 1.3. Phiếu quy đổi Effort → Duration cho 100% gói WBS Cấp 3 (`16/16` gói In-Scope)

> **Lưu ý về cột `Phụ trách (R)` và `Quỹ giờ/tuần (h/w)`:** Thành viên khớp 100% với cột `Assignees` sau cân bằng tải ở TH3 (`03_danh_gia_va_can_bang_nguon_luc.md` Mục `4.5`) và `H2_anh_xa_pham_vi_github_projects.md`. Con số trong ngoặc là **giờ khả dụng/tuần phân bổ trực tiếp cho gói đó** (không vượt định mức `Focus Factor = 0.75` ở tuần thường và `0.50` ở tuần thi); tổng chính là cột `Quỹ giờ/tuần (h/w)`. Cột `σ_E` và `σ_D` được trích xuất sẵn để chuyển trực tiếp sang Bước 5 (`02_mang_cong_viec_va_duong_gang_cpm.md`).

| Mã WBS | Issue # | Tên gói công việc (WBS Cấp 3) | Phụ trách (R) & Phân bổ giờ/tuần (`h/w`) | Effort `E` (h) | Quỹ giờ/tuần `Q` (`h/w`) | `D_tuần` (tuần) | Trùng thi? | **`D` (ngày)** | `σ_E` (h) | `σ_D` (ngày) |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | `#15` | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | Tăng (`10.50`), Đông (`7.00`) | 14.00 | 17.50 | 0.80 | Không | **6** | 1.33 | 0.53 |
| **`1.1.2`** | `#16` | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | Hà (`8.00`), Tăng (`4.50`), Đông (`3.50`) | 16.00 | 16.00 | 1.00 | Không | **7** | 1.33 | 0.58 |
| **`1.1.3`** | `#12` | Thiết lập môi trường Local Dev và chuẩn bị thiết bị phần cứng | Hiển (`7.00`), Thiện (`7.00`) | 13.00 | 14.00 | 0.93 | Không | **7** | 2.33 | 1.16 |
| **`1.2.1`** | `#13` | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | Hiển (`6.50`), Thiện (`3.50`), Tăng (`2.50`), Đông (`2.50`) | 16.00 | 15.00 | 1.07 | **Có (Tuần 3)** | **8** | 2.67 | 1.25 |
| **`1.2.2`** | `#14` | Thiết kế CSDL quan hệ (MySQL / PostgreSQL) | Hiển (`5.50`), Đông (`2.50`), Thiện (`2.50`) | 12.00 | 10.50 | 1.14 | **Có (Tuần 3)** | **8** | 1.33 | 0.89 |
| **`1.2.3`** | `#10` | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | Đông (`4.50`), Thiện (`4.00`), Tăng (`3.50`) | 14.00 | 12.00 | 1.17 | **Có (Tuần 3)** | **9** | 1.33 | 0.78 |
| **`1.2.4`** | `#11` | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | Đông (`3.50`), Thiện (`3.50`), Tăng (`3.50`), Hà (`2.50`) | 15.00 | 13.00 | 1.15 | **Có (Tuần 3)** | **9** | 2.33 | 1.25 |
| **`1.3.1`** | `#1` | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | Hiển (`9.00`), Tăng (`6.00`), Đông (`3.50`) | 29.00 | 18.50 | 1.57 | Không | **11** | 3.67 | 1.39 |
| **`1.3.2`** | `#2` | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | Hiển (`7.50`), Thiện (`7.50`), Hà (`4.00`) | 36.00 | 19.00 | 1.89 | Không | **14** | 5.33 | 1.96 |
| **`1.3.3`** | `#3` | Xây dựng giao diện & chức năng Web cho Sinh viên và Giảng viên | Đông (`6.00`), Thiện (`6.00`), Tăng (`4.50`) | 27.00 | 16.50 | 1.64 | Không | **12** | 3.00 | 1.27 |
| **`1.3.4`** | `#4` | Xây dựng giao diện Admin/Giáo vụ và giao diện Kiosk xác thực kép | Thiện (`6.00`), Đông (`4.50`), Hiển (`4.50`), Tăng (`4.00`) | 31.00 | 19.00 | 1.63 | Không | **12** | 3.67 | 1.35 |
| **`1.3.5`** | `#5` | *[Tùy chọn – Should]* Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường FAR/FRR | Hiển (`9.50`), Hà (`6.00`) | 19.00 | 15.50 | 1.23 | Không | **9** | 3.00 | 1.35 |
| **`1.3.6`** | `#6` | *[Tùy chọn – Could]* Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | Thiện (`6.00`), Hiển (`4.00`), Đông (`2.50`) | 12.00 | 12.50 | 0.96 | Không | **7** | 1.33 | 0.74 |
| **`1.4.1`** | `#7` | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/nhận diện sinh trắc và sửa lỗi | Hà (`9.50`), Hiển (`5.00`), Thiện (`5.00`) | 27.00 | 19.50 | 1.38 | Không | **10** | 3.67 | 1.32 |
| **`1.4.2`** | `#8` | Kiểm thử tích hợp End-to-End và triển khai hệ thống lên môi trường chạy thử/VPS/Cloud | Thiện (`6.50`), Hiển (`6.50`), Tăng (`5.00`), Hà (`4.50`) | 21.00 | 22.50 | 0.93 | **Có (Tuần 8)** | **7** | 3.00 | 0.93 |
| **`1.4.3`** | `#9` | Hoàn thiện hướng dẫn cài đặt/chạy Demo, báo cáo tổng kết, Slide bảo vệ, Video Demo và PR nộp bài | Tăng (`8.00`), Đông (`7.00`), Hà (`5.50`), Thiện (`4.00`) | 24.00 | 24.50 | 0.98 | **Có (Tuần 8)** | **7** | 2.00 | 0.57 |
| **Tổng** | **16 gói** | **100% gói WBS Cấp 3 In-Scope (loại trừ 100% Out-of-Scope)** | **5 thành viên (khớp `H2` & TH3)** | **`326.00`** | — | — | **6 gói chạm tuần thi** | **`143` (tổng cộng dồn)** | — | — |

#### Đối chiếu kiểm chứng toán học quy đổi (không sai lệch làm tròn)
- Mọi dòng đều thỏa đồng nhất **`⌈(E / Q) × 7⌉ = ⌈round(E / Q, 2) × 7⌉`** (không phát sinh chênh lệch làm tròn giữa bước trung gian và kết quả ngày lịch).
- Tổng Effort `E` = **`326.00 h`**, khớp **100%** với `02_bang_uoc_luong_pert_wbs.md` (Mục `2.2`) và `03_danh_gia_va_can_bang_nguon_luc.md` (Mục `1.2`).
- Tất cả 6 gói giao thoa **Tuần thi giữa kỳ (Tuần 3: `14/12 – 20/12/2026`)** hoặc **Tuần thi cuối kỳ / Bảo vệ (Tuần 8: `18/01 – 24/01/2027`)** gồm `1.2.1`, `1.2.2`, `1.2.3`, `1.2.4`, `1.4.2`, `1.4.3` đều đã giảm quỹ giờ/tuần của từng cá nhân xuống trong ngưỡng tuần thi (`PM ≤ 8.0`, `BA ≤ 7.0`, `Dev 1 ≤ 9.0`, `Dev 2 ≤ 9.0`, `QA ≤ 7.0 h/tuần`) để kéo dài Duration hợp lý.

#### Điểm kiểm tra Bước 1 (Kiểm tra ngẫu nhiên 3 gói kỹ thuật lõi)

| Gói kiểm tra | Effort `E` (h) | Nếu chia sai `E / 8` (ngày) | Quy đổi đúng theo TH3 (`Q`, `D_tuần`, `D`) | Kết luận |
| :---: | :---: | :---: | :--- | :---: |
| **`1.2.1`** (Kiến trúc & API) | 16.00 | *2 ngày (SAI)* | `Q = 15.00 h/w` → `1.07 tuần` → **`8` ngày lịch** | **Đạt** |
| **`1.3.1`** (Backend & RBAC) | 29.00 | *4 ngày (SAI)* | `Q = 18.50 h/w` → `1.57 tuần` → **`11` ngày lịch** | **Đạt** |
| **`1.3.2`** (AI & Cảm biến) | 36.00 | *5 ngày (SAI)* | `Q = 19.00 h/w` → `1.89 tuần` → **`14` ngày lịch** | **Đạt** |

---

## BƯỚC 2 — Thiết Lập Quan Hệ Phụ Thuộc PDM Và Kiểm Tra DAG

### 2.1. Tham chiếu nhanh 4 loại quan hệ PDM và Lead/Lag

| Ký hiệu | Tên gọi | Ý nghĩa logic | Ứng dụng thực tế trong đề tài `nhom03-66httt1` |
| :---: | :--- | :--- | :--- |
| **`FS`** | Finish-to-Start | Gói `B` bắt đầu sau khi gói `A` kết thúc | Chốt CSDL & ERD (`1.2.2`) → Phát triển module AI & Enrollment (`1.3.2`) |
| **`SS`** | Start-to-Start | Gói `B` bắt đầu sau khi gói `A` đã bắt đầu | Dựng khung API Auth/danh mục (`1.3.1`) → sau `+5d` code song song Frontend Web SV/GV (`1.3.3`) |
| **`FF`** | Finish-to-Finish | Gói `B` kết thúc sau khi gói `A` kết thúc | Hoàn thiện Kiosk xác thực kép (`1.3.4`) → Chốt kiểm thử chức năng/sinh trắc (`1.4.1`) sau `+4d` |
| **`SF`** | Start-to-Finish | Gói `B` kết thúc khi gói `A` bắt đầu *(hiếm)* | *Không sử dụng* trong dự án vì nhóm xây mới hệ thống (không có ca vận hành chuyển giao song song hệ thống cũ → mới); không gán ép cảm tính. |
| **Lead / Lag** | Sớm (`-`) / Trễ (`+`) | `FS - kd` (chạy gối sớm `k` ngày) \| `FS + kd` (chờ trễ `k` ngày) | `1.3.2 → 1.3.4 (FS - 3d)`: ghép nối UI Admin/Kiosk sớm 3 ngày trên API đã có trước khi hoàn tất tinh chỉnh ngưỡng AI |

---

### 2.2. Phiếu lập bảng phụ thuộc kỹ thuật PDM (100% — `16/16` gói WBS Cấp 3, `28` liên kết)

| Mã WBS | Tên gói công việc | Tiền nhiệm (Predecessors) | Loại (`FS/SS/FF/SF`) | Lead / Lag | Lý do phụ thuộc kỹ thuật |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **`1.1.1`** | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | — *(Khởi đầu)* | — | `0` | Gói mở đầu dự án (Ngày 0 = `2026-11-30`), chưa phụ thuộc gói nào khác. |
| **`1.1.2`** | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | `1.1.1` | `SS` | `+2d` | Sau 2 ngày định hình phạm vi `In/Out-of-scope` ban đầu ở `1.1.1`, PM/QA/BA có thể song song bóc tách WBS, RACI và nhận diện rủi ro. |
| **`1.1.3`** | Thiết lập môi trường Local Dev và chuẩn bị thiết bị phần cứng | `1.1.1` | `FS` | `0` | Chốt xong yêu cầu công nghệ cốt lõi (Python, OpenCV, MySQL/PostgreSQL, Webcam HD, AS608/R307) ở `1.1.1` rồi mới cài đặt môi trường & test phần cứng. |
| **`1.2.1`** | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | `1.1.1`<br>`1.1.3` | `FS`<br>`FS` | `0`<br>`-4d` | - `1.1.1 → FS 0`: cần đặc tả nghiệp vụ và ranh giới hệ thống trước khi chốt kiến trúc.<br>- `1.1.3 → FS -4d` (**Lead**): kiến trúc API/Edge có thể khởi động sớm 4 ngày khi bước cài đặt môi trường và kiểm tra driver USB-TTL đã xác định được thông số thiết bị. |
| **`1.2.2`** | Thiết kế CSDL quan hệ (MySQL / PostgreSQL) | `1.2.1` | `SS` | `+4d` | Sau 4 ngày `1.2.1` chốt danh sách thực thể, mô hình quan hệ Edge–Server và chuẩn mã hóa vector/template, Dev 1 triển khai song song lược đồ ERD & script SQL. |
| **`1.2.3`** | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | `1.1.2`<br>`1.2.1` | `FS`<br>`SS` | `0`<br>`+3d` | - `1.1.2 → FS 0`: dựa vào WBS Cấp 3 & danh mục bàn giao để không bỏ sót màn hình.<br>- `1.2.1 → SS +3d`: sau 3 ngày xác định luồng xác thực JWT/RBAC và nhóm endpoint chính, BA thiết kế wireframe SV/GV song song. |
| **`1.2.4`** | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | `1.2.1`<br>`1.2.3` | `FS`<br>`SS` | `-2d`<br>`+3d` | - `1.2.1 → FS -2d` (**Lead**): dựng luồng Admin/Kiosk sớm 2 ngày trước khi hoàn tất đặc tả chi tiết cuối cùng của API.<br>- `1.2.3 → SS +3d`: sau 3 ngày thống nhất design system, màu sắc và bố cục chung từ `1.2.3`, triển khai song song Admin & Kiosk để đồng bộ UX. |
| **`1.3.1`** | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | `1.2.1`<br>`1.2.2` | `FS`<br>`FS` | `0`<br>`0` | Bắt buộc chốt xong đặc tả RESTful API, JWT/RBAC (`1.2.1`) và lược đồ ERD/script SQL (`1.2.2`) trước khi code Backend & kết nối CSDL thực tế. |
| **`1.3.2`** | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | `1.1.3`<br>`1.2.2` | `FS`<br>`FS` | `0`<br>`0` | Cần sẵn sàng môi trường SDK, Webcam & driver cảm biến vân tay (`1.1.3`) và cấu trúc bảng `Biometrics` đã mã hóa (`1.2.2`) để phát triển pipeline AI & API Enrollment. |
| **`1.3.3`** | Xây dựng giao diện & chức năng Web cho Sinh viên và Giảng viên | `1.2.3`<br>`1.3.1` | `FS`<br>`SS` | `0`<br>`+5d` | - `1.2.3 → FS 0`: cần bộ Wireframe/UI Web SV–GV đã duyệt.<br>- `1.3.1 → SS +5d`: sau 5 ngày Backend dựng xong khung Auth/RBAC và Swagger mock API, Frontend code giao diện & ghép API song song. |
| **`1.3.4`** | Xây dựng giao diện Admin/Giáo vụ và giao diện Kiosk xác thực kép | `1.2.4`<br>`1.3.1`<br>`1.3.2` | `FS`<br>`FS`<br>`FS` | `0`<br>`-3d`<br>`-3d` | - `1.2.4 → FS 0`: cần bộ Wireframe Admin & Kiosk.<br>- `1.3.1 → FS -3d` (**Lead**): bắt đầu ghép màn hình quản trị CRUD sớm 3 ngày trên các API danh mục đã sẵn sàng.<br>- `1.3.2 → FS -3d` (**Lead**): dựng giao diện Kiosk gọi API Enrollment/quét kép sớm 3 ngày trước khi AI hoàn tất tinh chỉnh ngưỡng cuối. |
| **`1.3.5`** | *[Tùy chọn – Should]* Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường FAR/FRR | `1.3.2`<br>`1.3.4` | `FS`<br>`FF` | `0`<br>`0` | - `1.3.2 → FS 0`: cần xong pipeline nhận dạng khuôn mặt & bộ mẫu 10–15 SV mới gắn Liveness và đo FAR/FRR.<br>- `1.3.4 → FF 0`: kiểm tra hiển thị Real-time WebSocket/SSE kết thúc đồng thời với giao diện Kiosk/GV (`1.3.4`). |
| **`1.3.6`** | *[Tùy chọn – Could]* Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | `1.3.1`<br>`1.3.3` | `FS`<br>`FS` | `0`<br>`0` | Tuân thủ MoSCoW: chỉ phát triển tính năng *Could-have* sau khi Backend JWT/lớp HP (`1.3.1`) và giao diện nền SV/GV (`1.3.3`) đã hoàn thiện ổn định. |
| **`1.4.1`** | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/nhận diện sinh trắc và sửa lỗi | `1.3.3`<br>`1.3.4` | `FS`<br>`FF` | `0`<br>`+4d` | - `1.3.3 → FS 0`: thực thi test case nghiệp vụ Web SV–GV sau khi hoàn thiện code.<br>- `1.3.4 → FF +4d` (**Lag**): cần thêm 4 ngày sau khi `1.3.4` xong để chạy hồi quy đầy đủ các kịch bản ánh sáng/góc mặt/vân tay ướt-khô và sửa lỗi. |
| **`1.4.2`** | Kiểm thử tích hợp End-to-End và triển khai hệ thống lên môi trường chạy thử/VPS/Cloud | `1.4.1`<br>`1.3.5`<br>`1.3.6` | `FS`<br>`FS`<br>`FS` | `-2d`<br>`0`<br>`0` | - `1.4.1 → FS -2d` (**Lead**): cấu hình sẵn Docker/HTTPS/CORS và kiểm thử E2E sớm 2 ngày khi `1.4.1` còn đang chốt vòng sửa lỗi nhỏ cuối.<br>- `1.3.5`, `1.3.6 → FS 0`: tích hợp đầy đủ nhánh tùy chọn trước khi đóng gói Demo trên môi trường triển khai. |
| **`1.4.3`** | Hoàn thiện hướng dẫn cài đặt/chạy Demo, báo cáo tổng kết, Slide bảo vệ, Video Demo và PR nộp bài | `1.4.2` | `FF` | `+1d` | Chỉ hoàn tất quay Video Demo, cập nhật báo cáo `baocao_doan.pdf`, Slide và mở Pull Request cuối cùng sau khi hệ thống E2E (`1.4.2`) chạy ổn định `1` ngày (**Lag `+1d`** để dự phòng rà soát/đóng gói). |

---

### 2.3. Kiểm tra tính hợp lệ của mạng công việc (DAG)

- [x] **Không tồn tại vòng lặp (Cycle):** Đã kiểm chứng bằng thuật toán sắp xếp tô-pô (Kahn's Topological Sort) trên toàn bộ `16` nút và `28` cạnh có hướng: **`16/16` nút được duyệt hết**, không tồn tại chuỗi phụ thuộc khép kín $A \rightarrow B \rightarrow \dots \rightarrow A$.
- [x] **Không tồn tại nút mồ côi (Orphan Node):** Duy nhất **`1` nút khởi đầu** là `1.1.1` (`In-degree = 0`) và duy nhất **`1` nút kết thúc** là `1.4.3` (`Out-degree = 0`). Toàn bộ `14` gói trung gian đều có ít nhất `1` Predecessor và `1` Successor.
- [x] **Mọi mối quan hệ `SS`, `FF` hoặc có Lead/Lag đều ghi rõ lý do kỹ thuật thuyết phục:** Không có liên kết nào gán cảm tính; không ép sử dụng `SF` do không phù hợp đặc thù xây mới hệ thống.

#### Bảng kiểm tra bậc vào/ra (Predecessor / Successor) cho `16/16` gói

| Mã WBS | Số tiền nhiệm (`In-degree`) | Danh sách Tiền nhiệm (`Predecessors`) | Số kế tiếp (`Out-degree`) | Danh sách Kế tiếp (`Successors`) | Vai trò nút trong DAG |
| :---: | :---: | :--- | :---: | :--- | :--- |
| **`1.1.1`** | `0` | — | `3` | `1.1.2`, `1.1.3`, `1.2.1` | **Nút khởi đầu duy nhất (Start)** |
| **`1.1.2`** | `1` | `1.1.1` | `1` | `1.2.3` | Nút trung gian |
| **`1.1.3`** | `1` | `1.1.1` | `2` | `1.2.1`, `1.3.2` | Nút trung gian |
| **`1.2.1`** | `2` | `1.1.1`, `1.1.3` | `4` | `1.2.2`, `1.2.3`, `1.2.4`, `1.3.1` | Nút hội tụ & phân nhánh |
| **`1.2.2`** | `1` | `1.2.1` | `2` | `1.3.1`, `1.3.2` | Nút phân nhánh |
| **`1.2.3`** | `2` | `1.1.2`, `1.2.1` | `2` | `1.2.4`, `1.3.3` | Nút hội tụ & phân nhánh |
| **`1.2.4`** | `2` | `1.2.1`, `1.2.3` | `1` | `1.3.4` | Nút hội tụ |
| **`1.3.1`** | `2` | `1.2.1`, `1.2.2` | `3` | `1.3.3`, `1.3.4`, `1.3.6` | Nút hội tụ & phân nhánh |
| **`1.3.2`** | `2` | `1.1.3`, `1.2.2` | `2` | `1.3.4`, `1.3.5` | Nút hội tụ & phân nhánh |
| **`1.3.3`** | `2` | `1.2.3`, `1.3.1` | `2` | `1.3.6`, `1.4.1` | Nút hội tụ & phân nhánh |
| **`1.3.4`** | `3` | `1.2.4`, `1.3.1`, `1.3.2` | `2` | `1.3.5`, `1.4.1` | Nút hội tụ & phân nhánh |
| **`1.3.5`** | `2` | `1.3.2`, `1.3.4` | `1` | `1.4.2` | Nút hội tụ |
| **`1.3.6`** | `2` | `1.3.1`, `1.3.3` | `1` | `1.4.2` | Nút hội tụ |
| **`1.4.1`** | `2` | `1.3.3`, `1.3.4` | `1` | `1.4.2` | Nút hội tụ |
| **`1.4.2`** | `3` | `1.4.1`, `1.3.5`, `1.3.6` | `1` | `1.4.3` | Nút hội tụ |
| **`1.4.3`** | `1` | `1.4.2` | `0` | — | **Nút kết thúc duy nhất (End)** |
| **Tổng** | **`28`** | *(Khớp 100% với số cạnh vào)* | **`28`** | *(Khớp 100% với số cạnh ra)* | **DAG hợp lệ (`16/16` nút, `0` cycle, `0` orphan)** |

#### Thống kê phân bố loại quan hệ PDM (28 liên kết)
- **`FS` (Finish-to-Start):** **`20`** liên kết, gồm `15` cạnh `FS 0` và `5` cạnh **Lead** (`1.1.3 → 1.2.1 FS -4d`, `1.2.1 → 1.2.4 FS -2d`, `1.3.1 → 1.3.4 FS -3d`, `1.3.2 → 1.3.4 FS -3d`, `1.4.1 → 1.4.2 FS -2d`).
- **`SS` (Start-to-Start):** **`5`** liên kết (`1.1.1 → 1.1.2 SS +2d`, `1.2.1 → 1.2.2 SS +4d`, `1.2.1 → 1.2.3 SS +3d`, `1.2.3 → 1.2.4 SS +3d`, `1.3.1 → 1.3.3 SS +5d`).
- **`FF` (Finish-to-Finish):** **`3`** liên kết (`1.3.4 → 1.3.5 FF 0`, `1.3.4 → 1.4.1 FF +4d`, `1.4.2 → 1.4.3 FF +1d`).
- **`SF` (Start-to-Finish):** **`0`** liên kết *(không áp dụng do xây mới hệ thống)*.
- **Tổng kiểm chứng:** `20 + 5 + 3 + 0 = 28` liên kết có hướng.

> **Sẵn sàng bàn giao sang tệp `02_mang_cong_viec_va_duong_gang_cpm.md` (Bước 3, 4, 5):**
> - Toàn bộ `D` (ngày), `σ_D` (ngày) và `28` liên kết PDM hợp lệ ở tệp này đã sẵn sàng cho phép duyệt xuôi (`ES, EF`), duyệt ngược (`LS, LF`), tính `TF, FF`, vẽ sơ đồ mạng Mermaid PDM và tính `σ_CP`, `Z-score` đối chiếu hạn chót `T_mục tiêu = 56 ngày` (`2027-01-24`).

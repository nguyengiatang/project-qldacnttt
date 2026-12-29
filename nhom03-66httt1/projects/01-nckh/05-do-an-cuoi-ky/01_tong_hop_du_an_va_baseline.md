# 1. Tổng Hợp Dự Án Và Đường Cơ Sở (Baseline)

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện:** Ngọ Thị Thu Hà (`2451160770` – Kiểm thử & Rủi ro / QA)
- **Nhiệm vụ:** Đồ án cuối kỳ (`05-do-an-cuoi-ky` — `[final]`)
- **Kho Fork & Nhánh:** https://github.com/nguyengiatang/project-qldacnttt (nhánh `nhom03-66httt1`)
- **GitHub Project (Public):** https://github.com/users/nguyengiatang/projects/5 (`Quản lý nhiệm vụ`)
- **Ngày bắt đầu đồ án cuối kỳ:** `2026-12-28`
- **Khung kế hoạch dự án (TH1–TH4):** `2026-11-30` → `2027-01-24` (`8` tuần / `56` ngày lịch)

---

## 1. Project Charter Rút Gọn (Tổng Quan Dự Án & Thông Tin Định Danh)

### 1.1. Bài toán & Lý do hình thành dự án
Tại các lớp học phần hiện nay, quy trình điểm danh thủ công (gọi tên hoặc ký giấy) gây lãng phí thời gian đầu giờ học, khó kiểm soát tình trạng điểm danh hộ/ký thay và dễ sai sót khi tổng hợp tỷ lệ chuyên cần cuối kỳ. Trong khi đó, giải pháp sinh trắc học đơn phương thức dễ gặp hạn chế: chỉ dùng khuôn mặt có nguy cơ bị giả mạo bằng ảnh/video tĩnh hoặc giảm độ chính xác khi thiếu sáng, còn chỉ dùng vân tay dễ gây ùn tắc hoặc lỗi nhận diện khi tay ướt/trầy xước.

**Giải pháp đề xuất:** Xây dựng **Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay** theo mô hình lai **Client–Server kết hợp Trạm điểm danh (Kiosk / Edge Device)** — sử dụng Webcam HD kết hợp cảm biến vân tay quang học (`AS608`/`R307` kèm mạch USB-TTL) để xác thực kép tuần tự từng sinh viên, đồng bộ lên cổng Web quản lý tập trung theo phân quyền **RBAC (Admin/Giáo vụ, Giảng viên, Sinh viên)**.

### 1.2. Ba (03) Mục tiêu SMART của dự án

| Mã mục tiêu | Mục tiêu cụ thể (Specific) | Chỉ số đo lường (Measurable) | Tính khả thi & Phù hợp (Achievable & Relevant) | Thời hạn (Time-bound) |
| :-: | :--- | :--- | :--- | :---: |
| **OBJ-S1** | Hoàn thiện quy trình đăng ký sinh trắc học (**Enrollment**) và điểm danh **xác thực kép (Khuôn mặt + Vân tay)** tại trạm Kiosk. | Lưu trữ 100% vector khuôn mặt & mẫu vân tay mã hóa gắn với MSSV cho tập mẫu thử `10–15` sinh viên (~`100–150 MB`); tốc độ phản hồi tại Kiosk `< 3 giây/lượt` (inference CPU `< 1 giây/lượt`). | Sử dụng mô hình pre-trained (`InsightFace`/`FaceNet`/`face_recognition`) chạy mượt trên CPU laptop và module thương mại sẵn có (`AS608`/`R307`). | Hoàn thành MVP tại GĐ 3 (`2027-01-12` cho gói `1.3.4` theo Baseline CPM) |
| **OBJ-S2** | Xây dựng hệ thống Web quản lý tập trung phân quyền **JWT/RBAC** cho 3 vai trò (Admin, Giảng viên, Sinh viên) và chống giả mạo cơ bản. | Đáp ứng 100% chức năng **Must-have** (Import Excel danh mục, mở/đóng phiên, điểm danh bù, xuất báo cáo Excel/PDF) + tích hợp Liveness Detection & đo tỷ lệ **FAR/FRR**. | Kiến trúc FastAPI/Flask + React/Flutter Web + MySQL/PostgreSQL phù hợp năng lực Dev 1 & Dev 2 (`Skill Matrix` mức 3–4). | Hoàn thành kiểm thử tại GĐ 4 (`2027-01-16` cho gói `1.4.1`) |
| **OBJ-S3** | Chuẩn hóa hồ sơ QLDA chỉnh thể theo 10 chương CSE392, kiểm thử End-to-End và triển khai chạy Demo ổn định. | Đạt `100%` (`16/16` gói WBS + các gói `[FINAL]`) trên GitHub Projects, xác suất đúng hạn sau nén tiến độ đạt $\ge 85\%$ (`Z-score`), bàn giao đủ bộ 5 tệp cuối kỳ & Slide (`12–15` trang). | Quỹ năng lực khả dụng sau trừ 2 tuần thi là `440.00 h` đủ phủ Baseline `326.00 h` (`74.1%`). | Trước hạn cuối `2027-01-24` (Baseline CPM chốt `2027-01-22`) |

### 1.3. Thành phần nhân sự & Vai trò dự án (theo `danhsachnhom.md` & TH3)

| STT | Họ và Tên | Mã SV | GitHub Username | Vai trò | Phạm vi trách nhiệm chính |
| :-: | :--- | :---: | :---: | :---: | :--- |
| 1 | **Nguyễn Gia Tăng** | `2451160826` | `@nguyengiatang` | **PM** *(Nhóm trưởng)* | Chủ trì Project Charter, GitHub Project `#5`, điều phối cân bằng tải, phê duyệt CR/Baseline, hỗ trợ Backend danh mục (`1.3.1`) & tổng hợp báo cáo/Slide. |
| 2 | **Đinh Phúc Đông** | `2451160758` | `@dongphucdinh` | **BA** *(Phân tích nghiệp vụ)* | Đặc tả SRS, tuyên bố phạm vi, thiết kế luồng & Wireframe UI 4 phân hệ (`1.2.3`, `1.2.4`), tính toán CPM (`TH4`), hỗ trợ UI tĩnh & template báo cáo. |
| 3 | **Lê Thành Hiển** | `2451160774` | `@Hle272` | **Dev 1** *(Backend & AI)* | Thiết kế kiến trúc/CSDL (`1.2.1`, `1.2.2`), xây dựng Backend API JWT/RBAC (`1.3.1`), module AI nhận dạng khuôn mặt, Liveness (`1.3.2`, `1.3.5`) & Deploy VPS/HTTPS (`1.4.2`). |
| 4 | **Trần Đức Thiện** | `2451160828` | `@thien2451160828` | **Dev 2** *(Frontend & Phần cứng)* | Thiết lập môi trường & kết nối cảm biến vân tay `AS608`/`R307` (`1.1.3`, `1.3.2`), phát triển Frontend Web & giao diện Kiosk xác thực kép (`1.3.3`, `1.3.4`), tính `Z-score` & nén tiến độ (`TH4`). |
| 5 | **Ngọ Thị Thu Hà** | `2451160770` | `@nthuha06` | **QA** *(Kiểm thử & Rủi ro)* | Lập WBS 3 cấp, đánh giá cân bằng tải nguồn lực (`TH3`), quản lý Risk Register, thu mẫu dữ liệu thử nghiệm (`1.3.2`), lập Test Plan/Case & kiểm thử E2E/FAR-FRR (`1.4.1`). |

### 1.4. Các ràng buộc chính của dự án
- **Phạm vi kỹ thuật:** Sử dụng thiết bị ngoại vi thương mại sẵn có (Webcam HD, cảm biến vân tay USB-TTL/Serial); điểm danh tuần tự từng sinh viên tại Kiosk (không nhận dạng đám đông qua CCTV, không tự chế tạo bo mạch phần cứng, không mua GPU chuyên dụng).
- **Tích hợp ngoài:** Không tích hợp API hai chiều trực tiếp với hệ thống quản lý đào tạo/tín chỉ của nhà trường; sử dụng cơ chế Import Excel/CSV và Export Excel/PDF.
- **Bảo mật & Triển khai:** Chỉ lưu vector đặc trưng khuôn mặt và mẫu vân tay đã mã hóa, xác thực JWT/RBAC; bắt buộc cấu hình HTTPS (SSL/TLS) hoặc chạy trên `localhost`/LAN để trình duyệt cấp quyền WebRTC Camera tại Kiosk.
- **Kỷ luật quản trị & Git:** 100% thao tác nằm trong thư mục `nhom03-66httt1/` trên nhánh `nhom03-66httt1` của kho Fork; không commit lên `main`, không sửa tệp gốc kho lưu trữ, không đẩy tệp rác.

---

## 2. Tóm Tắt 3 Đường Cơ Sở (Baselines) Kế Thừa Từ Task 01–04

### 2.1. Đường cơ sở Phạm vi (Scope Baseline — Kế thừa TH1 & TH2)

- **Tài liệu nguồn:** [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md), [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md).
- **Tổng số gói WBS In-Scope:** **`16` gói công việc WBS Cấp 3 (`1.1.1`–`1.4.3`)** thuộc **4 nhánh Cấp 2 (4 Milestones)**, được ánh xạ 1–1 thành **16 GitHub Issues (`#1`–`#16`)** trên Project `#5`:
  - **`1.1` – Khởi tạo dự án & xác lập phạm vi (3 gói):** `1.1.1` (`#15`), `1.1.2` (`#16`), `1.1.3` (`#12`) — 100% *Must-have*.
  - **`1.2` – Thiết kế kiến trúc, CSDL & giao diện (4 gói):** `1.2.1` (`#13`), `1.2.2` (`#14`), `1.2.3` (`#10`), `1.2.4` (`#11`) — 100% *Must-have*.
  - **`1.3` – Xây dựng Core AI, phần cứng & MVP (6 gói):** `1.3.1` (`#1`), `1.3.2` (`#2`), `1.3.3` (`#3`), `1.3.4` (`#4`) là *Must-have*; `1.3.5` (`#5` – Liveness & đo FAR/FRR) là *Should-have*; `1.3.6` (`#6` – Đơn xin nghỉ/phản hồi) là *Could-have*.
  - **`1.4` – Kiểm thử, triển khai & bàn giao (3 gói):** `1.4.1` (`#7`), `1.4.2` (`#8`), `1.4.3` (`#9`) — 100% *Must-have*.
- **Danh mục Out-of-Scope (`Won't-have` – Loại trừ 100% khỏi ước lượng, chi phí & lịch biểu):**
  1. Không đồng bộ API hai chiều trực tiếp với hệ thống quản lý đào tạo/tín chỉ của nhà trường *(đã kiểm soát và từ chối tại tình huống `[CR-01]` – Issue [`#17`](https://github.com/nguyengiatang/project-qldacnttt/issues/17), trạng thái `Closed as not planned`)*.
  2. Không xử lý nhận dạng đám đông cùng lúc qua camera hành lang/CCTV góc rộng.
  3. Không tự thiết kế, hàn mạch phần cứng chuyên dụng; không mua GPU chuyên dụng.

### 2.2. Đường cơ sở Nguồn lực (Resource Baseline — Kế thừa TH3)

- **Tài liệu nguồn:** [01_co_cau_va_nang_luc_nguon_luc.md](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md), [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md), [05_du_toan_chi_phi_va_ha_tang.md](../03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md).
- **Tổng nỗ lực PERT (`E`):**
  - Tổng hợp Bottom-Up của `16` gói WBS Cấp 3: $\sum O = 224\text{ h}$, $\sum M = 315\text{ h}$, $\sum P = 472\text{ h}$ $\Rightarrow$ **Tổng Baseline `E = 326.00 giờ công`** ($\sigma_{\text{tổng}} = 11.25\text{ h}$), chia theo 4 nhánh: `1.1` (`43.00 h`), `1.2` (`57.00 h`), `1.3` (`154.00 h`), `1.4` (`72.00 h`).
  - **Quỹ dự phòng rủi ro giờ công (15%):** **`48.90 h`** $\Rightarrow$ Tổng nỗ lực dự kiến (gồm dự phòng) = **`374.90 h`**.
- **Quỹ năng lực khả dụng (`Available Hours`):** **`480.00 h`** trên khung 8 tuần bình thường (`Focus Factor = 0.75`), và **`440.00 h`** sau khi trừ giảm 1/3 công suất tại 2 tuần thi (`FF = 0.50` ở Tuần 3 và Tuần 8 trong TH4).
- **Mức độ sử dụng nguồn lực (`Utilization %`) sau cân bằng tải (TH3):**
  - Đã xử lý triệt để điểm quá tải của **Dev 1** (từ **`114.4%`** xuống **`75.5%`**) và đẩy toàn bộ `5/5` thành viên vào vùng **Tối ưu (`60%–85%`)**: **Tăng** `64.6%` (`62.0 h`), **Đông** `65.5%` (`55.0 h`), **Hiển** `75.5%` (`81.5 h`), **Thiện** `68.1%` (`73.5 h`), **Hà** `64.3%` (`54.0 h`).
  - Chênh lệch tải `Max – Min` giảm từ `83.1%` xuống **`11.2%`** (`<= 20%`). Kể cả khi áp dụng **Crashing** `+16 h` ở Bước 6 TH4 (`Hà`: `64.3% → 76.2%`, `Tăng`: `64.6% → 70.8%`), toàn nhóm vẫn dưới `85%`.
- **Dự toán chi phí trực tiếp (TH3):** **`1.050.000 VNĐ`** (cảm biến `AS608`/`R307` `250.000 đ`, Webcam USB `350.000 đ`, VPS 2 tháng `300.000 đ`, in ấn/phụ kiện `150.000 đ`) + dự phòng `15%` (`157.500 đ`) = **`1.207.500 VNĐ`** *(kịch bản tối ưu dùng Webcam laptop & chạy LAN còn `460.000 đ`; nếu mượn Lab còn `172.500 đ`)*.

### 2.3. Đường cơ sở Tiến độ (Schedule Baseline — Kế thừa TH4)

- **Tài liệu nguồn:** [01_quan_he_phu_thuoc_va_thoi_luong.md](../04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md), [02_mang_cong_viec_va_duong_gang_cpm.md](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md), [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md).
- **Khung lịch & Quy đổi Duration:**
  - **Ngày bắt đầu (`Ngày 0`):** `2026-11-30` | **Hạn chót mục tiêu ($T_{\text{mục tiêu}}$):** `2027-01-24` (**`56` ngày lịch**).
  - **Ngày kết thúc theo Baseline CPM:** **`2027-01-22`** (**$D_{\text{CP}} = 54\text{ ngày lịch}$**, sớm hơn hạn chót `2` ngày đệm).
- **Cấu trúc mạng PDM & Đường găng (`CPM`):**
  - Mạng `DAG` hợp lệ gồm `16` nút và `28` liên kết kỹ thuật (`20` `FS`, `5` `SS`, `3` `FF`, `0` `SF`; `0` vòng lặp, `0` nút mồ côi).
  - Gồm **2 đường găng song song (`11/16` gói găng có `TF = 0`)** cùng tổng thời lượng **`54` ngày**:
    - **`CP1` (Nhánh Backend & Web):** `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.1 → 1.3.3 → 1.4.1 → 1.4.2 → 1.4.3`.
    - **`CP2` (Nhánh AI & Kiosk phần cứng – Rủi ro cao nhất):** `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.2 → 1.3.4 → 1.4.1 → 1.4.2 → 1.4.3`.
- **Phân tích PERT–CPM (`Z-score`) & Nén tiến độ:**
  - Tại Baseline gốc trên `CP2`: $\sum \sigma^2_{D,i} = 12.58\text{ ngày}^2 \Rightarrow \sigma_{\text{CP2}} = \mathbf{3.55\text{ ngày}}$, $Z = \dfrac{56 - 54}{3.55} = \mathbf{0.56} \Rightarrow P(X \le 56) = \mathbf{71.36\%}$ (`< 85%`).
  - **Phương án nén tiến độ kết hợp (Fast Tracking + Crashing):** Giả lập gói `1.3.2` trễ `7` ngày ($D_{\text{CP}} = 61\text{d}, P = 7.93\%$), nhóm áp dụng **Mock API** cho `1.3.4` & `1.3.3` kết hợp điều động **Hà** (`+10 h`) và **Tăng** (`+6 h`) hỗ trợ thu mẫu & test hồi quy, rút ngắn **`-8` ngày** (từ `61d` về `53d`; trên `CP1` về `52d` $\Rightarrow P(X \le 56) \approx \mathbf{87.0\%}$; nếu giữ nhịp Baseline không trễ đạt `50–51d` $\Rightarrow P(X \le 56) \ge \mathbf{92\%}$).
- **Mốc `Due Date` 4 Milestones đã đồng bộ trên GitHub Roadmap (`critical-path` gắn cho `11/11` Issue găng):**
  - `M1` (`GĐ 1`): **`2026-12-12`** | `M2` (`GĐ 2`): **`2026-12-23`** | `M3` (`GĐ 3`): **`2027-01-13`** | `M4` (`GĐ 4`): **`2027-01-22`**.

### 2.4. Bảng tổng hợp khóa 3 Đường cơ sở (Baseline Lock Summary)

| Đường cơ sở | Chỉ số chốt chuẩn | Giá trị Baseline đã khóa | Tài liệu chuẩn gốc |
| :--- | :--- | :--- | :--- |
| **Scope Baseline** | Số gói WBS Cấp 3 / GitHub Issues / Out-of-Scope | **`16` gói (`1.1.1`–`1.4.3`) / `#1`–`#16` / `3` mục Won't-have (`CR-01` rejected)** | `01-pham-vi-du-an/`, `02-github-projects/` |
| **Resource Baseline** | Tổng PERT `E` / Dự phòng 15% / Capacity / Utilization | **`326.00 h` / `+48.90 h` / `480.00 h` (`440.00 h` trừ thi) / `64.3%–75.5%` (`Max–Min: 11.2%`)** | `03-uoc-luong-nguon-luc/` |
| **Schedule Baseline** | Ngày bắt đầu → Kết thúc CPM / Đường găng / Xác suất | **`2026-11-30` → `2027-01-22` (`D_CP = 54d`, hạn chót `56d`) / `11` gói găng (`CP1`, `CP2`) / `Z = 0.56` → nén đạt `≥ 87%`** | `04-lich-bieu-va-duong-gang/` |

---

## 3. Nhật Ký Sửa Lỗi Tồn Đọng Task 01–04 (Trước Khi Khóa Baseline Cuối Kỳ)

Thực hiện nguyên tắc **"Không làm lại từ đầu — Sửa dứt điểm các lỗi tồn đọng đã phản biện"**, nhóm đã rà soát toàn bộ hồ sơ từ Bài thực hành 01 đến 04 và khắc phục triệt để các lỗi sau trên nhánh `nhom03-66httt1`:

| STT | Phạm vi (Task) | Lỗi / Vấn đề tồn đọng được phát hiện & phản biện | Biện pháp khắc phục đã thực hiện | Commit SHA tham chiếu |
| :-: | :---: | :--- | :--- | :---: |
| **1** | **Task 01** (`01-pham-vi-du-an/`) | - Sai lệch cấu trúc đường dẫn (`03-nckh/` vs chuẩn `01-nckh/`) và tồn tại các tệp nháp cũ ở `docs/` gây phân mảnh nguồn sự thật.<br>- `01_tong_quan_va_muc_tieu.md` và `04_raci_va_kiem_soat_pham_vi.md` còn dùng mã đầu việc cũ `T1.1–T6.2` (6 giai đoạn) chưa đồng bộ 1–1 với cây WBS 4 giai đoạn – 16 gói `1.1.1`–`1.4.3`. | - Di chuyển toàn bộ hồ sơ từ `projects/03-nckh/` sang đúng chuẩn `projects/01-nckh/`.<br>- Cập nhật lại `01_tong_quan`, `03_wbs`, `04_raci` và `danhsachnhom.md` theo thống nhất **4 giai đoạn – 16 gói WBS**, xóa các tệp nháp trùng lặp trong `docs/`. | [`c99fe60`](https://github.com/nguyengiatang/project-qldacnttt/commit/c99fe60)<br>[`e103d7e`](https://github.com/nguyengiatang/project-qldacnttt/commit/e103d7e)<br>[`92130a6`](https://github.com/nguyengiatang/project-qldacnttt/commit/92130a6) |
| **2** | **Task 02** (`02-github-projects/`) | - Bảng `02_bang_anh_xa_wbs_issues.md` ban đầu còn 6 dòng chưa điền đủ thông tin.<br>- Tệp `03_phan_cong_va_can_bang_tai.md` ở bản đầu bị sai tổng Estimate (`353.0 h` thay vì `326.0 h`), lệch tổng giờ của 5 thành viên và còn giữ các chỗ trống `[Điền SHA...]` ở phần mô phỏng `#10`, `#11` và `[CR-01]` Issue `#17`. | - Đủ 5/5 thành viên tự cập nhật xong 16/16 dòng bảng ánh xạ.<br>- Sửa lại toàn bộ số liệu tổng `326.0 h` và giờ từng thành viên; điền đầy đủ SHA thật (`174e775`, `7c3175a`) và báo cáo xử lý `[CR-01]` Issue `#17` (`Closed as not planned`). | [`267808f`](https://github.com/nguyengiatang/project-qldacnttt/commit/267808f)<br>[`3682624`](https://github.com/nguyengiatang/project-qldacnttt/commit/3682624)<br>[`92130a6`](https://github.com/nguyengiatang/project-qldacnttt/commit/92130a6) |
| **3** | **Task 03** (`03-uoc-luong-nguon-luc/`) | - Xung đột phân công vai trò kỹ thuật giữa Task 01 (`Hiển`: Backend/AI, `Thiện`: Frontend/Vân tay) và bảng Issue ban đầu.<br>- File `03_danh_gia_va_can_bang_nguon_luc.md` ban đầu chưa khớp số `326.00 h` / `480.0 h` của File `01` và File `02`, còn dòng liên kết lặp.<br>- Chưa đồng bộ `Estimate` & `Dates` ngược lên GitHub Projects. | - Chốt thống nhất vai trò tại File `01` (`390eb70`, `50baadf`): `Hiển` (`Dev 1`: Backend/DB/AI), `Thiện` (`Dev 2`: Frontend/Phần cứng).<br>- Làm lại File `03` (`fef5bf8`) xử lý quá tải Dev 1 (`114.4% → 75.5%`, toàn nhóm `64.3%–75.5%`).<br>- Đồng bộ `Estimate` & `Dates` lên GitHub Projects (`807c7d3`) và kiểm tra đủ `15/15` tiêu chí `C01–C15` (`8a52049`). | [`390eb70`](https://github.com/nguyengiatang/project-qldacnttt/commit/390eb70)<br>[`fef5bf8`](https://github.com/nguyengiatang/project-qldacnttt/commit/fef5bf8)<br>[`807c7d3`](https://github.com/nguyengiatang/project-qldacnttt/commit/807c7d3)<br>[`8a52049`](https://github.com/nguyengiatang/project-qldacnttt/commit/8a52049) |
| **4** | **Task 04** (`04-lich-bieu-va-duong-gang/`) | - Cần kiểm chứng lại tính toán CPM (`ES, EF, LS, LF, TF, FF`), chuẩn hóa công thức tính `Target Date = Start Date + D - 1` và ghi nhận rõ sai số làm tròn ở $\sigma^2_{\text{CP}}$ (`12.56` vs `12.58` vs `12.60`) và $P(X \le T)$ (`71.23%` vs `71.36%`).<br>- Cần đồng bộ `Due Date` mới của 4 Milestones và gắn nhãn `critical-path` cho 11 Issue găng trên GitHub Roadmap. | - Đã rà soát độc lập `16/16` dòng CPM (`S01–S15` đạt `15/15`), giải trình rõ quy ước làm tròn tại `04_checklist_kiem_tra_lich_bieu.md`.<br>- Cập nhật `Due Date` 4 Milestones (`12-12`, `12-23`, `01-13`, `01-22`), gắn `critical-path` cho `11/11` Issue găng và xuất ảnh `roadmap_baseline.png`.<br>- Chuẩn hóa liên kết giữa File `02` TH3, File `03` TH4 và khởi tạo thư mục `05-do-an-cuoi-ky/`. | [`8a73d14`](https://github.com/nguyengiatang/project-qldacnttt/commit/8a73d14)<br>[`a9fa08e`](https://github.com/nguyengiatang/project-qldacnttt/commit/a9fa08e)<br>[`ad39bcd`](https://github.com/nguyengiatang/project-qldacnttt/commit/ad39bcd)<br>[`92130a6`](https://github.com/nguyengiatang/project-qldacnttt/commit/92130a6) |

---

## 4. Ảnh Chụp Trạng Thái Cuối Kỳ Trên GitHub Projects

![Board Final](./images/board_final.png)

![Roadmap Final](./images/roadmap_final.png)
# 2. Quản Lý Chi Phí, Phân Tích Giá Trị Đạt Được (EVM) Và Rủi Ro

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Nhiệm vụ 05 – Đồ án cuối kỳ (`05-do-an-cuoi-ky` — `[final]`, Issue [`#19`](https://github.com/nguyengiatang/project-qldacnttt/issues/19))
- **Tài liệu đối chiếu đồng bộ từ Task 01–04:**
  - TH3: [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) (Tổng PERT `E = 326.00 h` trên 16 gói WBS `1.1.1`–`1.4.3`)
  - TH3: [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) (Giờ công từng thành viên sau cân bằng tải: `62.0`, `55.0`, `81.5`, `73.5`, `54.0` = `326.00 h`)
  - TH3: [05_du_toan_chi_phi_va_ha_tang.md](../03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md) (Chi phí trực tiếp hạ tầng & phần cứng: `1.050.000 VNĐ`)
  - TH4: [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) (Khung `56` ngày `2026-11-30` → `2027-01-24`, `D_CP = 54` ngày, 4 Milestones `M1`–`M4`)
  - Hồ sơ rủi ro gốc: [01_so_dang_ky_rui_ro.md](../../../docs/03_giam_sat_rui_ro/01_so_dang_ky_rui_ro.md) & File 01: [01_tong_hop_du_an_va_baseline.md](./01_tong_hop_du_an_va_baseline.md)

---

## 1. Ngân Sách Cơ Sở (BAC) & Phân Bổ Chi Phí Theo Giai Đoạn

### 1.1. Cơ sở lập dự toán theo chuẩn Đồ án Cuối kỳ (Chương 5 CSE392)
- **Khối lượng nỗ lực chuẩn (PERT `E` từ Task 03):** Kế thừa chính xác **`326.00 giờ công`** (`16/16` gói WBS Cấp 3 In-Scope, đã loại trừ 100% Out-of-Scope).
- **Đơn giá nhân lực quy đổi theo mặt bằng Junior/Fresher IT Việt Nam (`150.000 – 250.000 VNĐ/giờ`):**
  *(Lưu ý: Tại Task 03, nhóm sử dụng mức quy đổi sinh viên thực hành `95k–120k/h`; sang Đồ án Cuối kỳ chuẩn hóa theo khung Junior/Fresher IT VN `150k–250k/h` để lập ngân sách cơ sở `BAC` và bài toán EVM chuẩn thực tế).*
  - **PM (`Nguyễn Gia Tăng`):** `220.000 VNĐ/giờ`
  - **Dev 1 – Backend & AI (`Lê Thành Hiển`):** `200.000 VNĐ/giờ`
  - **Dev 2 – Frontend & Phần cứng (`Trần Đức Thiện`):** `200.000 VNĐ/giờ`
  - **BA & UI/UX (`Đinh Phúc Đông`):** `180.000 VNĐ/giờ`
  - **QA & Rủi ro (`Ngọ Thị Thu Hà`):** `160.000 VNĐ/giờ`
- **Chi phí trực tiếp hạ tầng, phần cứng & vận hành (kế thừa Task 03 File `05`):** **`1.050.000 VNĐ`**, gồm:
  - `PC-01`: Module cảm biến vân tay `AS608/R307` + USB-TTL = `250.000 VNĐ` (`M1`)
  - `PC-02`: Webcam USB HD 720p/1080p dự phòng = `350.000 VNĐ` (`M1`)
  - `HT-01`: Thuê VPS Demo `1–2 vCPU, 2–4 GB RAM` (2 tháng) = `300.000 VNĐ` (`150.000 đ` tại `M3`, `150.000 đ` tại `M4`)
  - `VH-01`: In ấn báo cáo, tài liệu & dây nối phụ kiện = `150.000 VNĐ` (`M4`)
  - *(5 Laptop cá nhân, Figma Free, GitHub, OpenCV, InsightFace, MySQL/PostgreSQL, Vercel Free, Let's Encrypt SSL = `0 VNĐ`).*
- **Quỹ dự phòng rủi ro ước lượng (Contingency Reserve):** **`10%`** trên tổng chi phí cơ sở (nhân công + hạ tầng/phần cứng).

### 1.2. Tổng hợp dự toán chi phí nhân công quy đổi (sau cân bằng tải Task 03)

| STT | Thành viên | GitHub Username | Vai trò | Tổng giờ `E` sau cân bằng tải (h) | Đơn giá Junior/Fresher IT (VNĐ/h) | Thành tiền (VNĐ) | Tỷ trọng (%) |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **Nguyễn Gia Tăng** | `@nguyengiatang` | PM | 62.00 | 220.000 | **13.640.000** | 21.59% |
| 2 | **Đinh Phúc Đông** | `@dongphucdinh` | BA & UI/UX | 55.00 | 180.000 | **9.900.000** | 15.67% |
| 3 | **Lê Thành Hiển** | `@Hle272` | Dev 1 (Backend & AI) | 81.50 | 200.000 | **16.300.000** | 25.80% |
| 4 | **Trần Đức Thiện** | `@thien2451160828` | Dev 2 (Frontend & Phần cứng) | 73.50 | 200.000 | **14.700.000** | 23.27% |
| 5 | **Ngọ Thị Thu Hà** | `@nthuha06` | QA & Rủi ro | 54.00 | 160.000 | **8.640.000** | 13.68% |
| | **Tổng chi phí nhân công (Base)** | **5 thành viên** | — | **326.00** | **TB: 193.804** | **63.180.000** | **100.00%** |

### 1.3. Tổng hợp Ngân sách cơ sở (`BAC`) và Phân bổ Giá trị kế hoạch (`PV`) theo Milestone

| Milestone (WBS Cấp 2) | Hạn Milestone (TH4) | Giờ công `E` (h) | Chi phí nhân công phân bổ (VNĐ) | Hạ tầng & Phần cứng (VNĐ) | Chi phí cơ sở (VNĐ) | Dự phòng `10%` (VNĐ) | **PV theo Milestone (VNĐ)** | **PV Tích lũy (VNĐ)** | Tỷ trọng BAC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`M1` – GĐ 1: Khởi tạo & xác lập phạm vi** (`1.1.1`–`1.1.3`) | `2026-12-12` | 43.00 | 8.334.000 | 600.000 | 8.934.000 | 893.400 | **9.827.400** | **9.827.400** | 13.91% |
| **`M2` – GĐ 2: Thiết kế kiến trúc, CSDL & UI** (`1.2.1`–`1.2.4`) | `2026-12-23` | 57.00 | 11.047.000 | 0 | 11.047.000 | 1.104.700 | **12.151.700** | **21.979.100** | 17.20% |
| **`M3` – GĐ 3: Xây dựng Core AI, phần cứng & MVP** (`1.3.1`–`1.3.6`) | `2027-01-13` | 154.00 | 29.845.000 | 150.000 | 29.995.000 | 2.999.500 | **32.994.500** | **54.973.600** | 46.70% |
| **`M4` – GĐ 4: Kiểm thử, triển khai & bàn giao** (`1.4.1`–`1.4.3`) | `2027-01-22` | 72.00 | 13.954.000 | 300.000 | 14.254.000 | 1.425.400 | **15.679.400** | **70.653.000** | 22.19% |
| **TỔNG NGÂN SÁCH CƠ SỞ (`BAC`)** | **`2027-01-22`** | **326.00** | **63.180.000** | **1.050.000** | **64.230.000** | **6.423.000** | **70.653.000** | **70.653.000** | **100.00%** |

> **Kết luận BAC:** Tổng ngân sách cơ sở toàn dự án (đã bao gồm `10%` dự phòng rủi ro) là **`BAC = 70.653.000 VNĐ`**.

---

## 2. Phân Tích Giá Trị Đạt Được (EVM) Tại Mốc Giả Lập 50% Thời Gian

### 2.1. Dữ liệu đầu vào tại mốc kiểm tra 50% thời gian (`Ngày 28 / 56 = 2026-12-27`, cuối Tuần 4)
- **Giá trị kế hoạch (`PV`):** Theo tiến độ Baseline, hết Tuần 4 (`2026-12-27`), dự án hoàn thành `100%` `M1`, `100%` `M2` và `45%` khối lượng `M3` (gói `1.3.1` đang chạy, `1.3.2` giữa chừng, `1.3.3` mới khởi động ngày `26/12`):
  $$PV = 9.827.400 + 12.151.700 + (0.45 \times 32.994.500) \approx \mathbf{36.827.100\text{ VNĐ}} \quad (\approx 52.12\%\text{ BAC})$$
- **Giá trị đạt được thực tế (`EV`):** Thực tế hết Tuần 4, `M1` và `M2` đã hoàn thành `100%`, nhưng `M3` chỉ đạt **`31.6%`** (chậm hơn kế hoạch do phát sinh lỗi driver USB-TTL của cảm biến vân tay `AS608/R307` ở gói `1.3.2` và tinh chỉnh API JWT/Import Excel ở gói `1.3.1`):
  $$EV = 9.827.400 + 12.151.700 + 10.428.900 = \mathbf{32.408.000\text{ VNĐ}} \quad (\approx 88.00\%\text{ PV})$$
- **Chi phí thực tế đã bỏ ra (`AC`):** Do Dev 1 và Dev 2 phải dành thêm giờ công xử lý lỗi driver phần cứng và tinh chỉnh ngưỡng AI (`Rework`), chi phí thực tế ghi nhận tại mốc 50% là:
  $$AC = \mathbf{36.009.000\text{ VNĐ}}$$

### 2.2. Bảng tính đầy đủ 6+ chỉ số EVM

| Chỉ số EVM | Công thức | Thay số & Kết quả | Ngưỡng đánh giá | Ý nghĩa thực tế |
| :--- | :--- | :--- | :---: | :--- |
| **SV** *(Chênh lệch tiến độ)* | $SV = EV - PV$ | $32.408.000 - 36.827.100 =$ **`-4.419.100 VNĐ`** | `< 0` | Dự án đang **chậm tiến độ** so với đường cơ sở `PV` tương ứng ~`22.8` giờ công. |
| **CV** *(Chênh lệch chi phí)* | $CV = EV - AC$ | $32.408.000 - 36.009.000 =$ **`-3.601.000 VNĐ`** | `< 0` | Dự án đang **vượt chi phí** so với giá trị tạo ra tương ứng ~`18.6` giờ công. |
| **SPI** *(Chỉ số hiệu suất tiến độ)* | $SPI = \dfrac{EV}{PV}$ | $\dfrac{32.408.000}{36.827.100} =$ **`0.88`** | `< 1.00` | Tiến độ thực tế chỉ đạt **`88%`** kế hoạch (tốc độ chậm `12%`). |
| **CPI** *(Chỉ số hiệu suất chi phí)* | $CPI = \dfrac{EV}{AC}$ | $\dfrac{32.408.000}{36.009.000} =$ **`0.90`** | `< 1.00` | Hiệu suất chi phí đạt **`90%`** (bỏ ra `1` đồng chỉ thu về `0.90` đồng giá trị). |
| **EAC** *(Ước lượng tổng chi phí khi kết thúc)* | $EAC = \dfrac{BAC}{CPI}$ | $\dfrac{70.653.000}{0.90} =$ **`78.503.576 VNĐ`** | `> BAC` | Nếu giữ nguyên hiệu suất `CPI = 0.90`, tổng chi phí dự án khi kết thúc sẽ đội lên `~78.50 triệu VNĐ`. |
| **ETC** *(Chi phí cần thêm đến khi hoàn thành)* | $ETC = EAC - AC$ | $78.503.576 - 36.009.000 =$ **`42.494.576 VNĐ`** | — | Cần thêm `~42.49 triệu VNĐ` chi phí quy đổi để hoàn tất phần việc còn lại (`M3` + `M4`). |
| **VAC** *(Chênh lệch ngân sách lúc kết thúc)* | $VAC = BAC - EAC$ | $70.653.000 - 78.503.576 =$ **`-7.850.576 VNĐ`** | `< 0` | Dự kiến **bội chi `7.850.576 VNĐ`** (`~11.1% BAC`), vượt quá quỹ dự phòng `10%` (`6.423.000 VNĐ`) nếu không can thiệp. |

### 2.3. Kết luận EVM & Hai (02) hành động điều chỉnh bắt buộc (Khớp Bước 6 TH4)
Với `SPI = 0.88` và `CPI = 0.90`, dự án đang nằm trong vùng **cảnh báo kép (chậm tiến độ + vượt chi phí)** trên hai đường găng `CP1` và `CP2`. Nhóm triển khai đồng thời **02 hành động điều chỉnh** (đồng bộ với phương án nén tiến độ ở TH4 File `03`):

1. **Hành động 1 — Fast Tracking bằng API Contract + Mock Data (Cải thiện `SPI` không tăng chi phí `AC`):**
   - Chốt sớm đặc tả Swagger/JSON mẫu để phân hệ Frontend Web (`1.3.3` trên `CP1`) và Giao diện Kiosk (`1.3.4` trên `CP2`) phát triển song song sớm hơn `3` ngày (nâng Lead từ `FS -3d` lên `FS -6d`) mà không phải chờ module AI & cảm biến `1.3.2` xong hẳn.
   - Tác động: Rút ngắn **`-4` ngày** trên `CP2` và **`-2` ngày** trên `CP1`, kéo `SPI` tăng trở lại vùng **`≥ 0.96`** với chi phí phát sinh `0 VNĐ`.
2. **Hành động 2 — Crashing bằng nhân lực nội bộ dư tải + Kiểm soát phạm vi MoSCoW (Cải thiện `CPI` & giữ trần `BAC`):**
   - Điều động 2 thành viên còn dư tải từ TH3 là **Ngọ Thị Thu Hà (`QA` – `64.3%`, đơn giá `160k/h`)** (`+10 h`) và **Nguyễn Gia Tăng (`PM` – `64.6%`)** (`+6 h`) hỗ trợ thu thập/làm sạch dữ liệu mẫu (`1.3.2`) và chạy test hồi quy (`1.4.1`), giải phóng giờ công cho `Dev 1` và `Dev 2` (`200k/h`) tập trung sửa lỗi lõi, tránh phát sinh thêm Rework.
   - Đồng thời áp dụng **nguyên tắc đóng băng MoSCoW**: giữ vững 100% tính năng `Must-have`, sẵn sàng cắt giảm hoặc tối giản gói `Could-have` (`1.3.6` – `12.00 h`, tương đương `~2.400.000 VNĐ`) nếu `CPI` tiếp tục giảm dưới `0.90`, đảm bảo **EAC không vượt trần `BAC = 70.653.000 VNĐ`**.

---

## 3. Sổ Đăng Ký Rủi Ro (Risk Register, Ma Trận $P \times I$ & Kế Hoạch Ứng Phó)

### 3.1. Quy ước chấm điểm và phân loại chiến lược
- **Thang điểm $P$ (Xác suất) & $I$ (Ảnh hưởng):** Từ `1` (Rất thấp) đến `5` (Rất cao). Điểm rủi ro $Score = P \times I$:
  - `16 – 25`: **Nghiêm trọng (Critical)** | `10 – 15`: **Cao (High)** | `5 – 9`: **Trung bình (Medium)** | `1 – 4`: **Thấp (Low)**.
- **4 chiến lược ứng phó chuẩn:** **Mitigate** (Giảm thiểu), **Avoid** (Né tránh), **Transfer** (Chuyển giao), **Accept** (Chấp nhận).
- **Liên kết GitHub Issues (`risk:high`):** 3 rủi ro mức cao/nghiêm trọng nhất (`R-01`, `R-02`, `R-06`) đã được tạo thành 3 Issue riêng gắn nhãn `risk:high` (`#B60205`) trong Milestone `M_FINAL`.

### 3.2. Bảng Sổ đăng ký rủi ro chi tiết (`10` rủi ro thực tế)

| Mã | Nhóm rủi ro | Mô tả rủi ro & Nguyên nhân | P | I | $P \times I$ | Mức độ | Chiến lược | Biện pháp phòng ngừa & Kế hoạch ứng phó | Risk Owner | Issue # (`risk:high`) |
| :-: | :--- | :--- | :-: | :-: | :-: | :---: | :---: | :--- | :--- | :---: |
| **R-01** | Kỹ thuật AI | Độ chính xác nhận dạng khuôn mặt giảm mạnh khi phòng học thiếu sáng, ngược sáng hoặc sinh viên nghiêng mặt, đeo kính. | 4 | 4 | **16** | **Nghiêm trọng** | **Mitigate** | **Phòng ngừa:** Enrollment 3–5 ảnh đa góc, tinh chỉnh ngưỡng `InsightFace/FaceNet` trên tập 10–15 SV.<br>**Ứng phó:** Bổ sung tính năng Giảng viên điểm danh bù/ngoại lệ trên Web. | **Lê Thành Hiển** (`@Hle272`) & **Ngọ Thị Thu Hà** (`@nthuha06`) | [`#24`](https://github.com/nguyengiatang/project-qldacnttt/issues/24) |
| **R-02** | Phần cứng Kiosk | Cảm biến vân tay (`AS608/R307`) lỗi driver USB-TTL/COM, đọc chậm hoặc không nhận khi tay sinh viên ướt, khô, trầy xước. | 4 | 4 | **16** | **Nghiêm trọng** | **Mitigate** | **Phòng ngừa:** Test driver sớm từ gói `1.1.3`; lưu tối thiểu 2 mẫu vân tay/SV.<br>**Ứng phó:** Cho phép xác thực dự phòng (Khuôn mặt + MSSV/mã phiên hoặc GV duyệt ngoại lệ). | **Trần Đức Thiện** (`@thien2451160828`) & **Ngọ Thị Thu Hà** (`@nthuha06`) | [`#25`](https://github.com/nguyengiatang/project-qldacnttt/issues/25) |
| **R-06** | Hạ tầng & WebRTC | Lỗi chứng chỉ HTTPS (SSL/TLS), cấu hình CORS hoặc mất mạng khiến trình duyệt chặn quyền Camera Kiosk khi chạy trên VPS. | 3 | 4 | **12** | **Cao** | **Mitigate** | **Phòng ngừa:** Cấu hình Let's Encrypt SSL + CORS từ sớm ở môi trường thử nghiệm (`1.4.2`).<br>**Ứng phó:** Chuyển sang chạy Demo trực tiếp qua mạng LAN / `localhost` đã cấu hình sẵn. | **Lê Thành Hiển** (`@Hle272`), **Trần Đức Thiện** (`@thien2451160828`) & **Nguyễn Gia Tăng** (`@nguyengiatang`) | [`#26`](https://github.com/nguyengiatang/project-qldacnttt/issues/26) |
| **R-03** | Bảo mật sinh trắc | Nguy cơ lộ lọt dữ liệu sinh trắc học (ảnh mặt, vector đặc trưng, mẫu vân tay) hoặc truy cập trái phép API Kiosk–Server. | 2 | 5 | **10** | **Cao** | **Avoid** | **Phòng ngừa:** Không lưu ảnh thô làm khóa so khớp; mã hóa vector/template trong CSDL, áp dụng JWT + RBAC & HTTPS; xóa ảnh gốc sau nghiệm thu. | **Lê Thành Hiển** (`@Hle272`) | — |
| **R-04** | Chống giả mạo | Gian lận điểm danh bằng ảnh chụp hoặc video trên điện thoại đưa trước Camera Kiosk. | 3 | 4 | **12** | **Cao** | **Mitigate** | **Phòng ngừa:** Bắt buộc xác thực kép (**Khuôn mặt + Vân tay**); tích hợp Liveness Detection cơ bản (nháy mắt/chuyển động) ở gói `1.3.5`. | **Lê Thành Hiển** (`@Hle272`) & **Ngọ Thị Thu Hà** (`@nthuha06`) | — |
| **R-07** | Phạm vi (Scope) | Phát sinh **Scope Creep** (yêu cầu đồng bộ hệ thống tín chỉ nhà trường, nhận dạng CCTV đám đông) gây vỡ tiến độ & BAC. | 3 | 4 | **12** | **Cao** | **Avoid** | **Phòng ngừa:** Khóa Scope Baseline & áp dụng quy trình Change Request 5 bước (đã từ chối `[CR-01]` `#17`); ưu tiên `Must-have` trước `Should`/`Could`. | **Nguyễn Gia Tăng** (`@nguyengiatang`) & **Đinh Phúc Đông** (`@dongphucdinh`) | — |
| **R-05** | Hiệu năng | Thời gian phản hồi nhận dạng tại Kiosk vượt `3–5 giây/lượt` gây ùn tắc đầu giờ học. | 3 | 3 | **9** | **Trung bình** | **Mitigate** | **Phòng ngừa:** Giảm kích thước frame gửi AI (`640×480`), cache vector đặc trưng theo danh sách SV của lớp học phần đang mở phiên. | **Lê Thành Hiển** (`@Hle272`) & **Trần Đức Thiện** (`@thien2451160828`) | — |
| **R-08** | Tiến độ & Lịch thi | Thành viên quá tải do trùng lịch thi giữa kỳ (Tuần 3) & cuối kỳ (Tuần 8) làm chậm đường găng `CP1`/`CP2`. | 3 | 3 | **9** | **Trung bình** | **Accept** | **Phòng ngừa:** Đã trừ `FF = 0.50` cho 2 tuần thi trong TH4; kích hoạt Fast Tracking + Crashing (`Hà`/`Tăng`) nếu `1.3.2` trễ. | **Nguyễn Gia Tăng** (`@nguyengiatang`) | — |
| **R-09** | Tích hợp hệ thống | Xung đột cấu trúc JSON/API giữa Backend (`Dev 1`) và Frontend/Kiosk (`Dev 2`) khi ghép nối các phân hệ. | 3 | 3 | **9** | **Trung bình** | **Mitigate** | **Phòng ngừa:** Chốt sớm đặc tả Swagger/OpenAPI (`1.2.1`) và Mock Data JSON trước khi code song song; Smoke Test sớm trước E2E. | **Đinh Phúc Đông** (`@dongphucdinh`) & **Lê Thành Hiển** (`@Hle272`) | — |
| **R-10** | Thiết bị & Phần cứng | Hư hỏng đột xuất Webcam hoặc cảm biến vân tay gần ngày bảo vệ/quay Video Demo. | 2 | 4 | **8** | **Trung bình** | **Transfer** | **Phòng ngừa:** Mượn/dự phòng thiết bị tương đương tại Lab hoặc sử dụng Webcam tích hợp laptop; quay sẵn Video Demo ngay khi E2E ổn định (`1.4.2`). | **Trần Đức Thiện** (`@thien2451160828`) & **Ngọ Thị Thu Hà** (`@nthuha06`) | — |

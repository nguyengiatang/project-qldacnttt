# 3. Quản Lý Chất Lượng Và Truyền Thông Dự Án

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện:** Lê Thành Hiển (`2451160774` – `@Hle272`, Dev 1 – Backend & AI)
- **Nhiệm vụ:** Nhiệm vụ 05 – Đồ án cuối kỳ (`05-do-an-cuoi-ky` — `[final]`, Issue [`#20`](https://github.com/nguyengiatang/project-qldacnttt/issues/20) – `FINAL-03`, Milestone [`M_FINAL`](https://github.com/nguyengiatang/project-qldacnttt/milestone/5))
- **Tài liệu đối chiếu đồng bộ từ Task 01–04 & Task 05:**
  - TH1: [01_tong_quan_va_muc_tieu.md](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md), [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md), [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - TH2: [01_cau_hinh_github_project.md](../02-github-projects/01_cau_hinh_github_project.md), [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md), [03_phan_cong_va_can_bang_tai.md](../02-github-projects/03_phan_cong_va_can_bang_tai.md)
  - TH3: [01_co_cau_va_nang_luc_nguon_luc.md](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md), [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md), [05_du_toan_chi_phi_va_ha_tang.md](../03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md)
  - TH4: [02_mang_cong_viec_va_duong_gang_cpm.md](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md), [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md)
  - Task 05: [01_tong_hop_du_an_va_baseline.md](./01_tong_hop_du_an_va_baseline.md), [02_chi_phi_evm_va_rui_ro.md](./02_chi_phi_evm_va_rui_ro.md)
  - Hồ sơ thiết kế kỹ thuật: [01_moi_truong_local_dev_va_phan_cung.md](../../../docs/02_ke_hoach/01_moi_truong_local_dev_va_phan_cung.md), [01_kien_truc_va_dac_ta_api.md](../../../src/backend/docs/01_kien_truc_va_dac_ta_api.md), [01_erd_va_mo_ta_bang.md](../../../src/database/01_erd_va_mo_ta_bang.md), [01_luong_giao_dien_sv_gv.md](../../../src/frontend/docs/01_luong_giao_dien_sv_gv.md), [02_luong_giao_dien_admin_kiosk.md](../../../src/frontend/docs/02_luong_giao_dien_admin_kiosk.md)

---

## 1. Kế Hoạch Quản Lý & Đảm Bảo Chất Lượng (QA/QC, Tiêu Chí Nghiệm Thu, FAR/FRR)

### 1.1. Định hướng quản lý chất lượng & Phân tách QA vs. QC (Chương 6 CSE392 / ISO/IEC 25010)
Kế hoạch quản lý chất lượng đảm bảo hệ thống **điểm danh sinh viên bằng khuôn mặt và vân tay** đạt đúng **3 Mục tiêu SMART (`OBJ-S1`–`OBJ-S3`)**, **5 Mục tiêu chi tiết (`OBJ-01`–`OBJ-05`)**, giữ vững **3 Đường cơ sở đã khóa** (`Scope: 16 gói WBS`, `Resource: 326.00 h / BAC 70.653.000 VNĐ`, `Schedule: D_CP = 54 ngày`) và kiểm soát trực tiếp 3 rủi ro trọng yếu đã mở Issue `risk:high` (`R-01` `#24`, `R-02` `#25`, `R-06` `#26`).

| Trục quản lý | Đảm bảo chất lượng (**QA** – Phòng ngừa theo quy trình) | Kiểm soát chất lượng (**QC** – Kiểm tra, đo lường đầu ra) | Phụ trách chính |
| :--- | :--- | :--- | :--- |
| **Phạm vi & Tài liệu** | Khóa Scope Baseline & quy trình Change Request 5 bước (đã từ chối `[CR-01]` `#17`); áp dụng mẫu Issue Template chuẩn và Peer Review trước khi đóng Issue (`In Review → Done`). | Rà soát chéo 100% tiêu chí Checklist định kỳ (`C01–C15` TH3, `S01–S15` TH4, Checklist cuối kỳ), kiểm tra liên kết gãy và tính nhất quán số liệu giữa TH1–TH5. | **PM** (`@nguyengiatang`), **BA** (`@dongphucdinh`), **QA** (`@nthuha06`) |
| **Kiến trúc, Code & API** | Chốt sớm đặc tả Swagger/OpenAPI (`~20` endpoints `/api/v1`) và Mock Data JSON ở `1.2.1` (`#13`) để tránh xung đột tích hợp (`R-09`); chuẩn hóa môi trường Local Dev (`1.1.3` `#12`). | Chạy Unit Test (`pytest`), kiểm thử API/RBAC bằng Postman, kiểm tra ràng buộc 11 bảng CSDL (`UNIQUE(session_id, student_id)`), review mã nguồn trước khi merge nhánh `nhom03-66httt1`. | **Dev 1** (`@Hle272`), **Dev 2** (`@thien2451160828`), **QA** (`@nthuha06`) |
| **AI Sinh trắc & Phần cứng** | Áp dụng quy trình Enrollment chuẩn (`3–5` ảnh đa góc + `≥ 2` mẫu vân tay/SV); tách module AI & Serial (`AS608`/`R307`, `57600` baud) độc lập; thực hiện 2h Pair Work (`GAP-03`) giữa Dev 1 và QA. | Đo thực nghiệm tỷ lệ **FAR/FRR**, độ trễ inference CPU (`< 1s/lượt`), tốc độ toàn luồng Kiosk (`< 3s/lượt`), khả năng chặn ảnh/video giả mạo (`Liveness` – `1.3.5`) trên tập `10–15` SV tình nguyện. | **Dev 1** (`@Hle272`), **Dev 2** (`@thien2451160828`), **QA** (`@nthuha06`) |
| **Bảo mật & Triển khai** | Áp dụng từ khâu thiết kế: không lưu ảnh thô làm khóa so khớp, mã hóa `AES-256-GCM` kèm `encryption_iv`, `JWT` (`HS256` 30p/7d), `X-Kiosk-Key`, `Bcrypt/Argon2`, `HTTPS` + `CORS`. | Kiểm thử vượt quyền RBAC 4 vai trò (`ADMIN`, `LECTURER`, `STUDENT`, `KIOSK`), kiểm thử `challenge_token` hết hạn `30s`, kiểm tra quyền WebRTC Camera qua HTTPS/LAN (`1.4.2`). | **Dev 1** (`@Hle272`), **Dev 2** (`@thien2451160828`), **QA** (`@nthuha06`) |

---

### 1.2. Hệ thống Cổng chất lượng (Quality Gates) & Tiêu chí nghiệm thu (Acceptance Criteria)

Nhóm áp dụng **5 Cổng chất lượng (Quality Gates)** gắn với 4 Milestones tiến độ (`M1`–`M4`) và Milestone đồ án cuối kỳ (`M_FINAL` – sử dụng nhãn `quality-gate` `#0E8A16` trên các Issue [`#18`](https://github.com/nguyengiatang/project-qldacnttt/issues/18), [`#20`](https://github.com/nguyengiatang/project-qldacnttt/issues/20), [`#22`](https://github.com/nguyengiatang/project-qldacnttt/issues/22), [`#23`](https://github.com/nguyengiatang/project-qldacnttt/issues/23), [`#26`](https://github.com/nguyengiatang/project-qldacnttt/issues/26)):

| Cổng chất lượng | Mốc Milestone (TH4 / Final) | Sản phẩm đầu vào cần kiểm duyệt | Tiêu chí vượt cổng (Gate Exit Criteria – Bắt buộc 100%) | Người phê duyệt (`A`) |
| :---: | :---: | :--- | :--- | :---: |
| **QG-1** | **`M1`** (`2026-12-12`) | `#15`, `#16`, `#12` (`1.1.1`–`1.1.3`) | Khóa Scope Baseline (16 gói WBS, 3 mục Out-of-Scope); môi trường Local Dev chạy ổn định; Webcam HD & cảm biến `AS608`/`R307` kết nối thành công cổng USB/COM (`57600` baud). | **PM** (`@nguyengiatang`) |
| **QG-2** | **`M2`** (`2026-12-23`) | `#13`, `#14`, `#10`, `#11` (`1.2.1`–`1.2.4`) | Chốt kiến trúc Client–Server + Edge, đặc tả ~20 RESTful API & chuẩn `AES-256-GCM`; `schema.sql` 11 bảng 3NF chạy không lỗi trên PostgreSQL 15/MySQL 8.0; hoàn tất Wireframe/luồng 4 phân hệ (~15 màn hình). | **PM** (`@nguyengiatang`) & **BA** (`@dongphucdinh`) |
| **QG-3** | **`M3`** (`2027-01-13`) | `#1`–`#4` *(Must)*; `#5` *(Should)*, `#6` *(Could)* | Đạt `100%` chức năng **Must-have** (`1.3.1`–`1.3.4`): JWT/RBAC, Import Excel, Enrollment 2 lớp, Kiosk xác thực kép (`< 3s/lượt`), mở/đóng phiên, điểm danh bù, Export Excel/PDF. Gói `1.3.5` đo xong FAR/FRR & Liveness; gói `1.3.6` triển khai khi không ảnh hưởng `BAC`/`CP`. | **PM** (`@nguyengiatang`) & **QA** (`@nthuha06`) |
| **QG-4** | **`M4`** (`2027-01-22`) | `#7`, `#8`, `#9` (`1.4.1`–`1.4.3`) | Thực thi `100%` (`40/40`) Test Cases; **`0` lỗi Critical (S1), `0` lỗi High (S2) mở**; E2E chạy thông suốt trên VPS có HTTPS/CORS (hoặc LAN dự phòng); đủ `baocao_doan.pdf`, Slide `12–15` trang, Video Demo & PR sạch. | **PM** (`@nguyengiatang`) & **GVHD** |
| **QG-FINAL** | **`M_FINAL`** (`2027-01-12`) | `#18`–`#26` (`05-do-an-cuoi-ky/`) | Đủ 5/5 tệp hồ sơ cuối kỳ khớp 100% số liệu TH1–TH4 (`326.00 h`, `D_CP = 54d`, `BAC = 70.653.000 VNĐ`, `SPI = 0.88`, `CPI = 0.90`); 3 Issue `risk:high` (`#24`–`#26`) có biện pháp kiểm soát rõ; ảnh `board_final.png`, `roadmap_final.png` hợp lệ; `0` tệp rác, `0` commit lên `main`. | **PM** (`@nguyengiatang`) & **QA** (`@nthuha06`) |

#### Tiêu chí nghiệm thu chi tiết theo 4 nhóm thuộc tính chất lượng

| Nhóm thuộc tính | Chỉ tiêu nghiệm thu cụ thể | Ngưỡng đạt chuẩn | Căn cứ tham chiếu |
| :--- | :--- | :---: | :--- |
| **1. Tính đúng đắn chức năng** | Mức độ hoàn thành tính năng **Must-have** cho 4 vai trò (Admin, Giảng viên, Sinh viên, Kiosk); Import Excel/CSV & Export Excel/PDF đúng cấu trúc cột. | **`100%` Must-have** (`0` sai lệch dữ liệu điểm danh) | `02_tuyen_bo_pham_vi.md`, `OBJ-04` |
| **2. Hiệu năng & Khả năng sử dụng** | Thời gian AI inference trên CPU laptop; tổng thời gian 1 lượt điểm danh kép tại Kiosk (mặt + vân tay + hiển thị); tự động reset màn hình Kiosk. | CPU **`< 1.0 s/lượt`**; Kiosk **`< 3.0 s/lượt`**; Reset `3–5 s` | `OBJ-S1`, `R-05`, `02_luong_giao_dien_admin_kiosk.md` |
| **3. Bảo mật & Quyền riêng tư** | Mật khẩu băm `Bcrypt`/`Argon2`; xác thực `JWT` (`30p`/`7d`) + `X-Kiosk-Key`; đặc trưng sinh trắc mã hóa `AES-256-GCM`; chống điểm danh trùng `UNIQUE(session_id, student_id)`; `challenge_token` hết hạn `30s`; đồng thuận & xóa ảnh gốc sau nghiệm thu (NĐ 13/2023/NĐ-CP). | **`100%`** endpoint kiểm soát RBAC; **`0`** ảnh thô/mật khẩu lưu plaintext | `01_kien_truc_va_dac_ta_api.md`, `01_erd_va_mo_ta_bang.md`, `R-03` |
| **4. Độ tin cậy & Quy chuẩn Git** | Tỷ lệ mở thành công WebRTC Camera qua HTTPS/TLS hoặc LAN dự phòng; tuân thủ `README.md` (100% thao tác trong `nhom03-66httt1/` trên nhánh `nhom03-66httt1`). | **`100%`** phiên Demo không treo luồng; **`0`** tệp rác / vi phạm nhánh | `README.md`, `R-06`, `OBJ-S3` |

---

### 1.3. Bộ chỉ số chất lượng sinh trắc học (FAR, FRR, EER, Liveness) & Quy trình đo lường

#### Công thức chuẩn đánh giá độ chính xác sinh trắc học
Gọi $TP$ (True Positive – đúng người, hệ thống chấp nhận), $FN$ (False Negative – đúng người, hệ thống từ chối), $FP$ (False Positive – sai người/giả mạo, hệ thống chấp nhận nhầm), $TN$ (True Negative – sai người/giả mạo, hệ thống từ chối đúng):

$$FAR = \frac{FP}{FP + TN} \times 100\% \qquad\qquad FRR = \frac{FN}{FN + TP} \times 100\%$$

$$GAR = 100\% - FRR \qquad\qquad EER = \text{Giá trị tại điểm ngưỡng } \tau^* \text{ sao cho } FAR(\tau^*) = FRR(\tau^*)$$

**Cơ sở toán học của xác thực kép (Khuôn mặt `AND` Vân tay tại Kiosk):**
Khi kết hợp 2 phương thức sinh trắc độc lập bằng quy tắc bắt buộc khớp đồng thời (`AND` trên cùng `student_id` qua `challenge_token` 30 giây):

$$FAR_{\text{kép}} \approx FAR_{\text{mặt}} \times FAR_{\text{vân tay}} \qquad\qquad FRR_{\text{kép}} \approx 1 - (1 - FRR_{\text{mặt}})(1 - FRR_{\text{vân tay}})$$

> [!IMPORTANT]
> **Ý nghĩa kỹ thuật:** Nếu lớp khuôn mặt đạt $FAR_{\text{mặt}} \le 1.0\%$ và cảm biến vân tay `AS608`/`R307` đạt $FAR_{\text{vân tay}} \le 0.1\%$, thì xác suất điểm danh hộ lọt qua cả 2 lớp giảm xuống chỉ còn $FAR_{\text{kép}} \le \mathbf{0.001\%}$ (gần như bằng `0`). Ngược lại, $FRR_{\text{kép}}$ có xu hướng tăng cộng dồn (nếu $FRR_{\text{mặt}} = 3\%$ và $FRR_{\text{vân tay}} = 3\%$ thì $FRR_{\text{kép}} \approx 5.91\%$). Do đó, nhóm **bắt buộc** phải: (1) thu `3–5` góc khuôn mặt & tối thiểu `2` mẫu vân tay/SV lúc Enrollment, (2) tinh chỉnh ngưỡng tương đồng (`cosine similarity`) cân bằng quanh điểm $EER$, và (3) duy trì cơ chế **Giảng viên điểm danh bù / ngoại lệ** (`R-01`, `R-02`).

#### Bảng ngưỡng mục tiêu chất lượng sinh trắc & chống giả mạo (`1.3.5` & `1.4.1`)

| Lớp / Chỉ số đánh giá | Mục tiêu chấp nhận (Target) | Ngưỡng cảnh báo (Cần tinh chỉnh) | Điều kiện kiểm thử thực nghiệm | Rủi ro kiểm soát |
| :--- | :---: | :---: | :--- | :---: |
| **Khuôn mặt – `FAR`** *(InsightFace / FaceNet)* | **`≤ 1.0%`** | `> 1.5%` | Đối chiếu chéo cặp khác người (Impostor pairs) trong tập `10–15` SV + người lạ ngoài danh sách. | `R-01`, `R-04` |
| **Khuôn mặt – `FRR`** *(Đủ sáng phòng học)* | **`≤ 5.0%`** *(GAR ≥ 95%)* | `> 8.0%` | Sinh viên đứng cách Webcam `0.5–1.0 m`, ánh sáng phòng học bình thường, có/không đeo kính. | `R-01` (`#24`) |
| **Cảm biến vân tay – `FAR` / `FRR`** *(`AS608`/`R307`)* | **`FAR ≤ 0.1%`** \| **`FRR ≤ 5.0%`** | `FRR > 10.0%` | Đã đăng ký `≥ 2` ngón/mẫu; kiểm tra trường hợp tay bình thường, hơi khô/ẩm. | `R-02` (`#25`) |
| **Xác thực kép Kiosk – `FAR_kép` / `FRR_kép`** | **`FAR_kép ≤ 0.05%`** \| **`FRR_kép ≤ 8.0%`** | `FAR_kép > 0.1%` hoặc `FRR_kép > 12%` | Toàn luồng 2 bước (`verify-face` → `challenge_token` → `verify-fingerprint`), cho phép thử lại tối đa `2` lần/bước trước khi chuyển ngoại lệ. | `R-01`, `R-02`, `R-04` |
| **Liveness Detection** *(Anti-spoofing cơ bản)* | **Chặn `≥ 90%`** mẫu giả mạo | `< 80%` | Đưa ảnh in, ảnh hiển thị trên màn hình điện thoại và video tĩnh trước Webcam Kiosk (kiểm tra nháy mắt EAR / chuyển động đầu). | `R-04` |
| **Tốc độ xử lý tại Kiosk (Latency)** | **AI `< 1.0 s`** \| **Tổng `< 3.0 s/lượt`** | Tổng `> 4.0 s/lượt` | Frame gửi AI resize `640×480`, cache vector khuôn mặt của sinh viên thuộc lớp đang mở phiên trên CPU Laptop (`Core i5/Ryzen 5`). | `R-05` |

#### Quy trình đo lường FAR/FRR trên tập mẫu thực nghiệm (Khớp `GAP-03` – TH3 File `03`)
1. **Chuẩn bị tập mẫu (`1.3.2`, QA `@nthuha06` – `7 h`):** Thu thập tự nguyện có xác nhận đồng thuận (**Informed Consent**) từ **`10–15` sinh viên** (`~100–150 MB` gồm `3–5` ảnh mặt đa góc + `≥ 2` mẫu vân tay/SV) kèm `3–5` tình nguyện viên ngoài danh sách đóng vai giả mạo (Impostor).
2. **Xuất log điểm tương đồng (`1.3.5`, Dev 1 `@Hle272` hướng dẫn `2 h` Pair Work cho QA):** Script Python xuất tệp CSV chứa `(attempt_id, true_student_id, predicted_student_id, cosine_similarity, fingerprint_score, liveness_passed, latency_ms, condition)` qua **4 kịch bản môi trường**: (A) Ánh sáng chuẩn, (B) Thiếu sáng/ngược sáng, (C) Nghiêng mặt/đeo kính, (D) Tay khô/ẩm & tấn công ảnh/video điện thoại.
3. **Quét ngưỡng & chốt cấu hình (`1.3.5` & `1.4.1`):** Quét ngưỡng `cosine_similarity` từ `0.35` đến `0.75` (bước `0.05`) để vẽ đường cong `FAR–FRR`, chọn ngưỡng vận hành $\tau^*$ tối ưu ưu tiên bảo mật (`FAR` thấp) và lưu báo cáo định lượng vào hồ sơ `1.4.1`.

---

## 2. Kế Hoạch Kiểm Thử & Kiểm Soát Lỗi (Test Plan, Test Metrics)

### 2.1. Chiến lược, Phạm vi & Lịch trình kiểm thử (Đồng bộ TH3 & TH4)
Kế hoạch kiểm thử kế thừa chiến lược **Early QA** từ TH3 File `03` và khung lịch Baseline CPM từ TH4 File `03`:
- **Phạm vi thực thi:** Gói **`1.4.1`** ([`#7`](https://github.com/nguyengiatang/project-qldacnttt/issues/7), `27.00 h`, CP: `2027-01-07` → `2027-01-16`, Early QA chuẩn bị khung & Test Case từ `2026-12-06`), phối hợp **`1.3.5`** ([`#5`](https://github.com/nguyengiatang/project-qldacnttt/issues/5), `19.00 h`, đo FAR/FRR) và **`1.4.2`** ([`#8`](https://github.com/nguyengiatang/project-qldacnttt/issues/8), `21.00 h`, CP: `2027-01-15` → `2027-01-21`, E2E & triển khai).
- **Nhân sự tham gia:** **Ngọ Thị Thu Hà (`@nthuha06`)** chủ trì QA; **Lê Thành Hiển (`@Hle272`)** sửa lỗi Backend/AI/HTTPS; **Trần Đức Thiện (`@thien2451160828`)** sửa lỗi Frontend/Kiosk/Phần cứng; **Nguyễn Gia Tăng (`@nguyengiatang`)** & **Đinh Phúc Đông (`@dongphucdinh`)** tham gia UAT và hỗ trợ hồi quy khi kích hoạt phương án Crashing (`+16 h` theo TH4 Bước 6 & EVM Mục 2.3).
- **5 cấp độ kiểm thử áp dụng:**
  1. **Unit & Component Testing:** Dùng `pytest` kiểm tra hàm mã hóa/giải mã `AES-256-GCM`, tạo/kiểm chứng `JWT`, parser Import Excel và tính toán trạng thái *Đúng giờ / Đi muộn / Vắng*.
  2. **API & Security Testing:** Dùng Postman / Swagger UI kiểm thử ~20 endpoints `/api/v1/...`, ma trận RBAC 4 vai trò (`ADMIN`, `LECTURER`, `STUDENT`, `KIOSK`), kiểm tra hết hạn `challenge_token` (`30s`) và chống trùng `UNIQUE(session_id, student_id)`.
  3. **Biometric & Hardware Testing:** Kiểm thử Webcam HD (`720p/1080p`, `30fps`) và cảm biến `AS608`/`R307` (`57600` baud) dưới 4 điều kiện môi trường, đo FAR/FRR, Liveness và độ trễ `< 3s/lượt`.
  4. **Integration & End-to-End (E2E) Testing:** Kiểm thử luồng khép kín từ *Admin Import Excel → Enrollment 2 lớp → GV mở phiên → SV quét Kiosk → Màn hình GV cập nhật SSE Real-time → GV điểm danh bù → Xuất báo cáo Excel/PDF → SV tra cứu % chuyên cần*.
  5. **Deployment & UAT Testing:** Kiểm thử triển khai trên VPS (Nginx + Let's Encrypt HTTPS TLS 1.2/1.3 + CORS) cho trình duyệt cấp quyền WebRTC Camera, đồng thời diễn tập kịch bản dự phòng **Docker Localhost / LAN** (`R-06`).

---

### 2.2. Cấu trúc Bộ kịch bản kiểm thử (`40` Test Cases) & Danh sách Test Cases tiêu biểu

Khớp với cơ sở ước lượng **`~40 Test Cases`** tại TH3 File `02` (`1.4.1`) và File `05`, bộ kịch bản kiểm thử được phân bổ theo 6 nhóm:

| Nhóm kiểm thử | Số lượng TC | Phạm vi kiểm tra chính | Mức ưu tiên | Công cụ thực thi |
| :--- | :---: | :--- | :---: | :--- |
| **1. Xác thực JWT & Phân quyền RBAC** | **6** | Đăng nhập, Refresh/Logout, chặn truy cập trái quyền giữa 4 vai trò, khóa tài khoản, băm mật khẩu. | Must-have | Postman, `pytest` |
| **2. Quản trị Danh mục & Import Excel** | **6** | CRUD Môn/Lớp HP/Lịch học/Kiosk; Import Excel hợp lệ, sai định dạng cột, trùng MSSV. | Must-have | Postman, Chrome |
| **3. Đăng ký Sinh trắc học (Enrollment)** | **5** | Chụp đa góc mặt, quét 2 mẫu vân tay, kiểm tra lưu `AES-256-GCM` & `encryption_iv` trong bảng `biometrics`. | Must-have | Kiosk UI, PostgreSQL |
| **4. Điểm danh Kiosk Xác thực kép & Phần cứng** | **10** | Luồng thành công (Đúng giờ/Đi muộn), sai người ở bước 2, hết hạn `challenge_token`, chống điểm danh trùng, thiếu sáng/đeo kính (`R-01`), tay ướt/lỗi COM (`R-02`). | Must-have | Webcam HD, `AS608/R307`, Chrome |
| **5. Nghiệp vụ GV/SV, Báo cáo & Real-time/Liveness** | **8** | Mở/đóng phiên, cập nhật SSE Real-time, điểm danh bù có audit log (`updated_by`, `reason`), Export Excel/PDF, SV xem % chuyên cần, Liveness chống ảnh/video (`1.3.5`), đơn xin nghỉ (`1.3.6`). | Must / Should / Could | Chrome DevTools, OpenCV |
| **6. Hiệu năng, Tích hợp E2E & Triển khai HTTPS/CORS** | **5** | Độ trễ CPU `< 1s` & Kiosk `< 3s` (`R-05`), luồng E2E khép kín, WebRTC Camera trên VPS HTTPS & fallback LAN (`R-06`). | Must-have | Script Python, VPS/LAN |
| **Tổng cộng bộ Test Suite** | **40** | **Bao phủ 100% chức năng Must-have, 100% nhóm API và 100% rủi ro kỹ thuật trọng yếu** | — | — |

#### Mười hai (12) Kịch bản kiểm thử (Test Cases) trọng yếu tiêu biểu

| Mã TC | Phân hệ / WBS | Tên kịch bản kiểm thử | Điều kiện tiền đề & Bước thực hiện | Kết quả kỳ vọng (Expected Result) | Mức độ / Rủi ro |
| :---: | :---: | :--- | :--- | :--- | :---: |
| **TC-01** | Auth/RBAC (`1.3.1`) | Chặn sinh viên truy cập API quản trị của Admin | Đăng nhập bằng tài khoản `STUDENT` lấy JWT; gọi `POST /api/v1/biometrics/enroll/face` và `GET /api/v1/users`. | Hệ thống trả về mã **`403 Forbidden`**, không lộ dữ liệu và ghi log truy cập trái phép. | Critical (`R-03`) |
| **TC-02** | Danh mục (`1.3.1`) | Import danh sách SV từ Excel có dòng lỗi/trùng MSSV | Admin tải lên file `.xlsx` gồm 15 dòng (13 hợp lệ, 1 trùng MSSV, 1 thiếu email) tại `/classes/{id}/import-students`. | Hệ thống kiểm tra hợp lệ, báo rõ số dòng lỗi + nguyên nhân, không làm hỏng dữ liệu hiện có trong DB. | High |
| **TC-03** | Enrollment (`1.3.2`) | Đăng ký sinh trắc kép & kiểm tra mã hóa CSDL | Admin thực hiện chụp `3` góc mặt + quét `2` mẫu vân tay cho SV `2451160774`; truy vấn trực tiếp bảng `biometrics`. | Bản ghi lưu `biometric_type` (`FACE`/`FINGERPRINT`), `encrypted_template` ở dạng mã hóa `AES-256-GCM` kèm `encryption_iv`, không lưu ảnh gốc plaintext. | Critical (`R-03`) |
| **TC-04** | Kiosk (`1.3.4`) | Điểm danh xác thực kép thành công (Happy Path) | GV đã mở phiên ca học; SV đứng trước Webcam → xác thực mặt → đặt đúng ngón tay lên `AS608`/`R307` trong `< 30s`. | Trả JSON `success: true`, ghi `attendance_records` trạng thái `PRESENT`/`LATE`, Kiosk hiện nền xanh/vàng + họ tên + MSSV trong **`< 3s`** và reset sau `3–5s`. | Critical (`R-05`) |
| **TC-05** | Kiosk (`1.3.4`) | Chống điểm danh hộ (Mặt SV A + Vân tay SV B) | SV A quét khuôn mặt thành công (nhận `challenge_token`), nhưng SV B đặt ngón tay lên cảm biến vân tay. | API `/verify-fingerprint` từ chối (`400/401`), Kiosk báo đỏ *"Xác thực thất bại / Sai người"*, không tạo bản ghi `attendance_records`. | Critical (`R-04`) |
| **TC-06** | Kiosk (`1.3.4`) | Chống điểm danh trùng trong cùng 1 phiên | SV đã điểm danh thành công ở `TC-04`, tiếp tục quét lại khuôn mặt và vân tay trong cùng phiên đang mở. | Hệ thống nhận diện đã điểm danh (nhờ ràng buộc `UNIQUE(session_id, student_id)`), trả thông báo *"Đã ghi nhận điểm danh lúc HH:mm"*, không tạo dòng trùng. | High |
| **TC-07** | AI/Kiosk (`1.3.2`) | Nhận dạng khuôn mặt trong điều kiện thiếu sáng / đeo kính | Thử nghiệm 10 lượt trên tập mẫu SV ở góc phòng thiếu sáng và khi SV đeo kính cận hoặc nghiêng mặt `15°–20°`. | Tỷ lệ `FRR` giữ trong ngưỡng chấp nhận; nếu thất bại sau 2 lần thử, hệ thống hướng dẫn điều chỉnh tư thế hoặc chuyển luồng GV điểm danh bù. | High (`R-01` `#24`) |
| **TC-08** | Phần cứng (`1.3.2`) | Xử lý lỗi ngắt cổng COM hoặc tay ướt trên `AS608`/`R307` | Rút tạm cáp USB-TTL hoặc thử quét với ngón tay ẩm trong khi phiên điểm danh đang mở. | Kiosk bắt lỗi ngoại lệ không bị treo ứng dụng, hiển thị cảnh báo mất kết nối/thử lại và cho phép chuyển sang chế độ xác thực dự phòng / GV duyệt ngoại lệ. | High (`R-02` `#25`) |
| **TC-09** | Anti-spoof (`1.3.5`) | Chặn giả mạo bằng ảnh chụp/video trên điện thoại | Đưa ảnh chân dung HD hoặc video tĩnh của SV trên màn hình điện thoại trước Webcam Kiosk khi bật Liveness Detection. | Module Liveness phát hiện không có nháy mắt/chuyển động tự nhiên, chặn yêu cầu ở bước 1 (`≥ 90%` số lượt thử), không cấp `challenge_token`. | High (`R-04`) |
| **TC-10** | GV Web (`1.3.3`) | Cập nhật Real-time & Điểm danh bù kèm Audit Log | GV mở `/lecturer/sessions/:id`; SV điểm danh tại Kiosk (`TC-04`); GV sửa thủ công 1 SV từ `ABSENT` → `PRESENT` kèm lý do *"Tay bị băng bó"*. | Bảng GV tự động cập nhật SSE không cần F5; thao tác điểm danh bù lưu đủ `updated_by` và `reason` trong `attendance_records`. | High |
| **TC-11** | Báo cáo (`1.3.3`) | Xuất báo cáo chuyên cần Excel/PDF & đối chiếu % SV | Sau khi đóng phiên, GV nhấn Xuất Excel & PDF tại `/lecturer/reports`; SV đăng nhập xem `/student/attendance`. | File Excel/PDF tải về mở được, số buổi *Có mặt / Đi muộn / Vắng* và `% chuyên cần` khớp `100%` giữa file xuất và màn hình của SV. | High |
| **TC-12** | Triển khai (`1.4.2`) | Kiểm tra WebRTC Camera qua HTTPS/CORS & Fallback LAN | Truy cập Frontend trên Vercel/Nginx kết nối Backend VPS có Let's Encrypt SSL; giả lập mất Internet chuyển sang Docker LAN/`localhost`. | Trình duyệt cấp quyền Camera không lỗi Mixed Content/CORS; kịch bản dự phòng LAN khởi động và điểm danh thành công trong `< 5 phút`. | Critical (`R-06` `#26`) |

---

### 2.3. Quy trình kiểm soát lỗi (Bug Life Cycle), Phân loại mức độ & SLA xử lý

Mọi lỗi phát hiện trong `1.4.1`–`1.4.2` được quản lý tập trung bằng GitHub Issues (gắn nhãn loại lỗi và mức ưu tiên), vận hành theo vòng đời khép kín 6 trạng thái:

```mermaid
flowchart LR
    A["1. New (QA ghi nhận bug + log/ảnh)"] --> B["2. Assigned (PM/QA gán Dev 1 hoặc Dev 2)"]
    B --> C["3. In Progress (Dev tái hiện & sửa mã nguồn)"]
    C --> D["4. Fixed (Commit kèm Refs/Fixes + PR)"]
    D --> E["5. Retest (QA chạy lại TC & test hồi quy)"]
    E -- "Đạt 100%" --> F["6. Closed (Đóng Issue)"]
    E -- "Còn lỗi / phát sinh lỗi mới" --> G["Reopened (Trả lại Dev kèm bằng chứng)"]
    G --> C
```

| Mức độ nghiêm trọng (Severity) | Định nghĩa & Ví dụ cụ thể trong đề tài | Mức ưu tiên | SLA phản hồi & xử lý | Điều kiện nghiệm thu Gate |
| :---: | :--- | :---: | :---: | :---: |
| **S1 – Critical (Blocker)** | Treo hệ thống, lỗi xác thực kép cho phép người lạ điểm danh (`FAR` vỡ ngưỡng), rò rỉ dữ liệu sinh trắc chưa mã hóa, trình duyệt chặn Camera WebRTC trên môi trường Demo, sai lệch dữ liệu CSDL. | `priority:high` *(Khẩn cấp)* | Phản hồi **`≤ 4 giờ`**; Sửa xong **`≤ 24 giờ`** | **Bắt buộc `0` lỗi S1 mở** mới được qua `QG-3`/`QG-4`. |
| **S2 – High (Major)** | Lỗi chức năng `Must-have` (Import Excel thất bại, không xuất được PDF/Excel, không mở/đóng được phiên, cảm biến vân tay `AS608` không đọc được tín hiệu sau khi khởi động lại). | `priority:high` | Phản hồi **`≤ 12 giờ`**; Sửa xong **`≤ 48 giờ`** | **Bắt buộc `0` lỗi S2 mở** trước khi đóng `1.4.2`. |
| **S3 – Medium (Minor)** | Lỗi chức năng `Should-have`/`Could-have`, lỗi thông báo hiển thị chưa rõ, tốc độ phản hồi Kiosk ở ngưỡng `3–4 giây` (chưa treo luồng), lệch bố cục giao diện ở độ phân giải nhỏ. | `priority:medium` | Sửa trong **`3–4 ngày`** (trong tuần hiện tại) | Cho phép tồn đọng tối đa **`≤ 3` lỗi S3** đã có workaround & ghi nhận rõ. |
| **S4 – Low (Trivial)** | Lỗi chính tả giao diện, khoảng cách/căn lề nhỏ, gợi ý cải thiện UX không ảnh hưởng nghiệp vụ. | `priority:low` | Sửa khi còn quỹ thời gian hoặc ghi nhận Backlog | Không chặn nghiệm thu. |

---

### 2.4. Bộ chỉ số đo lường kiểm thử (Test Metrics) & Tiêu chí Entry / Exit

| Mã chỉ số | Tên chỉ số (Test Metric) | Công thức tính | Ngưỡng mục tiêu | Ý nghĩa giám sát |
| :---: | :--- | :--- | :---: | :--- |
| **TM-01** | **Tỷ lệ thực thi Test Case** *(Execution Rate)* | $\dfrac{\text{Số TC đã chạy}}{\text{Tổng số TC kế hoạch (40)}} \times 100\%$ | **`100%`** | Đảm bảo không bỏ sót kịch bản nào trước khi bàn giao. |
| **TM-02** | **Tỷ lệ kiểm thử đạt** *(Test Pass Rate)* | $\dfrac{\text{Số TC đạt (Pass)}}{\text{Tổng số TC đã chạy}} \times 100\%$ | **`≥ 95%` tổng thể**<br>**`100%` nhóm Must-have** | Đánh giá độ chín của sản phẩm trước khi triển khai Demo. |
| **TM-03** | **Hiệu quả loại bỏ lỗi** *(DRE – Defect Removal Efficiency)* | $\dfrac{\text{Số lỗi phát hiện & sửa trong Test}}{\text{Tổng lỗi phát hiện (Test + Demo/UAT)}} \times 100\%$ | **`≥ 90%`** | Phản ánh năng lực kiểm soát chất lượng của QA & Dev. |
| **TM-04** | **Tỷ lệ lỗi mở lại** *(Bug Reopen Rate)* | $\dfrac{\text{Số bug bị Reopened}}{\text{Tổng số bug đã đánh dấu Fixed}} \times 100\%$ | **`< 10%`** | Kiểm soát chất lượng sửa lỗi (tránh làm tăng Rework/AC trong EVM). |
| **TM-05** | **Số lỗi nghiêm trọng mở** *(Open S1/S2 Defects)* | Đếm trực tiếp các Issue bug `S1`/`S2` chưa ở trạng thái `Closed` | **`0` lỗi S1, `0` lỗi S2** | Điều kiện cứng cho Cổng chất lượng `QG-4`. |
| **TM-06** | **Thời gian sửa lỗi trung bình** *(MTTR)* | $\dfrac{\sum (\text{Thời điểm Fixed} - \text{Thời điểm Assigned})}{\text{Tổng số bug đã sửa}}$ | **`≤ 24 h`** (với S1)<br>**`≤ 48 h`** (với S2) | Đảm bảo tiến độ trên đường găng `1.4.1 → 1.4.2`. |

- **Tiêu chí bắt đầu kiểm thử (Entry Criteria – `1.4.1`):** Hoàn thành mã nguồn `1.3.1`–`1.3.4`, môi trường Local/Test DB chạy ổn định với `schema.sql`, bộ dữ liệu mẫu `10–15` SV & file Excel giả lập đã sẵn sàng, `40` Test Cases được BA và PM duyệt.
- **Tiêu chí kết thúc kiểm thử (Exit Criteria – `1.4.1` & `1.4.2`):** Đạt `100%` `TM-01`, `TM-02` (`100%` Must-have), `0` lỗi `S1`/`S2` mở, chỉ số `FAR/FRR` và độ trễ `< 3s/lượt` đạt ngưỡng bảng `1.3`, hoàn thiện Test Report và biên bản kiểm thử E2E.

---

## 3. Ma Trận & Kế Hoạch Truyền Thông Dự Án (Communication Plan & Biên Bản Họp)

### 3.1. Phân tích kênh truyền thông & Ma trận Truyền thông Dự án (Communication Matrix)
- **Quy mô kênh truyền thông:** Theo công thức quản trị truyền thông dự án (Chương 7/10 CSE392), số kênh giao tiếp giữa $n$ bên liên quan là $C = \dfrac{n(n-1)}{2}$:
  - **Nội bộ nhóm (`5` thành viên):** $C_{\text{nội bộ}} = \dfrac{5 \times 4}{2} = \mathbf{10\text{ kênh}}$.
  - **Bao gồm Giảng viên hướng dẫn (`6` bên trực tiếp):** $C_{\text{tổng}} = \dfrac{6 \times 5}{2} = \mathbf{15\text{ kênh}}$.
- Để tránh phân mảnh và thất lạc thông tin trên `15` kênh, nhóm chuẩn hóa **một nguồn sự thật duy nhất (Single Source of Truth)** trên **GitHub Repository (`nhom03-66httt1`) & GitHub Project `#5`**, kết hợp lịch họp định kỳ **2 lần/tuần (Thứ 4 & Chủ nhật)** đã thống nhất từ TH3.

| STT | Hạng mục truyền thông | Mục đích & Nội dung chính | Đối tượng nhận (Audience) | Người gửi / Chủ trì | Kênh & Công cụ | Tần suất / Thời điểm | Đầu ra lưu vết (Artifact) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Họp rà soát tiến độ & cân bằng tải định kỳ** | Cập nhật tiến độ Issue theo 5 cột Kanban, đối chiếu đường găng `CP1`/`CP2`, kiểm tra tải `Utilization %` và xử lý vướng mắc phần cứng/AI. | Toàn nhóm (`5/5` TV) | **PM** (`@nguyengiatang`) chủ trì; **BA/QA** ghi biên bản | Họp trực tiếp / Google Meet / Discord | **2 lần/tuần** *(Thứ 4 & Chủ nhật)* | Biên bản họp nhóm & cập nhật trạng thái thẻ trên Project `#5` |
| **2** | **Đồng bộ kỹ thuật & Review sản phẩm hằng ngày** | Trao đổi chi tiết đặc tả API/ERD, bình luận tiến độ trong Issue, gắn `Refs #id`/`Closes #id` trong commit và duyệt chéo `In Review → Done`. | Toàn nhóm (trọng tâm `Dev 1`, `Dev 2`, `BA`, `QA`) | Thành viên phụ trách Issue (`R`) | **GitHub Issues, Pull Requests & Project `#5`** | Hằng ngày / ngay khi có commit mới | Lịch sử Commit, Comment Review & trạng thái Board |
| **3** | **Trao đổi nhanh & Cảnh báo tắc nghẽn (`Blocked`)** | Phối hợp Pair Work (Hiển–Thiện phần Kiosk; Hiển–Hà đo FAR/FRR), báo ngay khi phát sinh lỗi driver, mất mạng hoặc trùng lịch thi (`R-08`). | Toàn nhóm (`5/5` TV) | Mọi thành viên | Nhóm Chat **Zalo / Messenger** | Thời gian thực *(SLA phản hồi `≤ 4h` cho việc găng)* | Nhãn `blocked` / `risk:high` trên GitHub Issue liên quan |
| **4** | **Báo cáo cột mốc Milestone & Rà soát EVM/Rủi ro** | Tổng hợp tỷ lệ hoàn thành WBS, chỉ số `SPI`/`CPI`, trạng thái 10 rủi ro (`R-01`–`R-10`) và kích hoạt Fast Tracking/Crashing nếu cần. | Toàn nhóm (`5/5` TV) & **GVHD** *(khi cần)* | **PM** (`@nguyengiatang`) & **QA** (`@nthuha06`) | Tài liệu Markdown trên GitHub & họp chốt mốc | Cuối mỗi giai đoạn (`M1`–`M4`) & mốc 50% (`2026-12-27`) | Báo cáo EVM, Risk Register (`02_...md`) & ảnh Roadmap |
| **5** | **Đề xuất & Phê duyệt thay đổi phạm vi (`CR`)** | Tiếp nhận yêu cầu thay đổi, phân tích tác động Scope/WBS/Effort/Risk theo quy trình 5 bước, xin ý kiến GVHD nếu chạm Out-of-Scope hoặc mốc nộp. | **PM**, **BA**, **GVHD** (nếu CR lớn) & Toàn nhóm | Người đề xuất → **BA** phân tích → **PM** phê duyệt | GitHub Issue (`type:change-request`) + Email/Trực tiếp với GVHD | Khi phát sinh *(đã thực hành `[CR-01]` `#17`)* | Nhật ký Change Log (`04_raci_va_kiem_soat_pham_vi.md`) |
| **6** | **Báo cáo định hướng, Nộp bài & Bảo vệ đồ án** | Trình bày tiến độ trên lớp, tiếp thu nhận xét phản biện sửa lỗi tồn đọng TH1–TH4, mở Pull Request `[Nộp bài] nhom03-66httt1` về nhánh `main` và bảo vệ cuối kỳ. | **GVHD (Đỗ Oanh Cường)** & Hội đồng chấm đồ án | **PM** (`@nguyengiatang`) đại diện nhóm | Trực tiếp trên lớp, Email (`@e.tlu.edu.vn`), **GitHub Pull Request** | Theo từng hạn nộp TH1–TH4 & Đồ án cuối kỳ (`M_FINAL`) | Hồ sơ `projects/01-nckh/`, `baocao_doan.pdf`, Slide, Video Demo & PR |

---

### 3.2. Quy chuẩn truyền thông Git/GitHub & Cơ chế báo cáo vượt cấp (Escalation Protocol)

#### Quy chuẩn cộng tác Git/GitHub (Khớp `README.md` & TH2)
- **Định dạng Commit bắt buộc:** `<type>(nhom03-66httt1): [<taskXX|final>] <mô tả ngắn không dấu> (Refs/Closes #<id>)` — chỉ thao tác trong `nhom03-66httt1/` trên nhánh `nhom03-66httt1`, chạy `git pull --rebase origin nhom03-66httt1` trước khi push.
- **Kỷ luật bảng Kanban (`Project #5`):** Không tự ý chuyển Issue từ `In Progress` sang `Done` khi chưa qua `In Review` có kiểm tra chéo (`Peer Review`) theo Definition of Done.
- **SLA phản hồi thông tin:** Tin nhắn/Issue thông thường phản hồi trong **`≤ 12 giờ`**; Issue thuộc Đường găng (`critical-path`), lỗi `S1` hoặc rủi ro `risk:high` (`#24`, `#25`, `#26`) phản hồi trong **`≤ 4 giờ`**.

#### Cơ chế xử lý sự cố và leo thang (Escalation Matrix)
| Cấp độ | Ngưỡng kích hoạt (Trigger) | Người tiếp nhận & Hành động bắt buộc | Thời gian xử lý tối đa |
| :---: | :--- | :--- | :---: |
| **Cấp 1 (Kỹ thuật nội bộ)** | Xung đột API/JSON (`R-09`), lỗi bug `S2`/`S3`, thành viên vướng kỹ năng (`GAP-01`–`GAP-04`). | Trao đổi trực tiếp giữa thành viên thực hiện và người **Backup** (`SPOF-01`–`SPOF-04`) qua Pair Work / GitHub Issue comment. | **`≤ 24 giờ`** |
| **Cấp 2 (Quản trị dự án – PM)** | Gói Đường găng (`CP1`/`CP2`) trễ `> 2 ngày`, thành viên quá tải `> 85%` (`R-08`), `SPI < 0.90` hoặc `CPI < 0.90` (như mốc `2026-12-27`), cảm biến hỏng đột xuất (`R-02`/`R-10`). | Báo ngay **PM (`@nguyengiatang`)**; họp khẩn toàn nhóm, kích hoạt **Fast Tracking (Mock API)** + **Crashing** (`Hà`/`Tăng`) hoặc đóng băng `Could-have` (`1.3.6`) / kích hoạt dự phòng LAN. | **`≤ 12 giờ`** kể từ khi phát hiện |
| **Cấp 3 (Cấp phê duyệt – GVHD)** | Đề xuất thay đổi chạm **Out-of-Scope** (`CR` mức lớn), nguy cơ không kịp hạn chót học phần `2027-01-24` hoặc thay đổi cấu trúc sản phẩm bàn giao. | **PM** tổng hợp báo cáo tác động (BA/QA thẩm định) và báo cáo xin chỉ đạo trực tiếp từ **GVHD (Đỗ Oanh Cường)** qua Email / buổi học trên lớp. | **`≤ 24 giờ`** |

---

### 3.3. Tổng hợp Biên bản họp nhóm tiêu biểu (Meeting Minutes)

Dưới đây là **04 Biên bản họp nhóm chính thức** xuyên suốt 4 giai đoạn dự án (kế thừa và chuẩn hóa toàn bộ quyết định thực tế từ TH1–TH4 đến khởi động Đồ án cuối kỳ `M_FINAL`):

#### Biên bản họp số 01 — Khởi tạo dự án, Phân vai & Chốt Phạm vi / WBS
- **Thời gian:** `2026-11-30` (Tuần 1 – Khởi tạo dự án) | **Hình thức:** Họp trực tiếp & trực tuyến
- **Thành phần tham dự (`5/5`):** Nguyễn Gia Tăng (`PM` – Chủ trì), Đinh Phúc Đông (`BA` – Thư ký), Lê Thành Hiển (`Dev 1`), Trần Đức Thiện (`Dev 2`), Ngọ Thị Thu Hà (`QA`).
- **Nội dung & Quyết định đã chốt:**
  1. Thống nhất tên đề tài NCKH: *Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay* và cấu trúc nhánh/thư mục chuẩn `nhom03-66httt1/` theo `README.md`.
  2. Chốt phân vai 5 thành viên theo thế mạnh (`PM`, `BA`, `Dev 1` Backend/DB/AI, `Dev 2` Frontend/Phần cứng, `QA` Kiểm thử & Rủi ro).
  3. Chốt ranh giới **In-Scope** (MoSCoW) và **Out-of-Scope** (không tích hợp trực tiếp hệ thống tín chỉ nhà trường, không nhận dạng đám đông CCTV, không tự chế tạo bo mạch, không mua GPU rời).
  4. Chốt cây **WBS 3 cấp gồm 4 giai đoạn – 16 gói công việc (`1.1.1`–`1.4.3`)** và ma trận **RACI** ánh xạ 1–1.
- **Action Items:** Hoàn thiện `danhsachnhom.md` và 4 tệp Task 01 (`01-pham-vi-du-an/`), đóng Issue `#15` (`1.1.1`) và `#16` (`1.1.2`) đúng hạn `M1`.

#### Biên bản họp số 02 — Ánh xạ GitHub Projects, Đánh giá Rủi ro & Xử lý `[CR-01]`
- **Thời gian:** `2026-12-09` & phiên rà soát `2026-12-12` (Tuần 2 – Chuyển tiếp GĐ 1 → GĐ 2) | **Hình thức:** Họp trực tuyến & thao tác trực tiếp trên GitHub
- **Thành phần tham dự (`5/5`):** Đủ 5/5 thành viên (Nguyễn Gia Tăng chủ trì; Ngọ Thị Thu Hà chủ trì phần rủi ro).
- **Nội dung & Quyết định đã chốt:**
  1. Ánh xạ đủ `16/16` gói WBS lên GitHub Project `#5` (`3` Views: Table, Board 5 cột, Roadmap), `4` Milestones và `11` Labels chuẩn; thực hành mô phỏng vòng đời hoàn chỉnh trên `#10` (`174e775`) và `#11` (`7c3175a`).
  2. Xác định 2 rủi ro **Nghiêm trọng (`16/25đ`)**: `R-01` (ánh sáng/góc mặt) và `R-02` (driver USB-TTL/tay ướt trên `AS608`/`R307`); chốt giải pháp bắt buộc thu đa góc mặt, lưu `≥ 2` mẫu vân tay/SV và xây dựng luồng **điểm danh bù / ngoại lệ** cho Giảng viên.
  3. **Quyết định xử lý `[CR-01]` (Issue [`#17`](https://github.com/nguyengiatang/project-qldacnttt/issues/17)):** Từ chối yêu cầu tích hợp API hai chiều trực tiếp với hệ thống tín chỉ nhà trường do chạm `Out-of-scope` (`R-07`) và phát sinh `+40–55 h`; đóng `#17` với trạng thái **`Closed as not planned`**, giữ vững giải pháp Import Excel/CSV & Export Excel/PDF.
  4. Thống nhất lịch họp & cập nhật Kanban cố định **Thứ 4 & Chủ nhật hàng tuần**, bắt buộc `git pull --rebase` trước khi push.
- **Action Items:** Hoàn thiện và đóng các gói thiết kế `1.1.3` (`#12`), `1.2.1` (`#13`), `1.2.2` (`#14`); QA khởi động **Early QA** soạn khung Test Plan/Case song song.

#### Biên bản họp số 03 — Chốt Cân bằng Nguồn lực (TH3) & Đường cơ sở Tiến độ CPM (TH4)
- **Thời gian:** `2026-12-20` (Cuối Tuần 3 – Kết thúc tuần thi giữa kỳ `FF = 0.50`) | **Hình thức:** Họp trực tuyến
- **Thành phần tham dự (`5/5`):** Đủ 5/5 thành viên (Nguyễn Gia Tăng chủ trì; Đinh Phúc Đông trình bày CPM; Trần Đức Thiện trình bày `Z-score` & nén tiến độ).
- **Nội dung & Quyết định đã chốt:**
  1. **Khóa Resource Baseline (TH3):** Tổng PERT `E = 326.00 h` (`+48.90 h` dự phòng 15%); phê duyệt phương án cân bằng tải xử lý triệt để quá tải của `Dev 1` (`114.4% → 75.5%`), đưa `5/5` thành viên vào vùng tối ưu **`64.3%–75.5%`** (`Max–Min = 11.2%`); chốt dự toán chi phí trực tiếp `1.050.000 VNĐ` (khuyến nghị kịch bản tối ưu `460.000 VNĐ`).
  2. **Khóa Schedule Baseline (TH4):** Mạng PDM `16` nút / `28` liên kết (`DAG` hợp lệ), 2 Đường găng song song `CP1` & `CP2` (`11/16` gói găng, $D_{\text{CP}} = 54$ ngày, kết thúc `2027-01-22`, sớm hơn hạn `2027-01-24` là `2` ngày).
  3. Do xác suất gốc trên `CP2` đạt $P(X \le 56) = 71.36\%$ (`< 85%`), chốt sẵn phương án dự phòng nén tiến độ kết hợp (**Mock API + Crashing `Hà +10h`, `Tăng +6h`**) rút `-8` ngày nếu gói `1.3.2` phát sinh trễ.
  4. Đồng bộ `16/16` Start/Target Date, cập nhật Due Date 4 Milestones (`12-12`, `12-23`, `01-13`, `01-22`) và gắn nhãn `critical-path` cho `11/11` Issue găng.
- **Action Items:** Hoàn tất Checklist `C01–C15` (TH3) và `S01–S15` (TH4); bước vào GĐ 3 lập trình Core AI, Backend, Frontend và Kiosk từ `2026-12-21`.

#### Biên bản họp số 04 — Rà soát EVM mốc 50%, Sửa lỗi tồn đọng & Triển khai Đồ án cuối kỳ (`M_FINAL`)
- **Thời gian:** `2026-12-28` (Đầu Tuần 5 – Khởi động `05-do-an-cuoi-ky`) | **Hình thức:** Họp trực tuyến toàn nhóm
- **Thành phần tham dự (`5/5`):** Nguyễn Gia Tăng (`PM` – Chủ trì), Đinh Phúc Đông (`BA`), Lê Thành Hiển (`Dev 1`), Trần Đức Thiện (`Dev 2`), Ngọ Thị Thu Hà (`QA` – Thư ký).
- **Nội dung & Quyết định đã chốt:**
  1. **Đánh giá tình hình EVM tại mốc 50% thời gian (`2026-12-27`):** Ghi nhận `PV = 36.827.100 VNĐ`, `EV = 32.408.000 VNĐ`, `AC = 36.009.000 VNĐ` $\Rightarrow$ **`SPI = 0.88`**, **`CPI = 0.90`** (cảnh báo kép do lỗi driver USB-TTL ở `1.3.2` và tinh chỉnh API ở `1.3.1`).
  2. **Kích hoạt ngay 02 biện pháp khắc phục:** (a) **Fast Tracking** dùng Swagger/Mock Data đẩy sớm `1.3.3` & `1.3.4`; (b) **Crashing nội bộ** điều động **Hà** (`+10 h`) và **Tăng** (`+6 h`) hỗ trợ thu mẫu & test hồi quy, đồng thời sẵn sàng tối giản gói `Could-have` (`1.3.6`) để giữ `EAC ≤ BAC` (`70.653.000 VNĐ`).
  3. **Sửa dứt điểm lỗi tồn đọng TH1–TH4** (commit `92130a6`, `a95568b`, `25c06d7`): xóa tệp nháp trùng lặp ở `docs/`, sửa `9` liên kết gãy, bổ sung đầy đủ hồ sơ kỹ thuật `1.1.3`, `1.2.1`, `1.2.2` (`Closes #12, #13, #14`).
  4. **Khởi tạo Milestone `M_FINAL` (`Due Date: 2027-01-12`)** với 3 nhãn (`final-project`, `risk:high`, `quality-gate`) và **9 Issues cuối kỳ (`#18`–`#26`)**, phân công cụ thể:

| Mã hạng mục | Issue # | Tệp / Sản phẩm bàn giao | Người phụ trách | Thời hạn (`Target Date`) |
| :---: | :---: | :--- | :--- | :---: |
| **`FINAL-01`** | [`#18`](https://github.com/nguyengiatang/project-qldacnttt/issues/18) | `01_tong_hop_du_an_va_baseline.md` & minh chứng Board/Roadmap | `@nguyengiatang`, `@dongphucdinh` | `2026-12-30` *(Done)* |
| **`FINAL-02`** | [`#19`](https://github.com/nguyengiatang/project-qldacnttt/issues/19) | `02_chi_phi_evm_va_rui_ro.md` (BAC, EVM, Risk Register) | `@nthuha06`, `@nguyengiatang` | `2027-01-03` *(Done)* |
| **`FINAL-03`** | [`#20`](https://github.com/nguyengiatang/project-qldacnttt/issues/20) | `03_chat_luong_va_truyen_thong.md` (QA/QC, FAR/FRR, Test Plan, Truyền thông) | `@nthuha06`, `@Hle272` | `2027-01-05` |
| **`FINAL-04`** | [`#21`](https://github.com/nguyengiatang/project-qldacnttt/issues/21) | `04_ho_so_goi_thau_rut_gon.md` (Make-or-Buy, RFP, Hợp đồng) | `@dongphucdinh`, `@thien2451160828` | `2027-01-08` |
| **`FINAL-05`** | [`#22`](https://github.com/nguyengiatang/project-qldacnttt/issues/22) | `05_danh_gia_dong_du_an_va_checklist.md` (Lessons Learned & Checklist) | `@nguyengiatang`, `@dongphucdinh`, `@nthuha06` | `2027-01-11` |
| **`FINAL-06` & `RISK-01..03`** | [`#23`](https://github.com/nguyengiatang/project-qldacnttt/issues/23)–[`#26`](https://github.com/nguyengiatang/project-qldacnttt/issues/26) | Kiểm soát Quality Gate cuối kỳ & theo dõi 3 rủi ro `risk:high` (`R-01`, `R-02`, `R-06`) | Toàn nhóm theo phân công `Assignees` | `2027-01-06` → `2027-01-12` |

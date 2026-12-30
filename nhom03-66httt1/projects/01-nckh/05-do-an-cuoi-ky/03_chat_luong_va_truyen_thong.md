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
  - TH4: [02_mang_cong_viec_va_duong_gang_cpm.md](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md), [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md), [04_checklist_kiem_tra_lich_bieu.md](../04-lich-bieu-va-duong-gang/04_checklist_kiem_tra_lich_bieu.md)
  - Task 05: [01_tong_hop_du_an_va_baseline.md](./01_tong_hop_du_an_va_baseline.md), [02_chi_phi_evm_va_rui_ro.md](./02_chi_phi_evm_va_rui_ro.md)
  - Thiết kế giao diện đã bàn giao (`src/frontend/docs/`): [01_luong_giao_dien_sv_gv.md](../../../src/frontend/docs/01_luong_giao_dien_sv_gv.md), [02_luong_giao_dien_admin_kiosk.md](../../../src/frontend/docs/02_luong_giao_dien_admin_kiosk.md)

---

## 1. Kế Hoạch Quản Lý & Đảm Bảo Chất Lượng (QA/QC, Tiêu Chí Nghiệm Thu, FAR/FRR)

### 1.1. Định hướng quản lý chất lượng & Phân tách QA vs. QC (Chương 6 CSE392 / ISO/IEC 25010)
Kế hoạch quản lý chất lượng đảm bảo **Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay** đạt trọn vẹn **3 Mục tiêu SMART (`OBJ-S1`–`OBJ-S3`)** tại File `01`, **5 Mục tiêu chi tiết (`OBJ-01`–`OBJ-05`)** tại TH1, giữ vững **3 Đường cơ sở đã khóa** (`Scope: 16 gói WBS`, `Resource: 326.00 h / BAC 70.653.000 VNĐ`, `Schedule: D_CP = 54 ngày`) và kiểm soát trực tiếp 3 rủi ro trọng yếu đã mở Issue `risk:high` (`R-01` `#24`, `R-02` `#25`, `R-06` `#26`).

| Trục quản lý | Đảm bảo chất lượng (**QA** – Phòng ngừa theo quy trình) | Kiểm soát chất lượng (**QC** – Kiểm tra, đo lường đầu ra) | Phụ trách chính |
| :--- | :--- | :--- | :--- |
| **Phạm vi & Hồ sơ QLDA** | Khóa Scope Baseline & áp dụng quy trình Change Request 5 bước (đã từ chối `[CR-01]` `#17`); sử dụng Issue Template chuẩn (TH2) và bắt buộc Peer Review (`In Review → Done`). | Rà soát chéo 100% Checklist định kỳ (`C01–C15` TH3, `S01–S15` TH4, Checklist cuối kỳ), kiểm tra liên kết gãy và đối chiếu nhất quán số liệu giữa TH1–TH5. | **PM** (`@nguyengiatang`), **BA** (`@dongphucdinh`), **QA** (`@nthuha06`) |
| **Kiến trúc, Code & API** | Chốt sớm đặc tả Swagger/OpenAPI (`~20` endpoints RESTful API) và Mock Data JSON ở `1.2.1` (`#13`) để phòng ngừa xung đột tích hợp (`R-09`); chuẩn hóa môi trường Local Dev (Python `3.10+`, Node `18+`, MySQL/PostgreSQL, Docker) ở `1.1.3` (`#12`). | Chạy Unit Test (`pytest`), kiểm thử `~20` API & phân quyền RBAC bằng Postman/Swagger, kiểm tra toàn vẹn `10` bảng CSDL (`Users`, `Students`, `Biometrics`, `AttendanceRecords`...), review mã nguồn trước khi đẩy lên nhánh `nhom03-66httt1`. | **Dev 1** (`@Hle272`), **Dev 2** (`@thien2451160828`), **QA** (`@nthuha06`) |
| **AI Sinh trắc & Phần cứng** | Áp dụng quy trình Enrollment chuẩn (`3–5` ảnh khuôn mặt đa góc + `≥ 2` mẫu vân tay/SV); tách module AI (`OpenCV` + `InsightFace`/`FaceNet`) và giao tiếp Serial cảm biến `AS608`/`R307` (`PyFingerprint`/PySerial) độc lập; thực hiện `2 h` Pair Work (`GAP-03`) giữa Dev 1 và QA. | Đo thực nghiệm tỷ lệ **FAR/FRR**, độ trễ inference CPU (`< 1 s/lượt`), tốc độ toàn luồng Kiosk (`< 3 s/lượt`), khả năng chặn ảnh/video giả mạo (`Liveness Detection` – `1.3.5`) trên tập mẫu `10–15` SV tình nguyện. | **Dev 1** (`@Hle272`), **Dev 2** (`@thien2451160828`), **QA** (`@nthuha06`) |
| **Bảo mật & Triển khai** | Áp dụng ngay từ khâu thiết kế (`1.2.1`, `1.2.2`): chỉ lưu vector đặc trưng khuôn mặt và mẫu vân tay đã mã hóa (không lưu ảnh thô làm khóa so khớp), xác thực `JWT` (Access/Refresh Token) + `RBAC`, băm mật khẩu `Bcrypt/Argon2`, cấu hình `HTTPS` (Let's Encrypt SSL TLS 1.2/1.3) + `CORS`. | Kiểm thử vượt quyền RBAC giữa 3 vai trò Web (`Admin`, `Giảng viên`, `Sinh viên`) và Trạm Kiosk; kiểm tra dữ liệu bảng `Biometrics` ở dạng mã hóa; kiểm tra quyền WebRTC Camera trên VPS HTTPS & kịch bản dự phòng LAN/`localhost` (`1.4.2`). | **Dev 1** (`@Hle272`), **Dev 2** (`@thien2451160828`), **QA** (`@nthuha06`) |

---

### 1.2. Hệ thống Cổng chất lượng (Quality Gates) & Tiêu chí nghiệm thu (Acceptance Criteria)

Nhóm thiết lập **5 Cổng chất lượng (Quality Gates)** khớp 1–1 với 4 Milestones tiến độ (`M1`–`M4`) trong TH4 và Milestone đồ án cuối kỳ (`M_FINAL`, gắn nhãn `quality-gate` `#0E8A16` trên các Issue [`#18`](https://github.com/nguyengiatang/project-qldacnttt/issues/18), [`#20`](https://github.com/nguyengiatang/project-qldacnttt/issues/20), [`#22`](https://github.com/nguyengiatang/project-qldacnttt/issues/22), [`#23`](https://github.com/nguyengiatang/project-qldacnttt/issues/23), [`#26`](https://github.com/nguyengiatang/project-qldacnttt/issues/26)):

| Cổng chất lượng | Mốc Milestone (TH4 / Final) | Gói WBS / Issue đầu vào | Tiêu chí vượt cổng (Gate Exit Criteria – Bắt buộc 100%) | Người phê duyệt (`A`) |
| :---: | :---: | :--- | :--- | :---: |
| **QG-1** | **`M1`** (`2026-12-12`) | `#15`, `#16`, `#12` (`1.1.1`–`1.1.3`) | Khóa Scope Baseline (`16` gói WBS, `3` mục Out-of-Scope); môi trường Local Dev (Python `3.10+`, Node `18+`, MySQL/PostgreSQL) chạy ổn định; Webcam HD & cảm biến `AS608`/`R307` kết nối thành công cổng USB/COM. | **PM** (`@nguyengiatang`) |
| **QG-2** | **`M2`** (`2026-12-23`) | `#13`, `#14`, `#10`, `#11` (`1.2.1`–`1.2.4`) | Chốt kiến trúc Client–Server + Edge, đặc tả `~20` RESTful API, chuẩn JWT/RBAC & mã hóa sinh trắc; hoàn tất ERD & script khởi tạo `10` bảng CSDL (MySQL 8.0 / PostgreSQL 15); hoàn tất luồng giao diện `~15` màn hình cho 4 phân hệ (`#10`, `#11` đã `Done`). | **PM** (`@nguyengiatang`) & **BA** (`@dongphucdinh`) |
| **QG-3** | **`M3`** (`2027-01-13`) | `#1`–`#4` *(Must)*; `#5` *(Should)*, `#6` *(Could)* | Đạt `100%` chức năng **Must-have** (`1.3.1`–`1.3.4`): JWT/RBAC, Import Excel/CSV, Enrollment 2 lớp, Kiosk xác thực kép (`< 3 s/lượt`), mở/đóng phiên, điểm danh bù, Export Excel/PDF. Gói `1.3.5` đo xong FAR/FRR & Liveness; gói `1.3.6` triển khai khi không ảnh hưởng `BAC`/`CP`. | **PM** (`@nguyengiatang`) & **QA** (`@nthuha06`) |
| **QG-4** | **`M4`** (`2027-01-22`) | `#7`, `#8`, `#9` (`1.4.1`–`1.4.3`) | Thực thi `100%` (`40/40`) Test Cases; **`0` lỗi Critical (`S1`), `0` lỗi High (`S2`) mở**; E2E chạy thông suốt trên VPS có HTTPS/CORS (hoặc LAN/`localhost` dự phòng); bàn giao đủ `baocao_doan.pdf`, Slide `12–15` trang, Video Demo & PR sạch về `main`. | **PM** (`@nguyengiatang`) & **GVHD** |
| **QG-FINAL** | **`M_FINAL`** (`2027-01-12`) | `#18`–`#26` (`05-do-an-cuoi-ky/`) | Đủ `5/5` tệp hồ sơ cuối kỳ khớp 100% số liệu TH1–TH4 (`326.00 h`, `D_CP = 54d`, `BAC = 70.653.000 VNĐ`, `SPI = 0.88`, `CPI = 0.90`); `3` Issue `risk:high` (`#24`–`#26`) có kế hoạch kiểm soát rõ; ảnh `board_final.png`, `roadmap_final.png` hợp lệ; `0` tệp rác, `0` commit lên `main`. | **PM** (`@nguyengiatang`) & **QA** (`@nthuha06`) |

#### Tiêu chí nghiệm thu chi tiết theo 4 nhóm thuộc tính chất lượng

| Nhóm thuộc tính | Chỉ tiêu nghiệm thu cụ thể | Ngưỡng đạt chuẩn | Tài liệu chuẩn gốc |
| :--- | :--- | :---: | :--- |
| **1. Tính đúng đắn chức năng** | Hoàn thành tính năng **Must-have** cho 4 phân hệ (Admin/Giáo vụ, Giảng viên, Sinh viên, Trạm Kiosk); Import Excel/CSV danh mục & Export báo cáo Excel/PDF đúng cấu trúc cột và thống kê `% chuyên cần`. | **`100%` Must-have** (`0` sai lệch số liệu chuyên cần) | `02_tuyen_bo_pham_vi.md`, `01_luong_giao_dien_sv_gv.md`, `02_luong_giao_dien_admin_kiosk.md` |
| **2. Hiệu năng & Trải nghiệm Kiosk** | Tốc độ inference AI khuôn mặt trên CPU Laptop (`Core i5/Ryzen 5`); tổng thời gian 1 lượt điểm danh kép (mặt + vân tay + hiển thị kết quả); tự động reset về trạng thái chờ tại Kiosk. | CPU **`< 1.0 s/lượt`**; Kiosk **`< 3.0 s/lượt`**; Reset `3–5 s` | `01_tong_hop_du_an_va_baseline.md` (`OBJ-S1`), `02_chi_phi_evm_va_rui_ro.md` (`R-05`) |
| **3. Bảo mật & Quyền riêng tư** | Mật khẩu băm `Bcrypt`/`Argon2`; xác thực `JWT` (Access/Refresh Token) + `RBAC`; bảng `Biometrics` chỉ lưu vector khuôn mặt & mẫu vân tay đã mã hóa; chống điểm danh trùng cùng phiên; thu mẫu có đồng thuận (**Informed Consent**) & xóa ảnh gốc sau nghiệm thu (theo tinh thần **Nghị định 13/2023/NĐ-CP**). | **`100%`** API kiểm soát RBAC; **`0`** mật khẩu/ảnh thô lộ plaintext | `02_tuyen_bo_pham_vi.md`, `05_du_toan_chi_phi_va_ha_tang.md` (§3.3), `R-03` |
| **4. Độ tin cậy & Quy chuẩn Git** | Trình duyệt cấp quyền WebRTC Camera ổn định qua HTTPS (Let's Encrypt SSL + CORS) hoặc LAN/`localhost` dự phòng; tuân thủ tuyệt đối `README.md` (100% thao tác trong `nhom03-66httt1/` trên nhánh `nhom03-66httt1`). | **`100%`** phiên Demo ổn định; **`0`** tệp rác / vi phạm nhánh | `README.md`, `02_chi_phi_evm_va_rui_ro.md` (`R-06`), `OBJ-S3` |

---

### 1.3. Bộ chỉ số chất lượng sinh trắc học (FAR, FRR, EER, Liveness) & Quy trình đo lường

#### Công thức chuẩn đánh giá độ chính xác sinh trắc học
Gọi $TP$ (True Positive – đúng sinh viên, hệ thống chấp nhận), $FN$ (False Negative – đúng sinh viên, hệ thống từ chối sai), $FP$ (False Positive – người khác/giả mạo, hệ thống chấp nhận nhầm), $TN$ (True Negative – người khác/giả mạo, hệ thống từ chối đúng):

$$FAR = \frac{FP}{FP + TN} \times 100\% \qquad\qquad FRR = \frac{FN}{FN + TP} \times 100\%$$

$$GAR = 100\% - FRR \qquad\qquad EER = \text{Giá trị tại ngưỡng } \tau^* \text{ sao cho } FAR(\tau^*) = FRR(\tau^*)$$

**Cơ sở toán học của xác thực kép (Khuôn mặt `AND` Vân tay tại Trạm Kiosk):**
Khi hệ thống bắt buộc cả 2 lớp sinh trắc độc lập phải khớp cùng một `MSSV` trong phiên điểm danh đang mở:

$$FAR_{\text{kép}} \approx FAR_{\text{mặt}} \times FAR_{\text{vân tay}} \qquad\qquad FRR_{\text{kép}} \approx 1 - (1 - FRR_{\text{mặt}})(1 - FRR_{\text{vân tay}})$$

> [!IMPORTANT]
> **Ý nghĩa kỹ thuật & Liên kết phương án ứng phó rủi ro:** Nếu nhận dạng khuôn mặt đạt $FAR_{\text{mặt}} \le 1.0\%$ và cảm biến vân tay `AS608`/`R307` đạt $FAR_{\text{vân tay}} \le 0.1\%$, xác suất gian lận điểm danh hộ vượt qua cả 2 lớp giảm xuống còn $FAR_{\text{kép}} \le \mathbf{0.001\%}$. Tuy nhiên, $FRR_{\text{kép}}$ có xu hướng tăng cộng dồn (ví dụ $FRR_{\text{mặt}} = 3\%$ và $FRR_{\text{vân tay}} = 3\%$ cho $FRR_{\text{kép}} \approx 5.91\%$). Do đó, hệ thống bắt buộc: (1) Enrollment `3–5` ảnh khuôn mặt đa góc & tối thiểu `2` mẫu vân tay/SV, (2) hiệu chỉnh ngưỡng tương đồng (`similarity threshold`) quanh điểm $EER$, và (3) trang bị chức năng **Giảng viên điểm danh bù / ngoại lệ** (`R-01`, `R-02`).

#### Bảng ngưỡng mục tiêu chất lượng sinh trắc & chống giả mạo (`1.3.5` & `1.4.1`)

| Lớp / Chỉ số đánh giá | Ngưỡng mục tiêu (Target) | Ngưỡng cảnh báo (Cần hiệu chỉnh) | Điều kiện kiểm thử thực nghiệm | Rủi ro liên kết |
| :--- | :---: | :---: | :--- | :---: |
| **Khuôn mặt – `FAR`** *(`InsightFace`/`FaceNet`/`face_recognition`)* | **`≤ 1.0%`** | `> 1.5%` | Đối chiếu chéo cặp khác người (Impostor pairs) trong tập `10–15` SV + người ngoài danh sách. | `R-01`, `R-04` |
| **Khuôn mặt – `FRR`** *(Ánh sáng phòng học)* | **`≤ 5.0%`** *(GAR ≥ 95%)* | `> 8.0%` | Sinh viên đứng cách Webcam `0.5–1.0 m`, điều kiện ánh sáng phòng học bình thường, có/không đeo kính. | `R-01` (`#24`) |
| **Cảm biến vân tay – `FAR` / `FRR`** *(`AS608`/`R307`)* | **`FAR ≤ 0.1%`** \| **`FRR ≤ 5.0%`** | `FRR > 10.0%` | Đã đăng ký `≥ 2` mẫu vân tay/SV; kiểm tra cả trường hợp tay bình thường và tay hơi khô/ẩm. | `R-02` (`#25`) |
| **Xác thực kép Kiosk – `FAR_kép` / `FRR_kép`** | **`FAR_kép ≤ 0.05%`** \| **`FRR_kép ≤ 8.0%`** | `FAR_kép > 0.1%` hoặc `FRR_kép > 12%` | Toàn luồng 2 bước (Quét mặt → Quét vân tay khớp cùng MSSV), cho phép thử lại tối đa `2` lần/bước trước khi chuyển ngoại lệ. | `R-01`, `R-02`, `R-04` |
| **Liveness Detection** *(Anti-spoofing – `1.3.5`)* | **Chặn `≥ 90%`** lượt giả mạo | `< 80%` | Đưa ảnh in, ảnh tĩnh/video phát trên điện thoại trước Webcam Kiosk (kiểm tra nháy mắt OpenCV/MediaPipe EAR & chuyển động). | `R-04` |
| **Thời gian phản hồi Kiosk (Latency)** | **AI `< 1.0 s`** \| **Tổng `< 3.0 s/lượt`** | Tổng `> 4.0 s/lượt` | Resize frame gửi AI về `640×480`, cache vector đặc trưng của danh sách SV thuộc lớp học phần đang mở phiên trên CPU Laptop. | `R-05` |

#### Quy trình đo lường FAR/FRR thực nghiệm (Đồng bộ `GAP-03` – TH3 File `03` & File `05`)
1. **Thu thập bộ mẫu thử nghiệm (`1.3.2` – QA `@nthuha06` phụ trách `7 h`):** Thu thập tự nguyện có **Informed Consent** từ **`10–15` sinh viên** (`~100–150 MB`, gồm `3–5` ảnh đa góc + `≥ 2` mẫu vân tay/SV) và `3–5` người ngoài danh sách làm mẫu giả mạo *(nếu thiếu tình nguyện viên trực tiếp, bổ sung tập con dữ liệu học thuật `LFW` phi thương mại theo TH3 File `05` §3.3)*.
2. **Ghi nhận log điểm tương đồng (`1.3.5` – Dev 1 `@Hle272` viết script xuất CSV & hướng dẫn `2 h` Pair Work cho QA):** Script Python xuất bảng dữ liệu `(attempt_id, true_mssv, predicted_mssv, similarity_score, fingerprint_matched, liveness_passed, latency_ms, env_condition)` trên **4 kịch bản môi trường**: (A) Ánh sáng chuẩn, (B) Thiếu sáng/ngược sáng, (C) Nghiêng mặt/đeo kính, (D) Tay khô/ẩm & giả mạo ảnh/video trên điện thoại *(có thể tận dụng Google Colab/Kaggle GPU T4 miễn phí khi benchmark hàng loạt)*.
3. **Quét ngưỡng & chốt cấu hình (`1.3.5` & `1.4.1`):** Quét ngưỡng `similarity_score` theo bước `0.05` để vẽ đường cong `FAR–FRR`, chọn ngưỡng $\tau^*$ tối ưu (ưu tiên `FAR` thấp chống điểm danh hộ) và lưu báo cáo số liệu vào hồ sơ nghiệm thu `1.4.1`.

---

## 2. Kế Hoạch Kiểm Thử & Kiểm Soát Lỗi (Test Plan, Test Metrics)

### 2.1. Chiến lược, Phạm vi & Lịch trình kiểm thử (Đồng bộ TH3 & TH4)
Kế hoạch kiểm thử kế thừa chiến lược **Early QA** đã cân bằng tải tại TH3 File `03` và lịch biểu Baseline CPM tại TH4 File `03`:
- **Phạm vi gói WBS kiểm thử:**
  - **`1.4.1`** ([`#7`](https://github.com/nguyengiatang/project-qldacnttt/issues/7), `27.00 h`, Đường găng `CP1`/`CP2`: CPM `2027-01-07` → `2027-01-16`; Early QA chuẩn bị khung Test Plan/Case song song từ `2026-12-06`): Kiểm thử chức năng, API, UI, nhận diện sinh trắc & sửa lỗi.
  - **`1.3.5`** ([`#5`](https://github.com/nguyengiatang/project-qldacnttt/issues/5), `19.00 h`, *Should-have*, `2027-01-04` → `2027-01-12`): Kiểm thử Liveness Detection, Real-time WebSocket/SSE và đo FAR/FRR.
  - **`1.4.2`** ([`#8`](https://github.com/nguyengiatang/project-qldacnttt/issues/8), `21.00 h`, Đường găng `CP1`/`CP2`: `2027-01-15` → `2027-01-21`): Kiểm thử tích hợp End-to-End (E2E) và kiểm thử triển khai VPS/HTTPS/CORS & LAN dự phòng.
- **Phân công nhân sự kiểm thử:** **Ngọ Thị Thu Hà (`@nthuha06`)** chủ trì Test Plan/Case & nghiệm thu QA; **Lê Thành Hiển (`@Hle272`)** sửa lỗi Backend/DB/AI/HTTPS; **Trần Đức Thiện (`@thien2451160828`)** sửa lỗi Frontend/Kiosk/Cảm biến vân tay; **Nguyễn Gia Tăng (`@nguyengiatang`)** & **Đinh Phúc Đông (`@dongphucdinh`)** chuẩn bị dữ liệu Excel mẫu, kiểm thử UAT và hỗ trợ test hồi quy khi kích hoạt **Crashing** (`Hà +10 h`, `Tăng +6 h` theo TH4 Bước 6 & EVM File `02`).
- **5 cấp độ kiểm thử áp dụng:**
  1. **Unit & Component Testing (`pytest`):** Kiểm tra logic tạo/xác thực JWT, hàm mã hóa sinh trắc, bộ đọc Import Excel/CSV (`openpyxl`/`pandas`) và thuật toán phân loại trạng thái *Đúng giờ / Đi muộn / Vắng*.
  2. **API & Security Testing (`Postman` / `Swagger UI`):** Kiểm thử `~20` RESTful API (Auth, Danh mục, Enrollment, Điểm danh, Báo cáo), ma trận phân quyền RBAC 3 vai trò Web + Kiosk và kiểm tra ràng buộc `10` bảng CSDL (chống ghi trùng cùng phiên).
  3. **Biometric & Hardware Testing:** Kiểm thử Webcam HD (`720p/1080p`, `30fps`) và cảm biến `AS608`/`R307` (`CH340`/`CP2102`) dưới 4 điều kiện môi trường, đo FAR/FRR, Liveness Detection và độ trễ `< 3 s/lượt`.
  4. **Integration & End-to-End (E2E) Testing:** Kiểm thử luồng nghiệp vụ khép kín: *Admin Import Excel → Enrollment mặt & vân tay → Giảng viên mở phiên → Sinh viên quét Kiosk 2 lớp → Bảng GV cập nhật Real-time → Điểm danh bù ngoại lệ → Xuất báo cáo Excel/PDF → Sinh viên xem `% chuyên cần`*.
  5. **Deployment & UAT Testing (`Chrome DevTools`, VPS/LAN):** Kiểm thử quyền truy cập Camera WebRTC qua HTTPS (Let's Encrypt SSL) + CORS giữa Vercel/Nginx và Backend VPS; diễn tập chuyển nhanh sang kịch bản dự phòng **Docker Localhost + LAN / Ngrok** (`R-06`).

---

### 2.2. Cấu trúc Bộ kịch bản kiểm thử (`40` Test Cases) & Danh sách Test Cases tiêu biểu

Khớp trực tiếp với định mức **`~40 Test Cases`** đã ước lượng trong TH3 File `02` (`1.4.1`) và File `05` (§3.1), bộ Test Suite được phân bổ thành 6 nhóm:

| Nhóm kiểm thử | Số lượng TC | Phạm vi kiểm tra chính | Mức ưu tiên | Công cụ thực thi |
| :--- | :---: | :--- | :---: | :--- |
| **1. Xác thực JWT & Phân quyền RBAC** | **6** | Đăng nhập, Refresh/Logout, đổi mật khẩu, chặn truy cập trái quyền giữa Admin/GV/SV, khóa tài khoản, kiểm tra băm mật khẩu. | Must-have | Postman, `pytest` |
| **2. Quản trị Danh mục & Import Excel** | **6** | CRUD SV/GV/Môn/Lớp HP/Lịch học/Thiết bị Kiosk; Import Excel/CSV hợp lệ, sai mẫu cột, trùng MSSV. | Must-have | Postman, Chrome |
| **3. Đăng ký Sinh trắc học (Enrollment)** | **5** | Chụp `3–5` góc khuôn mặt, lấy `≥ 2` mẫu vân tay gắn MSSV; kiểm tra bảng `Biometrics` lưu dạng vector/mẫu mã hóa. | Must-have | Kiosk/Admin UI, DBMS |
| **4. Điểm danh Kiosk Xác thực kép & Phần cứng** | **10** | Luồng thành công (Đúng giờ/Đi muộn), sai người ở bước vân tay, chống điểm danh trùng cùng phiên, thiếu sáng/ngược sáng/đeo kính (`R-01`), tay ướt/khô hoặc lỗi USB-TTL/COM (`R-02`). | Must-have | Webcam HD, `AS608/R307`, Chrome |
| **5. Nghiệp vụ GV/SV, Báo cáo & Tính năng mở rộng** | **8** | Mở/đóng phiên, điểm danh bù/ngoại lệ kèm ghi chú lý do, Export Excel/PDF, SV xem lịch học & `% chuyên cần`, cập nhật Real-time WebSocket/SSE & Liveness chống ảnh/video (`1.3.5`), đơn xin nghỉ (`1.3.6`). | Must / Should / Could | Chrome DevTools, OpenCV |
| **6. Hiệu năng, Tích hợp E2E & Triển khai HTTPS/CORS** | **5** | Độ trễ CPU `< 1 s` & Kiosk `< 3 s` (`R-05`), luồng E2E khép kín, WebRTC Camera trên VPS HTTPS/CORS & kịch bản dự phòng LAN (`R-06`). | Must-have | Script Python, VPS/LAN |
| **Tổng cộng bộ Test Suite** | **40** | **Bao phủ 100% chức năng Must-have, ~20 API, ~15 màn hình và 100% rủi ro kỹ thuật trọng yếu** | — | — |

#### Mười hai (12) Kịch bản kiểm thử (Test Cases) trọng yếu tiêu biểu

| Mã TC | Phân hệ / WBS | Tên kịch bản kiểm thử | Điều kiện tiền đề & Bước thực hiện | Kết quả kỳ vọng (Expected Result) | Mức độ / Rủi ro |
| :---: | :---: | :--- | :--- | :--- | :---: |
| **TC-01** | Auth/RBAC (`1.3.1`) | Chặn sinh viên truy cập API quản trị của Admin | Đăng nhập bằng tài khoản `Student` lấy JWT; gọi các API tạo tài khoản, Import Excel và đăng ký sinh trắc (Enrollment). | Hệ thống trả mã **`403 Forbidden`**, không lộ dữ liệu và giữ nguyên trạng thái CSDL. | Critical (`R-03`) |
| **TC-02** | Danh mục (`1.3.1`) | Import danh sách SV từ Excel có dòng lỗi/trùng MSSV | Admin tải lên file `.xlsx` gồm 15 dòng (13 hợp lệ, 1 trùng MSSV, 1 thiếu cột bắt buộc) tại màn hình `/admin/academics`. | Hệ thống kiểm tra hợp lệ, thông báo rõ các dòng lỗi cần sửa, không ghi đè hỏng danh sách lớp hiện tại. | High |
| **TC-03** | Enrollment (`1.3.2`) | Đăng ký sinh trắc kép & kiểm tra mã hóa bảng `Biometrics` | Admin mở `/admin/enrollment`, chụp `3` góc mặt (thẳng, trái, phải) và quét `2` lần vân tay cho 1 SV; kiểm tra bản ghi trong bảng `Biometrics`. | Lưu thành công vector khuôn mặt và mẫu vân tay ở dạng **đã mã hóa** gắn đúng MSSV; không lưu ảnh thô plaintext làm khóa so khớp. | Critical (`R-03`) |
| **TC-04** | Kiosk (`1.3.4`) | Điểm danh xác thực kép thành công (Happy Path) | GV đã mở phiên điểm danh ca học; SV đứng trước Webcam Kiosk (`/kiosk`) xác thực khuôn mặt → đặt đúng ngón tay lên `AS608`/`R307`. | Ghi nhận bản ghi trong `AttendanceRecords` với trạng thái *Đúng giờ/Đi muộn*; màn hình Kiosk hiện nền xanh/vàng + Họ tên + MSSV trong **`< 3 s`** và tự reset sau `3–5 s`. | Critical (`R-05`) |
| **TC-05** | Kiosk (`1.3.4`) | Chống điểm danh hộ (Khuôn mặt SV A + Vân tay SV B) | SV A quét khuôn mặt thành công ở Bước 1, sau đó SV B đặt ngón tay lên cảm biến vân tay ở Bước 2. | Hệ thống đối chiếu không khớp MSSV, Kiosk báo đỏ *"Xác thực thất bại / Sai người"*, không tạo bản ghi điểm danh. | Critical (`R-04`) |
| **TC-06** | Kiosk (`1.3.4`) | Chống ghi nhận điểm danh trùng trong cùng 1 phiên | SV đã điểm danh thành công ở `TC-04`, tiếp tục thực hiện quét lại khuôn mặt và vân tay trong cùng buổi học đang mở phiên. | Hệ thống phát hiện SV đã điểm danh trong phiên, hiển thị thông báo đã ghi nhận trước đó và không tạo bản ghi trùng lặp. | High |
| **TC-07** | AI/Kiosk (`1.3.2`) | Nhận dạng khuôn mặt khi thiếu sáng, nghiêng mặt hoặc đeo kính | Thực hiện 10 lượt điểm danh trên tập mẫu SV trong góc phòng ánh sáng yếu, có đeo kính hoặc nghiêng đầu `15°–20°`. | Tỷ lệ `FRR` nằm trong ngưỡng mục tiêu; nếu thất bại sau `2` lần thử, Kiosk hiển thị hướng dẫn căn chỉnh lại mặt hoặc chuyển GV điểm danh bù. | High (`R-01` `#24`) |
| **TC-08** | Phần cứng (`1.3.2`) | Xử lý lỗi ngắt kết nối USB-TTL hoặc tay ướt trên `AS608`/`R307` | Rút tạm cáp USB-TTL cảm biến vân tay hoặc quét với ngón tay ẩm trong lúc phiên điểm danh đang mở. | Ứng dụng Kiosk bắt lỗi ngoại lệ không bị treo, báo cảnh báo kết nối/thử lại và cho phép chuyển sang chế độ xác thực dự phòng hoặc GV duyệt ngoại lệ. | High (`R-02` `#25`) |
| **TC-09** | Anti-spoof (`1.3.5`) | Chặn giả mạo bằng ảnh chụp/video trên điện thoại | Đưa ảnh chân dung hoặc video tĩnh hiển thị trên màn hình điện thoại trước Webcam Kiosk khi bật Liveness Detection. | Module Liveness (nháy mắt EAR / chuyển động) phát hiện giả mạo và từ chối ở Bước 1 (`≥ 90%` lượt thử). | High (`R-04`) |
| **TC-10** | GV Web (`1.3.3`) | Theo dõi Real-time & Điểm danh bù ngoại lệ | GV mở `/lecturer/sessions/:id`; SV điểm danh tại Kiosk (`TC-04`); GV cập nhật thủ công 1 SV từ *Vắng* → *Có mặt* kèm ghi chú lý do. | Bảng điểm danh GV tự động cập nhật Real-time không cần tải lại trang; thao tác điểm danh bù lưu đầy đủ trạng thái mới & lý do chỉnh sửa. | High |
| **TC-11** | Báo cáo (`1.3.3`) | Xuất báo cáo Excel/PDF & đối chiếu `% chuyên cần` phía SV | Sau khi đóng phiên, GV xuất báo cáo tại `/lecturer/reports`; SV đăng nhập kiểm tra tại `/student/attendance`. | File Excel và PDF mở đúng định dạng, số buổi *Có mặt / Đi muộn / Vắng* và tỷ lệ `% chuyên cần` khớp `100%` giữa báo cáo của GV và màn hình SV. | High |
| **TC-12** | Triển khai (`1.4.2`) | Kiểm tra WebRTC Camera qua HTTPS/CORS & Fallback LAN | Truy cập Web/Kiosk qua HTTPS (Vercel/Nginx + VPS Let's Encrypt SSL); giả lập mất mạng Internet và chuyển sang Docker Localhost/LAN. | Trình duyệt cấp quyền mở Camera WebRTC không lỗi CORS/Mixed Content; kịch bản dự phòng LAN khởi chạy và điểm danh thành công trong `< 5 phút`. | Critical (`R-06` `#26`) |

---

### 2.3. Quy trình kiểm soát lỗi (Bug Life Cycle), Phân loại mức độ & SLA xử lý

Mọi lỗi phát hiện trong quá trình kiểm thử (`1.4.1`, `1.4.2`) được ghi nhận tập trung trên GitHub Issues (đính kèm mô tả bước tái hiện, log/ảnh chụp màn hình và mức ưu tiên), vận hành theo vòng đời khép kín 6 trạng thái:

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

| Mức độ nghiêm trọng (Severity) | Định nghĩa & Ví dụ cụ thể trong hệ thống | Nhãn ưu tiên | SLA phản hồi & xử lý | Điều kiện nghiệm thu Gate |
| :---: | :--- | :---: | :---: | :---: |
| **S1 – Critical (Blocker)** | Treo ứng dụng, lỗi xác thực kép cho phép người lạ điểm danh (`FAR` vượt ngưỡng), lộ dữ liệu sinh trắc chưa mã hóa, trình duyệt chặn Camera WebRTC trên môi trường Demo, sai lệch dữ liệu CSDL. | `priority:high` *(Khẩn cấp)* | Phản hồi **`≤ 4 giờ`**; Sửa xong **`≤ 24 giờ`** | **Bắt buộc `0` lỗi S1 mở** mới được qua `QG-3`/`QG-4`. |
| **S2 – High (Major)** | Hỏng chức năng `Must-have` (Import Excel thất bại, không xuất được Excel/PDF, không mở/đóng được phiên, cảm biến `AS608`/`R307` không đọc được tín hiệu sau khi khởi động lại). | `priority:high` | Phản hồi **`≤ 12 giờ`**; Sửa xong **`≤ 48 giờ`** | **Bắt buộc `0` lỗi S2 mở** trước khi đóng `1.4.2`. |
| **S3 – Medium (Minor)** | Lỗi chức năng `Should-have`/`Could-have`, thông báo lỗi chưa rõ ràng, tốc độ phản hồi Kiosk ở ngưỡng `3–4 s` (chưa treo luồng), lệch bố cục giao diện ở màn hình nhỏ. | `priority:medium` | Sửa trong **`3–4 ngày`** (trong tuần hiện tại) | Tối đa **`≤ 3` lỗi S3** đã có workaround & ghi nhận rõ. |
| **S4 – Low (Trivial)** | Lỗi chính tả giao diện, căn lề nhỏ, đề xuất cải thiện UX không ảnh hưởng nghiệp vụ. | `priority:low` | Sửa khi còn quỹ giờ hoặc đưa vào Backlog | Không chặn nghiệm thu. |

---

### 2.4. Bộ chỉ số đo lường kiểm thử (Test Metrics) & Tiêu chí Entry / Exit

| Mã chỉ số | Tên chỉ số (Test Metric) | Công thức tính | Ngưỡng mục tiêu | Ý nghĩa kiểm soát |
| :---: | :--- | :--- | :---: | :--- |
| **TM-01** | **Tỷ lệ thực thi Test Case** *(Execution Rate)* | $\dfrac{\text{Số TC đã chạy}}{\text{Tổng số TC kế hoạch (40)}} \times 100\%$ | **`100%`** | Bảo đảm không bỏ sót kịch bản nào trước bàn giao. |
| **TM-02** | **Tỷ lệ kiểm thử đạt** *(Test Pass Rate)* | $\dfrac{\text{Số TC đạt (Pass)}}{\text{Tổng số TC đã chạy}} \times 100\%$ | **`≥ 95%` tổng thể**<br>**`100%` nhóm Must-have** | Đánh giá độ hoàn thiện của sản phẩm trước Demo. |
| **TM-03** | **Hiệu quả loại bỏ lỗi** *(DRE – Defect Removal Efficiency)* | $\dfrac{\text{Số lỗi phát hiện & sửa trong Test}}{\text{Tổng lỗi phát hiện (Test + Demo/UAT)}} \times 100\%$ | **`≥ 90%`** | Đo năng lực phát hiện sớm lỗi của quy trình QA/QC. |
| **TM-04** | **Tỷ lệ lỗi mở lại** *(Bug Reopen Rate)* | $\dfrac{\text{Số bug bị Reopened}}{\text{Tổng số bug đã đánh dấu Fixed}} \times 100\%$ | **`< 10%`** | Kiểm soát chất lượng sửa lỗi, hạn chế tăng `Rework`/`AC` trong EVM. |
| **TM-05** | **Số lỗi nghiêm trọng đang mở** *(Open S1/S2 Defects)* | Đếm trực tiếp các Issue bug `S1`/`S2` chưa ở trạng thái `Closed` | **`0` lỗi S1, `0` lỗi S2** | Điều kiện bắt buộc để vượt Cổng chất lượng `QG-4`. |
| **TM-06** | **Thời gian sửa lỗi trung bình** *(MTTR)* | $\dfrac{\sum (\text{Thời điểm Fixed} - \text{Thời điểm Assigned})}{\text{Tổng số bug đã sửa}}$ | **`≤ 24 h`** (với S1)<br>**`≤ 48 h`** (với S2) | Giữ nhịp tiến độ trên đường găng `1.4.1 → 1.4.2`. |

- **Tiêu chí bắt đầu kiểm thử (Entry Criteria – `1.4.1`):** Hoàn thành mã nguồn `1.3.1`–`1.3.4`, môi trường Local/Test DB chạy ổn định với `10` bảng CSDL, bộ dữ liệu mẫu `10–15` SV & file Excel giả lập đã sẵn sàng, `40` Test Cases được BA và PM duyệt.
- **Tiêu chí kết thúc kiểm thử (Exit Criteria – `1.4.1` & `1.4.2`):** Đạt `100%` `TM-01`, `TM-02` (`100%` Must-have), `0` lỗi `S1`/`S2` mở, các chỉ số `FAR/FRR` và độ trễ `< 3 s/lượt` đạt ngưỡng Mục `1.3`, hoàn thiện Test Report và biên bản kiểm thử E2E.

---

## 3. Ma Trận & Kế Hoạch Truyền Thông Dự Án (Communication Plan & Biên Bản Họp)

### 3.1. Phân tích kênh truyền thông & Ma trận Truyền thông Dự án (Communication Matrix)
- **Quy mô kênh truyền thông:** Áp dụng công thức quản lý truyền thông dự án (Chương 7/10 CSE392), số kênh giao tiếp giữa $n$ bên liên quan là $C = \dfrac{n(n-1)}{2}$:
  - **Nội bộ nhóm (`5` thành viên):** $C_{\text{nội bộ}} = \dfrac{5 \times 4}{2} = \mathbf{10\text{ kênh}}$.
  - **Bao gồm Giảng viên hướng dẫn (`6` bên trực tiếp):** $C_{\text{tổng}} = \dfrac{6 \times 5}{2} = \mathbf{15\text{ kênh}}$.
- Để tránh phân tán thông tin qua `15` kênh, nhóm thống nhất **nguồn sự thật duy nhất (Single Source of Truth)** tại **GitHub Repository (`nhom03-66httt1`) & GitHub Project `#5`**, kết hợp lịch họp định kỳ **2 lần/tuần (Thứ 4 & Chủ nhật)** đã thiết lập tại TH3 File `03` (§4.4).

| STT | Hạng mục truyền thông | Mục đích & Nội dung chính | Đối tượng nhận (Audience) | Người gửi / Chủ trì | Kênh & Công cụ | Tần suất / Thời điểm | Đầu ra lưu vết (Artifact) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Họp rà soát tiến độ & cân bằng tải định kỳ** | Cập nhật trạng thái Issue theo 5 cột Kanban, theo dõi đường găng `CP1`/`CP2`, rà soát `Utilization %` và tháo gỡ vướng mắc phần cứng/AI. | Toàn nhóm (`5/5` TV) | **PM** (`@nguyengiatang`) chủ trì; **BA/QA** ghi biên bản | Họp trực tiếp / Google Meet / Discord | **2 lần/tuần** *(Thứ 4 & Chủ nhật)* | Biên bản họp nhóm & cập nhật thẻ trên Project `#5` |
| **2** | **Đồng bộ kỹ thuật & Review sản phẩm hằng ngày** | Trao đổi đặc tả API/ERD/UI, bình luận tiến độ trong Issue, gắn `Refs #id`/`Closes #id` khi commit và kiểm duyệt chéo `In Review → Done`. | Toàn nhóm (trọng tâm `Dev 1`, `Dev 2`, `BA`, `QA`) | Thành viên phụ trách Issue (`R`) | **GitHub Issues, Pull Requests & Project `#5`** | Hằng ngày / ngay khi có commit mới | Lịch sử Commit, Comment Review & Kanban Board |
| **3** | **Trao đổi nhanh & Cảnh báo tắc nghẽn (`Blocked`)** | Phối hợp Pair Work (Hiển–Thiện phần Kiosk; Hiển–Hà đo FAR/FRR), cảnh báo tức thì khi lỗi driver USB-TTL, mất mạng hoặc trùng lịch thi (`R-08`). | Toàn nhóm (`5/5` TV) | Mọi thành viên | Nhóm Chat **Zalo / Messenger** | Thời gian thực *(SLA phản hồi `≤ 4 h` cho việc găng)* | Nhãn `blocked` / `risk:high` trên GitHub Issue liên quan |
| **4** | **Báo cáo cột mốc Milestone & Rà soát EVM/Rủi ro** | Tổng hợp tiến độ WBS, các chỉ số `SPI`/`CPI`/`EAC`, trạng thái 10 rủi ro (`R-01`–`R-10`) và kích hoạt Fast Tracking/Crashing khi vượt ngưỡng cảnh báo. | Toàn nhóm (`5/5` TV) & **GVHD** *(khi cần)* | **PM** (`@nguyengiatang`) & **QA** (`@nthuha06`) | Tài liệu Markdown trên GitHub & họp chốt mốc | Cuối mỗi giai đoạn (`M1`–`M4`) & mốc 50% (`2026-12-27`) | Báo cáo EVM, Risk Register (`02_...md`) & ảnh Roadmap |
| **5** | **Đề xuất & Phê duyệt thay đổi phạm vi (`CR`)** | Tiếp nhận yêu cầu thay đổi, phân tích tác động Scope/WBS/Effort/Risk theo quy trình 5 bước, trình GVHD nếu đụng Out-of-Scope hoặc hạn chót. | **PM**, **BA**, **GVHD** (nếu CR lớn) & Toàn nhóm | Người đề xuất → **BA** phân tích → **PM** phê duyệt | GitHub Issue (`type:change-request`) + Email/Trực tiếp với GVHD | Khi phát sinh *(đã thực hành `[CR-01]` `#17`)* | Nhật ký Change Log (`04_raci_va_kiem_soat_pham_vi.md`) |
| **6** | **Báo cáo định hướng, Nộp bài & Bảo vệ đồ án** | Trình bày tiến độ trên lớp, tiếp thu phản biện sửa lỗi tồn đọng TH1–TH4, mở Pull Request `[Nộp bài] nhom03-66httt1` về nhánh `main` và bảo vệ cuối kỳ. | **GVHD (Đỗ Oanh Cường)** & Hội đồng chấm đồ án | **PM** (`@nguyengiatang`) đại diện nhóm | Trực tiếp trên lớp, Email (`@e.tlu.edu.vn`), **GitHub Pull Request** | Theo hạn nộp TH1–TH4 & Đồ án cuối kỳ (`M_FINAL`) | Hồ sơ `projects/01-nckh/`, `baocao_doan.pdf`, Slide, Video Demo & PR |

---

### 3.2. Quy chuẩn truyền thông Git/GitHub & Cơ chế leo thang sự cố (Escalation Protocol)

#### Quy chuẩn cộng tác Git/GitHub (Khớp `README.md` & TH2)
- **Định dạng Commit chuẩn:** `<type>(nhom03-66httt1): [<taskXX|final>] <mô tả ngắn không dấu> (Refs/Closes #<id>)` — chỉ `git add nhom03-66httt1/`, tuyệt đối không commit trực tiếp lên `main`, luôn chạy `git pull --rebase origin nhom03-66httt1` trước khi push.
- **Kỷ luật bảng Kanban (`Project #5`):** Mọi gói công việc đi đúng 5 trạng thái `Backlog → To Do → In Progress → In Review → Done`; bắt buộc có kiểm tra chéo (`Peer Review`) tại `In Review` trước khi đóng Issue.
- **SLA phản hồi nội bộ:** Trao đổi thông thường phản hồi trong **`≤ 12 giờ`**; Issue thuộc Đường găng (`critical-path`), lỗi `S1` hoặc rủi ro `risk:high` (`#24`, `#25`, `#26`) phản hồi trong **`≤ 4 giờ`**.

#### Ma trận báo cáo vượt cấp sự cố (Escalation Matrix)
| Cấp độ | Ngưỡng kích hoạt (Trigger) | Người tiếp nhận & Hành động bắt buộc | Thời gian xử lý tối đa |
| :---: | :--- | :--- | :---: |
| **Cấp 1 (Kỹ thuật nội bộ)** | Xung đột cấu trúc API/JSON (`R-09`), lỗi `S2`/`S3`, vướng kỹ năng (`GAP-01`–`GAP-04`). | Trao đổi trực tiếp giữa người thực hiện và nhân sự **Backup** (`SPOF-01`–`SPOF-04`) qua Pair Work / GitHub Issue comment. | **`≤ 24 giờ`** |
| **Cấp 2 (Quản trị dự án – PM)** | Gói Đường găng (`CP1`/`CP2`) trễ `> 2 ngày`, thành viên quá tải `> 85%` (`R-08`), `SPI < 0.90` hoặc `CPI < 0.90` (như mốc `2026-12-27`), hư hỏng cảm biến đột xuất (`R-02`/`R-10`). | Báo ngay **PM (`@nguyengiatang`)**; họp khẩn toàn nhóm, kích hoạt **Fast Tracking (Mock API)** + **Crashing** (`Hà +10 h`, `Tăng +6 h`) hoặc đóng băng gói `Could-have` (`1.3.6`) / chuyển dự phòng LAN. | **`≤ 12 giờ`** từ khi phát hiện |
| **Cấp 3 (Cấp phê duyệt – GVHD)** | Yêu cầu thay đổi đụng **Out-of-Scope** (`CR` mức lớn), nguy cơ trễ hạn chót học phần `2027-01-24` hoặc thay đổi cấu trúc bàn giao. | **PM** tổng hợp báo cáo tác động (có thẩm định của BA/QA) và báo cáo xin chỉ đạo trực tiếp từ **GVHD (Đỗ Oanh Cường)** qua Email / buổi học trên lớp. | **`≤ 24 giờ`** |

---

### 3.3. Tổng hợp Biên bản họp nhóm tiêu biểu (Meeting Minutes)

Dưới đây là **04 Biên bản họp nhóm chính thức** xuyên suốt 4 giai đoạn dự án, ghi nhận đầy đủ các mốc ra quyết định khớp với lịch sử thực hiện từ TH1–TH4 đến Đồ án cuối kỳ `M_FINAL`:

#### Biên bản họp số 01 — Khởi tạo dự án, Phân vai & Chốt Phạm vi / WBS
- **Thời gian:** `2026-11-30` (Tuần 1 – Khởi tạo dự án) | **Hình thức:** Họp trực tiếp & trực tuyến
- **Thành phần tham dự (`5/5`):** Nguyễn Gia Tăng (`PM` – Chủ trì), Đinh Phúc Đông (`BA` – Thư ký), Lê Thành Hiển (`Dev 1`), Trần Đức Thiện (`Dev 2`), Ngọ Thị Thu Hà (`QA`).
- **Nội dung & Quyết định đã chốt:**
  1. Thống nhất tên đề tài NCKH: *Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay* và cấu trúc nhánh/thư mục `nhom03-66httt1/` theo `README.md`.
  2. Chốt phân vai 5 thành viên theo thế mạnh (`PM`, `BA`, `Dev 1` Backend/DB/AI, `Dev 2` Frontend/Phần cứng, `QA` Kiểm thử & Rủi ro).
  3. Chốt ranh giới **In-Scope** (MoSCoW) và **Out-of-Scope** (không tích hợp trực tiếp hệ thống tín chỉ nhà trường, không nhận dạng đám đông CCTV, không tự chế tạo bo mạch, không mua GPU chuyên dụng).
  4. Chốt cây **WBS 3 cấp gồm 4 giai đoạn – 16 gói công việc (`1.1.1`–`1.4.3`)** và ma trận **RACI** ánh xạ 1–1.
- **Action Items:** Hoàn thiện `danhsachnhom.md` và 4 tệp Task 01 (`01-pham-vi-du-an/`), đóng Issue `#15` (`1.1.1`) và `#16` (`1.1.2`) đúng tiến độ `M1`.

#### Biên bản họp số 02 — Ánh xạ GitHub Projects, Đánh giá Rủi ro & Xử lý `[CR-01]`
- **Thời gian:** `2026-12-09` & phiên rà soát `2026-12-12` (Tuần 2 – Chuyển tiếp GĐ 1 → GĐ 2) | **Hình thức:** Họp trực tuyến & thao tác trực tiếp trên GitHub
- **Thành phần tham dự (`5/5`):** Đủ `5/5` thành viên (Nguyễn Gia Tăng chủ trì; Ngọ Thị Thu Hà chủ trì phần rủi ro).
- **Nội dung & Quyết định đã chốt:**
  1. Ánh xạ đủ `16/16` gói WBS lên GitHub Project `#5` (`3` Views: Table, Board 5 cột, Roadmap), `4` Milestones và `11` Labels chuẩn; hoàn tất mô phỏng vòng đời 4 bước trên `#10` (`174e775`, `01_luong_giao_dien_sv_gv.md`) và `#11` (`7c3175a`, `02_luong_giao_dien_admin_kiosk.md`).
  2. Xác định 2 rủi ro **Nghiêm trọng (`16/25đ`)**: `R-01` (ánh sáng/góc mặt) và `R-02` (driver USB-TTL/tay ướt trên `AS608`/`R307`); chốt giải pháp thu `3–5` góc khuôn mặt, lưu `≥ 2` mẫu vân tay/SV và xây dựng chức năng **điểm danh bù / ngoại lệ** cho Giảng viên.
  3. **Quyết định xử lý `[CR-01]` (Issue [`#17`](https://github.com/nguyengiatang/project-qldacnttt/issues/17)):** Từ chối yêu cầu đồng bộ API hai chiều trực tiếp với hệ thống tín chỉ nhà trường do chạm `Out-of-scope` (`R-07`) và phát sinh `+40–55 h`; đóng `#17` với trạng thái **`Closed as not planned`**, giữ vững Import Excel/CSV & Export Excel/PDF.
  4. Thống nhất lịch họp & cập nhật Kanban cố định **Thứ 4 & Chủ nhật hàng tuần**, bắt buộc `git pull --rebase` trước khi push.
- **Action Items:** Tiếp tục triển khai các gói `#12` (`1.1.3`), `#13` (`1.2.1`), `#14` (`1.2.2`); QA khởi động **Early QA** soạn khung Test Plan/Case song song.

#### Biên bản họp số 03 — Chốt Cân bằng Nguồn lực (TH3) & Đường cơ sở Tiến độ CPM (TH4)
- **Thời gian:** `2026-12-20` (Cuối Tuần 3 – Kết thúc tuần thi giữa kỳ `FF = 0.50`) | **Hình thức:** Họp trực tuyến
- **Thành phần tham dự (`5/5`):** Đủ `5/5` thành viên (Nguyễn Gia Tăng chủ trì; Đinh Phúc Đông trình bày CPM; Trần Đức Thiện trình bày `Z-score` & nén tiến độ).
- **Nội dung & Quyết định đã chốt:**
  1. **Khóa Resource Baseline (TH3):** Tổng PERT `E = 326.00 h` (`+48.90 h` dự phòng 15%); phê duyệt phương án cân bằng tải xử lý triệt để quá tải của `Dev 1` (`114.4% → 75.5%`), đưa `5/5` thành viên vào vùng tối ưu **`64.3%–75.5%`** (`Max–Min = 11.2%`); chốt dự toán chi phí trực tiếp `1.050.000 VNĐ` (khuyến nghị kịch bản tối ưu `460.000 VNĐ`).
  2. **Khóa Schedule Baseline (TH4):** Mạng PDM `16` nút / `28` liên kết (`DAG` hợp lệ), 2 Đường găng song song `CP1` & `CP2` (`11/16` gói găng, $D_{\text{CP}} = 54$ ngày, kết thúc `2027-01-22`, sớm hơn hạn `2027-01-24` là `2` ngày).
  3. Do xác suất gốc trên `CP2` đạt $P(X \le 56) = 71.36\%$ (`< 85%`), chốt sẵn phương án nén tiến độ kết hợp (**Mock API + Crashing `Hà +10 h`, `Tăng +6 h`**) rút `-8` ngày nếu gói `1.3.2` phát sinh trễ.
  4. Đồng bộ `16/16` Start/Target Date, cập nhật Due Date 4 Milestones (`12-12`, `12-23`, `01-13`, `01-22`) và gắn nhãn `critical-path` cho `11/11` Issue găng (`roadmap_baseline.png`).
- **Action Items:** Hoàn tất Checklist `C01–C15` (TH3) và `S01–S15` (TH4); bước vào GĐ 3 lập trình Core AI, Backend, Frontend và Kiosk từ `2026-12-21`.

#### Biên bản họp số 04 — Rà soát EVM mốc 50%, Sửa lỗi tồn đọng & Triển khai Đồ án cuối kỳ (`M_FINAL`)
- **Thời gian:** `2026-12-28` (Đầu Tuần 5 – Khởi động `05-do-an-cuoi-ky`) | **Hình thức:** Họp trực tuyến toàn nhóm
- **Thành phần tham dự (`5/5`):** Nguyễn Gia Tăng (`PM` – Chủ trì), Đinh Phúc Đông (`BA`), Lê Thành Hiển (`Dev 1`), Trần Đức Thiện (`Dev 2`), Ngọ Thị Thu Hà (`QA` – Thư ký).
- **Nội dung & Quyết định đã chốt:**
  1. **Đánh giá EVM tại mốc 50% thời gian (`2026-12-27`):** Ghi nhận `PV = 36.827.100 VNĐ`, `EV = 32.408.000 VNĐ`, `AC = 36.009.000 VNĐ` $\Rightarrow$ **`SPI = 0.88`**, **`CPI = 0.90`** (cảnh báo kép do lỗi driver USB-TTL ở `1.3.2` và tinh chỉnh API ở `1.3.1`).
  2. **Kích hoạt đồng thời 02 biện pháp khắc phục:** (a) **Fast Tracking** dùng API Contract + Mock Data đẩy sớm `1.3.3` & `1.3.4`; (b) **Crashing nội bộ** điều động **Hà** (`+10 h`) và **Tăng** (`+6 h`) hỗ trợ thu mẫu & test hồi quy, đồng thời sẵn sàng tối giản gói `Could-have` (`1.3.6`) để giữ trần `EAC ≤ BAC` (`70.653.000 VNĐ`).
  3. **Sửa dứt điểm lỗi tồn đọng TH1–TH4** (commit `92130a6`, `a95568b`): xóa các tệp nháp cũ ở `docs/`, sửa `9` liên kết gãy và chuẩn hóa đồng bộ hình thức toàn bộ hồ sơ `01`–`04`.
  4. **Khởi tạo Milestone `M_FINAL` (`Due Date: 2027-01-12`)** với 3 nhãn (`final-project`, `risk:high`, `quality-gate`) và **9 Issues cuối kỳ (`#18`–`#26`)**, chốt phân công bàn giao:

| Mã hạng mục | Issue # | Tệp / Sản phẩm bàn giao | Người thực hiện / Phối hợp | Thời hạn (`Target Date`) |
| :---: | :---: | :--- | :--- | :---: |
| **`FINAL-01`** | [`#18`](https://github.com/nguyengiatang/project-qldacnttt/issues/18) | `01_tong_hop_du_an_va_baseline.md` & minh chứng Board/Roadmap | `@nthuha06`, `@nguyengiatang`, `@dongphucdinh` | `2026-12-30` *(Done)* |
| **`FINAL-02`** | [`#19`](https://github.com/nguyengiatang/project-qldacnttt/issues/19) | `02_chi_phi_evm_va_rui_ro.md` (BAC, EVM, Risk Register) | `@dongphucdinh`, `@nthuha06`, `@nguyengiatang` | `2027-01-03` *(Done)* |
| **`FINAL-03`** | [`#20`](https://github.com/nguyengiatang/project-qldacnttt/issues/20) | `03_chat_luong_va_truyen_thong.md` (QA/QC, FAR/FRR, Test Plan, Truyền thông) | **Lê Thành Hiển (`@Hle272`)** *(thực hiện)* | `2027-01-05` |
| **`FINAL-04`** | [`#21`](https://github.com/nguyengiatang/project-qldacnttt/issues/21) | `04_ho_so_goi_thau_rut_gon.md` (Make-or-Buy, RFP, Hợp đồng) | `@dongphucdinh`, `@thien2451160828` | `2027-01-08` |
| **`FINAL-05`** | [`#22`](https://github.com/nguyengiatang/project-qldacnttt/issues/22) | `05_danh_gia_dong_du_an_va_checklist.md` (Lessons Learned & Checklist) | `@nguyengiatang`, `@dongphucdinh`, `@nthuha06` | `2027-01-11` |
| **`FINAL-06` & `RISK-01..03`** | [`#23`](https://github.com/nguyengiatang/project-qldacnttt/issues/23)–[`#26`](https://github.com/nguyengiatang/project-qldacnttt/issues/26) | Vận hành GitHub Projects, Quality Gate & kiểm soát 3 rủi ro `risk:high` (`R-01`, `R-02`, `R-06`) | Toàn nhóm theo phân công `Assignees` | `2027-01-06` → `2027-01-12` |

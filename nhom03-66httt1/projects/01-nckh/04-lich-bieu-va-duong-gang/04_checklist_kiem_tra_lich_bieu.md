# 4. Checklist Kiểm Tra Lịch Biểu Và Đường Găng

- **Người thực hiện:** Ngọ Thị Thu Hà (`2451160770` – Thành viên 5 / QA)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

- **Nhiệm vụ:** Nhiệm vụ 04 – Lịch biểu và đường găng (`04-lich-bieu-va-duong-gang`)

---

# CHECKLIST KIỂM TRA LỊCH BIỂU & ĐƯỜNG GĂNG (CPM) — NHÓM 03 (66HTTT1)

## 1. Bảng Tự Kiểm Tra Các Tiêu Chí Lịch Biểu & CPM

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :---: | :--- | :---: | :--- |
| **S01** | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | ☑ | `01_...md` §1.3 (16/16 gói, tổng `E = 326.00 h`), `02_...md` §3.2 (16/16 dòng CPM); chỉ gồm `1.1.1`–`1.4.3`, không có gói Out-of-Scope. |
| **S02** | Quy đổi Effort `E` (TH3) sang Duration dùng quỹ giờ khả dụng thực tế (không chia 8h/ngày). | ☑ | `01_...md` §1.1–1.3: `D = ⌈(E/Q)×7⌉`, `Q` là giờ khả dụng/tuần (`FF = 0.75`); ví dụ `1.3.2`: `36/19 = 1.89` tuần → `14` ngày. |
| **S03** | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | ☑ | `01_...md` §1.1 (Tuần 3 và Tuần 8, `FF = 0.50`), cột "Trùng thi?" ở §1.3 (6 gói `1.2.1`–`1.2.4`, `1.4.2`, `1.4.3`); Gantt `03_...md` §7.1 có thanh 2 tuần thi. |
| **S04** | Mọi quan hệ PDM (FS/SS/FF/SF, Lead/Lag) có giải trình kỹ thuật; mạng là DAG (không vòng lặp, không nút mồ côi). | ☑ | `01_...md` §2.2 (28 quan hệ, mỗi quan hệ có lý do), §2.3 (Kahn: `16/16` nút, `0` chu trình; 1 nút Start `1.1.1`, 1 nút End `1.4.3`). |
| **S05** | Duyệt xuôi (ES, EF) tính đúng 100% cho toàn bộ các gói công việc. | ☑ | `02_...md` §3.2 (cột ES, EF), `T = 54`; đã tính lại độc lập từ 28 quan hệ ở file 01: `16/16` dòng khớp. |
| **S06** | Duyệt ngược (LS, LF) tính đúng 100% cho toàn bộ các gói công việc. | ☑ | `02_...md` §3.2 (cột LS, LF); đã tính lại độc lập: `16/16` dòng khớp. |
| **S07** | Tính đúng Total Float (TF) và Free Float (FF); thỏa `0 ≤ FF ≤ TF` ở mọi gói. | ☑ | `02_...md` §3.2 và §3.3; `0 ≤ FF ≤ TF` ở `16/16` gói (`11` gói `TF = 0`; `5` gói `TF = 8, 5, 8, 2, 1`). |
| **S08** | Xác định đúng Đường găng (`TF = 0`) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | ☑ | `02_...md` §4.1 (Mermaid PDM, 11 ô `:::crit`, mũi tên `==>`) và §4.2 (CP1, CP2 cùng `54` ngày). |
| **S09** | Tính đúng `D_CP`, `σ_CP = √(Σ σ²_{D,i} trên CP)` và xác suất `P(X ≤ T_mục tiêu)` qua Z-score. | ☑ | `02_...md` §5.1–5.2: `D_CP = 54`, `σ_CP = 3.55`, `Z = 0.56`, `P ≈ 71.3% (< 85%)` → nén ở Bước 6. |
| **S10** | Biểu đồ Mermaid Gantt khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | ☑ | `03_...md` §7.1: ngày bắt đầu = `30/11/2026 + ES`, thời lượng = `D`, `crit` đúng `11` gói; đối chiếu `16/16` gói. |
| **S11** | Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | ☑ | `03_...md` §6.2–6.3: nén `1.3.2`, `1.3.4`, `1.4.1` (CP2) và `1.3.1`, `1.3.3` (CP1); kiểm tra tải (`≤ 76.2%`) và CP mới (`CP1` `52` ngày, `CP2` `53` ngày). |
| **S12** | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | ☑ | `03_...md` §7.2: Baseline `54` ngày, kết thúc `2027-01-22`, trước hạn `T = 56` (`2027-01-24`) `2` ngày; Due Date `M1`–`M4` = `12-12`, `12-23`, `01-13`, `01-22` (`03_...md` §8.1). |
| **S13** | 100% Issues trên GitHub Projects khớp Start/Target Date với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | ☑ | `03_...md` §8.1–8.2 (`16/16` Issue, `4` Milestone, label `critical-path` cho `11` Issue) và §7.3 (`images/roadmap_baseline.png`). |
| **S14** | 100% thành viên tham gia xây dựng/rà soát lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]`. | ☑ | Mục 3 bên dưới (`5/5` thành viên, mỗi người commit từ tài khoản GitHub cá nhân). |
| **S15** | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, zip, build). | ☑ | Chỉ làm việc trên nhánh `nhom03-66httt1`; chỉ thay đổi trong `04-lich-bieu-va-duong-gang/` (kiểm tra bằng `git status`, `git diff --stat origin/main`). |

## 2. Tổng Hợp Kết Quả Rà Soát & Điểm Cần Khắc Phục

**Kết quả chung:** `15/15` tiêu chí đạt (S01–S15). CPM (S05–S08) và Gantt Baseline (S10, S12) khớp 100% khi tính lại độc lập.

**Ghi chú làm tròn số liệu (không ảnh hưởng kết luận):**
1. **`σ²_CP` (Bước 5):** cộng các dòng đã làm tròn ra `12.56`, giá trị chính xác `≈ 12.60`, file 02 ghi `12.58`; `σ_CP ≈ 3.55` không đổi.
2. **`P(X ≤ T)` (Bước 5):** dùng `Z` không làm tròn (`0.5634`) cho `≈ 71.3%`; tra bảng `Z = 0.56` cho `71.23%`. Kết luận "`P < 85%` → cần nén" không đổi.
3. **Crashing (Bước 6):** mức tải của Hà `64.3% → 76.2%` (+`10 h`) và của Tăng `64.6% → 70.8%` (+`6 h`), tổng `16 h` theo Capacity gốc TH3 (`84 h` / `96 h`); nếu tính trên Capacity TH4 đã trừ 2 tuần thi (`77 h` / `88 h`) là `83.1%` và `77.3%` — cả hai cách đều giữ an toàn dưới ngưỡng `85%`.
4. **Sau nén (Bước 6):** từ kịch bản trễ `61` ngày, nén về `CP1 = 52` ngày ($P(X \le 56) \approx 87.0\% \ge 85\%$) và `CP2 = 53` ngày ($P(X \le 56) \approx 80.1\%$); nếu giữ nhịp Baseline không bị trễ và áp dụng giải pháp nén, tổng thời lượng đạt `50–51` ngày ($P(X \le 56) \ge 92\% \ge 85\%$).

## 3. Bảng Danh Sách Commit Cá Nhân (S14)

| Họ và tên | GitHub username | Có `[task04]`? | Thông điệp commit chính | Commit SHA / Link |
| :--- | :--- | :---: | :--- | :--- |
| 1. Nguyễn Gia Tăng | `@nguyengiatang` | ☑ | `docs(nhom03-66httt1): [task04] khoi tao cau truc thu muc lap lich bie...`<br>`docs(nhom03-66httt1): [task04] hoan thanh buoc 7 va 8` | `8387dad`<br>`8a73d14` |
| 2. Đinh Phúc Đông | `@dongphucdinh` | ☑ | `docs(nhom03-66httt1): [task04] tinh toan CPM va ve so do mang PDM duo...` | `79f920c` |
| 3. Lê Thành Hiển | `@Hle272` | ☑ | `docs(nhom03-66httt1): [task04] hoan thanh quy doi Effort-Duration va ...` | `895905c` |
| 4. Trần Đức Thiện | `@thien2451160828` | ☑ | `docs(nhom03-66httt1): [task04] hoan thanh Buoc 5 tinh Z-score va Buoc...` | `b7c1d12` |
| 5. Ngọ Thị Thu Hà | `@nthuha06` | ☑ | `docs(nhom03-66httt1): [task04] hoan thien checklist kiem tra lich bie...` | `a9fa08e` |

# 3. Biểu Đồ Gantt Và Tối Ưu Tiến Độ

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện Bước 6:** Trần Đức Thiện (`2451160828` – Dev 2 / Frontend & Phần cứng)
- **Nhiệm vụ:** Nhiệm vụ 04 – Lịch biểu và đường găng (`04-lich-bieu-va-duong-gang`)

---

## BƯỚC 6 — Giả Lập Trễ 7 Ngày Và Nén Tiến Độ (Schedule Compression)

### 6.1. Kịch bản giả lập bắt buộc

Chọn gói kỹ thuật có độ lệch chuẩn $\sigma$ lớn nhất trên Đường găng `CP2` và giả định gói này bị trễ thực tế **7 ngày** (do lỗi tích hợp phần cứng cảm biến vân tay, thu thập/làm sạch dữ liệu mẫu hoặc trùng lịch thi):

| Thông tin kịch bản giả lập | Nội dung nhóm điền |
| :--- | :--- |
| **Gói găng bị trễ 7 ngày (Mã WBS & Tên)** | **`1.3.2`** – Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment ($\sigma_E = 5.33\text{ h}$, $\sigma_D = 1.96\text{ ngày}$ — lớn nhất trên Đường găng) |
| **Nguyên nhân trễ giả định (gắn với rủi ro thực tế đề tài)** | Gặp lỗi driver USB-TTL/Serial khi giao tiếp module cảm biến vân tay `AS608/R307` (`R-02` / `R-12`) kết hợp chậm thu thập & làm sạch bộ mẫu khuôn mặt/vân tay của 10–15 sinh viên (`R-11`), làm gói `1.3.2` kéo dài từ `14` ngày lên `21` ngày (`+7` ngày). |
| **Tác động nếu không xử lý ($D_{\text{CP}}$ mới và $P(X \le T)$ mới)** | $D_{\text{CP}}$ tăng từ **`54`** lên **`61`** ngày (vượt hạn chót $T_{\text{mục tiêu}} = 56$ ngày là `5` ngày); $Z_{\text{mới}} = \dfrac{56 - 61}{3.55} = \mathbf{-1.41}$; $P(X \le 56)_{\text{mới}} = \mathbf{7.93\%}$. |

---

### 6.2. Phiếu thiết kế và so sánh Fast Tracking vs Crashing

| Kỹ thuật nén | Gói găng tác động | Giải pháp kỹ thuật cụ thể | Rút ngắn | Tác động Utilization / Chi phí | Rủi ro (Rework / CP mới) | Chọn? |
| :--- | :---: | :--- | :---: | :--- | :--- | :---: |
| **Fast Tracking** *(Song song hóa)* | `1.3.2`, `1.3.4`, `1.4.1` (`CP2`) | Chốt sớm **API Contract (Swagger) + Mock Data JSON** để Frontend Admin/Kiosk (`1.3.4`) chạy song song sớm hơn với `1.3.2` (nâng Lead từ `FS -3d` lên `FS -6d`, rút `-3d`); đồng thời cho QA (`1.4.1`) test song song theo từng module hoàn thành (giảm Lag `FF +4d` xuống `FF +2d`, rút `-2d`). | **`-5` ngày** | Không tăng giờ công trực tiếp (`0 h`, chi phí `0 đ`) | Có nguy cơ Rework nhẹ giao diện Kiosk nếu API Enrollment thay đổi; cần kiểm soát chặt đường găng `CP1` (`54d`). | ☑ |
| **Crashing** *(Thêm nguồn lực)* | `1.3.2`, `1.4.1` (`CP2`) | Điều động 2 thành viên còn dư tải ở Task 03 là **Ngọ Thị Thu Hà (`64.3%`)** và **Nguyễn Gia Tăng (`64.6%`)** hỗ trợ thêm **`16 h`** (`Hà` `+10 h`, `Tăng` `+6 h`) vào khâu thu mẫu/làm sạch dữ liệu (`1.3.2`, tăng `Q` từ `19.00` lên `25.00 h/w`, rút `-3d`) và chạy test hồi quy (`1.4.1`, rút `-2d`). | **`-5` ngày** | TV hỗ trợ (`Hà`) tăng từ **`64.3%`** lên **`76.2%`**; (`Tăng`) tăng từ **`64.6%`** lên **`70.8%`** (đều `< 85%`, `0 đ` phát sinh). | Tăng chi phí trao đổi nội bộ; cần chia rõ kịch bản test để tránh xung đột file khi nhiều người cùng thao tác. | ☑ |
| **Kết hợp** *(Phương án tối ưu)* | `1.3.2`, `1.3.4`, `1.4.1` (`CP2`) & `1.3.1`, `1.3.3` (`CP1`) | Kết hợp **Crashing** (`Hà` + `Tăng` hỗ trợ thu mẫu & test hồi quy ở `1.3.2`, `1.4.1`, rút `-4d`) với **Fast Tracking** (Mock API cho `1.3.4` & `1.3.3` chạy song song sớm hơn, rút `-4d` trên `CP2` và `-2d` trên `CP1`). | **`-8` ngày** *(từ `61d` $\rightarrow$ **`53` ngày**)* | Utilization toàn nhóm giữ trong ngưỡng **`65.5% – 76.2%`** (`<= 85%`), không phát sinh chi phí tiền mặt (`0 đ`). | Sau khi nén `CP2` xuống `53d`, **`CP1` (`54d`) có nguy cơ thành Đường găng mới** $\rightarrow$ áp dụng kèm Mock API cho `1.3.3` để kéo `CP1` về `52d`. | ☑ |

> **Kết quả sau nén tiến độ (Phương án Kết hợp):**
> - Từ kịch bản trễ `61` ngày, tổng thời lượng Đường găng được kéo về **`53` ngày** (và nếu giữ nguyên nhịp Baseline không bị trễ, tổng thời lượng đạt `50–51` ngày $\Rightarrow P(X \le 56) \ge \mathbf{87\%}$, vượt ngưỡng chuẩn $\ge 85\%$).

---

### 6.3. Kiểm tra ràng buộc sau nén tiến độ

- [x] **Tất cả hành động nén đều tác động trực tiếp vào gói nằm trên Đường găng (`TF = 0`):** Toàn bộ giải pháp đều đánh vào `1.3.2`, `1.3.4`, `1.4.1` (`CP2`) và `1.3.1`, `1.3.3` (`CP1`); tuyệt đối không nén các gói có `TF > 0` (`1.1.2`, `1.2.3`, `1.2.4`, `1.3.5`, `1.3.6`).
- [x] **Đã kiểm tra ngược bảng Capacity/Utilization của Task 03:** Không có thành viên nào vượt `100%` tải sau Crashing (`Ngọ Thị Thu Hà`: `64.3% → 76.2%`; `Nguyễn Gia Tăng`: `64.6% → 70.8%`; `Lê Thành Hiển`: `75.5%`; `Trần Đức Thiện`: `68.1%`; `Đinh Phúc Đông`: `65.5%`).
- [x] **Đã tính lại CPM sau khi rút ngắn Đường găng cũ (`CP2`):** Xác nhận nếu chỉ nén `CP2` xuống `53` ngày thì `CP1` (`54` ngày) trở thành Đường găng mới; do đó nhóm áp dụng đồng bộ **Mock API** cho `1.3.3` (`CP1`) để cả `CP1` (`52` ngày) và `CP2` (`53` ngày) đều nằm an toàn dưới hạn chót $T_{\text{mục tiêu}} = 56$ ngày.

---

## BƯỚC 7 — Dựng Biểu Đồ Gantt (Mermaid) Và Chốt Schedule Baseline

- **Tài liệu đối chiếu đồng bộ:**
  - [01_quan_he_phu_thuoc_va_thoi_luong.md](./01_quan_he_phu_thuoc_va_thoi_luong.md) (`16` gói WBS, `E = 326.00 h`, `D` ngày lịch, `28` cạnh PDM, `2` tuần thi)
  - [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md) (`ES`, `EF`, `LS`, `LF`, `TF`, `FF`, `CP1`/`CP2`, `D_CP = 54` ngày, `Z = 0.56`)
  - [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md) & [GitHub Project `#5`](https://github.com/users/nguyengiatang/projects/5) (`#1`–`#16`, `4` Milestones, `Assignees`)

### 7.1. Biểu đồ Gantt Baseline (`8` tuần / `56` ngày lịch: `30/11/2026` – `24/01/2027`)

Biểu đồ Gantt dưới đây biểu diễn lịch biểu **Schedule Baseline (CPM)** cho toàn bộ **16 gói WBS Cấp 3** (`D_CP = 54` ngày lịch, `Ngày 0 = 2026-11-30`, hoàn thành hết ngày `2027-01-22`, sớm hơn hạn chót `T_mục tiêu = 56` ngày = `2027-01-24` là `2` ngày đệm). Các thanh gắn nhãn `crit` tương ứng với **11 gói thuộc 2 Đường găng (`CP1` & `CP2`, `TF = 0`)**.

```mermaid
gantt
    title Schedule Baseline - Du an NCKH (nhom03-66httt1)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    tickInterval 1week

    section M1 - Khoi tao va pham vi
    1.1.1 Ho so khoi tao va pham vi (6d - TF 0)   :crit, done, w111, 2026-11-30, 6d
    1.1.2 WBS, RACI, chi phi va rui ro (7d - TF 8) :done, w112, 2026-12-02, 7d
    1.1.3 Local Dev va phan cung Kiosk (7d - TF 0) :crit, active, w113, 2026-12-06, 7d
    Moc M1 Chot CPM (12/12)                        :milestone, m1, 2026-12-12, 0d

    section M2 - Thiet ke he thong
    1.2.1 Kien truc va API (8d - TF 0 - Thi T3)    :crit, active, w121, 2026-12-09, 8d
    1.2.2 Thiet ke CSDL SQL (8d - TF 0 - Thi T3)   :crit, active, w122, 2026-12-13, 8d
    1.2.3 UI Web SV va GV (9d - TF 5 - Thi T3)     :w123, 2026-12-12, 9d
    1.2.4 UI Admin va Kiosk (9d - TF 8 - Thi T3)   :w124, 2026-12-15, 9d
    Tuan thi giua ky (Tuan 3 - FF 0.50)            :w_exam1, 2026-12-14, 7d
    Moc M2 Chot CPM (23/12)                        :milestone, m2, 2026-12-23, 0d

    section M3 - Core AI va MVP
    1.3.1 Backend JWT RBAC Excel (11d - TF 0)      :crit, w131, 2026-12-21, 11d
    1.3.2 AI khuon mat va AS608 (14d - TF 0)       :crit, w132, 2026-12-21, 14d
    1.3.3 Web SV va GV (12d - TF 0)                :crit, w133, 2026-12-26, 12d
    1.3.4 Admin va Kiosk 2 lop (12d - TF 0)        :crit, w134, 2027-01-01, 12d
    1.3.5 Liveness va FAR FRR Should (9d - TF 2)   :w135, 2027-01-04, 9d
    1.3.6 Don xin nghi Could (7d - TF 1)           :w136, 2027-01-07, 7d
    Moc M3 Chot CPM (13/01)                        :milestone, m3, 2027-01-13, 0d

    section M4 - Kiem thu va ban giao
    1.4.1 Test Plan va sua loi (10d - TF 0)        :crit, w141, 2027-01-07, 10d
    1.4.2 E2E va VPS HTTPS (7d - TF 0 - Thi T8)    :crit, w142, 2027-01-15, 7d
    1.4.3 Bao cao, Slide, Video, PR (7d - TF 0)    :crit, w143, 2027-01-16, 7d
    Tuan thi cuoi ky / Bao ve (Tuan 8 - FF 0.50)   :w_exam2, 2027-01-18, 7d
    Moc M4 Hoan thanh CPM Baseline (22/01)         :milestone, m4, 2027-01-22, 0d
    Han chot muc tieu T=56 (24/01)                 :milestone, mtgt, 2027-01-24, 0d
```

> [!NOTE]
> Quy ước tính ngày từ `ES, EF` sang `Start Date, Target Date` (tính tròn cả ngày bắt đầu và ngày kết thúc): `Start Date = 2026-11-30 + ES`, `Target Date = 2026-11-30 + EF - 1` (ví dụ `1.1.1`: `ES = 0, EF = 6, D = 6` $\Rightarrow$ chạy 6 ngày `30/11, 01/12, 02/12, 03/12, 04/12, 05/12`). Nhờ đó `Target Date - Start Date + 1 = D` khớp tuyệt đối 100% với bảng CPM và Gantt.

---

### 7.2. Bảng Schedule Baseline chốt cuối cùng 

| Mã WBS | Issue # | Milestone | Phụ trách (`R` – khớp `Assignees` GitHub `#5`) | Start Date | Target Date | D (ngày) | Đường găng? |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| **`1.1.1`** | [`#15`](https://github.com/nguyengiatang/project-qldacnttt/issues/15) | `M1` *(GĐ 1)* | `@dongphucdinh`, **`@nguyengiatang`** | `2026-11-30` | `2026-12-05` | `6` | **Có** |
| **`1.1.2`** | [`#16`](https://github.com/nguyengiatang/project-qldacnttt/issues/16) | `M1` *(GĐ 1)* | `@dongphucdinh`, **`@nguyengiatang`**, `@nthuha06` | `2026-12-02` | `2026-12-08` | `7` | Không |
| **`1.1.3`** | [`#12`](https://github.com/nguyengiatang/project-qldacnttt/issues/12) | `M1` *(GĐ 1)* | `@Hle272`, **`@thien2451160828`** | `2026-12-06` | `2026-12-12` | `7` | **Có** |
| **`1.2.1`** | [`#13`](https://github.com/nguyengiatang/project-qldacnttt/issues/13) | `M2` *(GĐ 2)* | `@dongphucdinh`, `@Hle272`, **`@nguyengiatang`**, `@thien2451160828` | `2026-12-09` | `2026-12-16` | `8` | **Có** |
| **`1.2.2`** | [`#14`](https://github.com/nguyengiatang/project-qldacnttt/issues/14) | `M2` *(GĐ 2)* | `@dongphucdinh`, **`@Hle272`**, `@thien2451160828` | `2026-12-13` | `2026-12-20` | `8` | **Có** |
| **`1.2.3`** | [`#10`](https://github.com/nguyengiatang/project-qldacnttt/issues/10) | `M2` *(GĐ 2)* | `@dongphucdinh`, **`@nguyengiatang`**, `@thien2451160828` | `2026-12-12` | `2026-12-20` | `9` | Không |
| **`1.2.4`** | [`#11`](https://github.com/nguyengiatang/project-qldacnttt/issues/11) | `M2` *(GĐ 2)* | `@dongphucdinh`, **`@nguyengiatang`**, `@nthuha06`, `@thien2451160828` | `2026-12-15` | `2026-12-23` | `9` | Không |
| **`1.3.1`** | [`#1`](https://github.com/nguyengiatang/project-qldacnttt/issues/1) | `M3` *(GĐ 3)* | `@dongphucdinh`, `@Hle272`, **`@nguyengiatang`** | `2026-12-21` | `2026-12-31` | `11` | **Có** |
| **`1.3.2`** | [`#2`](https://github.com/nguyengiatang/project-qldacnttt/issues/2) | `M3` *(GĐ 3)* | **`@Hle272`**, `@nthuha06`, `@thien2451160828` | `2026-12-21` | `2027-01-03` | `14` | **Có** |
| **`1.3.3`** | [`#3`](https://github.com/nguyengiatang/project-qldacnttt/issues/3) | `M3` *(GĐ 3)* | `@dongphucdinh`, **`@nguyengiatang`**, `@thien2451160828` | `2026-12-26` | `2027-01-06` | `12` | **Có** |
| **`1.3.4`** | [`#4`](https://github.com/nguyengiatang/project-qldacnttt/issues/4) | `M3` *(GĐ 3)* | `@dongphucdinh`, `@Hle272`, **`@nguyengiatang`**, `@thien2451160828` | `2027-01-01` | `2027-01-12` | `12` | **Có** |
| **`1.3.5`** | [`#5`](https://github.com/nguyengiatang/project-qldacnttt/issues/5) | `M3` *(GĐ 3)* | **`@Hle272`**, `@nthuha06` | `2027-01-04` | `2027-01-12` | `9` | Không |
| **`1.3.6`** | [`#6`](https://github.com/nguyengiatang/project-qldacnttt/issues/6) | `M3` *(GĐ 3)* | `@dongphucdinh`, `@Hle272`, **`@thien2451160828`** | `2027-01-07` | `2027-01-13` | `7` | Không |
| **`1.4.1`** | [`#7`](https://github.com/nguyengiatang/project-qldacnttt/issues/7) | `M4` *(GĐ 4)* | `@Hle272`, **`@nthuha06`**, `@thien2451160828` | `2027-01-07` | `2027-01-16` | `10` | **Có** |
| **`1.4.2`** | [`#8`](https://github.com/nguyengiatang/project-qldacnttt/issues/8) | `M4` *(GĐ 4)* | `@Hle272`, **`@nguyengiatang`**, `@nthuha06`, `@thien2451160828` | `2027-01-15` | `2027-01-21` | `7` | **Có** |
| **`1.4.3`** | [`#9`](https://github.com/nguyengiatang/project-qldacnttt/issues/9) | `M4` *(GĐ 4)* | `@dongphucdinh`, **`@nguyengiatang`**, `@nthuha06`, `@thien2451160828` | `2027-01-16` | `2027-01-22` | `7` | **Có** |

> **Tổng hợp chốt Baseline & Mốc Due Date của 4 Milestones (đã đồng bộ hoàn tất ở Bước 8):**
> - **Tổng số gói:** `16/16` gói WBS Cấp 3 khớp **1-1** với `#1`–`#16` và `Assignees` trên GitHub Project `#5` (`11` gói **Đường găng** `TF = 0`, `5` gói ngoài găng).
> - **Due Date Milestone theo gói kết thúc muộn nhất (`EF`) trong Bảng `7.2` (đã cập nhật trên GitHub):**
>   - `M1` (`GĐ 1: Khởi tạo & xác lập phạm vi`): **`2026-12-12`** *(gói `1.1.3` — đã cập nhật từ `2026-12-10` → `2026-12-12`)*
>   - `M2` (`GĐ 2: Thiết kế kiến trúc, CSDL & giao diện`): **`2026-12-23`** *(gói `1.2.4` — đã cập nhật từ `2026-12-20` → `2026-12-23`)*
>   - `M3` (`GĐ 3: Xây dựng Core AI, phần cứng & MVP`): **`2027-01-13`** *(gói `1.3.6` — đã cập nhật từ `2027-01-10` → `2027-01-13`)*
>   - `M4` (`GĐ 4: Kiểm thử, triển khai & bàn giao`): **`2027-01-22`** *(gói `1.4.3`, `D_CP = 54` ngày, dư `2` ngày trước hạn chót `T_mục tiêu = 2027-01-24` — đã cập nhật từ `2027-01-24` → `2027-01-22`)*
> - **Trạng thái đồng bộ Bước 8:** Đã đồng bộ **100%** `Start Date` và `Target Date` cho `16/16` Issues trên GitHub Project `#5`, cập nhật `Due Date` cho `4/4` Milestones, tạo nhãn `critical-path` (`#B60205`) và gắn chính xác cho **11/11 Issue Đường găng** (`#15`, `#12`, `#13`, `#14`, `#1`, `#2`, `#3`, `#4`, `#7`, `#8`, `#9`).

---

### 7.3. Ảnh chụp Roadmap Baseline trên GitHub Projects (`View 3 - Roadmap`)

- **Đường dẫn trực tiếp (Public):** https://github.com/users/nguyengiatang/projects/5/views/4
- **Tệp ảnh minh chứng:** [`images/roadmap_baseline.png`](./images/roadmap_baseline.png) *(chụp trực tiếp chế độ `View 3 - Roadmap`, mức thu phóng `Quarter`, hiển thị đủ `16/16` thanh tiến độ và `4/4` mốc Milestone sau khi hoàn tất Bước 8 — dung lượng `209.8 KB` < `2 MB`)*

![Roadmap Baseline tren GitHub Projects](./images/roadmap_baseline.png)

### 7.4. Kiểm tra xác nhận hoàn thành Bước 7
- [x] Biểu đồ Gantt Baseline (`7.1`) hiển thị đầy đủ **16/16 gói WBS Cấp 3**, phân theo 4 Milestones `M1`–`M4`, đánh dấu rõ **11 gói Đường găng (`crit`)**, **2 tuần thi** (`Tuần 3`, `Tuần 8`) và hạn chót `T_mục tiêu = 2027-01-24`.
- [x] Bảng Schedule Baseline (`7.2`) đúng **8 cột chuẩn** theo PDF Bài thực hành 04 (`Mã WBS | Issue # | Milestone | Phụ trách (R) | Start Date | Target Date | D (ngày) | Đường găng?`), khớp **100%** bảng CPM (`File 02`), Gantt (`7.1`) và `Issue #` / `Milestone` / `Assignees` trên GitHub Project `#5`.
- [x] Đã lưu ảnh minh chứng [`images/roadmap_baseline.png`](./images/roadmap_baseline.png) (`209.8 KB` < `2 MB`) sau khi đồng bộ xong Bước 8 và nhúng trực tiếp vào tài liệu.

---

## BƯỚC 8 — Đồng Bộ Schedule Baseline Lên GitHub Projects Roadmap

### 8.1. Checklist thao tác đồng bộ trên GitHub

- [x] Cập nhật trường `Start Date` và `Target Date` cho **100% (`16/16`) Issues WBS Cấp 3** trên [GitHub Project `#5`](https://github.com/users/nguyengiatang/projects/5/views/2) khớp tuyệt đối với Bảng Schedule Baseline (`7.2`).
- [x] Cập nhật `Due Date` của từng Milestone (`M1`–`M4`) khớp với ngày kết thúc (`EF`) của gói công việc cuối cùng thuộc Milestone đó (`M1: 2026-12-12`, `M2: 2026-12-23`, `M3: 2027-01-13`, `M4: 2027-01-22`).
- [x] Tạo nhãn (Label) `critical-path` với mã màu đỏ `#B60205` tại [Labels](https://github.com/nguyengiatang/project-qldacnttt/labels) và gắn cho **100% (`11/11`) GitHub Issues thuộc Đường găng (`TF = 0`)**; đảm bảo `5/5` Issues ngoài găng không gắn nhãn này.
- [x] Mở chế độ xem [Roadmap View (`View 3 - Roadmap`)](https://github.com/users/nguyengiatang/projects/5/views/4) trên GitHub Projects ở mức thu phóng `Quarter`, kiểm tra `16/16` thanh tiến độ và `4/4` mốc Milestone hiển thị đầy đủ, chụp ảnh màn hình rõ nét.
- [x] Lưu ảnh vào [`04-lich-bieu-va-duong-gang/images/roadmap_baseline.png`](./images/roadmap_baseline.png) và nhúng vào tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục `7.3`).

### 8.2. Nhật ký đối chiếu cập nhật GitHub Issues

| Issue # | Mã WBS | Start Date mới | Target Date mới | Gắn `critical-path`? | Link Issue / Ghi chú đối chiếu |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **`#15`** | `1.1.1` | `2026-11-30` | `2026-12-05` | ☑ Có ☐ Không | [#15](https://github.com/nguyengiatang/project-qldacnttt/issues/15) — Gói găng (`TF = 0`, Closed), đồng bộ lịch Baseline `M1` |
| **`#16`** | `1.1.2` | `2026-12-02` | `2026-12-08` | ☐ Có ☑ Không | [#16](https://github.com/nguyengiatang/project-qldacnttt/issues/16) — Ngoài găng (`TF = 8`, Closed), giữ nguyên lịch khớp Baseline `M1` |
| **`#12`** | `1.1.3` | `2026-12-06` | `2026-12-12` | ☑ Có ☐ Không | [#12](https://github.com/nguyengiatang/project-qldacnttt/issues/12) — Gói găng (`TF = 0`), chốt mốc Due Date `M1 = 2026-12-12` |
| **`#13`** | `1.2.1` | `2026-12-09` | `2026-12-16` | ☑ Có ☐ Không | [#13](https://github.com/nguyengiatang/project-qldacnttt/issues/13) — Gói găng (`TF = 0`), đồng bộ lịch Baseline `M2` (trùng tuần thi T3) |
| **`#14`** | `1.2.2` | `2026-12-13` | `2026-12-20` | ☑ Có ☐ Không | [#14](https://github.com/nguyengiatang/project-qldacnttt/issues/14) — Gói găng (`TF = 0`), đồng bộ lịch Baseline `M2` (trùng tuần thi T3) |
| **`#10`** | `1.2.3` | `2026-12-12` | `2026-12-20` | ☐ Có ☑ Không | [#10](https://github.com/nguyengiatang/project-qldacnttt/issues/10) — Ngoài găng (`TF = 5`), đồng bộ lịch Baseline `M2` |
| **`#11`** | `1.2.4` | `2026-12-15` | `2026-12-23` | ☐ Có ☑ Không | [#11](https://github.com/nguyengiatang/project-qldacnttt/issues/11) — Ngoài găng (`TF = 8`), chốt mốc Due Date `M2 = 2026-12-23` |
| **`#1`** | `1.3.1` | `2026-12-21` | `2026-12-31` | ☑ Có ☐ Không | [#1](https://github.com/nguyengiatang/project-qldacnttt/issues/1) — Gói găng `CP1` (`TF = 0`), đồng bộ lịch Baseline `M3` |
| **`#2`** | `1.3.2` | `2026-12-21` | `2027-01-03` | ☑ Có ☐ Không | [#2](https://github.com/nguyengiatang/project-qldacnttt/issues/2) — Gói găng `CP2` (`TF = 0`, $\sigma$ lớn nhất), đồng bộ lịch Baseline `M3` |
| **`#3`** | `1.3.3` | `2026-12-26` | `2027-01-06` | ☑ Có ☐ Không | [#3](https://github.com/nguyengiatang/project-qldacnttt/issues/3) — Gói găng `CP1` (`TF = 0`), đồng bộ lịch Baseline `M3` |
| **`#4`** | `1.3.4` | `2027-01-01` | `2027-01-12` | ☑ Có ☐ Không | [#4](https://github.com/nguyengiatang/project-qldacnttt/issues/4) — Gói găng `CP2` (`TF = 0`), đồng bộ lịch Baseline `M3` |
| **`#5`** | `1.3.5` | `2027-01-04` | `2027-01-12` | ☐ Có ☑ Không | [#5](https://github.com/nguyengiatang/project-qldacnttt/issues/5) — Ngoài găng (`TF = 2`), đồng bộ lịch Baseline `M3` |
| **`#6`** | `1.3.6` | `2027-01-07` | `2027-01-13` | ☐ Có ☑ Không | [#6](https://github.com/nguyengiatang/project-qldacnttt/issues/6) — Ngoài găng (`TF = 1`), chốt mốc Due Date `M3 = 2027-01-13` |
| **`#7`** | `1.4.1` | `2027-01-07` | `2027-01-16` | ☑ Có ☐ Không | [#7](https://github.com/nguyengiatang/project-qldacnttt/issues/7) — Gói găng (`TF = 0`), đồng bộ lịch Baseline `M4` |
| **`#8`** | `1.4.2` | `2027-01-15` | `2027-01-21` | ☑ Có ☐ Không | [#8](https://github.com/nguyengiatang/project-qldacnttt/issues/8) — Gói găng (`TF = 0`), đồng bộ lịch Baseline `M4` (trùng tuần thi T8) |
| **`#9`** | `1.4.3` | `2027-01-16` | `2027-01-22` | ☑ Có ☐ Không | [#9](https://github.com/nguyengiatang/project-qldacnttt/issues/9) — Gói găng (`TF = 0`), chốt mốc Due Date `M4 = 2027-01-22` (`D_CP = 54d`) |

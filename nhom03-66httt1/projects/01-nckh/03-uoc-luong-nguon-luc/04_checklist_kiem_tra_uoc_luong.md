# 4. Checklist Kiểm Tra Ước Lượng Nguồn Lực (C01–C15)

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Nhiệm vụ:** Nhiệm vụ 03 – Ước lượng nguồn lực (`03-uoc-luong-nguon-luc`)
- **Người thực hiện kiểm tra (Self-Audit):** Lê Thành Hiển (`2451160774`)
- **Ngày đối chiếu:** `2026-12-10`
- **Tài liệu đối chiếu trực tiếp:**
  - [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) *(RBS 4 nhóm, Skill Matrix, Available Hours `480.0 h`, Hạ tầng & Phân công)*
  - [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) *(Bảng PERT 16 gói WBS `326.00 h`, Dự phòng `48.90 h`, Tài nguyên phi nhân sự & Dự toán `41.733.500 VNĐ`)*
  - [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) *(Utilization %, Skill Gap, SPOF, Khả thi hạ tầng, Cân bằng tải & Bảng đồng bộ GitHub Projects)*
  - [05_du_toan_chi_phi_va_ha_tang.md](./05_du_toan_chi_phi_va_ha_tang.md) *(Kiến trúc triển khai, Máy chủ/Hosting/SSL/Phần cứng, Công cụ miễn phí, Dự toán chi tiết `1.207.500 VNĐ` trực tiếp / `41.733.500 VNĐ` quy đổi, Cash-Flow & 3 kịch bản tối ưu)*
  - [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md), [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md), [02_chi_phi_evm_va_rui_ro.md](../05-do-an-cuoi-ky/02_chi_phi_evm_va_rui_ro.md), [danhsachnhom.md](../../../danhsachnhom.md)

---

## 1. Bảng Tự Kiểm Tra 15 Tiêu Chí Checklist (C01–C15) Kèm Minh Chứng Đối Chiếu

> **Kết quả kiểm tra tổng hợp (`2026-12-10`):** **15/15 Đạt (`[x]`)** — Toàn bộ bộ hồ sơ Nhiệm vụ 03 (`01`, `02`, `03`, `04`, `05`) và bảng đồng bộ GitHub Projects (`02_bang_anh_xa_wbs_issues.md` / `projects/5/views/2`) đã hoàn thiện và khớp số liệu với nhau.

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng đối chiếu | Nhận xét & Lưu ý kiểm soát |
| :---: | :--- | :---: | :--- | :--- |
| **C01** | 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào). | ☑ Đạt | - File `02` (Mục `2.1`–`2.2`) đã ước lượng đủ **16/16 gói WBS Cấp 3** (`1.1.1`–`1.4.3`) khớp 1-1 với **16 GitHub Issues** (`#1`–`#16`) trong `03_wbs_phan_ra_cong_viec.md` và `02_bang_anh_xa_wbs_issues.md`.<br>- File `03` (Mục `1.2`, `4.2`) sử dụng lại đầy đủ cả 16 gói với tổng cộng đúng `326.00 h`. | **Nhận xét:** Bao phủ 100% WBS Cấp 3 và Issues, không bỏ sót gói nào. |
| **C02** | Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ. | ☑ Đạt | - File `02` (Mục `1.1`, `2.1`): đã đưa vào `1.3.2` (`36.00 h`, gồm thu thập bộ mẫu 10–15 SV), `1.4.1` (`27.00 h`, kiểm thử & bug fixing), `1.4.2` (`21.00 h`, tích hợp E2E & triển khai), `1.4.3` (`24.00 h`, báo cáo tổng kết, Slide, Video Demo, PR).<br>- File `03` (Mục `4.2`, `4.4`): tách riêng `7.0 h` cho QA thu thập/gán nhãn mẫu 10–15 SV ở `1.3.2`; thời gian họp định kỳ 2 lần/tuần và chuyển ngữ cảnh đã khấu trừ qua `Focus Factor = 0.75` (File `01` Mục `3.1`). | **Nhận xét:** Đủ các hạng mục công việc ẩn theo quy chuẩn. |
| **C03** | Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng. | ☑ Đạt | - Đối chiếu `02_tuyen_bo_pham_vi.md` (Mục `1.2`) với File `02` (Mục `1.1`, `2.1`, `3`, `4.1`), File `03` (Mục `3`) và File `05` (Mục `1.3`): loại trừ hoàn toàn GPU chuyên dụng, CCTV hành lang, tự thiết kế bo mạch và tích hợp API tín chỉ (chỉ dùng module thương mại AS608/R307 `250.000 đ`). | **Nhận xét:** Tuân thủ tuyệt đối ranh giới Out-of-Scope trên cả ước lượng giờ công lẫn hạ tầng, ngân sách. |
| **C04** | Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng. | ☑ Đạt | - File `01` (Mục `1`, `4`): tách rõ RBS 4 nhóm.<br>- File `02` (Mục `2`–`4`) & File `05` (Mục `2`–`6`): tách riêng nhân sự (`giờ công / person-hours`: `326.00 h` + `48.90 h`), hạ tầng & phần cứng (`máy/chiếc/bộ/tháng`), phần mềm (`0 VNĐ` mã nguồn mở), dữ liệu (`100–150 MB`) và ngân sách (`VNĐ`: `1.050.000 đ` + `157.500 đ` trực tiếp; `41.733.500 đ` quy đổi toàn dự án). | **Nhận xét:** Đủ 4 nhóm RBS, đơn vị đo thống nhất và số liệu khớp tuyệt đối giữa File `01`, `02`, `03` và `05`. |

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng đối chiếu | Nhận xét & Lưu ý kiểm soát |
| :---: | :--- | :---: | :--- | :--- |
| **C05** | Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`. | ☑ Đạt | - Kiểm tra toán học toàn bộ 16 dòng ở File `02` (Mục `2.1`–`2.2`): tất cả đều thỏa $O \le M \le P$; tổng $\sum O = 224$, $\sum M = 315$, $\sum P = 472$, $\sum E = (224 + 4\times 315 + 472)/6 = \mathbf{326.00\text{ h}}$; $\sigma_{\text{tổng}} = \sqrt{\sum \sigma_i^2} = \mathbf{11.25\text{ h}}$ (khớp từng dòng và khớp File `05` Mục `5.1`). | **Nhận xét:** Công thức và kết quả tính PERT chính xác 100%, tổng hợp Bottom-Up chuẩn từ Cấp 3 lên 4 nhánh Cấp 2 (`43.00`, `57.00`, `154.00`, `72.00 h`). |
| **C06** | Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ. | ☑ Đạt | - File `02` (Mục `1.2`, `2.1`) đặt ngưỡng cảnh báo $\sigma \ge 2.00\text{ h}$ ($P - O \ge 12\text{ h}$) và gắn nhãn **Cảnh báo** cho **10/16 gói**, cao nhất là `1.3.2` ($\sigma = 5.33\text{ h}$, $P-O=32\text{ h}$), `1.3.1` & `1.3.4` & `1.4.1` ($\sigma = 3.67\text{ h}$), `1.3.3` & `1.3.5` & `1.4.2` ($\sigma = 3.00\text{ h}$). | **Nhận xét:** Gắn cảnh báo nhất quán và khớp với các rủi ro trọng yếu (`R-01`, `R-02`, `R-06`, `R-08`) trong Sổ đăng ký rủi ro (`05-do-an-cuoi-ky/02_chi_phi_evm_va_rui_ro.md`) và File `05` (Mục `7.3`). |
| **C07** | Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ). | ☑ Đạt | - File `02` (Mục `2.1`) có riêng cột **Cơ sở ước lượng (Basis of Estimates)** cho cả 16 gói.<br>- File `05` (Mục `4.1`–`4.2`) có riêng cột **Cơ sở tính toán (Basis of Estimates)** giải trình đơn giá VPS (`150.000 đ/tháng`), AS608/R307 + USB-TTL (`250.000 đ`), Webcam USB (`350.000 đ`), in ấn & phụ kiện (`150.000 đ`). | **Nhận xét:** Cả ước lượng giờ công lẫn chi phí đều có căn cứ tham chiếu thực tế, không điền số cảm tính. |
| **C08** | Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện. | ☑ Đạt | - File `01` (Mục `3.1`–`3.2`) và File `03` (Mục `1.1`): áp dụng `Focus Factor = 0.75`.<br>- File `02` (Mục `2.2`, `4.1`–`4.2`) và File `05` (Mục `5.2`, `6.1`–`6.2`, `7.3`): tách thành dòng riêng **Quỹ dự phòng rủi ro 15%** cả về giờ công (`48.90 h`, tổng `374.90 h`) lẫn ngân sách (`157.500 đ` trực tiếp; `5.286.000 đ` nhân công quy đổi). | **Nhận xét:** Không giấu đệm trong đơn giá/giờ công; có cơ chế phê duyệt giải ngân quỹ dự phòng rõ ràng tại File `05` (Mục `7.3`). |

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng đối chiếu | Nhận xét & Lưu ý kiểm soát |
| :---: | :--- | :---: | :--- | :--- |
| **C09** | Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân. | ☑ Đạt | - File `01` (Mục `3.1`–`3.2`): trừ cố định `20 h/tuần` lịch học chính khóa (~18–22 h), ôn thi và việc riêng từ quỹ thô `34–38 h/tuần` $\rightarrow$ còn ròng `14–18 h/tuần` $\times 8$ tuần $\times 0.75$ = **`96.0 h`** (Tăng), **`84.0 h`** (Đông), **`108.0 h`** (Hiển), **`108.0 h`** (Thiện), **`84.0 h`** (Hà); tổng nhóm = **`480.0 h`**. | **Nhận xét:** Tính toán minh bạch, khớp lịch 8 tuần (`2026-11-30` – `2027-01-24`). |
| **C10** | Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`). | ☑ Đạt | - File `03` (Mục `1.3`, `4.2`–`4.3`):<br>  + *Trước điều chỉnh:* Hiển quá tải **`114.4%`** (đỉnh GĐ 3 `195.1%`), 5 điểm quá tải cục bộ, chênh lệch `Max–Min = 83.1%`.<br>  + *Sau điều chỉnh (Leveling + Smoothing):* Tăng **`64.6%`**, Đông **`65.5%`**, Hiển **`75.5%`**, Thiện **`68.1%`**, Hà **`64.3%`**; không có giai đoạn nào `> 85%` (đỉnh `84.0%`), chênh lệch `Max–Min = 11.2%` (`<= 20%`).<br>- File `05` (Mục `5.2`) cũng đã đối chiếu lại chi phí quy đổi sau cân bằng (`35.120.000 đ` vs Baseline `35.240.000 đ`). | **Nhận xét:** Giải quyết triệt để quá tải và thống nhất phân công `Hiển` (Backend/DB/AI) – `Thiện` (Frontend/Vân tay). |
| **C11** | Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể. | ☑ Đạt | - File `01` (Mục `2.1`–`2.3`): lập Skill Matrix 8 nhóm kỹ năng (thang 1–5) cho 5 thành viên.<br>- File `03` (Mục `2.1`–`2.3`, `4.4`): xác định **4 Skill Gap (`GAP-01`–`GAP-04`)** và **4 SPOF (`SPOF-01`–`SPOF-04`)** kèm người Backup, `4 h Spike`, `2 h` hướng dẫn QA và `Pair Work`. | **Nhận xét:** Phân tích sát thực tế và gắn trực tiếp với phương án phân công lại (`Reallocation Trigger`). |
| **C12** | Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức. | ☑ Đạt | - File `03` (Mục `3`) và File `05` (Mục `1`–`4`, `6`–`7`): đánh giá đủ dữ liệu 10–15 SV (~100–150 MB), 5 Laptop Core i5/Ryzen 5 (inference CPU `< 1s/lượt`), 100% phần mềm miễn phí (`0 VNĐ`), kèm **3 kịch bản chi phí thực chi**: Tiêu chuẩn (`1.207.500 đ`), Tối ưu khuyến nghị (`460.000 đ` dùng Webcam Laptop + Docker Localhost/LAN/Ngrok), Tối thiểu (`172.500 đ` nếu mượn Lab). | **Nhận xét:** Đánh giá rất chi tiết, có phương án miễn phí thay thế cho cả GPU (`Colab/Kaggle`), VPS (`Local/LAN/Ngrok`) và Webcam (`Webcam Laptop`). |

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

| Mã | Tiêu chí kiểm tra | Trạng thái | Minh chứng đối chiếu | Nhận xét & Lưu ý kiểm soát |
| :---: | :--- | :---: | :--- | :--- |
| **C13** | Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải. | ☑ Đạt | - Commit `807c7d3` ngày `2026-12-10` đã cập nhật đồng bộ bảng ánh xạ GitHub Projects (nay hợp nhất tại [02_bang_anh_xa_wbs_issues.md](../02-github-projects/02_bang_anh_xa_wbs_issues.md)) và `View 2` (`projects/5/views/2`) cho toàn bộ **16/16 Issues (`#1`–`#16`)**: khớp 100% `Assignees` (gắn `@nguyengiatang`, `@dongphucdinh`, `@Hle272`, `@thien2451160828`, `@nthuha06`), `Estimate` (tổng `326.0 h`), `Start Date` và `Target Date` (`2026-11-30` – `2027-01-24`) theo File `03` Mục `4.5`. | **Nhận xét:** Đã đồng bộ hoàn chỉnh giữa hồ sơ Task 03 và GitHub Projects Task 02. |
| **C14** | 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân. | ☑ Đạt | - Kiểm tra `git log` thực tế: đủ **5/5 thành viên** đã có commit `[task03]`:<br>  1. `nguyengiatang <fcten667@gmail.com>` (`0c80e90`, `7b937a1`, `807c7d3`: khởi tạo thư mục, File `05`, đồng bộ `H2`)<br>  2. `Lê Thành Hiển <2451160774@e.tlu.edu.vn>` (`801c2d7`, `929fb6a` & commit cập nhật File `04`)<br>  3. `Thien <tranducthien1607@gmail.com>` (`50baadf`, `f896684`: File `01`)<br>  4. `Dongkiemem <dinhphucdong2006@gmail.com>` (`1b92c80`: File `02`)<br>  5. `nthuha06 <ngoha2036@gmail.com>` (`fef5bf8`: File `03`) | **Nhận xét:** Tỷ lệ tham gia đạt **100% (5/5 thành viên)**, đúng chuẩn cú pháp `[task03]`. |
| **C15** | Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...). | ☑ Đạt | - Kiểm tra `git branch --show-current`: đang làm việc trên nhánh `nhom03-66httt1`, nhánh `main` sạch.<br>- Toàn bộ tệp nằm trong `nhom03-66httt1/`, không chỉnh sửa `README.md`, `.gitignore`, `_template_nhom/`, không có tệp rác. | **Nhận xét:** Kỷ luật Git chuẩn xác.<br>**Duy trì:** Luôn kiểm tra `git status` trước khi `git add nhom03-66httt1/` và `git pull --rebase origin nhom03-66httt1` trước khi push. |

---

## 2. Tổng Hợp Kết Quả Kiểm Tra Theo Các Trục Yêu Cầu Trọng Tâm

### 2.1. Tính đầy đủ của WBS (`C01`, `C02`, `C03`)
- **Đầy đủ 100%:** Toàn bộ **16 gói WBS Cấp 3** (`1.1.1`–`1.4.3`) trong `03_wbs_phan_ra_cong_viec.md` đều có mặt trong bảng PERT (File `02`), bảng phân bổ cân bằng tải (File `03`) và bảng ánh xạ GitHub Projects (`02_bang_anh_xa_wbs_issues.md`).
- **Phạm vi sạch:** Không có hạng mục Out-of-Scope (đồng bộ tín chỉ, CCTV đám đông, tự chế bo mạch, thuê GPU) lọt vào ước lượng giờ công hay dự toán hạ tầng (File `05` Mục `1.3`); phần tùy chọn (`1.3.5` *Should-have*, `1.3.6` *Could-have*) được tách nhãn rõ ràng (`31.00 h` / `326.00 h`).
- **Công việc ẩn:** Đã bao gồm thu thập mẫu 10–15 SV (`7.0 h`), kiểm thử/sửa lỗi (`27.0 h`), tích hợp E2E/triển khai (`21.0 h`), báo cáo/Slide/Video/PR (`24.0 h`) và hao phí họp hành/chuyển ngữ cảnh trong `Focus Factor = 0.75`.

### 2.2. Phương pháp PERT & Tính hợp lý của `O, M, P` (`C05`, `C06`, `C07`, `C08`)
- **Độ chính xác toán học:** Kiểm tra lại toàn bộ 16 dòng `O, M, P` trong File `02` cho thấy $O \le M \le P$ ở 100% gói, tổng $O = 224\text{ h}$, $M = 315\text{ h}$, $P = 472\text{ h}$, kỳ vọng $E = \mathbf{326.00\text{ h}}$ và $\sigma_{\text{tổng}} = \mathbf{11.25\text{ h}}$ chính xác tuyệt đối.
- **Tính hợp lý của biên độ $P - O$:** Các gói tài liệu/khởi tạo có biên độ hẹp ($\sigma = 1.33\text{ h}$), trong khi các gói có rủi ro phần cứng/AI (`1.3.2` $\sigma = 5.33\text{ h}$, `1.3.1` & `1.3.4` & `1.4.1` $\sigma = 3.67\text{ h}$, `1.3.5` & `1.4.2` $\sigma = 3.00\text{ h}$) có biên độ rộng và được gắn cờ cảnh báo hợp lý, kèm cột **Basis of Estimates** rõ ràng và quỹ dự phòng tách riêng **15%** (`+48.90 h`).

### 2.3. Phân bổ nguồn lực & Tính nhất quán giữa thời gian với năng lực nhân sự (`C04`, `C09`, `C10`, `C11`)
- **Năng lực cung ứng thực tế (`Capacity`):** Tổng quỹ giờ khả dụng là **`480.0 h`** (`96.0 h` PM, `84.0 h` BA, `108.0 h` Dev 1, `108.0 h` Dev 2, `84.0 h` QA) sau khi trừ `20 h/tuần` lịch học/thi và nhân `Focus Factor = 0.75`.
- **Hiệu quả cân bằng tải:**
  - *Trước cân bằng (File `02`):* Dev 1 quá tải **`114.4%`** (đỉnh GĐ 3 `195.1%`), Dev 2 quá tải cục bộ GĐ 3 (`175.3%`), QA quá tải cục bộ GĐ 4 (`123.8%`), chênh lệch `Max–Min = 83.1%`.
  - *Sau cân bằng (File `03`):* Tải của cả 5 thành viên nằm gọn trong vùng tối ưu **`64.3% – 75.5%`** (không có giai đoạn-người nào vượt `85%`, đỉnh cao nhất `84.0%`), chênh lệch `Max–Min` giảm xuống **`11.2%`** (`<= 20%`).
- **Tính nhất quán Skill Matrix – Phân công:** Các gói có độ khó 4 (`Backend/DB`, `AI/Liveness`, `Cảm biến vân tay`, `Kiểm thử`) đều giao cho đúng người có điểm kỹ năng 3–4 tương ứng (`Hiển`, `Thiện`, `Hà`), kèm 4 cặp Backup cho `SPOF-01`–`SPOF-04` và giờ tự học (`4 h Spike`, `2 h` hướng dẫn QA).

### 2.4. Rủi ro liên quan đến nguồn lực, hạ tầng và chi phí (`C06`, `C11`, `C12`)
- **Đối chiếu đồng bộ File `02` & File `05`:** Toàn bộ dự toán khớp 100% ở mức **`1.050.000 VNĐ`** chi phí trực tiếp Base + **`157.500 VNĐ`** dự phòng 15% = **`1.207.500 VNĐ`** (cùng **`35.240.000 VNĐ`** nhân công quy đổi Base + **`5.286.000 VNĐ`** dự phòng = **`40.526.000 VNĐ`**, tổng quy đổi toàn dự án **`41.733.500 VNĐ`**).
- **Kế hoạch dòng tiền & Ứng phó rủi ro:** File `05` đã phân bổ dòng tiền thực chi theo 4 giai đoạn (`300.000 đ` – `0 đ` – `500.000 đ` – `250.000 đ` + `157.500 đ` dự phòng), cung cấp 3 kịch bản tối ưu chi phí (tối ưu còn **`460.000 VNĐ`** hoặc **`172.500 VNĐ`**) và cơ chế phê duyệt giải ngân quỹ dự phòng gắn với `R-01`, `R-02`, `R-06`, `R-08`, `R-12`.

---

## 3. Ghi Chú Hoàn Thiện Hình Thức (Đã Khắc Phục 3/3)

*(Toàn bộ **15/15 tiêu chí nội dung và số liệu** đã **Đạt**, và cả 3 ghi chú hình thức dưới đây đã được xử lý hoàn tất:)*
1. `[x]` **File `01` (dòng 3):** Đã sửa đúng nhãn vai trò `Trần Đức Thiện (2451160828 – Thành viên 4 / Dev 2)`.
2. `[x]` **File `03` (dòng 3, 9–13):** Đã sửa STT `Thành viên 5 / QA`, xóa dòng liên kết lặp tới `01_co_cau_va_nang_luc_nguon_luc.md` và cập nhật toàn bộ liên kết đối chiếu hợp lệ.
3. `[x]` **File `05`:** Đã dọn dòng kết thúc thừa và cập nhật liên kết Sổ đăng ký rủi ro đồng bộ.

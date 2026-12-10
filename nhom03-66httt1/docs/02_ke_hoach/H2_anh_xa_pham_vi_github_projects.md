# H2 - Ánh Xạ Phạm Vi Dự Án NCKH Vào GitHub Projects

## 1. Thông Tin Dự Án & Nhóm Thực Hiện

- **Nhóm:** `nhom03-66httt1` — Lớp học phần: `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tên đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Repository GitHub:** `https://github.com/nguyengiatang/project-qldacnttt`
- **GitHub Project Board:**
  - `View 1` (Kanban Board): `https://github.com/users/nguyengiatang/projects/5` (`Quản lý nhiệm vụ`)
  - `View 2` (Table – Quản lý PERT & Tiến độ): `https://github.com/users/nguyengiatang/projects/5/views/2`
- **Tài liệu đối chiếu đồng bộ:**
  - `projects/03-nckh/01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`
  - `projects/03-nckh/03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`
  - `projects/03-nckh/03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` (Mục `4.5`)

### Danh sách thành viên & Vai trò (đã đồng bộ File `01`, `03` & GitHub)

| STT | Họ và Tên | Mã Sinh Viên | GitHub Username | Vai Trò | Phụ trách chính (đã thống nhất) |
| :-: | :--- | :-: | :---: | :--- | :--- |
| 1 | Nguyễn Gia Tăng | 2451160826 | `@nguyengiatang` | Nhóm trưởng (PM) | Lập Project Charter, WBS, quản lý tiến độ, điều phối nhóm, quản trị GitHub Project & hỗ trợ API danh mục |
| 2 | Đinh Phúc Đông | 2451160758 | `@dongphucdinh` | Thành viên (BA) | Phân tích yêu cầu, quản lý phạm vi, thiết kế luồng nghiệp vụ & UI/UX, hỗ trợ giao diện tĩnh/tài liệu |
| 3 | Lê Thành Hiển | 2451160774 | `@Hle272` | Thành viên (Dev 1) | Thiết kế kiến trúc, CSDL, xây dựng Backend API, JWT/RBAC & module AI nhận dạng khuôn mặt / Liveness |
| 4 | Trần Đức Thiện | 2451160828 | `@thien2451160828` | Thành viên (Dev 2) | Phát triển giao diện Web & Kiosk, tích hợp phần cứng Webcam/cảm biến vân tay (AS608/R307) & triển khai Demo |
| 5 | Ngọ Thị Thu Hà | 2451160770 | `@nthuha06` | Thành viên (QA) | Ước lượng chi phí, quản lý rủi ro, Test Plan/Test Case, thu mẫu 10–15 SV, kiểm thử E2E & đo FAR/FRR |

---

## 2. Cấu Trúc GitHub Projects Đã Thiết Lập

- **Tên Project:** `Quản lý nhiệm vụ` (`https://github.com/users/nguyengiatang/projects/5`)
- **Các chế độ hiển thị (Views) liên kết trực tiếp với repo `nguyengiatang/project-qldacnttt`:**
  - **`View 1` (Board / Kanban):** Theo dõi luồng xử lý qua 5 cột trạng thái:
    1. `Backlog` — Lưu trữ toàn bộ gói công việc WBS chưa đến kỳ thực hiện
    2. `To Do` — Các gói công việc đã lên kế hoạch thực hiện trong giai đoạn hiện tại
    3. `In Progress` — Các gói công việc đang được thành viên trực tiếp triển khai
    4. `In Review` — Các gói công việc đã hoàn thành bản nháp / Pull Request chờ kiểm tra chéo
    5. `Done` — Các gói công việc đã hoàn thành, kiểm thử đạt yêu cầu và đóng Issue
  - **`View 2` (Table – `projects/5/views/2`):** Hiển thị và quản lý tập trung các trường ước lượng nguồn lực và tiến độ sau cân bằng tải:
    - `Assignees` (Built-in): Danh sách tài khoản GitHub phụ trách sau cân bằng tải
    - `Status` (Single select): 5 trạng thái đồng bộ với `View 1`
    - `Estimate` (Number): Giờ công kỳ vọng PERT `E` (đơn vị: giờ công, tổng 16 gói = **`326.0 h`**)
    - `Start Date` (Date): Ngày bắt đầu triển khai sau Resource Leveling (`YYYY-MM-DD`)
    - `Target Date` (Date): Ngày dự kiến hoàn thành (`YYYY-MM-DD`, khung 8 tuần `2026-11-30` – `2027-01-24`)
- **Nhãn phân loại (Labels trên `nguyengiatang/project-qldacnttt/labels`):**
  - Theo giai đoạn WBS: `phase-1-khoi-tao`, `phase-2-thiet-ke`, `phase-3-xay-dung`, `phase-4-kiem-thu-ban-giao`
  - Theo mức ưu tiên MoSCoW: `must-have`, `optional`
  - Theo mảng chuyên môn: `documentation`, `ai-hardware`, `backend`, `frontend`, `database`, `qa-testing`

---

## 3. Bảng Ánh Xạ 16 Gói Công Việc WBS Lên GitHub Issues (Đã Đồng Bộ PERT & Cân Bằng Tải)

*(Đã cập nhật trực tiếp lên GitHub Project `projects/5` – `View 2` khớp 100% với Bảng Mục `4.5` của [03_danh_gia_va_can_bang_nguon_luc.md](../../projects/03-nckh/03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) vào ngày `2026-12-10`)*

| Issue | Mã WBS | Đầu việc | Assignees (Sau cân bằng tải) | Estimate (`E`) | Start Date | Target Date | Nhãn (Labels) | Cột / Trạng thái |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| `#15` | `1.1.1` | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | Tăng (`@nguyengiatang`), Đông (`@dongphucdinh`) | **14.0 h** | `2026-11-30` | `2026-12-04` | `phase-1-khoi-tao`, `must-have`, `documentation` | **Done** *(Closed)* |
| `#16` | `1.1.2` | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | Hà (`@nthuha06`), Tăng (`@nguyengiatang`), Đông (`@dongphucdinh`) | **16.0 h** | `2026-12-02` | `2026-12-08` | `phase-1-khoi-tao`, `must-have`, `documentation` | **Done** *(Closed)* |
| `#12` | `1.1.3` | Thiết lập môi trường Local Dev và chuẩn bị thiết bị phần cứng | Hiển (`@Hle272`), Thiện (`@thien2451160828`) | **13.0 h** | `2026-12-05` | `2026-12-10` | `phase-1-khoi-tao`, `must-have`, `ai-hardware` | **In Progress** *(Open)* |
| `#13` | `1.2.1` | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | Hiển (`@Hle272`), Thiện (`@thien2451160828`), Tăng (`@nguyengiatang`), Đông (`@dongphucdinh`) | **16.0 h** | `2026-12-06` | `2026-12-14` | `phase-2-thiet-ke`, `must-have`, `backend`, `documentation` | **In Progress** *(Open)* |
| `#14` | `1.2.2` | Thiết kế CSDL quan hệ MySQL/PostgreSQL | Hiển (`@Hle272`), Đông (`@dongphucdinh`), Thiện (`@thien2451160828`) | **12.0 h** | `2026-12-07` | `2026-12-15` | `phase-2-thiet-ke`, `must-have`, `database` | **In Progress** *(Open)* |
| `#10` | `1.2.3` | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | Đông (`@dongphucdinh`), Thiện (`@thien2451160828`), Tăng (`@nguyengiatang`) | **14.0 h** | `2026-12-10` | `2026-12-17` | `phase-2-thiet-ke`, `must-have`, `frontend` | **To Do** *(Open)* |
| `#11` | `1.2.4` | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | Đông (`@dongphucdinh`), Thiện (`@thien2451160828`), Tăng (`@nguyengiatang`), Hà (`@nthuha06`) | **15.0 h** | `2026-12-12` | `2026-12-20` | `phase-2-thiet-ke`, `must-have`, `frontend` | **To Do** *(Open)* |
| `#1` | `1.3.1` | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | Hiển (`@Hle272`), Tăng (`@nguyengiatang`), Đông (`@dongphucdinh`) | **29.0 h** | `2026-12-18` | `2027-01-02` | `phase-3-xay-dung`, `must-have`, `backend`, `database` | **Backlog** *(Open)* |
| `#2` | `1.3.2` | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | Hiển (`@Hle272`), Thiện (`@thien2451160828`), Hà (`@nthuha06`) | **36.0 h** | `2026-12-21` | `2027-01-06` | `phase-3-xay-dung`, `must-have`, `ai-hardware`, `backend` | **Backlog** *(Open)* |
| `#3` | `1.3.3` | Xây dựng giao diện & chức năng Web cho Sinh viên và Giảng viên | Đông (`@dongphucdinh`), Thiện (`@thien2451160828`), Tăng (`@nguyengiatang`) | **27.0 h** | `2026-12-26` | `2027-01-08` | `phase-3-xay-dung`, `must-have`, `frontend` | **Backlog** *(Open)* |
| `#4` | `1.3.4` | Xây dựng giao diện Admin/Giáo vụ và giao diện Kiosk xác thực kép | Thiện (`@thien2451160828`), Đông (`@dongphucdinh`), Hiển (`@Hle272`), Tăng (`@nguyengiatang`) | **31.0 h** | `2026-12-29` | `2027-01-10` | `phase-3-xay-dung`, `must-have`, `frontend` | **Backlog** *(Open)* |
| `#5` | `1.3.5` | *[Should-have]* Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường FAR/FRR | Hiển (`@Hle272`), Hà (`@nthuha06`) | **19.0 h** | `2027-01-08` | `2027-01-17` | `phase-3-xay-dung`, `optional`, `ai-hardware` | **Backlog** *(Open)* |
| `#6` | `1.3.6` | *[Could-have]* Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | Thiện (`@thien2451160828`), Hiển (`@Hle272`), Đông (`@dongphucdinh`) | **12.0 h** | `2027-01-11` | `2027-01-18` | `phase-3-xay-dung`, `optional`, `backend`, `frontend` | **Backlog** *(Open)* |
| `#7` | `1.4.1` | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/sinh trắc và sửa lỗi | Hà (`@nthuha06`), Hiển (`@Hle272`), Thiện (`@thien2451160828`) | **27.0 h** | `2026-12-06` | `2027-01-20` | `phase-4-kiem-thu-ban-giao`, `must-have`, `qa-testing` | **Backlog** *(Open)* |
| `#8` | `1.4.2` | Kiểm thử tích hợp End-to-End và triển khai môi trường chạy thử/VPS/Cloud | Thiện (`@thien2451160828`), Hiển (`@Hle272`), Tăng (`@nguyengiatang`), Hà (`@nthuha06`) | **21.0 h** | `2027-01-16` | `2027-01-22` | `phase-4-kiem-thu-ban-giao`, `must-have`, `backend`, `qa-testing` | **Backlog** *(Open)* |
| `#9` | `1.4.3` | Hoàn thiện hướng dẫn Demo, báo cáo tổng kết, Slide, Video Demo và Pull Request nộp bài | Tăng (`@nguyengiatang`), Đông (`@dongphucdinh`), Hà (`@nthuha06`), Thiện (`@thien2451160828`) | **24.0 h** | `2027-01-09` | `2027-01-24` | `phase-4-kiem-thu-ban-giao`, `must-have`, `documentation` | **Backlog** *(Open)* |
| **Tổng** | **16 gói** | **Baseline nỗ lực toàn dự án (chưa gồm dự phòng 15% = 48.90 h)** | **5 thành viên (Utilization `64.3%–75.5%`)** | **326.0 h** | **`2026-11-30`** | **`2027-01-24`** | **12 nhãn chuẩn hóa** | **Done: 2 \| In Progress: 3 \| To Do: 2 \| Backlog: 9** |

---

## 4. Báo Cáo Kết Quả Thực Hiện (H2) & Đồng Bộ Nhiệm Vụ 03 (`C13`)

1. **Phân tích & liệt kê đầu việc:** Đã đối chiếu trực tiếp `03_wbs_phan_ra_cong_viec.md` để chuẩn hóa **16 gói công việc** (`1.1.1` – `1.4.3`) thuộc 4 nhánh WBS của đề tài *Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay*.
2. **Thiết lập GitHub Project:** Đã cấu hình bảng Kanban 5 cột (`View 1`) và bảng quản lý tiến độ dạng Table (`View 2` tại `https://github.com/users/nguyengiatang/projects/5/views/2`) với đầy đủ 3 trường tùy chỉnh (`Estimate`, `Start Date`, `Target Date`), liên kết với repo `nguyengiatang/project-qldacnttt`.
3. **Phân công, gắn nhãn & cập nhật tiến độ:** Đã chuyển toàn bộ 16 đầu việc thành **16 GitHub Issues (`#1`–`#16`)**, gắn đầy đủ 12 nhãn (Labels) theo giai đoạn, mức ưu tiên MoSCoW và mảng chuyên môn, đồng thời cập nhật trạng thái thực tế (`Done`: 2, `In Progress`: 3, `To Do`: 2, `Backlog`: 9).
4. **Đồng bộ PERT & Cân bằng tải (Đáp ứng tiêu chí `C13`):** Đã cập nhật trực tiếp toàn bộ `Assignees` (xử lý dứt điểm phân công `Dev 1` – `@Hle272` cho Backend/DB/AI và `Dev 2` – `@thien2451160828` cho Frontend/Phần cứng), `Estimate` (tổng `326.0 h`), `Start Date` và `Target Date` (theo kế hoạch Resource Leveling & Early QA khung 8 tuần) cho **16/16 Issues** trên GitHub Project `projects/5` và đối chiếu đồng nhất với báo cáo `H2` này.

# 02 – BẢNG ÁNH XẠ 100% GÓI CÔNG VIỆC WBS SANG GITHUB ISSUES

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **GitHub Project Board (Public):** https://github.com/users/nguyengiatang/projects/5 (`[QLDACNTT] nhom3-66httt1 - Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay` — `View 1 - Table`, `View 2 - Board`, `View 3 - Roadmap`)
- **Tab Issues kho Fork:** https://github.com/nguyengiatang/project-qldacnttt/issues?q=is%3Aissue
- **Tài liệu đối chiếu:**
  - [01_cau_hinh_github_project.md](./01_cau_hinh_github_project.md)
  - [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)

---

## 1. Quy Ước & Phân Công Thành Viên Tự Cập Nhật Ma Trận (Khớp 100% GitHub Project `#5`)

Đối chiếu trực tiếp cột `Assignees` trên `View 1 - Table` của GitHub Project `#5` ([table_view.png](./images/table_view.png)), **`@nguyengiatang`** được phân công tham gia **10/16 Issues** và đã hoàn thành điền trước toàn bộ **10 dòng này** khớp tuyệt đối với bảng trên GitHub. **6 dòng còn lại** (không có `@nguyengiatang` trong `Assignees`) được chia không chồng chéo cho **4 thành viên còn lại** tự đối chiếu và commit `[task02]` từ tài khoản GitHub cá nhân:

### 1.1. Bảng phân công cập nhật theo đúng `Assignees` trên GitHub Project `#5`

| STT | Thành viên | GitHub Username | Vai trò | Tổng Issues được gán trên Project `#5` | Dòng Mã WBS cập nhật trong bảng này | Số dòng | Trạng thái |
| :-: | :--- | :---: | :---: | :--- | :--- | :---: | :---: |
| 1 | **Nguyễn Gia Tăng** | `@nguyengiatang` | PM | `#15`, `#16`, `#13`, `#10`, `#11`, `#1`, `#3`, `#4`, `#8`, `#9` (10) | `1.1.1`, `1.1.2`, `1.2.1`, `1.2.3`, `1.2.4`, `1.3.1`, `1.3.3`, `1.3.4`, `1.4.2`, `1.4.3` | **10** | `[x]` **Đã cập nhật (10/10)** |
| 2 | **Lê Thành Hiển** | `@Hle272` | Dev 1 | `#12`, `#13`, `#14`, `#1`, `#2`, `#4`, `#5`, `#6`, `#7`, `#8` (10) | `1.2.2`, `1.3.2`, `1.3.5` | **3** | `[x]` **Đã cập nhật (3/3)** |
| 3 | **Trần Đức Thiện** | `@thien2451160828` | Dev 2 | `#12`, `#13`, `#14`, `#10`, `#11`, `#2`, `#3`, `#4`, `#6`, `#7`, `#8`, `#9` (12) | `1.1.3` | **1** | `[x]` **Đã cập nhật (1/1)** |
| 4 | **Đinh Phúc Đông** | `@dongphucdinh` | BA | `#15`, `#16`, `#13`, `#14`, `#10`, `#11`, `#1`, `#3`, `#4`, `#6`, `#9` (11) | `1.3.6` | **1** | `[x]` **Đã cập nhật (1/1)** |
| 5 | **Ngọ Thị Thu Hà** | `@nthuha06` | QA | `#16`, `#11`, `#2`, `#5`, `#7`, `#8`, `#9` (7) | `1.4.1` | **1** | `[x]` **Đã cập nhật (1/1)** |

### 1.2. Quy chuẩn định dạng khi điền 6 dòng còn lại
- **Mã & Link Issue (`#id`):** `[#id](https://github.com/nguyengiatang/project-qldacnttt/issues/id)`
- **Milestone / Assignees / Estimate / Start Date / Target Date / Trạng thái:** Điền khớp 100% với `View 1 - Table` trên https://github.com/users/nguyengiatang/projects/5.
- **Phụ thuộc (`Depends on`):** Ghi rõ mã Issue tiền đề (ví dụ `#13` (`1.2.1`)) hoặc `—`.
- **Quy trình Git:** Chạy `git pull --rebase origin nhom03-66httt1` → điền dòng được phân công + đánh dấu `[x]` tại Bảng `1.1` → commit với cú pháp `docs(nhom03-66httt1): [task02]  cap nhat bang anh xa WBS-Issues`.

---

## 2. Bảng Ma Trận Truy Vết 100% Gói Công Việc WBS Cấp 3 Sang GitHub Issues

| Mã WBS | Tên gói công việc | Mã & Link Issue (`#id`) | Milestone | Người thực hiện (`R` – GitHub Username) | Estimate | Start Date | Target Date | Phụ thuộc (`Depends on`) | Trạng thái |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | [`#15`](https://github.com/nguyengiatang/project-qldacnttt/issues/15) | `GĐ 1: Khởi tạo & xác lập phạm vi` | `@dongphucdinh`, **`@nguyengiatang`** | `14.0 h` | `2026-11-30` | `2026-12-04` | `—` | **Done** *(Closed)* |
| **`1.1.2`** | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | [`#16`](https://github.com/nguyengiatang/project-qldacnttt/issues/16) | `GĐ 1: Khởi tạo & xác lập phạm vi` | `@dongphucdinh`, **`@nguyengiatang`**, `@nthuha06` | `16.0 h` | `2026-12-02` | `2026-12-08` | `#15` (`1.1.1`) | **Done** *(Closed)* |
| **`1.1.3`** | Thiết lập môi trường Local Dev và chuẩn bị thiết bị phần cứng | [`#12`](https://github.com/nguyengiatang/project-qldacnttt/issues/12) | `GĐ 1: Khởi tạo & xác lập phạm vi` | `@Hle272`, **`@thien2451160828`** | `13.0 h` | `2026-12-05` | `2026-12-10` | `—` | **In Progress** *(Open)* |
| **`1.2.1`** | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | [`#13`](https://github.com/nguyengiatang/project-qldacnttt/issues/13) | `GĐ 2: Thiết kế kiến trúc, CSDL & giao diện` | `@dongphucdinh`, `@Hle272`, **`@nguyengiatang`**, `@thien2451160828` | `16.0 h` | `2026-12-06` | `2026-12-14` | `#15` (`1.1.1`), `#12` (`1.1.3`) | **In Progress** *(Open)* |
| **`1.2.2`** | Thiết kế CSDL quan hệ MySQL/PostgreSQL | [`#14`](https://github.com/nguyengiatang/project-qldacnttt/issues/14) | `GĐ 2: Thiết kế kiến trúc, CSDL & giao diện` | `@dongphucdinh`, **`@Hle272`**, `@thien2451160828` | `12.0 h` | `2026-12-07` | `2026-12-15` | `#15` (`1.1.1`), `#13` (`1.2.1`) | **In Progress** *(Open)* |
| **`1.2.3`** | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | [`#10`](https://github.com/nguyengiatang/project-qldacnttt/issues/10) | `GĐ 2: Thiết kế kiến trúc, CSDL & giao diện` | `@dongphucdinh`, **`@nguyengiatang`**, `@thien2451160828` | `14.0 h` | `2026-12-10` | `2026-12-17` | `#15` (`1.1.1`), `#13` (`1.2.1`) | **Done** *(Closed)* |
| **`1.2.4`** | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | [`#11`](https://github.com/nguyengiatang/project-qldacnttt/issues/11) | `GĐ 2: Thiết kế kiến trúc, CSDL & giao diện` | `@dongphucdinh`, **`@nguyengiatang`**, `@nthuha06`, `@thien2451160828` | `15.0 h` | `2026-12-12` | `2026-12-20` | `#13` (`1.2.1`), `#10` (`1.2.3`) | **Done** *(Closed)* |
| **`1.3.1`** | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | [`#1`](https://github.com/nguyengiatang/project-qldacnttt/issues/1) | `GĐ 3: Xây dựng Core AI, phần cứng & MVP` | `@dongphucdinh`, `@Hle272`, **`@nguyengiatang`** | `29.0 h` | `2026-12-18` | `2027-01-02` | `#13` (`1.2.1`), `#14` (`1.2.2`) | **Backlog** *(Open)* |
| **`1.3.2`** | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | [`#2`](https://github.com/nguyengiatang/project-qldacnttt/issues/2) | `GĐ 3: Xây dựng Core AI, phần cứng & MVP` | **`@Hle272`**, `@nthuha06`, `@thien2451160828` | `36.0 h` | `2026-12-21` | `2027-01-06` | `#12` (`1.1.3`), `#13` (`1.2.1`), `#14` (`1.2.2`) | **Backlog** *(Open)* |
| **`1.3.3`** | Xây dựng giao diện & chức năng Web cho Sinh viên và Giảng viên | [`#3`](https://github.com/nguyengiatang/project-qldacnttt/issues/3) | `GĐ 3: Xây dựng Core AI, phần cứng & MVP` | `@dongphucdinh`, **`@nguyengiatang`**, `@thien2451160828` | `27.0 h` | `2026-12-26` | `2027-01-08` | `#10` (`1.2.3`), `#1` (`1.3.1`) | **Backlog** *(Open)* |
| **`1.3.4`** | Xây dựng giao diện Admin/Giáo vụ và giao diện Kiosk xác thực kép | [`#4`](https://github.com/nguyengiatang/project-qldacnttt/issues/4) | `GĐ 3: Xây dựng Core AI, phần cứng & MVP` | `@dongphucdinh`, `@Hle272`, **`@nguyengiatang`**, `@thien2451160828` | `31.0 h` | `2026-12-29` | `2027-01-10` | `#11` (`1.2.4`), `#1` (`1.3.1`), `#2` (`1.3.2`) | **Backlog** *(Open)* |
| **`1.3.5`** | *[Should-have]* Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường FAR/FRR | [`#5`](https://github.com/nguyengiatang/project-qldacnttt/issues/5) | `GĐ 3: Xây dựng Core AI, phần cứng & MVP` | **`@Hle272`**, `@nthuha06` | `19.0 h` | `2027-01-08` | `2027-01-17` | `#2` (`1.3.2`), `#4` (`1.3.4`) | **Backlog** *(Open)* |
| **`1.3.6`** | *[Could-have]* Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | [`#6`](https://github.com/nguyengiatang/project-qldacnttt/issues/6) | `GĐ 3: Xây dựng Core AI, phần cứng & MVP` | `@dongphucdinh`, `@Hle272`, **`@thien2451160828`** | `12.0 h` | `2027-01-11` | `2027-01-18` | `#1` (`1.3.1`), `#3` (`1.3.3`) | **Backlog** *(Open)* |
| **`1.4.1`** | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/sinh trắc và sửa lỗi | [`#7`](https://github.com/nguyengiatang/project-qldacnttt/issues/7) | `GĐ 4: Kiểm thử, triển khai & bàn giao` | `@Hle272`, **`@nthuha06`**, `@thien2451160828` | `27.0 h` | `2026-12-06` | `2027-01-20` | `#1` (`1.3.1`), `#2` (`1.3.2`), `#3` (`1.3.3`), `#4` (`1.3.4`) | **Backlog** *(Open)* |
| **`1.4.2`** | Kiểm thử tích hợp End-to-End và triển khai môi trường chạy thử/VPS/Cloud | [`#8`](https://github.com/nguyengiatang/project-qldacnttt/issues/8) | `GĐ 4: Kiểm thử, triển khai & bàn giao` | `@Hle272`, **`@nguyengiatang`**, `@nthuha06`, `@thien2451160828` | `21.0 h` | `2027-01-16` | `2027-01-22` | `#7` (`1.4.1`), `#3` (`1.3.3`), `#4` (`1.3.4`) | **Backlog** *(Open)* |
| **`1.4.3`** | Hoàn thiện hướng dẫn Demo, báo cáo tổng kết, Slide, Video Demo và Pull Request nộp bài | [`#9`](https://github.com/nguyengiatang/project-qldacnttt/issues/9) | `GĐ 4: Kiểm thử, triển khai & bàn giao` | `@dongphucdinh`, **`@nguyengiatang`**, `@nthuha06`, `@thien2451160828` | `24.0 h` | `2027-01-09` | `2027-01-24` | `#7` (`1.4.1`), `#8` (`1.4.2`) | **Backlog** *(Open)* |

---



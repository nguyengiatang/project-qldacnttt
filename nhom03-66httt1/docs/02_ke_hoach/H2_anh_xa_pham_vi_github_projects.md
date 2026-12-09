# H2 - Ánh Xạ Phạm Vi Dự Án NCKH Vào GitHub Projects

## 1. Thông Tin Dự Án & Nhóm Thực Hiện

- **Nhóm:** `nhom03-66httt1` — Lớp học phần: `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tên đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Repository GitHub:** `https://github.com/nguyengiatang/project-qldacnttt`
- **GitHub Project Board:** `https://github.com/users/nguyengiatang/projects/5` (`Quản lý nhiệm vụ`)
- **Tài liệu phạm vi & WBS đối chiếu:** `projects/03-nckh/01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`

### Danh sách thành viên & Vai trò (theo `danhsachnhom.md`)

| STT | Họ và Tên | Mã Sinh Viên | Vai Trò | Phụ trách chính |
| :-: | :--- | :-: | :--- | :--- |
| 1 | Nguyễn Gia Tăng | 2451160826 | Nhóm trưởng (PM) | Lập Project Charter, WBS, quản lý tiến độ, điều phối nhóm, quản trị GitHub Project |
| 2 | Đinh Phúc Đông | 2451160758 | Thành viên (BA) | Phân tích yêu cầu, quản lý phạm vi, thiết kế luồng nghiệp vụ & UI/UX |
| 3 | Lê Thành Hiển | 2451160774 | Thành viên (Dev) | Xây dựng module AI nhận dạng khuôn mặt, giao diện Web & Kiosk, kiểm thử demo |
| 4 | Trần Đức Thiện | 2451160828 | Thành viên (Dev) | Thiết kế kiến trúc, CSDL, xây dựng Backend API & tích hợp phần cứng |
| 5 | Ngọ Thị Thu Hà | 2451160770 | Thành viên (QA) | Lập WBS, ước lượng chi phí, quản lý rủi ro, Test Plan/Test Case & kiểm thử |

---

## 2. Cấu Trúc GitHub Projects Đã Thiết Lập

- **Tên Project:** `Quản lý nhiệm vụ` (`https://github.com/users/nguyengiatang/projects/5`)
- **Chế độ hiển thị (Layout):** Board (Kanban) liên kết trực tiếp với repository `nguyengiatang/project-qldacnttt`
- **5 cột trạng thái (Columns / Status):**
  1. `Backlog` — Lưu trữ toàn bộ gói công việc WBS chưa đến kỳ thực hiện
  2. `To Do` — Các gói công việc đã lên kế hoạch thực hiện trong giai đoạn hiện tại
  3. `In Progress` — Các gói công việc đang được thành viên trực tiếp triển khai
  4. `In Review` — Các gói công việc đã hoàn thành bản nháp / Pull Request chờ kiểm tra chéo
  5. `Done` — Các gói công việc đã hoàn thành, kiểm thử đạt yêu cầu và đóng Issue
- **Nhãn phân loại (Labels trên `nguyengiatang/project-qldacnttt/labels`):**
  - Theo giai đoạn WBS: `phase-1-khoi-tao`, `phase-2-thiet-ke`, `phase-3-xay-dung`, `phase-4-kiem-thu-ban-giao`
  - Theo mức ưu tiên MoSCoW: `must-have`, `optional`
  - Theo mảng chuyên môn: `documentation`, `ai-hardware`, `backend`, `frontend`, `database`, `qa-testing`

---

## 3. Bảng Ánh Xạ 16 Gói Công Việc WBS Lên GitHub Issues & Trạng Thái Tiến Độ

| Issue | Mã WBS | Đầu việc | Người phụ trách | Nhãn (Labels) | Cột / Trạng thái |
| :---: | :---: | :--- | :--- | :--- | :---: |
| `#15` | `1.1.1` | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | Nguyễn Gia Tăng (PM), Đinh Phúc Đông (BA) | `phase-1-khoi-tao`, `must-have`, `documentation` | **Done** *(Closed)* |
| `#16` | `1.1.2` | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | Ngọ Thị Thu Hà (QA), Nguyễn Gia Tăng (PM) | `phase-1-khoi-tao`, `must-have`, `documentation` | **Done** *(Closed)* |
| `#12` | `1.1.3` | Thiết lập môi trường Local Dev và chuẩn bị thiết bị phần cứng | Lê Thành Hiển (Dev), Trần Đức Thiện (Dev) | `phase-1-khoi-tao`, `must-have`, `ai-hardware` | **In Progress** *(Open)* |
| `#13` | `1.2.1` | Thiết kế kiến trúc Client–Server + Edge và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | Trần Đức Thiện (Dev) | `phase-2-thiet-ke`, `must-have`, `backend`, `documentation` | **In Progress** *(Open)* |
| `#14` | `1.2.2` | Thiết kế CSDL quan hệ MySQL/PostgreSQL | Trần Đức Thiện (Dev) | `phase-2-thiet-ke`, `must-have`, `database` | **In Progress** *(Open)* |
| `#10` | `1.2.3` | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | Đinh Phúc Đông (BA), Lê Thành Hiển (Dev) | `phase-2-thiet-ke`, `must-have`, `frontend` | **To Do** *(Open)* |
| `#11` | `1.2.4` | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | Đinh Phúc Đông (BA), Lê Thành Hiển (Dev) | `phase-2-thiet-ke`, `must-have`, `frontend` | **To Do** *(Open)* |
| `#1` | `1.3.1` | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | Trần Đức Thiện (Dev) | `phase-3-xay-dung`, `must-have`, `backend`, `database` | **Backlog** *(Open)* |
| `#2` | `1.3.2` | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | Lê Thành Hiển (Dev) | `phase-3-xay-dung`, `must-have`, `ai-hardware`, `backend` | **Backlog** *(Open)* |
| `#3` | `1.3.3` | Xây dựng giao diện & chức năng Web cho Sinh viên và Giảng viên | Lê Thành Hiển (Dev) | `phase-3-xay-dung`, `must-have`, `frontend` | **Backlog** *(Open)* |
| `#4` | `1.3.4` | Xây dựng giao diện Admin/Giáo vụ và giao diện Kiosk xác thực kép | Lê Thành Hiển (Dev), Trần Đức Thiện (Dev) | `phase-3-xay-dung`, `must-have`, `frontend` | **Backlog** *(Open)* |
| `#5` | `1.3.5` | *[Should-have]* Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường FAR/FRR | Lê Thành Hiển (Dev) | `phase-3-xay-dung`, `optional`, `ai-hardware` | **Backlog** *(Open)* |
| `#6` | `1.3.6` | *[Could-have]* Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | Trần Đức Thiện (Dev) | `phase-3-xay-dung`, `optional`, `backend`, `frontend` | **Backlog** *(Open)* |
| `#7` | `1.4.1` | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/sinh trắc và sửa lỗi | Ngọ Thị Thu Hà (QA) | `phase-4-kiem-thu-ban-giao`, `must-have`, `qa-testing` | **Backlog** *(Open)* |
| `#8` | `1.4.2` | Kiểm thử tích hợp End-to-End và triển khai môi trường chạy thử/VPS/Cloud | Nguyễn Gia Tăng (PM), Trần Đức Thiện (Dev) | `phase-4-kiem-thu-ban-giao`, `must-have`, `backend`, `qa-testing` | **Backlog** *(Open)* |
| `#9` | `1.4.3` | Hoàn thiện hướng dẫn Demo, báo cáo tổng kết, Slide, Video Demo và Pull Request nộp bài | Cả nhóm | `phase-4-kiem-thu-ban-giao`, `must-have`, `documentation` | **Backlog** *(Open)* |

---

## 4. Báo Cáo Kết Quả Thực Hiện (H2)

1. **Phân tích & liệt kê đầu việc:** Đã đối chiếu trực tiếp `03_wbs_phan_ra_cong_viec.md` để chuẩn hóa **16 gói công việc** (`1.1.1` – `1.4.3`) thuộc 4 nhánh WBS của đề tài *Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay*.
2. **Thiết lập GitHub Project:** Đã cấu hình bảng Kanban 5 cột (`Backlog`, `To Do`, `In Progress`, `In Review`, `Done`) tại `https://github.com/users/nguyengiatang/projects/5`, liên kết với repo `nguyengiatang/project-qldacnttt`.
3. **Phân công, gắn nhãn & cập nhật tiến độ:** Đã chuyển toàn bộ 16 đầu việc thành **16 GitHub Issues (`#1`–`#16`)**, gắn đầy đủ 12 nhãn (Labels) theo giai đoạn, mức ưu tiên MoSCoW và mảng chuyên môn, đồng thời cập nhật trạng thái thực tế (`Done`: 2, `In Progress`: 3, `To Do`: 2, `Backlog`: 9).

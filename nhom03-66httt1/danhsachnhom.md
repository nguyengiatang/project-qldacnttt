# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** nhom03-66httt1
- **Tên lớp học phần:** 66HTTT1
- **Tên đề tài / dự án:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án | Nhiệm Vụ Phân Công | Tỷ Lệ Đóng Góp (%) | Email |
| :-: | :--- | :-: | :-: | :--- | :--- | :-: | :--- |
| 1 | Nguyễn Gia Tăng | 2451160826 | 66HTTT1 | Nhóm trưởng (PM) | Lập hồ sơ khởi tạo, WBS, quản lý tiến độ, điều phối nhóm và tổng hợp báo cáo | 100% | 2451160826@e.tlu.edu.vn |
| 2 | Đinh Phúc Đông | 2451160758 | 66HTTT1 | Phân tích nghiệp vụ (BA) | Phân tích yêu cầu, quản lý phạm vi, đặc tả SRS, thiết kế kiến trúc và Wireframe/UI | 100% | 2451160758@e.tlu.edu.vn |
| 3 | Lê Thành Hiển | 2451160774 | 66HTTT1 | Lập trình viên (Dev 1) | Thiết kế CSDL, phát triển Backend API và module AI nhận dạng khuôn mặt | 100% | 2451160774@e.tlu.edu.vn |
| 4 | Trần Đức Thiện | 2451160828 | 66HTTT1 | Lập trình viên (Dev 2) | Phát triển Frontend Web/Kiosk và tích hợp phần cứng cảm biến vân tay | 100% | 2451160828@e.tlu.edu.vn |
| 5 | Ngọ Thị Thu Hà | 2451160770 | 66HTTT1 | Kiểm thử & Rủi ro (QA) | Ước lượng chi phí, quản lý rủi ro, lập Test Plan/Test Case và kiểm thử hệ thống | 100% | 2451160770@e.tlu.edu.vn |

---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án và mã nguồn (nếu có) phải được đặt trong thư mục nhóm theo cấu trúc khuyến nghị:

```text
nhom03-66httt1/
├── danhsachnhom.md              # Tệp tin thông tin nhóm này
├── docs/                        # Hồ sơ quản lý dự án và báo cáo đồ án
│   ├── 01_project_charter/      # Tôn chỉ dự án, tuyên bố phạm vi
│   ├── 02_ke_hoach/             # Kế hoạch tiến độ, ánh xạ GitHub Projects, chi phí và nhân lực
│   ├── 03_giam_sat_rui_ro/      # Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf          # Báo cáo tổng kết đồ án
├── projects/
│   └── 01-nckh/                 # Hồ sơ bài thực hành & đồ án cuối kỳ môn QLDACNTT
│       ├── 01-pham-vi-du-an/            # Task 01: Tổng quan, Phạm vi, WBS, RACI
│       ├── 02-github-projects/          # Task 02: Cấu hình GitHub Project, Ánh xạ WBS–Issues, Cân bằng tải
│       ├── 03-uoc-luong-nguon-luc/      # Task 03: RBS, PERT, Cân bằng nguồn lực, Dự toán chi phí
│       ├── 04-lich-bieu-va-duong-gang/  # Task 04: PDM, CPM, Gantt, Nén tiến độ & Schedule Baseline
│       └── 05-do-an-cuoi-ky/            # Final: Tổng hợp Baseline, EVM, Chất lượng, Hồ sơ thầu & Đóng dự án
└── src/                         # Mã nguồn sản phẩm / tài liệu thiết kế kỹ thuật
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu
- **Công cụ quản lý dự án:** Git / GitHub, GitHub Projects (`https://github.com/users/nguyengiatang/projects/5`), Markdown / Mermaid, Draw.io, Figma (Free), Microsoft Excel / Google Sheets.
- **Hệ điều hành:** Windows 10/11 (máy phát triển & Trạm điểm danh Kiosk), Ubuntu 22.04 LTS (VPS Demo).
- **Nền tảng thực thi:** Python >= 3.10 (FastAPI / Flask, OpenCV, InsightFace / FaceNet / `face_recognition`), Node.js >= 18.x (React / Next.js).
- **Cơ sở dữ liệu:** MySQL 8.0 / PostgreSQL 15 (hỗ trợ chạy cục bộ hoặc qua Docker Compose).
- **Thiết bị phần cứng Kiosk:** Webcam HD (720p/1080p, 30fps) và module cảm biến vân tay quang học (`AS608`/`R307` kèm USB-TTL hoặc đầu đọc USB thương mại).

### 4.2. Các bước xem hồ sơ và khởi chạy dự án
1. **Bước 1 – Xem hồ sơ quản lý dự án:** Chuyển sang nhánh `nhom03-66httt1`, mở các tệp Markdown (`.md`) theo thứ tự `projects/01-nckh/01-pham-vi-du-an/` → `05-do-an-cuoi-ky/` bằng VS Code (hỗ trợ xem trực tiếp biểu đồ Mermaid) hoặc trực tiếp trên GitHub.
2. **Bước 2 – Chuẩn bị môi trường chạy mã nguồn (khi triển khai `src/`):** Cài đặt Python >= 3.10, Node.js >= 18.x, khởi tạo CSDL MySQL/PostgreSQL từ script trong `src/database/` và cấu hình biến môi trường (`.env`).
3. **Bước 3 – Khởi chạy ứng dụng Demo:** Cài đặt các gói phụ thuộc cho `src/backend/` và `src/frontend/`, kết nối Webcam/cảm biến vân tay và khởi chạy lần lượt Backend API, Frontend Web và giao diện Trạm Kiosk.

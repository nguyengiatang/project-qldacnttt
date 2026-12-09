# BÁO CÁO GIÁM SÁT TIẾN ĐỘ & RỦI RO DỰ ÁN

- **Tên đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Nhóm thực hiện:** `nhom03-66httt1` — Lớp học phần: `66HTTT1`
- **Ngày báo cáo:** `2026-12-09`
- **Nguồn theo dõi:** GitHub Project [`Quản lý nhiệm vụ`](https://github.com/users/nguyengiatang/projects/5) & [`Issues #1–#16`](https://github.com/nguyengiatang/project-qldacnttt/issues?q=is%3Aissue)

---

## 1. Tổng Quan Tiến Độ Theo Giai Đoạn WBS

Tính đến ngày `2026-12-09`, toàn bộ **16 gói công việc WBS** đã được ánh xạ thành **16 GitHub Issues** và phân bổ trên bảng Kanban 5 cột:

| Nhánh WBS | Giai đoạn | Tổng số gói | Done | In Progress | To Do | Backlog | Tỷ lệ hoàn thành |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** | Khởi tạo dự án và xác lập phạm vi | 3 | 2 | 1 | 0 | 0 | **66.7%** *(Đúng tiến độ)* |
| **1.2** | Thiết kế kiến trúc, CSDL và giao diện | 4 | 0 | 2 | 2 | 0 | **Đang triển khai** *(0% Done, 50% In Progress)* |
| **1.3** | Xây dựng Core AI, phần cứng và MVP | 6 | 0 | 0 | 0 | 6 | **0%** *(Chờ xong GĐ 1.2)* |
| **1.4** | Kiểm thử, triển khai và bàn giao | 3 | 0 | 0 | 0 | 3 | **0%** *(Chờ xong GĐ 1.3)* |
| **Tổng** | **Toàn dự án** | **16** | **2** | **3** | **2** | **9** | **12.5% hoàn thành / 18.8% đang thực hiện** |

---

## 2. Chi Tiết Tình Hình Thực Hiện Các Đầu Việc Trọng Tâm

### 2.1. Các đầu việc đã hoàn thành (`Done`)
- **`#15` (`1.1.1`)** – Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline (`project_charter.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `pham_vi_va_dau_viec.md`).
- **`#16` (`1.1.2`)** – Lập WBS 3 cấp, từ điển WBS, ma trận RACI, kiểm soát phạm vi và sổ đăng ký rủi ro (`03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `01_so_dang_ky_rui_ro.md`).

### 2.2. Các đầu việc đang thực hiện (`In Progress`) & Chuẩn bị (`To Do`)
- **`#12` (`1.1.3` – In Progress):** Chuẩn bị môi trường Local Dev và kiểm tra kết nối Webcam + cảm biến vân tay.
- **`#13` (`1.2.1` – In Progress):** Thiết kế kiến trúc Client–Server + Edge, đặc tả RESTful API, JWT/RBAC và chuẩn mã hóa vector sinh trắc.
- **`#14` (`1.2.2` – In Progress):** Thiết kế CSDL quan hệ (ERD & script SQL).
- **`#10` (`1.2.3` – To Do) & `#11` (`1.2.4` – To Do):** Thiết kế Wireframe/UI cho các phân hệ Sinh viên, Giảng viên, Admin và Trạm Kiosk.

---

## 3. Báo Cáo Giám Sát Các Rủi Ro Trọng Tâm

| Mã rủi ro | Mức độ hiện tại | Tình trạng thực tế & Biện pháp đang áp dụng |
| :---: | :---: | :--- |
| **R-01** *(Ánh sáng / Góc mặt)* | **Nghiêm trọng (16)** | Đang thiết kế quy trình Enrollment bắt buộc thu nhiều góc độ khuôn mặt và bổ sung chức năng điểm danh bù cho Giảng viên. |
| **R-02** *(Cảm biến vân tay)* | **Nghiêm trọng (16)** | Đang kiểm tra driver USB/COM ở gói `#12` (`1.1.3`); chuẩn bị sẵn phương án xác thực dự phòng khi tay ướt/khô. |
| **R-03** *(Bảo mật sinh trắc)* | **Cao (10)** | Đã đưa yêu cầu mã hóa vector sinh trắc & JWT/RBAC vào tài liệu thiết kế kiến trúc (`#13`). |
| **R-06** *(HTTPS / CORS WebRTC)* | **Cao (12)** | Lên kế hoạch kiểm thử cả 2 kịch bản (Localhost và VPS/Cloud có SSL) để đảm bảo Kiosk truy cập được Camera khi Demo. |
| **R-07** *(Scope Creep)* | **Cao (12)** | Đã gắn nhãn phân biệt rõ `must-have` và `optional` trên GitHub Issues; khóa toàn bộ tính năng `optional` (`#5`, `#6`) ở `Backlog`. |

---

## 4. Đề Xuất & Kế Hoạch Hành Động Tuần Tiếp Theo

1. **Hoàn tất dứt điểm Giai đoạn 1.1 & 1.2:** Đưa `#12`, `#13`, `#14` sang `In Review` $\rightarrow$ `Done`, đồng thời chuyển `#10`, `#11` vào `In Progress` để kịp mở khóa Giai đoạn 1.3 (lập trình Core AI, Backend, Frontend).
2. **Đóng băng đặc tả API & ERD:** Tổ chức review chéo giữa `BA`, `Dev 1`, `Dev 2` trước khi bắt đầu `#1` (`1.3.1`) nhằm phòng ngừa rủi ro xung đột tích hợp (`R-09`).
3. **Chuẩn bị sớm kịch bản kiểm thử:** `QA` bắt đầu soạn khung Test Plan/Test Case song song với thiết kế để sẵn sàng cho `#7` (`1.4.1`).

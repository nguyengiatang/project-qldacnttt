# BIÊN BẢN HỌP NHÓM (MEETING MINUTES)

- **Dự án:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Nhóm:** `nhom03-66httt1` — Lớp học phần: `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## Biên Bản Họp Số 01: Khởi Tạo Dự Án, Chốt Phạm Vi & WBS

- **Thời gian:** Tuần 1 (Khởi tạo dự án)
- **Hình thức:** Họp nhóm trực tiếp / Online
- **Thành phần tham dự (5/5):**
  - Nguyễn Gia Tăng (`2451160826` – PM – Chủ trì)
  - Đinh Phúc Đông (`2451160758` – BA – Thư ký)
  - Lê Thành Hiển (`2451160774` – Dev 1)
  - Trần Đức Thiện (`2451160828` – Dev 2)
  - Ngọ Thị Thu Hà (`2451160770` – QA)

### 1. Nội dung thảo luận
1. Thống nhất tên đề tài NCKH: *Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay*.
2. Phân chia vai trò từng thành viên theo thế mạnh (PM, BA, Dev 1 – Backend/DB/AI, Dev 2 – Frontend/Phần cứng, QA – Kiểm thử & Rủi ro).
3. Xác định phạm vi **In-scope** (phân loại MoSCoW) và **Out-of-scope** (không tích hợp trực tiếp hệ thống tín chỉ nhà trường, không nhận dạng đám đông CCTV, không tự thiết kế mạch phần cứng).
4. Thống nhất cây phân rã công việc WBS 3 cấp gồm **16 gói công việc** (`1.1.1` – `1.4.3`) và ma trận RACI.

### 2. Quyết định đã chốt & Phân công (Action Items)
| STT | Đầu việc | Người phụ trách | Trạng thái |
| :-: | :--- | :--- | :---: |
| 1 | Hoàn thiện `project_charter.md`, `01_tong_quan_va_muc_tieu.md` | PM & BA | Hoàn thành |
| 2 | Hoàn thiện `02_tuyen_bo_pham_vi.md`, `04_raci_va_kiem_soat_pham_vi.md` | BA | Hoàn thành |
| 3 | Hoàn thiện `03_wbs_phan_ra_cong_viec.md` | QA & PM | Hoàn thành |

---

## Biên Bản Họp Số 02: Ánh Xạ Phạm Vi Lên GitHub Projects & Rà Soát Thiết Kế

- **Thời gian:** Tuần 2 (Chuyển tiếp Giai đoạn 1 $\rightarrow$ Giai đoạn 2)
- **Hình thức:** Họp nhóm & thực hành trực tiếp trên GitHub
- **Thành phần tham dự (5/5):** Nguyễn Gia Tăng (PM), Đinh Phúc Đông (BA), Lê Thành Hiển (Dev 1), Trần Đức Thiện (Dev 2), Ngọ Thị Thu Hà (QA).

### 1. Nội dung thảo luận
1. Kiểm tra quy chuẩn làm việc trên repo `nguyengiatang/project-qldacnttt` nhánh `nhom03-66httt1` theo `README.md`.
2. Ánh xạ toàn bộ 16 gói công việc WBS lên GitHub Project **`Quản lý nhiệm vụ`** (`https://github.com/users/nguyengiatang/projects/5`) với Board 5 cột: `Backlog`, `To Do`, `In Progress`, `In Review`, `Done`.
3. Tạo 16 GitHub Issues (`#1`–`#16`) và hệ thống nhãn (Labels) theo giai đoạn, mức ưu tiên MoSCoW và mảng chuyên môn.
4. Rà soát các đầu việc đang triển khai ở Giai đoạn Thiết kế (`1.1.3`, `1.2.1`, `1.2.2`, `1.2.3`, `1.2.4`).

### 2. Quyết định đã chốt & Phân công (Action Items)
| STT | Đầu việc | Người phụ trách | Trạng thái |
| :-: | :--- | :--- | :---: |
| 1 | Đóng Issue `#15` (`1.1.1`) và `#16` (`1.1.2`) trên GitHub Project | PM | Đã đóng (`Done`) |
| 2 | Chuẩn bị môi trường Local Dev & test kết nối Webcam/cảm biến vân tay (`#12`) | Dev 1 & Dev 2 | Đang thực hiện |
| 3 | Thiết kế kiến trúc Client–Server + Edge, đặc tả API (`#13`) & CSDL (`#14`) | Dev 1 | Đang thực hiện |
| 4 | Thiết kế Wireframe/UI cho SV, GV, Admin & Kiosk (`#10`, `#11`) | BA & Dev 2 | Chuẩn bị (`To Do`) |

---

## Biên Bản Họp Số 03: Đánh Giá Rủi Ro Định Kỳ & Kiểm Soát Phạm Vi

- **Thời gian:** `2026-12-09`
- **Hình thức:** Họp rà soát tiến độ & rủi ro giữa kỳ
- **Thành phần tham dự (5/5):** Nguyễn Gia Tăng (PM), Đinh Phúc Đông (BA), Lê Thành Hiển (Dev 1), Trần Đức Thiện (Dev 2), Ngọ Thị Thu Hà (QA – Chủ trì phần rủi ro).

### 1. Nội dung thảo luận
1. **Rà soát Sổ đăng ký rủi ro (`01_so_dang_ky_rui_ro.md`):**
   - Nhấn mạnh 2 rủi ro mức **Nghiêm trọng**: `R-01` (điều kiện ánh sáng/góc nghiêng ảnh hưởng nhận dạng khuôn mặt) và `R-02` (driver/độ ẩm tay ảnh hưởng cảm biến vân tay).
   - Xác nhận giải pháp dự phòng: thiết kế sẵn luồng **điểm danh bù / ngoại lệ** cho Giảng viên và hỗ trợ lưu tối thiểu 2 mẫu vân tay/sinh viên khi Enrollment.
2. **Kiểm soát phạm vi (Scope Control):**
   - Nhắc lại nguyên tắc không làm các mục `Should-have` (`1.3.5`) và `Could-have` (`1.3.6`) trước khi toàn bộ luồng `Must-have` chạy thông suốt.
3. **Kiểm soát quy trình Git:**
   - Yêu cầu mọi thành viên chạy `git pull --rebase origin nhom03-66httt1` trước khi push và chỉ stage tệp trong `nhom03-66httt1/`.

### 2. Kết luận cuộc họp
- Thống nhất lịch cập nhật trạng thái thẻ trên GitHub Project vào thứ 4 và Chủ nhật hàng tuần.
- QA (`Ngọ Thị Thu Hà`) chịu trách nhiệm theo dõi các rủi ro `R-01`, `R-02`, `R-04`, `R-06` và chuẩn bị trước bộ Test Case cho Giai đoạn 4.

# 1. Tổng Quan Và Mục Tiêu Dự Án

## 1. Thông Tin Định Danh Dự Án

- **Tên dự án / đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Mã nhóm thực hiện:** `nhom03-66httt1`
- **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [danhsachnhom.md](../../../danhsachnhom.md)
  - [project_charter.md](../../../docs/01_project_charter/project_charter.md)
  - [pham_vi_va_dau_viec.md](../../../docs/01_project_charter/pham_vi_va_dau_viec.md)
  - [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md)

### Thành phần nhân sự dự án

| STT | Họ và Tên | Mã Sinh Viên | Vai Trò | Trách Nhiệm Chính |
| :-: | :--- | :-: | :--- | :--- |
| 1 | Nguyễn Gia Tăng | 2451160826 | Nhóm trưởng (PM) | Lập Project Charter, WBS, quản lý tiến độ, điều phối nhóm và tổng hợp báo cáo |
| 2 | Đinh Phúc Đông | 2451160758 | Phân tích nghiệp vụ (BA) | Phân tích yêu cầu, quản lý phạm vi, đặc tả SRS, thiết kế kiến trúc và Wireframe/UI |
| 3 | Lê Thành Hiển | 2451160774 | Lập trình viên (Dev 1) | Thiết kế CSDL, phát triển Backend API và module AI nhận dạng khuôn mặt |
| 4 | Trần Đức Thiện | 2451160828 | Lập trình viên (Dev 2) | Phát triển Frontend Web/Kiosk và tích hợp phần cứng cảm biến vân tay |
| 5 | Ngọ Thị Thu Hà | 2451160770 | Kiểm thử & Rủi ro (QA) | Ước lượng chi phí, quản lý rủi ro, lập Test Plan/Test Case và kiểm thử hệ thống |

---

## 2. Bối Cảnh Và Lý Do Hình Thành Dự Án

### 2.1. Thực trạng và vấn đề cần giải quyết
Tại các lớp học phần hiện nay, việc điểm danh truyền thống bằng cách gọi tên thủ công hoặc ký danh sách giấy gặp nhiều hạn chế:
- **Tốn thời gian giảng dạy:** Việc điểm danh thủ công chiếm một phần thời lượng đầu buổi học, đặc biệt với các lớp học phần đông sinh viên.
- **Dễ xảy ra gian lận:** Tình trạng điểm danh hộ, ký thay khó kiểm soát triệt để.
- **Sai sót và khó tổng hợp dữ liệu:** Dữ liệu điểm danh rời rạc trên giấy hoặc file thủ công dễ thất lạc, tốn công nhập liệu và thống kê tỷ lệ chuyên cần cuối kỳ cho giảng viên.
- **Hạn chế của giải pháp đơn phương thức:** Nếu chỉ dùng nhận dạng khuôn mặt đơn lẻ dễ bị qua mặt bằng ảnh/video tĩnh hoặc bị ảnh hưởng bởi điều kiện ánh sáng, góc nghiêng; nếu chỉ dùng vân tay dễ phát sinh ùn tắc hoặc khó nhận dạng khi tay ướt/trầy xước.

### 2.2. Giải pháp đề xuất
Nhóm xây dựng **Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay**, kết hợp:
1. **Trạm điểm danh tại lớp (Kiosk / Edge Device):** Sử dụng Camera (Webcam) kết hợp module cảm biến vân tay thương mại (USB/Serial) để thực hiện xác thực sinh trắc học kép ngay khi sinh viên vào lớp.
2. **Hệ thống Web quản lý tập trung (Client-Server):** Cung cấp cổng làm việc riêng biệt theo phân quyền cho Admin/Giáo vụ, Giảng viên và Sinh viên nhằm quản lý danh mục đào tạo, mở/đóng phiên điểm danh theo thời gian thực (Real-time), xử lý ngoại lệ và xuất báo cáo chuyên cần.

---

## 3. Mục Tiêu Dự Án

### 3.1. Mục tiêu tổng quát
1. **Tự động hóa quy trình điểm danh:** Rút ngắn thời gian điểm danh mỗi buổi học thông qua trạm Kiosk nhận dạng tuần tự từng sinh viên, tự động ghi nhận trạng thái *Có mặt / Đi muộn* theo khung giờ ca học.
2. **Nâng cao độ tin cậy và chống gian lận:** Hạn chế tối đa tình trạng điểm danh hộ bằng cơ chế xác thực kép (**Khuôn mặt + Vân tay**), kết hợp kiểm tra người thật cơ bản (**Liveness Detection** – kiểm tra nháy mắt/chuyển động).
3. **Số hóa và minh bạch hóa quản lý chuyên cần:** Tập trung hóa dữ liệu sinh viên, lớp học phần, lịch học và lịch sử điểm danh; hỗ trợ Giảng viên theo dõi trực tiếp, điểm danh bù/ngoại lệ và xuất báo cáo nhanh chóng (Excel/PDF).

### 3.2. Mục tiêu cụ thể & Tiêu chí nghiệm thu (Project Objectives)

| Mã mục tiêu | Hạng mục mục tiêu | Mô tả cụ thể & Tiêu chí đánh giá | Tham chiếu WBS |
| :---: | :--- | :--- | :---: |
| **OBJ-01** | **Đăng ký & lưu trữ sinh trắc học (Enrollment)** | Cho phép thu nhận nhiều góc khuôn mặt và mẫu vân tay gắn với MSSV; chỉ lưu vector đặc trưng khuôn mặt và mẫu vân tay đã mã hóa, không lưu dữ liệu nhạy cảm thô thiếu bảo vệ. | `T2.2`, `T3.4`, `T4.4` |
| **OBJ-02** | **Điểm danh xác thực kép tại Kiosk** | Hoàn thiện luồng quét khuôn mặt kết hợp cảm biến vân tay trên trạm Kiosk, hiển thị kết quả phản hồi tức thì (Họ tên, MSSV, Thời gian, Trạng thái). | `T3.1`–`T3.5`, `T4.7` |
| **OBJ-03** | **Chống giả mạo & đo lường chất lượng AI** | Tích hợp Liveness Detection cơ bản hạn chế dùng ảnh tĩnh; thực hiện đo lường tỷ lệ nhận dạng sai/từ chối sai (**FAR/FRR**) và thời gian phản hồi trên tập mẫu thử. | `T3.6`, `T5.3` |
| **OBJ-04** | **Quản trị & vận hành nghiệp vụ Web** | Đáp ứng đầy đủ chức năng Must-have cho 3 vai trò (Admin, Giảng viên, Sinh viên) với xác thực JWT và phân quyền chặt chẽ (RBAC); hỗ trợ Import Excel danh mục và Export báo cáo Excel/PDF. | `T4.1`–`T4.6` |
| **OBJ-05** | **Kiểm thử End-to-End & bàn giao hoàn chỉnh** | Hoàn thành kiểm thử tích hợp luồng khép kín từ nhập liệu $\rightarrow$ Enrollment $\rightarrow$ Điểm danh Kiosk $\rightarrow$ Xuất báo cáo; bàn giao đầy đủ hồ sơ trong `docs/` và `projects/03-nckh/01-pham-vi-du-an/`, mã nguồn trong `src/`, cùng báo cáo `docs/baocao_doan.pdf` và Slide bảo vệ. | `T5.1`–`T6.2` |

---

## 4. Đối Tượng Sử Dụng & Các Bên Liên Quan (Stakeholders)

| STT | Bên liên quan / Tác nhân | Vai trò & Mối quan tâm chính trong dự án |
| :-: | :--- | :--- |
| 1 | **Giảng viên hướng dẫn (Đỗ Oanh Cường)** | Định hướng chuyên môn, phê duyệt phạm vi, theo dõi tiến độ thực hiện và đánh giá nghiệm thu đồ án. |
| 2 | **Quản trị viên / Giáo vụ (Admin)** | Quản lý tài khoản và phân quyền; quản lý danh mục Sinh viên, Giảng viên, Môn học, Lớp học phần, Lịch học; quản lý thiết bị Kiosk và thực hiện đăng ký mẫu sinh trắc học (Enrollment). |
| 3 | **Giảng viên (Lecturer)** | Mở/đóng phiên điểm danh theo ca học, theo dõi bảng điểm danh trực tiếp (Real-time), xử lý điểm danh bù/ngoại lệ, duyệt đơn xin nghỉ/khiếu nại *(Could-have)* và xuất báo cáo chuyên cần. |
| 4 | **Sinh viên (Student)** | Thực hiện điểm danh tại trạm Kiosk trên lớp; tra cứu thời khóa biểu, lịch sử điểm danh và tỷ lệ chuyên cần theo từng môn học *(và gửi đơn xin nghỉ/khiếu nại nếu mở rộng)*. |
| 5 | **Trạm điểm danh (Kiosk / Edge Device)** | Giao diện Kiosk gắn thiết bị ngoại vi (Camera + Cảm biến vân tay) thực hiện thu nhận dữ liệu sinh trắc, gọi xác thực và phản hồi kết quả tức thì cho sinh viên. |

---

## 5. Tổng Quan Kiến Trúc Giải Pháp & Công Nghệ Dự Kiến

Hệ thống được thiết kế theo mô hình **Client-Server kết hợp Trạm Kiosk**:
- **Phân hệ Trạm điểm danh (Kiosk / Hardware Integration):**
  - Camera (Webcam thương mại) thu nhận hình ảnh phục vụ phát hiện khuôn mặt, kiểm tra Liveness cơ bản và trích xuất vector đặc trưng (dự kiến sử dụng thư viện AI như `InsightFace` / `FaceNet` / `face_recognition`).
  - Module cảm biến vân tay giao tiếp qua cổng USB/Serial để lấy mẫu và đối chiếu vân tay.
  - Giao diện Kiosk hiển thị Live Camera, trạng thái quét vân tay và thông báo kết quả tức thì.
- **Phân hệ Backend & Cơ sở dữ liệu:**
  - Cung cấp RESTful API cho xác thực (`JWT`), phân quyền (`RBAC`), quản lý danh mục đào tạo, Enrollment, xử lý phiên điểm danh, thống kê chuyên cần và xuất báo cáo (`Excel`/`PDF`).
  - Lưu trữ các thực thể chính: `Users`, `Students`, `Courses`, `Classes`, `Sessions`, `Attendance`, `Biometrics` (vector khuôn mặt + mẫu vân tay).
- **Phân hệ Web Frontend:**
  - Giao diện quản lý dành riêng cho 3 nhóm người dùng: Admin, Giảng viên và Sinh viên.

---

## 6. Lộ Trình Thực Hiện Và Sản Phẩm Bàn Giao (Deliverables)

Dựa trên danh sách đầu việc ([pham_vi_va_dau_viec.md](../../../docs/01_project_charter/pham_vi_va_dau_viec.md)) và hệ thống thư mục đã khởi tạo của nhóm `nhom03-66httt1`, dự án được triển khai qua 6 giai đoạn với các sản phẩm bàn giao tương ứng như sau:

| Giai đoạn | Tên giai đoạn | Các công việc trọng tâm | Sản phẩm bàn giao (Deliverables) gắn với cấu trúc dự án |
| :---: | :--- | :--- | :--- |
| **GĐ 1** | **Khởi tạo & Tài liệu QLDA** | Lập Project Charter, phân tích phạm vi/SRS, WBS & kế hoạch tiến độ, RACI, ước lượng chi phí, Risk Register (`T1.1`–`T1.4`). | - `danhsachnhom.md`<br>- `docs/01_project_charter/project_charter.md`<br>- `docs/01_project_charter/pham_vi_va_dau_viec.md`<br>- Hồ sơ nhiệm vụ 01 tại `projects/03-nckh/01-pham-vi-du-an/`: `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `tai_lieu_nckh_goc/Phan-tich-du-an-QLDA-LLM-RAG.md`<br>- Kế hoạch tiến độ & tài liệu rủi ro, chi phí tại `docs/02_ke_hoach/`, `docs/03_giam_sat_rui_ro/` |
| **GĐ 2** | **Thiết kế Hệ thống & CSDL** | Kiến trúc Client-Server + Kiosk, thiết kế ERD & SQL, Wireframe/Mockup UI, đặc tả RESTful API (`T2.1`–`T2.4`). | - Tài liệu thiết kế kiến trúc, Wireframe & đặc tả API (lưu trong `docs/`)<br>- Script CSDL ban đầu tại `src/database/` |
| **GĐ 3** | **Core AI & Phần cứng sinh trắc** | Phát hiện & trích xuất vector khuôn mặt, so khớp ngưỡng, tích hợp cảm biến vân tay, luồng Enrollment & điểm danh Kiosk, Liveness Detection (`T3.1`–`T3.6`). | - Mã nguồn module AI nhận dạng khuôn mặt và tích hợp cảm biến vân tay tại `src/backend/` |
| **GĐ 4** | **Phát triển Backend & Frontend** | Backend JWT/RBAC, CRUD danh mục + Import Excel, API phiên điểm danh & Export báo cáo; Frontend Admin, Giảng viên, Sinh viên, Kiosk; chức năng gửi đơn xin nghỉ *(Could-have)* (`T4.1`–`T4.8`). | - Mã nguồn Backend API tại `src/backend/`<br>- Mã nguồn giao diện Web & Kiosk tại `src/frontend/`<br>- Lược đồ & dữ liệu CSDL tại `src/database/` |
| **GĐ 5** | **Kiểm thử & Đảm bảo chất lượng** | Lập Test Plan/Test Case (UI, API, điều kiện ánh sáng/góc nghiêng/tay ướt-khô), kiểm thử E2E, đo FAR/FRR & tốc độ phản hồi, sửa lỗi (`T5.1`–`T5.4`). | - Test Plan, Test Case, Test Report và báo cáo đo lường AI (lưu trong `docs/03_giam_sat_rui_ro/` hoặc thư mục kiểm thử tương ứng)<br>- Bản sửa lỗi hoàn thiện trên `src/` |
| **GĐ 6** | **Triển khai & Tổng kết báo cáo** | Đóng gói môi trường chạy Demo, viết hướng dẫn cài đặt, quay video Demo, hoàn thiện báo cáo tổng kết và Slide bảo vệ, tạo Pull Request nộp bài (`T6.1`–`T6.2`). | - Cập nhật hướng dẫn cài đặt & chạy Demo trong `danhsachnhom.md` (Mục 4)<br>- Báo cáo tổng kết `docs/baocao_doan.pdf`, Slide bảo vệ & Video Demo<br>- Pull Request từ nhánh `nhom03-66httt1` về `main` |

### 6.1. Đối chiếu danh mục tệp bàn giao hiện có trong thư mục `nhom03-66httt1/`

```text
nhom03-66httt1/
├── danhsachnhom.md                                      # Thông tin nhóm, vai trò & hướng dẫn cài đặt
├── docs/
│   ├── 01_project_charter/
│   │   ├── project_charter.md                           # Tôn chỉ dự án (Charter)
│   │   └── pham_vi_va_dau_viec.md                       # Phân tích phạm vi & danh sách đầu việc (T1.1–T6.2)
│   ├── 02_ke_hoach/                                     # Dự kiến lưu WBS, kế hoạch tiến độ (Gantt), chi phí, nhân lực
│   ├── 03_giam_sat_rui_ro/                              # Dự kiến lưu Risk Register, biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf                                  # (GĐ 6) Báo cáo tổng kết đồ án
├── projects/
│   └── 03-nckh/
│       └── 01-pham-vi-du-an/                            # Hồ sơ nộp Nhiệm vụ 01 (Phạm vi dự án)
│           ├── 01_tong_quan_va_muc_tieu.md              # Tài liệu này
│           ├── 02_tuyen_bo_pham_vi.md                   # Tuyên bố phạm vi dự án
│           ├── 03_wbs_phan_ra_cong_viec.md              # Chi tiết WBS phân rã công việc
│           ├── 04_raci_va_kiem_soat_pham_vi.md          # Ma trận RACI và quy trình kiểm soát phạm vi
│           └── tai_lieu_nckh_goc/
│               └── Phan-tich-du-an-QLDA-LLM-RAG.md      # Tài liệu tham khảo / phân tích gốc
└── src/
    ├── backend/                                         # (GĐ 3–4) Mã nguồn Backend API & Core AI
    ├── frontend/                                        # (GĐ 4) Mã nguồn Web Portal & giao diện Kiosk
    └── database/                                        # (GĐ 2, 4) Script SQL / ERD cơ sở dữ liệu
```

---

## 7. Ràng Buộc Và Giả Định Ban Đầu

### 7.1. Ràng buộc dự án (Constraints)
- **Phạm vi kỹ thuật:** Không tự thiết kế mạch phần cứng chuyên dụng; sử dụng thiết bị ngoại vi thương mại sẵn có (Webcam, module cảm biến vân tay USB/Serial). Không nhận dạng đám đông qua CCTV hành lang; điểm danh tuần tự từng sinh viên tại Kiosk.
- **Tích hợp hệ thống ngoài:** Chưa đồng bộ API trực tiếp với hệ thống quản lý đào tạo của nhà trường, thay bằng cơ chế Import/Export tệp Excel/PDF.
- **Bảo mật dữ liệu:** Dữ liệu sinh trắc học phải được lưu dưới dạng vector đặc trưng / mẫu mã hóa kèm phân quyền RBAC và JWT.
- **Quy trình cộng tác:** Tuân thủ quy chuẩn học phần trong `README.md` (làm việc trên nhánh `nhom03-66httt1`, mọi tệp nằm trong thư mục `nhom03-66httt1/`, nộp bài qua Pull Request về `main`).

### 7.2. Giả định ban đầu (Assumptions)
- Sinh viên tham gia điểm danh thực hiện thao tác tuần tự trước trạm Kiosk trong điều kiện ánh sáng phòng học bình thường.
- Dữ liệu danh mục lớp học phần và danh sách sinh viên đầu vào được chuẩn hóa dưới dạng tệp Excel để Admin/Giáo vụ Import vào hệ thống.
- Nhóm có đủ thiết bị thử nghiệm cơ bản (Webcam laptop/USB và module cảm biến vân tay) phục vụ giai đoạn tích hợp phần cứng và kiểm thử thực tế.

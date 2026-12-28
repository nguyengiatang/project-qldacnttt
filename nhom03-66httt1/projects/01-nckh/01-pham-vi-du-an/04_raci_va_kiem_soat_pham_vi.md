# 4. Ma Trận RACI Và Kiểm Soát Phạm Vi

- **Nhóm thực hiện:** `nhom03-66httt1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên sử dụng công nghệ nhận dạng khuôn mặt và vân tay
- **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md)
  - [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md)
  - [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md)
  - [danhsachnhom.md](../../../danhsachnhom.md)

---

## 1. Quy Ước Vai Trò & Ma Trận RACI

### 1.1. Định nghĩa ký hiệu RACI

| Ký hiệu | Ý nghĩa | Nguyên tắc áp dụng |
| :---: | :--- | :--- |
| **R** | **Responsible** (Người thực hiện) | Thành viên trực tiếp thiết kế, lập trình, tích hợp, kiểm thử hoặc soạn thảo đầu việc. Mỗi đầu việc có ít nhất một `R`. |
| **A** | **Accountable** (Người chịu trách nhiệm cuối cùng) | Người có quyền phê duyệt, kiểm tra chất lượng đầu ra và chịu trách nhiệm giải trình về kết quả. **Mỗi đầu việc chỉ có duy nhất một `A`.** |
| **A/R** | **Accountable & Responsible** | Người vừa trực tiếp thực hiện vừa chịu trách nhiệm phê duyệt cuối cùng cho đầu việc đó. |
| **C** | **Consulted** (Người được tham vấn) | Thành viên cung cấp thông tin chuyên môn, góp ý kỹ thuật/nghiệp vụ theo cơ chế trao đổi hai chiều trước khi chốt kết quả. |
| **I** | **Informed** (Người được thông báo) | Bên liên quan được cập nhật tiến độ hoặc kết quả sau khi đầu việc hoàn thành (trao đổi một chiều). |

### 1.2. Danh sách vai trò tham gia trong ma trận

| Mã cột | Họ và tên / Tác nhân | Vai trò trong dự án | Phạm vi phụ trách chính |
| :--- | :--- | :--- | :--- |
| **PM** | Nguyễn Gia Tăng (`2451160826`) | Nhóm trưởng (Project Manager) | Điều phối chung, quản lý tiến độ, chốt WBS/Project Charter, kiểm soát mốc bàn giao và nộp PR. |
| **BA** | Đinh Phúc Đông (`2451160758`) | Phân tích nghiệp vụ (Business Analyst) | Phân tích yêu cầu, quản lý phạm vi (Scope), đặc tả SRS, thiết kế Wireframe/UI và kiểm soát thay đổi nghiệp vụ. |
| **Dev 1** | Lê Thành Hiển (`2451160774`) | Lập trình viên (Backend, DB & AI) | Thiết kế CSDL, phát triển RESTful API, bảo mật JWT/RBAC, module AI nhận dạng khuôn mặt & Liveness, triển khai Server. |
| **Dev 2** | Trần Đức Thiện (`2451160828`) | Lập trình viên (Frontend & Phần cứng) | Phát triển giao diện Web (Admin, GV, SV), màn hình Trạm Kiosk và tích hợp phần cứng (Webcam, cảm biến vân tay). |
| **QA** | Ngọ Thị Thu Hà (`2451160770`) | Kiểm thử & Quản lý rủi ro (QA) | Ước lượng chi phí, quản lý rủi ro, lập Test Plan/Test Case, kiểm thử E2E, đo FAR/FRR và xác nhận nghiệm thu phạm vi. |
| **GVHD** | Đỗ Oanh Cường | Giảng viên hướng dẫn | Định hướng chuyên môn, phê duyệt phạm vi đồ án, góp ý điều chỉnh lớn và đánh giá nghiệm thu cuối kỳ. |

---

## 2. Ma Trận Phân Công RACI Theo 16 Gói WBS Cấp 3

Ma trận dưới đây ánh xạ trực tiếp **1-1 toàn bộ 16 gói công việc WBS Cấp 3 (`1.1.1`–`1.4.3`)** trong [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) (bao trùm đủ 3 nhánh phạm vi của [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md)). Mỗi gói có **duy nhất 01 vai trò `A` (hoặc `A/R`)** và **ít nhất 01 vai trò `R`**.

### 2.1. Giai đoạn `1.1` – Khởi tạo dự án và xác lập phạm vi

| Mã WBS | Gói công việc (WBS Cấp 3) | Nhóm phạm vi / MoSCoW | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | Lập hồ sơ khởi tạo, tuyên bố phạm vi, phân tích nghiệp vụ và chốt baseline | Must-have | **A/R** | **R** | C | C | C | C |
| **`1.1.2`** | Lập WBS, kế hoạch tiến độ, ma trận RACI, ước lượng chi phí và sổ đăng ký rủi ro | Must-have | **A/R** | **R** | C | C | **R** | I |
| **`1.1.3`** | Thiết lập môi trường Local Dev (Python/Node.js, MySQL/PostgreSQL, Git) và chuẩn bị thiết bị phần cứng (Webcam, cảm biến vân tay, Edge) | Must-have | **A** | I | **R** | **R** | C | I |

### 2.2. Giai đoạn `1.2` – Thiết kế kiến trúc, cơ sở dữ liệu và giao diện

| Mã WBS | Gói công việc (WBS Cấp 3) | Nhóm phạm vi / MoSCoW | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.2.1`** | Thiết kế kiến trúc Client–Server + Edge (Kiosk) và đặc tả RESTful API, JWT/RBAC, chuẩn mã hóa sinh trắc | Must-have | **A** | **R** | **R** | C | I | I |
| **`1.2.2`** | Thiết kế CSDL quan hệ (MySQL / PostgreSQL) cho danh mục, phiên/nhật ký điểm danh và đặc trưng sinh trắc học | Must-have | **A** | C | **R** | C | I | I |
| **`1.2.3`** | Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên | Must-have | **A** | **R** | C | **R** | C | I |
| **`1.2.4`** | Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk | Must-have | **A** | **R** | C | **R** | C | I |

### 2.3. Giai đoạn `1.3` – Xây dựng Core AI, phần cứng và triển khai MVP

| Mã WBS | Gói công việc (WBS Cấp 3) | Nhóm phạm vi / MoSCoW | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.3.1`** | Xây dựng Backend, xác thực JWT/RBAC, kết nối CSDL và API quản lý danh mục + Import Excel | Must-have | **A** | C | **R** | C | C | I |
| **`1.3.2`** | Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment | Must-have | **A** | C | **R** | **R** | C | I |
| **`1.3.3`** | Xây dựng giao diện & chức năng Web cho Sinh viên (lịch học, chuyên cần) và Giảng viên (mở/đóng phiên, điểm danh bù, xuất báo cáo Excel/PDF) | Must-have | **A** | C | C | **R** | C | I |
| **`1.3.4`** | Xây dựng giao diện Admin/Giáo vụ (tài khoản, lớp HP/lịch học, Enrollment, thiết bị Kiosk) và giao diện Kiosk xác thực kép | Must-have | **A** | C | **R** | **R** | C | I |
| **`1.3.5`** | Tích hợp Liveness Detection cơ bản, theo dõi điểm danh Real-time và đo lường chất lượng AI (FAR/FRR) | Should-have | **A** | C | **R** | C | **R** | I |
| **`1.3.6`** | Phát triển chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến | Could-have | **A** | C | **R** | **R** | C | I |

### 2.4. Giai đoạn `1.4` – Kiểm thử, triển khai và bàn giao

| Mã WBS | Gói công việc (WBS Cấp 3) | Nhóm phạm vi / MoSCoW | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.4.1`** | Xây dựng Test Plan/Test Case, kiểm thử chức năng/API/UI/nhận diện sinh trắc (ánh sáng, góc nghiêng, tay ướt/khô) và sửa lỗi | Must-have | **A** | C | **R** | **R** | **R** | I |
| **`1.4.2`** | Kiểm thử tích hợp End-to-End và triển khai hệ thống lên môi trường chạy thử/VPS/Cloud (cấu hình HTTPS, CORS, kết nối Kiosk) | Must-have | **A/R** | I | **R** | **R** | **R** | I |
| **`1.4.3`** | Hoàn thiện hướng dẫn cài đặt/chạy Demo, báo cáo tổng kết (`docs/baocao_doan.pdf`), Slide bảo vệ, Video Demo và Pull Request nộp bài | Must-have | **A/R** | **R** | C | **R** | **R** | C |

> [!NOTE]
> Đối với các gói công việc có nhiều thành viên cùng giữ vai trò `R` (như **`1.1.3`**, **`1.3.2`**, **`1.3.4`**, **`1.3.6`**, **`1.4.1`**, **`1.4.2`**), ranh giới thực thi được tách rõ: **Dev 1** phụ trách Backend API, AI nhận dạng, CSDL và cấu hình Server/HTTPS; **Dev 2** phụ trách Frontend Web/Kiosk và tích hợp phần cứng cảm biến vân tay; **QA** phụ trách lập Test Plan/Test Case, đo FAR/FRR và xác nhận nghiệm thu; **BA** phụ trách nghiệp vụ & Wireframe UI; **PM** điều phối và chịu trách nhiệm phê duyệt cuối cùng (`A`).

---

## 3. Kế Hoạch Kiểm Soát Phạm Vi (Scope Control Plan)

Kiểm soát phạm vi nhằm đảm bảo dự án hoàn thành đúng các chức năng cốt lõi đã cam kết, ngăn chặn tình trạng **phình phạm vi (Scope Creep)** dẫn đến trễ hạn và giữ thống nhất giữa tài liệu đặc tả với mã nguồn bàn giao.

### 3.1. Đường cơ sở phạm vi (Scope Baseline)

Đường cơ sở phạm vi của dự án `nhom03-66httt1` gồm 4 thành phần đã được chốt:
1. [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) – Mục tiêu `OBJ-01` đến `OBJ-05` và danh mục bàn giao.
2. [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) – Phạm vi **In-scope / Out-of-scope**, 3 nhánh hạng mục chi tiết và bảng ưu tiên **MoSCoW**.
3. [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) – Cấu trúc phân rã công việc WBS 3 cấp gồm 4 giai đoạn và 16 gói công việc (`1.1.1`–`1.4.3`).
4. **Tài liệu này (`04_raci_va_kiem_soat_pham_vi.md`)** – Phân quyền trách nhiệm RACI và quy trình kiểm soát thay đổi.

Mọi điều chỉnh liên quan đến tính năng, kiến trúc, công nghệ hoặc thiết bị phần cứng làm thay đổi các tài liệu trên đều phải đi qua quy trình kiểm soát thay đổi ở Mục 3.3.

### 3.2. Nguyên tắc bảo vệ ranh giới phạm vi (Ngăn chặn Scope Creep)

1. **Giữ vững ranh giới Out-of-scope (Won't-have):**
   - **Không** phát triển API đồng bộ trực tiếp với hệ thống quản lý đào tạo/tín chỉ của nhà trường; chỉ hỗ trợ nhập/xuất tệp Excel/CSV và PDF.
   - **Không** triển khai nhận dạng đám đông nhiều người cùng lúc qua camera hành lang/CCTV góc rộng; chỉ nhận dạng tuần tự từng sinh viên tại trạm Kiosk.
   - **Không** tự thiết kế, hàn mạch phần cứng chuyên dụng; chỉ dùng Webcam và module cảm biến vân tay thương mại có sẵn (AS608/R307 hoặc đầu đọc USB).
2. **Tuân thủ nghiêm ngặt thứ tự ưu tiên MoSCoW:**
   - **Must-have (Bắt buộc):** Phải hoàn thành 100% và kiểm thử E2E ổn định trước khi chuyển sang các hạng mục mở rộng (Enrollment mặt + vân tay, điểm danh xác thực kép Kiosk, RBAC/JWT, quản lý danh mục, mở/đóng phiên, điểm danh bù, xuất báo cáo).
   - **Should-have (Nên có):** Liveness Detection cơ bản, cập nhật Real-time, đo FAR/FRR chỉ thực hiện sau khi luồng Must-have đã chạy thông suốt.
   - **Could-have (Có thể có):** Chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến (`1.3.6`) chỉ triển khai nếu quỹ thời gian trước GĐ 4 còn dư và không ảnh hưởng tiến độ kiểm thử.

### 3.3. Quy trình kiểm soát thay đổi phạm vi (Scope Change Control)

Mọi đề xuất thêm, bớt hoặc thay đổi giải pháp kỹ thuật có ảnh hưởng tới Scope Baseline đều tuân theo quy trình 5 bước dưới đây:

```mermaid
flowchart LR
    A["1. Đề xuất thay đổi (CR)"] --> B["2. Đánh giá tác động (BA, Dev, QA)"]
    B --> C{"Thay đổi lớn hoặc đụng Out-of-scope?"}
    C -- "Không (nội bộ kỹ thuật)" --> D1["3a. PM phê duyệt (tham vấn BA)"]
    C -- "Có (đổi MoSCoW / mốc nộp)" --> D2["3b. PM trình GVHD phê duyệt"]
    D1 --> E["4. Cập nhật Scope Baseline & WBS/RACI"]
    D2 --> E
    E --> F["5. Thực thi & Xác nhận phạm vi (QA/BA)"]
```

| Bước | Tên bước | Mô tả thực hiện | Vai trò chính |
| :---: | :--- | :--- | :--- |
| **1** | **Tiếp nhận đề xuất (Change Request)** | Thành viên phát hiện phát sinh (ví dụ: đổi loại cảm biến vân tay do lỗi driver, điều chỉnh thư viện AI, đề xuất thêm tính năng) ghi nhận vào **Nhật ký thay đổi phạm vi** hoặc Issue trên GitHub kèm lý do cụ thể. | Mọi thành viên |
| **2** | **Đánh giá tác động (Impact Analysis)** | **BA** đánh giá mức độ khớp với `02_tuyen_bo_pham_vi.md` và MoSCoW; **Dev 1 / Dev 2** ước lượng công sức kỹ thuật, ảnh hưởng CSDL/API/Phần cứng; **QA** đánh giá rủi ro và khối lượng kiểm thử phát sinh. | BA (**R**), Dev 1, Dev 2, QA (**C**) |
| **3** | **Xem xét & Phê duyệt (Approval)** | - *Thay đổi mức nhỏ* (tối ưu nội bộ, đổi thư viện cùng chức năng, không đổi Must-have/tiến độ): **PM** quyết định sau khi tham vấn **BA**.<br>- *Thay đổi mức lớn* (cắt/hoãn hạng mục, thay đổi kiến trúc Kiosk, chạm Out-of-scope): **PM** báo cáo xin ý kiến phê duyệt của **GVHD**. | PM (**A**), GVHD (tham vấn/phê duyệt mốc lớn) |
| **4** | **Cập nhật Đường cơ sở (Update Baseline)** | Sau khi được duyệt, **BA** cập nhật `02_tuyen_bo_pham_vi.md`; **PM** cập nhật `03_wbs_phan_ra_cong_viec.md`, bảng tiến độ và phân công lại trên RACI nếu cần. | BA (**R**), PM (**A**) |
| **5** | **Thực thi & Xác nhận phạm vi** | Nhóm Dev triển khai theo thay đổi đã duyệt; **QA** và **BA** đối chiếu kết quả thực tế với tiêu chí nghiệm thu trước khi đóng đầu việc/PR. | Dev (**R**), QA & BA (**C/Xác nhận**) |

---

## 4. Điểm Kiểm Soát & Tiêu Chí Xác Nhận Phạm Vi (Scope Verification)

Để đảm bảo không lệch phạm vi trong quá trình thực hiện, nhóm áp dụng các chốt kiểm tra (Checkpoints) gắn với 3 nhánh phạm vi:

| Nhánh / Điểm kiểm soát | Rủi ro lệch phạm vi thường gặp | Biện pháp kiểm soát & Tiêu chí nghiệm thu (Validate Scope) | Người xác nhận |
| :--- | :--- | :--- | :---: |
| **Nhánh 1: AI & Phần cứng sinh trắc** | Sa đà huấn luyện/tinh chỉnh mô hình AI quá sâu hoặc thiết kế mạch điện tử phức tạp ngoài phạm vi. | - Dùng mô hình tiền huấn luyện (`InsightFace`/`FaceNet`/`face_recognition`) và module thương mại sẵn có.<br>- Nghiệm thu: Enrollment lưu được vector/template mã hóa; Kiosk xác thực kép thành công, có log thời gian phản hồi và báo cáo FAR/FRR. | **QA** (kiểm thử), **PM** (chốt) |
| **Nhánh 2: Hạ tầng & Triển khai** | Trình duyệt chặn Camera (WebRTC) do thiếu HTTPS khi chạy Demo hoặc lỗi CORS giữa Frontend – Backend. | - Kiểm tra chứng chỉ SSL/TLS (HTTPS) và cấu hình CORS ngay tại môi trường thử nghiệm trước tuần kiểm thử E2E.<br>- Nghiệm thu: Trạm Kiosk mở được Camera trên trình duyệt ở môi trường Demo và gửi request về Server thành công. | **Dev 1**, **QA** |
| **Nhánh 3: Chức năng theo vai trò** | Thêm chức năng quản trị phức tạp ngoài nhu cầu lớp học phần hoặc bỏ sót luồng điểm danh bù. | - Đối chiếu từng màn hình với bảng chức năng tại Mục 2.3 của `02_tuyen_bo_pham_vi.md`.<br>- Nghiệm thu: Đủ 100% chức năng **Must-have** cho 4 đối tượng (Sinh viên, Giảng viên, Admin, Kiosk); Import Excel và Export Excel/PDF chạy đúng định dạng. | **BA**, **QA** |
| **Quy trình Git & Bàn giao** | Nộp nhầm nhánh hoặc thiếu tệp trong thư mục `nhom03-66httt1/`. | - Mọi tài liệu và mã nguồn phải nằm gọn trong `nhom03-66httt1/`, nộp qua Pull Request từ nhánh `nhom03-66httt1` về `main`. | **PM** |

---

## 5. Nhật Ký Kiểm Soát Thay Đổi Phạm Vi (Change Log)

Trong quá trình thực hiện dự án, mọi yêu cầu thay đổi đã được xem xét sẽ được ghi nhận theo bảng sau (đồng bộ với các Issue gắn nhãn `type:change-request` trên GitHub):

| Mã CR | Ngày đề xuất | Người đề xuất | Mô tả thay đổi đề xuất | Phân tích tác động (Phạm vi / Tiến độ / Rủi ro) | Quyết định | Người duyệt | Trạng thái |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- | :---: |
| **CR-01** | `12/12/2026` | Dev 1 (`@Hle272`) | Tích hợp đồng bộ dữ liệu hai chiều trực tiếp qua API với hệ thống quản lý đào tạo/tín chỉ nhà trường (Issue [`#17`](https://github.com/nguyengiatang/project-qldacnttt/issues/17)) | Vi phạm ranh giới `Out-of-scope / Won't-have` (`R-07`), không có quyền API nhà trường, phát sinh `40–55 h` gây quá tải Dev 1/QA và trễ hạn `2027-01-24` | **Từ chối** (`Out-of-scope`) | PM (`@nguyengiatang`, tham vấn BA) | **Closed as not planned** |

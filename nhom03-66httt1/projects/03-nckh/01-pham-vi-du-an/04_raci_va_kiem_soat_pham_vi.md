# 4. Ma Trận RACI Và Kiểm Soát Phạm Vi

- **Nhóm thực hiện:** `nhom03-66httt1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên sử dụng công nghệ nhận dạng khuôn mặt và vân tay
- **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md)
  - [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md)
  - [pham_vi_va_dau_viec.md](../../../docs/01_project_charter/pham_vi_va_dau_viec.md)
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

## 2. Ma Trận Phân Công RACI Theo Phạm Vi Dự Án

Ma trận dưới đây ánh xạ trực tiếp toàn bộ phạm vi trong [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) (theo 3 nhánh hạng mục) cùng các đầu việc quản trị, kiểm thử và bàn giao (`T1.1`–`T6.2`).

### 2.1. Nhóm hạng mục Khởi tạo, Quản trị Phạm vi & Thiết kế tổng thể

| Mã | Hạng mục / Đầu việc | Tham chiếu WBS | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **QL-01** | Lập Project Charter, thiết lập repo & quy trình làm việc nhóm | `T1.1` | **A/R** | C | C | C | C | I |
| **QL-02** | Xây dựng Tuyên bố phạm vi (In/Out-of-scope, MoSCoW) & Đặc tả SRS | `T1.2` | **A** | **R** | C | C | C | C |
| **QL-03** | Phân rã WBS, lập kế hoạch tiến độ (Gantt) & Ma trận RACI | `T1.3` | **A** | **R** | C | C | C | I |
| **QL-04** | Lập Sổ đăng ký rủi ro (Risk Register) & Ước lượng chi phí thiết bị | `T1.4` | **A** | C | C | C | **R** | I |
| **QL-05** | Thiết kế kiến trúc tổng thể (Client–Server + Edge Kiosk) & Wireframe UI | `T2.1`, `T2.3` | **A** | **R** | C | C | I | I |

### 2.2. Nhánh 1: Công Nghệ, AI & Phần Cứng (Mục 2.1 – `02_tuyen_bo_pham_vi.md`)

| Mã | Hạng mục phạm vi (theo Tài liệu Phạm vi) | Tham chiếu WBS | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** | **Frontend: Web / App quản lý** (React/Next.js hoặc Flutter Web; luồng WebRTC/video, cập nhật bảng điểm danh trực tiếp) | `T4.4`–`T4.7` | **A** | C | C | **R** | C | I |
| **1.2** | **Backend & RESTful API** (FastAPI/Flask hoặc Node.js + AI Service; API Auth, Danh mục, Enrollment, Điểm danh, WebSocket/SSE, Export Excel/PDF) | `T2.4`, `T4.1`–`T4.3` | **A** | C | **R** | C | C | I |
| **1.3** | **Cơ sở dữ liệu (MySQL / PostgreSQL)** (Thiết kế ERD, chuẩn hóa bảng `Users`, `Students`, `Biometrics`, `AttendanceRecords`..., script SQL & tối ưu truy vấn) | `T2.2` | **A** | C | **R** | I | I | I |
| **1.4a** | **AI: Phát hiện, trích xuất & so khớp khuôn mặt** (OpenCV + InsightFace/FaceNet/`face_recognition`, tinh chỉnh Threshold) | `T3.1`, `T3.2` | **A** | I | **R** | C | C | I |
| **1.4b** | **AI mở rộng (Should-have): Chống giả mạo cơ bản (Liveness Detection)** (Nhận diện nháy mắt/chuyển động chống ảnh tĩnh) | `T3.6` | **A** | C | **R** | C | C | I |
| **1.5a** | **Phần cứng: Kết nối Webcam & Cảm biến vân tay** (Webcam HD 30fps, module AS608/R307 hoặc máy quét USB ZKTeco/DigitalPersona, Edge Device/Laptop/Pi) | `T3.3` | **A** | I | C | **R** | C | I |
| **1.5b** | **Đồng bộ quy trình sinh trắc kép tại Kiosk** (Luồng Enrollment đa góc mặt + vân tay; luồng điểm danh xác thực 2 lớp & xử lý lỗi thiết bị) | `T3.4`, `T3.5` | **A** | C | **R** | **R** | C | I |
| **1.6** | **Bảo mật: JWT & Mã hóa sinh trắc** (Access/Refresh Token, RBAC, Bcrypt/Argon2 cho mật khẩu, mã hóa vector/template sinh trắc) | `T4.1` | **A** | C | **R** | C | C | I |

### 2.3. Nhánh 2: Hạ Tầng & Triển Khai (Mục 2.2 – `02_tuyen_bo_pham_vi.md`)

| Mã | Hạng mục phạm vi (theo Tài liệu Phạm vi) | Tham chiếu WBS | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2.1** | **Kiến trúc Client–Server + Edge** (Tách bạch luồng Edge Kiosk thu nhận phần cứng và Server trung tâm xử lý/lưu trữ) | `T2.1` | **A** | C | **R** | **R** | I | I |
| **2.2** | **Môi trường phát triển (Local Dev)** (Chuẩn hóa Python/Node.js SDK, MySQL/PostgreSQL hoặc Docker Compose, kết nối USB/COM cục bộ) | `T2.2`, `T6.1` | **A** | I | **R** | **R** | C | I |
| **2.3** | **Triển khai Demo (VPS/Cloud, HTTPS, CORS)** (Deploy Frontend lên Vercel/Netlify/Nginx, Backend/DB lên VPS; cấu hình SSL/TLS cho WebRTC & CORS) | `T6.1` | **A** | I | **R** | C | C | I |

### 2.4. Nhánh 3: Giao Diện & Chức Năng Theo Vai Trò (Mục 2.3 – `02_tuyen_bo_pham_vi.md`)

| Mã | Vai trò & Chức năng phạm vi | Tham chiếu WBS | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **3.1a** | **Sinh viên (Must-have):** Đăng nhập, đổi mật khẩu, xem lịch học/lớp HP, lịch sử & % chuyên cần | `T4.6` | **A** | C | C | **R** | C | I |
| **3.1b** | **Sinh viên (Could-have):** Gửi đơn xin nghỉ phép / phản hồi sai sót điểm danh trực tuyến | `T4.8` | **A** | C | **R** | **R** | C | I |
| **3.2** | **Giảng viên:** Mở/đóng phiên điểm danh, theo dõi Real-time, điểm danh bù/ngoại lệ, thống kê & xuất báo cáo Excel/PDF | `T4.3`, `T4.5` | **A** | C | **R** | **R** | C | I |
| **3.3** | **Admin / Giáo vụ:** Quản lý SV/GV & RBAC; quản lý môn/lớp HP/TKB (Import Excel); Enrollment mẫu mặt + vân tay; quản lý thiết bị Kiosk | `T4.2`, `T4.4` | **A** | C | **R** | **R** | C | I |
| **3.4** | **Trạm điểm danh (Kiosk):** Quét khuôn mặt (Camera), quét vân tay (Cảm biến), hiển thị kết quả tức thì (Họ tên, MSSV, trạng thái, âm thanh) | `T3.5`, `T4.7` | **A** | C | **R** | **R** | C | I |

### 2.5. Nhóm hạng mục Kiểm thử, Nghiệm thu & Bàn giao

| Mã | Hạng mục / Đầu việc | Tham chiếu WBS | PM | BA | Dev 1 | Dev 2 | QA | GVHD |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **KT-01** | Lập Test Plan & Test Case (chức năng RBAC, Import/Export, điều kiện ánh sáng, góc nghiêng, tay ướt/khô) | `T5.1` | **A** | C | C | C | **R** | I |
| **KT-02** | Kiểm thử tích hợp End-to-End (Import $\rightarrow$ Enrollment $\rightarrow$ Điểm danh Kiosk $\rightarrow$ Xuất báo cáo) | `T5.2` | **A** | C | C | C | **R** | I |
| **KT-03** | Đánh giá độ chính xác & hiệu năng AI (đo tỷ lệ FAR/FRR, thời gian phản hồi trên tập mẫu thử) | `T5.3` | **A** | I | C | C | **R** | I |
| **KT-04** | Sửa lỗi (Bug fixing) & tối ưu ngưỡng nhận dạng, hiệu năng hệ thống | `T5.4` | **A** | I | **R** | **R** | C | I |
| **BG-01** | Hoàn thiện tài liệu hướng dẫn cài đặt (`danhsachnhom.md`), quay Video Demo & đóng gói mã nguồn | `T6.1`, `T6.2` | **A** | C | **R** | **R** | C | I |
| **BG-02** | Tổng hợp Báo cáo đồ án (`docs/baocao_doan.pdf`), Slide bảo vệ & tạo Pull Request nộp bài | `T6.2` | **A/R** | **R** | C | C | **R** | C |

> [!NOTE]
> Đối với các đầu việc có hai thành viên cùng giữ vai trò `R` (như **1.5b**, **3.1b**, **3.2**, **3.3**, **3.4**), ranh giới thực thi được tách rõ: **Dev 1** chịu trách nhiệm API Backend, xử lý AI và lưu trữ CSDL; **Dev 2** chịu trách nhiệm giao diện Frontend/Kiosk và giao tiếp phần cứng cảm biến vân tay.

---

## 3. Kế Hoạch Kiểm Soát Phạm Vi (Scope Control Plan)

Kiểm soát phạm vi nhằm đảm bảo dự án hoàn thành đúng các chức năng cốt lõi đã cam kết, ngăn chặn tình trạng **phình phạm vi (Scope Creep)** dẫn đến trễ hạn và giữ thống nhất giữa tài liệu đặc tả với mã nguồn bàn giao.

### 3.1. Đường cơ sở phạm vi (Scope Baseline)

Đường cơ sở phạm vi của dự án `nhom03-66httt1` gồm 4 thành phần đã được chốt:
1. [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) – Mục tiêu `OBJ-01` đến `OBJ-05` và danh mục bàn giao.
2. [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) – Phạm vi **In-scope / Out-of-scope**, 3 nhánh hạng mục chi tiết và bảng ưu tiên **MoSCoW**.
3. [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) – Cấu trúc phân rã công việc gắn với danh sách đầu việc `T1.1`–`T6.2`.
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
   - **Could-have (Có thể có):** Chức năng sinh viên gửi đơn xin nghỉ / phản hồi sai sót trực tuyến (`T4.8`) chỉ triển khai nếu quỹ thời gian trước GĐ 5 còn dư và không ảnh hưởng tiến độ kiểm thử.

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

## 5. Mẫu Nhật Ký Kiểm Soát Thay Đổi Phạm Vi (Change Log)

Trong quá trình thực hiện dự án, mọi yêu cầu thay đổi đã được xem xét sẽ được ghi nhận theo mẫu bảng sau (lưu cập nhật tại mục này hoặc trong `docs/03_giam_sat_rui_ro/`):

| Mã CR | Ngày đề xuất | Người đề xuất | Mô tả thay đổi đề xuất | Phân tích tác động (Phạm vi / Tiến độ / Rủi ro) | Quyết định | Người duyệt | Trạng thái |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- | :---: |
| *CR-00* | *Ví dụ: 15/12/2026* | *Dev 2* | *Chuyển từ module vân tay UART AS608 sang đầu đọc USB thương mại có SDK sẵn* | *Không đổi In-scope Kiosk; giảm rủi ro kết nối COM; cần cập nhật driver & Test Case vân tay* | *Chấp thuận (Mẫu)* | *PM (tham vấn BA)* | *Mẫu tham khảo* |

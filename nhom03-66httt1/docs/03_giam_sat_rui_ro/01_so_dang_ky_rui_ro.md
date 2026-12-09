# SỔ ĐĂNG KÝ RỦI RO (RISK REGISTER)

- **Tên đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Nhóm thực hiện:** `nhom03-66httt1` — Lớp học phần: `66HTTT1`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách chính (Risk Owner):** Ngọ Thị Thu Hà (`2451160770` – QA & Quản lý rủi ro)
- **Người phê duyệt:** Nguyễn Gia Tăng (`2451160826` – PM)
- **Tài liệu đối chiếu:** `project_charter.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`

---

## 1. Thang Đo & Ma Trận Đánh Giá Rủi Ro

### 1.1. Thang đo Xác suất (Probability – P) và Mức độ ảnh hưởng (Impact – I)

| Điểm | Xác suất xảy ra (P) | Mức độ ảnh hưởng (I) |
| :-: | :--- | :--- |
| **1** | Rất thấp (< 10%) | Không đáng kể (chậm < 1 ngày, không ảnh hưởng chức năng) |
| **2** | Thấp (10% – 30%) | Nhỏ (chậm 1–2 ngày, có giải pháp thay thế đơn giản) |
| **3** | Trung bình (31% – 50%) | Trung bình (chậm 3–5 ngày hoặc ảnh hưởng 1 phân hệ) |
| **4** | Cao (51% – 75%) | Lớn (ảnh hưởng trực tiếp mục tiêu Must-have hoặc mốc bàn giao) |
| **5** | Rất cao (> 75%) | Nghiêm trọng (gián đoạn toàn hệ thống, không thể chạy Demo) |

### 1.2. Phân loại mức độ rủi ro theo Điểm rủi ro ($Score = P \times I$)

| Khoảng điểm | Mức độ | Hành động yêu cầu |
| :---: | :---: | :--- |
| **1 – 4** | **Thấp (Low)** | Theo dõi định kỳ trong các buổi họp tuần |
| **5 – 9** | **Trung bình (Medium)** | Lên kế hoạch giảm thiểu rõ ràng, kiểm tra hàng tuần |
| **10 – 15** | **Cao (High)** | Ưu tiên xử lý sớm, gắn người chịu trách nhiệm trực tiếp |
| **16 – 25** | **Nghiêm trọng (Critical)** | Hành động ngay lập tức, báo cáo PM & GVHD nếu cần điều chỉnh |

---

## 2. Danh Sách Chi Tiết Sổ Đăng Ký Rủi Ro (Risk Register)

| Mã | Nhóm rủi ro | Mô tả rủi ro & Nguyên nhân | P | I | Điểm | Mức độ | Biện pháp phòng ngừa (Mitigation) | Kế hoạch ứng phó (Contingency) | Phụ trách | Trạng thái |
| :-: | :--- | :--- | :-: | :-: | :-: | :---: | :--- | :--- | :---: | :---: |
| **R-01** | Kỹ thuật AI | Độ chính xác nhận dạng khuôn mặt giảm mạnh khi phòng học thiếu sáng, ngược sáng hoặc sinh viên thay đổi góc nghiêng, đeo kính/khẩu trang. | 4 | 4 | **16** | **Nghiêm trọng** | Chuẩn hóa quy trình Enrollment (thu 3–5 ảnh đa góc độ); sử dụng InsightFace/FaceNet và tinh chỉnh ngưỡng (Threshold) trên tập mẫu thực tế. | Bổ sung hướng dẫn đặt vị trí Kiosk đủ sáng và cho phép Giảng viên **điểm danh bù / ngoại lệ** trực tiếp trên Web. | Dev 1 & QA | Đang giám sát |
| **R-02** | Phần cứng Kiosk | Cảm biến vân tay (AS608/R307 hoặc USB) đọc chậm, lỗi driver COM/USB hoặc không nhận khi tay sinh viên ướt, khô, trầy xước. | 4 | 4 | **16** | **Nghiêm trọng** | Kiểm tra tương thích driver phần cứng sớm tại gói `1.1.3`; vệ sinh bề mặt cảm biến và lưu tối thiểu 2 mẫu vân tay/sinh viên khi Enrollment. | Cho phép chuyển sang xác thực dự phòng (khuôn mặt + xác nhận MSSV/mã phiên hoặc Giảng viên duyệt ngoại lệ). | Dev 2 | Đang giám sát |
| **R-03** | Bảo mật & Dữ liệu | Lộ lọt dữ liệu sinh trắc học (ảnh mặt, vector đặc trưng, mẫu vân tay) hoặc truy cập trái phép API giữa Kiosk và Server. | 2 | 5 | **10** | **Cao** | Không lưu ảnh thô làm khóa so khớp chính; mã hóa vector/mẫu sinh trắc trong CSDL, dùng JWT Access/Refresh Token, phân quyền RBAC và HTTPS. | Thu hồi token, xoay khóa mã hóa (Key Rotation) và rà soát log truy cập ngay khi phát hiện bất thường. | Dev 1 | Đang kiểm soát |
| **R-04** | Kỹ thuật AI | Giả mạo điểm danh bằng ảnh chụp hoặc video trên điện thoại đưa trước Camera Kiosk (khi chưa bật hoặc Liveness Detection yếu). | 3 | 4 | **12** | **Cao** | Xác thực kép bắt buộc (**Khuôn mặt + Vân tay**); triển khai thêm Liveness Detection cơ bản (nháy mắt/chuyển động đầu) ở gói `1.3.5`. | Đối chiếu nhật ký thời gian + trạng thái Kiosk và xử lý kỷ luật nếu phát hiện gian lận. | Dev 1 & QA | Đang giám sát |
| **R-05** | Hiệu năng | Thời gian phản hồi nhận dạng khuôn mặt + đối chiếu vân tay tại Kiosk quá lâu (> 3–5 giây/lượt) gây ùn tắc đầu giờ học. | 3 | 3 | **9** | **Trung bình** | Tối ưu kích thước ảnh gửi lên AI Service, cache vector đặc trưng theo danh sách sinh viên của lớp học phần đang mở phiên. | Giảm độ phân giải frame xử lý (640×480) hoặc tăng cấu hình máy trạm Kiosk chạy Demo. | Dev 1 & Dev 2 | Chưa phát sinh |
| **R-06** | Hạ tầng & Mạng | Mất kết nối mạng hoặc lỗi CORS/HTTPS khiến trình duyệt WebRTC không mở được Camera Kiosk trên môi trường triển khai VPS/Cloud. | 3 | 4 | **12** | **Cao** | Cấu hình SSL/TLS (HTTPS) và CORS từ sớm trong môi trường thử nghiệm (`1.4.2`); chuẩn bị sẵn kịch bản chạy Local Dev ổn định. | Chuyển sang chạy Demo trên mạng LAN/Localhost (`http://localhost`) với đầy đủ thiết bị ngoại vi đã kết nối sẵn. | Dev 1 & Dev 2 | Đang giám sát |
| **R-07** | Phạm vi (Scope) | Phát sinh **Scope Creep** (thêm tính năng ngoài baseline như đồng bộ hệ thống tín chỉ hoặc nhận dạng đám đông CCTV) làm trễ hạn. | 3 | 4 | **12** | **Cao** | Tuân thủ nghiêm ngặt thứ tự MoSCoW và quy trình kiểm soát thay đổi 5 bước trong `04_raci_va_kiem_soat_pham_vi.md`. | Đóng băng các hạng mục `Should-have`/`Could-have` nếu tiến độ `Must-have` bị chậm quá 3 ngày. | PM & BA | Đang kiểm soát |
| **R-08** | Tiến độ & Nhân lực | Thành viên bị quá tải lịch thi/học phần khác hoặc chậm tiến độ ở các gói đường găng (`1.3.1`, `1.3.2`, `1.3.4`). | 3 | 3 | **9** | **Trung bình** | Theo dõi tiến độ hàng tuần trên GitHub Project (`Quản lý nhiệm vụ`); chia nhỏ thẻ Issue và cảnh báo sớm khi thẻ ở `In Progress` quá 5 ngày. | PM điều phối lại tải công việc hoặc hỗ trợ ghép đôi (pair-programming) giữa Dev 1 và Dev 2. | PM | Đang giám sát |
| **R-09** | Tích hợp hệ thống | Xung đột cấu trúc dữ liệu giữa API Backend (`Dev 1`), Frontend/Kiosk (`Dev 2`) và đặc tả (`BA`) khi ghép nối các phân hệ. | 3 | 3 | **9** | **Trung bình** | Chốt đặc tả RESTful API (Swagger/OpenAPI) và lược đồ CSDL ngay ở Giai đoạn 2 (`1.2.1`, `1.2.2`) trước khi code song song. | Tổ chức buổi kiểm thử tích hợp sớm (Mock API + Smoke Test) trước mốc kiểm thử E2E (`1.4.2`). | BA & Dev 1 | Đang kiểm soát |
| **R-10** | Quản lý mã nguồn | Xung đột code (Merge Conflict) hoặc push nhầm ra ngoài thư mục `nhom03-66httt1/` / push nhầm nhánh `main` trên GitHub. | 2 | 3 | **6** | **Trung bình** | Tuân thủ chặt quy chuẩn `README.md`: luôn làm việc trên nhánh `nhom03-66httt1`, `git pull --rebase` trước khi push và chỉ `git add nhom03-66httt1/`. | Sử dụng `git revert` / `git reset` trên nhánh nhóm để khôi phục trạng thái sạch trước khi mở PR. | PM & Cả nhóm | Đang kiểm soát |
| **R-11** | Kiểm thử & Dữ liệu | Thiếu dữ liệu mẫu đa dạng (nhiều khuôn mặt, nhiều lớp HP, nhiều kịch bản đi muộn/vắng) dẫn đến kết quả đo FAR/FRR thiếu khách quan. | 2 | 3 | **6** | **Trung bình** | Chuẩn bị bộ dữ liệu kiểm thử gồm tối thiểu 10–15 tình nguyện viên (nhóm + bạn cùng lớp) với nhiều điều kiện ánh sáng khác nhau. | Bổ sung kịch bản kiểm thử tự động API và kịch bản giả lập dữ liệu Import Excel. | QA | Chưa phát sinh |
| **R-12** | Chi phí & Thiết bị | Thiết bị phần cứng (Webcam HD, cảm biến vân tay) hư hỏng đột xuất gần ngày bảo vệ/quay Video Demo. | 2 | 4 | **8** | **Trung bình** | Kiểm tra thiết bị định kỳ, bảo quản phần cứng cẩn thận và quay sẵn Video Demo dự phòng ngay khi hệ thống E2E chạy ổn định (`1.4.2`). | Mượn/thuê thiết bị dự phòng tương đương (Webcam laptop + cảm biến vân tay dự phòng) và dùng Video Demo minh họa. | QA & Dev 2 | Chưa phát sinh |

---

## 3. Quy Trình Giám Sát & Cập Nhật Rủi Ro Định Kỳ

1. **Tần suất rà soát:** Hàng tuần (trong buổi họp tiến độ cuối tuần của nhóm) và trước mỗi mốc chuyển giai đoạn (Milestone).
2. **Dấu hiệu cảnh báo sớm (Triggers):**
   - Tỷ lệ nhận dạng sai thực tế (FAR/FRR) vượt ngưỡng cho phép khi thử nghiệm nội bộ.
   - Có Issue trên GitHub Project (`Quản lý nhiệm vụ`) bị kẹt ở trạng thái `In Progress` quá **5 ngày** hoặc chưa có người nhận.
3. **Cập nhật trạng thái:** QA (`Ngọ Thị Thu Hà`) cập nhật trực tiếp điểm `P`, `I` và trạng thái rủi ro vào bảng trên và báo cáo PM (`Nguyễn Gia Tăng`) để xử lý kịp thời.

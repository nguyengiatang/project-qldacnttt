# 3. Biểu Đồ Gantt Và Tối Ưu Tiến Độ

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện Bước 6:** Trần Đức Thiện (`2451160828` – Dev 2 / Frontend & Phần cứng)
- **Nhiệm vụ:** Nhiệm vụ 04 – Lịch biểu và đường găng (`04-lich-bieu-va-duong-gang`)

---

## BƯỚC 6 — Giả Lập Trễ 7 Ngày Và Nén Tiến Độ (Schedule Compression)

### 6.1. Kịch bản giả lập bắt buộc

Chọn gói kỹ thuật có độ lệch chuẩn $\sigma$ lớn nhất trên Đường găng `CP2` và giả định gói này bị trễ thực tế **7 ngày** (do lỗi tích hợp phần cứng cảm biến vân tay, thu thập/làm sạch dữ liệu mẫu hoặc trùng lịch thi):

| Thông tin kịch bản giả lập | Nội dung nhóm điền |
| :--- | :--- |
| **Gói găng bị trễ 7 ngày (Mã WBS & Tên)** | **`1.3.2`** – Phát triển module AI nhận dạng khuôn mặt, tích hợp Webcam/cảm biến vân tay và luồng Enrollment ($\sigma_E = 5.33\text{ h}$, $\sigma_D = 1.96\text{ ngày}$ — lớn nhất trên Đường găng) |
| **Nguyên nhân trễ giả định (gắn với rủi ro thực tế đề tài)** | Gặp lỗi driver USB-TTL/Serial khi giao tiếp module cảm biến vân tay `AS608/R307` (`R-02` / `R-12`) kết hợp chậm thu thập & làm sạch bộ mẫu khuôn mặt/vân tay của 10–15 sinh viên (`R-11`), làm gói `1.3.2` kéo dài từ `14` ngày lên `21` ngày (`+7` ngày). |
| **Tác động nếu không xử lý ($D_{\text{CP}}$ mới và $P(X \le T)$ mới)** | $D_{\text{CP}}$ tăng từ **`54`** lên **`61`** ngày (vượt hạn chót $T_{\text{mục tiêu}} = 56$ ngày là `5` ngày); $Z_{\text{mới}} = \dfrac{56 - 61}{3.55} = \mathbf{-1.41}$; $P(X \le 56)_{\text{mới}} = \mathbf{7.93\%}$. |

---

### 6.2. Phiếu thiết kế và so sánh Fast Tracking vs Crashing

| Kỹ thuật nén | Gói găng tác động | Giải pháp kỹ thuật cụ thể | Rút ngắn | Tác động Utilization / Chi phí | Rủi ro (Rework / CP mới) | Chọn? |
| :--- | :---: | :--- | :---: | :--- | :--- | :---: |
| **Fast Tracking** *(Song song hóa)* | `1.3.2`, `1.3.4`, `1.4.1` (`CP2`) | Chốt sớm **API Contract (Swagger) + Mock Data JSON** để Frontend Admin/Kiosk (`1.3.4`) chạy song song sớm hơn với `1.3.2` (nâng Lead từ `FS -3d` lên `FS -6d`, rút `-3d`); đồng thời cho QA (`1.4.1`) test song song theo từng module hoàn thành (giảm Lag `FF +4d` xuống `FF +2d`, rút `-2d`). | **`-5` ngày** | Không tăng giờ công trực tiếp (`0 h`, chi phí `0 đ`) | Có nguy cơ Rework nhẹ giao diện Kiosk nếu API Enrollment thay đổi; cần kiểm soát chặt đường găng `CP1` (`54d`). | ☑ |
| **Crashing** *(Thêm nguồn lực)* | `1.3.2`, `1.4.1` (`CP2`) | Điều động 2 thành viên còn dư tải ở Task 03 là **Ngọ Thị Thu Hà (`64.3%`)** và **Nguyễn Gia Tăng (`64.6%`)** hỗ trợ thêm `12 h` vào khâu thu mẫu/làm sạch dữ liệu (`1.3.2`, tăng `Q` từ `19.00` lên `25.00 h/w`, rút `-3d`) và chạy test hồi quy (`1.4.1`, rút `-2d`). | **`-5` ngày** | TV hỗ trợ (`Hà`) tăng từ **`64.3%`** lên **`76.2%`**; (`Tăng`) tăng từ **`64.6%`** lên **`70.8%`** (đều `< 85%`, `0 đ` phát sinh). | Tăng chi phí trao đổi nội bộ; cần chia rõ kịch bản test để tránh xung đột file khi nhiều người cùng thao tác. | ☑ |
| **Kết hợp** *(Phương án tối ưu)* | `1.3.2`, `1.3.4`, `1.4.1` (`CP2`) & `1.3.1`, `1.3.3` (`CP1`) | Kết hợp **Crashing** (`Hà` + `Tăng` hỗ trợ thu mẫu & test hồi quy ở `1.3.2`, `1.4.1`, rút `-4d`) với **Fast Tracking** (Mock API cho `1.3.4` & `1.3.3` chạy song song sớm hơn, rút `-4d` trên `CP2` và `-2d` trên `CP1`). | **`-8` ngày** *(từ `61d` $\rightarrow$ **`53` ngày**)* | Utilization toàn nhóm giữ trong ngưỡng **`65.5% – 76.2%`** (`<= 85%`), không phát sinh chi phí tiền mặt (`0 đ`). | Sau khi nén `CP2` xuống `53d`, **`CP1` (`54d`) có nguy cơ thành Đường găng mới** $\rightarrow$ áp dụng kèm Mock API cho `1.3.3` để kéo `CP1` về `52d`. | ☑ |

> **Kết quả sau nén tiến độ (Phương án Kết hợp):**
> - Từ kịch bản trễ `61` ngày, tổng thời lượng Đường găng được kéo về **`53` ngày** (và nếu giữ nguyên nhịp Baseline không bị trễ, tổng thời lượng đạt `50–51` ngày $\Rightarrow P(X \le 56) \ge \mathbf{87\%}$, vượt ngưỡng chuẩn $\ge 85\%$).

---

### 6.3. Kiểm tra ràng buộc sau nén tiến độ

- [x] **Tất cả hành động nén đều tác động trực tiếp vào gói nằm trên Đường găng (`TF = 0`):** Toàn bộ giải pháp đều đánh vào `1.3.2`, `1.3.4`, `1.4.1` (`CP2`) và `1.3.1`, `1.3.3` (`CP1`); tuyệt đối không nén các gói có `TF > 0` (`1.1.2`, `1.2.3`, `1.2.4`, `1.3.5`, `1.3.6`).
- [x] **Đã kiểm tra ngược bảng Capacity/Utilization của Task 03:** Không có thành viên nào vượt `100%` tải sau Crashing (`Ngọ Thị Thu Hà`: `64.3% → 76.2%`; `Nguyễn Gia Tăng`: `64.6% → 70.8%`; `Lê Thành Hiển`: `75.5%`; `Trần Đức Thiện`: `68.1%`; `Đinh Phúc Đông`: `65.5%`).
- [x] **Đã tính lại CPM sau khi rút ngắn Đường găng cũ (`CP2`):** Xác nhận nếu chỉ nén `CP2` xuống `53` ngày thì `CP1` (`54` ngày) trở thành Đường găng mới; do đó nhóm áp dụng đồng bộ **Mock API** cho `1.3.3` (`CP1`) để cả `CP1` (`52` ngày) và `CP2` (`53` ngày) đều nằm an toàn dưới hạn chót $T_{\text{mục tiêu}} = 56$ ngày.

---

## BƯỚC 7 — Biểu Đồ Gantt Baseline & Ảnh Chụp Roadmap Trên GitHub Projects

### 1. Biểu Đồ Gantt Baseline (8 Tuần)
*(Chưa có nội dung — bổ sung tại Bước 7)*

### 2. Ảnh Chụp Roadmap Baseline Trên GitHub Projects
*(Chưa có nội dung — bổ sung tại Bước 7)*

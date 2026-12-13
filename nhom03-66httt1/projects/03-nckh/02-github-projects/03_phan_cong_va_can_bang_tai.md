# 03 – PHÂN CÔNG VÀ CÂN BẰNG TẢI CÔNG VIỆC

- **Người thực hiện:** Ngọ Thị Thu Hà (`2451160770` – Kiểm thử & Rủi ro / QA)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Bài thực hành 02 (`[task02]`) – Ánh xạ phạm vi dự án NCKH vào GitHub Projects (`02-github-projects`)
- **Tài liệu đối chiếu:** `01_cau_hinh_github_project.md`, `02_bang_anh_xa_wbs_issues.md`, `danhsachnhom.md`

---

## (a) Bảng Thống Kê Tải Công Việc Theo Từng Thành Viên

*Ghi chú: Tổng Estimate toàn bộ 16 gói WBS trên bảng ánh xạ `02_bang_anh_xa_wbs_issues_3.md` là `353.0 h`. Vì nhiều Issue có từ 2–4 người cùng được gán trong `Assignees`, bảng dưới đây thể hiện số Issue được gán, danh sách Issue và tổng Estimate theo các Issue được gán.*

| STT | Họ và Tên | Mã SV | GitHub Username | Vai trò | Số Issue được gán (`Assignees`) | Danh sách mã Issue được gán | Tổng Estimate các Issue được gán | Tỷ trọng Estimate (%) *(trên `353.0 h`)* | Đánh giá mức độ cân bằng tải |
| :-: | :--- | :---: | :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | Nguyễn Gia Tăng | `2451160826` | `@nguyengiatang` | PM | 10 | `#15`, `#16`, `#13`, `#10`, `#11`, `#1`, `#3`, `#4`, `#8`, `#9` | `205.0 h` | `58.1%` | Rất cao — tham gia 10/16 Issue, trải dài từ GĐ 1 đến GĐ 4 |
| 2 | Đinh Phúc Đông | `2451160758` | `@dongphucdinh` | BA | 11 | `#15`, `#16`, `#13`, `#14`, `#10`, `#11`, `#1`, `#3`, `#4`, `#6`, `#9` | `217.0 h` | `61.5%` | Rất cao — tham gia 11/16 Issue, tập trung mạnh ở Khởi tạo, Thiết kế và Web/nghiệp vụ |
| 3 | Lê Thành Hiển | `2451160774` | `@Hle272` | Dev 1 | 10 | `#12`, `#13`, `#14`, `#1`, `#2`, `#4`, `#5`, `#6`, `#7`, `#8` | `223.0 h` | `63.2%` | Cao — gánh nhiều gói kỹ thuật lõi (CSDL, Backend, AI, phần cứng, Real-time/FAR-FRR) và tham gia kiểm thử/sửa lỗi `#7` |
| 4 | Trần Đức Thiện | `2451160828` | `@thien2451160828` | Dev 2 | 12 | `#12`, `#13`, `#14`, `#10`, `#11`, `#2`, `#3`, `#4`, `#6`, `#7`, `#8`, `#9` | `257.0 h` | `72.8%` | Cao nhất cả về số Issue (12/16 Issue) lẫn tổng giờ tham gia — trải rộng từ Local Dev/phần cứng, UI/Kiosk đến kiểm thử & bàn giao |
| 5 | Ngọ Thị Thu Hà | `2451160770` | `@nthuha06` | QA | 7 | `#16`, `#11`, `#2`, `#5`, `#7`, `#8`, `#9` | `159.0 h` | `45.0%` | Đã cập nhật đủ gói `1.4.1` (`#7` – `27.0 h`); tham gia 7/16 Issue, tập trung kiểm thử/QA & phối hợp các gói liên quan |
| — | **Tổng Estimate toàn dự án** | — | — | — | **16 Issues** | `#1`–`#16` | **`353.0 h`** | **`100%`** | Tổng cộng theo từng người lớn hơn `353.0 h` do nhiều Issue có từ 2–4 thành viên cùng được gán trong `Assignees` |

### Nhận xét và hướng cân bằng tải
- **Thực trạng phân bổ:** Khối lượng công việc dồn nhiều vào nhóm Dev/BA/PM và tập trung cao ở giai đoạn phát triển lõi & kiểm thử/triển khai.
- **Đề xuất cân bằng tải:** Chốt rõ người chịu trách nhiệm chính (`R` chính) trên từng Issue thay vì gán dàn trải nhiều người, đồng thời rà soát lại mốc `Start Date` / `Target Date` và mức ưu tiên `Should-have` / `Could-have` nếu phát sinh quá tải ở giai đoạn cao điểm.

---

## (b) Báo Cáo Kết Quả Mô Phỏng Vòng Đời Issue (`#10` và `#11`)

### 1. Issue `#10` — Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên (`1.2.3`)
- **Link Issue:** `https://github.com/nguyengiatang/project-qldacnttt/issues/10`
- **Gói WBS liên quan:** `1.2.3` (`GĐ 2: Thiết kế kiến trúc, CSDL & giao diện`)
- **Assignee (`R`):** `@dongphucdinh`, `@nguyengiatang`, `@thien2451160828` | **Accountable (`A`):** `@nguyengiatang`
- **SHA Commit tham chiếu:** `[Điền mã SHA commit thực tế trên nhánh nhom03-66httt1]`
- **Diễn biến 4 bước vòng đời:**
  1. **Nhận việc (`To Do` -> `In Progress`):** Chuyển trạng thái Issue `#10` sang `In Progress` và bình luận xác nhận thời điểm bắt đầu thực hiện.
  2. **Liên kết Commit (`Refs #10`):** Thực hiện commit trên nhánh `nhom03-66httt1` có gắn `(Refs #10)` (`[Điền thông điệp commit thực tế]`).
  3. **Kiểm duyệt (`In Review`):** Chuyển Issue sang `In Review`, đính kèm link tệp/commit; người giữ vai trò `A` kiểm tra đối chiếu checklist Acceptance Criteria (`- [x]`) và bình luận phê duyệt.
  4. **Đóng hoàn tất (`Done`):** Chuyển trạng thái sang `Done` và đóng Issue (`Closed`) khi đạt đủ tiêu chí nghiệm thu.

### 2. Issue `#11` — Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk (`1.2.4`)
- **Link Issue:** `https://github.com/nguyengiatang/project-qldacnttt/issues/11`
- **Gói WBS liên quan:** `1.2.4` (`GĐ 2: Thiết kế kiến trúc, CSDL & giao diện`)
- **Assignee (`R`):** `@dongphucdinh`, `@nguyengiatang`, `@nthuha06`, `@thien2451160828` | **Accountable (`A`):** `@nguyengiatang`
- **SHA Commit tham chiếu:** `[Điền mã SHA commit thực tế trên nhánh nhom03-66httt1]`
- **Diễn biến 4 bước vòng đời:**
  1. **Nhận việc (`To Do` -> `In Progress`):** Chuyển trạng thái Issue `#11` sang `In Progress` và bình luận xác nhận thời điểm bắt đầu thực hiện.
  2. **Liên kết Commit (`Refs #11`):** Thực hiện commit trên nhánh `nhom03-66httt1` có gắn `(Refs #11)` (`[Điền thông điệp commit thực tế]`).
  3. **Kiểm duyệt (`In Review`):** Chuyển Issue sang `In Review`, đính kèm link tệp/commit; người giữ vai trò `A` kiểm tra đối chiếu checklist Acceptance Criteria (`- [x]`) và bình luận phê duyệt.
  4. **Đóng hoàn tất (`Done`):** Chuyển trạng thái sang `Done` và đóng Issue (`Closed`) khi đạt đủ tiêu chí nghiệm thu.

---

## (c) Báo Cáo Xử Lý Tình Huống Change Request `[CR-01]` (Issue `#17`)

- **Tiêu đề Issue:** `[CR-01] [Điền tên yêu cầu thay đổi phát sinh trên Issue #17]`
- **Link Issue:** `https://github.com/nguyengiatang/project-qldacnttt/issues/17`
- **Nhãn áp dụng:** `type:change-request` `[và out-of-scope nếu từ chối đưa vào giai đoạn hiện tại]`
- **1. Nguồn phát sinh & mô tả yêu cầu mới:** `[Điền nguồn đề xuất và mô tả chi tiết yêu cầu thay đổi phát sinh]`
- **2. Phân tích tác động (Phạm vi / WBS – Tiến độ – Nhân lực):**
  - **Phạm vi & WBS:** `[Đánh giá xem yêu cầu có thuộc Out-of-scope / Won't-have / Scope Creep hoặc gói WBS nào bị ảnh hưởng]`
  - **Tiến độ & Nhân lực:** `[Ước lượng giờ công phát sinh, ảnh hưởng tới Milestone, Start/Target Date và tải công việc của nhóm]`
- **3. Đề xuất phương án xử lý:** `[Nêu phương án từ chối / đưa vào backlog giai đoạn sau hoặc phương án chấp nhận kèm điều chỉnh Estimate/Target Date]`
- **4. Quyết định phê duyệt của nhóm trưởng / PM:** `[Ghi rõ quyết định phê duyệt (Chấp nhận / Từ chối - Close as not planned), lý do và cập nhật áp dụng]`
```[cite: 14]


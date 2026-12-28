# 03 – PHÂN CÔNG VÀ CÂN BẰNG TẢI CÔNG VIỆC

- **Người thực hiện:** Ngọ Thị Thu Hà (`2451160770` – Kiểm thử & Rủi ro / QA)
- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`)
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Bài thực hành 02 (`[task02]`) – Ánh xạ phạm vi dự án NCKH vào GitHub Projects (`02-github-projects`)
- **Tài liệu đối chiếu:** `01_cau_hinh_github_project.md`, `02_bang_anh_xa_wbs_issues.md`, `danhsachnhom.md`

---

## (a) Bảng Thống Kê Tải Công Việc Theo Từng Thành Viên

*Ghi chú: Tổng Estimate toàn bộ 16 gói WBS trên bảng ánh xạ `02_bang_anh_xa_wbs_issues.md` là **`326.0 h`**. Vì nhiều Issue có từ 2–4 người cùng được gán trong `Assignees`, bảng dưới đây thể hiện số Issue được gán, danh sách Issue và tổng Estimate theo các Issue được gán.*

| STT | Họ và Tên | Mã SV | GitHub Username | Vai trò | Số Issue được gán (`Assignees`) | Danh sách mã Issue được gán | Tổng Estimate các Issue được gán | Tỷ trọng Estimate (%) *(trên `326.0 h`)* | Đánh giá mức độ cân bằng tải |
| :-: | :--- | :---: | :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | Nguyễn Gia Tăng | `2451160826` | `@nguyengiatang` | PM | 10 | `#15`, `#16`, `#13`, `#10`, `#11`, `#1`, `#3`, `#4`, `#8`, `#9` | `207.0 h` | `63.5%` | Cao — tham gia 10/16 Issue, trải dài từ GĐ 1 đến GĐ 4 với vai trò điều phối & phê duyệt |
| 2 | Đinh Phúc Đông | `2451160758` | `@dongphucdinh` | BA | 11 | `#15`, `#16`, `#13`, `#14`, `#10`, `#11`, `#1`, `#3`, `#4`, `#6`, `#9` | `210.0 h` | `64.4%` | Cao — tham gia 11/16 Issue, tập trung mạnh ở Khởi tạo, Thiết kế và Web/nghiệp vụ |
| 3 | Lê Thành Hiển | `2451160774` | `@Hle272` | Dev 1 | 10 | `#12`, `#13`, `#14`, `#1`, `#2`, `#4`, `#5`, `#6`, `#7`, `#8` | `216.0 h` | `66.3%` | Cao — gánh nhiều gói kỹ thuật lõi (CSDL, Backend, AI, phần cứng, Real-time/FAR-FRR) và tham gia kiểm thử/sửa lỗi `#7` |
| 4 | Trần Đức Thiện | `2451160828` | `@thien2451160828` | Dev 2 | 12 | `#12`, `#13`, `#14`, `#10`, `#11`, `#2`, `#3`, `#4`, `#6`, `#7`, `#8`, `#9` | `248.0 h` | `76.1%` | Cao nhất cả về số Issue (12/16 Issue) lẫn tổng giờ tham gia — trải rộng từ Local Dev/phần cứng, UI/Kiosk đến kiểm thử & bàn giao |
| 5 | Ngọ Thị Thu Hà | `2451160770` | `@nthuha06` | QA | 7 | `#16`, `#11`, `#2`, `#5`, `#7`, `#8`, `#9` | `158.0 h` | `48.5%` | Cân đối — phụ trách chính gói `1.4.1` (`#7` – `27.0 h`); tham gia 7/16 Issue, tập trung kiểm thử/QA & phối hợp các gói liên quan |
| — | **Tổng Estimate toàn dự án** | — | — | — | **16 Issues** | `#1`–`#16` | **`326.0 h`** | **`100%`** | Tổng cộng theo từng người lớn hơn `326.0 h` do nhiều Issue có từ 2–4 thành viên cùng được gán trong `Assignees` |

### Nhận xét và hướng cân bằng tải
- **Thực trạng phân bổ:** Khối lượng công việc dồn nhiều vào nhóm Dev/BA/PM và tập trung cao ở giai đoạn phát triển lõi & kiểm thử/triển khai.
- **Đề xuất cân bằng tải:** Chốt rõ người chịu trách nhiệm chính (`R` chính) trên từng Issue thay vì gán dàn trải nhiều người, tách giờ thực thi chi tiết từng thành viên tại Bài thực hành 03 (`03-uoc-luong-nguon-luc`), đồng thời rà soát lại mốc `Start Date` / `Target Date` và mức ưu tiên `Should-have` / `Could-have` nếu phát sinh quá tải ở giai đoạn cao điểm.

---

## (b) Báo Cáo Kết Quả Mô Phỏng Vòng Đời Issue (`#10` và `#11`)

### 1. Issue `#10` — Thiết kế luồng & giao diện Web cho Sinh viên và Giảng viên (`1.2.3`)
- **Link Issue:** https://github.com/nguyengiatang/project-qldacnttt/issues/10
- **Gói WBS liên quan:** `1.2.3` (`GĐ 2: Thiết kế kiến trúc, CSDL & giao diện`)
- **Assignee (`R`):** `@dongphucdinh`, `@nguyengiatang`, `@thien2451160828` | **Accountable (`A`):** `@nguyengiatang`
- **SHA Commit tham chiếu:** [`174e775`](https://github.com/nguyengiatang/project-qldacnttt/commit/174e7755ba8f5bd3128761f84e8fa031170733cf) (`174e7755ba8f5bd3128761f84e8fa031170733cf`, ngày `2026-12-12`)
- **Diễn biến 4 bước vòng đời:**
  1. **Nhận việc (`To Do` → `In Progress`):** Lúc `22:20` ngày `12/12/2026`, `@thien2451160828` bình luận nhận việc trên Issue `#10` (`WBS 1.2.3`), tiếp đó `@dongphucdinh` xác nhận nhận việc lúc `22:33` và chuyển Issue sang cột `In Progress`.
  2. **Liên kết Commit (`Refs #10`):** Thực hiện commit [`174e775`](https://github.com/nguyengiatang/project-qldacnttt/commit/174e7755ba8f5bd3128761f84e8fa031170733cf) trên nhánh `nhom03-66httt1` với thông điệp `docs(nhom03-66httt1): [task02] thiet ke luong giao dien Web SV va GV WBS-1.2.3 (Refs #10)`, bàn giao tệp `nhom03-66httt1/src/frontend/docs/01_luong_giao_dien_sv_gv.md`.
  3. **Kiểm duyệt (`In Review`):** Lúc `22:43` ngày `12/12/2026`, `@dongphucdinh` chuyển Issue sang `In Review`, đính kèm link tệp bàn giao & commit `174e775`; đối chiếu đủ 2/2 tiêu chí nghiệm thu (`- [x]`) và bình luận phê duyệt đạt yêu cầu lúc `22:44`.
  4. **Đóng hoàn tất (`Done`):** Chuyển trạng thái sang `Done` và đóng Issue `#10` (`Closed as completed`) lúc `22:44` ngày `12/12/2026`.

### 2. Issue `#11` — Thiết kế luồng & giao diện Admin / Giáo vụ và Trạm điểm danh Kiosk (`1.2.4`)
- **Link Issue:** https://github.com/nguyengiatang/project-qldacnttt/issues/11
- **Gói WBS liên quan:** `1.2.4` (`GĐ 2: Thiết kế kiến trúc, CSDL & giao diện`)
- **Assignee (`R`):** `@dongphucdinh`, `@nguyengiatang`, `@nthuha06`, `@thien2451160828` | **Accountable (`A`):** `@nguyengiatang`
- **SHA Commit tham chiếu:** [`7c3175a`](https://github.com/nguyengiatang/project-qldacnttt/commit/7c3175a45786757112cee6d40049db866df0df5c) (`7c3175a45786757112cee6d40049db866df0df5c`, ngày `2026-12-12`)
- **Diễn biến 4 bước vòng đời:**
  1. **Nhận việc (`To Do` → `In Progress`):** Lúc `22:21` ngày `12/12/2026`, `@thien2451160828` bình luận nhận việc trên Issue `#11` (`WBS 1.2.4`), tiếp đó `@dongphucdinh` xác nhận nhận việc lúc `22:33` và chuyển Issue sang cột `In Progress`.
  2. **Liên kết Commit (`Refs #11`):** Thực hiện commit [`7c3175a`](https://github.com/nguyengiatang/project-qldacnttt/commit/7c3175a45786757112cee6d40049db866df0df5c) trên nhánh `nhom03-66httt1` với thông điệp `docs(nhom03-66httt1): [task02] thiet ke luong giao dien Admin va Kiosk WBS-1.2.4 (Refs #11)`, bàn giao tệp `nhom03-66httt1/src/frontend/docs/02_luong_giao_dien_admin_kiosk.md`.
  3. **Kiểm duyệt (`In Review`):** Lúc `22:45` ngày `12/12/2026`, `@dongphucdinh` chuyển Issue sang `In Review`, đính kèm link tệp bàn giao & commit `7c3175a`; đối chiếu đủ 2/2 tiêu chí nghiệm thu (`- [x]`) và bình luận phê duyệt đạt yêu cầu lúc `22:46`.
  4. **Đóng hoàn tất (`Done`):** Chuyển trạng thái sang `Done` và đóng Issue `#11` (`Closed as completed`) lúc `22:46` ngày `12/12/2026`.

---

## (c) Báo Cáo Xử Lý Tình Huống Change Request `[CR-01]` (Issue `#17`)

- **Tiêu đề Issue:** `[CR-01] Tích hợp đồng bộ dữ liệu hai chiều trực tiếp với hệ thống quản lý đào tạo/tín chỉ của nhà trường`
- **Link Issue:** https://github.com/nguyengiatang/project-qldacnttt/issues/17
- **Người tạo:** `@Hle272` (`2026-12-12`) | **Assignees xử lý:** `@dongphucdinh` (BA), `@nguyengiatang` (PM)
- **Nhãn áp dụng:** `type:change-request`, `out-of-scope`
- **1. Nguồn phát sinh & mô tả yêu cầu mới:**
  - Phát sinh trong buổi rà soát thiết kế Giai đoạn 2 (liên quan gói `1.2.1` – `#13` và `1.3.1` – `#1`), đề xuất xây dựng thêm module kết nối API đồng bộ hai chiều thời gian thực với hệ thống quản lý đào tạo/tín chỉ của nhà trường để tự động kéo danh sách sinh viên, thời khóa biểu và đẩy ngược điểm chuyên cần, thay cho cơ chế Import/Export Excel/CSV.
- **2. Phân tích tác động (Phạm vi / WBS – Tiến độ – Nhân lực):**
  - **Phạm vi & WBS:** Chạm trực tiếp danh mục **Out-of-scope (`Won't-have`)** trong `02_tuyen_bo_pham_vi.md` và rủi ro **Scope Creep (`R-07`)**; buộc phải thêm gói mới (dự kiến `1.3.7`), sửa CSDL (`1.2.2` – `#14`), Backend (`1.3.1` – `#1`) và kiểm thử (`1.4.1` – `#7`, `1.4.2` – `#8`). Ngoài ra nhóm sinh viên không có quyền truy cập API chính thức hay khóa xác thực của nhà trường.
  - **Tiến độ & Nhân lực:** Phát sinh ước tính **`40–55 h`**, làm trễ Giai đoạn 3 khoảng **1.5–2 tuần** và đe dọa trực tiếp hạn cuối `2027-01-24`. Nếu nhận thêm, tải của **Dev 1 (`@Hle272`)** và **QA (`@nthuha06`)** vượt ngưỡng quá tải (`> 100%`), ảnh hưởng chất lượng các tính năng cốt lõi `Must-have`.
- **3. Đề xuất phương án xử lý:**
  - **Phương án 1 (Khuyến nghị):** Từ chối đưa vào giai đoạn hiện tại; giữ nguyên giải pháp **Import Excel/CSV** (`1.3.1`) và **Export Excel/PDF**, chuẩn hóa mẫu cột dữ liệu và đưa yêu cầu tích hợp API vào định hướng mở rộng giai đoạn sau (Phase 2).
  - **Phương án 2 (Không khuyến nghị):** Xin GVHD đổi Scope Baseline, cắt toàn bộ `Should-have` (`1.3.5`) & `Could-have` (`1.3.6`) và gia hạn thêm 2 tuần, dùng Mock Server thay thế.
- **4. Quyết định phê duyệt của nhóm trưởng / PM:**
  - **PM (`@nguyengiatang`) phê duyệt Phương án 1 — TỪ CHỐI (`Rejected – Out-of-scope`)**: Gắn nhãn `out-of-scope`, ghi nhận lý do chính thức trong phần bình luận và đóng Issue `#17` với trạng thái **`Closed as not planned`** ngày `2026-12-12`. Giữ nguyên 16 gói WBS baseline (`326.0 h`).


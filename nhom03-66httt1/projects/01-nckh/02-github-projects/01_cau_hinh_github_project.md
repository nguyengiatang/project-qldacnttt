# 01. Cấu Hình GitHub Project, Milestones, Labels, Custom Fields & Issue Template Chuẩn

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện:** Nguyễn Gia Tăng (`2451160826` – Nhóm trưởng / PM)
- **Nhiệm vụ:** Bài thực hành 02 (`[task02]`) – Ánh xạ phạm vi dự án vào GitHub Projects (`02-github-projects`)
- **Tài liệu đối chiếu:**
  - [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)


---

## 1. Đường Dẫn Truy Cập GitHub Project (Public) & Kho Fork Nhóm

| Hạng mục | Đường dẫn trực tiếp (URL) | Quyền truy cập & Mô tả |
| :--- | :--- | :--- |
| **GitHub Project (Public)** | https://github.com/users/nguyengiatang/projects/5 | **Public** *(Chế độ công khai, có biểu tượng toàn cầu)* — Tên Project: **`[QLDACNTT] nhom3-66httt1 - Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay`** *(tên khởi tạo TH2: `Quản lý nhiệm vụ`)* |
| **Tab Issues của kho Fork** | https://github.com/nguyengiatang/project-qldacnttt/issues | Kho Fork nhóm `nhom03-66httt1` — Snapshot hoàn tất TH2: `12 Open` + `4 Closed` (`#15`, `#16`, `#10`, `#11`) cho 16 gói WBS *(kèm `#17` CR-01 Closed as not planned)* |
| **Tất cả 16 Issues (Open + Closed)** | https://github.com/nguyengiatang/project-qldacnttt/issues?q=is%3Aissue | Bộ lọc hiển thị trọn vẹn **16/16 Issues (`#1`–`#16`)** khớp 1-1 với WBS Cấp 3 |
| **Tab Milestones của kho Fork** | https://github.com/nguyengiatang/project-qldacnttt/milestones | Quản lý **4 Milestones** tương ứng 4 giai đoạn triển khai (`GĐ 1`–`GĐ 4`) |
| **Tab Labels của kho Fork** | https://github.com/nguyengiatang/project-qldacnttt/labels | Quản lý **11 Labels chuẩn** (3 nhóm: `type:*`, `priority:*`, `blocked`/`out-of-scope`) |
| **View 1 — Table (Danh mục WBS)** | https://github.com/users/nguyengiatang/projects/5/views/2 | Đủ 9 cột (`Title`, `Assignees`, `Status`, `Estimate`, `Start Date`, `Target Date`, `Milestone`, `Priority`, `Labels`), `Group by: Milestone` |
| **View 2 — Board (Bảng Kanban)** | https://github.com/users/nguyengiatang/projects/5/views/1 | Chế độ Kanban 5 cột theo `Status`: `Backlog`, `To Do`, `In Progress`, `In Review`, `Done` |
| **View 3 — Roadmap (Biểu đồ tiến độ)** | https://github.com/users/nguyengiatang/projects/5/views/4 | Chế độ lộ trình thời gian theo cặp `Start Date` → `Target Date` (khung 8 tuần) |

### Danh sách 5 thành viên (Collaborators) trên Repository & Project `#5`

| STT | Họ và Tên | Mã Sinh Viên | GitHub Username | Vai trò trong dự án |
| :-: | :--- | :-: | :---: | :--- |
| 1 | Nguyễn Gia Tăng | `2451160826` | `@nguyengiatang` | Nhóm trưởng (`PM`) — Chủ sở hữu kho Fork & Project `#5` |
| 2 | Đinh Phúc Đông | `2451160758` | `@dongphucdinh` | Phân tích nghiệp vụ (`BA`) & Thiết kế UI/UX |
| 3 | Lê Thành Hiển | `2451160774` | `@Hle272` | Lập trình viên (`Dev 1` – Kiến trúc, CSDL, Backend & AI) |
| 4 | Trần Đức Thiện | `2451160828` | `@thien2451160828` | Lập trình viên (`Dev 2` – Frontend Web/Kiosk & Phần cứng) |
| 5 | Ngọ Thị Thu Hà | `2451160770` | `@nthuha06` | Kiểm thử & Quản lý rủi ro (`QA`) |

---

## 2. Bảng Danh Sách Milestones (Kèm Due Date)

Toàn bộ **16 Issues (`#1`–`#16`)** đã được gắn đầy đủ vào **4 Milestones** trên kho Fork (`https://github.com/nguyengiatang/project-qldacnttt/milestones`):

| STT | Tên Milestone | URL Milestone | Hạn hoàn thành (Due Date) | Mô tả phạm vi & đầu ra chính | Các Issues gắn kèm | Tiến độ hiện tại |
| :-: | :--- | :---: | :---: | :--- | :--- | :---: |
| **1** | **GĐ 1: Khởi tạo & xác lập phạm vi** | [`/milestone/1`](https://github.com/nguyengiatang/project-qldacnttt/milestone/1) | **`2026-12-10`** | Nhánh WBS `1.1` (`1.1.1`–`1.1.3`): Khởi tạo hồ sơ dự án, chốt Scope Baseline, WBS/RACI/Rủi ro, thiết lập Local Dev và phần cứng Kiosk (`43.0 h`). | `#15` *(Closed)*, `#16` *(Closed)*, `#12` *(Open)* | `2 closed / 1 open` (**66%**) |
| **2** | **GĐ 2: Thiết kế kiến trúc, CSDL & giao diện** | [`/milestone/2`](https://github.com/nguyengiatang/project-qldacnttt/milestone/2) | **`2026-12-20`** | Nhánh WBS `1.2` (`1.2.1`–`1.2.4`): Thiết kế kiến trúc Client–Server + Edge, đặc tả RESTful API, CSDL MySQL/PostgreSQL và Wireframe/UI cho 4 phân hệ (`57.0 h`). | `#13`, `#14`, `#10` *(Closed)*, `#11` *(Closed)* | `2 closed / 2 open` (**50%**) |
| **3** | **GĐ 3: Xây dựng Core AI, phần cứng & MVP** | [`/milestone/3`](https://github.com/nguyengiatang/project-qldacnttt/milestone/3) | **`2027-01-10`** | Nhánh WBS `1.3` (`1.3.1`–`1.3.6`): Backend JWT/RBAC, AI nhận dạng khuôn mặt, cảm biến vân tay AS608/R307, Web Portal, Kiosk xác thực kép & 2 gói mở rộng (`154.0 h`). | `#1`, `#2`, `#3`, `#4`, `#5`, `#6` | `0 closed / 6 open` (`0%`) |
| **4** | **GĐ 4: Kiểm thử, triển khai & bàn giao** | [`/milestone/4`](https://github.com/nguyengiatang/project-qldacnttt/milestone/4) | **`2027-01-24`** | Nhánh WBS `1.4` (`1.4.1`–`1.4.3`): Kiểm thử chức năng/API/sinh trắc, tích hợp E2E, triển khai VPS/HTTPS, hoàn thiện báo cáo, Slide, Video Demo & PR nộp bài (`72.0 h`). | `#7`, `#8`, `#9` | `0 closed / 3 open` (`0%`) |

> [!NOTE]
> Bảng trên ghi nhận trạng thái khởi tạo tại **Bài thực hành 02**. Các mốc `Due Date` Milestone và nhãn phân loại sau đó đã được cập nhật đồng bộ theo **Schedule Baseline (CPM)** tại Bài thực hành 04 (`M1: 2026-12-12`, `M2: 2026-12-23`, `M3: 2027-01-13`, `M4: 2027-01-22`, bổ sung nhãn `critical-path`) và bổ sung `M_FINAL` (`2027-01-12`) cùng 3 nhãn cuối kỳ (`final-project`, `risk:high`, `quality-gate`) ở Đồ án cuối kỳ.

---

## 3. Danh Sách Nhãn Phân Loại Chuẩn (11 Labels – 3 Nhóm)

Nhóm thiết lập bộ **11 Labels chuẩn** trên `https://github.com/nguyengiatang/project-qldacnttt/labels` chia thành 3 nhóm và gắn đồng bộ cho cả 16/16 Issues:

| Nhóm nhãn | Tên Label | Mã màu | Số Issues | Ý nghĩa & Quy tắc gắn nhãn |
| :--- | :--- | :---: | :---: | :--- |
| **Loại công việc (6 nhãn)** | `type:research` | `#5319E7` | 3 | Nghiên cứu công nghệ AI, mô hình nhận dạng & thử nghiệm phần cứng (`#12`, `#2`, `#5`) |
| | `type:docs` | `#0075CA` | 4 | Hồ sơ QLDA, đặc tả SRS/API, báo cáo tổng kết & Slide (`#15`, `#16`, `#13`, `#9`) |
| | `type:design` | `#7057FF` | 4 | Thiết kế kiến trúc, CSDL (ERD/SQL) & giao diện UI/UX (`#13`, `#14`, `#10`, `#11`) |
| | `type:dev` | `#0E8A16` | 8 | Lập trình Backend, Frontend, AI, tích hợp phần cứng & triển khai (`#12`, `#1`–`#6`, `#8`) |
| | `type:test` | `#D4A72C` | 2 | Lập Test Plan/Case, kiểm thử chức năng, E2E & đo FAR/FRR (`#7`, `#8`) |
| | `type:change-request` | `#D93F0B` | 0 | Yêu cầu thay đổi phạm vi/kỹ thuật (`CR`) theo quy trình 5 bước |
| **Mức độ ưu tiên (3 nhãn)** | `priority:high` | `#B60205` | 14 | Ưu tiên cao (`Must-have` / Đường găng tiến độ: `#1`–`#4`, `#7`–`#16`) |
| | `priority:medium` | `#FBCA04` | 1 | Ưu tiên trung bình (`Should-have`: `#5`) |
| | `priority:low` | `#C2E0C6` | 1 | Ưu tiên thấp (`Could-have`: `#6`) |
| **Trạng thái / Phạm vi (2 nhãn)** | `blocked` | `#E11D48` | 0 | Công việc đang bị tắc nghẽn do phụ thuộc kỹ thuật, phần cứng hoặc rủi ro |
| | `out-of-scope` | `#6A737D` | 0 | Hạng mục nằm ngoài phạm vi dự án (`Won't-have` / Chống Scope Creep) |

---

## 4. Cấu Hình Các Trường Dữ Liệu (Built-in & Custom Fields)

### 4.1. Các trường mặc định được kích hoạt (Built-in Fields)

| Tên trường | Kiểu dữ liệu | Cấu hình cụ thể trên Project `#5` |
| :--- | :---: | :--- |
| **Title** | Text | Quy chuẩn đặt tên: `[Mã WBS] Tên gói công việc` (sắp xếp tăng dần `1.1.1` → `1.4.3`) |
| **Assignees** | Users | Gán trực tiếp tài khoản GitHub của các thành viên phụ trách sau cân bằng tải |
| **Status** | Single select | Gồm **5 cột trạng thái**: `Backlog` → `To Do` → `In Progress` → `In Review` → `Done` |
| **Milestone** | Milestone | Liên kết 4 Milestones của kho Fork (`GĐ 1` → `GĐ 4`), dùng làm tiêu chí **`Group by: Milestone`** trên `View 1 - Table` |
| **Labels** | Labels | Hiển thị bộ 11 Labels chuẩn gắn trên từng Issue |

### 4.2. Các trường tùy chỉnh đã tạo mới (4 Custom Fields)

| STT | Tên Custom Field | Kiểu dữ liệu | Đơn vị / Giá trị | Mục đích & Giá trị áp dụng trên Project `#5` |
| :-: | :--- | :---: | :---: | :--- |
| **1** | **`Priority`** | `Single select` | `High`, `Medium`, `Low` | Mức ưu tiên theo MoSCoW (`High`: 14 gói Must-have, `Medium`: `#5`, `Low`: `#6`) |
| **2** | **`Estimate`** | `Number` | Giờ công (`h`) | Ghi nhận thời gian kỳ vọng PERT `E` từ Nhiệm vụ 03 cho từng gói (`12`–`36 h`, tổng 16 gói = **`326.0 h`**) |
| **3** | **`Start Date`** | `Date` | `YYYY-MM-DD` | Ngày bắt đầu triển khai sau Resource Leveling & Early QA (sớm nhất: `2026-11-30`) |
| **4** | **`Target Date`** | `Date` | `YYYY-MM-DD` | Hạn hoàn thành dự kiến từng gói trong khung 8 tuần (muộn nhất: `2027-01-24`) |

---

## 5. Nội Dung Issue Template Chuẩn Của Nhóm

Để đảm bảo mọi Issue khởi tạo trên kho `nguyengiatang/project-qldacnttt` đều thống nhất, dễ kiểm tra tiến độ và nghiệm thu, nhóm áp dụng **02 mẫu Issue Template chuẩn** dưới đây:

### 5.1. Mẫu Issue chuẩn cho Gói công việc WBS (`Work Package Template`)

```markdown
---
name: "[WBS] Gói công việc dự án"
about: "Tạo Issue ánh xạ 1-1 từ gói công việc WBS Cấp 3"
title: "[1.x.y] <Tên gói công việc theo WBS>"
labels: ["type:dev", "priority:high"]
---

## 1. Thông Tin Định Danh WBS
- **Mã WBS:** `1.x.y`
- **Giai đoạn / Milestone:** `GĐ x: ...`
- **Mức ưu tiên MoSCoW:** `Must-have` / `Should-have` / `Could-have`
- **Ước lượng PERT (`Estimate`):** `xx.0 giờ công`
- **Thời gian dự kiến:** `YYYY-MM-DD` → `YYYY-MM-DD`
- **Phân công thực hiện:** Chủ trì `@...` | Phối hợp `@...`

## 2. Mô Tả Phạm Vi & Mục Tiêu Công Việc
*(Mô tả rõ đầu việc cần thực hiện theo Từ điển WBS, nêu rõ ranh giới không vượt sang Out-of-Scope.)*

## 3. Danh Mục Đầu Việc Con (Task Checklist)
- [ ] Công việc con 1 (người phụ trách + thời lượng dự kiến)
- [ ] Công việc con 2
- [ ] Tự kiểm tra chéo (Peer Review) và đẩy commit lên nhánh `nhom03-66httt1`

## 4. Sản Phẩm Bàn Giao (Deliverables)
- Đường dẫn tệp tài liệu / mã nguồn trong `nhom03-66httt1/...`

## 5. Tiêu Chí Nghiệm Thu (Definition of Done)
- [ ] Hoàn thành 100% các đầu mục trong Checklist.
- [ ] Tuân thủ quy chuẩn Git (nhánh `nhom03-66httt1`, commit đúng định dạng `[taskXX]`, không tệp rác).
- [ ] Đã qua kiểm tra chéo (`In Review`) bởi PM / BA / QA trước khi chuyển sang `Done` và đóng Issue.

## 6. Rủi Ro Liên Quan (Risk Register)
- Mã rủi ro liên quan (nếu có): `R-xx` — Biện pháp theo dõi.
```

### 5.2. Mẫu Issue chuẩn cho Yêu cầu thay đổi phạm vi (`Change Request – CR Template`)

```markdown
---
name: "[CR] Yêu cầu thay đổi phạm vi / kỹ thuật"
about: "Đề xuất thay đổi theo quy trình 5 bước trong 04_raci_va_kiem_soat_pham_vi.md"
title: "[CR-xx] <Mô tả ngắn gọn thay đổi đề xuất>"
labels: ["type:change-request"]
---

## 1. Thông Tin Đề Xuất
- **Mã CR:** `CR-xx` | **Ngày đề xuất:** `YYYY-MM-DD` | **Người đề xuất:** `@...`
- **Issues / Gói WBS bị ảnh hưởng:** `#...` (`1.x.y`)
- **Lý do & Nội dung thay đổi:** *(Mô tả cụ thể vấn đề phát sinh và phương án điều chỉnh)*

## 2. Đánh Giá Tác Động (BA, Dev, QA)
- **Phạm vi (In/Out-of-Scope):** Không vượt / Có tác động tới Out-of-Scope?
- **Tiến độ & Giờ công (`Estimate`):** Tăng/giảm bao nhiêu giờ?
- **Chi phí & Rủi ro:** Ảnh hưởng ngân sách hay `Risk Register` (`R-xx`) không?

## 3. Phê Duyệt & Cập Nhật Baseline
- **Quyết định:** [ ] Chấp thuận  |  [ ] Từ chối  |  [ ] Xin ý kiến GVHD
- **Người phê duyệt:** `@nguyengiatang` (PM)
- **Tài liệu / Issue cần cập nhật:** ...
```

---

## 6. Ảnh Chụp Màn Hình Minh Chứng Các Chế Độ Xem (`images/`)

### 6.1. `View 1 - Table` (Danh mục WBS đủ 9 cột, `Group by: Milestone`)
![View 1 - Table](./images/table_view.png)

### 6.2. `View 2 - Board` (Bảng Kanban 5 cột theo `Status`)
![View 2 - Board](./images/board_view.png)

### 6.3. `View 3 - Roadmap` (Biểu đồ tiến độ 8 tuần theo `Start Date` → `Target Date`)
![View 3 - Roadmap](./images/roadmap_view.png)

### 6.4. Mẫu Issue đã Review / Xử lý thay đổi (`issue_review_sample.png`)
![Ảnh chụp 01 Issue đã review hoặc CR-01](./images/issue_review_sample.png)

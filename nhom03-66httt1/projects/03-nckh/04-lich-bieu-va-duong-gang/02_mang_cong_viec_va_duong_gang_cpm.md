# 2. Mạng Công Việc Và Đường Găng (CPM)

- **Nhóm thực hiện:** `nhom03-66httt1` — **Lớp học phần:** `66HTTT1`
- **Đề tài NCKH:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện:** Đinh Phúc Đông (`2451160758` – BA & UI/UX)
- **Nhiệm vụ:** Bài thực hành 04 – Lịch biểu và đường găng (`04-lich-bieu-va-duong-gang`) — Tổng hợp **Bước 3** và **Bước 4**
- **Tài liệu đối chiếu:**
  - [01_quan_he_phu_thuoc_va_thoi_luong.md](./01_quan_he_phu_thuoc_va_thoi_luong.md) (Thời lượng `D` ngày lịch, `28` quan hệ phụ thuộc PDM, mạng DAG 16 nút)
  - `T_mục tiêu = 56` ngày lịch (`2026-11-30` → `2027-01-24`)

---

## BƯỚC 3 — Tính Toán CPM: Duyệt Xuôi, Duyệt Ngược Và Float

### 3.1. Công thức và quy ước tính toán PDM/CPM
Sử dụng đơn vị **NGÀY LỊCH** (mốc khởi đầu `Ngày 0 = 2026-11-30`). Với mỗi cạnh phụ thuộc có hướng $u \rightarrow v$:
- **Duyệt xuôi (Forward Pass):**
  - `FS (Lag L)`: $ES_v \ge EF_u + L$
  - `SS (Lag L)`: $ES_v \ge ES_u + L$
  - `FF (Lag L)`: $EF_v \ge EF_u + L \Rightarrow ES_v \ge EF_u + L - D_v$
  - Tại nút hội tụ, lấy giá trị **$\max$** từ tất cả tiền nhiệm; $EF_i = ES_i + D_i$; tổng thời lượng dự án $T_{\text{dự án}} = \max_i (EF_i)$.
- **Duyệt ngược (Backward Pass):**
  - $LF_{\text{cuối}} = T_{\text{dự án}}$; tại nút phân nhánh, lấy giá trị **$\min$** từ tất cả nút kế tiếp ($LF_u \le LS_v - L$ với `FS`, $LF_u \le LS_v - L + D_u$ với `SS`, $LF_u \le LF_v - L$ với `FF`); $LS_i = LF_i - D_i$.
- **Dự trữ (Float):**
  - **Total Float:** $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$.
  - **Free Float:** $FF_i = \min_{v \in \text{Succ}(i)} (\text{Slack}_{i \rightarrow v})$, thỏa $0 \le FF_i \le TF_i$.

> **Kiểm chứng ví dụ mẫu 5 gói (A–E):** A(4d, `—`), B(6d, sau A), C(3d, sau A), D(2d, sau C), E(3d, sau B, D) cho đường găng `A → B → E` (`13` ngày); gói C có `TF = 1, FF = 0` (trễ 1 ngày làm đẩy D nhưng không trễ tổng dự án).

---

### 3.2. Phiếu tính CPM cho 100% gói WBS Cấp 3 của nhóm (`16/16` gói In-Scope)

| Mã WBS | D (ngày) | Tiền nhiệm (PDM) | ES | EF | LS | LF | TF | FF | Găng (`TF=0`)? |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | 6 | `—` | 0 | 6 | 0 | 6 | **0** | **0** | **Có** |
| **`1.1.2`** | 7 | `1.1.1 (SS +2d)` | 2 | 9 | 10 | 17 | **8** | **3** | Không |
| **`1.1.3`** | 7 | `1.1.1 (FS 0)` | 6 | 13 | 6 | 13 | **0** | **0** | **Có** |
| **`1.2.1`** | 8 | `1.1.1 (FS 0)`, `1.1.3 (FS -4d)` | 9 | 17 | 9 | 17 | **0** | **0** | **Có** |
| **`1.2.2`** | 8 | `1.2.1 (SS +4d)` | 13 | 21 | 13 | 21 | **0** | **0** | **Có** |
| **`1.2.3`** | 9 | `1.1.2 (FS 0)`, `1.2.1 (SS +3d)` | 12 | 21 | 17 | 26 | **5** | **0** | Không |
| **`1.2.4`** | 9 | `1.2.1 (FS -2d)`, `1.2.3 (SS +3d)` | 15 | 24 | 23 | 32 | **8** | **8** | Không |
| **`1.3.1`** | 11 | `1.2.1 (FS 0)`, `1.2.2 (FS 0)` | 21 | 32 | 21 | 32 | **0** | **0** | **Có** |
| **`1.3.2`** | 14 | `1.1.3 (FS 0)`, `1.2.2 (FS 0)` | 21 | 35 | 21 | 35 | **0** | **0** | **Có** |
| **`1.3.3`** | 12 | `1.2.3 (FS 0)`, `1.3.1 (SS +5d)` | 26 | 38 | 26 | 38 | **0** | **0** | **Có** |
| **`1.3.4`** | 12 | `1.2.4 (FS 0)`, `1.3.1 (FS -3d)`, `1.3.2 (FS -3d)` | 32 | 44 | 32 | 44 | **0** | **0** | **Có** |
| **`1.3.5`** | 9 | `1.3.2 (FS 0)`, `1.3.4 (FF 0)` | 35 | 44 | 37 | 46 | **2** | **2** | Không |
| **`1.3.6`** | 7 | `1.3.1 (FS 0)`, `1.3.3 (FS 0)` | 38 | 45 | 39 | 46 | **1** | **1** | Không |
| **`1.4.1`** | 10 | `1.3.3 (FS 0)`, `1.3.4 (FF +4d)` | 38 | 48 | 38 | 48 | **0** | **0** | **Có** |
| **`1.4.2`** | 7 | `1.4.1 (FS -2d)`, `1.3.5 (FS 0)`, `1.3.6 (FS 0)` | 46 | 53 | 46 | 53 | **0** | **0** | **Có** |
| **`1.4.3`** | 7 | `1.4.2 (FF +1d)` | 47 | **54** | 47 | **54** | **0** | **0** | **Có** |

> **Kết quả tổng thời lượng dự án:** $T_{\text{dự án}} = \max_i(EF_i) = \mathbf{54}$ **ngày lịch** (đạt mốc sớm hơn hạn chót mục tiêu $T_{\text{mục tiêu}} = 56$ ngày là `2` ngày đệm).

---

### 3.3. Quy tắc tự kiểm tra số học CPM (`100%` dòng)

- [x] $EF_i = ES_i + D_i$ và $LS_i = LF_i - D_i$ đúng ở tất cả `16/16` gói công việc.
- [x] $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$ đúng ở tất cả `16/16` gói (`11` gói có $TF = 0$; `5` gói có $TF \in \{1, 2, 5, 8\}$).
- [x] $0 \le FF_i \le TF_i$ đúng ở mọi gói (tuyệt đối không có dòng nào $FF > TF$; riêng `1.2.3` có $TF = 5, FF = 0$ vì nếu `1.2.3` trễ `1` ngày sẽ đẩy `ES` của `1.2.4` và `1.3.3`, nhưng vẫn không làm trễ hạn cuối `54` ngày).
- [x] Tổng thời lượng dự án $T_{\text{dự án}} = \max(EF_i) = \mathbf{54}$ **ngày lịch**, khớp chính xác với thời lượng cộng dồn (có xét Lead/Lag/SS/FF) của chuỗi Đường găng từ `1.1.1` đến `1.4.3`.

---

## BƯỚC 4 — Vẽ Sơ Đồ Mạng PDM (Mermaid) Và Chốt Đường Găng

### 4.1. Sơ đồ mạng công việc PDM (`Mermaid flowchart LR`)

> Ghi chú ký hiệu: Các ô **viền đỏ** (`:::crit`) là `11` gói thuộc Đường găng ($TF = 0$); mũi tên **nét liền đậm** (`==>`) là các liên kết găng (Slack = `0`).

```mermaid
flowchart LR
    W111["1.1.1 (6d)<br/>ES:0 EF:6 | TF:0"]:::crit
    W112["1.1.2 (7d)<br/>ES:2 EF:9 | TF:8"]
    W113["1.1.3 (7d)<br/>ES:6 EF:13 | TF:0"]:::crit
    W121["1.2.1 (8d)<br/>ES:9 EF:17 | TF:0"]:::crit
    W122["1.2.2 (8d)<br/>ES:13 EF:21 | TF:0"]:::crit
    W123["1.2.3 (9d)<br/>ES:12 EF:21 | TF:5"]
    W124["1.2.4 (9d)<br/>ES:15 EF:24 | TF:8"]
    W131["1.3.1 (11d)<br/>ES:21 EF:32 | TF:0"]:::crit
    W132["1.3.2 (14d)<br/>ES:21 EF:35 | TF:0"]:::crit
    W133["1.3.3 (12d)<br/>ES:26 EF:38 | TF:0"]:::crit
    W134["1.3.4 (12d)<br/>ES:32 EF:44 | TF:0"]:::crit
    W135["1.3.5 (9d)<br/>ES:35 EF:44 | TF:2"]
    W136["1.3.6 (7d)<br/>ES:38 EF:45 | TF:1"]
    W141["1.4.1 (10d)<br/>ES:38 EF:48 | TF:0"]:::crit
    W142["1.4.2 (7d)<br/>ES:46 EF:53 | TF:0"]:::crit
    W143["1.4.3 (7d)<br/>ES:47 EF:54 | TF:0"]:::crit

    W111 -->|"SS +2d"| W112
    W111 ==>|"FS 0"| W113
    W111 -->|"FS 0"| W121
    W113 ==>|"FS -4d"| W121
    W121 ==>|"SS +4d"| W122
    W112 -->|"FS 0"| W123
    W121 -->|"SS +3d"| W123
    W121 -->|"FS -2d"| W124
    W123 -->|"SS +3d"| W124
    W121 -->|"FS 0"| W131
    W122 ==>|"FS 0"| W131
    W113 -->|"FS 0"| W132
    W122 ==>|"FS 0"| W132
    W123 -->|"FS 0"| W133
    W131 ==>|"SS +5d"| W133
    W124 -->|"FS 0"| W134
    W131 -->|"FS -3d"| W134
    W132 ==>|"FS -3d"| W134
    W132 -->|"FS 0"| W135
    W134 -->|"FF 0"| W135
    W131 -->|"FS 0"| W136
    W133 -->|"FS 0"| W136
    W133 ==>|"FS 0"| W141
    W134 ==>|"FF +4d"| W141
    W141 ==>|"FS -2d"| W142
    W135 -->|"FS 0"| W142
    W136 -->|"FS 0"| W142
    W142 ==>|"FF +1d"| W143

    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
```

---

### 4.2. Bảng tổng hợp Đường găng và các nhánh cận găng (Near-Critical)

| Loại nhánh | Chuỗi mã WBS liên tiếp | Tổng thời lượng (ngày) | TF nhỏ nhất | Nhận xét mức rủi ro tiến độ |
| :--- | :--- | :---: | :---: | :--- |
| **Đường găng 1 (`CP1` – Nhánh Backend & Web)** | `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.1 → 1.3.3 → 1.4.1 → 1.4.2 → 1.4.3` | **54** | **0** | Không được phép trễ dù `1` ngày; cần giữ chặt tiến độ API (`1.3.1`) và Web SV/GV (`1.3.3`). |
| **Đường găng 2 (`CP2` – Nhánh AI & Kiosk phần cứng)** | `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.2 → 1.3.4 → 1.4.1 → 1.4.2 → 1.4.3` | **54** | **0** | **Rủi ro cao nhất** do chứa `1.3.2` ($\sigma_D = 1.96$d, tích hợp AI + cảm biến vân tay AS608/R307) và `1.3.4` ($\sigma_D = 1.35$d). |
| **Nhánh cận găng 1** | `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.1 → 1.3.3 → 1.3.6 → 1.4.2 → 1.4.3` | **53** | **1** | Gói `1.3.6` (*Could-have*) có `TF = 1` ngày; nếu trễ $\ge 2$ ngày sẽ biến thành đường găng mới (hoặc có thể cắt/hoãn theo MoSCoW). |
| **Nhánh cận găng 2** | `1.1.1 → 1.1.3 → 1.2.1 → 1.2.2 → 1.3.2 → 1.3.4/1.3.5 → 1.4.2 → 1.4.3` | **52** | **2** | Gói `1.3.5` (*Should-have*) có `TF = 2` ngày và $\sigma_D = 1.35$d; cần theo dõi sát sau khi xong Liveness Detection. |

---

## BƯỚC 5 — Kết Hợp PERT + CPM: Tính Xác Suất Hoàn Thành (`Z-score`)

### 5.1. Phiếu quy đổi độ lệch chuẩn thời lượng (chỉ các gói trên Đường găng)

Quy đổi $\sigma_E$ (giờ công từ TH3) sang $\sigma_D$ (ngày lịch) theo cùng quỹ giờ khả dụng/tuần: $\sigma_{D,i} = (\sigma_{E,i} / \text{Quỹ giờ khả dụng tuần}) \times 7$.

> **Lưu ý về 2 Đường găng song song (`CP1` và `CP2`):** Do dự án có 2 nhánh găng cùng tổng thời lượng $D_{\text{CP}} = 54$ ngày, nhóm tính trên **Đường găng có độ bất định cao nhất là `CP2` (Nhánh AI & Kiosk phần cứng)** để đánh giá rủi ro trễ hạn bảo thủ nhất (và đối chiếu thêm `CP1`). Tuyệt đối **không** cộng phương sai của các gói ngoài đường găng (`1.1.2`, `1.2.3`, `1.2.4`, `1.3.5`, `1.3.6`).

| Mã WBS (thuộc `CP2`) | `E` (h) | $\sigma_E$ (h) | Quỹ giờ/tuần (`h/w`) | $D_i$ (ngày) | $\sigma_{D,i}$ (ngày) | Phương sai $\sigma^2_{D,i}$ ($\text{ngày}^2$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`1.1.1`** | 14.00 | 1.33 | 17.50 | 6 | 0.53 | 0.28 |
| **`1.1.3`** | 13.00 | 2.33 | 14.00 | 7 | 1.16 | 1.35 |
| **`1.2.1`** | 16.00 | 2.67 | 15.00 | 8 | 1.25 | 1.56 |
| **`1.2.2`** | 12.00 | 1.33 | 10.50 | 8 | 0.89 | 0.79 |
| **`1.3.2`** | 36.00 | 5.33 | 19.00 | 14 | **1.96** | **3.84** |
| **`1.3.4`** | 31.00 | 3.67 | 19.00 | 12 | 1.35 | 1.82 |
| **`1.4.1`** | 27.00 | 3.67 | 19.50 | 10 | 1.32 | 1.74 |
| **`1.4.2`** | 21.00 | 3.00 | 22.50 | 7 | 0.93 | 0.86 |
| **`1.4.3`** | 24.00 | 2.00 | 24.50 | 7 | 0.57 | 0.32 |
| **Tổng trên `CP2`** | **194.00** | — | — | **$D_{\text{CP}} = 54$** *(có Lead/Lag/SS/FF)* | — | **$\sum \sigma^2_{D,i} = 12.58$** |

*(Đối chiếu thêm trên `CP1` – Nhánh Backend & Web thay `1.3.2`, `1.3.4` bằng `1.3.1` ($\sigma^2_D = 1.93$) và `1.3.3` ($\sigma^2_D = 1.61$): $\sum \sigma^2_{D,i} = 10.46\text{ ngày}^2 \Rightarrow \sigma_{\text{CP1}} = 3.23\text{ ngày}$).*

---

### 5.2. Phiếu tính Z-score và kết luận khả thi tiến độ

| Thông số thống kê | Biểu thức thay số của nhóm (trên `CP2`) | Kết quả |
| :--- | :--- | :---: |
| **Tổng thời lượng Đường găng ($D_{\text{CP}}$)** | $\sum D_i$ hiệu chỉnh theo PDM (`FS/SS/FF` và Lead/Lag trên `CP2`) | **`54` ngày** |
| **Tổng phương sai trên Đường găng** | $0.28 + 1.35 + 1.56 + 0.79 + 3.84 + 1.82 + 1.74 + 0.86 + 0.32$ | **`12.58` $\text{ngày}^2$** |
| **Độ lệch chuẩn Đường găng ($\sigma_{\text{CP}}$)** | $\sqrt{12.58}$ | **`3.55` ngày** |
| **Hạn chót mục tiêu học phần ($T_{\text{mục tiêu}}$)** | Số ngày lịch từ Ngày 0 (`2026-11-30`) đến hết Tuần 8 (`2027-01-24`) | **`56` ngày** |
| **Chỉ số chuẩn hóa $Z$** | $Z = \dfrac{56 - 54}{3.55} = \dfrac{2}{3.55}$ | **`0.56`** |
| **Xác suất hoàn thành đúng hạn $P(X \le T)$** | Tra bảng phân phối chuẩn chuẩn hóa tại $Z = 0.56$ | **`71.36%`** |
| **Kết luận hành động** | ☐ Đạt chuẩn ($P \ge 85\%$) &nbsp;&nbsp; ☑ **Cần nén tiến độ ở Bước 6** | **Cần nén tiến độ (`71.36% < 85%`)** |

> **Điểm kiểm tra Bước 5:**
> - Đã chỉ cộng phương sai $\sigma^2_{D,i}$ của đúng các gói nằm trên Đường găng (`CP2`), tuyệt đối không cộng phương sai của 5 gói ngoài đường găng (`1.1.2`, `1.2.3`, `1.2.4`, `1.3.5`, `1.3.6`).
> - Mặc dù $D_{\text{CP}} = 54 < 56$ ngày, do độ bất định lớn ở gói `1.3.2` ($\sigma_D = 1.96$ ngày) nên xác suất đúng hạn mới đạt **`71.36%`** (`< 85%`). Nhóm **bắt buộc phải thực hiện nén tiến độ ở Bước 6** (trong tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md`) để đưa xác suất lên ngưỡng an toàn $\ge 85\%$.

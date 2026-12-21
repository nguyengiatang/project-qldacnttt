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

*(Chưa thực hiện — bổ sung ở Bước 5)*

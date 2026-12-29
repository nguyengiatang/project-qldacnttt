# Kiến Trúc Hệ Thống Client–Server + Edge, Đặc Tả RESTful API, JWT/RBAC & Mã Hóa Sinh Trắc (WBS 1.2.1)

- **Issue liên kết:** [`#13`](https://github.com/nguyengiatang/project-qldacnttt/issues/13) (`WBS 1.2.1`)
- **Milestone:** `GĐ 2: Thiết kế kiến trúc, CSDL & giao diện`
- **Người thực hiện:** Đinh Phúc Đông (`@dongphucdinh`), Lê Thành Hiển (`@Hle272`), Nguyễn Gia Tăng (`@nguyengiatang`), Trần Đức Thiện (`@thien2451160828`)
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay

---

## 1. Kiến Trúc Tổng Thể Client–Server + Edge (Kiosk)

Hệ thống được thiết kế theo mô hình **Client–Server kết hợp Edge Computing** tại trạm điểm danh Kiosk:
- **Web Client (Admin / Giáo vụ, Giảng viên, Sinh viên):** Ứng dụng Web React/Next.js giao tiếp với Backend qua HTTPS (RESTful API + WebSocket/SSE cho cập nhật Real-time).
- **Edge Kiosk Station (Phòng học):** Thu nhận luồng hình ảnh từ Webcam HD và mẫu vân tay từ cảm biến quang học (`AS608`/`R307`), thực hiện tiền xử lý ảnh/liveness cơ bản và gửi yêu cầu xác thực kép lên Backend.
- **Backend & AI Service (FastAPI):** Xử lý nghiệp vụ đào tạo, xác thực JWT/RBAC, trích xuất và đối chiếu vector khuôn mặt (`InsightFace` / `FaceNet` / `face_recognition`), đối chiếu mẫu vân tay, quản lý phiên điểm danh và đẩy sự kiện Real-time.
- **Database Layer (PostgreSQL 15 / MySQL 8.0):** Lưu trữ dữ liệu quan hệ nghiệp vụ và đặc trưng sinh trắc học đã mã hóa.

```mermaid
flowchart LR
    subgraph ClientLayer["Tầng Người Dùng (Web)"]
        SV["Sinh viên\n(Lịch học, Chuyên cần)"]
        GV["Giảng viên\n(Mở phiên, Real-time, Báo cáo)"]
        AD["Admin / Giáo vụ\n(Quản trị, Enrollment, Kiosk)"]
    end

    subgraph EdgeLayer["Tầng Edge (Trạm Kiosk Phòng Học)"]
        CAM["Webcam HD\n(720p/1080p)"]
        FP["Cảm biến vân tay\n(AS608 / R307)"]
        KIOSK["Ứng dụng Kiosk\n(Local Hardware Bridge)"]
        CAM --> KIOSK
        FP --> KIOSK
    end

    subgraph ServerLayer["Tầng Server Trung Tâm"]
        API["Backend RESTful API\n(FastAPI + JWT/RBAC)"]
        WS["WebSocket / SSE\n(Real-time Attendance)"]
        AI["AI & Biometric Service\n(OpenCV + Face Embedding + AES-256)"]
        API <--> AI
        API --> WS
    end

    subgraph DataLayer["Tầng Dữ Liệu"]
        DB[("PostgreSQL 15 / MySQL 8.0\n(Nghiệp vụ & Sinh trắc mã hóa)")]
    end

    SV & GV & AD -->|"HTTPS / REST + JWT"| API
    WS -->|"Real-time Push"| GV
    KIOSK -->|"HTTPS / REST + API Key"| API
    API <-->|"SQLAlchemy / Pool"| DB
    AI <-->|"Encrypted Vectors"| DB
```

### Luồng xác thực kép tại Trạm Kiosk
1. Sinh viên đứng trước Webcam → Kiosk chụp khung hình khuôn mặt (và kiểm tra chuyển động/nháy mắt cơ bản nếu bật Liveness) → gửi lên `POST /api/v1/attendance/verify-face`.
2. AI Service trích xuất embedding, đối chiếu với dữ liệu đã giải mã tạm thời trong bộ nhớ → trả về ứng viên `student_id` + `challenge_token` ngắn hạn (hết hạn sau 30 giây).
3. Sinh viên đặt ngón tay lên cảm biến vân tay → Kiosk đọc template → gửi `challenge_token` + dữ liệu vân tay lên `POST /api/v1/attendance/verify-fingerprint`.
4. Server xác nhận khớp cùng một `student_id` trong phiên điểm danh đang mở → ghi bản ghi `attendance_records` (phân loại `PRESENT` / `LATE`), trả kết quả tức thì cho Kiosk và phát sự kiện WebSocket/SSE tới màn hình Giảng viên.

---

## 2. Đặc Tả Các Nhóm RESTful API (`/api/v1`)

| Nhóm API | Method | Endpoint | Quyền (RBAC) | Mô tả chức năng |
| :--- | :---: | :--- | :--- | :--- |
| **Auth** | `POST` | `/auth/login` | Public | Đăng nhập bằng Email/MSSV + mật khẩu, trả Access/Refresh JWT |
| | `POST` | `/auth/refresh` | Public (Refresh) | Cấp lại Access Token mới từ Refresh Token hợp lệ |
| | `POST` | `/auth/logout` | Authenticated | Thu hồi phiên đăng nhập |
| | `GET` | `/auth/me` | Authenticated | Lấy thông tin người dùng hiện tại & vai trò |
| **Users** | `GET` | `/users` | `ADMIN` | Danh sách tài khoản (lọc theo role, phân trang) |
| | `POST` | `/users` | `ADMIN` | Tạo tài khoản mới (`ADMIN`, `LECTURER`, `STUDENT`) |
| | `PATCH` | `/users/{id}/status` | `ADMIN` | Khóa / mở khóa tài khoản |
| **Academics** | `GET/POST` | `/courses` | `ADMIN`, `LECTURER` | Quản lý danh sách môn học |
| | `GET/POST` | `/classes` | `ADMIN`, `LECTURER` | Quản lý lớp học phần & phân công giảng viên |
| | `POST` | `/classes/{id}/import-students` | `ADMIN` | Import danh sách sinh viên từ file Excel/CSV |
| | `GET/POST` | `/schedules` | `ADMIN`, `LECTURER`, `STUDENT` | Quản lý / tra cứu thời khóa biểu |
| **Biometrics** | `POST` | `/biometrics/enroll/face` | `ADMIN` | Đăng ký vector khuôn mặt (nhiều góc) cho sinh viên |
| | `POST` | `/biometrics/enroll/fingerprint` | `ADMIN` | Đăng ký mẫu vân tay gắn với MSSV |
| | `GET` | `/biometrics/status/{student_id}` | `ADMIN`, `LECTURER` | Kiểm tra trạng thái đã đăng ký mặt/vân tay |
| **Kiosks** | `GET/POST` | `/kiosks` | `ADMIN` | Đăng ký, gán phòng học và theo dõi trạng thái thiết bị Kiosk |
| | `POST` | `/kiosks/{id}/heartbeat` | `KIOSK` | Gửi tín hiệu sống (online/offline) định kỳ từ thiết bị Edge |
| **Attendance** | `POST` | `/sessions` | `LECTURER`, `ADMIN` | Mở phiên điểm danh cho ca học (giờ bắt đầu, ngưỡng muộn, giờ đóng) |
| | `POST` | `/sessions/{id}/close` | `LECTURER`, `ADMIN` | Đóng phiên điểm danh và chốt trạng thái vắng |
| | `POST` | `/attendance/verify-face` | `KIOSK` | Bước 1: Nhận diện khuôn mặt & cấp `challenge_token` |
| | `POST` | `/attendance/verify-fingerprint` | `KIOSK` | Bước 2: Đối chiếu vân tay & ghi nhận điểm danh |
| | `PUT` | `/attendance/records/{id}` | `LECTURER`, `ADMIN` | Điểm danh bù / cập nhật ngoại lệ kèm lý do |
| | `GET` | `/attendance/student/me` | `STUDENT` | Lịch sử điểm danh & tỷ lệ % chuyên cần theo môn |
| | `GET` | `/sessions/{id}/stream` | `LECTURER`, `ADMIN` | Luồng SSE/WebSocket đẩy kết quả điểm danh Real-time |
| **Reports** | `GET` | `/reports/classes/{id}/export` | `LECTURER`, `ADMIN` | Xuất báo cáo chuyên cần định dạng Excel/PDF |
| **Requests** *(Could-have)* | `POST/GET` | `/leave-requests` | `STUDENT`, `LECTURER`, `ADMIN` | Gửi/duyệt đơn xin nghỉ phép hoặc phản hồi sai sót |

### Định dạng phản hồi chuẩn (JSON Envelope)
```json
{
  "success": true,
  "message": "Điểm danh thành công",
  "data": {
    "student_code": "2451160774",
    "full_name": "Lê Thành Hiển",
    "status": "PRESENT",
    "checked_in_at": "2026-12-29T07:05:12+07:00"
  }
}
```

---

## 3. Cơ Chế Xác Thực JWT & Phân Quyền RBAC

### 3.1. Cơ chế JWT (Access / Refresh Token)
- **Thuật toán ký:** `HS256` (có thể nâng cấp lên `RS256` khi triển khai production).
- **Access Token:** Thời hạn ngắn (`30 phút`), gửi qua header `Authorization: Bearer <token>`, chứa `sub` (`user_id`), `role`, `iat`, `exp`.
- **Refresh Token:** Thời hạn `7 ngày`, lưu băm hoặc thu hồi khi logout, dùng để cấp mới Access Token.
- **Xác thực Trạm Kiosk:** Sử dụng `X-Kiosk-Key` riêng cho từng thiết bị (lưu dạng băm trong bảng `kiosk_devices`), tránh cấp tài khoản Admin cho máy trạm công cộng.

### 3.2. Ma trận phân quyền RBAC

| Vai trò | Quản lý User/Danh mục | Enrollment sinh trắc | Mở/Đóng phiên & Điểm danh bù | Xem chuyên cần lớp | Xem lịch sử cá nhân | Xác thực Kiosk |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `ADMIN` | Toàn quyền | Toàn quyền | Toàn quyền | Toàn quyền | — | Giám sát |
| `LECTURER` | Chỉ đọc lớp mình | Chỉ xem trạng thái | Lớp phụ trách | Lớp phụ trách | — | — |
| `STUDENT` | — | — | — | — | Cá nhân | — |
| `KIOSK` | — | — | — | — | — | Gửi xác thực & heartbeat |

---

## 4. Chuẩn Bảo Mật & Mã Hóa Dữ Liệu Sinh Trắc Học

1. **Mật khẩu người dùng:** Băm một chiều bằng **Bcrypt** (cost factor `>= 12`) hoặc **Argon2id**; tuyệt đối không lưu mật khẩu thuần (plaintext).
2. **Không lưu ảnh gốc không cần thiết:** Ưu tiên lưu **vector đặc trưng khuôn mặt** (float32 128/512 chiều) và **template đặc trưng vân tay** (binary buffer), giảm rủi ro rò rỉ dữ liệu cá nhân.
3. **Mã hóa dữ liệu sinh trắc khi lưu trữ (Encryption at Rest):**
   - Toàn bộ vector khuôn mặt và mẫu vân tay trong bảng `biometrics` được mã hóa bằng **AES-256-GCM** (kèm `nonce`/IV ngẫu nhiên cho từng bản ghi và authentication tag chống chỉnh sửa).
   - Khóa mã hóa (`BIOMETRIC_AES_KEY`) quản lý qua biến môi trường / secret manager, tách biệt khỏi CSDL.
4. **Bảo vệ khi truyền tải (Encryption in Transit):** Bắt buộc **HTTPS (TLS 1.2/1.3)** giữa Web/Kiosk và Backend Server (đồng thời bắt buộc cho WebRTC/Camera trên trình duyệt).
5. **Kiểm toán & chống phát lại (Replay Protection):**
   - `challenge_token` ở bước xác thực kép chỉ có hiệu lực 1 lần và hết hạn sau 30 giây.
   - Mọi thao tác chỉnh sửa điểm danh thủ công đều lưu `updated_by` và `reason` trong nhật ký.

---

## 5. Đối Chiếu Tiêu Chí Nghiệm Thu (`#13`)

- [x] Sơ đồ kiến trúc thể hiện rõ luồng dữ liệu giữa Edge Kiosk, Backend/AI Service và Database.
- [x] Đặc tả đầy đủ các nhóm RESTful API, cơ chế JWT/RBAC và phương án mã hóa dữ liệu sinh trắc học.

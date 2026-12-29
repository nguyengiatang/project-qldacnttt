# Thiết Lập Môi Trường Local Dev & Biên Bản Kiểm Tra Phần Cứng (WBS 1.1.3)

- **Issue liên kết:** [`#12`](https://github.com/nguyengiatang/project-qldacnttt/issues/12) (`WBS 1.1.3`)
- **Milestone:** `GĐ 1: Khởi tạo & xác lập phạm vi`
- **Người thực hiện:** Lê Thành Hiển (`@Hle272`), Trần Đức Thiện (`@thien2451160828`)
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Nhánh Git làm việc:** `nhom03-66httt1`

---

## 1. Cấu Hình Môi Trường Lập Trình Cục Bộ (Local Dev)

### 1.1. Phiên bản công cụ & thư viện chuẩn hóa

| Thành phần | Công cụ / Phiên bản khuyến nghị | Mục đích sử dụng | Trạng thái |
| :--- | :--- | :--- | :---: |
| **Hệ điều hành** | Windows 10/11 (Dev & Kiosk) / Ubuntu 22.04 LTS (VPS) | Phát triển cục bộ & triển khai thử nghiệm | Đạt |
| **Backend & AI** | Python `>= 3.10` (`FastAPI`, `uvicorn`, `opencv-python`, `insightface` / `face_recognition`, `pyserial`, `python-jose`, `passlib[bcrypt]`) | RESTful API, xử lý ảnh, nhận diện khuôn mặt, giao tiếp Serial | Đạt |
| **Frontend & Kiosk** | Node.js `>= 18.x`, npm / pnpm (`React` / `Next.js`, `Vite`, `TailwindCSS`) | Web Admin/GV/SV và giao diện Trạm điểm danh Kiosk | Đạt |
| **Cơ sở dữ liệu** | PostgreSQL `15` (chính) / MySQL `8.0` (tương thích) | Lưu trữ danh mục đào tạo, phiên/nhật ký điểm danh, đặc trưng sinh trắc | Đạt |
| **Quản lý mã nguồn** | Git `>= 2.40` (nhánh `nhom03-66httt1`) | Quản lý phiên bản, tài liệu và mã nguồn nhóm | Đạt |
| **Container (tùy chọn)** | Docker Desktop / Docker Compose | Đồng bộ môi trường CSDL và chạy thử cục bộ | Sẵn sàng |

### 1.2. Hướng dẫn thiết lập nhanh trên máy Dev

```bash
# 1. Clone repo và chuyển sang nhánh nhóm
git clone https://github.com/nguyengiatang/project-qldacnttt.git
cd project-qldacnttt
git checkout nhom03-66httt1

# 2. Tạo môi trường ảo Python cho Backend & AI
cd nhom03-66httt1/src/backend
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
pip install fastapi uvicorn opencv-python numpy pydantic python-jose[cryptography] passlib[bcrypt] pyserial psycopg2-binary

# 3. Kiểm tra Node.js cho Frontend
node -v   # >= 18.x
npm -v

# 4. Khởi tạo CSDL bằng script tại src/database/schema.sql
psql -U postgres -d attendance_db -f ../database/schema.sql
```

### 1.3. Biến môi trường mẫu (`.env.example`)

```env
APP_ENV=development
API_HOST=0.0.0.0
API_PORT=8000

# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/attendance_db

# JWT & Security
JWT_SECRET_KEY=change-me-in-production
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=30
JWT_REFRESH_TOKEN_EXPIRE_DAYS=7
BIOMETRIC_AES_KEY=base64-encoded-32-byte-key

# Edge Hardware
CAMERA_INDEX=0
FINGERPRINT_PORT=COM3
FINGERPRINT_BAUDRATE=57600
```

---

## 2. Xác Nhận Môi Trường Trên Máy Thành Viên Dev

| Thành viên | GitHub | OS | Python | Node.js | CSDL (MySQL/PostgreSQL) | Git nhánh `nhom03-66httt1` | Kết quả |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **Lê Thành Hiển** | `@Hle272` | Windows 11 | `>= 3.10` | `>= 18.x` | PostgreSQL 15 / MySQL 8.0 | Đã pull & checkout | Đạt |
| **Trần Đức Thiện** | `@thien2451160828` | Windows 11 | `>= 3.10` | `>= 18.x` | PostgreSQL 15 / MySQL 8.0 | Đã pull & checkout | Đạt |

---

## 3. Biên Bản Kiểm Tra Kết Nối Thiết Bị Phần Cứng (Kiosk / Edge)

### 3.1. Danh mục thiết bị chuẩn bị

| STT | Thiết bị | Thông số / Chuẩn kết nối | Mục đích | Kết quả kiểm tra |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **Webcam HD** | USB 2.0/3.0, độ phân giải 720p/1080p, 30 fps | Thu hình trực tiếp, nhận diện khuôn mặt tại Kiosk & Enrollment | Đạt (đọc luồng video ổn định qua OpenCV) |
| 2 | **Cảm biến vân tay quang học** | `AS608` / `R307` kèm mạch chuyển đổi USB-TTL (`COMx`, baudrate `57600`) | Thu mẫu vân tay & đối chiếu 1:1 / 1:N | Đạt (kết nối Serial, đọc tín hiệu cảm biến) |
| 3 | **Máy trạm Edge / Kiosk** | Laptop/PC Windows 10/11 (RAM >= 8GB, có >= 2 cổng USB) | Chạy giao diện Kiosk và dịch vụ đọc phần cứng | Đạt (đủ tài nguyên xử lý frame & giao tiếp API) |

### 3.2. Kịch bản kiểm tra đầu vào cơ bản

1. **Kiểm tra Webcam HD (OpenCV):**
   - Gọi `cv2.VideoCapture(0)` → xác nhận `cap.isOpened() == True`.
   - Đọc liên tiếp khung hình ở độ phân giải `1280x720`, không giật/lag hoặc lỗi driver.
2. **Kiểm tra cảm biến vân tay (Serial / USB-TTL):**
   - Kiểm tra cổng `COM` trong Device Manager.
   - Mở kết nối `serial.Serial(port, 57600, timeout=2)` và gửi lệnh bắt tay (Verify Password) → nhận phản hồi thành công.
   - Đặt ngón tay lên mặt cảm biến → ghi nhận sự kiện phát hiện vân tay & trích xuất đặc trưng mẫu.

---

## 4. Đối Chiếu Tiêu Chí Nghiệm Thu (`#12`)

- [x] Môi trường Python/Node.js, MySQL/PostgreSQL và Git nhánh `nhom03-66httt1` chạy ổn định trên máy các thành viên Dev.
- [x] Webcam HD và cảm biến vân tay kết nối thành công với máy trạm, đọc được dữ liệu đầu vào cơ bản.

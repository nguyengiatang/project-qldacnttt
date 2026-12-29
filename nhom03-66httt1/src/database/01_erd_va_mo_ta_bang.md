# Thiết Kế Cơ Sở Dữ Liệu Quan Hệ (ERD & Mô Tả Bảng – WBS 1.2.2)

- **Issue liên kết:** [`#14`](https://github.com/nguyengiatang/project-qldacnttt/issues/14) (`WBS 1.2.2`)
- **Milestone:** `GĐ 2: Thiết kế kiến trúc, CSDL & giao diện`
- **Người thực hiện:** Lê Thành Hiển (`@Hle272`), Đinh Phúc Đông (`@dongphucdinh`), Trần Đức Thiện (`@thien2451160828`)
- **Đề tài:** Hệ thống quản lý điểm danh sinh viên bằng khuôn mặt và vân tay
- **Script khởi tạo SQL:** [schema.sql](./schema.sql) *(chuẩn PostgreSQL 15, tương thích dễ dàng sang MySQL 8.0)*

---

## 1. Sơ Đồ Thực Thể – Quan Hệ (ERD)

```mermaid
erDiagram
    USERS ||--o| STUDENTS : "has profile"
    USERS ||--o| LECTURERS : "has profile"
    LECTURERS ||--o{ CLASSES : "teaches"
    COURSES ||--o{ CLASSES : "belongs to"
    CLASSES ||--o{ CLASS_STUDENTS : "enrolls"
    STUDENTS ||--o{ CLASS_STUDENTS : "joins"
    CLASSES ||--o{ SCHEDULES : "scheduled by"
    KIOSK_DEVICES ||--o{ SCHEDULES : "assigned to"
    SCHEDULES ||--o{ ATTENDANCE_SESSIONS : "opens"
    LECTURERS ||--o{ ATTENDANCE_SESSIONS : "creates"
    KIOSK_DEVICES ||--o{ ATTENDANCE_SESSIONS : "captures"
    ATTENDANCE_SESSIONS ||--o{ ATTENDANCE_RECORDS : "contains"
    STUDENTS ||--o{ ATTENDANCE_RECORDS : "recorded for"
    STUDENTS ||--o{ BIOMETRICS : "registers"

    USERS {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar role
        boolean is_active
        timestamp created_at
    }
    STUDENTS {
        bigint id PK
        bigint user_id FK,UK
        varchar student_code UK
        varchar administrative_class
        varchar department
    }
    LECTURERS {
        bigint id PK
        bigint user_id FK,UK
        varchar lecturer_code UK
        varchar department
    }
    COURSES {
        bigint id PK
        varchar course_code UK
        varchar course_name
        int credits
    }
    CLASSES {
        bigint id PK
        varchar class_code UK
        bigint course_id FK
        bigint lecturer_id FK
        varchar semester
        varchar academic_year
    }
    CLASS_STUDENTS {
        bigint id PK
        bigint class_id FK
        bigint student_id FK
    }
    KIOSK_DEVICES {
        bigint id PK
        varchar device_code UK
        varchar room_name
        varchar api_key_hash
        varchar status
        timestamp last_heartbeat_at
    }
    SCHEDULES {
        bigint id PK
        bigint class_id FK
        bigint kiosk_device_id FK
        int day_of_week
        time start_time
        time end_time
        varchar room_name
    }
    ATTENDANCE_SESSIONS {
        bigint id PK
        bigint schedule_id FK
        bigint lecturer_id FK
        bigint kiosk_device_id FK
        date session_date
        timestamp opened_at
        timestamp late_after_at
        timestamp closed_at
        varchar status
    }
    ATTENDANCE_RECORDS {
        bigint id PK
        bigint session_id FK
        bigint student_id FK
        varchar status
        timestamp checked_in_at
        numeric face_confidence
        boolean fingerprint_matched
        varchar note
        bigint updated_by FK
    }
    BIOMETRICS {
        bigint id PK
        bigint student_id FK
        varchar biometric_type
        text encrypted_template
        varchar encryption_iv
        varchar model_version
        boolean is_active
        timestamp enrolled_at
    }
```

---

## 2. Mô Tả Cấu Trúc Các Bảng Chính

| STT | Tên bảng | Mô tả vai trò | Khóa chính (PK) & Khóa ngoại (FK) / Ràng buộc nổi bật |
| :-: | :--- | :--- | :--- |
| 1 | `users` | Tài khoản đăng nhập & phân quyền RBAC (`ADMIN`, `LECTURER`, `STUDENT`) | `PK(id)`, `UNIQUE(email)` |
| 2 | `students` | Hồ sơ sinh viên gắn với `users` | `PK(id)`, `FK(user_id -> users.id)`, `UNIQUE(student_code)` |
| 3 | `lecturers` | Hồ sơ giảng viên gắn với `users` | `PK(id)`, `FK(user_id -> users.id)`, `UNIQUE(lecturer_code)` |
| 4 | `courses` | Danh mục môn học / học phần | `PK(id)`, `UNIQUE(course_code)` |
| 5 | `classes` | Lớp học phần theo học kỳ & năm học | `PK(id)`, `FK(course_id -> courses.id)`, `FK(lecturer_id -> lecturers.id)` |
| 6 | `class_students` | Bảng trung gian ghi danh sinh viên vào lớp học phần | `PK(id)`, `UNIQUE(class_id, student_id)` |
| 7 | `kiosk_devices` | Danh mục trạm Kiosk đặt tại phòng học | `PK(id)`, `UNIQUE(device_code)`, lưu `api_key_hash` |
| 8 | `schedules` | Thời khóa biểu định kỳ của lớp học phần | `PK(id)`, `FK(class_id)`, `FK(kiosk_device_id)` |
| 9 | `attendance_sessions` | Phiên điểm danh do giảng viên mở cho từng buổi học | `PK(id)`, `FK(schedule_id)`, `FK(lecturer_id)`, `FK(kiosk_device_id)` |
| 10 | `attendance_records` | Nhật ký điểm danh từng sinh viên trong mỗi phiên | `PK(id)`, `UNIQUE(session_id, student_id)`, `FK(updated_by -> users.id)` |
| 11 | `biometrics` | Lưu đặc trưng khuôn mặt & vân tay **đã mã hóa AES-256-GCM** | `PK(id)`, `FK(student_id -> students.id)`, `CHECK(biometric_type IN ('FACE','FINGERPRINT'))` |

---

## 3. Quy Ước Toàn Vẹn & Tối Ưu Chỉ Mục (Index)

- **Chuẩn hóa 3NF:** Tách biệt thông tin tài khoản (`users`), hồ sơ (`students`/`lecturers`), đào tạo (`courses`/`classes`/`schedules`) và sinh trắc học (`biometrics`).
- **Chống điểm danh trùng:** Ràng buộc `UNIQUE (session_id, student_id)` trên bảng `attendance_records`.
- **Bảo mật sinh trắc:** Không lưu mật khẩu thuần hoặc ảnh gốc; `biometrics.encrypted_template` lưu dữ liệu đã mã hóa AES-256-GCM kèm `encryption_iv`.
- **Chỉ mục truy vấn nhanh:** Tạo index cho `students(student_code)`, `attendance_sessions(session_date, status)`, `attendance_records(student_id, status)` và `biometrics(student_id, biometric_type, is_active)`.

---

## 4. Đối Chiếu Tiêu Chí Nghiệm Thu (`#14`)

- [x] Sơ đồ ERD chuẩn hóa đầy đủ các bảng nghiệp vụ, khóa chính/khóa ngoại và bảng lưu đặc trưng sinh trắc.
- [x] Script SQL ([schema.sql](./schema.sql)) chuẩn hóa cú pháp & ràng buộc, sẵn sàng khởi tạo trên PostgreSQL 15.

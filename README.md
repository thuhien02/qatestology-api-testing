# QaTestology API Playground (API Testing)

## Tổng quan dự án

Dự án kiểm thử API thực hiện trên [**QaTestology API Playground**](https://qatestology.com/practice/api) — hệ thống REST API sandbox mô phỏng cổng thông tin tuyển dụng việc làm với các chức năng quản lý tài khoản, hồ sơ ứng viên, tin tuyển dụng và nộp đơn ứng tuyển.

---

## Phạm vi kiểm thử

Bao gồm **13 endpoints** thuộc 5 module:

| Module | Endpoints | Mô tả |
|---|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` | Đăng ký, đăng nhập và lấy thông tin tài khoản hiện tại |
| Seeker profile | `GET /api/skills/catalog`, `GET /api/profile/seeker`, `PUT /api/profile/seeker` | Xem, cập nhật hồ sơ ứng viên và danh mục kỹ năng |
| Jobs (public) | `GET /api/jobs`, `GET /api/jobs/{job_id}` | Danh sách và chi tiết tin tuyển dụng công khai |
| Employer jobs | `POST /api/jobs`, `PUT /api/jobs/{job_id}`, `DELETE /api/admin/jobs/{job_id}` | Tạo, cập nhật, đóng và xóa tin tuyển dụng |
| Applications | `POST /api/jobs/{job_id}/apply`, `GET /api/applications/mine` | Nộp đơn ứng tuyển và xem danh sách đơn đã nộp |

---

## Môi trường kiểm thử

| Component | Details |
|---|---|
| API | QaTestology API Playground |
| Base URL | [https://qatestology.com](https://qatestology.com) |
| Tool | Postman / Newman CLI |

---

## Kết quả kiểm thử

| Module | Tổng TC | Pass | Fail | Tỷ lệ Pass |
|---|---:|---:|---:|---:|
| Auth | 22 | 21 | 1 | 95.5% |
| Seeker profile | 10 | 6 | 4 | 60.0% |
| Jobs (public) | 4 | 4 | 0 | 100.0% |
| Employer jobs | 21 | 17 | 4 | 81.0% |
| Applications | 15 | 13 | 2 | 86.7% |
| **Tổng cộng** | **72** | **61** | **11** | **84.7%** |

Xem chi tiết báo cáo lỗi tại [`bug-reports/`](bug-reports/).

---

## Cấu trúc thư mục

```text
qatestology-api-testing/
├── postman/
│   ├── QaTestology API.postman_collection.json   # Postman Collection
│   ├── QaTestology API.postman_environment.json  # Postman Environment
│   └── files/                                    # File CV dùng cho test upload
├── REQUIREMENTS.md                               # Đặc tả API
├── TEST_CASES.xlsx                               # Danh sách Test Case
├── bug-reports/                                  # Báo cáo lỗi chi tiết
├── screenshots/                                  # Ảnh bằng chứng lỗi
└── README.md                                     # Tổng quan dự án
```

---

## Hướng dẫn chạy kiểm thử

### 1. Tải dự án về máy
```bash
git clone https://github.com/thuhien02/qatestology-api-testing.git
cd qatestology-api-testing
```
*(Hoặc tải file `.zip` về và giải nén thư mục `qatestology-api-testing`).*

### 2. Chạy bằng Postman
1. Mở **Postman**, nhấn **Import** và chọn 2 file trong thư mục `postman/`:
   - `QaTestology API.postman_collection.json`
   - `QaTestology API.postman_environment.json`
2. Vào **Settings > General > Working directory**, chọn thư mục `qatestology-api-testing`.
3. Chọn môi trường **QaTestology API Environment** ở góc trên bên phải.
4. Mở **Collection Runner** và chọn **Run**.

### 3. Chạy bằng Newman CLI
1. Tải và cài đặt **Node.js** từ [nodejs.org](https://nodejs.org/).
2. Cài đặt **Newman**:
   ```bash
   npm install -g newman
   ```
3. Mở terminal tại thư mục `qatestology-api-testing` và chạy:
   ```bash
   newman run "postman/QaTestology API.postman_collection.json" -e "postman/QaTestology API.postman_environment.json"
   ```
4. *(Tùy chọn)* Xuất báo cáo HTML (kết quả được tạo tự động trong thư mục `newman/`):
   ```bash
   npm install -g newman-reporter-htmlextra
   newman run "postman/QaTestology API.postman_collection.json" -e "postman/QaTestology API.postman_environment.json" -r cli,htmlextra
   ```

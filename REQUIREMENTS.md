# Đặc tả API: QaTestology API Playground

## Tổng quan

Tài liệu đặc tả REST API của [**QaTestology API Playground**](https://qatestology.com/practice/api) - hệ thống cổng thông tin tuyển dụng trực tuyến với các chức năng quản lý tài khoản, hồ sơ ứng viên, đăng tin tuyển dụng và nộp đơn ứng tuyển. Tài liệu được tổng hợp từ thông tin trên website.

**Base URL:** `https://qatestology.com`

### Phạm vi đặc tả

Bao gồm **13 endpoints** thuộc 5 module:

| Module | Endpoints | Mô tả |
|---|---|---|
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` | Đăng ký, đăng nhập và lấy thông tin tài khoản hiện tại |
| **Seeker profile** | `GET /api/skills/catalog`, `GET /api/profile/seeker`, `PUT /api/profile/seeker` | Tra cứu danh mục kỹ năng, xem và cập nhật hồ sơ ứng viên |
| **Jobs (public)** | `GET /api/jobs`, `GET /api/jobs/{job_id}` | Tra cứu, lọc danh sách và xem chi tiết tin tuyển dụng công khai |
| **Employer jobs** | `POST /api/jobs`, `PUT /api/jobs/{job_id}`, `DELETE /api/admin/jobs/{job_id}` | Tạo mới, cập nhật, đóng và xóa vĩnh viễn tin tuyển dụng |
| **Applications** | `POST /api/jobs/{job_id}/apply`, `GET /api/applications/mine` | Nộp đơn ứng tuyển và xem danh sách đơn đã nộp |

---

## Xác thực

Các endpoint được bảo vệ sử dụng cơ chế **JWT Bearer Token**. Sau khi đăng ký (`POST /api/auth/register`) hoặc đăng nhập (`POST /api/auth/login`), hệ thống trả về chuỗi `token` trong response body.

Khi gọi các endpoint yêu cầu xác thực, đính kèm token vào HTTP header `Authorization`:

```http
Authorization: Bearer <token>
```

Nếu thiếu header `Authorization` hoặc token không hợp lệ, hệ thống trả về `401 Unauthorized`.

---

## Phân quyền

### Phân loại Endpoint theo yêu cầu xác thực

#### Endpoint yêu cầu xác thực

| Endpoint | Method | Mục đích |
|---|---|---|
| `/api/auth/me` | `GET` | Lấy thông tin tài khoản đang đăng nhập |
| `/api/profile/seeker` | `GET` | Xem hồ sơ tìm việc của ứng viên |
| `/api/profile/seeker` | `PUT` | Tạo mới hoặc cập nhật hồ sơ tìm việc của ứng viên |
| `/api/jobs` | `POST` | Đăng tin tuyển dụng mới (yêu cầu `employer` đã xác thực) |
| `/api/jobs/{job_id}` | `PUT` | Chỉnh sửa tin tuyển dụng thuộc sở hữu (trong vòng 7 ngày) |
| `/api/admin/jobs/{job_id}` | `DELETE` | Đóng hoặc xóa vĩnh viễn (`?hard=true`) tin tuyển dụng |
| `/api/jobs/{job_id}/apply` | `POST` | Nộp đơn ứng tuyển vào tin tuyển dụng |
| `/api/applications/mine` | `GET` | Xem danh sách đơn ứng tuyển của ứng viên hiện tại |

#### Endpoint không yêu cầu xác thực

| Endpoint | Method | Mục đích |
|---|---|---|
| `/api/auth/register` | `POST` | Đăng ký tài khoản mới  |
| `/api/auth/login` | `POST` | Đăng nhập để nhận JWT token |
| `/api/skills/catalog` | `GET` | Lấy danh mục kỹ năng hợp lệ của hệ thống |
| `/api/jobs` | `GET` | Danh sách tin tuyển dụng đang mở  |
| `/api/jobs/{job_id}` | `GET` | Chi tiết tin tuyển dụng  |

### Vai trò hệ thống

- `job_seeker`: Ứng viên tìm việc, quản lý hồ sơ kỹ năng cá nhân và nộp đơn ứng tuyển.
- `employer`: Nhà tuyển dụng đăng mới và chỉnh sửa tin tuyển dụng do mình tạo.
- `admin`: Quản trị viên hệ thống, có quyền đóng hoặc xóa vĩnh viễn tin tuyển dụng.

### Ma trận phân quyền (RBAC)

| Protected Endpoint | `job_seeker` | `employer` | `admin` |
|---|---|---|---|
| `GET /api/auth/me` | Allow | Allow | Allow |
| `GET /api/profile/seeker` | Allow | Deny | Deny |
| `PUT /api/profile/seeker` | Allow | Deny | Deny |
| `POST /api/jobs` | Deny | Allow | Deny |
| `PUT /api/jobs/{job_id}` | Deny | Allow | Allow |
| `DELETE /api/admin/jobs/{job_id}` | Deny | Deny | Allow |
| `POST /api/jobs/{job_id}/apply` | Allow | Deny | Deny |
| `GET /api/applications/mine` | Allow | Deny | Deny |

---

## Quy tắc nghiệp vụ

| Rule ID | Module | Business Rule | Applied Endpoints |
|---|---|---|---|
| `BR-01` | Auth | Mỗi địa chỉ email chỉ được đăng ký một tài khoản duy nhất. | `POST /api/auth/register` |
| `BR-02` | Auth | Tài khoản tự đăng ký chỉ được phép mang vai trò `job_seeker` hoặc `employer`. | `POST /api/auth/register` |
| `BR-03` | Seeker profile | Kỹ năng chuyên môn trong hồ sơ ứng viên phải thuộc danh mục kỹ năng chuẩn của hệ thống. | `PUT /api/profile/seeker` |
| `BR-04` | Employer jobs | Nhà tuyển dụng chỉ được phép đăng tin tuyển dụng sau khi tài khoản đã xác thực email và được phê duyệt. | `POST /api/jobs` |
| `BR-05` | Employer jobs | Tin tuyển dụng chỉ được chỉnh sửa bởi chính nhà tuyển dụng đã tạo tin đó hoặc quản trị viên. | `PUT /api/jobs/{job_id}` |
| `BR-06` | Employer jobs | Tin tuyển dụng chỉ được phép chỉnh sửa trong vòng 7 ngày kể từ thời điểm tạo. | `PUT /api/jobs/{job_id}` |
| `BR-07` | Applications | Ứng viên chỉ được phép nộp đơn ứng tuyển sau khi đã xác thực địa chỉ email. | `POST /api/jobs/{job_id}/apply` |
| `BR-08` | Applications | Ứng viên chỉ được nộp đơn ứng tuyển vào các tin tuyển dụng đang mở nhận hồ sơ. | `POST /api/jobs/{job_id}/apply` |
| `BR-09` | Applications | Mỗi ứng viên chỉ được tạo tối đa một đơn ứng tuyển cho cùng một tin tuyển dụng. | `POST /api/jobs/{job_id}/apply` |

---

## Auth

### `POST /api/auth/register`

Tạo tài khoản người dùng mới (`job_seeker` hoặc `employer`) và trả về JWT token đăng nhập.

**Authentication:** None

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `name` | `string` | Yes |
| `email` | `string` | Yes |
| `password` | `string` | Yes |
| `role` | `string` | No |

**Response (200):**
```json
{
  "user": {
    "user_id": "string",
    "email": "string",
    "name": "string",
    "role": "string",
    "status": "string",
    "password_meets_policy": true,
    "auth_provider": "string",
    "profile_completed": false,
    "email_verified": false,
    "verification_sent_at": "string",
    "verification_expires_at": "string",
    "created_at": "2026-08-27T19:38:25.959731+00:00"
  },
  "token": "string",
  "verification_email_sent": true
}
```

**Error Responses:**
- `400 Bad Request` - Email đã tồn tại hoặc mật khẩu không đạt chính sách (tối thiểu 8 ký tự, có chữ thường, chữ hoa, ký tự đặc biệt)
- `422 Unprocessable Entity` - Thiếu trường bắt buộc, sai định dạng email hoặc giá trị `role` không hợp lệ

---

### `POST /api/auth/login`

Xác thực tài khoản hiện có bằng email và mật khẩu để nhận JWT token.

**Authentication:** None

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `email` | `string` | Yes |
| `password` | `string` | Yes |

**Response (200):**
```json
{
  "user": {
    "user_id": "string",
    "email": "string",
    "name": "string",
    "role": "string",
    "status": "string",
    "email_verified": true,
    "is_verified_employer": false,
    "password_meets_policy": true,
    "auth_provider": "string",
    "company_name": "string | null",
    "profile_completed": true,
    "created_at": "2026-08-27T19:38:25.959731+00:00"
  },
  "token": "string"
}
```

**Error Responses:**
- `401 Unauthorized` - Email chưa đăng ký hoặc mật khẩu không chính xác

---

### `GET /api/auth/me`

Trả về thông tin chi tiết của tài khoản đang đăng nhập.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Response (200):**
```json
{
  "user_id": "string",
  "email": "string",
  "name": "string",
  "role": "string",
  "status": "string",
  "email_verified": true,
  "is_verified_employer": false,
  "password_meets_policy": true,
  "auth_provider": "string",
  "company_name": "string | null",
  "profile_completed": true,
  "created_at": "2026-08-27T19:38:25.959731+00:00"
}
```

**Error Responses:**
- `401 Unauthorized` - Thiếu hoặc sai JWT token

---

## Seeker profile

### `GET /api/skills/catalog`

Lấy danh mục các kỹ năng hợp lệ được phép sử dụng trong hồ sơ ứng viên.

**Authentication:** None

**Response (200):**
```json
{
  "skills": ["string"]
}
```

---

### `GET /api/profile/seeker`

Lấy thông tin hồ sơ tìm việc của ứng viên hiện tại.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Response (200):**
```json
{
  "user_id": "string",
  "headline": "string | null",
  "summary": "string | null",
  "target_role": "string | null",
  "location": "string | null",
  "years_experience": "integer",
  "expected_salary": "string | null",
  "salary_currency": "string | null",
  "skills": ["string"],
  "tools": ["string"],
  "certifications": ["string"],
  "phone": "string | null",
  "linkedin": "string | null",
  "github": "string | null",
  "resume_filename": "string | null",
  "last_skill_gap": {
    "match_score": "number",
    "summary": "string",
    "strengths": ["string"],
    "missing_skills": ["string | object"]
  },
  "updated_at": "string"
}
```

`resume_filename` và `last_skill_gap` chỉ xuất hiện trong response khi đã có dữ liệu (sau khi upload CV / chạy phân tích skill gap); ngược lại server không trả các field này.

**Error Responses:**
- `401 Unauthorized` - Thiếu hoặc sai JWT token
- `403 Forbidden` - Không đủ quyền truy cập

---

### `PUT /api/profile/seeker`

Tạo mới hoặc cập nhật thông tin hồ sơ tìm việc của ứng viên hiện tại.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `headline` | `string` | No |
| `summary` | `string` | No |
| `target_role` | `string` | No |
| `location` | `string` | No |
| `years_experience` | `integer` | No |
| `expected_salary` | `string` | No |
| `salary_currency` | `string` | No |
| `skills` | `string[]` | No |
| `tools` | `string[]` | No |
| `certifications` | `string[]` | No |
| `phone` | `string` | No |
| `linkedin` | `string` | No |
| `github` | `string` | No |

**Response (200):**
```json
{
  "ok": true
}
```

**Error Responses:**
- `400 Bad Request` - Dữ liệu hồ sơ không hợp lệ
- `401 Unauthorized` - Thiếu hoặc sai JWT token
- `403 Forbidden` - Không đủ quyền truy cập
- `422 Unprocessable Entity` - Sai kiểu dữ liệu

---

## Jobs (public)

### `GET /api/jobs`

Lấy danh sách các tin tuyển dụng đang hoạt động (`is_active = true`), sắp xếp tin mới nhất lên đầu.

**Authentication:** Optional (truyền JWT Bearer token để lấy trạng thái `applied` của người dùng hiện tại)

**Query Parameters:**
- `q` (`string`, optional) - Từ khóa tìm kiếm theo tiêu đề hoặc mô tả công việc
- `skill` (`string`, optional) - Lọc các tin có `required_skills` chứa kỹ năng chỉ định

**Response (200):**
```json
[
  {
    "job_id": "string",
    "employer_id": "string",
    "company_name": "string",
    "title": "string",
    "description": "string",
    "location": "string",
    "job_type": "string",
    "experience_min": "integer",
    "experience_max": "integer",
    "required_skills": ["string"],
    "nice_to_have": ["string"],
    "salary_currency": "string",
    "salary_min": "integer",
    "salary_max": "integer",
    "salary_period": "string",
    "salary_visible": true,
    "salary_range": "string",
    "is_active": true,
    "created_at": "string",
    "updated_at": "string",
    "is_demo": true,
    "applied": false
  }
]
```

---

### `GET /api/jobs/{job_id}`

Lấy thông tin chi tiết của một tin tuyển dụng theo mã định danh.

**Authentication:** Optional (truyền JWT Bearer token để lấy trạng thái `applied` của người dùng hiện tại)

**Path Parameters:**
- `job_id` (`string`, required) - Mã định danh của tin tuyển dụng

**Response (200):**
```json
{
  "job_id": "string",
  "employer_id": "string",
  "company_name": "string",
  "title": "string",
  "description": "string",
  "location": "string",
  "job_type": "string",
  "experience_min": "integer",
  "experience_max": "integer",
  "required_skills": ["string"],
  "nice_to_have": ["string"],
  "salary_currency": "string",
  "salary_min": "integer",
  "salary_max": "integer",
  "salary_period": "string",
  "salary_visible": true,
  "salary_range": "string",
  "is_active": true,
  "created_at": "string",
  "updated_at": "string",
  "is_demo": true,
  "applied": false
}
```

**Error Responses:**
- `404 Not Found` - Không tìm thấy tin tuyển dụng tương ứng với `job_id`

---

## Employer jobs

### `POST /api/jobs`

Đăng tin tuyển dụng mới dành cho nhà tuyển dụng đã xác thực và được phê duyệt.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `title` | `string` | Yes |
| `description` | `string` | Yes |
| `location` | `string` | No |
| `job_type` | `string` | No |
| `experience_min` | `integer` | No |
| `experience_max` | `integer` | No |
| `required_skills` | `string[]` | No |
| `nice_to_have` | `string[]` | No |
| `salary_currency` | `string` | No |
| `salary_min` | `integer` | No |
| `salary_max` | `integer` | No |
| `salary_period` | `string` | No |
| `salary_visible` | `boolean` | No |
| `salary_range` | `string` | No |

**Response (200):**
```json
{
  "job_id": "string",
  "employer_id": "string",
  "company_name": "string",
  "title": "string",
  "description": "string",
  "location": "string",
  "job_type": "string",
  "experience_min": "integer",
  "experience_max": "integer",
  "required_skills": ["string"],
  "nice_to_have": ["string"],
  "salary_currency": "string",
  "salary_min": "integer",
  "salary_max": "integer",
  "salary_period": "string",
  "salary_visible": true,
  "salary_range": "string",
  "is_active": true,
  "created_at": "string"
}
```

**Error Responses:**
- `400 Bad Request` - Dữ liệu tin tuyển dụng không hợp lệ
- `401 Unauthorized` - Thiếu hoặc sai JWT token
- `403 Forbidden` - Không đủ quyền truy cập, tài khoản chưa xác thực email hoặc chưa được phê duyệt
- `422 Unprocessable Entity` - Thiếu trường bắt buộc hoặc sai kiểu dữ liệu

---

### `PUT /api/jobs/{job_id}`

Chỉnh sửa thông tin tin tuyển dụng thuộc sở hữu trong vòng 7 ngày kể từ lúc tạo.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Path Parameters:**
- `job_id` (`string`, required) - Mã định danh của tin tuyển dụng cần cập nhật

**Request Body:**

| Field | Type | Required |
|---|---|---|
| `title` | `string` | Yes |
| `description` | `string` | Yes |
| `location` | `string` | No |
| `job_type` | `string` | No |
| `experience_min` | `integer` | No |
| `experience_max` | `integer` | No |
| `required_skills` | `string[]` | No |
| `nice_to_have` | `string[]` | No |
| `salary_currency` | `string` | No |
| `salary_min` | `integer` | No |
| `salary_max` | `integer` | No |
| `salary_period` | `string` | No |
| `salary_visible` | `boolean` | No |
| `salary_range` | `string` | No |

**Response (200):**
```json
{
  "job_id": "string",
  "employer_id": "string",
  "company_name": "string",
  "title": "string",
  "description": "string",
  "location": "string",
  "job_type": "string",
  "experience_min": "integer",
  "experience_max": "integer",
  "required_skills": ["string"],
  "nice_to_have": ["string"],
  "salary_currency": "string",
  "salary_min": "integer",
  "salary_max": "integer",
  "salary_period": "string",
  "salary_visible": true,
  "salary_range": "string",
  "is_active": true,
  "created_at": "string",
  "updated_at": "string"
}
```

**Error Responses:**
- `400 Bad Request` - Dữ liệu không hợp lệ hoặc quá hạn 7 ngày
- `401 Unauthorized` - Thiếu hoặc sai JWT token
- `403 Forbidden` - Không đủ quyền truy cập
- `404 Not Found` - Không tìm thấy tin tuyển dụng
- `422 Unprocessable Entity` - Thiếu trường bắt buộc hoặc sai kiểu dữ liệu

---

### `DELETE /api/admin/jobs/{job_id}`

Đóng tin tuyển dụng hoặc xóa vĩnh viễn tin tuyển dụng cùng các đơn ứng tuyển liên quan.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Path Parameters:**
- `job_id` (`string`, required) - Mã định danh của tin tuyển dụng

**Query Parameters:**
- `hard` (`boolean`, optional) - Truyền `true` để xóa vĩnh viễn tin tuyển dụng và các đơn ứng tuyển đi kèm; mặc định là `false` (chỉ đóng tin).

**Response (200):**

Đóng tin (mặc định):
```json
{
  "ok": true
}
```

Xóa vĩnh viễn (`?hard=true`) - xóa tin và các đơn ứng tuyển đi kèm:
```json
{
  "ok": true,
  "hard": true,
  "applications_deleted": 0,
  "orphaned_files": 0
}
```

**Error Responses:**
- `401 Unauthorized` - Thiếu hoặc sai JWT token
- `403 Forbidden` - Không đủ quyền truy cập
- `404 Not Found` - Không tìm thấy tin tuyển dụng

---

## Applications

### `POST /api/jobs/{job_id}/apply`

Ứng viên nộp đơn ứng tuyển vào một tin tuyển dụng đang mở, tùy chọn đính kèm tệp CV riêng cho đơn ứng tuyển.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Path Parameters:**
- `job_id` (`string`, required) - Mã định danh của tin tuyển dụng

**Request Body (`multipart/form-data`):**

| Field | Type | Required |
|---|---|---|
| `resume` | `file` | No |

Tệp CV đính kèm cho đơn ứng tuyển. Chỉ chấp nhận định dạng PDF/DOC/DOCX.

**Response (200):**
```json
{
  "ok": true,
  "application_id": "string",
  "email_sent": true,
  "used_new_resume": false
}
```

Khi ứng viên đã từng nộp đơn vào cùng tin tuyển dụng, hệ thống không tạo đơn trùng và trả về:

```json
{
  "ok": true,
  "already": true,
  "email_sent": false
}
```

**Error Responses:**
- `400 Bad Request` - Tệp CV đính kèm không hợp lệ, sai định dạng hoặc file không có nội dung
- `401 Unauthorized` - Thiếu hoặc sai JWT token
- `403 Forbidden` - Không đủ quyền truy cập, chưa xác thực email hoặc vai trò không phải ứng viên
- `404 Not Found` - Không tìm thấy tin tuyển dụng hoặc tin đã ngừng nhận hồ sơ

---

### `GET /api/applications/mine`

Lấy danh sách toàn bộ các đơn ứng tuyển của ứng viên đang đăng nhập.

**Authentication:** Required (JWT Bearer token trong header `Authorization`)

**Response (200):**
```json
[
  {
    "application_id": "string",
    "job_id": "string",
    "user_id": "string",
    "employer_id": "string",
    "status": "string",
    "source": "string",
    "source_host": "string",
    "created_at": "string",
    "resume_path": "string | null",
    "resume_filename": "string | null",
    "job": {
      "job_id": "string",
      "employer_id": "string",
      "company_name": "string",
      "title": "string",
      "description": "string",
      "location": "string",
      "job_type": "string",
      "experience_min": "integer",
      "experience_max": "integer",
      "required_skills": ["string"],
      "nice_to_have": ["string"],
      "salary_currency": "string",
      "salary_min": "integer | null",
      "salary_max": "integer | null",
      "salary_period": "string",
      "salary_range": "string | null",
      "salary_visible": true,
      "is_active": true,
      "created_at": "string",
      "updated_at": "string",
      "is_demo": true
    }
  }
]
```

`job.updated_at` và `job.is_demo` là các trường tùy chọn (chỉ xuất hiện khi tin đã được cập nhật hoặc là tin mẫu).

**Error Responses:**
- `401 Unauthorized` - Thiếu hoặc sai JWT token
- `403 Forbidden` - Không đủ quyền truy cập

---

## Xử lý lỗi & Mã trạng thái

### Định dạng lỗi chuẩn

Các phản hồi lỗi nghiệp vụ, xác thực hoặc phân quyền (`400`, `401`, `403`, `404`) trả về JSON có trường `detail` kiểu chuỗi:

```json
{
  "detail": "string"
}
```

Các lỗi kiểm tra cấu trúc payload đầu vào (`422 Unprocessable Entity`) trả về mảng chi tiết vị trí trường lỗi:

```json
{
  "detail": [
    {
      "type": "string",
      "loc": ["body", "field_name"],
      "msg": "string"
    }
  ]
}
```

### Mã trạng thái HTTP

| Status Code | Name | Usage |
|---|---|---|
| `200` | `OK` | Yêu cầu được xử lý thành công |
| `400` | `Bad Request` | Dữ liệu không hợp lệ hoặc vi phạm quy tắc nghiệp vụ |
| `401` | `Unauthorized` | Thiếu token, token không hợp lệ hoặc sai thông tin đăng nhập |
| `403` | `Forbidden` | Không đủ quyền truy cập, chưa xác thực email hoặc thao tác trên dữ liệu của người khác |
| `404` | `Not Found` | Dữ liệu không tồn tại hoặc tin tuyển dụng đã ngừng nhận hồ sơ |
| `422` | `Unprocessable Entity` | Thiếu trường bắt buộc hoặc sai định dạng dữ liệu đầu vào |

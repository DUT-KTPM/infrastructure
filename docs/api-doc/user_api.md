# CSMS — User API Contract

Port `3001` · Database `user_db` · Neon `csms-user`. Đọc [quy ước chung](api_conventions.md) và [luồng tích hợp](integration_flows.md).

| Method | Endpoint | Quyền | Thành công |
|---|---|---|---|
| POST | `/api/auth/login` | PUBLIC | 200 |
| POST | `/api/auth/logout` | MANAGER, STAFF | 204 |
| GET | `/api/users` | MANAGER | 200 |
| POST | `/api/users` | MANAGER | 201 |
| PATCH | `/api/users/{id}` | MANAGER | 200 |
| PATCH | `/api/users/{id}/status` | MANAGER | 200 |
| GET | `/internal/users/{id}/auth-status` | menu, table, order, billing | 200 |


## POST `/api/auth/login`

**Quyền:** PUBLIC. Đăng nhập; chuẩn hóa username; không trả passwordHash.

**Thành công:** 200.

**Request schema**

```yaml

type: object
properties:
  username:
    type: string
    minLength: 1
    maxLength: 50
  password:
    type: string
    minLength: 1
    format: password
required:
- username
- password
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  accessToken:
    type: string
  tokenType:
    type: string
    enum:
    - Bearer
  expiresIn:
    type: integer
    minimum: 1
    maximum: 2147483647
  user:
    type: object
    properties:
      id:
        type: string
        format: uuid
      username:
        type: string
        maxLength: 50
      fullName:
        type: string
        maxLength: 100
      role:
        type: string
        enum:
        - MANAGER
        - STAFF
    required:
    - id
    - username
    - fullName
    - role
    additionalProperties: false
required:
- accessToken
- tokenType
- expiresIn
- user
additionalProperties: false

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `INTERNAL_SERVER_ERROR` (500), `INVALID_CREDENTIALS` (401), `VALIDATION_ERROR` (400).


## POST `/api/auth/logout`

**Quyền:** MANAGER, STAFF. Logout phía client: xóa token; endpoint 204 không thu hồi token đã cấp.

**Thành công:** 204.

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/users`

**Quyền:** MANAGER. Danh sách tài khoản, không chứa passwordHash.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `page` | query | Không | integer  |
| `limit` | query | Không | integer  |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: array
items:
  $ref: '#/components/schemas/User'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/api/users`

**Quyền:** MANAGER. Tạo tài khoản ACTIVE; hash mật khẩu bằng bcrypt.

**Thành công:** 201.

**Request schema**

```yaml

type: object
properties:
  username:
    type: string
    minLength: 1
    maxLength: 50
  password:
    type: string
    minLength: 8
    format: password
  fullName:
    type: string
    minLength: 1
    maxLength: 100
  role:
    type: string
    enum:
    - MANAGER
    - STAFF
required:
- username
- password
- fullName
- role
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/User'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `USERNAME_ALREADY_EXISTS` (409), `VALIDATION_ERROR` (400).


## PATCH `/api/users/{id}`

**Quyền:** MANAGER. Sửa họ tên, vai trò, username nếu cung cấp; body không rỗng.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  fullName:
    type: string
    minLength: 1
    maxLength: 100
  role:
    type: string
    enum:
    - MANAGER
    - STAFF
  username:
    type: string
    minLength: 1
    maxLength: 50
minProperties: 1
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/User'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `USERNAME_ALREADY_EXISTS` (409), `USER_NOT_FOUND` (404), `VALIDATION_ERROR` (400).


## PATCH `/api/users/{id}/status`

**Quyền:** MANAGER. Khóa/mở khóa tài khoản.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  status:
    type: string
    enum:
    - ACTIVE
    - LOCKED
required:
- status
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/User'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `USER_NOT_FOUND` (404), `VALIDATION_ERROR` (400).


## GET `/internal/users/{id}/auth-status`

**Quyền:** menu, table, order, billing. Trả role/status hiện tại; không gọi auth-status đệ quy.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  id:
    type: string
    format: uuid
  role:
    type: string
    enum:
    - MANAGER
    - STAFF
  status:
    type: string
    enum:
    - ACTIVE
    - LOCKED
required:
- id
- role
- status
additionalProperties: false

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `USER_NOT_FOUND` (404), `VALIDATION_ERROR` (400).


## Schema giao tiếp của service

Các `$ref` trỏ đến schema bên dưới hoặc OpenAPI cùng service. Schema wire không phải Domain Entity hoặc class DTO dùng chung xuyên repository. Request/response/internal API DTO của provider thuộc Presentation; DTO của consumer khi gọi service ngoài thuộc Infrastructure/external-dtos, được gateway map sang Application input/output.

```yaml

ErrorResponse:
  type: object
  properties:
    error:
      type: object
      properties:
        code:
          type: string
        message:
          type: string
        details:
          type: object
          nullable: true
          additionalProperties: true
      required:
      - code
      - message
      - details
      additionalProperties: false
  required:
  - error
  additionalProperties: false
User:
  type: object
  properties:
    id:
      type: string
      format: uuid
    username:
      type: string
      maxLength: 50
    fullName:
      type: string
      maxLength: 100
    role:
      type: string
      enum:
      - MANAGER
      - STAFF
    status:
      type: string
      enum:
      - ACTIVE
      - LOCKED
    createdAt: &id001
      type: string
      format: date-time
    updatedAt: *id001
  required:
  - id
  - username
  - fullName
  - role
  - status
  - createdAt
  - updatedAt
  additionalProperties: false

```

Đặc tả đầy đủ: [OpenAPI](openapi/user.openapi.yaml).
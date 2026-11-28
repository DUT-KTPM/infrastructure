# CSMS — Table API Contract

Port `3003` · Database `table_db` · Neon `csms-table`. Đọc [quy ước chung](api_conventions.md) và [luồng tích hợp](integration_flows.md).

| Method | Endpoint | Quyền | Thành công |
|---|---|---|---|
| GET | `/api/tables` | MANAGER, STAFF | 200 |
| GET | `/api/tables/{id}` | MANAGER, STAFF | 200 |
| POST | `/api/tables` | MANAGER | 201 |
| PATCH | `/api/tables/{id}` | MANAGER, STAFF | 200 |
| POST | `/api/tables/{id}/deactivate` | MANAGER, STAFF | 200 |
| POST | `/api/tables/{id}/activate` | MANAGER, STAFF | 200 |
| GET | `/internal/tables/{id}` | order, billing | 200 |
| POST | `/internal/tables/{id}/occupy` | order | 200 |
| POST | `/internal/tables/{id}/release` | order, billing | 200 |


## GET `/api/tables`

**Quyền:** MANAGER, STAFF. Danh sách bàn toàn quán.

**Thành công:** 200.

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: array
items:
  $ref: '#/components/schemas/Table'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/tables/{id}`

**Quyền:** MANAGER, STAFF. Chi tiết bàn.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Table'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/api/tables`

**Quyền:** MANAGER. Tạo bàn AVAILABLE.

**Thành công:** 201.

**Request schema**

```yaml

type: object
properties:
  name:
    type: string
    minLength: 1
    maxLength: 50
  capacity:
    type: integer
    minimum: 1
    maximum: 2147483647
required:
- name
- capacity
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Table'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_NAME_EXISTS` (409), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## PATCH `/api/tables/{id}`

**Quyền:** MANAGER, STAFF. Chỉ sửa tên/sức chứa; body không rỗng.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  name:
    type: string
    minLength: 1
    maxLength: 50
  capacity:
    type: integer
    minimum: 1
    maximum: 2147483647
minProperties: 1
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Table'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_NAME_EXISTS` (409), `TABLE_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/api/tables/{id}/deactivate`

**Quyền:** MANAGER, STAFF. AVAILABLE → INACTIVE.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Table'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_INVALID_STATE` (409), `TABLE_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/api/tables/{id}/activate`

**Quyền:** MANAGER, STAFF. INACTIVE → AVAILABLE.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Table'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_INVALID_STATE` (409), `TABLE_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/internal/tables/{id}`

**Quyền:** order, billing. Đọc trạng thái và chủ sở hữu hiện tại.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Table'

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/internal/tables/{id}/occupy`

**Quyền:** order. Atomic conditional update; cùng orderId trả 200; bàn khác chủ hoặc inactive trả 409.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  orderId:
    type: string
    format: uuid
required:
- orderId
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  id: &id001
    type: string
    format: uuid
  status:
    type: string
    enum:
    - OCCUPIED
  currentOrderId: *id001
required:
- id
- status
- currentOrderId
additionalProperties: false

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_INACTIVE` (409), `TABLE_NOT_FOUND` (404), `TABLE_OCCUPIED` (409), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/internal/tables/{id}/release`

**Quyền:** order, billing. Chỉ giải phóng nếu currentOrderId khớp; khác chủ trả released=false, không thay đổi bàn.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  orderId:
    type: string
    format: uuid
required:
- orderId
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  released:
    type: boolean
  status:
    type: string
    enum:
    - AVAILABLE
    - OCCUPIED
    - INACTIVE
  currentOrderId:
    type: string
    format: uuid
    nullable: true
required:
- released
- status
- currentOrderId
additionalProperties: false

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `TABLE_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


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
Table:
  type: object
  properties:
    id:
      type: string
      format: uuid
    name:
      type: string
      maxLength: 50
    capacity:
      type: integer
      minimum: 1
      maximum: 2147483647
    status:
      type: string
      enum:
      - AVAILABLE
      - OCCUPIED
      - INACTIVE
    currentOrderId:
      type: string
      format: uuid
      nullable: true
    createdAt: &id001
      type: string
      format: date-time
    updatedAt: *id001
  required:
  - id
  - name
  - capacity
  - status
  - currentOrderId
  - createdAt
  - updatedAt
  additionalProperties: false

```

Đặc tả đầy đủ: [OpenAPI](openapi/table.openapi.yaml).
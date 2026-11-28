# CSMS — Menu API Contract

Port `3002` · Database `menu_db` · Neon `csms-menu`. Đọc [quy ước chung](api_conventions.md) và [luồng tích hợp](integration_flows.md).

| Method | Endpoint | Quyền | Thành công |
|---|---|---|---|
| GET | `/api/products` | MANAGER, STAFF | 200 |
| GET | `/api/products/{id}` | MANAGER, STAFF | 200 |
| POST | `/api/products` | MANAGER | 201 |
| PATCH | `/api/products/{id}` | MANAGER | 200 |
| PATCH | `/api/products/{id}/status` | MANAGER | 200 |
| GET | `/internal/products/{id}` | order | 200 |


## GET `/api/products`

**Quyền:** MANAGER, STAFF. Tìm kiếm theo tên, lọc category/status; mặc định mọi trạng thái.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `search` | query | Không | string  |
| `category` | query | Không | string  |
| `status` | query | Không | string  |
| `page` | query | Không | integer  |
| `limit` | query | Không | integer  |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: array
items:
  $ref: '#/components/schemas/Product'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/products/{id}`

**Quyền:** MANAGER, STAFF. Chi tiết sản phẩm.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Product'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `PRODUCT_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/api/products`

**Quyền:** MANAGER. Tạo sản phẩm AVAILABLE; danh mục cố định.

**Thành công:** 201.

**Request schema**

```yaml

type: object
properties:
  name:
    type: string
    minLength: 1
    maxLength: 150
  description:
    type: string
    nullable: true
  sellingPrice:
    type: integer
    minimum: 1
    maximum: 9007199254740991
  category:
    type: string
    enum:
    - DRINK
    - CAKE
    - SNACK
  imageUrl:
    type: string
    nullable: true
required:
- name
- sellingPrice
- category
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Product'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## PATCH `/api/products/{id}`

**Quyền:** MANAGER. Sửa thông tin/giá; không cập nhật snapshot Order; body không rỗng.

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
    maxLength: 150
  description:
    type: string
    nullable: true
  sellingPrice:
    type: integer
    minimum: 1
    maximum: 9007199254740991
  category:
    type: string
    enum:
    - DRINK
    - CAKE
    - SNACK
  imageUrl:
    type: string
    nullable: true
minProperties: 1
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Product'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `PRODUCT_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## PATCH `/api/products/{id}/status`

**Quyền:** MANAGER. Ngừng bán/mở bán.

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
    - AVAILABLE
    - UNAVAILABLE
required:
- status
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Product'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `PRODUCT_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/internal/products/{id}`

**Quyền:** order. Giá và trạng thái hiện tại; UNAVAILABLE vẫn trả 200.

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
  name:
    type: string
    maxLength: 150
  sellingPrice:
    type: integer
    minimum: 1
    maximum: 9007199254740991
  status:
    type: string
    enum:
    - AVAILABLE
    - UNAVAILABLE
required:
- id
- name
- sellingPrice
- status
additionalProperties: false

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `PRODUCT_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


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
Product:
  type: object
  properties:
    id:
      type: string
      format: uuid
    name:
      type: string
      maxLength: 150
    description:
      type: string
      nullable: true
    sellingPrice:
      type: integer
      minimum: 1
      maximum: 9007199254740991
    category:
      type: string
      enum:
      - DRINK
      - CAKE
      - SNACK
    imageUrl:
      type: string
      nullable: true
    status:
      type: string
      enum:
      - AVAILABLE
      - UNAVAILABLE
    createdAt: &id001
      type: string
      format: date-time
    updatedAt: *id001
  required:
  - id
  - name
  - description
  - sellingPrice
  - category
  - imageUrl
  - status
  - createdAt
  - updatedAt
  additionalProperties: false

```

Đặc tả đầy đủ: [OpenAPI](openapi/menu.openapi.yaml).
# CSMS — Order API Contract

Port `3004` · Database `order_db` · Neon `csms-order`. Đọc [quy ước chung](api_conventions.md) và [luồng tích hợp](integration_flows.md).

| Method | Endpoint | Quyền | Thành công |
|---|---|---|---|
| POST | `/api/orders` | STAFF | 201 |
| GET | `/api/orders` | MANAGER, STAFF | 200 |
| GET | `/api/orders/active` | MANAGER, STAFF | 200 |
| GET | `/api/orders/{id}` | MANAGER, STAFF | 200 |
| POST | `/api/orders/{id}/items` | STAFF | 200 |
| PATCH | `/api/orders/{id}/items/{itemId}` | STAFF | 200 |
| DELETE | `/api/orders/{id}/items/{itemId}` | STAFF | 200 |
| POST | `/api/orders/{id}/cancel` | STAFF | 200 |
| GET | `/internal/orders/{id}` | billing | 200 |
| POST | `/internal/orders/{id}/prepare-checkout` | billing | 200 |
| POST | `/internal/orders/{id}/mark-paid` | billing | 200 |
| POST | `/internal/orders/{id}/abort-checkout` | billing | 200 |


## POST `/api/orders`

**Quyền:** STAFF. Tạo OPEN rỗng; actor từ JWT; lưu operation trước occupy; cùng key/actor/body trả cùng orderId.

**Thành công:** 201 / 202.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `Idempotency-Key` | header | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  tableId:
    type: string
    format: uuid
required:
- tableId
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Order'

```

**Response bổ sung**

```yaml

202:
  type: object
  properties:
    operationId: &id001
      type: string
      format: uuid
    orderId: *id001
    progress:
      type: string
    order:
      type: object
      properties:
        id: *id001
        tableId: *id001
        staffId: *id001
        status:
          type: string
          enum:
          - OPEN
          - PAID
          - CANCELLED
        version:
          type: integer
          minimum: 1
          maximum: 2147483647
        isCheckingOut:
          type: boolean
        items:
          type: array
          items:
            type: object
            properties:
              id: *id001
              productId: *id001
              productName:
                type: string
              unitPrice: &id002
                type: integer
                minimum: 1
                maximum: 9007199254740991
              quantity:
                type: integer
                minimum: 1
                maximum: 2147483647
              subtotal: *id002
            required:
            - id
            - productId
            - productName
            - unitPrice
            - quantity
            - subtotal
            additionalProperties: false
        totalAmount:
          type: integer
          minimum: 0
          maximum: 9007199254740991
        createdAt: &id003
          type: string
          format: date-time
        updatedAt: *id003
        closedAt:
          type: string
          format: date-time
          nullable: true
      required:
      - id
      - tableId
      - staffId
      - status
      - version
      - isCheckingOut
      - items
      - totalAmount
      - createdAt
      - updatedAt
      - closedAt
      additionalProperties: false
      nullable: true
  required:
  - operationId
  - orderId
  - progress
  - order
  additionalProperties: false

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `IDEMPOTENCY_KEY_REUSED` (409), `INTERNAL_SERVER_ERROR` (500), `TABLE_INACTIVE` (409), `TABLE_NOT_FOUND` (404), `TABLE_OCCUPIED` (409), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/orders`

**Quyền:** MANAGER, STAFF. Lịch sử; sắp xếp createdAt giảm dần, id làm tie-breaker.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `tableId` | query | Không | string uuid |
| `status` | query | Không | string  |
| `page` | query | Không | integer  |
| `limit` | query | Không | integer  |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: array
items:
  $ref: '#/components/schemas/Order'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/orders/active`

**Quyền:** MANAGER, STAFF. Đơn OPEN theo bàn; data:null nếu không có.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `tableId` | query | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  id: &id001
    type: string
    format: uuid
  tableId: *id001
  staffId: *id001
  status:
    type: string
    enum:
    - OPEN
    - PAID
    - CANCELLED
  version:
    type: integer
    minimum: 1
    maximum: 2147483647
  isCheckingOut:
    type: boolean
  items:
    type: array
    items:
      type: object
      properties:
        id: *id001
        productId: *id001
        productName:
          type: string
        unitPrice: &id002
          type: integer
          minimum: 1
          maximum: 9007199254740991
        quantity:
          type: integer
          minimum: 1
          maximum: 2147483647
        subtotal: *id002
      required:
      - id
      - productId
      - productName
      - unitPrice
      - quantity
      - subtotal
      additionalProperties: false
  totalAmount:
    type: integer
    minimum: 0
    maximum: 9007199254740991
  createdAt: &id003
    type: string
    format: date-time
  updatedAt: *id003
  closedAt:
    type: string
    format: date-time
    nullable: true
required:
- id
- tableId
- staffId
- status
- version
- isCheckingOut
- items
- totalAmount
- createdAt
- updatedAt
- closedAt
additionalProperties: false
nullable: true

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/orders/{id}`

**Quyền:** MANAGER, STAFF. Chi tiết đơn.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Order'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/api/orders/{id}/items`

**Quyền:** STAFF. Thêm số lượng; lấy giá chính thức từ Menu; gộp cùng productId và unitPrice.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  productId:
    type: string
    format: uuid
  quantity:
    type: integer
    minimum: 1
    maximum: 2147483647
  expectedVersion:
    type: integer
    minimum: 1
    maximum: 2147483647
required:
- productId
- quantity
- expectedVersion
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Order'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `CHECKOUT_IN_PROGRESS` (409), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_NOT_FOUND` (404), `PRODUCT_NOT_FOUND` (404), `PRODUCT_UNAVAILABLE` (409), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


## PATCH `/api/orders/{id}/items/{itemId}`

**Quyền:** STAFF. Quantity là số lượng tuyệt đối; giảm giữ giá; tăng phải kiểm tra Menu; giá đổi thì dùng Add Item.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |
| `itemId` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  quantity:
    type: integer
    minimum: 1
    maximum: 2147483647
  expectedVersion:
    type: integer
    minimum: 1
    maximum: 2147483647
required:
- quantity
- expectedVersion
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Order'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `CHECKOUT_IN_PROGRESS` (409), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_ITEM_NOT_FOUND` (404), `ORDER_NOT_FOUND` (404), `PRODUCT_NOT_FOUND` (404), `PRODUCT_PRICE_CHANGED` (409), `PRODUCT_UNAVAILABLE` (409), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


## DELETE `/api/orders/{id}/items/{itemId}`

**Quyền:** STAFF. Xóa dòng món; đơn rỗng vẫn OPEN.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |
| `itemId` | path | Có | string uuid |
| `expectedVersion` | query | Có | integer  |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Order'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `CHECKOUT_IN_PROGRESS` (409), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_ITEM_NOT_FOUND` (404), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


## POST `/api/orders/{id}/cancel`

**Quyền:** STAFF. Lưu CANCELLED và tiến độ cùng transaction, sau đó release; retry cùng key không tăng version.

**Thành công:** 200 / 202.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |
| `Idempotency-Key` | header | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  expectedVersion:
    type: integer
    minimum: 1
    maximum: 2147483647
required:
- expectedVersion
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Order'

```

**Response bổ sung**

```yaml

202:
  type: object
  properties:
    operationId: &id001
      type: string
      format: uuid
    orderId: *id001
    progress:
      type: string
    order:
      type: object
      properties:
        id: *id001
        tableId: *id001
        staffId: *id001
        status:
          type: string
          enum:
          - OPEN
          - PAID
          - CANCELLED
        version:
          type: integer
          minimum: 1
          maximum: 2147483647
        isCheckingOut:
          type: boolean
        items:
          type: array
          items:
            type: object
            properties:
              id: *id001
              productId: *id001
              productName:
                type: string
              unitPrice: &id002
                type: integer
                minimum: 1
                maximum: 9007199254740991
              quantity:
                type: integer
                minimum: 1
                maximum: 2147483647
              subtotal: *id002
            required:
            - id
            - productId
            - productName
            - unitPrice
            - quantity
            - subtotal
            additionalProperties: false
        totalAmount:
          type: integer
          minimum: 0
          maximum: 9007199254740991
        createdAt: &id003
          type: string
          format: date-time
        updatedAt: *id003
        closedAt:
          type: string
          format: date-time
          nullable: true
      required:
      - id
      - tableId
      - staffId
      - status
      - version
      - isCheckingOut
      - items
      - totalAmount
      - createdAt
      - updatedAt
      - closedAt
      additionalProperties: false
      nullable: true
  required:
  - operationId
  - orderId
  - progress
  - order
  additionalProperties: false

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `CHECKOUT_IN_PROGRESS` (409), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `IDEMPOTENCY_KEY_REUSED` (409), `INTERNAL_SERVER_ERROR` (500), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


## GET `/internal/orders/{id}`

**Quyền:** billing. Đọc snapshot cho preview/reconciliation; có checkoutId kỹ thuật.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  id: &id001
    type: string
    format: uuid
  tableId: *id001
  staffId: *id001
  status:
    type: string
    enum:
    - OPEN
    - PAID
    - CANCELLED
  version:
    type: integer
    minimum: 1
    maximum: 2147483647
  isCheckingOut:
    type: boolean
  items:
    type: array
    items:
      type: object
      properties:
        id: *id001
        productId: *id001
        productName:
          type: string
        unitPrice: &id002
          type: integer
          minimum: 1
          maximum: 9007199254740991
        quantity:
          type: integer
          minimum: 1
          maximum: 2147483647
        subtotal: *id002
      required:
      - id
      - productId
      - productName
      - unitPrice
      - quantity
      - subtotal
      additionalProperties: false
  totalAmount:
    type: integer
    minimum: 0
    maximum: 9007199254740991
  createdAt: &id003
    type: string
    format: date-time
  updatedAt: *id003
  closedAt:
    type: string
    format: date-time
    nullable: true
  checkoutId:
    type: string
    format: uuid
    nullable: true
required:
- id
- tableId
- staffId
- status
- version
- isCheckingOut
- items
- totalAmount
- createdAt
- updatedAt
- closedAt
- checkoutId
additionalProperties: false

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/internal/orders/{id}/prepare-checkout`

**Quyền:** billing. Khóa đơn OPEN không rỗng với version đúng; cùng checkoutId đang khóa trả snapshot trước khi kiểm tra version.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  checkoutId:
    type: string
    format: uuid
  expectedVersion:
    type: integer
    minimum: 1
    maximum: 2147483647
required:
- checkoutId
- expectedVersion
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  orderId: &id001
    type: string
    format: uuid
  tableId: *id001
  checkoutId: *id001
  status:
    type: string
    enum:
    - OPEN
  version:
    type: integer
    minimum: 1
    maximum: 2147483647
  items:
    type: array
    items:
      type: object
      properties:
        productName:
          type: string
        unitPrice: &id002
          type: integer
          minimum: 1
          maximum: 9007199254740991
        quantity:
          type: integer
          minimum: 1
          maximum: 2147483647
      required:
      - productName
      - unitPrice
      - quantity
      additionalProperties: false
  totalAmount: *id002
required:
- orderId
- tableId
- checkoutId
- status
- version
- items
- totalAmount
additionalProperties: false

```

**Lỗi:** `CHECKOUT_IN_PROGRESS` (409), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `INVALID_CHECKOUT_ID` (409), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_IS_EMPTY` (422), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


## POST `/internal/orders/{id}/mark-paid`

**Quyền:** billing. Chỉ khóa đúng checkoutId; PAID cùng ID trả thành công không đổi version/closedAt.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  checkoutId:
    type: string
    format: uuid
required:
- checkoutId
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  orderId:
    type: string
    format: uuid
  status:
    type: string
    enum:
    - PAID
  version:
    type: integer
    minimum: 1
    maximum: 2147483647
  closedAt:
    type: string
    format: date-time
required:
- orderId
- status
- version
- closedAt
additionalProperties: false

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `INVALID_CHECKOUT_ID` (409), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


## POST `/internal/orders/{id}/abort-checkout`

**Quyền:** billing. Chỉ trước khi ghi nhận hóa đơn; không mở khóa checkout khác; retry an toàn.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  checkoutId:
    type: string
    format: uuid
required:
- checkoutId
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  orderId:
    type: string
    format: uuid
  aborted:
    type: boolean
  version:
    type: integer
    minimum: 1
    maximum: 2147483647
  isCheckingOut:
    type: boolean
required:
- orderId
- aborted
- version
- isCheckingOut
additionalProperties: false

```

**Lỗi:** `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `INVALID_CHECKOUT_ID` (409), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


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
Order:
  type: object
  properties:
    id: &id001
      type: string
      format: uuid
    tableId: *id001
    staffId: *id001
    status:
      type: string
      enum:
      - OPEN
      - PAID
      - CANCELLED
    version:
      type: integer
      minimum: 1
      maximum: 2147483647
    isCheckingOut:
      type: boolean
    items:
      type: array
      items:
        type: object
        properties:
          id: *id001
          productId: *id001
          productName:
            type: string
          unitPrice: &id002
            type: integer
            minimum: 1
            maximum: 9007199254740991
          quantity:
            type: integer
            minimum: 1
            maximum: 2147483647
          subtotal: *id002
        required:
        - id
        - productId
        - productName
        - unitPrice
        - quantity
        - subtotal
        additionalProperties: false
    totalAmount:
      type: integer
      minimum: 0
      maximum: 9007199254740991
    createdAt: &id003
      type: string
      format: date-time
    updatedAt: *id003
    closedAt:
      type: string
      format: date-time
      nullable: true
  required:
  - id
  - tableId
  - staffId
  - status
  - version
  - isCheckingOut
  - items
  - totalAmount
  - createdAt
  - updatedAt
  - closedAt
  additionalProperties: false

```

Đặc tả đầy đủ: [OpenAPI](openapi/order.openapi.yaml).
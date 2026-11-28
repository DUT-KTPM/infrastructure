# CSMS — Billing API Contract

Port `3005` · Database `billing_db` · Neon `csms-billing`. Đọc [quy ước chung](api_conventions.md) và [luồng tích hợp](integration_flows.md).

| Method | Endpoint | Quyền | Thành công |
|---|---|---|---|
| GET | `/api/billing/orders/{id}/preview` | STAFF | 200 |
| POST | `/api/billing/orders/{id}/checkout` | STAFF | 201 |
| GET | `/api/billing/checkouts/{id}` | STAFF | 200 |
| GET | `/api/billing/invoices` | MANAGER | 200 |
| GET | `/api/billing/invoices/{id}` | MANAGER | 200 |
| GET | `/api/billing/revenue/daily` | MANAGER | 200 |


## GET `/api/billing/orders/{id}/preview`

**Quyền:** STAFF. Đọc Order OPEN không rỗng; không khóa, không ghi nhận tiền.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Preview'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `CHECKOUT_IN_PROGRESS` (409), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_IS_EMPTY` (422), `ORDER_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## POST `/api/billing/orders/{id}/checkout`

**Quyền:** STAFF. Idempotency-Key = checkoutId; xác nhận thủ công; khóa Order, kiểm tra tổng tiền, ghi hóa đơn, mark-paid, release.

**Thành công:** 201 / 202, 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |
| `Idempotency-Key` | header | Có | string uuid |

**Request schema**

```yaml

type: object
properties:
  paymentMethod:
    type: string
    enum:
    - CASH
    - BANK_TRANSFER
  expectedOrderVersion:
    type: integer
    minimum: 1
    maximum: 2147483647
  expectedTotal:
    type: integer
    minimum: 1
    maximum: 9007199254740991
required:
- paymentMethod
- expectedOrderVersion
- expectedTotal
additionalProperties: false

```

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Checkout'

```

**Response bổ sung**

```yaml

202:
  $ref: '#/components/schemas/Checkout'
200:
  $ref: '#/components/schemas/Checkout'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `CHECKOUT_IN_PROGRESS` (409), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `IDEMPOTENCY_KEY_REUSED` (409), `INTERNAL_SERVER_ERROR` (500), `ORDER_ALREADY_CANCELLED` (409), `ORDER_ALREADY_PAID` (409), `ORDER_IS_EMPTY` (422), `ORDER_NOT_FOUND` (404), `PAYMENT_AMOUNT_CHANGED` (409), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400), `VERSION_CONFLICT` (409).


## GET `/api/billing/checkouts/{id}`

**Quyền:** STAFF. Chỉ Staff khởi tạo checkout được xem tiến độ; không yêu cầu thu tiền lại.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Checkout'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `CHECKOUT_NOT_FOUND` (404), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/billing/invoices`

**Quyền:** MANAGER. Danh sách hóa đơn đã ghi nhận; paidAt giảm dần.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `date` | query | Không | string date |
| `page` | query | Không | integer  |
| `limit` | query | Không | integer  |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: array
items:
  $ref: '#/components/schemas/Invoice'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/billing/invoices/{id}`

**Quyền:** MANAGER. Chi tiết hóa đơn bất biến.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `id` | path | Có | string uuid |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

$ref: '#/components/schemas/Invoice'

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `INVOICE_NOT_FOUND` (404), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


## GET `/api/billing/revenue/daily`

**Quyền:** MANAGER. Tổng doanh thu theo ngày Asia/Ho_Chi_Minh; chỉ hóa đơn đã ghi nhận.

**Thành công:** 200.

**Parameters**

| Tên | Vị trí | Bắt buộc | Kiểu |
|---|---|---|---|
| `date` | query | Có | string date |

**Response schema** (trong `data`, thêm `meta` nếu phân trang)

```yaml

type: object
properties:
  date:
    type: string
    format: date
  timezone:
    type: string
    enum:
    - Asia/Ho_Chi_Minh
  totalRevenue: &id001
    type: integer
    minimum: 0
    maximum: 9007199254740991
  invoiceCount:
    type: integer
    minimum: 0
    maximum: 9007199254740991
  cashRevenue: *id001
  bankTransferRevenue: *id001
required:
- date
- timezone
- totalRevenue
- invoiceCount
- cashRevenue
- bankTransferRevenue
additionalProperties: false

```

**Lỗi:** `ACCOUNT_LOCKED` (403), `DEPENDENCY_UNAVAILABLE` (503), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `UNAUTHORIZED` (401), `VALIDATION_ERROR` (400).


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
Invoice:
  type: object
  properties: &id003
    id: &id001
      type: string
      format: uuid
    orderId: *id001
    tableId: *id001
    staffId: *id001
    items:
      type: array
      items:
        type: object
        properties:
          productName: &id005
            type: string
          unitPrice: &id002
            type: integer
            minimum: 1
            maximum: 9007199254740991
          quantity: &id006
            type: integer
            minimum: 1
            maximum: 2147483647
        required:
        - productName
        - unitPrice
        - quantity
        additionalProperties: false
    totalAmount: *id002
    paymentMethod:
      type: string
      enum:
      - CASH
      - BANK_TRANSFER
    paidAt:
      type: string
      format: date-time
  required: &id004
  - id
  - orderId
  - tableId
  - staffId
  - items
  - totalAmount
  - paymentMethod
  - paidAt
  additionalProperties: false
Checkout:
  type: object
  properties:
    checkoutId: *id001
    progress:
      type: string
      enum:
      - PENDING
      - ORDER_LOCKED
      - INVOICE_CREATED
      - ORDER_PAID
      - TABLE_RELEASED
      - COMPLETED
      - ABORTED
    invoice:
      type: object
      properties: *id003
      required: *id004
      additionalProperties: false
      nullable: true
  required:
  - checkoutId
  - progress
  - invoice
  additionalProperties: false
Preview:
  type: object
  properties:
    orderId: *id001
    orderVersion:
      type: integer
      minimum: 1
      maximum: 2147483647
    items:
      type: array
      items:
        type: object
        properties:
          productName: *id005
          unitPrice: *id002
          quantity: *id006
          subtotal: *id002
        required:
        - productName
        - unitPrice
        - quantity
        - subtotal
        additionalProperties: false
    totalAmount: *id002
  required:
  - orderId
  - orderVersion
  - items
  - totalAmount
  additionalProperties: false

```

Đặc tả đầy đủ: [OpenAPI](openapi/billing.openapi.yaml).
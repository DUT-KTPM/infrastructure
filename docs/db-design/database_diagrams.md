# 08 — Database Diagrams | CSMS

5 ERD độc lập, 8 bảng, 2 FK thực sự. UUID tham chiếu xuyên service chỉ là logical reference. Mermaid có thể xem trên GitHub hoặc trình hỗ trợ Mermaid.

## 1. User — user_db / csms-user

```mermaid
erDiagram
 USERS {
  uuid id PK
  varchar username UK
  varchar password_hash
  varchar full_name
  varchar role
  varchar status
  timestamptz created_at
  timestamptz updated_at
 }
```

## 2. Menu — menu_db / csms-menu

```mermaid
erDiagram
 PRODUCTS {
  uuid id PK
  varchar name
  text description
  varchar category "DRINK, CAKE, SNACK"
  bigint selling_price
  text image_url
  varchar status
  timestamptz created_at
  timestamptz updated_at
 }
```

Category cố định: Nước, Bánh ngọt, Ăn vặt. Không có bảng categories.

## 3. Table — table_db / csms-table

```mermaid
erDiagram
 TABLES {
  uuid id PK
  varchar name UK
  integer capacity
  varchar status
  uuid current_order_id UK "Logical reference; nullable"
  timestamptz created_at
  timestamptz updated_at
 }
```

## 4. Order — order_db / csms-order

```mermaid
erDiagram
 ORDERS ||--o{ ORDER_ITEMS : contains
 ORDERS {
  uuid id PK
  uuid table_id "Logical reference"
  uuid staff_id "Logical reference"
  varchar status
  integer version
  uuid checkout_id UK "Nullable"
  timestamptz created_at
  timestamptz updated_at
  timestamptz closed_at
 }
 ORDER_ITEMS {
  uuid id PK
  uuid order_id FK
  uuid product_id "Logical reference"
  varchar product_name
  bigint unit_price
  integer quantity
 }
 ORDER_OPERATIONS {
  uuid id PK "Request ID"
  uuid order_id "No FK"
  uuid table_id "Logical reference"
  varchar operation_type
  varchar progress
  jsonb request_payload
  text last_error
  timestamptz created_at
  timestamptz updated_at
 }
```

Partial unique index `orders(table_id) WHERE status='OPEN'`. Composite UNIQUE trên `(order_id, product_id, unit_price)`. Order operations có thể tồn tại trước Order nên không có FK.

## 5. Billing — billing_db / csms-billing

```mermaid
erDiagram
 INVOICES o|--o| CHECKOUT_PROCESSES : references
 INVOICES {
  uuid id PK
  uuid order_id UK "Logical reference"
  uuid table_id
  uuid staff_id
  jsonb items
  bigint total_amount
  varchar payment_method
  timestamptz paid_at
 }
 CHECKOUT_PROCESSES {
  uuid id PK "Checkout ID"
  uuid order_id
  uuid invoice_id FK,UK "Nullable"
  uuid staff_id
  varchar payment_method
  bigint expected_total
  integer expected_order_version
  varchar progress
  text last_error
  timestamptz created_at
  timestamptz updated_at
 }
```

Partial unique index trên order_id cho checkout chưa COMPLETED/ABORTED.

## 6. Data ownership và tham chiếu logic

```mermaid
flowchart LR
 subgraph U[user_db]
  users
 end
 subgraph M[menu_db]
  products
 end
 subgraph T[table_db]
  tables
 end
 subgraph O[order_db]
  orders
  order_items -->|FK order_id| orders
  order_operations -.->|order_id, no FK| orders
 end
 subgraph B[billing_db]
  checkout_processes -->|FK invoice_id| invoices
 end
 orders -.->|staff_id| users
 orders -.->|table_id| tables
 tables -.->|current_order_id| orders
 order_items -.->|product_id| products
 order_operations -.->|table_id| tables
 invoices -.->|order_id| orders
 invoices -.->|staff_id| users
 invoices -.->|table_id| tables
 checkout_processes -.->|order_id| orders
 checkout_processes -.->|staff_id| users
 orders -.->|checkout_id| checkout_processes
```

Nét liền: FK nội bộ. Nét đứt: tham chiếu ID logic, không phải kết nối SQL hoặc dependency graph của HTTP. Các project Neon tách biệt.

## 7. BaseOrmEntity và Clean Architecture

```mermaid
classDiagram
 class BaseOrmEntity {
  <<abstract>>
  +id: string
 }
 class AuditableOrmEntity {
  <<abstract>>
  +createdAt: Date
  +updatedAt: Date
 }
 BaseOrmEntity <|-- AuditableOrmEntity
 AuditableOrmEntity <|-- OrderOrmEntity
 BaseOrmEntity <|-- OrderItemOrmEntity
 AuditableOrmEntity <|-- OrderOperationOrmEntity
```

Sơ đồ là phương án ORM base tùy chọn khi cần, không bắt buộc tạo lớp cha. Toàn bộ các class trong sơ đồ trên thuộc Infrastructure Layer của Order Service, không tạo bảng riêng cho abstract class. Không dùng Domain BaseEntity, không chia sẻ base class xuyên service.

```mermaid
flowchart TD
 subgraph D[Domain Layer]
  Order
  OrderItem
  IOrderRepository
 end
 subgraph A[Application Layer]
  UseCase --> IOrderRepository
 end
 subgraph I[Infrastructure Layer]
  Repo[PostgresOrderRepository] -. implements .-> IOrderRepository
  Repo --> Mapper[OrderMapper]
  Mapper --> Order
  Mapper --> OrderItem
  Mapper --> ORM[OrderOrmEntity / OrderItemOrmEntity]
  Repo --> Driver[TypeORM Repository / EntityManager / Driver]
  ORM -. mapping metadata .-> Driver
 end
 Driver --> DB[(Neon order_db)]
```

BaseOrmEntity chỉ khai báo metadata ánh xạ; Repository/EntityManager/driver mới thực thi SQL. Không sử dụng Active Record.

## 8. State và phục hồi tiến trình

```mermaid
stateDiagram-v2
 [*] --> OPEN
 OPEN --> PAID: Valid checkout
 OPEN --> CANCELLED: Cancel
 PAID --> [*]
 CANCELLED --> [*]
```

Checkout lock là checkout_id, không phải trạng thái thứ tư.

```mermaid
flowchart LR
 P[PENDING] --> L[ORDER_LOCKED] --> I[INVOICE_CREATED] --> O[ORDER_PAID] --> T[TABLE_RELEASED] --> C[COMPLETED]
 P --> A[ABORTED]
 L --> A
```

ABORTED chỉ khi chưa ghi nhận tiền và đã xác nhận an toàn. Mốc tiến trình không thay thế cơ chế serialize/retry; xem database_schema.md. Các sơ đồ là thiết kế, chưa kiểm thử render hoặc chạy trên Neon.

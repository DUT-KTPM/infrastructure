# 08 — Database Schema | CSMS

Nguồn thiết kế: các quyết định giai đoạn 1–8 đã thống nhất trong trao đổi. DDL dưới đây đồng bộ với `database_schema.sql`. 5 database độc lập, 8 bảng, 2 FK nội bộ. Mỗi `id` UUID do ứng dụng sinh. Các cột không ghi NOT NULL có thể NULL. Không có bảng categories hoặc base_entity.

**BaseOrmEntity chỉ ở Infrastructure Layer** (`src/infrastructure/persistence/entities/`), không ở Domain. Khi cần ORM base, OrderOrmEntity và OrderOperationOrmEntity có thể kế thừa AuditableOrmEntity, OrderItemOrmEntity có thể kế thừa BaseOrmEntity; mapper chuyển đổi Domain ↔ ORM. Không dùng chung BaseOrmEntity giữa các service. Xem `database_overview.md`.

## User — `user_db`

`users`: username duy nhất, chuẩn hóa chữ thường; password_hash không trả về API; role MANAGER/STAFF độc lập, status ACTIVE/LOCKED. Không có bảng role/permission. Logout tức thời chưa được cam kết nếu chỉ dùng JWT.

```sql
BEGIN;
CREATE TABLE users (
 id uuid PRIMARY KEY,
 username varchar(50) NOT NULL UNIQUE CHECK (username = lower(btrim(username)) AND username <> ''),
 password_hash varchar(255) NOT NULL,
 full_name varchar(100) NOT NULL,
 role varchar(20) NOT NULL CHECK (role IN ('MANAGER','STAFF')),
 status varchar(20) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE','LOCKED')),
 created_at timestamptz NOT NULL DEFAULT now(),
 updated_at timestamptz NOT NULL DEFAULT now()
);
COMMIT;
```

## Menu — `menu_db`

`products`: category là enum nghiệp vụ DRINK/Nước, CAKE/Bánh ngọt, SNACK/Ăn vặt. Không quản lý CRUD danh mục. Giá dương, trạng thái AVAILABLE/UNAVAILABLE. Không có category_id hay FK. Giá mới chỉ áp dụng phần sản phẩm mới thêm vào đơn.

```sql
BEGIN;
CREATE TABLE products (
 id uuid PRIMARY KEY,
 name varchar(150) NOT NULL,
 description text,
 category varchar(20) NOT NULL CHECK (category IN ('DRINK','CAKE','SNACK')),
 selling_price bigint NOT NULL CHECK (selling_price BETWEEN 1 AND 9007199254740991),
 image_url text,
 status varchar(20) NOT NULL DEFAULT 'AVAILABLE' CHECK (status IN ('AVAILABLE','UNAVAILABLE')),
 created_at timestamptz NOT NULL DEFAULT now(),
 updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_products_category ON products(category);
COMMIT;
```

## Table — `table_db`

`tables`: current_order_id là tham chiếu logic, không phải FK. OCCUPIED bắt buộc có ID, AVAILABLE/INACTIVE bắt buộc NULL. Không deactivate bàn đang OCCUPIED. Tên bàn duy nhất; capacity dương.

```sql
BEGIN;
CREATE TABLE tables (
 id uuid PRIMARY KEY,
 name varchar(50) NOT NULL UNIQUE,
 capacity integer NOT NULL CHECK (capacity > 0),
 status varchar(20) NOT NULL DEFAULT 'AVAILABLE',
 current_order_id uuid UNIQUE,
 created_at timestamptz NOT NULL DEFAULT now(),
 updated_at timestamptz NOT NULL DEFAULT now(),
 CHECK ((status = 'OCCUPIED' AND current_order_id IS NOT NULL) OR
 (status IN ('AVAILABLE','INACTIVE') AND current_order_id IS NULL))
);
COMMIT;
```

## Order — `order_db`

`orders`: OPEN/PAID/CANCELLED; checkout_id khóa kỹ thuật, giữ lại sau PAID để retry. `order_items`: FK order_id nội bộ, product_id là tham chiếu logic; snapshot tên và giá; gộp theo order_id + product_id + unit_price. Không lưu subtotal hay total. `order_operations`: id là request ID ổn định, payload chứa tham số bất biến (ví dụ staffId, tableId); không FK order_id vì phải ghi trước khi Order tồn tại. Không đưa operation vào Domain Aggregate. Partial unique index bảo đảm tối đa một OPEN/bàn; index UNIQUE trên items đã hỗ trợ truy vấn theo order_id nên không thêm index trùng.

```sql
BEGIN;
CREATE TABLE orders (
 id uuid PRIMARY KEY,
 table_id uuid NOT NULL,
 staff_id uuid NOT NULL,
 status varchar(20) NOT NULL DEFAULT 'OPEN' CHECK (status IN ('OPEN','PAID','CANCELLED')),
 version integer NOT NULL DEFAULT 1 CHECK (version >= 1),
 checkout_id uuid UNIQUE,
 created_at timestamptz NOT NULL DEFAULT now(),
 updated_at timestamptz NOT NULL DEFAULT now(),
 closed_at timestamptz,
 CHECK ((status = 'OPEN' AND closed_at IS NULL) OR (status IN ('PAID','CANCELLED') AND closed_at IS NOT NULL)),
 CHECK (status <> 'PAID' OR checkout_id IS NOT NULL),
 CHECK (status <> 'CANCELLED' OR checkout_id IS NULL)
);
CREATE UNIQUE INDEX uq_orders_open_table ON orders(table_id) WHERE status = 'OPEN';
CREATE INDEX idx_orders_table_created ON orders(table_id, created_at DESC);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE TABLE order_items (
 id uuid PRIMARY KEY,
 order_id uuid NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
 product_id uuid NOT NULL,
 product_name varchar(150) NOT NULL,
 unit_price bigint NOT NULL CHECK (unit_price BETWEEN 1 AND 9007199254740991),
 quantity integer NOT NULL CHECK (quantity > 0),
 UNIQUE (order_id, product_id, unit_price)
);
-- The unique index above already supports order_id prefix lookups.
CREATE TABLE order_operations (
 id uuid PRIMARY KEY,
 order_id uuid NOT NULL,
 table_id uuid NOT NULL,
 operation_type varchar(20) NOT NULL CHECK (operation_type IN ('CREATE_ORDER','CANCEL_ORDER')),
 progress varchar(30) NOT NULL DEFAULT 'PENDING',
 request_payload jsonb NOT NULL CHECK (jsonb_typeof(request_payload) = 'object'),
 last_error text,
 created_at timestamptz NOT NULL DEFAULT now(),
 updated_at timestamptz NOT NULL DEFAULT now(),
 CHECK ((operation_type = 'CREATE_ORDER' AND progress IN ('PENDING','TABLE_OCCUPIED','ORDER_SAVED','COMPLETED','COMPENSATED','FAILED')) OR
 (operation_type = 'CANCEL_ORDER' AND progress IN ('PENDING','ORDER_SAVED','COMPLETED','FAILED')))
);
CREATE INDEX idx_order_operations_pending ON order_operations(updated_at)
 WHERE progress NOT IN ('COMPLETED','COMPENSATED','FAILED');
COMMIT;
```

## Billing — `billing_db`

`invoices`: order_id duy nhất; snapshot JSONB không rỗng, tổng >0, paid_at ghi thời điểm nhận thanh toán. staff_id là nhân viên thu tiền. `checkout_processes`: id là checkout ID ổn định, invoice_id nullable FK nội bộ, expected_total/version để chống thay đổi sau preview. Chỉ một checkout chưa kết thúc mỗi order. Invoice bất biến ở Domain/Repository, không có API sửa/xóa. JSONB cần validate từng phần tử và tổng trong Domain; constraint chỉ kiểm tra array không rỗng.

```sql
BEGIN;
CREATE TABLE invoices (
 id uuid PRIMARY KEY,
 order_id uuid NOT NULL UNIQUE,
 table_id uuid NOT NULL,
 staff_id uuid NOT NULL,
 items jsonb NOT NULL CHECK (CASE WHEN jsonb_typeof(items) = 'array' THEN jsonb_array_length(items) > 0 ELSE false END),
 total_amount bigint NOT NULL CHECK (total_amount BETWEEN 1 AND 9007199254740991),
 payment_method varchar(20) NOT NULL CHECK (payment_method IN ('CASH','BANK_TRANSFER')),
 paid_at timestamptz NOT NULL
);
CREATE INDEX idx_invoices_paid_at ON invoices(paid_at);
CREATE TABLE checkout_processes (
 id uuid PRIMARY KEY,
 order_id uuid NOT NULL,
 invoice_id uuid UNIQUE REFERENCES invoices(id) ON DELETE RESTRICT,
 staff_id uuid NOT NULL,
 payment_method varchar(20) NOT NULL CHECK (payment_method IN ('CASH','BANK_TRANSFER')),
 expected_total bigint NOT NULL CHECK (expected_total BETWEEN 1 AND 9007199254740991),
 expected_order_version integer NOT NULL CHECK (expected_order_version >= 1),
 progress varchar(30) NOT NULL DEFAULT 'PENDING' CHECK (progress IN ('PENDING','ORDER_LOCKED','INVOICE_CREATED','ORDER_PAID','TABLE_RELEASED','COMPLETED','ABORTED')),
 last_error text,
 created_at timestamptz NOT NULL DEFAULT now(),
 updated_at timestamptz NOT NULL DEFAULT now(),
 CHECK ((progress IN ('PENDING','ORDER_LOCKED','ABORTED') AND invoice_id IS NULL) OR
 (progress IN ('INVOICE_CREATED','ORDER_PAID','TABLE_RELEASED','COMPLETED') AND invoice_id IS NOT NULL))
);
CREATE UNIQUE INDEX uq_active_checkout_order ON checkout_processes(order_id) WHERE progress NOT IN ('COMPLETED','ABORTED');
CREATE INDEX idx_checkout_pending ON checkout_processes(updated_at) WHERE progress NOT IN ('COMPLETED','ABORTED');
COMMIT;
```

## Quy trình ghi dữ liệu và bảo vệ nhất quán

### Table

```sql
UPDATE tables SET status='OCCUPIED', current_order_id=:orderId, updated_at=now()
WHERE id=:tableId AND status='AVAILABLE';
UPDATE tables SET status='AVAILABLE', current_order_id=NULL, updated_at=now()
WHERE id=:tableId AND status='OCCUPIED' AND current_order_id=:orderId;
```

Nếu không cập nhật dòng nào, kiểm tra ownership; retry occupy cùng order thành công nếu đang thuộc đúng order. Release không được giải phóng bàn của order khác. Deactivate/activate cũng dùng điều kiện trạng thái nguyên tử. Không gửi lại occupy cho operation đã kết thúc hoặc bị bù trừ; recovery phải serialize và đối soát kết quả trước khi gửi lại.

### Order

1. Ghi operation PENDING trước HTTP, dùng cùng request ID/order ID khi retry. Cùng ID khác payload phải bị từ chối. Gọi occupy, ghi TABLE_OCCUPIED, lưu Order OPEN và ORDER_SAVED trong cùng transaction, rồi COMPLETED. Nếu timeout commit, đối soát trước khi retry/bù trừ; COMPENSATED chỉ sau khi chắc chắn không có Order và bàn đã giải phóng an toàn.
2. Cancel: ghi PENDING; chuyển CANCELLED và ORDER_SAVED trong cùng transaction, rồi release đúng owner và COMPLETED. FAILED chỉ dùng khi biết chắc kết quả cuối cùng; lỗi tạm thời giữ mốc tiến độ. Recovery không được chạy song song cùng operation.
3. Mỗi mutation thực tế dùng CAS và local transaction chứa cả thay đổi items. Đọc aggregate nhất quán (một query hoặc transaction snapshot). Không tăng version với retry no-op. Ví dụ SQL tham số minh họa:

```sql
UPDATE orders SET version=version+1, status=:status, checkout_id=:checkoutId,
 closed_at=:closedAt, updated_at=now()
WHERE id=:orderId AND version=:expectedVersion;
```

Nếu 0 dòng, rollback và trả conflict/not found; không ghi items. Domain kiểm tra State, khóa checkout, giá và quantity. Khi tăng số lượng, lấy giá/trạng thái hiện tại từ Menu và áp dụng phần tăng theo chính sách snapshot; giảm số lượng không đổi đơn giá. Kiểm tra Money overflow. Rehydrate từ status, items, version, checkout_id và timestamps.

### Billing

PENDING → ORDER_LOCKED → INVOICE_CREATED → ORDER_PAID → TABLE_RELEASED → COMPLETED. ABORTED chỉ trước ghi nhận tiền và sau khi xác nhận mở khóa an toàn. Ghi tiến trình trước HTTP, serialize theo checkout; retry cùng ID và cùng payload. Prepare checkout kiểm tra expected version/total và nonempty, khóa bằng checkout ID. Invoice insert + INVOICE_CREATED trong cùng transaction. Kiểm tra invoice thuộc đúng order và snapshot khớp tổng; nếu đã có invoice, trả lại/tiếp tục tiến trình hợp lệ, không thu tiền lần hai. Sau ghi nhận tiền không rollback chỉ vì lỗi mạng. markAsPaid cùng checkout ID là idempotent; release dùng đúng order ID. Không giữ transaction mở qua HTTP. Cần phục hồi khi process chết giữa các bước; API/retry wire theo docs/api-doc/; cơ chế claim/serialize recovery cụ thể vẫn cần nhóm chốt trước khi triển khai.

Ví dụ JSONB: `[{"productName":"Cà phê sữa","unitPrice":30000,"quantity":2}]`.

```sql
SELECT count(*) AS invoice_count, coalesce(sum(total_amount),0) AS revenue
FROM invoices WHERE paid_at >= :startOfDay AND paid_at < :startOfNextDay;
```

Tính khoảng ngày theo Asia/Ho_Chi_Minh. Không cần bảng revenues.

## Kiểm thử và giới hạn

- Migration lên DB rỗng, FK nội bộ, invalid category/price/status/quantity, duplicate OPEN, duplicate invoice, checkout constraint.
- Concurrent item edits/checkout; rollback toàn aggregate; retry không tăng version; stale release không giải phóng bàn mới.
- Crash sau occupy, sau ghi invoice, sau mark paid, trước release; phục hồi từ tiến độ bền vững.
- DDL chưa được chạy thử trên PostgreSQL/Neon. Các giới hạn độ dài và index phục hồi là lựa chọn triển khai; không có trigger bảo vệ lịch sử, Domain/Repository phải thực thi quy tắc. Tham số `:name` trong ví dụ không phải SQL PostgreSQL chạy trực tiếp.

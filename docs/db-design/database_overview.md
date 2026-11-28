# 08 — Database Design Overview | CSMS

## 1. Phạm vi và quyết định đã chốt

Hệ thống một quán cà phê, 5 Microservice, 5 Neon Projects PostgreSQL độc lập, 8 bảng nghiệp vụ/kỹ thuật. Không có DB dùng chung, không có FK xuyên service, không truy vấn trực tiếp database của service khác. REST API trao đổi dữ liệu. Docker Compose mặc định chạy frontend, Nginx và 5 backend; PostgreSQL local là cấu hình dự phòng. Mỗi service sở hữu migration và credentials riêng.

| Service | Neon Project | Database | Bảng |
|---|---|---|---|
| User | csms-user | user_db | users |
| Menu | csms-menu | menu_db | products |
| Table | csms-table | table_db | tables |
| Order | csms-order | order_db | orders, order_items, order_operations |
| Billing | csms-billing | billing_db | invoices, checkout_processes |

Ba danh mục cố định: DRINK (Nước), CAKE (Bánh ngọt), SNACK (Ăn vặt). Product là sản phẩm thuộc DRINK, CAKE hoặc SNACK. Không có Category Entity, bảng categories, Category Repository, Category Controller hay UC-M05 quản lý danh mục. Manager chọn category khi tạo/sửa sản phẩm. Các tài liệu Requirements/UC/DDD/Domain và API đã được đồng bộ theo quyết định này.

## 2. Quy ước

- snake_case cho tên bảng/cột, UUID do ứng dụng sinh trước khi ghi DB; id bất biến.
- BIGINT cho VND nguyên; giới hạn giá trị lưu tương thích Number.MAX_SAFE_INTEGER (9007199254740991). Mapper kiểm tra chuyển string của PostgreSQL BIGINT sang number; Money kiểm tra tràn ở cả phép cộng/nhân. Tổng doanh thu SQL có thể vượt giới hạn số an toàn: giữ dạng chính xác trong tính toán nội bộ. OpenAPI hiện quy định doanh thu JSON là số nguyên an toàn; không tự trả chuỗi thay contract. Nhóm cần chốt cách phản hồi khi vượt giới hạn trước khi triển khai.
- INTEGER cho số lượng/version; VARCHAR + CHECK cho enum; TIMESTAMPTZ cho thời gian. Ngày doanh thu theo Asia/Ho_Chi_Minh; truy vấn khoảng [đầu ngày, đầu ngày kế tiếp).
- NOT NULL, UNIQUE, CHECK và FK nội bộ bảo vệ dữ liệu; không thay thế Domain Invariants.
- Không hard-delete dữ liệu lịch sử đơn hàng/hóa đơn. Không lưu subtotal/total_amount của Order; tính từ items. Invoice lưu tổng và snapshot JSONB.

## 3. BaseEntity và Clean Architecture (quy tắc bắt buộc)

**Không có Domain BaseEntity. BaseOrmEntity chỉ thuộc Infrastructure Layer**, cụ thể `src/infrastructure/persistence/entities/base.orm-entity.ts`. Đây là abstract class tự định nghĩa, không phải TypeORM BaseEntity theo Active Record. Không có bảng base_entity. Không chia sẻ class này giữa các service. Dùng Data Mapper / Repository; không gọi save() trên entity.

```ts
import { PrimaryColumn, CreateDateColumn, UpdateDateColumn } from 'typeorm';
export abstract class BaseOrmEntity {
  @PrimaryColumn('uuid') id!: string;
}
export abstract class AuditableOrmEntity extends BaseOrmEntity {
  @CreateDateColumn({name:'created_at',type:'timestamptz'}) createdAt!: Date;
  @UpdateDateColumn({name:'updated_at',type:'timestamptz'}) updatedAt!: Date;
}
```

Khi cần dùng ORM base riêng trong Order Service, OrderOrmEntity và OrderOperationOrmEntity có thể kế thừa AuditableOrmEntity, OrderItemOrmEntity có thể kế thừa BaseOrmEntity; không bắt buộc thêm các lớp cha. Billing có thể dùng BaseOrmEntity cho InvoiceOrmEntity (paidAt riêng) và AuditableOrmEntity cho CheckoutProcessOrmEntity. User/Menu/Table chỉ có một bảng mỗi service nên có thể khai báo trực tiếp thay vì thêm lớp cha. BaseOrmEntity không thực thi truy vấn; TypeORM Repository/EntityManager và driver mới thực hiện SQL. Domain Order, OrderItem, Money, OrderState là TypeScript thuần, không import ORM; mapper nằm ở Infrastructure. Cập nhật SQL trực tiếp phải tự cập nhật updated_at. Không dùng generic repository.

## 4. Vận hành Neon và Migration

Mỗi service dùng `.env` riêng, không commit secret. `.env.example` chỉ chứa placeholder:

```env
DATABASE_URL=postgresql://USER:PASSWORD@POOLED_HOST/order_db?sslmode=require
DIRECT_DATABASE_URL=postgresql://USER:PASSWORD@DIRECT_HOST/order_db?sslmode=require
```

Runtime dùng URL pooled hoặc direct phù hợp; migration ưu tiên direct. TLS theo cấu hình Neon, không vô hiệu hóa kiểm tra chứng chỉ. TypeORM `synchronize: false`, migration chạy riêng trên đúng DB, không tự động chạy đồng thời từ mọi instance. Kiểm tra tên database/branch trước khi migrate. Dùng branch/database thử nghiệm tách khỏi demo; seed dữ liệu thử không chứa thông tin thật. SQL DDL đi kèm là tài liệu tham chiếu, không chạy toàn bộ file vào một project; tách 5 khối thành migration của từng service, bỏ BEGIN/COMMIT nếu TypeORM đã quản lý transaction.

## 5. Nhất quán và kiểm thử

Local transaction trong mỗi service; không có distributed transaction. Table giữ bàn bằng atomic conditional update, Order dùng partial unique index + version CAS (compare-and-swap), Billing dùng unique invoice và checkout tiến trình bền vững. Retry cùng ID, đối soát khi timeout, compensation chỉ khi biết chắc kết quả; không tự động mở khóa sau khi ghi nhận tiền. Tiến trình phục hồi phải serialize theo operation/checkout, dùng conditional progress update hoặc claim/lock; không giữ DB transaction qua HTTP. Định dạng request ID, response và retry theo API Contract/OpenAPI chính thức tại docs/api-doc/. Kiểm thử tích hợp trên PostgreSQL thực: migration, constraint, concurrent create/update/pay, retry và crash recovery.

## 6. Tài liệu tham khảo

- https://microservices.io/patterns/data/database-per-service.html
- https://www.postgresql.org/docs/current/ddl-constraints.html
- https://www.postgresql.org/docs/current/indexes-partial.html
- https://www.postgresql.org/docs/current/transaction-iso.html
- https://typeorm.io/docs/migrations/why/
- https://typeorm.io/docs/entity/entity-inheritance/
- https://neon.com/docs/connect/connection-pooling

Thiết kế chưa được chạy migration trên Neon. Chính sách logout JWT hiện là client logout + token ngắn hạn + kiểm tra account; nếu cần thu hồi tức thời phải thiết kế session/revocation riêng. Nguồn tài liệu chung thuộc DUT-KTPM/infrastructure; các service repo giữ migration riêng và dùng API Contract/OpenAPI tại docs/api-doc/. Các quyết định nghiệp vụ khác giữ nguyên.

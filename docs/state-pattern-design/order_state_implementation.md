# Order State Implementation – hướng dẫn triển khai

**CSMS · Order Service · Giai đoạn 07**

Tài liệu dành cho người phụ trách Order Service và Codex. Người phụ trách Billing cần đọc mục checkout và retry. Các đoạn TypeScript là minh họa, không phải bộ mã chạy độc lập đã kiểm thử. Database Design tham chiếu tại docs/db-design/; endpoint và DTO chính thức theo docs/api-doc/ của infrastructure.

## 1. Cấu trúc thư mục

```text
CSMS-workspace/order-service/src/
├── domain/
│   ├── entities/order.ts
│   ├── entities/order-item.ts
│   ├── value-objects/money.ts
│   ├── errors/                    # domain errors thuần TypeScript
│   ├── enums/order-status.ts
│   ├── states/
│   │   ├── order-state.interface.ts
│   │   ├── open.state.ts
│   │   ├── paid.state.ts
│   │   ├── cancelled.state.ts
│   │   └── restore-order-state.ts
│   └── repositories/order.repository.interface.ts
├── application/
│   ├── use-cases/
│   ├── ports/
│   └── dto/
├── infrastructure/
│   ├── persistence/               # entities, mappers, repositories, migrations
│   ├── external-dtos/             # wire DTO Menu/Table/User
│   └── gateways/
└── presentation/
    ├── controllers/
    ├── dto/                       # requests, responses, internal API DTOs
    ├── guards/
    ├── decorators/
    └── filters/
```

## 2. State interface và implementations

```ts
export enum OrderStatus {
  OPEN = 'OPEN', PAID = 'PAID', CANCELLED = 'CANCELLED'
}
export interface OrderState {
  readonly status: OrderStatus;
  addItem(): void;
  updateItemQuantity(): void;
  removeItem(): void;
  prepareCheckout(): void;
  markAsPaid(): OrderState;
  cancel(): OrderState;
}
class OpenState implements OrderState {
  readonly status = OrderStatus.OPEN;
  addItem(): void {}
  updateItemQuantity(): void {}
  removeItem(): void {}
  prepareCheckout(): void {}
  markAsPaid(): OrderState { return new PaidState(); }
  cancel(): OrderState { return new CancelledState(); }
}
class PaidState implements OrderState {
  readonly status = OrderStatus.PAID;
  addItem(): never { throw new Error('ORDER_ALREADY_PAID'); }
  updateItemQuantity(): never { throw new Error('ORDER_ALREADY_PAID'); }
  removeItem(): never { throw new Error('ORDER_ALREADY_PAID'); }
  prepareCheckout(): never { throw new Error('ORDER_ALREADY_PAID'); }
  markAsPaid(): never { throw new Error('ORDER_ALREADY_PAID'); }
  cancel(): never { throw new Error('ORDER_ALREADY_PAID'); }
}
class CancelledState implements OrderState {
  readonly status = OrderStatus.CANCELLED;
  addItem(): never { throw new Error('ORDER_ALREADY_CANCELLED'); }
  updateItemQuantity(): never { throw new Error('ORDER_ALREADY_CANCELLED'); }
  removeItem(): never { throw new Error('ORDER_ALREADY_CANCELLED'); }
  prepareCheckout(): never { throw new Error('ORDER_ALREADY_CANCELLED'); }
  markAsPaid(): never { throw new Error('ORDER_ALREADY_CANCELLED'); }
  cancel(): never { throw new Error('ORDER_ALREADY_CANCELLED'); }
}
```

OpenState cho phép tiếp tục; Aggregate thực hiện mutation. Không expose items hoặc State dưới dạng tham chiếu mutable ra ngoài.

## 3. Order Aggregate

Giữ id, tableId, staffId, items, state, checkoutId, version, createdAt, updatedAt, closedAt. `status` là getter đọc state.status. Chỉ Order mới được chỉnh sửa OrderItem. Tham chiếu cross-service bằng ID; không truy cập database khác.

Ví dụ các phương thức bên trong Order (rút gọn):

```ts
get status(): OrderStatus { return this.state.status; }
private ensureNotCheckingOut(): void {
  if (this.checkoutId !== null) throw new Error('ORDER_CHECKOUT_IN_PROGRESS');
}
addItem(item: OrderItem): void {
  this.state.addItem();
  this.ensureNotCheckingOut();
  // Validate and copy item; merge only matching productId and unitPrice.
  // Implement merge and quantity validation before saving.
  this.items.push(item); // minh họa, không phải logic gộp hoàn chỉnh
}
cancel(): void {
  this.ensureNotCheckingOut();
  this.state = this.state.cancel();
  this.closedAt = new Date();
}
```

`updateItemQuantity` và `removeItem` cũng phải kiểm tra State và khóa checkout trước mutation. Số lượng là số nguyên dương; xóa dùng hành vi riêng. Order mới có thể rỗng. Money dùng số nguyên VND an toàn, không âm. Tổng tiền bằng tổng thành tiền từng dòng. Khi thêm món, Application lấy giá/tên/trạng thái bán từ Menu; chỉ món AVAILABLE mới được thêm. Không ghi đè giá cũ khi giá hiện tại thay đổi. Nếu tăng số lượng vì khách gọi thêm, áp dụng giá hiện tại cho phần tăng; nếu khác giá tạo dòng mới. Giảm số lượng giữ giá snapshot của dòng hiện có.

## 4. Checkout lock và hợp đồng Billing

| Status | checkoutId | Ý nghĩa |
|---|---|---|
| OPEN | null | Đơn có thể chỉnh sửa |
| OPEN | CHK001 | Đơn bị khóa để thanh toán |
| PAID | CHK001 | Giao dịch đã hoàn tất ở Order |
| CANCELLED | null | Đơn đã hủy |

Billing là orchestrator. Order không gọi Billing. Các API nội bộ phải xác thực service gọi; không mở cho client công khai. Checkout ID không rỗng, ổn định cho mỗi lần thanh toán. Billing phải lưu tiến độ bền vững trước khi gọi Order, cùng dữ liệu xác nhận (version, số tiền, phương thức). Không tự động mở khóa khi timeout.

```mermaid
sequenceDiagram
    participant B as Billing Service
    participant O as Order Service
    participant T as Table Service
    B->>B: Lưu checkout attempt
    B->>O: prepareCheckout(checkoutId, expectedVersion)
    O-->>B: Snapshot đã khóa
    B->>B: Ghi nhận invoice duy nhất
    B->>O: markAsPaid(checkoutId)
    O-->>B: PAID hoặc retry thành công
    B->>T: release(tableId, orderId)
    T-->>B: Success
    B->>B: Hoàn tất tiến trình
```

### prepareCheckout

Kiểm tra OPEN, ID hợp lệ, đơn không rỗng, version khớp với preview đã được Staff xác nhận. Nếu cùng checkoutId đã giữ khóa, trả snapshot hiện tại của đơn bị khóa; không kiểm tra lại version preview cũ trước nhánh retry. Nếu ID khác đang giữ khóa, báo conflict. Kiểm tra và lưu khóa nguyên tử với optimistic locking. Billing phải kiểm tra số tiền snapshot phù hợp với xác nhận của nhân viên trước khi ghi nhận hóa đơn.

```ts
prepareCheckout(checkoutId: string, expectedVersion: number): void {
  if (!checkoutId.trim()) throw new Error('INVALID_CHECKOUT_ID');
  this.state.prepareCheckout();
  if (this.checkoutId === checkoutId) return;
  this.ensureNotCheckingOut();
  if (this.version !== expectedVersion) throw new Error('VERSION_CONFLICT');
  if (this.items.length === 0) throw new Error('ORDER_IS_EMPTY');
  this.checkoutId = checkoutId;
}
```

### markAsPaid

Chỉ Billing được gọi sau khi ghi nhận thanh toán bền vững. Order kiểm tra ID; Order không thể tự xác minh hóa đơn bằng cách truy cập billing_db. Retry PAID với cùng ID trả thành công mà không ghi thêm hoặc đổi timestamp/version.

```ts
markAsPaid(checkoutId: string): void {
  if (!checkoutId.trim()) throw new Error('INVALID_CHECKOUT_ID');
  if (this.status === OrderStatus.PAID && this.checkoutId === checkoutId) return;
  if (this.checkoutId === null || this.checkoutId !== checkoutId)
    throw new Error('INVALID_CHECKOUT_ID');
  this.state = this.state.markAsPaid();
  this.closedAt = new Date();
}
```

### abortCheckout

Chỉ thực hiện khi Billing xác định chắc chắn chưa ghi nhận thanh toán và đã ngăn tiến trình đó tạo hóa đơn sau khi abort. Billing phải tuần tự hóa quyết định abort và ghi nhận invoice trong tiến trình bền vững. Không dùng TTL tự mở khóa. Không dùng lại checkoutId đã abort cho lần thanh toán mới. Wire API abort đã có trong docs/api-doc/order_api.md; cơ chế nhận diện retry abort và ngăn prepare cũ tái khóa vẫn cần nhóm chốt ở mức persistence/recovery; tối thiểu lưu kết quả thao tác theo ID hoặc đối soát tiến trình trước khi retry.

```ts
abortCheckout(checkoutId: string): void {
  if (!checkoutId.trim()) throw new Error('INVALID_CHECKOUT_ID');
  this.state.prepareCheckout();
  if (this.checkoutId !== checkoutId) throw new Error('INVALID_CHECKOUT_ID');
  this.checkoutId = null;
}
```

Code trên chỉ kiểm tra invariant cục bộ, không tự bảo đảm việc Billing chưa ghi nhận tiền. Application và hợp đồng tích hợp phải bảo đảm điều kiện đó.

### Xử lý lỗi

- Timeout prepare: retry cùng checkoutId hoặc truy vấn kết quả, không tạo checkout mới một cách mù quáng.
- Invoice đã ghi nhận: tiếp tục markAsPaid và release; không yêu cầu khách trả lại tiền, không abort.
- Timeout markAsPaid: retry cùng ID; nếu đã PAID đúng ID trả thành công.
- Table release thất bại: Billing giữ tiến độ và retry theo đúng orderId; không chuyển PAID về OPEN.
- Tạo/hủy Order: Order Application điều phối occupy/release và lưu tiến độ cần phục hồi theo tài liệu data_consistency.md.

## 5. Persistence và concurrency

Lưu enum status, không serialize State class. Mapper khôi phục Domain bằng `Order.rehydrate()` với id, items, status, checkoutId, version, timestamps; không gọi logic create rồi làm mất dữ liệu lịch sử.

```ts
function restoreOrderState(status: OrderStatus): OrderState {
  switch (status) {
    case OrderStatus.OPEN: return new OpenState();
    case OrderStatus.PAID: return new PaidState();
    case OrderStatus.CANCELLED: return new CancelledState();
    default: throw new Error('INVALID_ORDER_STATUS');
  }
}
```

`Order.create()` tạo đơn OPEN mới, `rehydrate()` phục hồi dữ liệu hợp lệ đã lưu. Mapper và repository thuộc Infrastructure. Dùng local transaction khi cập nhật Order và OrderItems. Cập nhật version theo compare-and-swap, ví dụ:

```sql
UPDATE orders SET status = :newStatus,
    checkout_id = :checkoutId, version = version + 1
WHERE id = :orderId AND version = :expectedVersion;
```

Nếu không cập nhật được dòng nào, rollback toàn bộ mutation và báo conflict. Retry phải đọc lại dữ liệu và kiểm tra invariant. Riêng checkout nếu preview đã lỗi thời thì yêu cầu xác nhận lại, không tự chấp nhận số tiền mới. Thao tác idempotent không mutation không cần tăng version. SQL trên chỉ minh họa, chưa phải schema hoặc query hoàn chỉnh.

## 6. Test checklist

- [ ] ST-01 Order mới OPEN.
- [ ] ST-02 Thêm món OPEN thành công.
- [ ] ST-03 Sửa số lượng hợp lệ; số lượng không hợp lệ bị từ chối.
- [ ] ST-04 Xóa món OPEN thành công.
- [ ] ST-05 Đơn rỗng không checkout được.
- [ ] ST-06 OPEN chuyển PAID đúng checkoutId.
- [ ] ST-07 OPEN chuyển CANCELLED khi không khóa.
- [ ] ST-08 PAID từ chối mọi chỉnh sửa và hủy.
- [ ] ST-09 CANCELLED từ chối chỉnh sửa và thanh toán.
- [ ] ST-10 Đang checkout không chỉnh sửa món.
- [ ] ST-11 Đang checkout không hủy đơn.
- [ ] ST-12 Checkout ID sai/rỗng bị từ chối.
- [ ] ST-13 Retry markAsPaid cùng ID không đổi dữ liệu/timestamp.
- [ ] ST-14 Abort hợp lệ mở khóa; sai ID bị từ chối.
- [ ] ST-15 Rehydrate đúng cả ba State, không mất metadata.

Kiểm thử bổ sung: giá thay đổi khi gọi thêm món; retry prepare cùng ID; preview version lỗi thời; hai thao tác cạnh tranh cùng version; rollback OrderItems khi save lỗi; timeout sau khi commit; invoice duy nhất; release cũ không ảnh hưởng bàn của đơn mới; abort không chạy đồng thời với ghi nhận thanh toán. Các ca concurrency và distributed failure cần integration/E2E test, không chỉ unit test.

## 7. Quy tắc triển khai và nguồn

Đọc `AGENTS.md`, `docs/domain-model-design/`, `docs/clean-architecture/`, `docs/microservices-design/data_consistency.md` và `state_pattern_design.md` trước khi viết code. Không bổ sung trạng thái REFUNDED hoặc CHECKOUT. Không tạo OrderItemRepository độc lập. Không truy cập database ngoài Order Service.

Tham khảo: https://refactoring.guru/design-patterns/state/typescript/example ; https://martinfowler.com/bliki/DDD_Aggregate.html ; https://microservices.io/patterns/data/saga.html ; https://microservices.io/patterns/data/database-per-service.html .

Endpoint cụ thể theo docs/api-doc/. Lưu tiến độ bền vững đã được mô tả trong Database Design; cơ chế chống retry cũ sau abort và serialize recovery vẫn là điểm cần nhóm xác nhận. Đây là điều kiện thiết kế cần kiểm thử, không phải cam kết hệ thống đã chịu lỗi hoàn chỉnh.

# CSMS — Integration flows

## 1. Tạo đơn (UC-O01)
```mermaid
sequenceDiagram
 participant F as Frontend
 participant O as Order
 participant T as Table
 participant D as order_db
 F->>O: POST /api/orders + key
 O->>D: PENDING + stable orderId + actor/payload
 O->>T: occupy(tableId,orderId)
 T-->>O: OCCUPIED
 O->>D: TABLE_OCCUPIED; save OPEN + ORDER_SAVED atomically
 O->>D: COMPLETED
 O-->>F: 201 Order
```
Nếu timeout occupy: đọc trạng thái bàn hoặc retry cùng orderId; không tạo orderId mới. Nếu chắc chắn không thể lưu order, chỉ compensate sau khi đã ngăn mọi worker của operation đó tiếp tục tạo đơn; release đúng owner. Nếu chưa rõ commit, đối soát order_db trước. 202 chứa operationId/orderId/progress/order nullable; client retry cùng key để lấy kết quả. FAILED chỉ khi xác định không còn side effect cần xử lý. Không tái occupy sau khi operation đã kết thúc hoặc đã bù trừ.

## 2. Thêm/sửa/xóa món (UC-O02)
```mermaid
sequenceDiagram
 participant F as Frontend
 participant O as Order
 participant M as Menu
 participant D as order_db
 F->>O: POST items + expectedVersion
 O->>D: Load aggregate
 O->>M: GET /internal/products/id
 M-->>O: name, sellingPrice, status
 O->>O: State + checkout + quantity + price validation
 O->>D: CAS version + item changes in local transaction
 O-->>F: 200 updated Order
```
Menu unavailable: 503, không ghi thay đổi. Product UNAVAILABLE: 409. Tăng lượng nếu đổi giá: 409 PRODUCT_PRICE_CHANGED; dùng POST add với giá hiện tại. Giảm/xóa không cần Menu. Version conflict: rollback, đọc lại; không auto retry bằng version mới. Snapshot chỉ phản ánh giá/trạng thái tại thời điểm đọc Menu, không bảo đảm transaction xuyên service.

## 3. Hủy đơn (UC-O04)
```mermaid
sequenceDiagram
 participant F as Frontend
 participant O as Order
 participant D as order_db
 participant T as Table
 F->>O: POST cancel + key + expectedVersion
 O->>D: PENDING; CAS CANCELLED + ORDER_SAVED atomically
 O->>T: release(tableId,orderId)
 T-->>O: released or no longer owner
 O->>D: COMPLETED
 O-->>F: 200 Order
```
Nếu release lỗi: Order vẫn CANCELLED, trả 202, retry/recovery tiếp tục release, không rollback về OPEN. Bàn đã không thuộc order cũ là kết quả an toàn; không sửa bàn mới. Retry cùng key trước kiểm tra version.

## 4. Thanh toán (UC-B02)
```mermaid
sequenceDiagram
 participant F as Frontend
 participant B as Billing
 participant O as Order
 participant D as billing_db
 participant T as Table
 F->>B: GET preview
 B->>O: GET internal order
 O-->>B: snapshot + version
 B-->>F: preview
 F->>B: POST checkout + key + expected total/version
 B->>D: PENDING
 B->>O: prepare-checkout
 O-->>B: locked snapshot
 B->>D: ORDER_LOCKED
 B->>B: Verify expectedTotal
 B->>D: Invoice + INVOICE_CREATED in one transaction
 B->>O: mark-paid(checkoutId)
 B->>D: ORDER_PAID
 B->>T: release(tableId,orderId)
 B->>D: TABLE_RELEASED then COMPLETED
 B-->>F: 201 invoice
```
Checkout key là checkoutId. Nếu đã có hóa đơn, tuyệt đối không tạo hóa đơn lần nữa, không abort, không yêu cầu thu tiền lại. Retry mark-paid cùng checkoutId không tăng version. Nếu mất response sau ghi hóa đơn, đọc billing_db và tiến độ; trả 202 nếu chưa hoàn thành, poll GET /api/billing/checkouts/{id}. Replay hoàn thành trả 200 cùng invoice. Nếu version/total sai trước ghi hóa đơn, trả 409 sau khi abort an toàn; cần ngăn worker khác ghi hóa đơn của checkout đó trước khi mở khóa. Nếu không chắc kết quả thì giữ khóa và đối soát. Thanh toán thủ công: nếu đã nhận tiền ngoài hệ thống nhưng không thể ghi nhận, nhân viên phải đối soát thủ công; không tự thu thêm hoặc tự hoàn tiền. Invoice đã ghi nhận được tính vào doanh thu kể cả khi release đang retry.

## 5. Recovery và concurrency
- Mỗi bước local atomic; không giữ transaction DB trong lúc HTTP call. Durable progress, retry có backoff, bounded timeout; việc tiếp tục/đối soát sau restart là bắt buộc. Cách chạy recovery (thủ công/định kỳ) và cơ chế claim cụ thể cần nhóm chốt trước khi triển khai; không cần broker. Claim/serialize worker theo operation ID (có thể dùng lock ngắn + lease/fencing với migration bổ sung nếu cần); không coi đọc progress đơn thuần là bảo đảm độc quyền. Cần chốt cơ chế claim trước khi code, tránh race giữa compensate/abort và commit. Schema hiện tại chưa có cột lease; không tự thêm ngoài migration đã duyệt.
- Table occupy chỉ AVAILABLE, cùng owner retry 200; release chỉ matching owner, khác owner no-op. Occupy retry cũ sau release có thể chiếm lại bàn nếu caller không được bảo vệ; không phát lại operation đã kết thúc, cần kiểm thử stale request/reconciliation và nếu cần bổ sung fencing/tombstone tại Table trước khi production. Đây là giới hạn thiết kế hiện tại, không tuyên bố exactly-once.
- Order CAS version và item updates cùng local transaction. Rehydrate từ status; State Pattern bảo vệ hành vi, không thay thế CAS.
- Billing unique order_id và partial unique active checkout. Abort chỉ khi không có invoice và checkout đã bị ngăn ghi invoice; retry abort không chạm checkout khác. Cần quy định kết quả retry sau abort: nếu đã ABORTED, trả conflict/tiến độ ABORTED, không khởi động lại cùng key. Không tự unlock timeout.
- Không cross-service FK; actor từ JWT đã xác thực. GET auth-status cho tất cả public protected routes (User tự kiểm tra local). Internal ACL riêng.

## 6. Integration tests tối thiểu
1. Hai create cùng bàn: tối đa một OPEN; cùng key chỉ một orderId.
2. Timeout sau occupy; restart phục hồi hoặc bù trừ đúng owner.
3. Hai nhân viên cùng version: một thành công, một 409; không mất item.
4. Giá đổi/UNAVAILABLE; snapshot cũ không đổi, tăng số lượng dùng giá mới.
5. Checkout empty, version sai, total sai, khóa bởi checkout khác.
6. Retry checkout sau invoice commit; một invoice, không thu tiền lần hai.
7. Timeout mark-paid/release; tiếp tục đúng tiến độ; stale release không ảnh hưởng bàn mới.
8. Race abort/record invoice và compensate/create, stale occupy; không mở khóa/chiếm bàn sai.
9. STAFF gọi manager API, frontend gọi internal, token sai, account locked đều bị từ chối.
10. Doanh thu theo ngày Việt Nam, không tính đơn CANCELLED.

Các flow là thiết kế, chưa chạy trên Neon hoặc backend thực tế.

# CSMS — Data Consistency

## 1. Vấn đề và phạm vi

Database per Service khiến thao tác nghiệp vụ trên nhiều service không nằm trong một transaction SQL cục bộ. Ví dụ hóa đơn đã lưu ở billing_db, Order đã PAID nhưng Table chưa được giải phóng. Không thể rollback database của service khác bằng transaction của Billing.

Chọn local transaction, atomic update, idempotency, retry có kiểm soát và compensation khi phù hợp. Vận dụng tư tưởng Saga [1–2], không triển khai Saga Framework, broker hoặc distributed transaction coordinator. Mục tiêu là phục hồi nhất quán sau lỗi, không cam kết ACID toàn hệ thống.

Tham chiếu BR-T02–T06, BR-O02–O09, BR-B01–B07 và NFR-R01–R04. Trạng thái nghiệp vụ Order vẫn chỉ OPEN, PAID, CANCELLED; trạng thái tiến độ xử lý kỹ thuật không phải trạng thái của State Pattern.

## 2. Tạo đơn — UC-O01

Hai Staff có thể cùng chọn một bàn AVAILABLE. Table Service phải chiếm dụng bàn bằng thao tác nguyên tử, không chỉ đọc rồi cập nhật vô điều kiện.

```sql
-- Minh họa, chưa phải schema chính thức
UPDATE tables
SET status = 'OCCUPIED', current_order_id = :orderId
WHERE id = :tableId AND status = 'AVAILABLE';
```

Nếu cập nhật một dòng thì thành công; nếu không, kiểm tra bàn hiện đang thuộc chính Order ID đó (retry hợp lệ), hay bàn không tồn tại/không khả dụng (từ chối). Đồng thời Order DB nên bảo vệ tối đa một đơn OPEN trên mỗi bàn bằng constraint phù hợp (ví dụ unique partial index khi thiết kế PostgreSQL).

1. Order nhận request ID ổn định, xác định Order ID và lưu thông tin xử lý đủ để phục hồi.
2. Gọi Table chiếm dụng bàn với Order ID.
3. Khi thành công, lưu đơn OPEN bằng transaction cục bộ; trả kết quả.
4. Nếu chắc chắn việc lưu thất bại và không tiếp tục tạo đơn, giải phóng bàn đúng Order ID (compensation).
5. Nếu timeout hoặc không biết đã commit chưa, kiểm tra lại trước khi bù trừ. Nếu tiến trình chết giữa hai bước, dựa vào tiến độ đã lưu để tiếp tục hoặc đối soát; không tự giải phóng một bàn đang có đơn hợp lệ.

## 3. Chỉnh sửa đơn — UC-O02

- Chỉ OPEN và không khóa checkout được phép thêm, sửa, xóa món.
- Menu xác nhận thông tin sản phẩm hiện tại khi thêm món; Order lưu snapshot tên và đơn giá. Không cập nhật hồi tố theo Menu.
- Số lượng là số nguyên dương; xóa món là thao tác riêng.
- Kiểm tra trạng thái và phiên bản trong transaction cập nhật Order để tránh race condition với hủy hoặc thanh toán. Có thể dùng optimistic locking hoặc khóa dòng trong DB, không giữ transaction mở qua cuộc gọi HTTP.
- Nếu món hoặc phiên bản đơn không hợp lệ, trả lỗi rõ ràng, không ghi đè dữ liệu mới hơn.

## 4. Hủy đơn — UC-O04

Order chuyển OPEN sang CANCELLED và lưu thông tin cần giải phóng bàn trong cùng local transaction. Sau đó gọi Table. Nếu Table lỗi, đơn vẫn CANCELLED; thử lại bước giải phóng đúng Order ID. Không xóa lịch sử, không mở lại đơn để bù trừ và không ghi doanh thu.

## 5. Thanh toán — UC-B02

Billing điều phối luồng thanh toán. Staff xác nhận nhận tiền thủ công bằng CASH hoặc BANK_TRANSFER; không có cổng thanh toán bên ngoài.

```mermaid
flowchart TD
    A[Nhận xác nhận thanh toán và checkout ID] --> B[Lưu tiến độ xử lý]
    B --> C[Order kiểm tra và khóa đơn, trả snapshot]
    C --> D[Billing ghi hóa đơn duy nhất]
    D --> E[Order xác nhận PAID]
    E --> F[Table giải phóng đúng Order ID]
    F --> G[Billing đánh dấu hoàn tất]
```

### Bảo vệ đồng thời

Trước khi ghi hóa đơn, Order kiểm tra đơn OPEN, có món, phiên bản/tổng tiền khớp xác nhận và không có checkout khác. Khóa nghiệp vụ bằng checkoutId ổn định, lưu bền vững; mọi chỉnh sửa hoặc hủy phải tôn trọng khóa này. Khi retry cùng checkoutId, trả lại snapshot đã khóa. Không cần bổ sung trạng thái Order thứ tư. Không dùng khóa DB xuyên suốt HTTP.

Billing lưu yêu cầu/tiến độ trước khi gọi khóa Order để có thể khôi phục nếu tiến trình chết. Hóa đơn và mốc tiến độ tương ứng phải ghi trong local transaction. Nếu hóa đơn đã ghi, không tự xóa hoặc yêu cầu khách trả lại tiền. Nếu chưa ghi hóa đơn và chắc chắn hủy xử lý an toàn, có thể giải khóa đúng checkoutId; nếu kết quả chưa rõ, đối soát trước. Khi số tiền thực nhận khác tổng mới, Staff phải xác minh lại; không tự xác nhận tiền chưa nhận.

### Lỗi một phần

| Điểm lỗi | Hành vi phục hồi |
|---|---|
| Chưa khóa được đơn | Không tạo hóa đơn; trả lỗi hoặc kiểm tra lại kết quả khóa nếu timeout |
| Đã khóa nhưng chưa lưu hóa đơn | Tiếp tục cùng checkoutId hoặc giải khóa có kiểm soát khi chắc chắn chưa ghi nhận thanh toán |
| Đã tạo hóa đơn nhưng Order chưa PAID | Giữ hóa đơn, retry xác nhận PAID đúng checkoutId |
| Order PAID nhưng Table chưa giải phóng | Retry release đúng Order ID |
| Mất phản hồi cuối cùng | Trả lại kết quả đã lưu, không tạo thêm hóa đơn |

Thông tin thanh toán đã ghi nhận và tiến độ đồng bộ phải được phân biệt trong phản hồi. Không báo hoàn tất toàn bộ nếu còn bước chưa xong; không yêu cầu khách thanh toán lại.

## 6. Idempotency và retry

| Hành vi | Bảo vệ |
|---|---|
| Tạo đơn | Request ID ổn định, cùng yêu cầu trả cùng Order ID |
| Chiếm dụng bàn | Atomic update; cùng Order ID đã chiếm thì trả thành công |
| Tạo hóa đơn | UNIQUE(order_id); cùng checkout trả hóa đơn đã lưu |
| Xác nhận PAID | Xác minh đúng checkout; nếu đã PAID bởi giao dịch đó thì trả kết quả tương ứng |
| Giải phóng bàn | Chỉ cập nhật khi current_order_id khớp; retry không được tác động đơn mới |
| Retry | Timeout hữu hạn, số lần thử hữu hạn, lưu tiến độ và cho phép thử lại/đối soát thủ công |

Ví dụ: Order A thanh toán và giải phóng bàn 03; khách mới đến tạo Order B. Một yêu cầu release của A đến muộn không được giải phóng bàn của B. Theo Table API Contract, release khác owner trả 200 với released=false và trạng thái hiện tại, không ghi đè current_order_id; trường hợp không tìm thấy trả 404. Xem [Table API](../api-doc/table_api.md).

Không retry mù mọi lỗi: lỗi dữ liệu/quyền hạn cần xử lý nguyên nhân; lỗi mạng tạm thời có thể retry khi thao tác có tính idempotent. Cơ chế phục hồi tối thiểu là lưu tiến độ bền vững và hỗ trợ tiếp tục/đối soát; chưa yêu cầu worker tự động hoặc framework phức tạp.

## 7. Kiểm thử bắt buộc đề xuất

| Tình huống | Kết quả mong muốn |
|---|---|
| Hai Staff tạo đơn cùng bàn | Chỉ một đơn OPEN |
| Timeout chiếm dụng bàn | Retry cùng ID, không tạo đơn trùng |
| Lưu đơn thất bại sau khi chiếm bàn | Bù trừ hoặc đối soát an toàn |
| Menu ngừng bán | Không thêm món |
| Menu thay đổi giá | Đơn giá cũ giữ nguyên |
| Chỉnh sửa đồng thời với checkout | Không ghi đè snapshot đã khóa |
| Nhấn thanh toán nhiều lần | Một hóa đơn thành công |
| Hóa đơn đã lưu, Order lỗi | Retry không tạo hóa đơn mới |
| Table lỗi sau khi PAID | Giữ hóa đơn, tiếp tục release |
| Release cũ đến khi bàn có đơn mới | Không giải phóng nhầm |
| Restart giữa các bước thanh toán | Khôi phục tiến độ đã lưu |
| Hủy đơn PAID hoặc sửa đơn CANCELLED | Từ chối |

Đây là thiết kế và tiêu chí kiểm thử, chưa phải kết quả thực nghiệm. Bản ghi tiến độ/schema tham chiếu đã có trong docs/db-design/, API chính thức tại docs/api-doc/. Cơ chế claim/serialize recovery và bảo vệ stale occupy/prepare sau abort vẫn cần nhóm chốt trước khi triển khai; không tự thêm framework hoặc coi các ví dụ hiện tại là bảo đảm exactly-once. Không tuyên bố chịu lỗi đầy đủ trước khi kiểm thử.

## 8. Tham khảo

1. Chris Richardson, [Database per Service](https://microservices.io/patterns/data/database-per-service.html).
2. Chris Richardson, [Saga Pattern](https://microservices.io/patterns/data/saga.html).
3. Microsoft Azure Architecture Center, [Design interservice communication for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication).

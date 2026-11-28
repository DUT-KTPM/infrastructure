# CSMS — Interservice Communication

## 1. Phương thức giao tiếp

Chọn REST API đồng bộ, HTTP/JSON. Phù hợp nhóm 5 người trong 7 ngày, các nghiệp vụ cần kết quả ngay. Không bổ sung RabbitMQ, Kafka, gRPC hoặc WebSocket. Frontend tải lại hoặc polling khi cần.

| Tiêu chí | REST đồng bộ | Messaging bất đồng bộ |
|---|---|---|
| Kết quả | Chờ phản hồi | Có thể nhận sau |
| Phụ thuộc lúc chạy | Cao hơn | Có thể giảm |
| Hạ tầng | HTTP | Thường cần broker |
| CSMS | Chọn | Chưa cần |

REST cần timeout, xử lý lỗi và retry có kiểm soát; không được coi timeout là bằng chứng thao tác chưa xảy ra [1].

## 2. Service Dependency Diagram

```mermaid
flowchart TD
    B[Billing Service] -->|Đọc đơn, khóa checkout, xác nhận PAID| O[Order Service]
    B -->|Giải phóng bàn| T[Table Service]
    O -->|Thông tin món| M[Menu Service]
    O -->|Chiếm dụng / giải phóng bàn| T
```

Mũi tên là hướng gọi API nghiệp vụ. Không có vòng phụ thuộc nghiệp vụ. User cung cấp xác thực và quyền hạn cho các service; liên kết xác thực được lược bỏ. Không service nào được đọc hoặc sửa database của service khác.

| Caller | Callee | Hành vi | Use Case |
|---|---|---|---|
| Order | Menu | Lấy ID, tên, giá và trạng thái bán | UC-O02 |
| Order | Table | Chiếm dụng bàn theo Order ID | UC-O01 |
| Order | Table | Giải phóng bàn theo Order ID | UC-O04 |
| Billing | Order | Lấy thông tin đơn, khóa checkout, xác nhận PAID | UC-B01, UC-B02 |
| Billing | Table | Giải phóng bàn sau thanh toán | UC-B02 |
| Các service | User | Xác minh trạng thái tài khoản và quyền | UC được bảo vệ |

## 3. Authentication & Authorization

User Service kiểm tra mật khẩu đã hash và phát hành JWT. Client gửi token theo `Authorization: Bearer <token>`. Mỗi service xác minh chữ ký, hạn dùng, issuer/audience thích hợp và quyền MANAGER/STAFF; kiểm tra trạng thái tài khoản hiện tại qua User Service để tài khoản bị khóa không tiếp tục sử dụng chức năng bảo vệ (BR-U02). Nếu không xác minh được, từ chối request. API nội bộ cần xác thực riêng giữa service (X-Service-Name và X-Service-Token riêng theo caller, allowlist theo route tại docs/api-doc/), không chỉ dựa vào ẩn port. Không công khai route nội bộ qua Nginx. Không lưu secret trong Git.

```mermaid
sequenceDiagram
    participant F as Frontend
    participant G as Gateway
    participant U as User Service
    participant O as Order Service
    F->>G: Đăng nhập
    G->>U: Thông tin đăng nhập
    U-->>G: JWT
    G-->>F: JWT
    F->>G: Request + JWT
    G->>O: Chuyển tiếp request
    O->>O: Xác minh token
    O->>U: Kiểm tra tài khoản hiện tại
    U-->>O: Trạng thái và vai trò
    O->>O: Kiểm tra quyền và nghiệp vụ
    O-->>G: Response
    G-->>F: Response
```

## 4. Sequence Diagram — Tạo đơn UC-O01

```mermaid
sequenceDiagram
    participant F as Frontend
    participant O as Order Service
    participant T as Table Service
    F->>O: Tạo đơn tại bàn với request ID
    O->>O: Xác định Order ID ổn định
    O->>T: occupyTable(tableId, orderId)
    alt Bàn khả dụng
        T-->>O: Thành công
        O->>O: Lưu đơn OPEN
        O-->>F: Đơn hàng
    else Bàn không khả dụng
        T-->>O: Conflict
        O-->>F: Từ chối tạo đơn
    end
```

Chiếm bàn nguyên tử. Nếu lưu đơn thất bại chắc chắn, giải phóng đúng bàn/Order ID; nếu kết quả chưa rõ, đối soát trước. Xem `data_consistency.md`.

## 5. Sequence Diagram — Thêm món UC-O02

```mermaid
sequenceDiagram
    participant F as Frontend
    participant O as Order Service
    participant M as Menu Service
    F->>O: Thêm món và số lượng
    O->>O: Kiểm tra OPEN
    O->>M: Lấy thông tin Product
    M-->>O: Tên, giá hiện tại, trạng thái bán
    O->>O: Kiểm tra món và số lượng
    O->>O: Lưu snapshot giá và tên, kiểm tra phiên bản / khóa checkout
    O-->>F: Đơn đã cập nhật
```

Nếu món ngừng bán hoặc Menu lỗi, không thêm món bằng dữ liệu chưa xác minh. Không sửa giá đã ghi nhận. Khi cùng Product có giá khác nhau, cần giữ các dòng giá riêng biệt hoặc cách lưu tương đương để bảo toàn lịch sử. Đây là chi tiết thiết kế đề xuất cho Tactical DDD.

## 6. Sequence Diagram — Hủy đơn UC-O04

```mermaid
sequenceDiagram
    participant F as Frontend
    participant O as Order Service
    participant T as Table Service
    F->>O: Hủy đơn
    O->>O: Kiểm tra OPEN và không khóa checkout
    O->>O: Lưu CANCELLED
    O->>T: releaseTable(tableId, orderId)
    alt Thành công
        T-->>O: OK
        O-->>F: Hủy hoàn tất
    else Lỗi / timeout
        O->>O: Giữ tiến độ giải phóng chưa hoàn tất
        O-->>F: Đã hủy, bàn đang chờ giải phóng
    end
```

Không xóa đơn hoặc tự mở lại đơn CANCELLED.

## 7. Sequence Diagram — Thanh toán UC-B02

```mermaid
sequenceDiagram
    participant F as Frontend
    participant B as Billing Service
    participant O as Order Service
    participant T as Table Service
    F->>B: Xác nhận nhận tiền, checkoutId, phiên bản đơn
    B->>B: Lưu thông tin xử lý ổn định
    B->>O: Kiểm tra và khóa đơn checkout
    O-->>B: Snapshot đơn ổn định
    B->>B: Ghi nhận hóa đơn duy nhất
    B->>O: Xác nhận PAID theo checkoutId
    O-->>B: OK
    B->>T: releaseTable(tableId, orderId)
    T-->>B: OK
    B->>B: Đánh dấu hoàn tất xử lý
    B-->>F: Thành công
```

Billing đóng vai trò điều phối; Order và Table vẫn sở hữu nghiệp vụ tương ứng. Staff nhận tiền mặt hoặc kiểm tra chuyển khoản thủ công. Nếu phiên bản/tổng tiền thay đổi trước khi xác nhận, phải kiểm tra lại số tiền thực tế đã nhận; không tự ghi hóa đơn với số tiền mới. Nếu đã ghi nhận hóa đơn nhưng bước sau lỗi, tiếp tục từ bước còn thiếu, không yêu cầu khách trả lại tiền.

Các sequence diagram biểu diễn luồng chính và một số lỗi; chi tiết phục hồi xem `data_consistency.md`. URL, DTO, mã lỗi, token và version theo [API Contract/OpenAPI chính thức](../api-doc/README.md), do infrastructure quản lý. Tên phương thức trong sequence là hành vi khái niệm, không thay thế endpoint wire.

## 8. Tham khảo

1. Microsoft Azure Architecture Center, [Design interservice communication for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication).
2. Microsoft Azure Architecture Center, [API gateway in microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/gateway).

# CSMS — API conventions

Hợp đồng giao tiếp chính thức thuộc DUT-KTPM/infrastructure tại docs/api-doc/, gồm các tài liệu Markdown và 5 OpenAPI Specifications. Contract-first; REST/JSON đồng bộ, OpenAPI 3.0.3. Nginx localhost:8080 chỉ route /api/auth, /api/users, /api/products, /api/tables, /api/orders, /api/billing (cả path gốc và path con). Không expose /internal hoặc port backend ra Internet. Internal gọi qua Docker DNS: user-service:3001, menu-service:3002, table-service:3003, order-service:3004, billing-service:3005. TLS cho kết nối Neon; HTTPS cho public khi triển khai ngoài local. Token nội bộ chỉ trên mạng tin cậy; dùng TLS nếu qua mạng không tin cậy.

## Quy ước
- JSON camelCase; UUID thực, ISO 8601 UTC, tiền VND số nguyên an toàn <= 9007199254740991; kiểm tra tràn cả tổng và tích. Số lượng nguyên dương; version >=1. Database snake_case. Không nhận trường ngoài DTO, không cho body PATCH rỗng. Nullable khác optional.
- Thành công `{ "data": ... }`; danh sách phân trang thêm `meta: {page,limit,total}`. Page mặc định 1, limit 20, tối đa 100. 204 không body. Lỗi `{ "error": {"code":"VERSION_CONFLICT","message":"...","details":null} }`; không lộ SQL, stack, secret. Frontend dùng code, không parse message. 202 nghĩa là chưa hoàn tất; không coi là thành công cuối cùng. Retry cùng key hoặc poll checkout. 503 chỉ khi chưa trả được kết quả đáng tin cậy; nếu đã ghi nhận operation và còn xử lý, ưu tiên 202.
- JWT RS256, issuer csms-user-service, audience csms-api, exp 30 phút; kiểm tra chữ ký, algorithm, issuer, audience, expiry, sub; role hiện tại từ User auth-status, fail closed khi không xác minh được. User private key chỉ ở User; public key ở các service. Không refresh token/session; logout xóa token phía client, token cũ còn hiệu lực đến expiry trừ khi tài khoản bị khóa. Đây là giới hạn MVP.
- Internal headers X-Service-Name và X-Service-Token phải khớp credential riêng từng caller và allowlist từng route; không tin tên service một mình. Không đưa secret vào Git, log, frontend. Internal auth-status không gọi lại chính nó. Không truyền quyền người dùng thông qua header tùy ý.
- MANAGER không kế thừa STAFF. User quản lý tài khoản, Menu quản lý sản phẩm, Table quản lý bàn; cả hai xem menu/bàn/order và sửa/kích hoạt/ngừng bàn; chỉ STAFF tạo/sửa/hủy order và thanh toán; chỉ MANAGER xem hóa đơn/doanh thu. Checkout status chỉ staff khởi tạo (quyết định MVP để giới hạn dữ liệu).
- Ba category cố định DRINK/CAKE/SNACK, không CRUD category. Product nghĩa là sản phẩm thuộc DRINK, CAKE hoặc SNACK.
- Idempotency-Key UUID bắt buộc create/cancel order và checkout. Scope theo actor + operation + key; vì DB dùng key làm PK toàn service, key trùng khác actor/action/payload phải bị từ chối, không lộ kết quả. Lưu actor/action/payload chuẩn hóa trong order_operations.request_payload; checkout_processes có các trường tương ứng. Kiểm tra replay trước version; key cũ không tạo operation mới. Retry cùng key, không tự sinh key mới. Các chỉnh sửa món dùng expectedVersion; khi mất response đọc lại order, không tự cộng lại món.
- DomainError thuần TypeScript; Presentation Exception Filter map sang HTTP; không trả ORM Entity. BaseOrmEntity/AuditableOrmEntity chỉ Infrastructure, không dùng Domain BaseEntity hoặc shared base xuyên service. TypeORM Data Mapper, Migration, 5 Neon Projects độc lập, mỗi service sở hữu một database, DATABASE_URL riêng qua TLS, synchronize: false; không cross-DB SQL.

## HTTP và lỗi
| Code | HTTP |
|---|---:|
| ACCOUNT_LOCKED | 403 |
| CHECKOUT_IN_PROGRESS | 409 |
| CHECKOUT_NOT_FOUND | 404 |
| DEPENDENCY_UNAVAILABLE | 503 |
| FORBIDDEN | 403 |
| IDEMPOTENCY_KEY_REUSED | 409 |
| INTERNAL_SERVER_ERROR | 500 |
| INVALID_CHECKOUT_ID | 409 |
| INVALID_CREDENTIALS | 401 |
| INVOICE_NOT_FOUND | 404 |
| ORDER_ALREADY_CANCELLED | 409 |
| ORDER_ALREADY_PAID | 409 |
| ORDER_IS_EMPTY | 422 |
| ORDER_ITEM_NOT_FOUND | 404 |
| ORDER_NOT_FOUND | 404 |
| PAYMENT_AMOUNT_CHANGED | 409 |
| PRODUCT_NOT_FOUND | 404 |
| PRODUCT_PRICE_CHANGED | 409 |
| PRODUCT_UNAVAILABLE | 409 |
| TABLE_INACTIVE | 409 |
| TABLE_INVALID_STATE | 409 |
| TABLE_NAME_EXISTS | 409 |
| TABLE_NOT_FOUND | 404 |
| TABLE_OCCUPIED | 409 |
| UNAUTHORIZED | 401 |
| USERNAME_ALREADY_EXISTS | 409 |
| USER_NOT_FOUND | 404 |
| VALIDATION_ERROR | 400 |
| VERSION_CONFLICT | 409 |

## Nguồn tham khảo
- https://www.rfc-editor.org/rfc/rfc9110.html
- https://spec.openapis.org/oas/v3.0.3
- https://docs.nestjs.com/openapi/introduction

## Trạng thái hợp đồng
UC-M05/FR-M06 đã loại khỏi Requirements/Use Cases; giữ nguyên mã còn lại. Markdown và YAML tại docs/api-doc/ là hợp đồng chính thức để phối hợp provider/consumer, chưa phải API đã triển khai hoặc kiểm thử. Không dùng ví dụ trong tài liệu kiến trúc để thay hợp đồng. Khi phát hiện Markdown/YAML khác nhau, ghi rõ và đồng bộ trước khi code, không tự chọn hành vi mới.

Các lựa chọn MVP cần nhóm xác nhận và giới hạn recovery được tập trung tại [API Contract README](README.md). Chính sách hiện được ghi trong contract được giữ nguyên trong đợt cập nhật tài liệu này; không coi việc thống nhất đường dẫn là xác nhận thay nhóm. Schema không thay thế validation nghiệp vụ.

DTO nội bộ của endpoint service cung cấp thuộc Presentation/dto/internal; DTO wire của service được gọi thuộc Infrastructure/external-dtos, gateway map sang Application DTO. Repository interfaces ở Domain; gateway interfaces ở Application/ports; DomainError ở Domain/errors, exception filters ở Presentation/filters. Không chia sẻ class DTO hoặc base entity xuyên repository.

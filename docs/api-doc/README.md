# CSMS — API Contract và OpenAPI chính thức

Nguồn duy nhất của hợp đồng giao tiếp trong **DUT-KTPM/infrastructure**, tại `docs/api-doc/`. Markdown mô tả quyền, ý nghĩa nghiệp vụ, idempotency và luồng tích hợp; OpenAPI 3.0.3 mô tả endpoint, request/response schema và mã HTTP. Hai phần phải được đồng bộ; ví dụ code/sơ đồ ở các giai đoạn trước không thay thế contract. Các file là tài liệu thiết kế chính thức để phối hợp triển khai, chưa phải API đã chạy hoặc vượt qua kiểm thử.

| Service | Mô tả | OpenAPI |
|---|---|---|
| User | [user_api.md](user_api.md) | [user.openapi.yaml](openapi/user.openapi.yaml) |
| Menu | [menu_api.md](menu_api.md) | [menu.openapi.yaml](openapi/menu.openapi.yaml) |
| Table | [table_api.md](table_api.md) | [table.openapi.yaml](openapi/table.openapi.yaml) |
| Order | [order_api.md](order_api.md) | [order.openapi.yaml](openapi/order.openapi.yaml) |
| Billing | [billing_api.md](billing_api.md) | [billing.openapi.yaml](openapi/billing.openapi.yaml) |

Đọc [quy ước chung](api_conventions.md), [integration flows](integration_flows.md), [Data Consistency](../microservices-design/data_consistency.md) và [vị trí file/DTO](../clean-architecture/project_structure.md). Không có endpoint quản lý danh mục; Product.category chỉ nhận DRINK, CAKE, SNACK. FR-M06/UC-M05 được loại bỏ, không đánh số lại các mã còn lại.

Provider đặt request/response DTO và internal API DTO trong Presentation. Consumer đặt DTO wire của dịch vụ ngoài trong Infrastructure/external-dtos; HTTP gateway map sang Application input/output. Không dùng chung class DTO, Domain Entity hoặc BaseEntity giữa các repository. Nginx chỉ expose public /api routes, không expose /internal.

Thay đổi giao tiếp được thống nhất tại infrastructure: cập nhật Markdown, OpenAPI và integration flows cùng nhau; phối hợp provider/consumer, ghi commit contract đang dùng trong từng repo và cập nhật docs/reference snapshot nếu có. Mỗi repo phải có tài liệu liên quan đọc được trong workspace. Không sửa độc lập một bản sao contract để tạo hành vi khác.

## Những điểm còn cần nhóm xác nhận trước khi triển khai phần liên quan

Các lựa chọn dưới đây đã được ghi trong tài liệu đầu vào nhưng chưa được nhóm xác nhận; đợt rà soát giữ nguyên mô tả hiện tại, không bổ sung tính năng hoặc công nghệ:

- **Logout/JWT:** mô tả MVP hiện là xóa token phía client, token cũ còn hiệu lực tới expiry (30 phút), vẫn kiểm tra account hiện tại. Nhóm cần xác nhận giới hạn này hay yêu cầu thu hồi tức thời; chưa thêm session, refresh token hoặc revocation storage.
- **Chính sách MVP:** password khi tạo tài khoản tối thiểu 8 ký tự, phân trang page=1/limit=20/max=100 và chỉ Staff khởi tạo được xem checkout status. Giữ nguyên trong contract hiện tại, cần nhóm xác nhận các giới hạn này.
- **Recovery:** chốt cách claim/serialize tiến trình phục hồi; bảo vệ request occupy cũ sau release và prepare cũ sau abort. Schema hiện chưa có lease/fencing/tombstone cho các phương án được nhắc trong integration_flows; chưa tự chọn hoặc thêm cột. Local transaction, CAS, idempotency, retry và compensation đã thống nhất vẫn giữ nguyên.
- **Giới hạn doanh thu:** tổng SQL có thể vượt số nguyên an toàn; OpenAPI hiện trả JSON integer <= 9007199254740991. Nhóm cần chốt phản hồi khi vượt giới hạn; không tự đổi sang chuỗi hoặc làm tròn số.

# Nginx Gateway

Cấu hình `nginx.conf` được mount vào `/etc/nginx/nginx.conf` trong container Nginx Linux. Gateway chỉ route public API, không chứa nghiệp vụ hoặc xử lý JWT/role thay backend.

| Đường dẫn (đúng nhóm hoặc có `/` tiếp theo) | Backend qua Docker DNS |
|---|---|
| `/api/auth`, `/api/users` | `user-service:3001` |
| `/api/products` | `menu-service:3002` |
| `/api/tables` | `table-service:3003` |
| `/api/orders` | `order-service:3004` |
| `/api/billing` | `billing-service:3005` |

Giữ nguyên URI/query, method, body, `Authorization`, `Idempotency-Key` và response backend. Xóa `X-Service-Name`/`X-Service-Token` từ request public. Backend vẫn phải xác thực và phân quyền theo contract. Nginx không tự retry request upstream; timeout không chứng minh thao tác ghi thất bại, đặc biệt sau invoice commit.

Các đường dẫn khác trả 404, bao gồm `/internal`, `/health`, `/docs`, `/docs-json` và `/`. Frontend chưa được nối vào Gateway. Các endpoint nghiệp vụ chưa được triển khai nên route đúng vẫn có thể trả 404 từ backend scaffold. Không thêm route health public thay cho readiness của các service.

Resolver `127.0.0.11` yêu cầu Gateway chạy trên Docker user-defined network, sau này là `csms-network`. Năm backend phải có DNS alias đúng bảng trên. Gateway không cần database URL, JWT key hoặc service token. Chưa cấu hình Compose trong bước này.

Kiểm tra cú pháp từ root `infrastructure` bằng PowerShell khi Docker Engine đang chạy:

```powershell
$gatewayConfig = (Resolve-Path ./gateway/nginx.conf).Path
docker run --rm --mount "type=bind,source=$gatewayConfig,target=/etc/nginx/nginx.conf,readonly" nginx:stable-alpine nginx -t
```

Khi các backend đã chạy trên `csms-network`, có thể chạy riêng Gateway (terminal foreground; Ctrl+C để dừng và xóa container):

```powershell
docker run --rm --name csms-gateway --network csms-network -p 127.0.0.1:8080:80 --mount "type=bind,source=$gatewayConfig,target=/etc/nginx/nginx.conf,readonly" nginx:stable-alpine
```

Chỉ publish Gateway, không publish port backend/DB trong cấu hình tích hợp mặc định. HTTP localhost phục vụ local/demo; TLS cho truy cập từ xa cần được cấu hình ở giai đoạn triển khai tương ứng. Không có PostgreSQL offline hoặc migration trong bước này.

Kiểm tra ngày 28/11/2026: `nginx -t` thành công với `nginx:stable-alpine`; Gateway chạy tại `127.0.0.1:8080`, `/`, `/internal/users/test/auth-status` và `/docs` trả 404. `/api/products` trả 502 khi chưa có backend trên mạng Docker. Chưa kiểm thử chuyển tiếp tới backend thực tế hoặc luồng FE–BE; sẽ tích hợp khi service tương ứng sẵn sàng.

Tham khảo: [Nginx proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html), [Nginx core module](https://nginx.org/en/docs/http/ngx_http_core_module.html), [API conventions](../docs/api-doc/api_conventions.md), [Deployment Design](../docs/microservices-design/deployment_design.md).

# CSMS — Kết quả rà soát kiến trúc cuối cùng

Ngày cập nhật: 28/11/2026. Phạm vi: đọc AGENTS và toàn bộ bộ tài liệu đầu vào (Markdown, OpenAPI YAML và SQL DDL tham chiếu); cập nhật tài liệu, không khởi tạo ứng dụng hoặc thay đổi database schema.

## Những mâu thuẫn đã giải quyết

| Nội dung cũ | Nội dung thống nhất |
|---|---|
| Monorepo, services/ nằm trong một repo | Polyrepo đúng 7 repositories thuộc DUT-KTPM, clone ngang hàng trong CSMS-workspace |
| docs/ nằm ngoài Git repository infrastructure; AGENTS nằm trong docs | Tài liệu chung ở infrastructure/docs/, hướng dẫn repo ở infrastructure/AGENTS.md; README/AGENTS cấp workspace là điểm vào local |
| Một PostgreSQL instance trong AGENTS | 5 Neon Projects độc lập, Database per Service; DATABASE_URL riêng qua TLS, TypeORM Migration, synchronize: false; PostgreSQL Docker chỉ dự phòng |
| Category Entity/Repository/categoryId, use case CRUD danh mục | Product.category là ProductCategory enum DRINK/CAKE/SNACK; không categories table/Category CRUD; loại FR-M06 và UC-M05, giữ các mã khác |
| 34 FR, 24 UC, 7 Domain Entities, 6 repositories nghiệp vụ | 33 FR, 23 UC, 6 Domain Entities, 5 repository interfaces nghiệp vụ sau khi bỏ quản lý Category |
| Product chỉ được mô tả là đồ uống | Product là sản phẩm, gồm nước, bánh ngọt, ăn vặt; giữ nguyên ví dụ lịch sử giá |
| Base Entity/generic base còn diễn đạt không rõ | Không Domain BaseEntity; BaseOrmEntity/AuditableOrmEntity chỉ Infrastructure khi cần, local từng service, không dùng chung |
| DTO/gateway/errors chưa có vị trí nhất quán | Phân tầng và thư mục rõ trong Clean Architecture; provider internal API DTO ở Presentation, consumer external DTO ở Infrastructure |
| API Contract được coi là giai đoạn tương lai hoặc bản tham chiếu | Bộ Markdown + 5 OpenAPI tại infrastructure/docs/api-doc/ là hợp đồng giao tiếp chính thức |
| Hai project_structure.md chứa template khác nhau | docs/project_structure.md là điểm vào; docs/clean-architecture/project_structure.md là nguồn chi tiết về cấu trúc |
| API tables có dòng trống tách hàng; đường dẫn có tiền tố số không tồn tại | Sửa Markdown table và liên kết theo đường dẫn thực tế |
| Có nhắc recovery định kỳ như một lựa chọn đã chốt | Giữ durable progress/retry/đối soát; lịch chạy và claim/serialize vẫn cần nhóm xác nhận, chưa thêm worker/framework |

Business Rules giữ nguyên mã, điều kiện, vai trò, giá lịch sử, trạng thái và thanh toán thủ công; chỉ đổi thuật ngữ đồ uống thành sản phẩm khi thích hợp. DDD, Clean Architecture, State Pattern và cơ chế local transaction/CAS/idempotency/retry/compensation giữ nguyên. Không bổ sung chức năng, Design Pattern hoặc công nghệ mới.

## File đã sửa hoặc tạo mới (đường dẫn cuối cùng)

### Hướng dẫn và điểm vào

- [AGENTS.md](../../AGENTS.md)
- [README.md](../../README.md)
- [infrastructure/AGENTS.md](../AGENTS.md)
- [infrastructure/README.md](../README.md)
- [infrastructure/docs/project_structure.md](project_structure.md)
- [infrastructure/docs/architecture_review.md](architecture_review.md)
- [infrastructure/docs/api-doc/README.md](api-doc/README.md)

### Requirements

- [infrastructure/docs/requirements/tongquan.md](requirements/tongquan.md)
- [infrastructure/docs/requirements/functional_requirements.md](requirements/functional_requirements.md)
- [infrastructure/docs/requirements/business_rules.md](requirements/business_rules.md)
- [infrastructure/docs/requirements/non_functional_requirements.md](requirements/non_functional_requirements.md)

### Use Cases

- [infrastructure/docs/use_cases/use_case_list.md](use_cases/use_case_list.md)
- [infrastructure/docs/use_cases/use_case_specifications.md](use_cases/use_case_specifications.md)
- [infrastructure/docs/use_cases/use_case_diagrams.md](use_cases/use_case_diagrams.md)

### Strategic DDD

- [infrastructure/docs/strategic_ddd/domain_analysis.md](strategic_ddd/domain_analysis.md)
- [infrastructure/docs/strategic_ddd/ubiquitous_language.md](strategic_ddd/ubiquitous_language.md)
- [infrastructure/docs/strategic_ddd/context_mapping.md](strategic_ddd/context_mapping.md)

### Microservices

- [infrastructure/docs/microservices-design/microservices_architecture.md](microservices-design/microservices_architecture.md)
- [infrastructure/docs/microservices-design/deployment_design.md](microservices-design/deployment_design.md)
- [infrastructure/docs/microservices-design/interservice_communication.md](microservices-design/interservice_communication.md)
- [infrastructure/docs/microservices-design/data_consistency.md](microservices-design/data_consistency.md)

### Domain Models

- [infrastructure/docs/domain-model-design/domain_models.md](domain-model-design/domain_models.md)
- [infrastructure/docs/domain-model-design/class_diagrams.md](domain-model-design/class_diagrams.md)

### Clean Architecture

- [infrastructure/docs/clean-architecture/clean_architecture_design.md](clean-architecture/clean_architecture_design.md)
- [infrastructure/docs/clean-architecture/project_structure.md](clean-architecture/project_structure.md)

### State Pattern

- [infrastructure/docs/state-pattern-design/order_state_implementation.md](state-pattern-design/order_state_implementation.md)

### Database documentation

- [infrastructure/docs/db-design/database_overview.md](db-design/database_overview.md)
- [infrastructure/docs/db-design/database_schema.md](db-design/database_schema.md)
- [infrastructure/docs/db-design/database_diagrams.md](db-design/database_diagrams.md)

### API Contract

- [infrastructure/docs/api-doc/api_conventions.md](api-doc/api_conventions.md)
- [infrastructure/docs/api-doc/user_api.md](api-doc/user_api.md)
- [infrastructure/docs/api-doc/menu_api.md](api-doc/menu_api.md)
- [infrastructure/docs/api-doc/table_api.md](api-doc/table_api.md)
- [infrastructure/docs/api-doc/order_api.md](api-doc/order_api.md)
- [infrastructure/docs/api-doc/billing_api.md](api-doc/billing_api.md)
- [infrastructure/docs/api-doc/integration_flows.md](api-doc/integration_flows.md)

## File được chuyển vị trí, không thay đổi nội dung

Toàn bộ bộ tài liệu đầu vào đã chuyển từ docs/ cấp workspace vào infrastructure/docs/. Riêng docs/AGENTS.md chuyển thành infrastructure/AGENTS.md và được cập nhật. Thư mục api-contract/ đổi thành api-doc/.

Các file giữ nguyên nội dung: docs/knowledge.md, docs/state-pattern-design/state_pattern_design.md, docs/db-design/database_schema.sql và 5 file docs/api-doc/openapi/{user,menu,table,order,billing}.openapi.yaml (tất cả đường dẫn trong đoạn này tính từ infrastructure/). Các file còn lại vừa di chuyển vừa chỉnh sửa như danh sách trên. Không chạy hoặc thay đổi DDL, không tạo TypeORM Migration.

## Những vấn đề còn cần nhóm xác nhận

- Chính sách logout phía client/token còn hiệu lực tới expiry; không tự thêm revocation/session/refresh token.
- Các giới hạn MVP đã ghi trong contract: password tối thiểu 8 ký tự, pagination 1/20/max100, chỉ actor khởi tạo xem checkout status.
- Cách claim/serialize recovery, thời điểm thực hiện recovery và bảo vệ stale occupy/prepare sau release/abort; chưa thêm lease/fencing/tombstone vào schema.
- Cách phản hồi doanh thu vượt giới hạn JSON safe integer, chưa tự thay đổi kiểu dữ liệu wire.

Chi tiết tại [API Contract README](api-doc/README.md). Đây là các điểm đã có hoặc phát hiện trong tài liệu đầu vào; các quyết định kiến trúc trong yêu cầu hiện tại đã được ghi nhận và không cần hỏi lại.

## Cấu trúc Polyrepo cuối cùng

```text
CSMS-workspace/                       # thư mục chứa các clone, không phải repository thứ 8
├── infrastructure/                   # DUT-KTPM/infrastructure
│   ├── AGENTS.md
│   ├── README.md
│   ├── docs/                         # nguồn tài liệu chung chính thức
│   │   ├── requirements/
│   │   ├── use_cases/
│   │   ├── strategic_ddd/
│   │   ├── microservices-design/
│   │   ├── domain-model-design/
│   │   ├── clean-architecture/
│   │   ├── state-pattern-design/
│   │   ├── db-design/
│   │   └── api-doc/           # Markdown + openapi/*.openapi.yaml
│   ├── gateway/nginx.conf            # dự kiến, chưa tạo
│   ├── compose.yaml                  # dự kiến: 7 containers với Neon
│   ├── compose.offline.yaml          # dự kiến: bật PostgreSQL dự phòng
│   ├── database/offline/init.sql     # dự kiến: chỉ bootstrap DB/role local
│   └── .env.example                  # dự kiến: placeholder, không có secret
├── user-service/                     # DUT-KTPM/user-service
├── menu-service/                     # DUT-KTPM/menu-service
├── table-service/                    # DUT-KTPM/table-service
├── order-service/                    # DUT-KTPM/order-service
├── billing-service/                  # DUT-KTPM/billing-service
└── frontend/                         # DUT-KTPM/frontend
```

Mỗi repo sau này có AGENTS.md riêng và tài liệu liên quan đọc được từ clone infrastructure cùng workspace; nếu không đọc được sibling, dùng docs/reference snapshot ghi commit nguồn. Không tạo thêm repository dùng chung Domain/BaseEntity. Sáu repository ứng dụng và các file source/deployment trong cây chưa được tạo ở bước này.

## Kiểm tra tài liệu

Đã kiểm tra: các liên kết Markdown nội bộ hợp lệ, code fence cân bằng, đúng 33 FR và 23 UC chính. Cả 40 endpoint Markdown khớp tập endpoint trong 5 OpenAPI; các alias YAML và tham chiếu components/schemas đều có đích. Đã rà soát các tham chiếu cũ và bảng phân tầng. Đối chiếu các BR sau chuẩn hóa thuật ngữ, kiểm tra TypeScript minh họa State Pattern, SQL và 5 OpenAPI giữ nguyên nội dung. Không chạy backend, migration hoặc kết nối Neon; không tuyên bố đã kiểm thử API hay render Mermaid/PlantUML.

## Đồng bộ API docs và PATCH

Đường dẫn chính thức hiện là docs/api-doc/ theo quyết định mới. Đã cập nhật các dẫn chiếu trong README, AGENTS và tài liệu. Ba schema PATCH cập nhật User/Product/Table và ví dụ Markdown có minProperties: 1, additionalProperties: false; mỗi trường vẫn tùy chọn, nhưng body {} không hợp lệ. Năm OpenAPI đã được cập nhật ở phần PATCH cần thiết; ghi nhận “giữ nguyên OpenAPI” phía trên mô tả thời điểm rà soát trước thay đổi này. SQL schema không thay đổi.

Kiểm tra bổ sung PATCH: parse được cả 5 OpenAPI; Ajv xác nhận cả 6 endpoint PATCH từ chối body {}, ba PATCH User/Product/Table nhận cập nhật một trường hợp lệ và từ chối trường lạ. Các dẫn chiếu api-doc và liên kết Markdown nội bộ đã được kiểm tra.

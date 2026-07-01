# 02 - Danh mục module

## 1. Mục đích

Tài liệu này tổng hợp các module hiện thấy trong hệ thống để phục vụ BA, Product và Dev team cùng nhìn một danh mục thống nhất về phạm vi sản phẩm.

Tài liệu phân biệt giữa:

- Module có trong SRS
- Module có trong codebase
- Module mang tính nền tảng kỹ thuật
- Module mang tính demo/example

## 2. Nhóm module theo góc nhìn nghiệp vụ

### 2.1 Foundation

| Module | Vai trò nghiệp vụ | Ghi chú |
|--------|--------------------|--------|
| `auth` | Xác thực, người dùng, vai trò, phân quyền | Core bắt buộc |
| `directory` | Tenant, organization, cấu trúc đơn vị | Core bắt buộc |
| `onboarding` | Đăng ký/khởi tạo tenant ban đầu | Có trong SRS |
| `api_keys` | Cấp quyền truy cập API cho hệ thống ngoài | Hỗ trợ tích hợp |
| `customer_accounts` | Quản lý tài khoản khách hàng/portal | Phục vụ portal |

### 2.2 CRM

| Module | Vai trò nghiệp vụ | Ghi chú |
|--------|--------------------|--------|
| `customers` | Quản lý people, companies, deals, activities | Lõi CRM chính |
| `staff` | Dữ liệu nhân sự nội bộ/team | Hỗ trợ vận hành nội bộ |
| `messages` | Quản lý message/inbox/composer | Giao tiếp/tác vụ liên quan |

### 2.3 Sales / Commerce

| Module | Vai trò nghiệp vụ | Ghi chú |
|--------|--------------------|--------|
| `catalog` | Sản phẩm, biến thể, giá, category | Lõi catalog |
| `sales` | Quote, order, invoice, shipment, payment flow | Lõi sales |
| `currencies` | Đa tiền tệ, exchange rate | Hỗ trợ nghiệp vụ tài chính |
| `payment_gateways` | Hạ tầng cổng thanh toán | Nền tảng tích hợp |
| `shipping_carriers` | Hạ tầng đơn vị vận chuyển | Nền tảng tích hợp |

### 2.4 Platform Features

| Module | Vai trò nghiệp vụ | Ghi chú |
|--------|--------------------|--------|
| `notifications` | Cảnh báo và thông báo trong hệ thống | Có trong SRS |
| `dashboards` | Widget dashboard, tổng quan số liệu | Có trong SRS |
| `attachments` | File đính kèm, tài liệu | Có trong SRS |
| `workflows` | Tự động hóa quy trình nghiệp vụ | Advanced feature |
| `entities` | Custom entities, custom fields | Năng lực mở rộng |
| `search` | Search/filter đa chiến lược | Thể hiện ở package riêng |
| `portal` | Customer portal/self-service | Advanced feature |

### 2.5 Integration & Data Extension

| Module | Vai trò nghiệp vụ | Ghi chú |
|--------|--------------------|--------|
| `integrations` | Quản lý integration provider | Marketplace/integration hub |
| `data_sync` | Đồng bộ dữ liệu với hệ thống ngoài | Integration runtime |
| `resources` | Quản lý tài nguyên dùng chung | Có vẻ phục vụ scheduling/ops |
| `planner` | Lập lịch/availability | Mang tính mở rộng nghiệp vụ |

## 3. Nhóm module theo góc nhìn kỹ thuật nền tảng

Các module dưới đây có thể không phải feature người dùng cuối, nhưng rất quan trọng với kiến trúc hệ thống:

| Module | Vai trò kỹ thuật |
|--------|------------------|
| `audit_logs` | Ghi nhận hoạt động và thay đổi |
| `query_index` | Tăng tốc truy vấn và coverage |
| `feature_toggles` | Bật/tắt tính năng |
| `widgets` | Hạ tầng widget/injection |
| `translations` | Đa ngôn ngữ |
| `perspectives` | Data views/perspectives |
| `configs` | Cấu hình hệ thống |
| `business_rules` | Rule engine |
| `progress` | Theo dõi tiến độ thao tác/background jobs |
| `inbox_ops` | Xử lý nghiệp vụ inbox/message operations |
| `api_docs` | Sinh tài liệu API |

## 4. Đối chiếu SRS với module thực tế

### 4.1 Các nhóm có đối chiếu khá rõ

| SRS Feature | Module codebase tương ứng |
|------------|----------------------------|
| F01 Authentication | `auth` |
| F02 Organization Management | `directory` |
| F03 Onboarding | `onboarding` |
| F04-F07 CRM Core | `customers` |
| F08 Product Catalog | `catalog` |
| F09-F11 Sales Flow | `sales` |
| F12 Notifications | `notifications` |
| F13 Dashboard | `dashboards` |
| F15 Attachments | `attachments` |
| F16 Workflow | `workflows` |
| F17 Custom Fields | `entities` |
| F18 API & Integrations | `integrations`, `data_sync`, `api_keys` |
| F20 Customer Portal | `portal`, `customer_accounts` |

### 4.2 Các điểm cần lưu ý

- SRS nhìn sản phẩm theo feature/business capability
- Codebase nhìn hệ thống theo module kỹ thuật và domain module
- Một số feature trong SRS map vào nhiều module code
- Một số module code là nền tảng kỹ thuật, không nên đưa thẳng vào tài liệu business-facing nếu chưa diễn giải lại bằng ngôn ngữ nghiệp vụ

## 5. Module ngoài phạm vi nghiệp vụ chính

Hiện trong app có module:

| Module | Vai trò |
|--------|---------|
| `example` | Module minh họa/demo khả năng framework, không phải nghiệp vụ lõi sản phẩm |

Khuyến nghị:

- Không đưa `example` vào tài liệu BA sản phẩm chính
- Chỉ ghi chú rằng hệ thống có module demo phục vụ phát triển và kiểm thử khả năng mở rộng

## 6. Kết luận sơ bộ

Từ góc nhìn BA, có thể nhóm sản phẩm thành 4 trục chính:

- Foundation
- CRM
- Sales
- Platform & Integrations

Danh mục module hiện tại cho thấy hệ thống có phạm vi rộng hơn một CRM cơ bản và có năng lực phát triển tiếp thành nền tảng vận hành doanh nghiệp dạng mở rộng theo module.

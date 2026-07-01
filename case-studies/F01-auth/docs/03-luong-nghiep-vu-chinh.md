# 03 - Luồng nghiệp vụ chính

## 1. Mục đích

Tài liệu này mô tả các luồng nghiệp vụ chính cần được BA, Product, Dev và QA thống nhất khi tiếp cận hệ thống. Mục tiêu là tập trung vào các hành trình có giá trị nghiệp vụ cao nhất, thay vì đi từ module kỹ thuật.

## 2. Luồng nghiệp vụ cấp cao

Ở mức tổng quan, hệ thống có thể được hiểu qua chuỗi luồng sau:

1. Thiết lập tổ chức và người dùng
2. Khởi tạo dữ liệu CRM
3. Theo dõi cơ hội bán hàng
4. Chuyển cơ hội thành giao dịch bán hàng
5. Theo dõi giao hàng, thanh toán, hóa đơn
6. Hỗ trợ vận hành qua dashboard, notifications, search, attachments
7. Mở rộng hệ thống qua workflow, portal và integrations

## 3. Các luồng nghiệp vụ chính

### 3.1 Luồng A - Khởi tạo và truy cập hệ thống

**Mục tiêu**

Cho phép một tenant hoặc doanh nghiệp mới bắt đầu sử dụng hệ thống.

**Tác nhân**

- Super Admin
- Admin
- Employee

**Luồng chính**

1. Tạo tenant/organization hoặc đi qua onboarding flow
2. Tạo tài khoản admin ban đầu
3. Đăng nhập vào backend
4. Thiết lập vai trò và phân quyền
5. Mời hoặc tạo thêm người dùng nội bộ

**Module liên quan**

- `auth`
- `directory`
- `onboarding`

### 3.2 Luồng B - Xây dựng dữ liệu khách hàng

**Mục tiêu**

Tạo nền tảng dữ liệu CRM để phục vụ bán hàng và chăm sóc khách hàng.

**Tác nhân**

- Admin
- Sales
- CS/Account team

**Luồng chính**

1. Tạo company
2. Tạo contact/person
3. Gắn contact với company
4. Ghi nhận activity, note, task, comment
5. Phân loại/tag/custom field nếu cần

**Module liên quan**

- `customers`
- `entities`
- `attachments`

### 3.3 Luồng C - Quản lý cơ hội bán hàng

**Mục tiêu**

Theo dõi và cập nhật deal từ lúc phát sinh cơ hội đến khi chốt hoặc thất bại.

**Tác nhân**

- Sales
- Sales Manager

**Luồng chính**

1. Tạo deal từ company/contact
2. Đưa deal vào pipeline/stage phù hợp
3. Cập nhật giá trị, xác suất, kỳ vọng chốt
4. Gắn activity hoặc task theo tiến trình
5. Chốt deal thành công hoặc thất bại

**Module liên quan**

- `customers`
- `dashboards`
- `notifications`

### 3.4 Luồng D - Quản lý danh mục sản phẩm và giá

**Mục tiêu**

Quản lý dữ liệu sản phẩm phục vụ báo giá và bán hàng.

**Tác nhân**

- Admin
- Sales Admin
- Product/Operations

**Luồng chính**

1. Tạo category
2. Tạo product
3. Tạo variant nếu có
4. Khai báo price/offer/channel pricing
5. Dùng dữ liệu catalog trong quote/order

**Module liên quan**

- `catalog`
- `currencies`
- `sales`

### 3.5 Luồng E - Quote to Order

**Mục tiêu**

Biến nhu cầu khách hàng thành giao dịch bán hàng có kiểm soát.

**Tác nhân**

- Sales
- Sales Admin
- Kế toán/vận hành

**Luồng chính**

1. Tạo quote từ customer/deal
2. Thêm line items từ catalog
3. Điều chỉnh giá, discount, tax nếu có
4. Gửi/xác nhận quote
5. Chuyển quote thành order

**Module liên quan**

- `sales`
- `catalog`
- `customers`

### 3.6 Luồng F - Order to Invoice/Payment

**Mục tiêu**

Theo dõi vòng đời sau bán từ đơn hàng đến thu tiền.

**Tác nhân**

- Sales Ops
- Finance
- Admin

**Luồng chính**

1. Quản lý trạng thái order
2. Ghi nhận shipment hoặc chuẩn bị giao hàng
3. Tạo invoice hoặc chứng từ liên quan
4. Ghi nhận payment
5. Theo dõi công nợ/trạng thái thanh toán

**Module liên quan**

- `sales`
- `payment_gateways`
- `shipping_carriers`
- `currencies`

### 3.7 Luồng G - Vận hành và giám sát

**Mục tiêu**

Giúp người dùng theo dõi công việc, số liệu và sự kiện quan trọng.

**Tác nhân**

- Admin
- Manager
- Sales/Operations

**Luồng chính**

1. Xem dashboard tổng quan
2. Nhận notifications và alerts
3. Tìm kiếm dữ liệu nhanh
4. Mở file đính kèm/liên quan
5. Theo dõi audit log hoặc trạng thái tiến trình nếu cần

**Module liên quan**

- `dashboards`
- `notifications`
- `attachments`
- `audit_logs`
- `query_index`

### 3.8 Luồng H - Mở rộng và tích hợp

**Mục tiêu**

Cho phép hệ thống thích ứng với nghiệp vụ khác nhau và kết nối với nền tảng ngoài.

**Tác nhân**

- Admin
- Implementation Consultant
- Developer

**Luồng chính**

1. Thêm custom field/entity
2. Thiết lập workflow/rule
3. Kết nối integration
4. Đồng bộ dữ liệu với external systems
5. Cấp API key hoặc portal access khi cần

**Module liên quan**

- `entities`
- `workflows`
- `integrations`
- `data_sync`
- `api_keys`
- `portal`

## 4. Luồng ưu tiên để khảo sát thực tế

Để BA kiểm chứng nhanh sản phẩm khi demo hoặc UAT sơ bộ, nên đi theo thứ tự:

1. Login / user / role
2. Organization / tenant basics
3. Company / contact / deal
4. Product / price
5. Quote / order / invoice / payment
6. Dashboard / notifications / search
7. Workflow / custom field / portal / integrations

## 5. Kết luận sơ bộ

Nếu cần mô tả sản phẩm bằng ngôn ngữ ngắn gọn cho dev team, có thể tóm tắt:

Hệ thống xoay quanh 3 luồng lớn:

- Foundation and access control
- CRM to Sales lifecycle
- Platform extension and operational support

Đây là ba trục chính nên được dùng để phân tích backlog, phân chia module và tổ chức test coverage.

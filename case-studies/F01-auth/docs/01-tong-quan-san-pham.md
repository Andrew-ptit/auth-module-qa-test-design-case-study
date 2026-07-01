# 01 - Tổng quan sản phẩm

## 1. Giới thiệu

Dự án hiện tại không chỉ là một CRM rất nhỏ, mà có định hướng là một nền tảng quản trị doanh nghiệp dạng modular, trong đó lõi chính hiện tập trung vào:

- Quản lý người dùng và phân quyền
- Quản lý tổ chức/tenant
- CRM khách hàng gồm công ty, liên hệ, deal, hoạt động
- Quản lý bán hàng gồm báo giá, đơn hàng, hóa đơn/thanh toán
- Danh mục sản phẩm
- Một số năng lực mở rộng như workflow, portal, notifications, search, custom fields/entities, integrations

Nói ngắn gọn, có thể mô tả sản phẩm là:

**Một nền tảng CRM + Sales Management có kiến trúc mở rộng theo module, hướng tới bài toán vận hành doanh nghiệp vừa và nhỏ.**

## 2. Mục tiêu sản phẩm

Mục tiêu chính của hệ thống là:

- Quản lý dữ liệu khách hàng tập trung
- Theo dõi cơ hội bán hàng từ đầu đến cuối
- Chuẩn hóa quy trình bán hàng qua quote, order, invoice, payment
- Kiểm soát người dùng, quyền hạn và dữ liệu theo tenant
- Cho phép mở rộng thêm module nghiệp vụ mà không phá vỡ lõi hệ thống

## 3. Đối tượng sử dụng

Các nhóm người dùng chính gồm:

- `Super Admin`: quản trị cấp hệ thống
- `Admin`: quản trị tenant/doanh nghiệp
- `Employee`: nhân viên nội bộ sử dụng CRM/sales
- `Customer/Portal User`: người dùng phía khách hàng ở các luồng portal
- `Developer/Implementation team`: đội phát triển mở rộng thêm module, API, workflow, widget, integration

## 4. Phạm vi nghiệp vụ hiện thấy

Dựa trên SRS và cấu trúc module, phạm vi hiện tại có thể chia thành các nhóm sau:

- `Foundation`
  Xác thực, phân quyền, tổ chức, người dùng, session, API key

- `CRM`
  Company management, contact management, deal pipeline, activity/task, custom fields

- `Sales`
  Product catalog, quote, order, invoice, payment, pricing, channel-related sales features

- `Operations & Platform`
  Notifications, dashboards, search/filter, workflows, audit logs, feature toggles, widgets, query index

- `Extension & Integration`
  Customer portal, API integration, integration marketplace, data sync, AI assistant/MCP tools

## 5. Đặc điểm nổi bật của hệ thống

So với một CRM đơn giản, dự án này có vài điểm quan trọng:

- Kiến trúc module hóa rõ ràng
- Có tenant/organization scoping
- Có cơ chế custom entities và custom fields
- Có workflow automation
- Có khả năng mở rộng UI bằng widget injection
- Có tích hợp event bus, queue, search, cache
- Có định hướng thành platform chứ không chỉ là app CRUD

Điều này cho thấy sản phẩm phù hợp để phát triển lâu dài và mở rộng nghiệp vụ, thay vì chỉ dừng ở quản lý khách hàng cơ bản.

## 6. Nhận định sơ bộ

Ở thời điểm hiện tại, hệ thống nên được hiểu là:

**CRM + Sales platform đang phát triển theo hướng mini ERP/extensible business platform**, thay vì chỉ là một ứng dụng quản lý công ty nhỏ.

Tuy nhiên, cần phân biệt rõ:

- Có những phần đã hiện diện khá rõ trong code và UI
- Có những phần mới ở mức spec hoặc khung kiến trúc
- Cần thêm bước đối chiếu giữa SRS, module code và màn hình thực tế để xác định phạm vi implemented thật sự

## 7. Đề xuất bước tiếp theo

Tài liệu tiếp theo nên là:

- `02 - Danh mục module`
- `03 - Luồng nghiệp vụ chính`
- `04 - Gap analysis giữa SRS và hệ thống thực tế`

# 04 - Gap analysis

## 1. Mục đích

Tài liệu này ghi nhận khoảng cách giữa:

- Tầm nhìn sản phẩm trong SRS
- Cấu trúc module trong codebase
- Hệ thống đang chạy ở môi trường local

Đây là bản gap analysis sơ bộ phục vụ trao đổi với dev team. Nội dung cần được cập nhật sau khi walkthrough UI và kiểm thử các luồng chính.

## 2. Các loại gap cần theo dõi

### 2.1 Gap giữa SRS và code

Tình huống:

- Feature đã có trong SRS nhưng chưa thấy module tương ứng rõ ràng
- Feature trong SRS map vào nhiều module kỹ thuật khác nhau
- Module code đã có nhưng chưa rõ mức độ hoàn thiện nghiệp vụ

### 2.2 Gap giữa code và UI thực tế

Tình huống:

- Module có trong code nhưng chưa chắc có màn hình hoàn chỉnh
- Có route/backend page nhưng chưa chắc usable với người dùng cuối
- Có khả năng API đã có trước, UI hoàn thiện sau

### 2.3 Gap giữa nền tảng và sản phẩm

Tình huống:

- Repo có nhiều khả năng framework/platform
- Nhưng không phải tất cả đều là phạm vi sản phẩm business hiện tại
- Cần tách “capability của nền tảng” ra khỏi “feature cam kết với business”

## 3. Ghi nhận gap sơ bộ

### 3.1 Các điểm khá chắc chắn

- `auth`, `directory`, `customers`, `catalog`, `sales`, `attachments`, `workflows`, `entities` đều có module rõ ràng trong codebase
- SRS đã được tổ chức khá tốt theo phases và feature areas
- Cấu trúc repo cho thấy hệ thống hỗ trợ multi-tenant, extensibility và integration từ đầu

### 3.2 Các điểm cần xác minh thêm

| Chủ đề | Nhận định sơ bộ | Việc cần làm |
|-------|------------------|--------------|
| Authentication | Có SRS và module rõ ràng | Xác minh đầy đủ luồng reset password, invite user, lockout, audit |
| Organization/Tenant | Có module `directory` | Xác minh UI quản lý tenant/org ở mức nào |
| CRM core | Module `customers` khá đầy đủ | Xác minh các page create/edit/detail/list và workflow thực tế |
| Sales flow | Có module `sales` lớn | Xác minh quote-order-invoice-payment có end-to-end thực sự hay còn partial |
| Notifications | Có module | Xác minh notification chỉ là infrastructure hay có UX hoàn chỉnh |
| Dashboard | Có module | Xác minh dashboard business-ready hay chủ yếu widget framework |
| Search | Có capability rõ | Xác minh mức độ usable trên UI |
| Portal | Có module `portal` và `customer_accounts` | Xác minh đã usable hay mới ở mức framework |
| Integrations | Có `integrations`, `data_sync`, `api_keys` | Xác minh provider nào thật sự chạy được |
| Billing & Subscription | Có trong SRS | Chưa thấy mapping nghiệp vụ rõ ràng ở core module, cần xác minh |

### 3.3 Các điểm có rủi ro hiểu sai nếu không tách bạch

- Dễ hiểu nhầm đây là “sản phẩm CRM hoàn thiện”
  Trong khi repo cho thấy đây vừa là sản phẩm, vừa là nền tảng mở rộng

- Dễ hiểu nhầm mọi module trong code đều là phạm vi business đã sẵn sàng
  Thực tế có module kỹ thuật, module mở rộng, module demo và module đang trong tiến trình hoàn thiện

- Dễ lấy SRS làm bằng chứng hoàn thiện tính năng
  Trong khi SRS mới phản ánh mục tiêu/phạm vi mong muốn, không đồng nghĩa với implemented đầy đủ

## 4. Đề xuất cách review với dev team

### 4.1 Cách đặt câu hỏi

Khi làm việc với dev lead hoặc team, nên hỏi theo format:

- Feature này đã có API chưa?
- Đã có UI production-ready chưa?
- Luồng end-to-end nào đang chạy được?
- Phần nào là framework capability, phần nào là product scope?
- Feature nào đang chỉ ở mức draft/spec?

### 4.2 Checklist xác minh

- Có route/backend page thật không?
- Có CRUD usable không?
- Có permission/ACL hoàn chỉnh không?
- Có dữ liệu seed/demo để chứng minh flow không?
- Có integration test chứng minh luồng chính không?
- Có khoảng trống giữa acceptance criteria và implementation không?

## 5. Đề xuất phân loại trạng thái feature

Để giao tiếp rõ với team phát triển, nên gắn mỗi feature vào một trạng thái:

- `Implemented`
- `Partially implemented`
- `Framework-ready but not productized`
- `Planned / specified only`
- `Needs confirmation`

## 6. Kết luận sơ bộ

Nhận định hiện tại là:

- Hệ thống có nền móng rất mạnh về kiến trúc và module hóa
- Phạm vi business vượt quá một CRM nhỏ
- Tuy nhiên, cần một vòng rà soát thực tế để xác nhận đâu là phần đã hoàn thiện cho người dùng cuối

Do đó, tài liệu BA không nên chỉ mô tả “vision”, mà nên có thêm một lớp đánh dấu maturity của từng feature trước khi bàn giao lại cho dev team hoặc stakeholder.

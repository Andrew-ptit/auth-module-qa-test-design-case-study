**SOFTWARE REQUIREMENTS SPECIFICATION**

**SRS F01 — Authentication & User Management**

Bản PM/KH · dùng cho review và ký duyệt

|  |  |
| --- | --- |
| **Module** | auth |
| **Document Title** | Authentication & User Management |
| **Version** | 1.0 |
| **Last Updated** | 2026-06-11 |
| **Audience** | Dev · Test · PM · Khách hàng ký duyệt |
| **Reference Source** | packages/core/src/modules/auth/ + .ai/docs/markdown/SRS-F01-auth-audit.md |

*Ghi chú: nội dung nghiệp vụ được giữ theo tài liệu nguồn; bản này chuẩn hóa layout, table header, marker và thuật ngữ để phù hợp gửi PM/KH.*

# 1. Giới thiệu

## 1.1. Mục đích

Tài liệu mô tả toàn bộ tính năng của module Xác thực & Quản lý người dùng. Dev đọc để hiểu logic và UI cần build. Tester đọc để viết test case. PM và KH đọc để xác nhận đúng nghiệp vụ trước khi nghiệm thu.

## 1.2. Phạm vi

Trong phạm vi:

* Màn hình đăng nhập (email + mật khẩu, ghi nhớ đăng nhập)
* Yêu cầu đặt lại mật khẩu qua email
* Đặt mật khẩu mới từ link email
* Đăng xuất
* Danh sách người dùng — tìm kiếm, lọc, phân trang
* Tạo người dùng mới
* Chỉnh sửa người dùng
* Xoá người dùng
* Danh sách vai trò (Role)
* Tạo / Chỉnh sửa / Xoá vai trò
* Cấu hình quyền (ACL) cho vai trò
* Cấu hình quyền (ACL) riêng cho người dùng
* Hồ sơ cá nhân — đổi email, đổi mật khẩu
* Tuỳ chỉnh sidebar (ẩn/hiện mục menu, đổi nhãn)
* Đổi ngôn ngữ giao diện

Ngoài phạm vi:

* Đăng nhập bằng Google / GitHub / SSO
* Xác thực 2 yếu tố (2FA)
* Khoá tài khoản sau 5 lần sai mật khẩu Status: Not Implemented
* Quản lý khách hàng portal → module customer\_accounts

## 1.3. Thuật ngữ

| **Term** | **Definition** |
| --- | --- |
| Người dùng (User) | Tài khoản nhân viên đăng nhập vào hệ thống backend |
| Vai trò (Role) | Nhóm quyền được đặt tên, gán cho nhiều người dùng |
| Quyền (Feature) | Mã quyền dạng module.action — VD: customers.people.view |
| ACL | Danh sách quyền của một vai trò hoặc một người dùng cụ thể |
| Tenant | Tổ chức/công ty trong hệ thống — mỗi tenant cách ly dữ liệu riêng |
| Super Admin | Tài khoản đặc biệt có toàn quyền mọi tenant |
| Sidebar | Thanh menu điều hướng bên trái màn hình backend |
| Toast / Flash | Thông báo nhỏ xuất hiện góc màn hình sau khi thao tác thành công/lỗi |

# 2. Mô tả tổng quan

## 2.1. Bối cảnh sản phẩm

Module Auth là cổng vào của toàn bộ hệ thống. Người dùng phải đăng nhập trước khi truy cập bất kỳ trang nào. Mọi module nghiệp vụ khác (Customers, Sales, Catalog…) đều phụ thuộc vào Auth để xác thực danh tính và kiểm trả quyền. Người dùng chỉ thấy menu và tính năng tương ứng với quyền của mình.

## 2.2. Các nhóm người dùng

| **User Group** | **Description** | **Module Responsibility** |
| --- | --- | --- |
| Super Admin | Quản trị toàn hệ thống — không bị giới hạn bởi tenant | Tạo/quản lý người dùng và vai trò ở mọi tenant. Thấy tất cả dữ liệu cross-tenant. |
| Admin (Tenant Admin) | Quản lý nội bộ trong tenant của mình | Tạo/sửa/xoá người dùng, tạo vai trò, cấu hình quyền ACL. Chỉ thấy dữ liệu trong tenant mình. |
| Nhân viên (Employee) | Người dùng thông thường | Chỉ xem và chỉnh sửa hồ sơ cá nhân của mình. Không quản lý người dùng hay vai trò khác. |
| Khách (Guest) | Chưa đăng nhập | Chỉ truy cập trang đăng nhập và trang đặt lại mật khẩu. |

## 2.3. Môi trường vận hành

Ứng dụng web, chạy trên trình duyệt: Chrome, Safari, Firefox (desktop). Giao diện responsive — hỗ trợ màn hình từ 1024px trở lên. Ngôn ngữ giao diện: tiếng Anh mặc định, hỗ trợ đa ngôn ngữ (i18n).

## 2.4. Giả định và Phụ thuộc

* Hệ thống email (SMTP) phải hoạt động để gửi link đặt lại mật khẩu
* Tenant đã được tạo trước khi Admin tạo người dùng
* Độ phức tạp mật khẩu có thể cấu hình qua biến môi trường (env) của hệ thống

# 3. Yêu cầu chức năng

## 3.1. Danh sách tính năng

| **Feature ID** | **Feature Title** | **Priority** | **User Role / Actor** |
| --- | --- | --- | --- |
| F01-A | Màn hình đăng nhập | Cao | Tất cả |
| F01-B | Yêu cầu đặt lại mật khẩu | Cao | Tất cả |
| F01-C | Đặt mật khẩu mới từ link email | Cao | Tất cả |
| F01-D | Đăng xuất | Cao | Tất cả |
| F01-E | Danh sách người dùng | Cao | Admin |
| F01-F | Tạo người dùng mới | Cao | Admin |
| F01-G | Chỉnh sửa người dùng | Cao | Admin |
| F01-H | Xoá người dùng | Cao | Admin |
| F01-I | Danh sách vai trò | Cao | Admin |
| F01-J | Tạo / Chỉnh sửa vai trò + cấu hình ACL | Cao | Admin |
| F01-K | Xoá vai trò | Trung bình | Admin |
| F01-L | Hồ sơ cá nhân | Trung bình | Tất cả |
| F01-M | Tuỳ chỉnh Sidebar | Thấp | Tất cả |
| F01-N | Đổi ngôn ngữ giao diện | Thấp | Tất cả |

## 3.2. Mô tả chi tiết từng tính năng

### F01-A — Màn hình đăng nhập

Đường dẫn: /login

Mô tả màn hình / Layout:

Trang trắng, giữa màn hình là một Card nhỏ (max-width 384px). Trong Card gồm:

* Logo Open Mercato + tiêu đề thương hiệu ở trên
* Banner tenant (nếu đang đăng nhập vào tenant cụ thể)
* Banner thông báo lỗi (nếu có)
* Form: Email → Mật khẩu → Checkbox 'Ghi nhớ đăng nhập' → Nút 'Đăng nhập'
* Link 'Quên mật khẩu?' phía dưới nút

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Email | Text input (type=email) | Bắt buộc | Phải đúng định dạng email |
| Mật khẩu | Text input (type=password) | Bắt buộc | — |
| Ghi nhớ đăng nhập | Checkbox | Không | Nếu chọn: phiên đăng nhập kéo dài nhiều ngày |
| [Ẩn] Tenant ID | Hidden input | Không | Tự động điền nếu URL có ?tenant= hoặc từ cookie |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhập email và mật khẩu | — |
| 2 | Nhấn 'Đăng nhập' | Nút chuyển sang trạng thái loading (disabled, hiện chữ 'Loading...') |
| 3 | — | Nếu thành công: chuyển hướng về trang chính hoặc URL được yêu cầu |
| 4 | — | Nếu sai thông tin: hiện banner đỏ 'Invalid email or password' |
| 5 | — | Nếu không đủ quyền (requireRole): hiện 'You do not have permission to access this area' |
| 6 | — | Nếu quá nhiều lần thử: hiện 'Too many login attempts' |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Nút 'Đăng nhập' bị disable, hiện text 'Loading...' |
| Lỗi đăng nhập | Banner đỏ xuất hiện bên trên form, nút trở lại bình thường |
| Có tenant | Banner xanh lá hiện tên tenant đang đăng nhập vào, có nút 'Clear' để bỏ chọn |
| Tenant không hợp lệ | Banner đỏ 'Tenant not found', có nút 'Clear' — form không cho submit |
| Tenant đang load | Banner xanh hiện 'Loading tenant details...' |
| Đăng nhập thành công | Trang được redirect, không còn ở /login |

*Source: Code Evidence — Nếu URL có ?requireRole= hoặc ?requireFeature=: hiện Notice thông báo yêu cầu quyền trước form.*

*Source: Code Evidence — Tenant ID được lưu vào localStorage và cookie om\_login\_tenant (14 ngày) — tự động điền lại khi vào /login lần sau.*

*Status: Specification Mismatch — Session tồn tại 8 giờ (SRS cũ ghi 24h). Nếu chọn 'Ghi nhớ': refresh token kéo dài thêm.*

### F01-B — Yêu cầu đặt lại mật khẩu

Đường dẫn: /reset

Mô tả màn hình / Layout:

Trang trắng, giữa màn hình là một Card nhỏ. Trong Card:

* Tiêu đề 'Đặt lại mật khẩu' + mô tả ngắn
* Form: ô nhập Email → Nút 'Gửi link đặt lại'
* Sau khi gửi: thay form bằng thông báo thành công

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Email | Text input (type=email) | Bắt buộc | Phải đúng định dạng email |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhập email vào ô | — |
| 2 | Nhấn 'Gửi link đặt lại' | Nút bị disable |
| 3 | — | Nếu email hợp lệ: ẩn form, hiện thông báo thành công |
| 4 | — | Nếu email không đúng định dạng: hiện lỗi bên dưới ô email |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Nút disable, hiện '...' |
| Thành công | Ẩn form, hiện text: 'If an account with that email exists, we sent a reset link. Please check your inbox.' |
| Email sai định dạng | Hiện lỗi đỏ bên dưới ô email: 'Please enter a valid email address.' |
| Lỗi khác | Hiện banner lỗi đỏ phía trên form |

*Status: Specification Mismatch — Hệ thống luôn hiện thông báo thành công dù email có tồn tại hay không — để tránh lộ thông tin tài khoản.*

*Status: Specification Mismatch — Link đặt lại hết hạn sau 60 phút (SRS cũ ghi 2 giờ).*

*Source: Code Evidence — Giới hạn: tối đa 3 lần gửi/60 giây trên cùng email. Vượt → hiện lỗi 'Too many password reset requests'.*

### F01-C — Đặt mật khẩu mới từ link email

Đường dẫn: /reset/{token}

Mô tả màn hình / Layout:

Trang trắng, giữa màn hình là một Card nhỏ. Trong Card:

* Tiêu đề 'Đặt mật khẩu mới' + mô tả
* Ô nhập mật khẩu mới + ghi chú về yêu cầu độ mạnh (nếu có)
* Nút 'Cập nhật mật khẩu'

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Mật khẩu mới | Text input (type=password) | Bắt buộc | Tối thiểu 6 ký tự (mặc định). Yêu cầu cụ thể hiện bên dưới ô nếu hệ thống bật chính sách mật khẩu |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhập mật khẩu mới | — |
| 2 | Nhấn 'Cập nhật mật khẩu' | Nút disable |
| 3 | — | Nếu thành công: chuyển hướng về /login |
| 4 | — | Nếu link hết hạn / đã dùng: hiện thông báo lỗi |
| 5 | — | Nếu mật khẩu không đủ mạnh: hiện thông báo lỗi |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Nút disable, hiện '...' |
| Thành công | Redirect về /login — phiên cũ bị xoá, cần đăng nhập lại |
| Link hết hạn / đã dùng | Hiện lỗi đỏ phía trên form |
| Mật khẩu yếu | Hiện lỗi 'Password does not meet the requirements.' |

*Source: Code Evidence — Sau khi đặt mật khẩu thành công, toàn bộ phiên đăng nhập cũ của người dùng đó bị xoá — cần đăng nhập lại.*

*Source: Code Evidence — Ghi chú yêu cầu mật khẩu hiển thị dưới ô nhập nếu hệ thống bật chính sách (minLength, requireUppercase, requireDigit, requireSpecial).*

### F01-D — Đăng xuất

Truy cập: Nút 'Đăng xuất' trong menu profile (góc trên phải) hoặc gọi trực tiếp /api/auth/logout

#### Luồng thao tác:

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhấn 'Đăng xuất' từ dropdown profile | Cookie auth\_token bị xoá |
| 2 | — | Redirect về /login |

#### Quy tắc nghiệp vụ:

* Sau khi đăng xuất, truy cập bất kỳ trang backend nào đều bị redirect về /login
* Status: Confirmed Cookie auth\_token và session\_token bị xoá khi đăng xuất. Nếu request có session\_token, session record tương ứng cũng bị xoá khỏi DB. JWT đã phát hành không có cơ chế revoke server-side riêng và tự hết hạn sau 8 giờ.

### F01-E — Danh sách người dùng

Đường dẫn: /backend/users

Mô tả màn hình / Layout:

Trang đầy đủ (full page) gồm:

* Header: tiêu đề 'Users' + nút 'Create user' (góc phải, chỉ hiện nếu có quyền)
* Thanh lọc (FilterBar): ô tìm kiếm, dropdown lọc theo Organization, dropdown lọc theo Role
* Bảng dữ liệu (DataTable) hiển thị danh sách người dùng
* Phân trang ở cuối bảng

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhập từ khoá vào ô tìm kiếm | Bảng cập nhật real-time, chỉ hiện user khớp |
| 2 | Chọn Organization trong dropdown lọc | Bảng lọc theo organization đã chọn |
| 3 | Chọn Role trong dropdown lọc | Bảng lọc theo role đã chọn |
| 4 | Nhấn tiêu đề cột | Bảng sắp xếp theo cột đó (asc/desc) |
| 5 | Nhấn '...' ở cuối mỗi dòng | Hiện menu: Edit, Delete |
| 6 | Nhấn 'Create user' | Chuyển sang trang /backend/users/create |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Spinner hiện giữa bảng khi đang tải dữ liệu |
| Empty state | Hiện thông báo 'No users found' khi không có kết quả |
| Lỗi tải dữ liệu | Hiện thông báo lỗi với nút Retry |

#### Cột trong bảng:

| **Column** | **Description** |
| --- | --- |
| Email | Địa chỉ email của người dùng |
| Organization | Tên organization người dùng thuộc về |
| Tenant | Tên tenant (chỉ hiện với Super Admin) |
| Roles | Danh sách vai trò được gán (dạng badge) |
| Thao tác | Menu '...' với các hành động: Sửa, Xoá |

### F01-F — Tạo người dùng mới

Đường dẫn: /backend/users/create

Mô tả màn hình / Layout:

Trang form đầy đủ (full page) gồm:

* Header: tiêu đề 'Create user' + nút 'Save' (góc phải)
* Form chia theo nhóm: Thông tin tài khoản / Phân công / Vai trò
* (Super Admin thấy thêm nhóm chọn Tenant)

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Email | Text input (type=email) | Bắt buộc | Phải đúng định dạng email. Phải duy nhất trong tenant. |
| Mật khẩu | Text input (type=password) | Bắt buộc | Tối thiểu 6 ký tự. Yêu cầu cụ thể hiện bên dưới nếu bật chính sách. |
| Tenant | Dropdown chọn Tenant | Bắt buộc (Super Admin) | Chỉ hiện với Super Admin |
| Organization | Dropdown chọn Organization | Bắt buộc | Danh sách org thuộc tenant đang chọn. Tự reset khi đổi tenant. |
| Vai trò (Roles) | Multi-select dropdown | Không | Chọn một hoặc nhiều vai trò. Không thể chọn vai trò 'superadmin' trừ khi là Super Admin. |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Điền Email, Mật khẩu | — |
| 2 | (Super Admin) Chọn Tenant | Dropdown Organization tự reset về trống |
| 3 | Chọn Organization | — |
| 4 | Chọn Vai trò (tuỳ chọn) | — |
| 5 | Nhấn 'Save' | Loading... |
| 6 | — | Thành công: redirect về danh sách, hiện toast 'User created' |
| 7 | — | Lỗi: hiện thông báo lỗi trên form, không rời trang |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Nút 'Save' disable, hiện spinner hoặc text loading |
| Email trùng | Hiện lỗi trên field email: 'Email already in use' |
| Mật khẩu yếu | Hiện lỗi: 'Password does not meet the requirements.' |
| Organization không tìm thấy | Hiện lỗi chung trên form |
| Thành công | Redirect về /backend/users, toast 'User created' xuất hiện |

*Source: Code Evidence — Nếu người không phải Super Admin cố chọn vai trò 'superadmin' → hệ thống báo lỗi 403.*

*Source: Code Evidence — Mật khẩu được hash bằng bcrypt (cost 10) — không bao giờ lưu plaintext.*

*Status: Not Implemented — Email mời (invitation) khi tạo user chưa có trong code hiện tại. SPEC-038-2026-02-23-invite-user-email.md đề xuất thêm sendInviteEmail, cho phép password optional và dùng token đặt mật khẩu ban đầu, nhưng createSchema hiện vẫn bắt buộc password.*

### F01-G — Chỉnh sửa người dùng

Đường dẫn: /backend/users/[id]/edit

Mô tả màn hình / Layout:

Giống trang Tạo người dùng nhưng:

* Các field được điền sẵn dữ liệu hiện tại
* Field Mật khẩu để trống — chỉ điền nếu muốn đổi mật khẩu
* Header: tiêu đề 'Edit user' + nút 'Save'

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Email | Text input (type=email) | Bắt buộc | Phải duy nhất trong tenant nếu thay đổi |
| Mật khẩu mới | Text input (type=password) | Không | Bỏ trống = giữ nguyên mật khẩu cũ. Điền = đổi mật khẩu, phiên đăng nhập cũ bị xoá. |
| Organization | Dropdown | Bắt buộc | — |
| Vai trò | Multi-select | Không | — |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Thay đổi các field cần sửa | — |
| 2 | Nhấn 'Save' | Loading... |
| 3 | — | Thành công: hiện toast 'User updated', ở lại trang |
| 4 | — | Lỗi: hiện thông báo lỗi trên form |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Mật khẩu được đổi | Sau khi lưu: toàn bộ phiên đăng nhập cũ của user đó bị xoá — họ cần đăng nhập lại |
| Lỗi lưu | Toast lỗi đỏ, người dùng ở lại trang để sửa |

### F01-H — Xoá người dùng

Truy cập: Menu '...' → Delete trên dòng người dùng trong bảng danh sách

#### Luồng thao tác:

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhấn 'Delete' từ menu '...' | Hiện hộp thoại xác nhận: 'Bạn có chắc muốn xoá người dùng này?' |
| 2 | Nhấn 'Xác nhận' | Loading... |
| 3 | — | Người dùng bị xoá khỏi danh sách, hiện toast 'User deleted' |
| 4 | Nhấn 'Huỷ' | Đóng hộp thoại, không có gì thay đổi |

#### Quy tắc nghiệp vụ:

* Status: Specification Mismatch SRS cũ mô tả xoá mềm, nhưng command hiện tại xoá các liên kết UserAcl/UserRole/Session/PasswordReset và gọi deleteOrmEntity(..., soft:false). V1 không khẳng định đây là soft delete cho tới khi xác nhận lại DataEngine semantics.
* Toàn bộ phiên đăng nhập, quyền riêng, và liên kết vai trò của người dùng đó bị xoá theo
* Status: Not Implemented Admin không thể tự xoá tài khoản của chính mình
* Status: Not Implemented Hệ thống không ngăn xoá admin cuối cùng trong tenant

### F01-I — Danh sách vai trò (Role)

Đường dẫn: /backend/roles

Mô tả màn hình / Layout:

Trang đầy đủ gồm:

* Header: tiêu đề 'Roles' + nút 'Create role'
* Bảng danh sách vai trò: Tên vai trò + menu thao tác '...'
* Phân trang

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Xem danh sách vai trò | Bảng hiện tên tất cả vai trò trong tenant |
| 2 | Nhấn '...' trên một vai trò | Hiện menu: Edit, Delete |
| 3 | Nhấn 'Create role' | Chuyển sang trang tạo vai trò mới |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Spinner giữa bảng |
| Empty state | Hiện thông báo chưa có vai trò nào |

### F01-J — Tạo / Chỉnh sửa vai trò và quyền ACL

Đường dẫn: /backend/roles/create hoặc /backend/roles/[id]/edit

Mô tả màn hình / Layout:

Trang form đầy đủ gồm:

* Header: tiêu đề 'Create role' / 'Edit role' + nút 'Save'
* Nhóm 'Thông tin vai trò': ô nhập Tên vai trò
* Nhóm 'Quyền (ACL)': danh sách các quyền theo module, mỗi quyền là checkbox
* Nếu Super Admin: hiện thêm checkbox 'Super Admin' và cấu hình quyền nâng cao

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Tên vai trò | Text input | Bắt buộc | Từ 2 đến 100 ký tự |
| Danh sách quyền | Checkbox list (nhóm theo module) | Không | Chọn các quyền được phép. Một số quyền đặc biệt (\\*) chỉ Super Admin mới thấy. |
| Super Admin | Checkbox (chỉ Super Admin mới thấy) | Không | Nếu bật: vai trò này có toàn quyền — vượt qua mọi kiểm trả quyền khác |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhập tên vai trò | — |
| 2 | Chọn các quyền phù hợp | — |
| 3 | Nhấn 'Save' | Loading... |
| 4 | — | Thành công: redirect về danh sách hoặc toast 'Role saved' |
| 5 | — | Lỗi: hiện thông báo lỗi trên form |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Tên bị trùng không được kiểm trả real-time | Lỗi chỉ hiện sau khi Submit |
| Đổi tên khi có user | Không được đổi tên vai trò đang có người dùng được gán — báo lỗi |
| Quyền bị cắt (sanitized) | Nếu Admin cố gán quyền wildcard (\\*): hệ thống tự loại bỏ, không báo lỗi, response có 'sanitized=true' |

*Source: Code Evidence — Quyền được phân nhóm theo module để dễ đọc (VD: Customers, Sales, Catalog…)*

*Source: Code Evidence — Cache RBAC bị xoá sau khi lưu — các phiên đăng nhập hiện tại được cập nhật quyền mới ngay trong 5 phút.*

### F01-K — Xoá vai trò

Truy cập: Menu '...' → Delete trên dòng vai trò trong danh sách

#### Luồng thao tác:

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhấn 'Delete' | Hiện hộp thoại xác nhận |
| 2 | Xác nhận | Vai trò bị xoá, hiện toast 'Role deleted' |

#### Quy tắc nghiệp vụ:

* Không thể xoá vai trò đang có người dùng được gán → báo lỗi 'Role has assigned users'
* Không thể đổi tên vai trò đang có người dùng được gán → báo lỗi

### F01-L — Hồ sơ cá nhân

Đường dẫn: /backend/profile

Mô tả màn hình / Layout:

Trang profile gồm hai phần chính:

* Thông tin tài khoản: hiện email hiện tại, nút 'Đổi email'
* Bảo mật: nút 'Đổi mật khẩu' dẫn sang /backend/profile/change-password
* Danh sách vai trò hiện tại (chỉ xem, không sửa)

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Email mới | Text input (type=email) | Bắt buộc khi đổi email | Phải khác email hiện tại và chưa được dùng trong tenant |
| Mật khẩu hiện tại | Text input (type=password) | Bắt buộc khi đổi mật khẩu | Phải đúng mật khẩu đang dùng |
| Mật khẩu mới | Text input (type=password) | Bắt buộc khi đổi mật khẩu | Phải đáp ứng chính sách mật khẩu |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhấn 'Đổi email' | Ô nhập email mới mở ra |
| 2 | Nhập email mới, nhấn 'Lưu' | Cập nhật email, hiện toast thành công |
| 3 | Nhấn 'Đổi mật khẩu' | Chuyển sang /backend/profile/change-password |
| 4 | Nhập mật khẩu hiện tại + mới, nhấn 'Lưu' | Mật khẩu đổi, toàn bộ phiên khác bị xoá |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Mật khẩu hiện tại sai | Hiện lỗi: 'Current password is incorrect.' |
| Mật khẩu mới yếu | Hiện lỗi requirements |
| Đổi mật khẩu thành công | Toast thành công, các thiết bị khác bị đăng xuất |

### F01-M — Tuỳ chỉnh Sidebar

Đường dẫn: Truy cập qua menu Profile → Sidebar settings

Mô tả màn hình / Layout:

Panel hoặc trang cài đặt gồm:

* Danh sách các nhóm menu và mục menu trong sidebar
* Cho phép kéo thả để sắp xếp lại thứ tự nhóm
* Ẩn/hiện từng mục menu
* Đổi nhãn tên mục menu
* (Admin có quyền auth.sidebar.manage) Áp dụng cấu hình này cho toàn bộ một vai trò

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Thứ tự nhóm | Kéo thả (drag-and-drop) | Không | Tối đa 200 nhóm |
| Nhãn nhóm / mục | Text input | Không | 1–120 ký tự |
| Ẩn mục | Toggle/Checkbox | Không | Tối đa 500 mục được ẩn |
| Áp dụng cho vai trò | Multi-select vai trò | Không | Chỉ hiện với Admin có quyền auth.sidebar.manage |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Kéo thả nhóm để sắp xếp lại | Preview cập nhật |
| 2 | Toggle ẩn/hiện mục menu | Mục đó ẩn/hiện trên sidebar |
| 3 | Đổi nhãn tên mục | — |
| 4 | Nhấn 'Lưu' | Cài đặt được lưu cho tài khoản của mình |
| 5 | (Admin) Chọn vai trò để áp dụng, nhấn 'Áp dụng cho vai trò' | Cài đặt được ghi cho tất cả user trong vai trò đó |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Thành công | Toast 'Sidebar preferences saved' |
| Lỗi quyền | 403 nếu dùng API key không gắn với user thật |

### F01-N — Đổi ngôn ngữ giao diện

Truy cập: Dropdown ngôn ngữ trong menu profile hoặc footer trang đăng nhập

#### Luồng thao tác:

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Chọn ngôn ngữ từ dropdown | Gửi request đổi locale |
| 2 | — | Cookie locale được set (1 năm). Trang tải lại với ngôn ngữ mới |

*Source: Code Evidence — Không cần đăng nhập để đổi ngôn ngữ. Cookie tồn tại 1 năm — áp dụng cả trang đăng nhập.*

# 4. Yêu cầu giao diện

## 4.1. Danh sách màn hình

| **Screen** | **Route / Path** | **Access Role** |
| --- | --- | --- |
| Đăng nhập | /login | Tất cả (chưa đăng nhập) |
| Yêu cầu đặt lại mật khẩu | /reset | Tất cả (chưa đăng nhập) |
| Đặt mật khẩu mới | /reset/{token} | Người nhận email reset |
| Danh sách người dùng | /backend/users | Admin |
| Tạo người dùng | /backend/users/create | Admin |
| Chỉnh sửa người dùng | /backend/users/[id]/edit | Admin |
| Danh sách vai trò | /backend/roles | Admin |
| Tạo vai trò | /backend/roles/create | Admin |
| Chỉnh sửa vai trò + ACL | /backend/roles/[id]/edit | Admin |
| Hồ sơ cá nhân | /backend/profile | Tất cả (đã đăng nhập) |
| Đổi mật khẩu | /backend/profile/change-password | Tất cả (đã đăng nhập) |
| Cài đặt hệ thống (Auth) | /backend/auth/settings | Admin |

## 4.2. Email hệ thống gửi đi

| **Email Type** | **Trigger / When Sent** | **Main Content** |
| --- | --- | --- |
| Email đặt lại mật khẩu | Người dùng yêu cầu reset tại /reset | Link đặt lại mật khẩu. Link hết hạn sau 60 phút. |
| Email mời (Invitation) | Admin tạo tài khoản mới Status: Not Implemented | Link kích hoạt tài khoản và đặt mật khẩu lần đầu. TTL chưa chốt: SRS cũ ghi 7 ngày, SPEC-038 đề xuất 48 giờ. |

# 5. Yêu cầu phi chức năng

## 5.1. Hiệu năng

| **Requirement** | **Value** |
| --- | --- |
| Danh sách người dùng — trang tải | Tối đa 100 user/trang |
| Tìm kiếm người dùng | Kết quả cập nhật ngay khi gõ (debounce) |
| Phiên đăng nhập (JWT) | Hết hạn sau 8 giờ (có thể gia hạn bằng refresh token) |
| Cache quyền RBAC | Tối đa 5 phút — sau đó tự cập nhật. Xoá ngay khi Admin đổi quyền. |

## 5.2. Bảo mật

| **Requirement** | **Implementation / Control** |
| --- | --- |
| Mật khẩu không lưu dưới dạng văn bản | Mã hoá bằng bcrypt (cost 10) |
| Cookie xác thực không đọc được bằng JavaScript | httpOnly cookie |
| Không tiết lộ email có tồn tại hay không | Trang reset luôn báo thành công dù email tồn tại hay không |
| Giới hạn số lần thử đăng nhập | 5 lần/60 giây trên cùng email. 20 lần/60 giây trên cùng IP. |
| Giới hạn yêu cầu reset | 3 lần/60 giây trên cùng email |
| Quyền hạn theo tính năng | Mỗi trang và API kiểm trả feature trước khi cho phép |
| Cách ly dữ liệu giữa các tenant | Mọi query đều được lọc theo tenantId |

## 5.3. Độ tin cậy

| **Requirement** | **Implementation / Control** |
| --- | --- |
| Xoá người dùng an toàn | Status: Pending Decision — SRS cũ ghi soft delete, nhưng code hiện tại xoá các liên kết liên quan và gọi deleteOrmEntity(..., soft:false). Không khẳng định soft delete trong V1. |
| Đổi mật khẩu xoá phiên cũ | Sau khi đổi mật khẩu: tất cả phiên đăng nhập cũ bị xoá |
| Quyền cập nhật gần real-time | Cache RBAC TTL 5 phút — tối đa 5 phút trễ sau khi Admin đổi quyền |
| Link reset dùng một lần | Token bị đánh dấu 'đã dùng' sau khi đặt mật khẩu thành công |

# 6. Sơ đồ và Tài liệu đính kèm

## 6.1. Tóm tắt — Ai làm được gì

| **Feature** | **Guest** | **Employee** | **Admin** | **Super Admin** |
| --- | --- | --- | --- | --- |
| Đăng nhập / Đặt lại mật khẩu | ✓ | ✓ | ✓ | ✓ |
| Xem hồ sơ cá nhân / Đổi mật khẩu | ✗ | ✓ | ✓ | ✓ |
| Tuỳ chỉnh sidebar của mình | ✗ | ✓ | ✓ | ✓ |
| Xem danh sách người dùng | ✗ | ✗ | ✓ | ✓ |
| Tạo / Sửa / Xoá người dùng | ✗ | ✗ | ✓ | ✓ |
| Quản lý vai trò và quyền ACL | ✗ | ✗ | ✓ | ✓ |
| Áp dụng sidebar cho vai trò khác | ✗ | ✗ | ✓ (nếu có quyền) | ✓ |
| Tạo người dùng với vai trò superadmin | ✗ | ✗ | ✗ | ✓ |
| Quản lý người dùng cross-tenant | ✗ | ✗ | ✗ | ✓ |

## 6.2. Thông báo hiển thị cho người dùng

| **Message ID** | **Display Message** | **Trigger Condition** |
| --- | --- | --- |
| MSG-01 | Invalid email or password | Đăng nhập sai email hoặc mật khẩu |
| MSG-02 | You do not have permission to access this area. Please contact your administrator. | Đăng nhập nhưng không đủ quyền vào khu vực yêu cầu |
| MSG-03 | Too many login attempts | Đăng nhập quá nhiều lần trong thời gian ngắn |
| MSG-04 | An error occurred. Please try again. | Lỗi không xác định khi đăng nhập |
| MSG-05 | Tenant not found. Clear the tenant selection and try again. | Tenant ID trong URL/cookie không hợp lệ |
| MSG-06 | You're logging in to {tenant} tenant. | Có tenant ID hợp lệ — banner xanh lá |
| MSG-07 | If an account with that email exists, we sent a reset link. Please check your inbox. | Sau khi gửi yêu cầu đặt lại mật khẩu |
| MSG-08 | Please enter a valid email address. | Email sai định dạng tại trang /reset |
| MSG-09 | Too many password reset requests | Gửi request reset quá nhiều lần |
| MSG-10 | Unable to reset password | Link reset hết hạn hoặc đã dùng |
| MSG-11 | Password does not meet the requirements. | Mật khẩu mới không đủ mạnh |
| MSG-12 | Email already in use | Tạo/sửa user với email đã tồn tại trong tenant |
| MSG-13 | Role has assigned users | Cố xoá vai trò đang có người dùng |
| MSG-14 | Current password is incorrect. | Đổi mật khẩu cá nhân — mật khẩu hiện tại sai |

## 6.3. Trường dữ liệu — Form tạo/sửa Người dùng

| **Applicable Field** | **Type** | **Required** | **Limit** | **Description** |
| --- | --- | --- | --- | --- |
| Email | email | ✓ | Tối đa 320 ký tự | Phải đúng định dạng RFC. Duy nhất trong tenant. |
| Mật khẩu | password | ✓ (tạo mới) | Tối thiểu 6 ký tự (mặc định) | Tuỳ chính sách bổ sung: chữ hoa, số, ký tự đặc biệt |
| Tenant | dropdown | ✓ (Super Admin) | — | Chỉ Super Admin mới chọn được tenant khác |
| Organization | dropdown | ✓ | — | Phải thuộc tenant đang chọn |
| Vai trò | multi-select | Không | — | Không thể chọn 'superadmin' nếu không phải Super Admin |

## 6.4. Tổng hợp điểm SRS cũ khác code thật

*Status: Specification Mismatch — Mô tả cũ sai so với thực tế:*

| **Mô tả cũ** | **Thực tế** |
| --- | --- |
| Phiên đăng nhập hết hạn sau 24h | Thực tế: 8 giờ (có refresh token) |
| Link reset mật khẩu hết hạn sau 2 giờ | Thực tế: 60 phút |
| Giới hạn đăng nhập: 10 lần/phút/IP | Thực tế: 5 lần/60s (email) + 20 lần/60s (IP) |
| Giới hạn reset: 5 lần/giờ/email | Thực tế: 3 lần/60 giây |
| Đăng xuất xoá toàn bộ phiên | Thực tế: xoá cookie; nếu có session\_token thì xoá session record tương ứng; JWT đã phát hành tự hết hạn sau 8h |
| Hiện thông báo 'Tài khoản bị vô hiệu hóa' | Thực tế: luôn hiện 'Invalid email or password' (anti-enumeration) |

*Status: Not Implemented — Tính năng SRS yêu cầu nhưng chưa làm:*

| **Feature** | **Evidence hiện tại** | **Ghi chú V1** |
| --- | --- | --- |
| Khoá tài khoản sau 5 lần đăng nhập sai liên tiếp (15 phút) | User entity chưa có lockedUntil / failedLoginCount; api/login.ts chỉ rate-limit request. | Có notification type auth.account.locked, nhưng chưa thấy flow khóa tài khoản. |
| Admin không thể tự xoá tài khoản của mình | auth.users.delete xoá theo id, chưa thấy guard so sánh với actor auth.sub. | Cần thêm guard + integration test. |
| Tenant phải có ít nhất 1 Admin — không xoá Admin cuối cùng | Delete user command chưa count admin còn lại theo tenant. | Cần chốt định nghĩa Admin: role name admin hay feature set. |
| Email mời (invitation) đầy đủ với link kích hoạt và đặt mật khẩu lần đầu | SPEC-038 đã mô tả thiết kế, nhưng code create user vẫn bắt buộc password và chưa có sendInviteEmail. | Cần implement theo SPEC-038 hoặc retire/cập nhật spec. |

# 7. V1 Sign-off Notes

## 7.1. Đã xác nhận theo code/test/doc

| **User Group** | **Kết luận V1** |
| --- | --- |
| Đăng nhập / đăng xuất / refresh token | Đã implement. Login dùng /api/auth/login; JWT auth\_token hết hạn sau 8 giờ; remember=true tạo refresh/session token. |
| Reset password | Đã implement. Request reset dùng generic success để tránh lộ email, token hết hạn sau 60 phút, confirm reset xoá session cũ. |
| User CRUD | Đã implement phần create/update/list/delete cơ bản với RBAC guard. Delete còn thiếu self-delete guard và last-admin guard. |
| Role CRUD + ACL | Đã implement. Không xoá role đang có user; ACL role/user có API riêng; cache RBAC được invalidate khi đổi ACL. |
| Profile | Đã implement đổi email/đổi mật khẩu cá nhân; đổi mật khẩu yêu cầu current password và re-issue JWT. |
| Sidebar preferences / admin nav | Đã có API, entities và admin nav merge preferences/RBAC. UI drag-drop/apply-to-role cần audit sâu hơn nếu muốn xác nhận 100%. |
| Locale switching | Đã có API public GET/POST và login page hỗ trợ đổi ngôn ngữ. |

## 7.2. Quyết định còn mở

| **Quyết định** | **Lý do cần chốt** |
| --- | --- |
| Invitation TTL là 48 giờ hay 7 ngày | SPEC-038 đề xuất 48 giờ; SRS cũ ghi 7 ngày; code chưa implement. |
| Xoá user là hard delete hay soft delete | SRS cũ ghi soft delete, nhưng command hiện gọi deleteOrmEntity(..., soft:false) và xoá các liên kết liên quan. |
| Account lockout scope | Cần chốt khóa theo email, user, tenant hay IP; hiện code mới có rate limit request. |
| Last-admin rule | Cần chốt "Admin" dựa trên role name admin, ACL feature, hay tenant owner concept. |

## 7.3. Coverage cần bổ sung trước khi nghiệm thu full

* Integration test: Admin không thể tự xoá tài khoản của mình.
* Integration test: Không thể xoá Admin cuối cùng trong tenant.
* Integration test: Account lockout sau N lần đăng nhập sai nếu tính năng được implement.
* Integration test: Invitation create/resend/accept nếu SPEC-038 được implement.
* UI audit: Sidebar drag-drop, rename, hide/show và apply-to-role behavior.

# Phụ lục — Xác nhận tài liệu

Bảng này dùng để ghi nhận việc review và ký duyệt tài liệu. Có thể cập nhật trực tiếp trong Word khi gửi cho PM/KH.

| **Role** | **Full Name** | **Date** | **Signature** | **Notes** |
| --- | --- | --- | --- | --- |
| Product Owner / PM |  |  |  |  |
| Customer Representative |  |  |  |  |
| Business Analyst |  |  |  |  |
| QA Lead |  |  |  |  |
| Tech Lead |  |  |  |  |

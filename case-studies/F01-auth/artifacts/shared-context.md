# Shared Context - F01-auth

> Shared module-level rules for all feature-scoped Step 1-4 runs. Step 1-4 should read this file together with the feature `srs-slice.md` and `feature.json`, not the full SRS.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Domain | `Foundation` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Shared pre-feature context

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

## Shared non-feature constraints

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


# SRS Slice - F01-auth / F01-F

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-F` |
| Feature ID | `F-F01-auth-06` |
| Feature Name | Tạo người dùng mới |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-F-tao-nguoi-dung-moi/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 304-353 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


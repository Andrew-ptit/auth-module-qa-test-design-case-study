# SRS Slice - F01-auth / F01-J

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-J` |
| Feature ID | `F-F01-auth-10` |
| Feature Name | Tạo / Chỉnh sửa vai trò và ACL |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-J-tao-chinh-sua-vai-tro-va-acl/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 438-480 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


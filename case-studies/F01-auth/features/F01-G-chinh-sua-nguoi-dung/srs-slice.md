# SRS Slice - F01-auth / F01-G

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-G` |
| Feature ID | `F-F01-auth-07` |
| Feature Name | Chỉnh sửa người dùng |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-G-chinh-sua-nguoi-dung/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 354-390 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


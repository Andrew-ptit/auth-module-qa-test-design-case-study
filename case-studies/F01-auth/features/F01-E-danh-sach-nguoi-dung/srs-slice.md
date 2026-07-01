# SRS Slice - F01-auth / F01-E

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-E` |
| Feature ID | `F-F01-auth-05` |
| Feature Name | Danh sách người dùng |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-E-danh-sach-nguoi-dung/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 262-303 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


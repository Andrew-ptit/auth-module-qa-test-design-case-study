# SRS Slice - F01-auth / F01-L

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-L` |
| Feature ID | `F-F01-auth-12` |
| Feature Name | Hồ sơ cá nhân |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-L-ho-so-ca-nhan/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 497-533 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


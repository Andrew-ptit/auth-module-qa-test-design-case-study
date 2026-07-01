# SRS Slice - F01-auth / F01-C

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-C` |
| Feature ID | `F-F01-auth-03` |
| Feature Name | Đặt mật khẩu mới từ link email |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-C-dat-mat-khau-moi-tu-link-email/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 205-245 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


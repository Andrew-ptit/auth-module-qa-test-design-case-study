# SRS Slice - F01-auth / F01-H

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-H` |
| Feature ID | `F-F01-auth-08` |
| Feature Name | Xóa người dùng |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-H-xoa-nguoi-dung/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 391-410 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


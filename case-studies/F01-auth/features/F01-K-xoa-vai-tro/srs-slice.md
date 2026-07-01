# SRS Slice - F01-auth / F01-K

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-K` |
| Feature ID | `F-F01-auth-11` |
| Feature Name | Xóa vai trò |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-K-xoa-vai-tro/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 481-496 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


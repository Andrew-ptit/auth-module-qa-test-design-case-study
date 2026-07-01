# SRS Slice - F01-auth / F01-I

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-I` |
| Feature ID | `F-F01-auth-09` |
| Feature Name | Danh sách vai trò |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-I-danh-sach-vai-tro/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 411-437 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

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


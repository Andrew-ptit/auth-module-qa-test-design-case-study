# SRS Slice - F01-auth / F01-M

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-M` |
| Feature ID | `F-F01-auth-13` |
| Feature Name | Tùy chỉnh Sidebar |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-M-tuy-chinh-sidebar/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 534-573 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

### F01-M — Tuỳ chỉnh Sidebar

Đường dẫn: Truy cập qua menu Profile → Sidebar settings

Mô tả màn hình / Layout:

Panel hoặc trang cài đặt gồm:

* Danh sách các nhóm menu và mục menu trong sidebar
* Cho phép kéo thả để sắp xếp lại thứ tự nhóm
* Ẩn/hiện từng mục menu
* Đổi nhãn tên mục menu
* (Admin có quyền auth.sidebar.manage) Áp dụng cấu hình này cho toàn bộ một vai trò

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Thứ tự nhóm | Kéo thả (drag-and-drop) | Không | Tối đa 200 nhóm |
| Nhãn nhóm / mục | Text input | Không | 1–120 ký tự |
| Ẩn mục | Toggle/Checkbox | Không | Tối đa 500 mục được ẩn |
| Áp dụng cho vai trò | Multi-select vai trò | Không | Chỉ hiện với Admin có quyền auth.sidebar.manage |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Kéo thả nhóm để sắp xếp lại | Preview cập nhật |
| 2 | Toggle ẩn/hiện mục menu | Mục đó ẩn/hiện trên sidebar |
| 3 | Đổi nhãn tên mục | — |
| 4 | Nhấn 'Lưu' | Cài đặt được lưu cho tài khoản của mình |
| 5 | (Admin) Chọn vai trò để áp dụng, nhấn 'Áp dụng cho vai trò' | Cài đặt được ghi cho tất cả user trong vai trò đó |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Thành công | Toast 'Sidebar preferences saved' |
| Lỗi quyền | 403 nếu dùng API key không gắn với user thật |


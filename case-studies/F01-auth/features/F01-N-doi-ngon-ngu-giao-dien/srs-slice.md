# SRS Slice - F01-auth / F01-N

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-N` |
| Feature ID | `F-F01-auth-14` |
| Feature Name | Đổi ngôn ngữ giao diện |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-N-doi-ngon-ngu-giao-dien/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 574-586 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

### F01-N — Đổi ngôn ngữ giao diện

Truy cập: Dropdown ngôn ngữ trong menu profile hoặc footer trang đăng nhập

#### Luồng thao tác:

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Chọn ngôn ngữ từ dropdown | Gửi request đổi locale |
| 2 | — | Cookie locale được set (1 năm). Trang tải lại với ngôn ngữ mới |

*Source: Code Evidence — Không cần đăng nhập để đổi ngôn ngữ. Cookie tồn tại 1 năm — áp dụng cả trang đăng nhập.*


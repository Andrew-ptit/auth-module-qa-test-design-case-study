# SRS Slice - F01-auth / F01-D

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-D` |
| Feature ID | `F-F01-auth-04` |
| Feature Name | Đăng xuất |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-D-dang-xuat/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 246-261 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

### F01-D — Đăng xuất

Truy cập: Nút 'Đăng xuất' trong menu profile (góc trên phải) hoặc gọi trực tiếp /api/auth/logout

#### Luồng thao tác:

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhấn 'Đăng xuất' từ dropdown profile | Cookie auth\_token bị xoá |
| 2 | — | Redirect về /login |

#### Quy tắc nghiệp vụ:

* Sau khi đăng xuất, truy cập bất kỳ trang backend nào đều bị redirect về /login
* Status: Confirmed Cookie auth\_token và session\_token bị xoá khi đăng xuất. Nếu request có session\_token, session record tương ứng cũng bị xoá khỏi DB. JWT đã phát hành không có cơ chế revoke server-side riêng và tự hết hạn sau 8 giờ.


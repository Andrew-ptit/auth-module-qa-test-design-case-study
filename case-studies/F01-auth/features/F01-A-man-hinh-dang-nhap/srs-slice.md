# SRS Slice - F01-auth / F01-A

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-A` |
| Feature ID | `F-F01-auth-01` |
| Feature Name | Màn hình đăng nhập |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-A-man-hinh-dang-nhap/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 112-162 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

### F01-A — Màn hình đăng nhập

Đường dẫn: /login

Mô tả màn hình / Layout:

Trang trắng, giữa màn hình là một Card nhỏ (max-width 384px). Trong Card gồm:

* Logo Open Mercato + tiêu đề thương hiệu ở trên
* Banner tenant (nếu đang đăng nhập vào tenant cụ thể)
* Banner thông báo lỗi (nếu có)
* Form: Email → Mật khẩu → Checkbox 'Ghi nhớ đăng nhập' → Nút 'Đăng nhập'
* Link 'Quên mật khẩu?' phía dưới nút

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Email | Text input (type=email) | Bắt buộc | Phải đúng định dạng email |
| Mật khẩu | Text input (type=password) | Bắt buộc | — |
| Ghi nhớ đăng nhập | Checkbox | Không | Nếu chọn: phiên đăng nhập kéo dài nhiều ngày |
| [Ẩn] Tenant ID | Hidden input | Không | Tự động điền nếu URL có ?tenant= hoặc từ cookie |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhập email và mật khẩu | — |
| 2 | Nhấn 'Đăng nhập' | Nút chuyển sang trạng thái loading (disabled, hiện chữ 'Loading...') |
| 3 | — | Nếu thành công: chuyển hướng về trang chính hoặc URL được yêu cầu |
| 4 | — | Nếu sai thông tin: hiện banner đỏ 'Invalid email or password' |
| 5 | — | Nếu không đủ quyền (requireRole): hiện 'You do not have permission to access this area' |
| 6 | — | Nếu quá nhiều lần thử: hiện 'Too many login attempts' |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Nút 'Đăng nhập' bị disable, hiện text 'Loading...' |
| Lỗi đăng nhập | Banner đỏ xuất hiện bên trên form, nút trở lại bình thường |
| Có tenant | Banner xanh lá hiện tên tenant đang đăng nhập vào, có nút 'Clear' để bỏ chọn |
| Tenant không hợp lệ | Banner đỏ 'Tenant not found', có nút 'Clear' — form không cho submit |
| Tenant đang load | Banner xanh hiện 'Loading tenant details...' |
| Đăng nhập thành công | Trang được redirect, không còn ở /login |

*Source: Code Evidence — Nếu URL có ?requireRole= hoặc ?requireFeature=: hiện Notice thông báo yêu cầu quyền trước form.*

*Source: Code Evidence — Tenant ID được lưu vào localStorage và cookie om\_login\_tenant (14 ngày) — tự động điền lại khi vào /login lần sau.*

*Status: Specification Mismatch — Session tồn tại 8 giờ (SRS cũ ghi 24h). Nếu chọn 'Ghi nhớ': refresh token kéo dài thêm.*


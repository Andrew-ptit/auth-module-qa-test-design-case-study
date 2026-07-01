# SRS Slice - F01-auth / F01-B

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-B` |
| Feature ID | `F-F01-auth-02` |
| Feature Name | Yêu cầu đặt lại mật khẩu |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-B-yeu-cau-dat-lai-mat-khau/feature.json` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| Source SRS | `.ai/docs/markdown/Foundation/SRS-F01-auth.md` |
| Source Lines | 163-204 |
| Generated | 2026-06-27 16:34:24 +07:00 |

## Scoped feature section

### F01-B — Yêu cầu đặt lại mật khẩu

Đường dẫn: /reset

Mô tả màn hình / Layout:

Trang trắng, giữa màn hình là một Card nhỏ. Trong Card:

* Tiêu đề 'Đặt lại mật khẩu' + mô tả ngắn
* Form: ô nhập Email → Nút 'Gửi link đặt lại'
* Sau khi gửi: thay form bằng thông báo thành công

#### Danh sách fields trong form:

| **Field Name** | **Input Type** | **Required** | **Validation / Notes** |
| --- | --- | --- | --- |
| Email | Text input (type=email) | Bắt buộc | Phải đúng định dạng email |

#### Luồng thao tác (User Flow):

| **Step** | **User Action** | **System Response** |
| --- | --- | --- |
| 1 | Nhập email vào ô | — |
| 2 | Nhấn 'Gửi link đặt lại' | Nút bị disable |
| 3 | — | Nếu email hợp lệ: ẩn form, hiện thông báo thành công |
| 4 | — | Nếu email không đúng định dạng: hiện lỗi bên dưới ô email |

#### Trạng thái UI:

| **UI State** | **Description / Behavior** |
| --- | --- |
| Loading | Nút disable, hiện '...' |
| Thành công | Ẩn form, hiện text: 'If an account with that email exists, we sent a reset link. Please check your inbox.' |
| Email sai định dạng | Hiện lỗi đỏ bên dưới ô email: 'Please enter a valid email address.' |
| Lỗi khác | Hiện banner lỗi đỏ phía trên form |

*Status: Specification Mismatch — Hệ thống luôn hiện thông báo thành công dù email có tồn tại hay không — để tránh lộ thông tin tài khoản.*

*Status: Specification Mismatch — Link đặt lại hết hạn sau 60 phút (SRS cũ ghi 2 giờ).*

*Source: Code Evidence — Giới hạn: tối đa 3 lần gửi/60 giây trên cùng email. Vượt → hiện lỗi 'Too many password reset requests'.*


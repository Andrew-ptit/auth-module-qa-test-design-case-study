# 2. Test Conditions - F01-auth / F01-D

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [PASS]
- Không có Pending/Out-scope cản Step 3; các dòng từ `01-diem-mo-ho.md` đã được map thành Confirmed hoặc Baseline.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[FUNC]` | COND-F01-auth-F01D-001 - Kiểm tra đăng xuất từ dropdown profile xoá `auth_token` khỏi trình duyệt theo luồng đăng xuất đã xác nhận. [trace: F-F01-auth-04 / AC-US-F-F01-auth-04-01-01 / BR-F-F01-auth-04-01] |  | OK |  |
| 2 | `[FUNC]` | COND-F01-auth-F01D-002 - Kiểm tra gọi trực tiếp `/api/auth/logout` được xử lý như cùng luồng đăng xuất và redirect về `/login`. [trace: F-F01-auth-04 / AC-US-F-F01-auth-04-01-02 / BR-F-F01-auth-04-01 / BA#1] | 1 | OK | BA#1 confirmed |
| 3 | `[INT]` | COND-F01-auth-F01D-003 - Kiểm tra khi request có `session_token`, hệ thống xoá `session_token` cookie và session record tương ứng với request hiện tại. [trace: F-F01-auth-04 / AC-US-F-F01-auth-04-01-01 / AC-US-F-F01-auth-04-01-03 / BR-F-F01-auth-04-01 / BA#2] | 2 | OK | BA#2 confirmed |
| 4 | `[SEC]` | COND-F01-auth-F01D-004 - Kiểm tra sau khi đăng xuất, truy cập bất kỳ trang backend nào bị redirect về `/login`. [trace: F-F01-auth-04 / AC-US-F-F01-auth-04-01-02 / BR-F-F01-auth-04-01] |  | OK |  |
| 5 | `[SEC]` | COND-F01-auth-F01D-005 - Kiểm tra hành vi sau đăng xuất không dựa vào revoke JWT server-side riêng; expected dựa trên cookie trình duyệt bị xoá và JWT cũ tự hết hạn sau 8 giờ. [trace: F-F01-auth-04 / BR-F-F01-auth-04-02 / BA#3] | 3 | OK | BA#3 confirmed |

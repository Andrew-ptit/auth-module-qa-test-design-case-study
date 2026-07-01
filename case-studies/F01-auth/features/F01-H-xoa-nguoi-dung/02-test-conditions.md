# 2. Test Conditions - F01-auth / F01-H

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [OUT-SCOPE V1]
- STT 2: Last-admin guard đang Not Implemented trong shared-context/slice. Không gen testcase enforcement cho rule này trong V1; chỉ ghi coverage gap/known limitation.
- STT 3: Self-delete guard và last-admin block message đều chưa implemented/chưa có source. Không gen expected API status/message cho hai guard này trong V1; ghi pending enhancement hoặc coverage gap.

### [BASELINE / CONFIGURABLE]
- STT 1: Baseline V1 theo code evidence/shared-context: test hành vi người dùng bị xóa khỏi danh sách, các liên kết UserAcl/UserRole/Session/PasswordReset bị xóa theo. Không assert soft-delete/recovery/audit vì hard-delete vs so…

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[PERM]` | COND-F01-auth-F01H-001 - Kiểm quyền xóa người dùng chỉ khả dụng và được thực thi cho Admin/Super Admin trong phạm vi tenant. [trace: F01-H; AC-US-F-F01-auth-08-01-01; BR-F-F01-auth-08-01] |  | OK |  |
| 2 | `[FUNC]` | COND-F01-auth-F01H-002 - Kiểm thao tác Delete từ menu dòng người dùng hiển thị hộp thoại xác nhận xóa đúng ngữ cảnh người dùng được chọn. [trace: F01-H; AC-US-F-F01-auth-08-01-01; BR-F-F01-auth-08-01] |  | OK |  |
| 3 | `[FUNC]` | COND-F01-auth-F01H-003 - Kiểm thao tác Hủy trên hộp thoại xác nhận đóng hộp thoại và không làm thay đổi danh sách người dùng. [trace: F01-H; AC-US-F-F01-auth-08-01-01; BR-F-F01-auth-08-01] |  | OK |  |
| 4 | `[FUNC]` | COND-F01-auth-F01H-004 - Kiểm xác nhận xóa theo baseline V1 làm người dùng biến khỏi danh sách và hiển thị toast `User deleted`, không assert soft-delete, recovery hoặc audit. [trace: F01-H; AC-US-F-F01-auth-08-01-03; BR-F-F01-auth-08-01] | 1 | OK | BA#1 baseline/configurable |
| 5 | `[INT]` | COND-F01-auth-F01H-005 - Kiểm xác nhận xóa theo baseline V1 xóa các liên kết UserAcl, UserRole, Session và PasswordReset của người dùng bị xóa. [trace: F01-H; AC-US-F-F01-auth-08-01-03; BR-F-F01-auth-08-01] | 1 | OK | BA#1 baseline/configurable |
| 6 | `[PERM]` | COND-F01-auth-F01H-006 - Kiểm guard không cho Admin tự xóa tài khoản của chính mình sau khi rule self-delete và expected API/UI message được chốt. [trace: F01-H; AC-US-F-F01-auth-08-01-02; BR-F-F01-auth-08-03] | 3 | Out-scope | Out-scope V1 theo BA#3: Self-delete guard và last-admin block message đều chưa implemented/chưa có source. Không gen expected API status/messag… |
| 7 | `[PERM]` | COND-F01-auth-F01H-007 - Kiểm guard không cho xóa Admin cuối cùng trong tenant sau khi định nghĩa Admin và expected API/UI message được chốt. [trace: F01-H; AC-US-F-F01-auth-08-01-04; BR-F-F01-auth-08-02] | 2, 3 | Out-scope | Out-scope V1 theo BA#2: Last-admin guard đang Not Implemented trong shared-context/slice. Không gen testcase enforcement cho rule này trong V1;…; Out-scope V1 theo BA#3: Self-delete guard và last-admin block message đều chưa implemented/chưa có source. Không gen expected API status/messag… |

## Out of scope from Step 1

- STT 2: Last-admin guard đang Not Implemented trong shared-context/slice. Không gen testcase enforcement cho rule này trong V1; chỉ ghi coverage gap/known limitation.
- STT 3: Self-delete guard và last-admin block message đều chưa implemented/chưa có source. Không gen expected API status/message cho hai guard này trong V1; ghi pending enhancement hoặc coverage gap.

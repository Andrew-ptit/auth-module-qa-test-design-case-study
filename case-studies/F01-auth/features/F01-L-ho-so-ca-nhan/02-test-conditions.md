# 2. Test Conditions - F01-auth / F01-L

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BASELINE / CONFIGURABLE]
- STT 1: Dùng baseline password policy theo shared-context: default tối thiểu 6 ký tự, policy mạnh hơn phụ thuộc env/config. Step sau gen testcase minLength=6 mặc định và condition/config-driven cho policy bổ sung nếu môi trường…

### [PASS]
- Không có Pending/Out-scope cản Step 3; các dòng từ `01-diem-mo-ho.md` đã được map thành Confirmed hoặc Baseline.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[FUNC]` | COND-F01-auth-F01L-001 - Kiem tra trang ho so ca nhan hien thi email hien tai, nut `Doi email`, khu vuc bao mat voi nut `Doi mat khau`, va danh sach vai tro hien tai. Trace: AC-US-F-F01-auth-12-01-01, BR-F-F01-auth-12-01. |  | OK |  |
| 2 | `[PERM]` | COND-F01-auth-F01L-002 - Kiem tra nguoi dung da dang nhap chi xem duoc danh sach vai tro hien tai tren ho so ca nhan va khong co thao tac sua vai tro tai man hinh nay. Trace: AC-US-F-F01-auth-12-01-01, BR-F-F01-auth-12-01. |  | OK |  |
| 3 | `[FUNC]` | COND-F01-auth-F01L-003 - Kiem tra nhan `Doi email` mo o nhap email moi. Trace: AC-US-F-F01-auth-12-02-01, BR-F-F01-auth-12-02. |  | OK |  |
| 4 | `[FUNC]` | COND-F01-auth-F01L-004 - Kiem tra doi email thanh cong khi email moi dung dinh dang, khac email hien tai, va chua duoc dung trong tenant; he thong cap nhat email va hien toast thanh cong. Trace: AC-US-F-F01-auth-12-02-02, BR-F-F01-auth-12-02. |  | OK |  |
| 5 | `[NEG]` | COND-F01-auth-F01L-005 - Kiem tra he thong tu choi doi email khi email moi da duoc dung trong cung tenant va hien loi `Email already in use`. Trace: AC-US-F-F01-auth-12-02-02, AC-US-F-F01-auth-12-02-03, BR-F-F01-auth-12-02. | 3 | OK | BA#3 confirmed |
| 6 | `[NEG]` | COND-F01-auth-F01L-006 - Kiem tra he thong tu choi doi email khi email moi trung voi email hien tai cua nguoi dung. Trace: AC-US-F-F01-auth-12-02-02, AC-US-F-F01-auth-12-02-03, BR-F-F01-auth-12-02. |  | OK |  |
| 7 | `[NEG]` | COND-F01-auth-F01L-007 - Kiem tra he thong validate email moi theo input type email va khong cap nhat khi email khong dung dinh dang. Trace: AC-US-F-F01-auth-12-02-02, AC-US-F-F01-auth-12-02-03, BR-F-F01-auth-12-02. |  | OK |  |
| 8 | `[FUNC]` | COND-F01-auth-F01L-008 - Kiem tra nhan `Doi mat khau` dieu huong sang `/backend/profile/change-password`. Trace: AC-US-F-F01-auth-12-03-01, BR-F-F01-auth-12-03. |  | OK |  |
| 9 | `[FUNC]` | COND-F01-auth-F01L-009 - Kiem tra doi mat khau thanh cong khi mat khau hien tai dung va mat khau moi dap ung chinh sach mat khau; he thong hien toast thanh cong. Trace: AC-US-F-F01-auth-12-03-02, BR-F-F01-auth-12-03. | 1 | OK | BA#1 baseline/configurable |
| 10 | `[NEG]` | COND-F01-auth-F01L-010 - Kiem tra he thong tu choi doi mat khau khi mat khau hien tai sai va hien loi `Current password is incorrect.` Trace: AC-US-F-F01-auth-12-03-03, BR-F-F01-auth-12-03. |  | OK |  |
| 11 | `[BVA]` | COND-F01-auth-F01L-011 - Kiem tra ranh gioi do dai mat khau moi theo baseline mac dinh toi thieu 6 ky tu. Trace: AC-US-F-F01-auth-12-03-02, AC-US-F-F01-auth-12-03-03, BR-F-F01-auth-12-03. | 1 | OK | BA#1 baseline/configurable |
| 12 | `[FUNC]` | COND-F01-auth-F01L-012 - Kiem tra chinh sach mat khau bo sung duoc ap dung theo env/config khi moi truong bat yeu cau manh hon baseline. Trace: AC-US-F-F01-auth-12-03-02, AC-US-F-F01-auth-12-03-03, BR-F-F01-auth-12-03. | 1 | OK | BA#1 baseline/configurable |
| 13 | `[SEC]` | COND-F01-auth-F01L-013 - Kiem tra sau khi doi mat khau thanh cong, session hien tai duoc re-issue JWT/tiep tuc hop le va cac phien cu/thiet bi khac bi xoa, phai dang nhap lai. Trace: AC-US-F-F01-auth-12-03-02, BR-F-F01-auth-12-04. | 2 | OK | BA#2 confirmed |

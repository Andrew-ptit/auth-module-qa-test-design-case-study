# 2. Test Conditions - F01-auth / F01-N

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [PASS]
- `01-diem-mo-ho.md` không có dòng mơ hồ; requirement đủ rõ để gen test conditions.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[PERM]` | COND-F01-auth-F01N-001 - Kiem tra chuc nang doi ngon ngu co the thuc hien khong can dang nhap tai trang dang nhap va co the thuc hien khi da dang nhap tu menu profile hoac footer. [trace: AC-US-F-F01-auth-14-01-03 / BR-F-F01-auth-14-02] |  | OK |  |
| 2 | `[FUNC]` | COND-F01-auth-F01N-002 - Kiem tra khi user chon ngon ngu tu dropdown, he thong gui request doi locale dung theo ngon ngu duoc chon. [trace: AC-US-F-F01-auth-14-01-01 / BR-F-F01-auth-14-01] |  | OK |  |
| 3 | `[FUNC]` | COND-F01-auth-F01N-003 - Kiem tra request doi locale thanh cong set cookie locale voi thoi han ton tai 1 nam. [trace: AC-US-F-F01-auth-14-01-02 / BR-F-F01-auth-14-01] |  | OK |  |
| 4 | `[FUNC]` | COND-F01-auth-F01N-004 - Kiem tra sau khi cookie locale duoc set, trang tai lai va hien thi giao dien theo ngon ngu moi. [trace: AC-US-F-F01-auth-14-01-03 / BR-F-F01-auth-14-02] |  | OK |  |

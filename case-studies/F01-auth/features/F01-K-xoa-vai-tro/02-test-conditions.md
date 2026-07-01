# 2. Test Conditions - F01-auth / F01-K

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [OUT-SCOPE V1]
- STT 1: Rule `Không thể đổi tên vai trò đang có người dùng được gán` thuộc F01-J chỉnh sửa vai trò, không thuộc F01-K xóa vai trò. F01-K chỉ gen conditions/testcases cho delete role, bao gồm không xóa role đang có user với mess…

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[FUNC]` | COND-F01-auth-F01K-001 - Kiem tra thao tac chon Delete tren dong vai tro hien thi hop thoai xac nhan. Trace: AC-US-F-F01-auth-11-01-01. |  | OK |  |
| 2 | `[FUNC]` | COND-F01-auth-F01K-002 - Kiem tra xac nhan xoa vai tro chua co nguoi dung duoc gan se xoa vai tro va hien thi toast `Role deleted`. Trace: AC-US-F-F01-auth-11-01-02, BR-F-F01-auth-11-01. |  | OK |  |
| 3 | `[NEG]` | COND-F01-auth-F01K-003 - Kiem tra he thong khong cho xoa vai tro dang co nguoi dung duoc gan va hien thi loi `Role has assigned users`. Trace: BR-F-F01-auth-11-01. |  | OK | OK: rule xóa role đang có user thuộc F01-K; STT 1 của Step 1 chỉ loại bỏ rule đổi tên role khỏi F01-K. |

| 4 | `[PERM]` | COND-F01-auth-F01K-004 - Kiem tra Employee khong co quyen quan ly vai tro khong the thuc hien xoa vai tro qua UI hoac request truc tiep. Trace: shared context muc 2.2, 4.1, 5.2, 6.1. |  | OK | Added in Step 3-FIX de dong trace cho TC permission. |
| 5 | `[SEC]` | COND-F01-auth-F01K-005 - Kiem tra Guest/chua dang nhap khong the truy cap backend roles hoac xoa vai tro. Trace: shared context muc 2.1, 2.2, 4.1, 5.2, 6.1. |  | OK | Added in Step 3-FIX de dong trace cho TC unauthenticated. |
| 6 | `[SEC]` | COND-F01-auth-F01K-006 - Kiem tra Admin tenant A khong the xoa hoac nhin thay role thuoc tenant B. Trace: shared context muc 1.3, 2.2, 5.2. |  | OK | Added in Step 3-FIX de dong trace cho TC tenant isolation. |
| 7 | `[SEC]` | COND-F01-auth-F01K-007 - Kiem tra roleId bat thuong/tampered trong request xoa khong lam xoa nham role nao. Trace: shared context muc 5.2. |  | OK | Added in Step 3-FIX de dong trace cho TC input tampering. |
| 8 | `[EG]` | COND-F01-auth-F01K-008 - Kiem tra session het han giua luc mo hop thoai va xac nhan xoa thi request bi chan va role van ton tai. Trace: shared context muc 5.1, 5.2. |  | OK | Added in Step 3-FIX de dong trace cho TC session expired. |

## Out of scope from Step 1

- STT 1: Rule `Không thể đổi tên vai trò đang có người dùng được gán` thuộc F01-J chỉnh sửa vai trò, không thuộc F01-K xóa vai trò. F01-K chỉ gen conditions/testcases cho delete role, bao gồm không xóa role đang có user với message `Role has assign…

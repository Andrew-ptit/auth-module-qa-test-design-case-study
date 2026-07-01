# 2. Test Conditions - F01-auth / F01-G

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BLOCKED / NEED DECISION]
- STT 1: Chưa chốt behavior Super Admin khi edit user cross-tenant. Shared-context nói form tạo/sửa có Tenant cho Super Admin, nhưng F01-G slice không liệt kê Tenant và đổi tenant user có ảnh hưởng Organization/Roles. Cần BA/Pro…
- STT 2: Chưa chốt vị trí lỗi khi save user thất bại. Vì SRS có cả inline/form error và toast đỏ, Step sau chỉ gen pending cho UI exact; có thể gen API/error-handling chung nhưng không assert vị trí/copy cụ thể.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[FUNC]` | COND-F01-auth-F01G-001 - Kiem tra man hinh `/backend/users/[id]/edit` nap san du lieu hien tai cho cac field Email, Organization, Vai tro va de trong field Mat khau moi. Trace: AC-US-F-F01-auth-07-01-01, BR-F-F01-auth-07-02. |  | OK |  |
| 2 | `[PERM]` | COND-F01-auth-F01G-002 - Kiem tra chi Admin/Super Admin co quyen quan ly nguoi dung moi truy cap duoc man hinh chinh sua nguoi dung; Employee/Guest bi chan. Trace: AC-US-F-F01-auth-07-01-01, BR-F-F01-auth-07-02. |  | OK |  |
| 3 | `[PERM]` | COND-F01-auth-F01G-003 - Kiem tra hanh vi field Tenant khi Super Admin chinh sua user cross-tenant theo quyet dinh BA/Product. Trace: AC-US-F-F01-auth-07-01-01, BR-F-F01-auth-07-02. | 1 | Pending | Pending theo BA#1: Chưa chốt behavior Super Admin khi edit user cross-tenant. Shared-context nói form tạo/sửa có Tenant cho Super Admin, n… |
| 4 | `[FUNC]` | COND-F01-auth-F01G-004 - Kiem tra luu thanh cong cac thay doi hop le cua Email, Organization va Vai tro, hien toast `User updated` va van o lai trang edit. Trace: AC-US-F-F01-auth-07-01-02, BR-F-F01-auth-07-01; AC-US-F-F01-auth-07-01-03, BR-F-F01-auth-07-02. |  | OK |  |
| 5 | `[EP]` | COND-F01-auth-F01G-005 - Kiem tra phan vung field Mat khau moi: bo trong thi giu nguyen mat khau cu, co nhap thi thuc hien doi mat khau. Trace: AC-US-F-F01-auth-07-01-02, BR-F-F01-auth-07-01; AC-US-F-F01-auth-07-01-04, BR-F-F01-auth-07-02. |  | OK |  |
| 6 | `[FUNC]` | COND-F01-auth-F01G-006 - Kiem tra khi Mat khau moi duoc luu hop le thi mat khau cua user duoc thay doi. Trace: AC-US-F-F01-auth-07-01-04, BR-F-F01-auth-07-02. |  | OK |  |
| 7 | `[INT]` | COND-F01-auth-F01G-007 - Kiem tra doi Mat khau moi tu man hinh edit lam xoa toan bo phien dang nhap cu cua user va user phai dang nhap lai. Trace: AC-US-F-F01-auth-07-01-04, BR-F-F01-auth-07-03. |  | OK |  |
| 8 | `[NEG]` | COND-F01-auth-F01G-008 - Kiem tra khong cho luu Email trung voi user khac trong cung tenant khi chinh sua user. Trace: AC-US-F-F01-auth-07-01-05, BR-F-F01-auth-07-01. |  | OK |  |
| 9 | `[NEG]` | COND-F01-auth-F01G-009 - Kiem tra khong cho luu khi Email bat buoc bi bo trong hoac sai dinh dang email. Trace: AC-US-F-F01-auth-07-01-05, BR-F-F01-auth-07-01. |  | OK |  |
| 10 | `[BVA]` | COND-F01-auth-F01G-010 - Kiem tra ranh gioi do dai Email toi da 320 ky tu khi chinh sua user. Trace: AC-US-F-F01-auth-07-01-02, BR-F-F01-auth-07-01. |  | OK |  |
| 11 | `[BVA]` | COND-F01-auth-F01G-011 - Kiem tra ranh gioi do dai Mat khau moi toi thieu 6 ky tu khi field nay duoc nhap. Trace: AC-US-F-F01-auth-07-01-04, BR-F-F01-auth-07-02. |  | OK |  |
| 12 | `[NEG]` | COND-F01-auth-F01G-012 - Kiem tra khong cho luu khi Organization bat buoc bi bo trong. Trace: AC-US-F-F01-auth-07-01-05, BR-F-F01-auth-07-01. |  | OK |  |
| 13 | `[PERM]` | COND-F01-auth-F01G-013 - Kiem tra nguoi dung khong phai Super Admin khong the gan vai tro `superadmin` khi chinh sua user. Trace: AC-US-F-F01-auth-07-01-01, BR-F-F01-auth-07-02. |  | OK |  |
| 14 | `[INT]` | COND-F01-auth-F01G-014 - Kiem tra Organization duoc chon khi edit user phai thuoc tenant hop le theo tenant context cua thao tac. Trace: AC-US-F-F01-auth-07-01-04, BR-F-F01-auth-07-03. |  | OK |  |
| 15 | `[FUNC]` | COND-F01-auth-F01G-015 - Kiem tra khi luu that bai, nguoi dung van o lai trang edit de sua du lieu. Trace: AC-US-F-F01-auth-07-01-05, BR-F-F01-auth-07-01. |  | OK |  |
| 16 | `[FUNC]` | COND-F01-auth-F01G-016 - Kiem tra vi tri/cach hien thi loi khi save user that bai theo quyet dinh BA/Product. Trace: AC-US-F-F01-auth-07-01-05, BR-F-F01-auth-07-01. | 2 | Pending | Pending theo BA#2: Chưa chốt vị trí lỗi khi save user thất bại. Vì SRS có cả inline/form error và toast đỏ, Step sau chỉ gen pending cho U… |

# 2. Test Conditions - F01-auth / F01-J

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BLOCKED / NEED DECISION]
- STT 1: Chưa chốt UX sau khi save role thành công: redirect, toast, hay cả hai. Không gen testcase exact cho post-save navigation/toast cho đến khi có quyết định.
- STT 2: Chưa có danh sách/pattern ACL đặc biệt `(*)`. Đây là security-critical; không tự suy diễn `*`, `module.*` hay key cụ thể. Step sau chỉ gen pending cho hidden/super-admin-only ACL.
- STT 3: Chưa chốt data model/UI khi tick `Super Admin`: dùng wildcard `*`, field riêng, auto-check hay disable ACL lẻ. Không gen expected payload cho đến khi Tech/Product chốt.
- STT 4: Chưa chốt transaction behavior khi role đang có user vừa đổi tên vừa đổi ACL. Đây ảnh hưởng consistency; không tự quyết reject toàn bộ hay partial update.
- STT 5: Chưa chốt tenant scope của role khi Super Admin tạo/sửa: current tenant, field/selector ẩn, hay global role. Không gen testcase cross-tenant/duplicate role name cho đến khi có source.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[PERM]` | COND-F01-auth-F01J-001 - Kiem Admin co quyen quan ly vai tro truy cap duoc trang tao vai tro `/backend/roles/create` va trang sua vai tro `/backend/roles/[id]/edit`. Trace: AC-US-F-F01-auth-10-01-01; BR-F-F01-auth-10-01 |  | OK |  |
| 2 | `[FUNC]` | COND-F01-auth-F01J-002 - Kiem form tao/sua vai tro hien dung header create/edit, nut Save, nhom thong tin vai tro va nhom quyen ACL. Trace: AC-US-F-F01-auth-10-01-01; BR-F-F01-auth-10-01 |  | OK |  |
| 3 | `[BVA]` | COND-F01-auth-F01J-003 - Kiem ranh gioi do dai bat buoc cua ten vai tro tu 2 den 100 ky tu. Trace: AC-US-F-F01-auth-10-01-01; BR-F-F01-auth-10-01 |  | OK |  |
| 4 | `[NEG]` | COND-F01-auth-F01J-004 - Kiem loi khi submit form voi ten vai tro bi bo trong. Trace: AC-US-F-F01-auth-10-01-01; BR-F-F01-auth-10-01 |  | OK |  |
| 5 | `[FUNC]` | COND-F01-auth-F01J-005 - Kiem loi ten vai tro bi trung chi hien sau khi Submit, khong kiem tra real-time khi nhap. Trace: AC-US-F-F01-auth-10-01-03; BR-F-F01-auth-10-01 |  | OK |  |
| 6 | `[FUNC]` | COND-F01-auth-F01J-006 - Kiem loading state xuat hien sau khi nhan Save tren form tao/sua vai tro. Trace: AC-US-F-F01-auth-10-01-02; BR-F-F01-auth-10-05 |  | OK |  |
| 7 | `[FUNC]` | COND-F01-auth-F01J-007 - Kiem ket qua UI sau khi luu vai tro thanh cong theo UX duoc BA chot la redirect, toast, hay ca hai. Trace: AC-US-F-F01-auth-10-01-02; BR-F-F01-auth-10-05 | 1 | Pending | Pending theo BA#1: Chưa chốt UX sau khi save role thành công: redirect, toast, hay cả hai. Không gen testcase exact cho post-save navigati… |
| 8 | `[NEG]` | COND-F01-auth-F01J-008 - Kiem form hien thong bao loi khi he thong tra loi save role that bai. Trace: AC-US-F-F01-auth-10-01-02; BR-F-F01-auth-10-05 |  | OK |  |
| 9 | `[NEG]` | COND-F01-auth-F01J-009 - Kiem khong cho doi ten vai tro dang co user duoc gan khi request chi thay doi ten vai tro. Trace: AC-US-F-F01-auth-10-01-04; BR-F-F01-auth-10-02 |  | OK |  |
| 10 | `[FUNC]` | COND-F01-auth-F01J-010 - Kiem transaction behavior khi role dang co user duoc submit dong thoi ten moi va ACL moi sau khi BA chot reject toan bo hay partial update. Trace: AC-US-F-F01-auth-10-01-04; BR-F-F01-auth-10-02 | 4 | Pending | Pending theo BA#4: Chưa chốt transaction behavior khi role đang có user vừa đổi tên vừa đổi ACL. Đây ảnh hưởng consistency; không tự quyết… |
| 11 | `[FUNC]` | COND-F01-auth-F01J-011 - Kiem danh sach quyen ACL duoc hien thi theo nhom module tren form tao/sua vai tro. Trace: AC-US-F-F01-auth-10-01-05; BR-F-F01-auth-10-03 |  | OK |  |
| 12 | `[PERM]` | COND-F01-auth-F01J-012 - Kiem cac ACL dac biet chi Super Admin moi thay sau khi BA chot danh sach hoac pattern ACL dac biet. Trace: AC-US-F-F01-auth-10-01-05; BR-F-F01-auth-10-03; BR-F-F01-auth-10-04 | 2 | Pending | Pending theo BA#2: Chưa có danh sách/pattern ACL đặc biệt `(*)`. Đây là security-critical; không tự suy diễn `*`, `module.*` hay key cụ th… |
| 13 | `[SEC]` | COND-F01-auth-F01J-013 - Kiem Admin khong phai Super Admin co gang gan wildcard ACL thi he thong tu loai bo quyen wildcard, khong bao loi, va response co `sanitized=true`. Trace: AC-US-F-F01-auth-10-01-05; BR-F-F01-auth-10-03 |  | OK |  |
| 14 | `[PERM]` | COND-F01-auth-F01J-014 - Kiem checkbox `Super Admin` chi hien thi voi actor Super Admin. Trace: AC-US-F-F01-auth-10-01-05; BR-F-F01-auth-10-03; BR-F-F01-auth-10-04 |  | OK |  |
| 15 | `[PERM]` | COND-F01-auth-F01J-015 - Kiem hanh vi UI va payload khi tick `Super Admin` sau khi BA chot quan he voi cac checkbox ACL rieng le. Trace: AC-US-F-F01-auth-10-01-05; BR-F-F01-auth-10-03; BR-F-F01-auth-10-04 | 3 | Pending | Pending theo BA#3: Chưa chốt data model/UI khi tick `Super Admin`: dùng wildcard `*`, field riêng, auto-check hay disable ACL lẻ. Không ge… |
| 16 | `[PERM]` | COND-F01-auth-F01J-016 - Kiem Admin tenant chi tao/sua vai tro va gan ACL trong pham vi tenant cua minh. Trace: AC-US-F-F01-auth-10-02-01; BR-F-F01-auth-10-04 |  | OK |  |
| 17 | `[SEC]` | COND-F01-auth-F01J-017 - Kiem tenant scope cua role khi Super Admin tao/sua role sau khi BA chot current tenant, selector/field an, hay global role. Trace: AC-US-F-F01-auth-10-01-01; AC-US-F-F01-auth-10-01-02; AC-US-F-F01-auth-10-02-01; AC-US-F-F01-auth-10-02-02; BR-F-F01-auth-10-01; BR-F-F01-auth-10-04; BR-F-F01-auth-10-05 | 5 | Pending | Pending theo BA#5: Chưa chốt tenant scope của role khi Super Admin tạo/sửa: current tenant, field/selector ẩn, hay global role. Không gen… |
| 18 | `[INT]` | COND-F01-auth-F01J-018 - Kiem cache RBAC bi xoa sau khi luu thay doi ACL cua role de cac phien dang nhap hien tai cap nhat quyen moi trong toi da 5 phut. Trace: AC-US-F-F01-auth-10-01-02; BR-F-F01-auth-10-05 |  | OK |  |
| 19 | `[FUNC]` | COND-F01-auth-F01J-019 - Kiem pham vi check trung ten role khi Super Admin tao/sua role sau khi BA chot ap dung trong cung tenant hay toan he thong. Trace: AC-US-F-F01-auth-10-01-03; BR-F-F01-auth-10-01 | 5 | Pending | Pending theo BA#5: Chưa chốt tenant scope của role khi Super Admin tạo/sửa: current tenant, field/selector ẩn, hay global role. Không gen… |

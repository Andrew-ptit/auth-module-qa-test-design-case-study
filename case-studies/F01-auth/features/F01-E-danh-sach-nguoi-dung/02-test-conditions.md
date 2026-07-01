# 2. Test Conditions - F01-auth / F01-E

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BLOCKED / NEED DECISION]
- STT 1: Chưa có source chốt search keyword match theo trường nào. Không nên tự quyết Email-only hay gồm Organization/Tenant/Roles vì sẽ làm expected result sai. Step sau chỉ gen condition pending cho search-field coverage.

### [BASELINE / CONFIGURABLE]
- STT 2: Baseline test: chỉ các cột dữ liệu có tiêu đề như Email, Organization, Tenant nếu hiển thị, Roles được sort asc/desc; cột Thao tác không sort. Nếu UI/code chỉ expose subset cột sort thì testcase phải bám theo capability…

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[FUNC]` | COND-F01-auth-F01E-001 - Kiem tra o tim kiem cap nhat bang user gan real-time va chi hien user khop theo pham vi truong search da duoc BA/Product chot. [trace: AC-US-F-F01-auth-05-01-01; BR-F-F01-auth-05-01] | 1 | Pending | Pending theo BA#1: Chưa có source chốt search keyword match theo trường nào. Không nên tự quyết Email-only hay gồm Organization/Tenant/Rol… |
| 2 | `[FUNC]` | COND-F01-auth-F01E-002 - Kiem tra loc theo Organization chi hien user thuoc organization da chon. [trace: AC-US-F-F01-auth-05-01-01; BR-F-F01-auth-05-02] |  | OK |  |
| 3 | `[FUNC]` | COND-F01-auth-F01E-003 - Kiem tra loc theo Role chi hien user duoc gan role da chon. [trace: AC-US-F-F01-auth-05-01-01; BR-F-F01-auth-05-02] |  | OK |  |
| 4 | `[INT]` | COND-F01-auth-F01E-004 - Kiem tra danh sach user hien thi dung du lieu lien quan tu Organization, Tenant va Roles trong bang va dropdown loc. [trace: AC-US-F-F01-auth-05-01-01; BR-F-F01-auth-05-02] |  | OK |  |
| 5 | `[PERM]` | COND-F01-auth-F01E-005 - Kiem tra nut Create user chi hien thi cho nguoi dung co quyen tao user. [trace: AC-US-F-F01-auth-05-01-01; BR-F-F01-auth-05-03] |  | OK |  |
| 6 | `[PERM]` | COND-F01-auth-F01E-006 - Kiem tra cot Tenant chi hien thi voi Super Admin. [trace: AC-US-F-F01-auth-05-01-02; BR-F-F01-auth-05-03] |  | OK |  |
| 7 | `[SEC]` | COND-F01-auth-F01E-007 - Kiem tra nguoi dung khong phai Super Admin khong xem duoc user ngoai tenant cua minh trong danh sach va ket qua loc. [trace: AC-US-F-F01-auth-05-01-02; BR-F-F01-auth-05-03] |  | OK |  |
| 8 | `[FUNC]` | COND-F01-auth-F01E-008 - Kiem tra bang user hien thi cac cot Email, Organization, Roles va Thao tac; cot Tenant chi thuoc truong hop Super Admin. [trace: AC-US-F-F01-auth-05-01-02; BR-F-F01-auth-05-03] |  | OK |  |
| 9 | `[FUNC]` | COND-F01-auth-F01E-009 - Kiem tra sap xep asc/desc khi nhan tieu de cac cot du lieu va cot Thao tac khong phai cot sap xep. [trace: AC-US-F-F01-auth-05-01-03; BR-F-F01-auth-05-01] | 2 | OK | BA#2 baseline/configurable |
| 10 | `[FUNC]` | COND-F01-auth-F01E-010 - Kiem tra menu dau ba cham tren moi dong hien cac hanh dong Edit va Delete. [trace: AC-US-F-F01-auth-05-01-04; BR-F-F01-auth-05-03] |  | OK |  |
| 11 | `[PERM]` | COND-F01-auth-F01E-011 - Kiem tra cac hanh dong Edit va Delete theo dong chi hien, disable hoac bi chan khi nguoi dung co hoac thieu quyen tuong ung. [trace: AC-US-F-F01-auth-05-01-04; BR-F-F01-auth-05-03] | 3 | OK | BA#3 confirmed |
| 12 | `[FUNC]` | COND-F01-auth-F01E-012 - Kiem tra thao tac Create user dieu huong den trang /backend/users/create. [trace: AC-US-F-F01-auth-05-01-05; BR-F-F01-auth-05-01] |  | OK |  |
| 13 | `[FUNC]` | COND-F01-auth-F01E-013 - Kiem tra trang thai Loading hien spinner giua bang khi dang tai du lieu. [trace: AC-US-F-F01-auth-05-01-05; BR-F-F01-auth-05-01] |  | OK |  |
| 14 | `[FUNC]` | COND-F01-auth-F01E-014 - Kiem tra Empty state hien thong bao "No users found" khi khong co ket qua. [trace: AC-US-F-F01-auth-05-01-05; BR-F-F01-auth-05-01] |  | OK |  |
| 15 | `[FUNC]` | COND-F01-auth-F01E-015 - Kiem tra trang thai loi tai du lieu hien thong bao loi va nut Retry. [trace: AC-US-F-F01-auth-05-01-05; BR-F-F01-auth-05-01] |  | OK |  |
| 16 | `[FUNC]` | COND-F01-auth-F01E-016 - Kiem tra dieu khien phan trang cho phep chuyen trang danh sach user. [trace: AC-US-F-F01-auth-05-01-05; BR-F-F01-auth-05-01] |  | OK |  |
| 17 | `[BVA]` | COND-F01-auth-F01E-017 - Kiem tra gioi han phan trang toi da 100 user tren mot trang. [trace: AC-US-F-F01-auth-05-01-05; BR-F-F01-auth-05-01] |  | OK |  |

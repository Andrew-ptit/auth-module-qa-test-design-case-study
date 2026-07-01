# RTM - F01-auth / F01-H

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-H` |
| Feature ID | `F-F01-auth-08` |
| Feature Name | Xóa người dùng |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-H-xoa-nguoi-dung/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-H-xoa-nguoi-dung/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-H | F-F01-auth-08 | Xóa người dùng | §1.2, §3.1 F01-H, §3.2 F01-H | STEP4_DONE |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-08 | US-F-F01-auth-08-01 | AC-US-F-F01-auth-08-01-01 | BR-F-F01-auth-08-01 | 1 | COND-F01-auth-F01H-001, COND-F01-auth-F01H-002, COND-F01-auth-F01H-003 | COND-F01-auth-F01H-001: TC-F01-auth-F01H-PERM-001, TC-F01-auth-F01H-DT-002, TC-F01-auth-F01H-SEC-003; COND-F01-auth-F01H-002: TC-F01-auth-F01H-FUNC-004, TC-F01-auth-F01H-UI-006, TC-F01-auth-F01H-DT-016; COND-F01-auth-F01H-003: TC-F01-auth-F01H-FUNC-005, TC-F01-auth-F01H-SM-008, TC-F01-auth-F01H-DT-016 | DONE |
| F-F01-auth-08 | US-F-F01-auth-08-01 | AC-US-F-F01-auth-08-01-02 | BR-F-F01-auth-08-03 | 3 | COND-F01-auth-F01H-006 | TC-F01-auth-F01H-PERM-014 | DONE |
| F-F01-auth-08 | US-F-F01-auth-08-01 | AC-US-F-F01-auth-08-01-03 | BR-F-F01-auth-08-01 | 1 | COND-F01-auth-F01H-004, COND-F01-auth-F01H-005 | COND-F01-auth-F01H-004: TC-F01-auth-F01H-FUNC-007, TC-F01-auth-F01H-SM-008, TC-F01-auth-F01H-EG-009, TC-F01-auth-F01H-BVA-010, TC-F01-auth-F01H-PERF-011, TC-F01-auth-F01H-DT-016; COND-F01-auth-F01H-005: TC-F01-auth-F01H-INT-012, TC-F01-auth-F01H-EP-013 | DONE |
| F-F01-auth-08 | US-F-F01-auth-08-01 | AC-US-F-F01-auth-08-01-04 | BR-F-F01-auth-08-02 | 2, 3 | COND-F01-auth-F01H-007 | TC-F01-auth-F01H-PERM-015 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Khi Admin xac nhan xoa user, nghiep vu chot la hard delete vinh vien hay soft delete bang `deleted_at`? Neu soft delete, user co duoc khoi phuc/audit va co bi an khoi list/search/API ngay sau xoa khong? | 1 | F01-H; AC-US-F-F01-auth-08-01-01; AC-US-F-F01-auth-08-01-03; BR-F-F01-auth-08-01 | Open |
| 2 | "Admin cuoi cung trong tenant" duoc xac dinh theo role name `admin`, theo quyen/feature quan tri, hay theo tenant owner? Khi co Super Admin cross-tenant, Super Admin co tinh la Admin cua tenant do trong rule nay khong? | 1 | F01-H; AC-US-F-F01-auth-08-01-04; BR-F-F01-auth-08-02 | Open |
| 3 | Khi he thong chan xoa do self-delete hoac last-admin, API tra HTTP status va error code/message nao, UI hien toast/flash noi dung gi? Hai truong hop nay dung chung message hay message rieng? | 1 | F01-H; AC-US-F-F01-auth-08-01-02; AC-US-F-F01-auth-08-01-04; BR-F-F01-auth-08-02; BR-F-F01-auth-08-03 | Open |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain


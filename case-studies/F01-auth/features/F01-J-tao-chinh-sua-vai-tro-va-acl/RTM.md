# RTM - F01-auth / F01-J

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-J` |
| Feature ID | `F-F01-auth-10` |
| Feature Name | Tạo / Chỉnh sửa vai trò và ACL |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-J-tao-chinh-sua-vai-tro-va-acl/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-J-tao-chinh-sua-vai-tro-va-acl/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-J | F-F01-auth-10 | Tạo / Chỉnh sửa vai trò và ACL | §1.2, §3.1 F01-J, §3.2 F01-J | DONE_WITH_PENDING |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-10 | US-F-F01-auth-10-01 | AC-US-F-F01-auth-10-01-01 | BR-F-F01-auth-10-01 | 5 | COND-F01-auth-F01J-001, COND-F01-auth-F01J-002, COND-F01-auth-F01J-003, COND-F01-auth-F01J-004, COND-F01-auth-F01J-017 | TC-F01-auth-F01J-PERM-001, TC-F01-auth-F01J-PERM-002, TC-F01-auth-F01J-DT-001, TC-F01-auth-F01J-EG-003, TC-F01-auth-F01J-FUNC-001, TC-F01-auth-F01J-FUNC-002, TC-F01-auth-F01J-UI-001, TC-F01-auth-F01J-BVA-001, TC-F01-auth-F01J-BVA-002, TC-F01-auth-F01J-BVA-003, TC-F01-auth-F01J-BVA-004, TC-F01-auth-F01J-BVA-005, TC-F01-auth-F01J-BVA-006, TC-F01-auth-F01J-SEC-002, TC-F01-auth-F01J-EG-004, TC-F01-auth-F01J-NEG-001, TC-F01-auth-F01J-SEC-004 | DONE |
| F-F01-auth-10 | US-F-F01-auth-10-01 | AC-US-F-F01-auth-10-01-02 | BR-F-F01-auth-10-05 | 1, 5 | COND-F01-auth-F01J-006, COND-F01-auth-F01J-007, COND-F01-auth-F01J-008, COND-F01-auth-F01J-017, COND-F01-auth-F01J-018 | TC-F01-auth-F01J-FUNC-004, TC-F01-auth-F01J-SM-001, TC-F01-auth-F01J-EG-001, TC-F01-auth-F01J-FUNC-005, TC-F01-auth-F01J-UI-004, TC-F01-auth-F01J-NEG-002, TC-F01-auth-F01J-SM-002, TC-F01-auth-F01J-EG-002, TC-F01-auth-F01J-UI-003, TC-F01-auth-F01J-SEC-004, TC-F01-auth-F01J-INT-001, TC-F01-auth-F01J-INT-002, TC-F01-auth-F01J-PERF-001 | DONE |
| F-F01-auth-10 | US-F-F01-auth-10-01 | AC-US-F-F01-auth-10-01-03 | BR-F-F01-auth-10-01 | 5 | COND-F01-auth-F01J-005, COND-F01-auth-F01J-019 | TC-F01-auth-F01J-FUNC-003, TC-F01-auth-F01J-FUNC-008 | DONE |
| F-F01-auth-10 | US-F-F01-auth-10-01 | AC-US-F-F01-auth-10-01-04 | BR-F-F01-auth-10-02 | 4 | COND-F01-auth-F01J-009, COND-F01-auth-F01J-010 | TC-F01-auth-F01J-NEG-003, TC-F01-auth-F01J-DT-003, TC-F01-auth-F01J-FUNC-007 | DONE |
| F-F01-auth-10 | US-F-F01-auth-10-01 | AC-US-F-F01-auth-10-01-05 | BR-F-F01-auth-10-03 | 2, 3 | COND-F01-auth-F01J-011, COND-F01-auth-F01J-012, COND-F01-auth-F01J-013, COND-F01-auth-F01J-014, COND-F01-auth-F01J-015 | TC-F01-auth-F01J-FUNC-006, TC-F01-auth-F01J-UI-002, TC-F01-auth-F01J-EP-001, TC-F01-auth-F01J-EP-002, TC-F01-auth-F01J-PERM-003, TC-F01-auth-F01J-SEC-001, TC-F01-auth-F01J-DT-002, TC-F01-auth-F01J-PERM-004, TC-F01-auth-F01J-PERM-005, TC-F01-auth-F01J-PERM-006 | DONE |
| F-F01-auth-10 | US-F-F01-auth-10-02 | AC-US-F-F01-auth-10-02-01 | BR-F-F01-auth-10-04 | 2, 3, 5 | COND-F01-auth-F01J-012, COND-F01-auth-F01J-014, COND-F01-auth-F01J-015, COND-F01-auth-F01J-016, COND-F01-auth-F01J-017 | TC-F01-auth-F01J-PERM-003, TC-F01-auth-F01J-DT-002, TC-F01-auth-F01J-PERM-004, TC-F01-auth-F01J-PERM-005, TC-F01-auth-F01J-PERM-006, TC-F01-auth-F01J-PERM-007, TC-F01-auth-F01J-SEC-003, TC-F01-auth-F01J-EG-003, TC-F01-auth-F01J-SEC-004 | DONE |
| F-F01-auth-10 | US-F-F01-auth-10-02 | AC-US-F-F01-auth-10-02-02 | BR-F-F01-auth-10-04 | 2, 3, 5 | COND-F01-auth-F01J-012, COND-F01-auth-F01J-014, COND-F01-auth-F01J-015, COND-F01-auth-F01J-017 | TC-F01-auth-F01J-PERM-003, TC-F01-auth-F01J-DT-002, TC-F01-auth-F01J-PERM-004, TC-F01-auth-F01J-PERM-005, TC-F01-auth-F01J-PERM-006, TC-F01-auth-F01J-SEC-004 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Danh sach/pattern ACL nao la quyen dac biet `(*)` trong F01-J (vi du `*`, `module.*`, hay tung feature code cu the), va Admin khong phai Super Admin phai bi an nhung key nao? | Step 1 | Ambiguity 2; AC-US-F-F01-auth-10-01-05; AC-US-F-F01-auth-10-02-01; AC-US-F-F01-auth-10-02-02; BR-F-F01-auth-10-03; BR-F-F01-auth-10-04 | OPEN |
| 2 | Khi tick `Super Admin`, cac checkbox ACL rieng le phai bi disable/bo qua/auto checked hay van duoc luu? Payload ket qua mong doi phai luu co `*` hay co truong rieng danh dau super admin? | Step 1 | Ambiguity 3; AC-US-F-F01-auth-10-01-05; AC-US-F-F01-auth-10-02-01; AC-US-F-F01-auth-10-02-02; BR-F-F01-auth-10-03; BR-F-F01-auth-10-04 | OPEN |
| 3 | Voi role dang co user, neu Admin submit dong thoi ten moi va ACL moi, he thong phai reject toan bo request hay giu ten cu nhung van cap nhat ACL? | Step 1 | Ambiguity 4; AC-US-F-F01-auth-10-01-04; BR-F-F01-auth-10-02 | OPEN |
| 4 | Khi Super Admin tao/sua role tai F01-J, tenant cua role lay tu tenant dang chon, tu field an/selector, hay role co pham vi global? Check trung ten role ap dung trong cung tenant hay toan he thong? | Step 1 | Ambiguity 5; AC-US-F-F01-auth-10-01-01; AC-US-F-F01-auth-10-01-02; AC-US-F-F01-auth-10-01-03; AC-US-F-F01-auth-10-02-01; AC-US-F-F01-auth-10-02-02; BR-F-F01-auth-10-01; BR-F-F01-auth-10-04; BR-F-F01-auth-10-05 | OPEN |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain; pending/open questions are intentional and documented


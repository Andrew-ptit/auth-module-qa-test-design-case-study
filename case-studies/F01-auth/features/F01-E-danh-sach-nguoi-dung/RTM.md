# RTM - F01-auth / F01-E

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-E` |
| Feature ID | `F-F01-auth-05` |
| Feature Name | Danh sách người dùng |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-E-danh-sach-nguoi-dung/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-E-danh-sach-nguoi-dung/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-E | F-F01-auth-05 | Danh sách người dùng | §1.2, §3.1 F01-E, §3.2 F01-E | DONE_WITH_PENDING |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-05 | US-F-F01-auth-05-01 | AC-US-F-F01-auth-05-01-01 | BR-F-F01-auth-05-01 | 1 | COND-F01-auth-F01E-001 | TC-F01-auth-F01E-FUNC-007, TC-F01-auth-F01E-SEC-012, TC-F01-auth-F01E-SEC-013 | DONE |
| F-F01-auth-05 | US-F-F01-auth-05-01 | AC-US-F-F01-auth-05-01-01 | BR-F-F01-auth-05-02 |  | COND-F01-auth-F01E-002, COND-F01-auth-F01E-003, COND-F01-auth-F01E-004 | TC-F01-auth-F01E-FUNC-008, TC-F01-auth-F01E-FUNC-009, TC-F01-auth-F01E-INT-010, TC-F01-auth-F01E-SEC-014 | DONE |
| F-F01-auth-05 | US-F-F01-auth-05-01 | AC-US-F-F01-auth-05-01-01 | BR-F-F01-auth-05-03 |  | COND-F01-auth-F01E-005 | TC-F01-auth-F01E-PERM-001, TC-F01-auth-F01E-PERM-002 | DONE |
| F-F01-auth-05 | US-F-F01-auth-05-01 | AC-US-F-F01-auth-05-01-02 | BR-F-F01-auth-05-03 |  | COND-F01-auth-F01E-006, COND-F01-auth-F01E-007, COND-F01-auth-F01E-008 | TC-F01-auth-F01E-DT-003, TC-F01-auth-F01E-SEC-004, TC-F01-auth-F01E-SEC-006, TC-F01-auth-F01E-FUNC-011, TC-F01-auth-F01E-SEC-012, TC-F01-auth-F01E-SEC-013, TC-F01-auth-F01E-SEC-014, TC-F01-auth-F01E-UI-025, TC-F01-auth-F01E-EG-027 | DONE |
| F-F01-auth-05 | US-F-F01-auth-05-01 | AC-US-F-F01-auth-05-01-03 | BR-F-F01-auth-05-01 | 2 | COND-F01-auth-F01E-009 | TC-F01-auth-F01E-FUNC-015, TC-F01-auth-F01E-FUNC-016, TC-F01-auth-F01E-FUNC-034, TC-F01-auth-F01E-FUNC-035, TC-F01-auth-F01E-FUNC-036 | DONE |
| F-F01-auth-05 | US-F-F01-auth-05-01 | AC-US-F-F01-auth-05-01-04 | BR-F-F01-auth-05-03 | 3 | COND-F01-auth-F01E-010, COND-F01-auth-F01E-011 | TC-F01-auth-F01E-FUNC-017, TC-F01-auth-F01E-DT-005, TC-F01-auth-F01E-PERM-018 | DONE |
| F-F01-auth-05 | US-F-F01-auth-05-01 | AC-US-F-F01-auth-05-01-05 | BR-F-F01-auth-05-01 |  | COND-F01-auth-F01E-012, COND-F01-auth-F01E-013, COND-F01-auth-F01E-014, COND-F01-auth-F01E-015, COND-F01-auth-F01E-016, COND-F01-auth-F01E-017 | TC-F01-auth-F01E-FUNC-019, TC-F01-auth-F01E-EG-020, TC-F01-auth-F01E-SM-021, TC-F01-auth-F01E-SM-022, TC-F01-auth-F01E-UI-023, TC-F01-auth-F01E-UI-024, TC-F01-auth-F01E-EG-026, TC-F01-auth-F01E-EG-027, TC-F01-auth-F01E-FUNC-028, TC-F01-auth-F01E-EP-029, TC-F01-auth-F01E-BVA-030, TC-F01-auth-F01E-BVA-031, TC-F01-auth-F01E-BVA-032, TC-F01-auth-F01E-PERF-033 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain; pending items are intentional and documented

## 5. Loop Ledger

| Iteration | Severity | Check | Finding | TC-ID da sua/them | So TC them | Ket qua |
|---|---|---|---|---|---:|---|
| 2026-06-28 20:33:30 +07:00 | HIGH | COMPLETENESS C1/C2 | Bo TC sort chua cover Organization, Roles va Tenant trong ngu canh Super Admin cho COND-F01-auth-F01E-009 | TC-F01-auth-F01E-FUNC-034, TC-F01-auth-F01E-FUNC-035, TC-F01-auth-F01E-FUNC-036 | 3 | Da bo sung coverage asc/desc cho cac cot du lieu con thieu; RTM row COND-F01-auth-F01E-009 da cap nhat Test Case |


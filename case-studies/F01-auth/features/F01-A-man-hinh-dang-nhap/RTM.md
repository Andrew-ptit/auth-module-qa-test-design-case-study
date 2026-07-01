# RTM - F01-auth / F01-A

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-A` |
| Feature ID | `F-F01-auth-01` |
| Feature Name | Màn hình đăng nhập |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-A-man-hinh-dang-nhap/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-A-man-hinh-dang-nhap/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-A | F-F01-auth-01 | Màn hình đăng nhập | §1.2, §3.1 F01-A, §3.2 F01-A | STEP 4 DONE |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-01 | BR-F-F01-auth-01-01 |  | COND-F01-auth-F01A-001, COND-F01-auth-F01A-002, COND-F01-auth-F01A-003 | TC-F01-auth-F01A-UI-001, TC-F01-auth-F01A-UI-002, TC-F01-auth-F01A-EP-003, TC-F01-auth-F01A-EP-004, TC-F01-auth-F01A-NEG-005, TC-F01-auth-F01A-NEG-006, TC-F01-auth-F01A-EG-007 | DONE |
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-02 | BR-F-F01-auth-01-01 |  | COND-F01-auth-F01A-004, COND-F01-auth-F01A-005, COND-F01-auth-F01A-019 | TC-F01-auth-F01A-EP-003, TC-F01-auth-F01A-FUNC-008, TC-F01-auth-F01A-EG-009, TC-F01-auth-F01A-PERF-010, TC-F01-auth-F01A-FUNC-011, TC-F01-auth-F01A-DT-012, TC-F01-auth-F01A-EG-013, TC-F01-auth-F01A-EG-014, TC-F01-auth-F01A-INT-015, TC-F01-auth-F01A-SEC-016, TC-F01-auth-F01A-SM-020 | DONE |
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-02 | BR-F-F01-auth-01-02 | 1 | COND-F01-auth-F01A-006, COND-F01-auth-F01A-007 | TC-F01-auth-F01A-BVA-017, TC-F01-auth-F01A-BVA-018, TC-F01-auth-F01A-BVA-019, TC-F01-auth-F01A-SM-020, TC-F01-auth-F01A-FUNC-021, TC-F01-auth-F01A-FUNC-022 | DONE |
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-02 | BR-F-F01-auth-01-05 |  | COND-F01-auth-F01A-009, COND-F01-auth-F01A-018 | TC-F01-auth-F01A-EG-007, TC-F01-auth-F01A-SEC-024, TC-F01-auth-F01A-SEC-025, TC-F01-auth-F01A-SEC-026, TC-F01-auth-F01A-SEC-027, TC-F01-auth-F01A-EG-028, TC-F01-auth-F01A-DT-029 | DONE |
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-03 | BR-F-F01-auth-01-01 |  | COND-F01-auth-F01A-008, COND-F01-auth-F01A-009 | TC-F01-auth-F01A-EG-013, TC-F01-auth-F01A-NEG-023, TC-F01-auth-F01A-SEC-024, TC-F01-auth-F01A-SEC-025, TC-F01-auth-F01A-DT-029 | DONE |
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-04 | BR-F-F01-auth-01-01 | 2 | COND-F01-auth-F01A-010 | TC-F01-auth-F01A-PERM-030, TC-F01-auth-F01A-DT-031, TC-F01-auth-F01A-SEC-032 | DONE |
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-05 | BR-F-F01-auth-01-03 |  | COND-F01-auth-F01A-011, COND-F01-auth-F01A-012 | TC-F01-auth-F01A-BVA-033, TC-F01-auth-F01A-BVA-034, TC-F01-auth-F01A-BVA-035, TC-F01-auth-F01A-BVA-036, TC-F01-auth-F01A-BVA-037, TC-F01-auth-F01A-BVA-038 | DONE |
| F-F01-auth-01 | US-F-F01-auth-01-01 | AC-US-F-F01-auth-01-01-06 | BR-F-F01-auth-01-04 | 3, 4 | COND-F01-auth-F01A-013, COND-F01-auth-F01A-014, COND-F01-auth-F01A-015, COND-F01-auth-F01A-016, COND-F01-auth-F01A-017 | TC-F01-auth-F01A-FUNC-039, TC-F01-auth-F01A-FUNC-040, TC-F01-auth-F01A-NEG-041, TC-F01-auth-F01A-FUNC-042, TC-F01-auth-F01A-DT-043, TC-F01-auth-F01A-BVA-044, TC-F01-auth-F01A-BVA-045, TC-F01-auth-F01A-BVA-046, TC-F01-auth-F01A-SM-047 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain


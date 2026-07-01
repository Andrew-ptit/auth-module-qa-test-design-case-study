# RTM - F01-auth / F01-C

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-C` |
| Feature ID | `F-F01-auth-03` |
| Feature Name | Đặt mật khẩu mới từ link email |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-C-dat-mat-khau-moi-tu-link-email/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-C-dat-mat-khau-moi-tu-link-email/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-C | F-F01-auth-03 | Đặt mật khẩu mới từ link email | §1.2, §3.1 F01-C, §3.2 F01-C | STEP3_FIX_APPLIED |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-03 | US-F-F01-auth-03-01 | AC-US-F-F01-auth-03-01-01 | BR-F-F01-auth-03-01 | 1 | COND-F01-auth-F01C-001, COND-F01-auth-F01C-002, COND-F01-auth-F01C-003, COND-F01-auth-F01C-005 | TC-F01-auth-F01C-UI-001, TC-F01-auth-F01C-FUNC-002, TC-F01-auth-F01C-UI-003, TC-F01-auth-F01C-BVA-004, TC-F01-auth-F01C-BVA-005, TC-F01-auth-F01C-BVA-006, TC-F01-auth-F01C-EP-007, TC-F01-auth-F01C-DT-008, TC-F01-auth-F01C-NEG-010, TC-F01-auth-F01C-BVA-026, TC-F01-auth-F01C-BVA-027, TC-F01-auth-F01C-BVA-028 | DONE |
| F-F01-auth-03 | US-F-F01-auth-03-01 | AC-US-F-F01-auth-03-01-02 | BR-F-F01-auth-03-02 |  | COND-F01-auth-F01C-006, COND-F01-auth-F01C-007, COND-F01-auth-F01C-008, COND-F01-auth-F01C-009 | TC-F01-auth-F01C-FUNC-011, TC-F01-auth-F01C-EG-012, TC-F01-auth-F01C-FUNC-013, TC-F01-auth-F01C-PERF-014, TC-F01-auth-F01C-SEC-015, TC-F01-auth-F01C-INT-016, TC-F01-auth-F01C-SM-017, TC-F01-auth-F01C-DT-019, TC-F01-auth-F01C-EG-020 | DONE |
| F-F01-auth-03 | US-F-F01-auth-03-01 | AC-US-F-F01-auth-03-01-03 | BR-F-F01-auth-03-03 | 2 | COND-F01-auth-F01C-010, COND-F01-auth-F01C-011 | TC-F01-auth-F01C-INT-016, TC-F01-auth-F01C-SM-017, TC-F01-auth-F01C-SM-018, TC-F01-auth-F01C-DT-019, TC-F01-auth-F01C-EG-020, TC-F01-auth-F01C-NEG-021, TC-F01-auth-F01C-NEG-022, TC-F01-auth-F01C-SEC-023, TC-F01-auth-F01C-SEC-024, TC-F01-auth-F01C-UI-025 | DONE |
| F-F01-auth-03 | US-F-F01-auth-03-01 | AC-US-F-F01-auth-03-01-04 | BR-F-F01-auth-03-01 | 1 | COND-F01-auth-F01C-003, COND-F01-auth-F01C-004 | TC-F01-auth-F01C-EP-007, TC-F01-auth-F01C-DT-008, TC-F01-auth-F01C-FUNC-009, TC-F01-auth-F01C-BVA-026, TC-F01-auth-F01C-BVA-027, TC-F01-auth-F01C-BVA-028 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity xu ly | Check | TC-ID da sua/them | Ket qua | So TC them |
|---|---|---|---|---|---:|
| Step 3-FIX / 2026-06-28 18:01:16 +07:00 | HIGH | C3 | TC-F01-auth-F01C-BVA-026, TC-F01-auth-F01C-BVA-027, TC-F01-auth-F01C-BVA-028 | Da bo sung BVA 3 gia tri cho strict minLength=8 min-1/min/min+1, giu uppercase/digit/special hop le de co lap boundary do dai. | 3 |
| Step 3-FIX / 2026-06-28 18:01:16 +07:00 | HIGH | R3/R6 | TC-F01-auth-F01C-FUNC-011, TC-F01-auth-F01C-EG-012, TC-F01-auth-F01C-FUNC-013, TC-F01-auth-F01C-SEC-015, TC-F01-auth-F01C-INT-016, TC-F01-auth-F01C-SM-017, TC-F01-auth-F01C-SM-018, TC-F01-auth-F01C-DT-019, TC-F01-auth-F01C-EG-020, TC-F01-auth-F01C-NEG-021, TC-F01-auth-F01C-NEG-022, TC-F01-auth-F01C-SEC-023, TC-F01-auth-F01C-SEC-024 | Da doi password sang `Abc12345!`/`Xyz12345!` de tranh fail som do strict password policy khi TC can kiem token/reset logic. | 0 |


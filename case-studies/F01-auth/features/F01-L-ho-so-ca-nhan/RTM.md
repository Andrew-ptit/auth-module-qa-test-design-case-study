# RTM - F01-auth / F01-L

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-L` |
| Feature ID | `F-F01-auth-12` |
| Feature Name | Hồ sơ cá nhân |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-L-ho-so-ca-nhan/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-L-ho-so-ca-nhan/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-L | F-F01-auth-12 | Hồ sơ cá nhân | §1.2, §3.1 F01-L, §3.2 F01-L | STEP3_FIX_APPLIED |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-12 | US-F-F01-auth-12-01 | AC-US-F-F01-auth-12-01-01 | BR-F-F01-auth-12-01 |  | COND-F01-auth-F01L-001, COND-F01-auth-F01L-002 | TC-F01-auth-F01L-FUNC-001, TC-F01-auth-F01L-PERM-002, TC-F01-auth-F01L-UI-003, TC-F01-auth-F01L-PERF-004, TC-F01-auth-F01L-PERM-031 | DONE |
| F-F01-auth-12 | US-F-F01-auth-12-02 | AC-US-F-F01-auth-12-02-01 | BR-F-F01-auth-12-02 |  | COND-F01-auth-F01L-003 | TC-F01-auth-F01L-FUNC-005 | DONE |
| F-F01-auth-12 | US-F-F01-auth-12-02 | AC-US-F-F01-auth-12-02-02 | BR-F-F01-auth-12-02 | 3 | COND-F01-auth-F01L-004, COND-F01-auth-F01L-005, COND-F01-auth-F01L-006, COND-F01-auth-F01L-007 | TC-F01-auth-F01L-FUNC-006, TC-F01-auth-F01L-DT-007, TC-F01-auth-F01L-NEG-008, TC-F01-auth-F01L-SEC-009, TC-F01-auth-F01L-NEG-010, TC-F01-auth-F01L-EP-011, TC-F01-auth-F01L-EP-012, TC-F01-auth-F01L-SEC-013, TC-F01-auth-F01L-EG-014 | DONE |
| F-F01-auth-12 | US-F-F01-auth-12-02 | AC-US-F-F01-auth-12-02-03 | BR-F-F01-auth-12-02 | 3 | COND-F01-auth-F01L-005, COND-F01-auth-F01L-006, COND-F01-auth-F01L-007 | TC-F01-auth-F01L-DT-007, TC-F01-auth-F01L-NEG-008, TC-F01-auth-F01L-NEG-010, TC-F01-auth-F01L-EP-011, TC-F01-auth-F01L-EP-012, TC-F01-auth-F01L-SEC-013 | DONE |
| F-F01-auth-12 | US-F-F01-auth-12-03 | AC-US-F-F01-auth-12-03-01 | BR-F-F01-auth-12-03 |  | COND-F01-auth-F01L-008 | TC-F01-auth-F01L-FUNC-015, TC-F01-auth-F01L-PERM-032 | DONE |
| F-F01-auth-12 | US-F-F01-auth-12-03 | AC-US-F-F01-auth-12-03-02 | BR-F-F01-auth-12-04 | 1, 2 | COND-F01-auth-F01L-009, COND-F01-auth-F01L-011, COND-F01-auth-F01L-012, COND-F01-auth-F01L-013 | TC-F01-auth-F01L-FUNC-016, TC-F01-auth-F01L-BVA-018, TC-F01-auth-F01L-BVA-019, TC-F01-auth-F01L-BVA-020, TC-F01-auth-F01L-EP-021, TC-F01-auth-F01L-DT-022, TC-F01-auth-F01L-UI-023, TC-F01-auth-F01L-PERF-024, TC-F01-auth-F01L-SM-025, TC-F01-auth-F01L-SEC-026, TC-F01-auth-F01L-EG-028, TC-F01-auth-F01L-EG-029, TC-F01-auth-F01L-INT-030 | DONE |
| F-F01-auth-12 | US-F-F01-auth-12-03 | AC-US-F-F01-auth-12-03-03 | BR-F-F01-auth-12-03 | 1 | COND-F01-auth-F01L-010, COND-F01-auth-F01L-011, COND-F01-auth-F01L-012 | TC-F01-auth-F01L-NEG-017, TC-F01-auth-F01L-NEG-033, TC-F01-auth-F01L-NEG-034, TC-F01-auth-F01L-BVA-018, TC-F01-auth-F01L-BVA-019, TC-F01-auth-F01L-BVA-020, TC-F01-auth-F01L-EP-021, TC-F01-auth-F01L-DT-022, TC-F01-auth-F01L-UI-023, TC-F01-auth-F01L-SEC-027 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Moi truong nghiem thu F01-L ap dung chinh sach mat khau nao: toi thieu bao nhieu ky tu va co bat buoc chu hoa, chu thuong, so, ky tu dac biet hay khong? | Step 1 | F-F01-auth-12; AC-US-F-F01-auth-12-03-02; AC-US-F-F01-auth-12-03-03; BR-F-F01-auth-12-03 | Baseline V1 - BA#1 |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity xu ly | Check | TC-ID da sua/them | Ket qua | So TC them |
|---|---|---|---|---|---:|
| Step 3-FIX / 2026-06-28 21:01:37 +07:00 | HIGH | C6 / COMPLETENESS | TC-F01-auth-F01L-PERM-031, TC-F01-auth-F01L-PERM-032 | Bo sung coverage Guest/chua dang nhap khong duoc truy cap `/backend/profile` va `/backend/profile/change-password`; RTM cap nhat Test Case tren cac dong route profile/change-password va Trang thai DONE. | 2 |
| Step 3-FIX / 2026-06-28 21:01:37 +07:00 | HIGH | C2 / COMPLETENESS | TC-F01-auth-F01L-NEG-033, TC-F01-auth-F01L-NEG-034 | Bo sung validation required cho `Mat khau hien tai` rong va `Mat khau moi` rong; RTM cap nhat Test Case tren dong invalid change-password va Trang thai DONE. | 2 |


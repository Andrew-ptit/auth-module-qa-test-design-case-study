# RTM - F01-auth / F01-I

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-I` |
| Feature ID | `F-F01-auth-09` |
| Feature Name | Danh sách vai trò |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-I-danh-sach-vai-tro/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-I-danh-sach-vai-tro/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-I | F-F01-auth-09 | Danh sách vai trò | §1.2, §3.1 F01-I, §3.2 F01-I | STEP3_FIX_APPLIED |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-09 | US-F-F01-auth-09-01 | AC-US-F-F01-auth-09-01-01 | BR-F-F01-auth-09-01 | 1, 2 | COND-F01-auth-F01I-001, COND-F01-auth-F01I-002, COND-F01-auth-F01I-003, COND-F01-auth-F01I-004, COND-F01-auth-F01I-005 | TC-F01-auth-F01I-PERM-001, TC-F01-auth-F01I-PERM-002, TC-F01-auth-F01I-FUNC-004, TC-F01-auth-F01I-FUNC-005, TC-F01-auth-F01I-EP-006, TC-F01-auth-F01I-FUNC-007, TC-F01-auth-F01I-UI-014, TC-F01-auth-F01I-BVA-015, TC-F01-auth-F01I-PERF-016, TC-F01-auth-F01I-PERM-017, TC-F01-auth-F01I-NEG-018 | PARTIAL |
| F-F01-auth-09 | US-F-F01-auth-09-01 | AC-US-F-F01-auth-09-01-01 | BR-F-F01-auth-09-02 | 1 | COND-F01-auth-F01I-002, COND-F01-auth-F01I-006 | TC-F01-auth-F01I-PERM-002, TC-F01-auth-F01I-SEC-003 | DONE |
| F-F01-auth-09 | US-F-F01-auth-09-01 | AC-US-F-F01-auth-09-01-02 | BR-F-F01-auth-09-01 | 3 | COND-F01-auth-F01I-007, COND-F01-auth-F01I-008 | TC-F01-auth-F01I-DT-008, TC-F01-auth-F01I-PERM-009, TC-F01-auth-F01I-EG-011, TC-F01-auth-F01I-UI-014 | DONE |
| F-F01-auth-09 | US-F-F01-auth-09-01 | AC-US-F-F01-auth-09-01-03 | BR-F-F01-auth-09-01 |  | COND-F01-auth-F01I-009, COND-F01-auth-F01I-010, COND-F01-auth-F01I-011 | TC-F01-auth-F01I-INT-010, TC-F01-auth-F01I-EG-011, TC-F01-auth-F01I-UI-012, TC-F01-auth-F01I-EP-013 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Khi Super Admin mở `/backend/roles`, hệ thống phải hiển thị role của tenant đang chọn hay role của tất cả tenant? | Step 1 | F-F01-auth-09; AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-01; BR-F-F01-auth-09-02 | OPEN |
| 2 | Page size mặc định, page size tối đa và sort mặc định của danh sách vai trò tại `/backend/roles` là gì? | Step 2 | F-F01-auth-09; AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-01; COND-F01-auth-F01I-004; COND-F01-auth-F01I-005 | OPEN |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity xu ly | Check | TC-ID da sua/them | Ket qua | So TC them |
|---|---|---|---|---|---:|
| Step 3-FIX / 2026-06-28 20:48:10 +07:00 | HIGH | C6 / TRACEABILITY | TC-F01-auth-F01I-PERM-017, TC-F01-auth-F01I-NEG-018 | Bo sung coverage user Employee khong co quyen va Guest truy cap truc tiep `/backend/roles` bi chan, khong lo du lieu role; RTM dong BR-F-F01-auth-09-01 cap nhat Test Case. | 2 |
| Step 3-FIX / 2026-06-28 20:48:10 +07:00 | HIGH | R1 / R2 / R4 | TC-F01-auth-F01I-FUNC-005 | Chuyen TC phan trang sang Pending ro ly do BA chua chot page size/sort; khong ep xanh expected so dong/trang, tong trang, Next/Previous khi chua co oracle. | 0 |


# RTM - F01-auth / F01-G

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-G` |
| Feature ID | `F-F01-auth-07` |
| Feature Name | Chỉnh sửa người dùng |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-G-chinh-sua-nguoi-dung/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-G-chinh-sua-nguoi-dung/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-G | F-F01-auth-07 | Chỉnh sửa người dùng | §1.2, §3.1 F01-G, §3.2 F01-G | STEP 4 FIX_APPLIED |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-07 | US-F-F01-auth-07-01 | AC-US-F-F01-auth-07-01-01 | BR-F-F01-auth-07-02 | 1 | COND-F01-auth-F01G-001, COND-F01-auth-F01G-002, COND-F01-auth-F01G-003, COND-F01-auth-F01G-013 | TC-F01-auth-F01G-FUNC-001, TC-F01-auth-F01G-PERM-002, TC-F01-auth-F01G-PERM-003, TC-F01-auth-F01G-PERM-004, TC-F01-auth-F01G-SEC-037, TC-F01-auth-F01G-PERM-005, TC-F01-auth-F01G-PERM-006, TC-F01-auth-F01G-DT-007, TC-F01-auth-F01G-SEC-031, TC-F01-auth-F01G-UI-034 | DONE |
| F-F01-auth-07 | US-F-F01-auth-07-01 | AC-US-F-F01-auth-07-01-02 | BR-F-F01-auth-07-01 |  | COND-F01-auth-F01G-004, COND-F01-auth-F01G-005, COND-F01-auth-F01G-010 | TC-F01-auth-F01G-FUNC-008, TC-F01-auth-F01G-DT-009, TC-F01-auth-F01G-EP-010, TC-F01-auth-F01G-EP-011, TC-F01-auth-F01G-BVA-017, TC-F01-auth-F01G-BVA-018, TC-F01-auth-F01G-BVA-019, TC-F01-auth-F01G-EG-027, TC-F01-auth-F01G-PERF-032, TC-F01-auth-F01G-UI-033, TC-F01-auth-F01G-UI-035 | DONE |
| F-F01-auth-07 | US-F-F01-auth-07-01 | AC-US-F-F01-auth-07-01-03 | BR-F-F01-auth-07-02 |  | COND-F01-auth-F01G-004 | TC-F01-auth-F01G-FUNC-008, TC-F01-auth-F01G-DT-009, TC-F01-auth-F01G-EG-027, TC-F01-auth-F01G-PERF-032, TC-F01-auth-F01G-UI-033, TC-F01-auth-F01G-UI-035 | DONE |
| F-F01-auth-07 | US-F-F01-auth-07-01 | AC-US-F-F01-auth-07-01-04 | BR-F-F01-auth-07-02 |  | COND-F01-auth-F01G-005, COND-F01-auth-F01G-006, COND-F01-auth-F01G-011 | TC-F01-auth-F01G-EP-010, TC-F01-auth-F01G-EP-011, TC-F01-auth-F01G-BVA-020, TC-F01-auth-F01G-BVA-021, TC-F01-auth-F01G-BVA-022 | DONE |
| F-F01-auth-07 | US-F-F01-auth-07-01 | AC-US-F-F01-auth-07-01-04 | BR-F-F01-auth-07-03 |  | COND-F01-auth-F01G-007, COND-F01-auth-F01G-014 | TC-F01-auth-F01G-SM-012, TC-F01-auth-F01G-INT-013, TC-F01-auth-F01G-INT-024, TC-F01-auth-F01G-SM-036, TC-F01-auth-F01G-SEC-037 | DONE |
| F-F01-auth-07 | US-F-F01-auth-07-01 | AC-US-F-F01-auth-07-01-05 | BR-F-F01-auth-07-01 | 2 | COND-F01-auth-F01G-008, COND-F01-auth-F01G-009, COND-F01-auth-F01G-012, COND-F01-auth-F01G-015, COND-F01-auth-F01G-016 | TC-F01-auth-F01G-DT-009, TC-F01-auth-F01G-NEG-014, TC-F01-auth-F01G-NEG-015, TC-F01-auth-F01G-NEG-016, TC-F01-auth-F01G-NEG-023, TC-F01-auth-F01G-FUNC-025, TC-F01-auth-F01G-UI-026, TC-F01-auth-F01G-EG-027, TC-F01-auth-F01G-EG-028, TC-F01-auth-F01G-EG-029, TC-F01-auth-F01G-SEC-030 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Voi Super Admin o man hinh `/backend/users/[id]/edit`, field Tenant co hien thi va cho phep sua tenant cua user khong, hay chi giu tenant hien tai va khong hien field Tenant? | 1 | F-F01-auth-07; AC-US-F-F01-auth-07-01-01; BR-F-F01-auth-07-02 | Open |
| 2 | Khi save user that bai, he thong phai hien loi o dau: inline tren form, toast loi do, hay dong thoi ca inline form va toast? | 1 | F-F01-auth-07; AC-US-F-F01-auth-07-01-05; BR-F-F01-auth-07-01 | Open |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity | Check | TC-ID da sua/them | So TC them | Ket qua |
|---|---|---|---|---:|---|
| 2026-06-28 20:43:50 +07:00 | HIGH | C6 / TRACEABILITY | TC-F01-auth-F01G-SEC-037 | 1 | Bo sung TC Tenant Admin `TEN-ACME` bi chan khi mo direct URL va gui `PUT /api/auth/users` cap nhat user `TEN-BETA`; RTM da trace vao COND-F01-auth-F01G-002 va COND-F01-auth-F01G-014. |
| 2026-06-28 20:43:50 +07:00 | HIGH | R2 / S5 | TC-F01-auth-F01G-DT-007 | 0 | Chot oracle Super Admin duoc vao form edit, gan role `superadmin`, Save hien toast `User updated`, va user co role `superadmin`; khong de Pending vi shared context da xac dinh quyen nay. |
| 2026-06-28 20:43:50 +07:00 | HIGH | R1 / R6 | TC-F01-auth-F01G-BVA-017, TC-F01-auth-F01G-BVA-018, TC-F01-auth-F01G-BVA-019 | 0 | Ghi email exact 319/320/321 ky tu kem cong thuc dem local, `@`, domain, label va dau cham de tester nhap lai duoc. |


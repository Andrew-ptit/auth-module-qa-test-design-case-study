# RTM - F01-auth / F01-F

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-F` |
| Feature ID | `F-F01-auth-06` |
| Feature Name | Tạo người dùng mới |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-F-tao-nguoi-dung-moi/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-F-tao-nguoi-dung-moi/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-F | F-F01-auth-06 | Tạo người dùng mới | §1.2, §3.1 F01-F, §3.2 F01-F | STEP 4 DONE |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-01 | BR-F-F01-auth-06-03 | 5 | COND-F01-auth-F01F-001, COND-F01-auth-F01F-002 | TC-F01-auth-F01F-PERM-001, TC-F01-auth-F01F-PERM-002, TC-F01-auth-F01F-DT-003, TC-F01-auth-F01F-PERM-004, TC-F01-auth-F01F-SEC-006, TC-F01-auth-F01F-EG-036 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-02 | BR-F-F01-auth-06-03 | 4 | COND-F01-auth-F01F-003, COND-F01-auth-F01F-005 | TC-F01-auth-F01F-INT-007, TC-F01-auth-F01F-INT-009, TC-F01-auth-F01F-DT-012, TC-F01-auth-F01F-SM-013 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-02 | BR-F-F01-auth-06-04 | 4 | COND-F01-auth-F01F-004, COND-F01-auth-F01F-005, COND-F01-auth-F01F-017 | TC-F01-auth-F01F-INT-008, TC-F01-auth-F01F-INT-009, TC-F01-auth-F01F-INT-010, TC-F01-auth-F01F-DT-012, TC-F01-auth-F01F-SM-013 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-03 | BR-F-F01-auth-06-01 | 3, 6 | COND-F01-auth-F01F-006, COND-F01-auth-F01F-007, COND-F01-auth-F01F-011, COND-F01-auth-F01F-012, COND-F01-auth-F01F-013, COND-F01-auth-F01F-020 | TC-F01-auth-F01F-FUNC-014, TC-F01-auth-F01F-EP-015, TC-F01-auth-F01F-FUNC-016, TC-F01-auth-F01F-UI-017, TC-F01-auth-F01F-SM-018, TC-F01-auth-F01F-PERF-019, TC-F01-auth-F01F-EP-024, TC-F01-auth-F01F-EP-025, TC-F01-auth-F01F-BVA-026, TC-F01-auth-F01F-BVA-040, TC-F01-auth-F01F-BVA-027, TC-F01-auth-F01F-NEG-028, TC-F01-auth-F01F-SEC-033, TC-F01-auth-F01F-SEC-034, TC-F01-auth-F01F-EG-035, TC-F01-auth-F01F-EG-037, TC-F01-auth-F01F-UI-038 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-03 | BR-F-F01-auth-06-02 | 1 | COND-F01-auth-F01F-008, COND-F01-auth-F01F-009, COND-F01-auth-F01F-010 | TC-F01-auth-F01F-BVA-020, TC-F01-auth-F01F-BVA-021, TC-F01-auth-F01F-BVA-022, TC-F01-auth-F01F-NEG-023, TC-F01-auth-F01F-SEC-032, TC-F01-auth-F01F-UI-039 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-04 | BR-F-F01-auth-06-01 | 2 | COND-F01-auth-F01F-014, COND-F01-auth-F01F-015, COND-F01-auth-F01F-016 | TC-F01-auth-F01F-INT-011, TC-F01-auth-F01F-NEG-029, TC-F01-auth-F01F-NEG-030, TC-F01-auth-F01F-UI-039 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-05 | BR-F-F01-auth-06-02 | 1 | COND-F01-auth-F01F-008, COND-F01-auth-F01F-010, COND-F01-auth-F01F-013 | TC-F01-auth-F01F-BVA-020, TC-F01-auth-F01F-BVA-021, TC-F01-auth-F01F-BVA-022, TC-F01-auth-F01F-NEG-023, TC-F01-auth-F01F-NEG-028, TC-F01-auth-F01F-UI-039 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-05 | BR-F-F01-auth-06-04 | 7 | COND-F01-auth-F01F-013, COND-F01-auth-F01F-017, COND-F01-auth-F01F-018 | TC-F01-auth-F01F-INT-010, TC-F01-auth-F01F-DT-012, TC-F01-auth-F01F-SM-013, TC-F01-auth-F01F-NEG-028, TC-F01-auth-F01F-NEG-031, TC-F01-auth-F01F-UI-039 | DONE |
| F-F01-auth-06 | US-F-F01-auth-06-01 | AC-US-F-F01-auth-06-01-06 | BR-F-F01-auth-06-05 | 5 | COND-F01-auth-F01F-002, COND-F01-auth-F01F-019 | TC-F01-auth-F01F-DT-003, TC-F01-auth-F01F-PERM-004, TC-F01-auth-F01F-PERM-005 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Moi truong nghiem thu F01-F ap dung chinh sach mat khau nao: chi min 6 ky tu, hay bat buoc them chu hoa/so/ky tu dac biet? | Step 1 | AC-US-F-F01-auth-06-01-03, AC-US-F-F01-auth-06-01-05, BR-F-F01-auth-06-02 | Baseline |
| 2 | Khi tao user, email co duoc trim va so sanh khong phan biet hoa/thuong de chan trung trong cung tenant khong? | Step 1 | AC-US-F-F01-auth-06-01-04, BR-F-F01-auth-06-01 | Baseline |
| 3 | Voi F01-F trong V1, khi Admin tao user thanh cong thi he thong co gui invitation email va cho phep password optional khong, hay password van bat buoc va khong gui invitation? | Step 1 | AC-US-F-F01-auth-06-01-03, BR-F-F01-auth-06-01 | Out-scope V1 |
| 4 | Khi Super Admin doi Tenant tren form tao user, danh sach Roles va cac role da chon co phai reset/reload theo tenant moi khong? | Step 1 | AC-US-F-F01-auth-06-01-02, BR-F-F01-auth-06-03, BR-F-F01-auth-06-04 | Baseline |
| 5 | Tenant Admin duoc phep gan bat ky role nao trong tenant ngoai `superadmin`, hay phai bi gioi han theo tap quyen/role cua chinh Admin do? | Step 1 | AC-US-F-F01-auth-06-01-01, AC-US-F-F01-auth-06-01-06, BR-F-F01-auth-06-03, BR-F-F01-auth-06-05 | Pending BA/Product |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity | Check | TC-ID da sua/them | So TC them | Ket qua |
|---|---|---|---|---:|---|
| 2026-06-28 20:37:28 +07:00 | HIGH | C3 | TC-F01-auth-F01F-BVA-040 | 1 | Bo sung BVA max-1 email 319 ky tu cho COND-F01-auth-F01F-012; RTM da trace va Step 4 chuyen FIX_APPLIED. |


# RTM - F01-auth / F01-M

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-M` |
| Feature ID | `F-F01-auth-13` |
| Feature Name | Tùy chỉnh Sidebar |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-M-tuy-chinh-sidebar/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-M-tuy-chinh-sidebar/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-M | F-F01-auth-13 | Tùy chỉnh Sidebar | §1.2, §3.1 F01-M, §3.2 F01-M | DONE |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-13 | US-F-F01-auth-13-01 | AC-US-F-F01-auth-13-01-01 | BR-F-F01-auth-13-01 | 2, 4 | COND-F01-auth-F01M-001, COND-F01-auth-F01M-002, COND-F01-auth-F01M-003, COND-F01-auth-F01M-008, COND-F01-auth-F01M-009 | TC-F01-auth-F01M-PERM-001, TC-F01-auth-F01M-DT-002, TC-F01-auth-F01M-FUNC-003, TC-F01-auth-F01M-SM-004, TC-F01-auth-F01M-BVA-005, TC-F01-auth-F01M-BVA-006, TC-F01-auth-F01M-BVA-007, TC-F01-auth-F01M-FUNC-021, TC-F01-auth-F01M-EG-022, TC-F01-auth-F01M-EG-023, TC-F01-auth-F01M-PERF-024, TC-F01-auth-F01M-FUNC-026 | DONE |
| F-F01-auth-13 | US-F-F01-auth-13-01 | AC-US-F-F01-auth-13-01-02 | BR-F-F01-auth-13-01 | 2, 5 | COND-F01-auth-F01M-001, COND-F01-auth-F01M-004, COND-F01-auth-F01M-005, COND-F01-auth-F01M-008, COND-F01-auth-F01M-010 | TC-F01-auth-F01M-PERM-001, TC-F01-auth-F01M-DT-002, TC-F01-auth-F01M-FUNC-008, TC-F01-auth-F01M-FUNC-009, TC-F01-auth-F01M-BVA-010, TC-F01-auth-F01M-BVA-011, TC-F01-auth-F01M-BVA-012, TC-F01-auth-F01M-FUNC-021, TC-F01-auth-F01M-EG-022, TC-F01-auth-F01M-EG-023, TC-F01-auth-F01M-PERF-024, TC-F01-auth-F01M-FUNC-027 | DONE |
| F-F01-auth-13 | US-F-F01-auth-13-01 | AC-US-F-F01-auth-13-01-03 | BR-F-F01-auth-13-01 | 2, 3 | COND-F01-auth-F01M-001, COND-F01-auth-F01M-006, COND-F01-auth-F01M-007, COND-F01-auth-F01M-008, COND-F01-auth-F01M-011, COND-F01-auth-F01M-012 | TC-F01-auth-F01M-PERM-001, TC-F01-auth-F01M-DT-002, TC-F01-auth-F01M-FUNC-013, TC-F01-auth-F01M-FUNC-038, TC-F01-auth-F01M-EP-014, TC-F01-auth-F01M-BVA-015, TC-F01-auth-F01M-BVA-016, TC-F01-auth-F01M-BVA-017, TC-F01-auth-F01M-BVA-018, TC-F01-auth-F01M-BVA-019, TC-F01-auth-F01M-SEC-020, TC-F01-auth-F01M-FUNC-021, TC-F01-auth-F01M-EG-022, TC-F01-auth-F01M-EG-023, TC-F01-auth-F01M-PERF-024, TC-F01-auth-F01M-UI-025, TC-F01-auth-F01M-FUNC-028, TC-F01-auth-F01M-SM-029, TC-F01-auth-F01M-FUNC-030 | DONE |
| F-F01-auth-13 | US-F-F01-auth-13-02 | AC-US-F-F01-auth-13-02-01 | BR-F-F01-auth-13-02 |  | COND-F01-auth-F01M-013 | TC-F01-auth-F01M-PERM-031, TC-F01-auth-F01M-DT-032 | DONE |
| F-F01-auth-13 | US-F-F01-auth-13-02 | AC-US-F-F01-auth-13-02-02 | BR-F-F01-auth-13-02 | 1 | COND-F01-auth-F01M-014, COND-F01-auth-F01M-015 | TC-F01-auth-F01M-INT-033, TC-F01-auth-F01M-EG-034, TC-F01-auth-F01M-FUNC-035 | DONE |
| F-F01-auth-13 | US-F-F01-auth-13-02 | AC-US-F-F01-auth-13-02-03 | BR-F-F01-auth-13-03 |  | COND-F01-auth-F01M-016 | TC-F01-auth-F01M-SEC-036, TC-F01-auth-F01M-UI-037 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Khi Admin ap dung cau hinh cho vai tro, he thong co ghi de cau hinh sidebar ca nhan hien co cua tat ca user trong vai tro khong, hay chi tao/cap nhat cau hinh mac dinh cua vai tro? | 1 | F-F01-auth-13 / US-F-F01-auth-13-02 / AC-US-F-F01-auth-13-02-02 / BR-F-F01-auth-13-02 / Diem mo ho 1 | OPEN |
| 2 | Truoc khi bam Luu, cac thay doi keo tha, an/hien va doi nhan chi cap nhat preview hay phai cap nhat ngay sidebar thuc? Neu user roi man hinh khi chua Luu thi co rollback khong? | 1 | F-F01-auth-13 / US-F-F01-auth-13-01 / AC-US-F-F01-auth-13-01-01, AC-US-F-F01-auth-13-01-02, AC-US-F-F01-auth-13-01-03 / BR-F-F01-auth-13-01 / Diem mo ho 2 | OPEN |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity xu ly | Check | TC-ID da sua/them | Ket qua | So TC them |
|---|---|---|---|---|---:|
| Step 3-FIX / 2026-06-28 21:07:01 +07:00 | HIGH | C1/C2 | TC-F01-auth-F01M-FUNC-038 | Bo sung TC rieng doi nhan nhom menu `Customers` -> `CRM`, luu, reload va xac nhan cau hinh rieng cho user hien tai; RTM dong AC-US-F-F01-auth-13-01-03 cap nhat Test Case va Trang thai DONE. | 1 |


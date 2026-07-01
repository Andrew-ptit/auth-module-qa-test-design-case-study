# RTM - F01-auth / F01-K

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-K` |
| Feature ID | `F-F01-auth-11` |
| Feature Name | Xóa vai trò |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-K-xoa-vai-tro/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-K-xoa-vai-tro/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-K | F-F01-auth-11 | Xóa vai trò | §3.1 F01-K, §3.2 F01-K | STEP 4 DONE |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-11 | US-F-F01-auth-11-01 | AC-US-F-F01-auth-11-01-01 | BR-F-F01-auth-11-02 | 1 | COND-F01-auth-F01K-001; BR-F-F01-auth-11-02 OUT_SCOPE by BA#1 | TC-F01-auth-F01K-FUNC-001, TC-F01-auth-F01K-UI-002, TC-F01-auth-F01K-SM-004, TC-F01-auth-F01K-DT-011, TC-F01-auth-F01K-PERM-012 | DONE |
| F-F01-auth-11 | US-F-F01-auth-11-01 | AC-US-F-F01-auth-11-01-02 | BR-F-F01-auth-11-01 | 1 | COND-F01-auth-F01K-002, COND-F01-auth-F01K-003 | TC-F01-auth-F01K-FUNC-003, TC-F01-auth-F01K-SM-004, TC-F01-auth-F01K-EG-005, TC-F01-auth-F01K-PERF-006, TC-F01-auth-F01K-NEG-007, TC-F01-auth-F01K-SM-008, TC-F01-auth-F01K-INT-009, TC-F01-auth-F01K-UI-010, TC-F01-auth-F01K-DT-011 | DONE |
| F-F01-auth-11 | US-F-F01-auth-11-01 | AC-US-F-F01-auth-11-01-02 | Shared context §2.2, §4.1, §5.2, §6.1 |  | COND-F01-auth-F01K-004, COND-F01-auth-F01K-005 | TC-F01-auth-F01K-DT-011, TC-F01-auth-F01K-PERM-013, TC-F01-auth-F01K-SEC-014 | DONE |
| F-F01-auth-11 | US-F-F01-auth-11-01 | AC-US-F-F01-auth-11-01-02 | Shared context §1.3, §2.2, §5.2 |  | COND-F01-auth-F01K-006 | TC-F01-auth-F01K-DT-011, TC-F01-auth-F01K-SEC-015 | DONE |
| F-F01-auth-11 | US-F-F01-auth-11-01 | AC-US-F-F01-auth-11-01-02 | Shared context §5.1, §5.2 |  | COND-F01-auth-F01K-007, COND-F01-auth-F01K-008 | TC-F01-auth-F01K-SEC-016, TC-F01-auth-F01K-EG-017 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | Quy tac "Khong the doi ten vai tro dang co nguoi dung duoc gan" co phai thuoc F01-J thay vi F01-K khong, va F01-K chi can kiem thu xoa vai tro? | 1 | F-F01-auth-11 | Out-scope V1 - BA#1 confirmed |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature (FIX_APPLIED: HIGH findings in `04-review-tc.md`)
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity xu ly | Check | TC-ID da sua/them | Ket qua | So TC them |
|---|---|---|---|---|---:|
| Step 3-FIX / 2026-06-28 20:55:20 +07:00 | HIGH | TRACEABILITY / Feature -> US -> AC -> BR -> Condition -> TC | TC-F01-auth-F01K-DT-011, TC-F01-auth-F01K-PERM-013, TC-F01-auth-F01K-SEC-014, TC-F01-auth-F01K-SEC-015, TC-F01-auth-F01K-SEC-016, TC-F01-auth-F01K-EG-017 | Bo sung COND-F01-auth-F01K-004 den COND-F01-auth-F01K-008 cho permission, unauthenticated, cross-tenant, input tampering va session expired; cap nhat Trace trong TC bi loi va tach RTM rows de moi TC tro ve condition hop le. | 0 |
| Step 3-FIX / 2026-06-29 14:57:44 +07:00 | HIGH | R3/R4 | TC-F01-auth-F01K-DT-011 | Sua decision table dung fixture role rieng cho Case A-E va them buoc xac nhan fixture truoc moi case; RTM Test Case giu nguyen ID, Trang thai feature chuyen STEP 4 DONE. | 0 |


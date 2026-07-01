# RTM - F01-auth / F01-D

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-D` |
| Feature ID | `F-F01-auth-04` |
| Feature Name | Đăng xuất |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-D-dang-xuat/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-D-dang-xuat/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-D | F-F01-auth-04 | Đăng xuất | §1.2, §3.1 F01-D, §3.2 F01-D | DONE |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-04 | US-F-F01-auth-04-01 | AC-US-F-F01-auth-04-01-01 | BR-F-F01-auth-04-01 | 2, 3 | COND-F01-auth-F01D-001 | TC-F01-auth-F01D-FUNC-001, TC-F01-auth-F01D-UI-002, TC-F01-auth-F01D-PERM-003, TC-F01-auth-F01D-DT-006, TC-F01-auth-F01D-EG-009 | DONE |
| F-F01-auth-04 | US-F-F01-auth-04-01 | AC-US-F-F01-auth-04-01-02 | BR-F-F01-auth-04-01 | 1 | COND-F01-auth-F01D-002 | TC-F01-auth-F01D-FUNC-004, TC-F01-auth-F01D-EP-005, TC-F01-auth-F01D-DT-006, TC-F01-auth-F01D-PERF-013 | DONE |
| F-F01-auth-04 | US-F-F01-auth-04-01 | AC-US-F-F01-auth-04-01-01, AC-US-F-F01-auth-04-01-03 | BR-F-F01-auth-04-01 | 2 | COND-F01-auth-F01D-003 | TC-F01-auth-F01D-DT-006, TC-F01-auth-F01D-INT-007, TC-F01-auth-F01D-SM-008, TC-F01-auth-F01D-EG-009 | DONE |
| F-F01-auth-04 | US-F-F01-auth-04-01 | AC-US-F-F01-auth-04-01-02 | BR-F-F01-auth-04-01 |  | COND-F01-auth-F01D-004 | TC-F01-auth-F01D-SM-008, TC-F01-auth-F01D-EG-009, TC-F01-auth-F01D-SEC-010, TC-F01-auth-F01D-SEC-011, TC-F01-auth-F01D-EG-012 | DONE |
| F-F01-auth-04 | US-F-F01-auth-04-01 | AC-US-F-F01-auth-04-01-03 | BR-F-F01-auth-04-02 | 3 | COND-F01-auth-F01D-005 | TC-F01-auth-F01D-SEC-014, TC-F01-auth-F01D-SEC-015, TC-F01-auth-F01D-BVA-016, TC-F01-auth-F01D-BVA-017, TC-F01-auth-F01D-BVA-018 | DONE |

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

| Iteration | Severity | Check | TC-ID da sua | Noi dung sua | So TC them | Thoi gian |
|---|---|---|---|---|---:|---|
| Step 3-FIX / iteration 1 | HIGH | COMPLETENESS C3, R6 | TC-F01-auth-F01D-BVA-016 | Sua BVA boundary JWT 8 gio thanh `issued_at = T0`, `exp = T0 + 8h`, request tai `exp - 1s` / `T0 + 7h59m59s`; expected cu the cho JWT con han sau logout khong bi revoke server-side rieng. | 0 | 2026-06-28 18:06:02 +07:00 |

# RTM - F01-auth / F01-B

> Feature-scoped RTM. Step 1-4 must read this file, `feature.json`, `srs-slice.md`, and module `shared-context.md` before writing outputs.

| Field | Value |
|---|---|
| Module | `F01-auth` |
| Feature Code | `F01-B` |
| Feature ID | `F-F01-auth-02` |
| Feature Name | Yêu cầu đặt lại mật khẩu |
| Feature Manifest | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-B-yeu-cau-dat-lai-mat-khau/feature.json` |
| SRS Slice | `.ai/skill_testcase/output/Foundation/F01-auth/features/F01-B-yeu-cau-dat-lai-mat-khau/srs-slice.md` |
| Shared Context | `.ai/skill_testcase/output/Foundation/F01-auth/shared-context.md` |
| RTM Index | `.ai/skill_testcase/output/Foundation/F01-auth/RTM-index.md` |

## 1. Feature scope

| Feature Code | Feature ID | Name | Source | Status |
|---|---|---|---|---|
| F01-B | F-F01-auth-02 | Yêu cầu đặt lại mật khẩu | §1.2, §3.1 F01-B, §3.2 F01-B | STEP3_FIX_APPLIED |

## 2. Traceability matrix

| Feature | User Story | AC | Business Rule | Diem mo ho (STT) | Test Condition | Test Case | Trang thai |
|---|---|---|---|---|---|---|---|
| F-F01-auth-02 | US-F-F01-auth-02-01 | AC-US-F-F01-auth-02-01-01 | BR-F-F01-auth-02-01 | 1 | COND-F01-auth-F01B-001, COND-F01-auth-F01B-002, COND-F01-auth-F01B-011 | TC-F01-auth-F01B-PERM-001, TC-F01-auth-F01B-FUNC-002, TC-F01-auth-F01B-UI-003, TC-F01-auth-F01B-PERM-023, TC-F01-auth-F01B-PERM-024, TC-F01-auth-F01B-PERM-025, TC-F01-auth-F01B-DT-026 | DONE |
| F-F01-auth-02 | US-F-F01-auth-02-01 | AC-US-F-F01-auth-02-01-02 | BR-F-F01-auth-02-02 | 1 | COND-F01-auth-F01B-004, COND-F01-auth-F01B-005, COND-F01-auth-F01B-011 | TC-F01-auth-F01B-FUNC-008, TC-F01-auth-F01B-SM-009, TC-F01-auth-F01B-EG-010, TC-F01-auth-F01B-SEC-011, TC-F01-auth-F01B-SEC-012, TC-F01-auth-F01B-DT-013, TC-F01-auth-F01B-SEC-014, TC-F01-auth-F01B-SEC-017, TC-F01-auth-F01B-INT-019, TC-F01-auth-F01B-PERF-022, TC-F01-auth-F01B-PERM-023, TC-F01-auth-F01B-PERM-024, TC-F01-auth-F01B-PERM-025, TC-F01-auth-F01B-DT-026, TC-F01-auth-F01B-SM-027 | DONE |
| F-F01-auth-02 | US-F-F01-auth-02-01 | AC-US-F-F01-auth-02-01-02 | BR-F-F01-auth-02-03 | 1 | COND-F01-auth-F01B-008, COND-F01-auth-F01B-011 | TC-F01-auth-F01B-EG-010, TC-F01-auth-F01B-BVA-015, TC-F01-auth-F01B-BVA-016, TC-F01-auth-F01B-SEC-017, TC-F01-auth-F01B-BVA-028, TC-F01-auth-F01B-PERM-023, TC-F01-auth-F01B-PERM-024, TC-F01-auth-F01B-PERM-025, TC-F01-auth-F01B-DT-026 | DONE |
| F-F01-auth-02 | US-F-F01-auth-02-01 | AC-US-F-F01-auth-02-01-03 | BR-F-F01-auth-02-01 | 1 | COND-F01-auth-F01B-005, COND-F01-auth-F01B-006, COND-F01-auth-F01B-011 | TC-F01-auth-F01B-SM-009, TC-F01-auth-F01B-SEC-011, TC-F01-auth-F01B-SEC-012, TC-F01-auth-F01B-DT-013, TC-F01-auth-F01B-SEC-014, TC-F01-auth-F01B-SEC-017, TC-F01-auth-F01B-INT-019, TC-F01-auth-F01B-PERM-023, TC-F01-auth-F01B-PERM-024, TC-F01-auth-F01B-PERM-025, TC-F01-auth-F01B-DT-026, TC-F01-auth-F01B-SM-027 | DONE |
| F-F01-auth-02 | US-F-F01-auth-02-01 | AC-US-F-F01-auth-02-01-04 | BR-F-F01-auth-02-04 | 1, 2 | COND-F01-auth-F01B-003, COND-F01-auth-F01B-007, COND-F01-auth-F01B-008, COND-F01-auth-F01B-009, COND-F01-auth-F01B-010, COND-F01-auth-F01B-011 | TC-F01-auth-F01B-EP-004, TC-F01-auth-F01B-EP-005, TC-F01-auth-F01B-EP-006, TC-F01-auth-F01B-NEG-007, TC-F01-auth-F01B-DT-013, TC-F01-auth-F01B-BVA-015, TC-F01-auth-F01B-BVA-016, TC-F01-auth-F01B-SEC-017, TC-F01-auth-F01B-INT-018, TC-F01-auth-F01B-INT-019, TC-F01-auth-F01B-NEG-020, TC-F01-auth-F01B-EG-021, TC-F01-auth-F01B-PERM-023, TC-F01-auth-F01B-PERM-024, TC-F01-auth-F01B-PERM-025, TC-F01-auth-F01B-DT-026, TC-F01-auth-F01B-SM-027 | DONE |

## 3. Open Questions

| # | Cau hoi | Phat sinh o buoc | Lien quan ID | Trang thai |
|---|---|---|---|---|
| 1 | [CONFLICT] Trang `/reset` co cho phep user da dang nhap truy cap truc tiep khong, hay phai redirect? Neu redirect thi redirect den URL nao cho Employee/Admin/Super Admin? | Step 1 | F-F01-auth-02; AC-US-F-F01-auth-02-01-01, AC-US-F-F01-auth-02-01-02, AC-US-F-F01-auth-02-01-03, AC-US-F-F01-auth-02-01-04; BR-F-F01-auth-02-01, BR-F-F01-auth-02-02, BR-F-F01-auth-02-03, BR-F-F01-auth-02-04 | OPEN |
| 2 | Khi request `/reset` gap loi khong phai email sai dinh dang va khong phai rate limit, banner loi phai hien message exact nao va form email co duoc giu nguyen de submit lai khong? | Step 1 | F-F01-auth-02; AC-US-F-F01-auth-02-01-04; BR-F-F01-auth-02-04 | OPEN |

## 4. Feature completion checklist

- [x] Step 1 done for this feature
- [x] Step 2 done for this feature
- [x] Step 3 done for this feature
- [x] Step 4 done for this feature
- [x] No unintended TODO/PARTIAL rows remain

## 5. Loop Ledger

| Iteration | Severity xu ly | Check | TC-ID da sua/them | Ket qua | So TC them |
|---|---|---|---|---|---:|
| Step 3-FIX / 2026-06-28 17:53:11 +07:00 | HIGH | C3 / TRACEABILITY | TC-F01-auth-F01B-BVA-028 | Bo sung BVA thoi gian cho window rate limit 60 giay tai moc 59s/60s/61s; RTM dong BR-F-F01-auth-02-03 cap nhat Test Case va Trang thai DONE. | 1 |
| Step 3-FIX / 2026-06-28 17:53:11 +07:00 | HIGH | R2 / R3 / R4 | TC-F01-auth-F01B-INT-018 | Sua oracle TTL 60 phut thanh bat buoc bang DB read-only/test API hoac fake clock/time travel/fixture expired token; RTM trace COND-F01-auth-F01B-009/TC-018 dat ve dong BR-F-F01-auth-02-04 va Trang thai DONE. | 0 |

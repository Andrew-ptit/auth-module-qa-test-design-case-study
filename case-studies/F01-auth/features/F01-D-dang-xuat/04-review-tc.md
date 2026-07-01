# 4. Review TC - F01-auth / F01-D

HIGH: 0 | MEDIUM: 0 | LOW: 0

Bo test case dat chat luong - san sang test.

| Loai | Check | TC bi loi | Mo ta loi | Severity | Goi y sua |
|---|---|---|---|---|---|
| - | - | - | Khong phat hien loi trong cac nhom check COMPLETENESS, CORRECTNESS, CONSISTENCY, TRACEABILITY. | - | - |

## Checklist ket luan

- COMPLETENESS: Moi condition `COND-F01-auth-F01D-001` den `COND-F01-auth-F01D-005` co it nhat mot TC; AC/BR trong RTM deu duoc phu. Constraint JWT 8 gio co BVA 3 gia tri quanh moc `exp - 1s`, `exp`, `exp + 1s`; co Decision Table, State Machine, PERM va SEC.
- CORRECTNESS: Test data, pre-condition, steps va expected result du de tester thuc thi lai va pass/fail doc lap. TC Pending duy nhat `TC-F01-auth-F01D-PERF-013` co ly do ro vi thieu nguong nghiem thu logout rieng.
- CONSISTENCY: Khong phat hien TC trung, ngoai scope, sai pattern ID `TC-F01-auth-F01D-[TYPE]-NNN`, sai TYPE ro rang, hoac Pending thieu ly do.
- TRACEABILITY: RTM feature khong dut mach Feature -> US -> AC -> BR -> Condition -> TC; cac dong trace deu o trang thai DONE.

CHECKPOINT: QA/fix loop khong con loi HIGH truoc khi dem test.

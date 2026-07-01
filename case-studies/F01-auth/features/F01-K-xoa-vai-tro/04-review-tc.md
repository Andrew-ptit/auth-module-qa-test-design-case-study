# 4. Review TC - F01-auth / F01-K

Tom tat: HIGH: 0 | MEDIUM: 4 | LOW: 1

Checkpoint: HIGH = 0, bo test case co the di tiep sau khi xem xet cac loi MEDIUM/LOW. QA/fix loop van nen xu ly MEDIUM truoc khi dem test chinh thuc.

| Loai | Check | TC bi loi | Mo ta loi | Severity | Goi y sua |
|---|---|---|---|---|---|
| TRACEABILITY | Feature -> US -> AC -> BR -> Condition -> TC | RTM row BR-F-F01-auth-11-02; TC-F01-auth-F01K-FUNC-001, TC-F01-auth-F01K-UI-002, TC-F01-auth-F01K-SM-004, TC-F01-auth-F01K-DT-011, TC-F01-auth-F01K-PERM-012 | RTM dang gan BR-F-F01-auth-11-02 vao coverage cua cac TC mo/xac nhan delete, trong khi BR nay da duoc BA#1 xac nhan OUT_SCOPE cho F01-K vi thuoc rule doi ten role. Traceability bi nhiem rule ngoai scope, de gay hieu nham rang bo TC dang cover ca rule doi ten. | MEDIUM | Tach BR-F-F01-auth-11-02 thanh dong OUT_SCOPE rieng khong gan TC, hoac bo khoi active coverage cua F01-K. Giu cac TC hien tai trace ve COND-F01-auth-F01K-001 va AC hop le. |
| CONSISTENCY | S2 / S5 | TC-F01-auth-F01K-PERF-006 | TC performance dang Pending vi khong co nguong nghiem thu delete role trong SRS/shared context, nhung van nam trong bo TC va RTM row DONE. TC nay ngoai requirement do khong co SLA/threshold de ket luan pass/fail. | MEDIUM | Chuyen TC nay sang excluded/pending ngoai coverage cho den khi BA/PO chot nguong, hoac bo khoi RTM coverage active. Neu giu lai, can bo sung threshold exact va tieu chi pass/fail. |
| CORRECTNESS | R4 | TC-F01-auth-F01K-PERM-013, TC-F01-auth-F01K-SEC-014, TC-F01-auth-F01K-SEC-015, TC-F01-auth-F01K-SEC-016 | Cac TC co buoc goi request truc tiep/API va expected HTTP status, nhung khong ghi ro endpoint, method, payload, header/cookie/tenant context. Tester khong the thuc thi lap lai mot cach chinh xac neu chi dua vao mo ta hien tai. | MEDIUM | Ghi ro API/action can goi, method DELETE, roleId/path/payload, session/cookie/tenant context va cach xac minh response. Neu endpoint chua chot, danh dau Pending voi ly do ro thay vi expected HTTP status exact. |
| CORRECTNESS | R2 | TC-F01-auth-F01K-DT-011 Case D; TC-F01-auth-F01K-PERM-013 | Expected cho Employee chap nhan nhieu ket qua UI khac nhau: hien thong bao khong co quyen hoac khong hien action Delete. Day la acceptance alternative, nhung chua noi ro ket qua nao la baseline can nghiem thu cho UI hien tai. | MEDIUM | Tach thanh 2 TC rieng neu ca hai behavior deu hop le, hoac chot mot expected UI exact theo thiet ke hien tai. Direct request 403 co the giu la oracle bao mat rieng. |
| CORRECTNESS | R2 | TC-F01-auth-F01K-EG-005 | Expected ghi `toast Role deleted khong lap vo han`, chua exact so lan toast/request loi duoc phep khi double submit. Cum nay kho xac dinh pass/fail trong manual test. | LOW | Doi expected thanh tieu chi do duoc, vi du: chi co toi da 1 toast `Role deleted`, khong co toast loi cho user, va role bi xoa dung 1 lan. |

## Checklist da chay

- COMPLETENESS: Moi condition COND-F01-auth-F01K-001 den 008 deu co TC; AC/BR in-scope da co coverage; khong co constraint de yeu cau BVA; co DT, SM, PERM/SEC.
- CORRECTNESS: Phat hien loi ve endpoint/request truc tiep, expected alternative va expected double-submit chua exact.
- CONSISTENCY: ID dung format va khong trung; phat hien TC performance pending/out-of-scope so voi requirement hien co.
- TRACEABILITY: Trace in-scope khong dut mach, nhung RTM con gan BR out-scope vao active TC coverage.

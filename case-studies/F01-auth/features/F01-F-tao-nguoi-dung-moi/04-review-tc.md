# 4. Review TC - F01-auth / F01-F

Tom tat: HIGH: 0 | MEDIUM: 5 | LOW: 1

Ket luan: Khong con loi HIGH. Bo test case co the chuyen sang vong tiep theo sau khi chap nhan cac rui ro MEDIUM/LOW ben duoi; nen fix MEDIUM de tang tinh lap lai va kha nang pass/fail ro rang.

| Loai | Check | TC bi loi | Mo ta loi | Severity | Goi y sua |
|---|---|---|---|---|---|
| CORRECTNESS | R1, R3 | TC-F01-auth-F01F-INT-007 | TC muon kiem Tenant bat buoc cho Super Admin nhung test data de trong ca Tenant va Organization, nen khong co lap duoc loi Tenant. Ket qua bi block co the den tu Organization trong, lam coverage AC-US-F-F01-auth-06-01-02/COND-F01-auth-F01F-003 khong chac. | MEDIUM | Tach case Tenant trong voi expected loi Tenant ro rang, va de Organization-required duoc cover rieng boi TC-F01-auth-F01F-NEG-028 hoac case khac. |
| CORRECTNESS | R1, R2, R4 | TC-F01-auth-F01F-DT-012 | Decision Table gom Case A-D nhung test data thieu email/password rieng cho tung case, va expected Case C dung cum `role cu bi clear hoac request bi tu choi`, khong exact theo UI hay API path. | MEDIUM | Ghi bang DT ro input/output tung case, moi case co email rieng, va tach expected UI clear vs API reject neu can test ca hai kenh. |
| CORRECTNESS | R2 | TC-F01-auth-F01F-SM-013 | Expected state dung `Roles=empty/reloaded`, chua exact: selected roles phai empty, option list phai reload sang tenant moi, role cu khong con selected. | MEDIUM | Viet expected thanh cac assertion rieng: Organization empty, selected Roles empty, dropdown Roles chi gom role cua tenant moi. |
| CONSISTENCY | S2, S5 | TC-F01-auth-F01F-PERF-019 | TC performance dang Pending vi thieu nguong response time, trong SRS slice/shared context khong co NFR response time cho create user. TC nay vuot scope feature va khong executable de pass/fail. | MEDIUM | Bo TC khoi bo nghiem thu F01-F hoac giu o backlog rieng cho NFR khi BA/Product bo sung nguong chap nhan. |
| CORRECTNESS | R4 | TC-F01-auth-F01F-SEC-032 | Step `Kiem tra log request neu co` va expected `log khong ghi plaintext password` chua chi ro log source/cach truy xuat. Neu moi truong test khong co log access, TC khong lap lai duoc. | MEDIUM | Chi dinh log source cu the hoac tach phan log thanh precondition bat buoc; neu khong co log access thi chi verify DB hash bcrypt cost 10. |
| TRACEABILITY | T1 | RTM row AC-US-F-F01-auth-06-01-01 / BR-F-F01-auth-06-03 | RTM gop COND-F01-auth-F01F-001 va COND-F01-auth-F01F-002 tren cung mot dong voi danh sach TC lon, lam nhieu TC nhu TC-F01-auth-F01F-SEC-006 va TC-F01-auth-F01F-EG-036 co ve trace sang COND-F01-auth-F01F-002 du trong TC chi trace COND-F01-auth-F01F-001. Mach Condition -> TC bi mo ho. | LOW | Tach RTM row theo tung condition hoac chi list TC that su trace tung condition; khong can sua noi dung TC. |

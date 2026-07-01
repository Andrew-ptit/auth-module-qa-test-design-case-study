# 4. Review TC - F01-auth / F01-H

HIGH: 0 | MEDIUM: 5 | LOW: 1

Ket luan: Khong co loi HIGH ve coverage/traceability. Bo TC co the di tiep sau Step 4, nhung nen sua cac loi MEDIUM ve expected/pre-condition truoc khi dem test chinh thuc.

| Loai | Check | TC bi loi | Mo ta loi | Severity | Goi y sua |
|---|---|---|---|---|---|
| CORRECTNESS | R3 | TC-F01-auth-F01H-PERM-001 | Pre-condition chi khai bao target `employee.delete01@example.com`, nhung Test data/Steps dung them `employee.delete02@example.com` cho Actor 2. Tester co the thieu fixture khi thuc thi. | MEDIUM | Bo sung ro pre-condition cho ca 2 target rieng biet: `employee.delete01@example.com` va `employee.delete02@example.com`, cung tenant va trang thai active truoc test. |
| CORRECTNESS | R2 | TC-F01-auth-F01H-DT-002 | Expected cua cac dong deny dang gom chung thanh mot ket qua/message. Guest, Employee khong co quyen, Admin cross-tenant va direct API co the co UI/API result khac nhau; message `You do not have permission...` khong duoc gan exact cho tung to hop. | MEDIUM | Tach expected theo tung dong decision table: allow/deny, UI co/khong co menu, direct API HTTP status/error neu goi API, va xac nhan target khong bi xoa. |
| CORRECTNESS | R2 | TC-F01-auth-F01H-SEC-003 | Expected chi noi request bi chan boi auth/feature/tenant guard, chua neu exact HTTP status/error/message cho 3 request P0 security. | MEDIUM | Ghi ro expected cho tung request: guest unauthenticated, employee forbidden, admin cross-tenant denied/not found theo contract duoc chot; giu check target van ton tai. |
| CORRECTNESS | R2/R4 | TC-F01-auth-F01H-FUNC-004, TC-F01-auth-F01H-FUNC-005, TC-F01-auth-F01H-UI-006, TC-F01-auth-F01H-DT-016 | Nhieu step/expected dung label khong exact voi SRS (`Xac nhan`, `Huy`) va chuoi dialog trong TC-004/006 bi mojibake (`Ba...`) thay vi dung thong diep SRS. Dieu nay lam manual step va expected khong khop UI that. | MEDIUM | Dung dung chuoi hien thi theo SRS o dang Unicode hop le: `Ban co chac muon xoa nguoi dung nay?`, `Xac nhan`, `Huy`; neu UI that dung dau tieng Viet thi ghi dung co dau trong TC, hoac ghi rieng selector ASCII va expected text. |
| CORRECTNESS | R2 | TC-F01-auth-F01H-EG-009 | Double-submit expected moi kiem tra UI cuoi cung, chua xac dinh ket qua exact cua lan submit thu hai: nut bi disable, chi gui 1 request, hay request thu hai tra loi loi nao. Note dang la assumption nen chua thanh expected co the verify. | MEDIUM | Chot expected double-submit thanh mot trong cac hanh vi co the test: nut confirm bi disable/loading sau click dau, hoac backend tra status/error exact cho request lap; xac nhan khong co side effect lap. |
| CORRECTNESS | R6 | TC-F01-auth-F01H-BVA-010 | Gia tri BVA 99/100/101 co nhung expected cho case 101 con yeu: `khong vuot 100 row` chua xac dinh so row/pagination sau khi xoa, nen kho ket luan boundary page size dung hay sai. | LOW | Neu pagination fill tu trang sau, expected case 101 nen neu ro trang 1 con 100 row va target khong con; neu khong fill, ghi ro expected count theo implementation. |

## Checklist ket qua

- COMPLETENESS: Pass. Moi condition trong RTM deu co TC; AC/BR chinh duoc phu; PERM/DT/SM/BVA co mat. Hai guard Not Implemented duoc giu Pending/out-of-scope dung theo Step 2.
- CORRECTNESS: Co 5 MEDIUM va 1 LOW nhu bang tren.
- CONSISTENCY: Khong thay TC-ID sai/trung, TYPE sai, TC ngoai scope nghiem trong, hoac Pending thieu ly do.
- TRACEABILITY: Pass. Feature -> US -> AC -> BR -> Condition -> TC khong bi dut mach trong RTM feature.

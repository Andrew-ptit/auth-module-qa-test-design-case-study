# 4. Review TC - F01-auth / F01-M

Tom tat loi: HIGH: 0 | MEDIUM: 4 | LOW: 0

| Loai | Check | TC bi loi | Mo ta loi | Severity | Goi y sua |
|---|---|---|---|---|---|
| TRACEABILITY | T1 | TC-F01-auth-F01M-FUNC-030 | TC030 va COND-012 ghi Pending theo BA#3, RTM matrix co tham chieu diem mo ho `3`, nhung muc `Open Questions` trong RTM feature chi co #1 va #2. Trace ly do Pending BA#3 bi dut mach trong RTM feature. | MEDIUM | Cap nhat RTM feature them Open Question #3 ve hanh vi nhan rong, hoac doi lai tham chieu Pending neu BA#3 nam o nguon trace khac duoc phep. |
| CORRECTNESS | R2 | TC-F01-auth-F01M-DT-002 | Expected cua Guest ghi "bi yeu cau dang nhap hoac bi chan truy cap", dung tu "hoac" nen khong exact. Tester khong biet ket qua nghiem thu dung la redirect/login prompt hay access denied. | MEDIUM | Chot expected cu the cho Guest truy cap truc tiep Sidebar settings, vi du redirect den login, HTTP 401, hoac man hinh access denied; neu ca hai duoc chap nhan theo kenh khac nhau thi tach thanh cac dong/to hop rieng. |
| CORRECTNESS | R2/R6 | TC-F01-auth-F01M-BVA-007, TC-F01-auth-F01M-BVA-012, TC-F01-auth-F01M-BVA-019 | Cac TC boundary vuot gioi han chi ghi he thong "tu choi luu" va khong hien success toast, nhung chua neu exact observable error/status/message. Pass/fail validation am tinh co the bi dien giai khac nhau. | MEDIUM | Ghi ro HTTP status hoac validation message/UI error cho 201 nhom, 501 muc an, 121 ky tu; neu SRS chua quy dinh message thi de Pending hoac ghi can bo sung thong diep nghiem thu. |
| CORRECTNESS | R2 | TC-F01-auth-F01M-UI-037 | Expected ghi "hien trang thai loi quyen tuong ung voi HTTP 403" nhung khong xac dinh exact message, component, hay vi tri hien thi loi. Day la TC UI loi quyen nen can ket qua quan sat duoc. | MEDIUM | Neu co message chuan, ghi ro noi dung; neu chua co, quy dinh observable toi thieu: banner/toast/error block nao hien, nut/form o trang thai nao, va server config khong doi. |

Checkpoint: Khong con loi HIGH. Co the tiep tuc QA/fix loop cho MEDIUM truoc khi dem test neu muon nang chat luong bo TC.

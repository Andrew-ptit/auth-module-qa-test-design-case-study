# 4. Review TC - F01-auth / F01-E

HIGH: 0 | MEDIUM: 4 | LOW: 0

| Loai | Check | TC bi loi | Mo ta loi | Severity | Goi y sua |
|---|---|---|---|---|---|
| TRACEABILITY | T1 | TC-F01-auth-F01E-FUNC-007 | RTM row cho COND-F01-auth-F01E-001 dang ghi DONE, nhung condition va TC search van Pending do BA#1 chua chot field search. Trang thai traceability co nguy co bao phu gia tao cho AC-US-F-F01-auth-05-01-01 / BR-F-F01-auth-05-01. | MEDIUM | Doi trang thai RTM row lien quan search sang Pending/Blocked hoac chi danh dau DONE sau khi BA/Product chot field search va TC co expected exact. |
| CORRECTNESS | R2 | TC-F01-auth-F01E-SEC-006 | Expected result dung cum "hoac chan truy cap theo guard", nen tester co the pass nhieu hanh vi khac nhau. Voi case security/permission, expected can exact ve redirect/status/message hoac UI state. | MEDIUM | Chot expected cu the: vi du hien MSG-02 chinh xac, redirect den trang nao, hoac HTTP/status guard nao neu kiem tra truc tiep. |
| CORRECTNESS | R4 | TC-F01-auth-F01E-PERM-018 | Expected co noi "neu truy cap truc tiep URL/action thi he thong chan", nhung Steps chi mo menu va bam action neu UI con hien. Case chua co step thuc thi truy cap truc tiep URL edit/delete hoac API/action de verify guard. | MEDIUM | Tach thanh TC rieng cho UI action visibility va TC rieng cho direct URL/API guard, hoac them step ro de truy cap truc tiep edit/delete va assert ket qua. |
| CORRECTNESS | R2 | TC-F01-auth-F01E-PERF-033 | TC performance dang Pending vi thieu nguong response time nghiem thu. Expected hien tai khong the pass/fail cho muc tieu "hieu nang tai danh sach", trong khi gioi han 100 user/trang da duoc cover boi EP/BVA. | MEDIUM | Neu can PERF, chot nguong response/page-ready time trong SRS/NFR roi cap nhat expected exact; neu khong, loai bo muc tieu response time va giu case nay chi kiem tra max 100 user/trang. |

## Ket luan

Khong con loi HIGH. Bo test case co the tiep tuc QA/fix loop cho cac loi MEDIUM truoc khi dem test chinh thuc.

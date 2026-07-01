# 4. Review TC - F01-auth / F01-C

HIGH: 0 | MEDIUM: 4 | LOW: 1

QA/fix loop: khong con loi HIGH; co the tiep tuc sau khi xem xet cac loi MEDIUM/LOW.

| Loai | Check | TC bi loi | Mo ta loi | Severity | Goi y sua |
|---|---|---|---|---|---|
| CORRECTNESS | R2/S5 | TC-F01-auth-F01C-PERF-014 | TC dang Status = Pending va co ly do SRS/shared context chua chot nguong response time, nhung expected result van la placeholder `[CAN BO SUNG: nguong response time nghiem thu cho request cap nhat mat khau]`. Neu de trong bo test approved, tester khong the ket luan pass/fail. | MEDIUM | Giu Pending nhung thay expected bang ly do pending ro rang hon, hoac bo TC khoi bo executable cho den khi co nguong nghiem thu cu the. |
| CONSISTENCY | S2/S4 | TC-F01-auth-F01C-PERF-014 | TC loai PERF do response time API, trong khi SRS slice cua F01-C khong co NFR response-time rieng; trace dang gan vao COND-006/007 la loading/redirect UI nen co nguy co lech scope. | MEDIUM | Chi giu TC PERF neu bo sung NFR/condition rieng cho response time; neu khong, danh dau out-of-scope/pending ngoai bo approved. |
| TRACEABILITY | T1 | TC-F01-auth-F01C-PERF-014 | RTM feature dang gan TC Pending vao row AC-US-F-F01-auth-03-01-02/BR-F-F01-auth-03-02 voi trang thai DONE. Traceability khong dut mach, nhung trang thai DONE gay hieu nham rang TC nay da san sang test. | MEDIUM | Cap nhat RTM o vong fix de phan biet TC Pending hoac loai TC nay khoi danh sach DONE cho toi khi duoc chot nguong. |
| CORRECTNESS | R2/R3 | TC-F01-auth-F01C-UI-001; TC-F01-auth-F01C-FUNC-002; TC-F01-auth-F01C-FUNC-009; TC-F01-auth-F01C-FUNC-011; cac TC click/assert label `Cap nhat mat khau`/`Mat khau moi` | Expected/steps dung UI copy tieng Viet khong dau, nhung shared context ghi UI mac dinh la tieng Anh va SRS slice ghi chuoi tieng Viet co dau. Pre-condition khong khoa locale nen expected UI copy chua exact. | MEDIUM | Them pre-condition locale test cu the. Neu test vi-VN thi expected dung chuoi hien thi co dau; neu test default English thi doi expected/steps sang chuoi English thuc te. |
| CORRECTNESS | R4 | TC-F01-auth-F01C-SM-018 | Muc dich noi token expired khong duoc chuyen sang `used`, nhung steps chi verify UI loi va thu dang nhap bang password moi. Cach nay xac nhan password khong doi, nhung chua xac nhan truc tiep flag/state token khong bi doi sang `used`. | LOW | Them buoc kiem tra fixture DB/API neu can assert state machine noi bo; neu chi black-box, doi muc dich/expected ve hanh vi quan sat duoc. |

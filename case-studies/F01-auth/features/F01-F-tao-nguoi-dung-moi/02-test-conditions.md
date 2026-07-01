# 2. Test Conditions - F01-auth / F01-F

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BLOCKED / NEED DECISION]
- STT 5: Chưa chốt policy chống privilege escalation khi Tenant Admin gán role. Source chỉ cấm non-Super Admin chọn `superadmin`; chưa đủ để xác định Admin có được gán mọi role trong tenant hay chỉ role/quyền không vượt quá quyề…

### [OUT-SCOPE V1]
- STT 3: Chốt theo shared-context: invitation email chưa implemented trong V1; create user hiện vẫn bắt buộc password và không gửi invitation. Không gen testcase invitation/password optional cho F01-F V1; chỉ gen tạo user với pa…

### [BASELINE / CONFIGURABLE]
- STT 1: Dùng baseline theo SRS/shared-context: default password policy là tối thiểu 6 ký tự. Nếu môi trường nghiệm thu bật env/config phức tạp hơn thì test phải đọc config đang bật và assert đúng thông báo `Password does not me…
- STT 2: Baseline identity thực tế: email được trim khoảng trắng đầu/cuối và so sánh uniqueness không phân biệt hoa/thường trong cùng tenant. Step sau gen test duplicate cho `User@Example.com`, ` user@example.com ` so với `user@…
- STT 4: Baseline multi-tenant an toàn: khi Super Admin đổi Tenant, Organization phải reset và reload theo tenant mới; danh sách Roles cũng phải reload theo tenant mới và các role đã chọn trước đó phải bị clear để tránh gán role…

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[PERM]` | COND-F01-auth-F01F-001 - Kiem quyen Admin/Super Admin truy cap form va API tao user trong pham vi tenant duoc phep. Trace: AC-US-F-F01-auth-06-01-01, BR-F-F01-auth-06-03. |  | OK |  |
| 2 | `[PERM]` | COND-F01-auth-F01F-002 - Kiem chinh sach Tenant Admin gan role dac quyen khac ngoai `superadmin` sau khi BA/Product chot pham vi quyen. Trace: AC-US-F-F01-auth-06-01-01, AC-US-F-F01-auth-06-01-06, BR-F-F01-auth-06-03, BR-F-F01-auth-06-05. | 5 | Pending | Pending theo BA#5: Chưa chốt policy chống privilege escalation khi Tenant Admin gán role. Source chỉ cấm non-Super Admin chọn `superadmin`… |
| 3 | `[INT]` | COND-F01-auth-F01F-003 - Kiem Super Admin nhin thay va bat buoc chon Tenant khi tao user. Trace: AC-US-F-F01-auth-06-01-02, BR-F-F01-auth-06-03. |  | OK |  |
| 4 | `[INT]` | COND-F01-auth-F01F-004 - Kiem khi Super Admin doi Tenant thi Organization reset ve trong. Trace: AC-US-F-F01-auth-06-01-02, BR-F-F01-auth-06-04. |  | OK |  |
| 5 | `[INT]` | COND-F01-auth-F01F-005 - Kiem khi Super Admin doi Tenant thi danh sach Roles reload theo tenant moi va cac role da chon bi clear. Trace: AC-US-F-F01-auth-06-01-02, BR-F-F01-auth-06-03, BR-F-F01-auth-06-04. | 4 | OK | BA#4 baseline/configurable |
| 6 | `[FUNC]` | COND-F01-auth-F01F-006 - Kiem tao user thanh cong voi Email, Mat khau va Organization hop le, sau do redirect ve danh sach va hien toast `User created`. Trace: AC-US-F-F01-auth-06-01-03, BR-F-F01-auth-06-01. |  | OK |  |
| 7 | `[EP]` | COND-F01-auth-F01F-007 - Kiem phan vung chon Roles: khong chon role, mot role, nhieu role theo tinh optional va multi-select. Trace: AC-US-F-F01-auth-06-01-03, BR-F-F01-auth-06-01. | 6 | OK | BA#6 confirmed |
| 8 | `[BVA]` | COND-F01-auth-F01F-008 - Kiem ranh gioi do dai Mat khau tai toi thieu 6 ky tu. Trace: AC-US-F-F01-auth-06-01-03, AC-US-F-F01-auth-06-01-05, BR-F-F01-auth-06-02. | 1 | OK | BA#1 baseline/configurable |
| 9 | `[SEC]` | COND-F01-auth-F01F-009 - Kiem Mat khau cua user moi duoc hash bang bcrypt cost 10 va khong luu plaintext. Trace: AC-US-F-F01-auth-06-01-03, BR-F-F01-auth-06-02. |  | OK |  |
| 10 | `[NEG]` | COND-F01-auth-F01F-010 - Kiem Mat khau khong dap ung policy bi tu choi voi loi `Password does not meet the requirements.` Trace: AC-US-F-F01-auth-06-01-05, BR-F-F01-auth-06-02. | 1 | OK | BA#1 baseline/configurable |
| 11 | `[EP]` | COND-F01-auth-F01F-011 - Kiem phan vung dinh dang Email: hop le theo RFC va khong hop le. Trace: AC-US-F-F01-auth-06-01-03, BR-F-F01-auth-06-01. |  | OK |  |
| 12 | `[BVA]` | COND-F01-auth-F01F-012 - Kiem ranh gioi do dai Email tai gioi han toi da 320 ky tu. Trace: AC-US-F-F01-auth-06-01-03, BR-F-F01-auth-06-01. |  | OK |  |
| 13 | `[NEG]` | COND-F01-auth-F01F-013 - Kiem thieu field bat buoc Email, Mat khau, Organization, va Tenant voi Super Admin thi bi chan tao user. Trace: AC-US-F-F01-auth-06-01-03, AC-US-F-F01-auth-06-01-05, BR-F-F01-auth-06-01, BR-F-F01-auth-06-04. |  | OK |  |
| 14 | `[NEG]` | COND-F01-auth-F01F-014 - Kiem Email da ton tai trong cung tenant bi tu choi voi loi tren field email. Trace: AC-US-F-F01-auth-06-01-04, BR-F-F01-auth-06-01. |  | OK |  |
| 15 | `[NEG]` | COND-F01-auth-F01F-015 - Kiem duplicate Email trong cung tenant sau trim va khong phan biet hoa/thuong bi tu choi. Trace: AC-US-F-F01-auth-06-01-04, BR-F-F01-auth-06-01. | 2 | OK | BA#2 baseline/configurable |
| 16 | `[INT]` | COND-F01-auth-F01F-016 - Kiem uniqueness Email duoc scope theo tenant, khong ro hoac chan sai giua cac tenant khac nhau. Trace: AC-US-F-F01-auth-06-01-04, BR-F-F01-auth-06-01. |  | OK |  |
| 17 | `[INT]` | COND-F01-auth-F01F-017 - Kiem danh sach Organization chi gom organization thuoc tenant dang chon hoac tenant hien tai. Trace: AC-US-F-F01-auth-06-01-05, BR-F-F01-auth-06-04. |  | OK |  |
| 18 | `[NEG]` | COND-F01-auth-F01F-018 - Kiem Organization khong tim thay hien loi chung tren form, khong roi trang va khong tao user. Trace: AC-US-F-F01-auth-06-01-05, BR-F-F01-auth-06-04. | 7 | OK | BA#7 confirmed |
| 19 | `[PERM]` | COND-F01-auth-F01F-019 - Kiem non-Super Admin khong the chon hoac gan role `superadmin`; request co tinh bi tu choi 403. Trace: AC-US-F-F01-auth-06-01-06, BR-F-F01-auth-06-05. |  | OK |  |
| 20 | `[FUNC]` | COND-F01-auth-F01F-020 - Kiem trang thai loading khi submit: nut Save bi disable va co spinner hoac text loading trong luc tao user. Trace: AC-US-F-F01-auth-06-01-03, BR-F-F01-auth-06-01. |  | OK |  |

## Out of scope from Step 1

- STT 3: Chốt theo shared-context: invitation email chưa implemented trong V1; create user hiện vẫn bắt buộc password và không gửi invitation. Không gen testcase invitation/password optional cho F01-F V1; chỉ gen tạo user với password bắt buộc.

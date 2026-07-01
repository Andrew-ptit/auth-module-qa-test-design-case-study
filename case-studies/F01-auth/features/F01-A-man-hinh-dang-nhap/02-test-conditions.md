# 2. Test Conditions - F01-auth / F01-A

Nguon da doc: `RTM.md`, `RTM-index.md`, `feature.json`, `srs-slice.md`, `shared-context.md`, `01-diem-mo-ho.md`.

[BLOCKED / NEED DECISION]
- STT 1: TTL refresh token cho checkbox "Ghi nhớ đăng nhập" chưa có giá trị cụ thể. Condition liên quan được để `Pending`.
- STT 2: Luồng không đủ quyền có xung đột về timing/vị trí/copy thông báo giữa feature slice và shared context. Condition liên quan được để `Pending`.
- STT 3: Chưa chốt precedence khi URL `?tenant=` và cookie `om_login_tenant` cùng tồn tại nhưng khác giá trị. Condition liên quan được để `Pending`.
- STT 4: Tenant không hợp lệ có xung đột exact copy giữa `Tenant not found` và `Tenant not found. Clear the tenant selection and try again.`. Condition liên quan được để `Pending`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---:|---|---|---|---|---|
| 1 | `[FUNC]` | COND-F01-auth-F01A-001 - Kiem hien thi man hinh `/login` gom card trung tam, logo/thuong hieu, vung banner, form dang nhap va link quen mat khau. [trace: AC-US-F-F01-auth-01-01-01 / BR-F-F01-auth-01-01] |  | OK |  |
| 2 | `[EP]` | COND-F01-auth-F01A-002 - Kiem phan vung email hop le va email sai dinh dang tren truong Email bat buoc. [trace: AC-US-F-F01-auth-01-01-01 / BR-F-F01-auth-01-01] |  | OK |  |
| 3 | `[NEG]` | COND-F01-auth-F01A-003 - Kiem form xu ly truong hop thieu thong tin bat buoc Email hoac Mat khau. [trace: AC-US-F-F01-auth-01-01-01 / BR-F-F01-auth-01-01] |  | OK |  |
| 4 | `[FUNC]` | COND-F01-auth-F01A-004 - Kiem nut Dang nhap chuyen sang trang thai loading disabled khi submit. [trace: AC-US-F-F01-auth-01-01-02 / BR-F-F01-auth-01-01] |  | OK |  |
| 5 | `[FUNC]` | COND-F01-auth-F01A-005 - Kiem dang nhap thanh cong redirect ve trang chinh hoac URL da yeu cau. [trace: AC-US-F-F01-auth-01-01-02 / BR-F-F01-auth-01-01] |  | OK |  |
| 6 | `[BVA]` | COND-F01-auth-F01A-006 - Kiem ranh gioi het han phien JWT tai moc 8 gio. [trace: AC-US-F-F01-auth-01-01-02 / BR-F-F01-auth-01-02] | 6 | OK | Confirmed từ STT 6: dùng JWT/session 8 giờ làm expected result hiện hành; thông tin 24 giờ không dùng làm source of truth. |
| 7 | `[FUNC]` | COND-F01-auth-F01A-007 - Kiem hanh vi checkbox Ghi nho dang nhap keo dai phien theo TTL refresh token duoc BA chot. [trace: AC-US-F-F01-auth-01-01-02 / BR-F-F01-auth-01-02] | 1 | Pending |  |
| 8 | `[NEG]` | COND-F01-auth-F01A-008 - Kiem dang nhap sai email hoac mat khau hien banner loi dang nhap va dua nut ve trang thai binh thuong. [trace: AC-US-F-F01-auth-01-01-03 / BR-F-F01-auth-01-01] |  | OK |  |
| 9 | `[SEC]` | COND-F01-auth-F01A-009 - Kiem loi dang nhap khong tiet lo email co ton tai, tai khoan bi vo hieu hoa, hay ly do xac thuc chi tiet. [trace: AC-US-F-F01-auth-01-01-03 / BR-F-F01-auth-01-05] |  | OK |  |
| 10 | `[PERM]` | COND-F01-auth-F01A-010 - Kiem hanh vi UI khi URL yeu cau `requireRole` hoac `requireFeature` nhung user dang nhap khong du quyen. [trace: AC-US-F-F01-auth-01-01-04 / BR-F-F01-auth-01-01] | 2 | Pending |  |
| 11 | `[BVA]` | COND-F01-auth-F01A-011 - Kiem ranh gioi rate limit dang nhap tren cung email tai moc 5 lan trong 60 giay. [trace: AC-US-F-F01-auth-01-01-05 / BR-F-F01-auth-01-03] | 5 | OK | Confirmed từ STT 5: gen rate-limit theo email; không gen account-lockout cho F01-A. |
| 12 | `[BVA]` | COND-F01-auth-F01A-012 - Kiem ranh gioi rate limit dang nhap tren cung IP tai moc 20 lan trong 60 giay. [trace: AC-US-F-F01-auth-01-01-05 / BR-F-F01-auth-01-03] | 5 | OK | Confirmed từ STT 5: gen rate-limit theo IP; không gen account-lockout cho F01-A. |
| 13 | `[FUNC]` | COND-F01-auth-F01A-013 - Kiem tenant hop le hien banner tenant mau xanh, ten tenant va nut Clear. [trace: AC-US-F-F01-auth-01-01-06 / BR-F-F01-auth-01-04] |  | OK |  |
| 14 | `[NEG]` | COND-F01-auth-F01A-014 - Kiem tenant khong hop le hien banner loi tenant va khong cho submit form. [trace: AC-US-F-F01-auth-01-01-06 / BR-F-F01-auth-01-04] | 4 | Pending |  |
| 15 | `[FUNC]` | COND-F01-auth-F01A-015 - Kiem trang thai dang load tenant hien thong bao load tenant details. [trace: AC-US-F-F01-auth-01-01-06 / BR-F-F01-auth-01-04] |  | OK |  |
| 16 | `[FUNC]` | COND-F01-auth-F01A-016 - Kiem nguon tenant duoc uu tien khi URL `?tenant=` va cookie `om_login_tenant` cung ton tai nhung khac gia tri. [trace: AC-US-F-F01-auth-01-01-06 / BR-F-F01-auth-01-04] | 3 | Pending |  |
| 17 | `[BVA]` | COND-F01-auth-F01A-017 - Kiem ranh gioi luu tenant ID trong localStorage/cookie `om_login_tenant` tai moc 14 ngay. [trace: AC-US-F-F01-auth-01-01-06 / BR-F-F01-auth-01-04] |  | Pending | Need source/config xác nhận TTL 14 ngày và cơ chế storage. Cookie TTL và localStorage expiry là hai behavior khác nhau; không gen boundary testcase exact nếu chưa có source trong `srs-slice.md`/`shared-context.md`. |
| 18 | `[SEC]` | COND-F01-auth-F01A-018 - Kiem cac payload tan cong trong input dang nhap khong lam lo thong tin xac thuc hoac bo qua kiem soat bao mat. [trace: AC-US-F-F01-auth-01-01-02 / BR-F-F01-auth-01-05] |  | OK |  |
| 19 | `[INT]` | COND-F01-auth-F01A-019 - Kiem sau dang nhap thanh cong, ngu canh xac thuc duoc thiet lap de cac trang backend va cong kiem quyen doc dung user/tenant. [trace: AC-US-F-F01-auth-01-01-02 / BR-F-F01-auth-01-01] |  | OK |  |

# 2. Test Conditions - F01-auth / F01-B

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BLOCKED / NEED DECISION]
- STT 1: Chưa chốt behavior cho authenticated user truy cập trực tiếp `/reset`. Theo security/UX thực tế có thể redirect người đã đăng nhập sang `/backend/profile` hoặc backend home, nhưng SRS/shared-context chưa chỉ định redire…
- STT 2: Chưa có source of truth cho exact copy khi `/reset` gặp lỗi khác ngoài invalid email và rate limit. Có thể dùng generic error như `An error occurred. Please try again.` làm fallback, nhưng vì message này trong shared-co…

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[PERM]` | `COND-F01-auth-F01B-001` - Kiem Guest/nguoi chua dang nhap co the truy cap route `/reset` va nhin thay man hinh yeu cau dat lai mat khau [trace: F-F01-auth-02 / srs-slice F01-B route `/reset`] |  | OK |  |
| 2 | `[FUNC]` | `COND-F01-auth-F01B-002` - Kiem man hinh `/reset` hien Card gom tieu de, mo ta ngan, o nhap Email va nut `Gui link dat lai` [trace: F-F01-auth-02 / AC-US-F-F01-auth-02-01-01 / BR-F-F01-auth-02-01] |  | OK |  |
| 3 | `[EP]` | `COND-F01-auth-F01B-003` - Kiem phan vung gia tri email tren form reset gom email hop le, email sai dinh dang va email de trong [trace: F-F01-auth-02 / AC-US-F-F01-auth-02-01-04 / BR-F-F01-auth-02-01] |  | OK |  |
| 4 | `[FUNC]` | `COND-F01-auth-F01B-004` - Kiem khi submit email hop le, nut gui bi disable va hien trang thai loading `...` trong luc xu ly [trace: F-F01-auth-02 / AC-US-F-F01-auth-02-01-02 / BR-F-F01-auth-02-01] |  | OK |  |
| 5 | `[SEC]` | `COND-F01-auth-F01B-005` - Kiem reset password khong tiet lo email co ton tai hay khong bang cach luon tra thong bao thanh cong generic cho request hop le [trace: F-F01-auth-02 / BR-F-F01-auth-02-02] |  | OK |  |
| 6 | `[FUNC]` | `COND-F01-auth-F01B-006` - Kiem sau khi gui request reset hop le, form bi an va hien thong bao thanh cong MSG-07 [trace: F-F01-auth-02 / AC-US-F-F01-auth-02-01-03 / BR-F-F01-auth-02-02] |  | OK |  |
| 7 | `[NEG]` | `COND-F01-auth-F01B-007` - Kiem email sai dinh dang hien loi do ben duoi o email voi thong bao MSG-08 [trace: F-F01-auth-02 / AC-US-F-F01-auth-02-01-04 / BR-F-F01-auth-02-01] |  | OK |  |
| 8 | `[SEC]` | `COND-F01-auth-F01B-008` - Kiem gioi han yeu cau reset toi da 3 lan trong 60 giay tren cung email va hien MSG-09 khi vuot gioi han [trace: F-F01-auth-02 / BR-F-F01-auth-02-03] |  | OK |  |
| 9 | `[INT]` | `COND-F01-auth-F01B-009` - Kiem request reset hop le tich hop voi he thong email de gui link dat lai mat khau co thoi han 60 phut [trace: F-F01-auth-02 / BR-F-F01-auth-02-04] |  | OK |  |
| 10 | `[NEG]` | `COND-F01-auth-F01B-010` - Kiem hanh vi UI khi `/reset` gap loi khac ngoai email sai dinh dang va rate limit [trace: F-F01-auth-02 / AC-US-F-F01-auth-02-01-04 / BR-F-F01-auth-02-04 / BA#2] | 2 | Pending | Pending theo BA#2: Chưa có source of truth cho exact copy khi `/reset` gặp lỗi khác ngoài invalid email và rate limit. Có thể dùng generic… |
| 11 | `[PERM]` | `COND-F01-auth-F01B-011` - Kiem hanh vi khi Employee/Admin/Super Admin da dang nhap truy cap truc tiep `/reset` [trace: F-F01-auth-02 / BA#1] | 1 | Pending | Pending theo BA#1: Chưa chốt behavior cho authenticated user truy cập trực tiếp `/reset`. Theo security/UX thực tế có thể redirect người đ… |

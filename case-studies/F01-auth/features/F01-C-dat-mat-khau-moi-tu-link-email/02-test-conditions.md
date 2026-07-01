# 2. Test Conditions - F01-auth / F01-C

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BASELINE / CONFIGURABLE]
- STT 1: Dùng baseline theo SRS/shared-context: mặc định mật khẩu mới tối thiểu 6 ký tự. Nếu môi trường bật password policy qua env/config thì test phải đọc đúng policy đang bật: minLength/requireUppercase/requireDigit/requireSp…
- STT 2: Dùng xử lý generic cho token không hợp lệ: token hết hạn, đã dùng, sai hoặc không tồn tại đều hiển thị `Unable to reset password` để tránh lộ trạng thái token. Đây là baseline security hợp lý dựa trên MSG-10; không gen…

### [PASS]
- Không có Pending/Out-scope cản Step 3; các dòng từ `01-diem-mo-ho.md` đã được map thành Confirmed hoặc Baseline.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[FUNC]` | `COND-F01-auth-F01C-001` - Kiem man hinh `/reset/{token}` hien form dat mat khau moi gom tieu de, mo ta, o mat khau moi va nut `Cap nhat mat khau` [trace: AC-US-F-F01-auth-03-01-01; BR-F-F01-auth-03-01] |  | OK |  |
| 2 | `[BVA]` | `COND-F01-auth-F01C-002` - Kiem ranh gioi do dai mat khau moi theo cau hinh mac dinh toi thieu 6 ky tu [trace: AC-US-F-F01-auth-03-01-01; BR-F-F01-auth-03-01] | 1 | OK | BA#1 baseline/configurable |
| 3 | `[EP]` | `COND-F01-auth-F01C-003` - Kiem cac phan vung chinh sach mat khau moi theo cau hinh dang bat gom minLength, requireUppercase, requireDigit va requireSpecial [trace: AC-US-F-F01-auth-03-01-01; AC-US-F-F01-auth-03-01-04; BR-F-F01-auth-03-01] | 1 | OK | BA#1 baseline/configurable |
| 4 | `[FUNC]` | `COND-F01-auth-F01C-004` - Kiem ghi chu yeu cau mat khau hien dung ben duoi o nhap khi he thong bat password policy [trace: AC-US-F-F01-auth-03-01-04; BR-F-F01-auth-03-01] | 1 | OK | BA#1 baseline/configurable |
| 5 | `[NEG]` | `COND-F01-auth-F01C-005` - Kiem mat khau moi khong du manh hien loi `Password does not meet the requirements.` [trace: AC-US-F-F01-auth-03-01-01; BR-F-F01-auth-03-01] |  | OK |  |
| 6 | `[FUNC]` | `COND-F01-auth-F01C-006` - Kiem khi nhan `Cap nhat mat khau`, nut submit bi disable va hien trang thai loading trong luc xu ly [trace: AC-US-F-F01-auth-03-01-02; BR-F-F01-auth-03-02] |  | OK |  |
| 7 | `[FUNC]` | `COND-F01-auth-F01C-007` - Kiem dat mat khau moi thanh cong chuyen huong nguoi dung ve `/login` [trace: AC-US-F-F01-auth-03-01-02; BR-F-F01-auth-03-02] |  | OK |  |
| 8 | `[SEC]` | `COND-F01-auth-F01C-008` - Kiem sau khi dat mat khau moi thanh cong, toan bo phien dang nhap cu cua nguoi dung bi xoa va can dang nhap lai [trace: AC-US-F-F01-auth-03-01-02; BR-F-F01-auth-03-02] |  | OK |  |
| 9 | `[INT]` | `COND-F01-auth-F01C-009` - Kiem token reset duoc danh dau da dung sau khi dat mat khau thanh cong de khong the tai su dung [trace: AC-US-F-F01-auth-03-01-02; BR-F-F01-auth-03-02] |  | OK |  |
| 10 | `[NEG]` | `COND-F01-auth-F01C-010` - Kiem link reset het han hoac da dung hien loi `Unable to reset password` phia tren form [trace: AC-US-F-F01-auth-03-01-03; BR-F-F01-auth-03-03] |  | OK |  |
| 11 | `[SEC]` | `COND-F01-auth-F01C-011` - Kiem token reset sai, khong ton tai hoac khong hop le deu hien loi generic `Unable to reset password` va khong tiet lo trang thai token [trace: AC-US-F-F01-auth-03-01-03; BR-F-F01-auth-03-03] | 2 | OK | BA#2 baseline/configurable |

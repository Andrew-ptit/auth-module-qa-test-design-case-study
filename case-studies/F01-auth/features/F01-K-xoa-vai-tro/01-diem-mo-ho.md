# 1. Diem mo ho - F01-auth / F01-K

| STT | Diem mo ho | Testability | Risk | Context | Quyet dinh | Cau hoi cho BA | Trang thai | BA Phan hoi |
|---|---|---|---|---|---|---|---|---|
| 1 | [CONFLICT] SRS slice cua F01-K "Xoa vai tro" co them quy tac "Khong the doi ten vai tro dang co nguoi dung duoc gan -> bao loi", trong khi shared context tach F01-J la "Tao / Chinh sua vai tro va ACL" va F01-K chi la xoa vai tro. Neu giu quy tac doi ten trong F01-K, Step 2 co the sinh condition ngoai pham vi delete. [trace: Feature F01-K, F-F01-auth-11, SRS slice F01-K business rule] | UNBLOCKED | MEDIUM | YES | OUT_SCOPE |  | ❌ Out-scope V1 | Rule `Không thể đổi tên vai trò đang có người dùng được gán` thuộc F01-J chỉnh sửa vai trò, không thuộc F01-K xóa vai trò. F01-K chỉ gen conditions/testcases cho delete role, bao gồm không xóa role đang có user với message `Role has assigned users`. |

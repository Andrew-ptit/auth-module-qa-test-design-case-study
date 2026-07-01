# 2. Test Conditions - F01-auth / F01-I

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BLOCKED / NEED DECISION]
- STT 1: Chưa chốt scope dữ liệu khi Super Admin xem `/backend/roles`: tenant đang chọn hay cross-tenant. Đây là policy multi-tenant quan trọng, không tự quyết từ shared-context.
- STT 2: Chưa có page size mặc định/tối đa và sort mặc định cho roles. Step sau có thể test có pagination, loading/empty, nhưng không gen expected số record/trang hoặc role đầu tiên.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[PERM]` | COND-F01-auth-F01I-001 - Kiểm Admin có quyền xem danh sách truy cập được `/backend/roles` để xem danh sách vai trò trong tenant của mình. Trace: AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-01 |  | OK |  |
| 2 | `[PERM]` | COND-F01-auth-F01I-002 - Kiểm phạm vi dữ liệu khi Super Admin mở `/backend/roles` được chốt là tenant đang chọn hay toàn bộ tenant. Trace: AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-01; BR-F-F01-auth-09-02 | 1 | Pending | Pending theo BA#1: Chưa chốt scope dữ liệu khi Super Admin xem `/backend/roles`: tenant đang chọn hay cross-tenant. Đây là policy multi-te… |
| 3 | `[FUNC]` | COND-F01-auth-F01I-003 - Kiểm bảng danh sách vai trò hiển thị tên vai trò tại `/backend/roles`. Trace: AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-01 |  | OK |  |
| 4 | `[FUNC]` | COND-F01-auth-F01I-004 - Kiểm danh sách vai trò có phân trang theo yêu cầu màn hình. Trace: AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-01 |  | OK |  |
| 5 | `[FUNC]` | COND-F01-auth-F01I-005 - Kiểm page size mặc định, page size tối đa, tổng số trang và thứ tự sắp xếp mặc định của danh sách vai trò sau khi BA chốt. Trace: AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-01 | 2 | Pending | Pending theo BA#2: Chưa có page size mặc định/tối đa và sort mặc định cho roles. Step sau có thể test có pagination, loading/empty, nhưng… |
| 6 | `[SEC]` | COND-F01-auth-F01I-006 - Kiểm dữ liệu danh sách vai trò được cách ly theo tenant để Admin không thấy role của tenant khác. Trace: AC-US-F-F01-auth-09-01-01; BR-F-F01-auth-09-02 |  | OK |  |
| 7 | `[PERM]` | COND-F01-auth-F01I-007 - Kiểm menu thao tác `...` trên một vai trò chỉ hiển thị hoặc cho phép `Edit` khi user có quyền sửa vai trò. Trace: AC-US-F-F01-auth-09-01-02; BR-F-F01-auth-09-01 | 3 | OK | BA#3 confirmed |
| 8 | `[PERM]` | COND-F01-auth-F01I-008 - Kiểm menu thao tác `...` trên một vai trò chỉ hiển thị hoặc cho phép `Delete` khi user có quyền xóa vai trò. Trace: AC-US-F-F01-auth-09-01-02; BR-F-F01-auth-09-01 | 3 | OK | BA#3 confirmed |
| 9 | `[FUNC]` | COND-F01-auth-F01I-009 - Kiểm nhấn `Create role` từ danh sách vai trò chuyển sang trang tạo vai trò mới. Trace: AC-US-F-F01-auth-09-01-03; BR-F-F01-auth-09-01 |  | OK |  |
| 10 | `[FUNC]` | COND-F01-auth-F01I-010 - Kiểm trạng thái Loading của danh sách vai trò hiển thị spinner giữa bảng khi dữ liệu đang tải. Trace: AC-US-F-F01-auth-09-01-03; BR-F-F01-auth-09-01 |  | OK |  |
| 11 | `[FUNC]` | COND-F01-auth-F01I-011 - Kiểm Empty state của danh sách vai trò hiển thị thông báo chưa có vai trò nào khi tenant không có role để hiển thị. Trace: AC-US-F-F01-auth-09-01-03; BR-F-F01-auth-09-01 |  | OK |  |

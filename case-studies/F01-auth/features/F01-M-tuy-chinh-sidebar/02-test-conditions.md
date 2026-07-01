# 2. Test Conditions - F01-auth / F01-M

Nguon da doi chieu: `feature.json`, `srs-slice.md`, `RTM.md`, `shared-context.md`, `01-diem-mo-ho.md`.

## Review Gate

### [BLOCKED / NEED DECISION]
- STT 1: Chưa chốt quan hệ giữa role-level sidebar config và personal sidebar config. Không tự quyết overwrite hay default-role inheritance vì ảnh hưởng dữ liệu cá nhân của user.
- STT 2: Chưa chốt thay đổi trước khi bấm Lưu chỉ là preview hay áp dụng ngay vào sidebar thật. Step sau chỉ gen pending cho unsaved-change behavior.
- STT 3: Chưa chốt nhãn rỗng có nghĩa là clear custom label để fallback về default hay là validation error. Đây là UX/data policy, cần BA/Product chốt.

> Review rule: `02-test-conditions.md` phải bám `srs-slice.md` và không được vượt quyết định trong `01-diem-mo-ho.md`.

| STT | Tag | Test Condition | Tu diem mo ho? | Status | QA Note |
|---|---|---|---|---|---|
| 1 | `[PERM]` | COND-F01-auth-F01M-001 - Kiem tra chi user da dang nhap thuoc nhom Employee/Admin/Super Admin duoc tuy chinh sidebar cua minh; Guest khong duoc truy cap chuc nang nay. [trace: BR-F-F01-auth-13-01] |  | OK |  |
| 2 | `[FUNC]` | COND-F01-auth-F01M-002 - Kiem tra keo tha sap xep lai thu tu nhom menu lam preview sidebar cap nhat dung theo thu tu moi. [trace: AC-US-F-F01-auth-13-01-01 / BR-F-F01-auth-13-01] |  | OK |  |
| 3 | `[BVA]` | COND-F01-auth-F01M-003 - Kiem tra ranh gioi so nhom menu duoc sap xep tai gioi han toi da 200 nhom (199/200/201). [trace: AC-US-F-F01-auth-13-01-01 / BR-F-F01-auth-13-01] | 4 | OK | BA#4 confirmed |
| 4 | `[FUNC]` | COND-F01-auth-F01M-004 - Kiem tra an/hien mot muc menu duoc phan anh dung trong cau hinh sidebar cua user. [trace: AC-US-F-F01-auth-13-01-02 / BR-F-F01-auth-13-01] |  | OK |  |
| 5 | `[BVA]` | COND-F01-auth-F01M-005 - Kiem tra ranh gioi so muc menu duoc an tai gioi han toi da 500 muc (499/500/501). [trace: AC-US-F-F01-auth-13-01-02 / BR-F-F01-auth-13-01] | 5 | OK | BA#5 confirmed |
| 6 | `[FUNC]` | COND-F01-auth-F01M-006 - Kiem tra doi nhan nhom hoac muc menu va luu thanh nhan tuy chinh cua user. [trace: AC-US-F-F01-auth-13-01-03 / BR-F-F01-auth-13-01] |  | OK |  |
| 7 | `[BVA]` | COND-F01-auth-F01M-007 - Kiem tra ranh gioi do dai nhan nhom/muc menu khong rong trong khoang 1-120 ky tu va tu choi gia tri vuot 120 ky tu. [trace: AC-US-F-F01-auth-13-01-03 / BR-F-F01-auth-13-01] |  | OK |  |
| 8 | `[FUNC]` | COND-F01-auth-F01M-008 - Kiem tra thao tac Luu ghi nhan cau hinh sidebar cho tai khoan hien tai va hien toast `Sidebar preferences saved`. [trace: BR-F-F01-auth-13-01] |  | OK |  |
| 9 | `[FUNC]` | COND-F01-auth-F01M-009 - Kiem tra hanh vi cua thay doi keo tha khi user chua bam Luu va roi man hinh. [trace: AC-US-F-F01-auth-13-01-01 / BR-F-F01-auth-13-01] | 2 | Pending | Pending theo BA#2: Chưa chốt thay đổi trước khi bấm Lưu chỉ là preview hay áp dụng ngay vào sidebar thật. Step sau chỉ gen pending cho uns… |
| 10 | `[FUNC]` | COND-F01-auth-F01M-010 - Kiem tra hanh vi cua thay doi an/hien muc menu khi user chua bam Luu va roi man hinh. [trace: AC-US-F-F01-auth-13-01-02 / BR-F-F01-auth-13-01] | 2 | Pending | Pending theo BA#2: Chưa chốt thay đổi trước khi bấm Lưu chỉ là preview hay áp dụng ngay vào sidebar thật. Step sau chỉ gen pending cho uns… |
| 11 | `[FUNC]` | COND-F01-auth-F01M-011 - Kiem tra hanh vi cua thay doi nhan nhom/muc menu khi user chua bam Luu va roi man hinh. [trace: AC-US-F-F01-auth-13-01-03 / BR-F-F01-auth-13-01] | 2 | Pending | Pending theo BA#2: Chưa chốt thay đổi trước khi bấm Lưu chỉ là preview hay áp dụng ngay vào sidebar thật. Step sau chỉ gen pending cho uns… |
| 12 | `[FUNC]` | COND-F01-auth-F01M-012 - Kiem tra hanh vi khi user de trong nhan nhom/muc menu va bam Luu. [trace: AC-US-F-F01-auth-13-01-03 / BR-F-F01-auth-13-01] | 3 | Pending | Pending theo BA#3: Chưa chốt nhãn rỗng có nghĩa là clear custom label để fallback về default hay là validation error. Đây là UX/data polic… |
| 13 | `[PERM]` | COND-F01-auth-F01M-013 - Kiem tra control ap dung cau hinh sidebar cho vai tro chi hien va kha dung voi Admin co quyen `auth.sidebar.manage`. [trace: AC-US-F-F01-auth-13-02-01 / BR-F-F01-auth-13-02] |  | OK |  |
| 14 | `[INT]` | COND-F01-auth-F01M-014 - Kiem tra ap dung cau hinh sidebar cho vai tro ghi cau hinh lien quan dung voi tap user thuoc vai tro duoc chon. [trace: AC-US-F-F01-auth-13-02-02 / BR-F-F01-auth-13-02] |  | OK |  |
| 15 | `[FUNC]` | COND-F01-auth-F01M-015 - Kiem tra anh huong cua thao tac ap dung cau hinh sidebar cho vai tro doi voi user da co cau hinh sidebar ca nhan truoc do. [trace: AC-US-F-F01-auth-13-02-02 / BR-F-F01-auth-13-02] | 1 | Pending | Pending theo BA#1: Chưa chốt quan hệ giữa role-level sidebar config và personal sidebar config. Không tự quyết overwrite hay default-role… |
| 16 | `[SEC]` | COND-F01-auth-F01M-016 - Kiem tra loi quyen 403 khi goi API sidebar preferences bang API key khong gan voi user that. [trace: AC-US-F-F01-auth-13-02-03 / BR-F-F01-auth-13-03] |  | OK |  |

# F01-auth Case Study

## Tóm tắt

Case study này mô phỏng công việc QA/BA khi nhận một SRS cho module **Authentication & Authorization**.

Thay vì chỉ viết một danh sách test case, tôi đi từ yêu cầu gốc đến từng bước nhỏ hơn: tách feature, ghi lại điểm chưa rõ, thiết kế điều kiện kiểm thử, dùng AI Harness Engineer để hỗ trợ sinh nháp test case manual, review lại bằng tư duy QA/BA và kiểm tra traceability bằng RTM.

Mục tiêu chính là thể hiện cách xử lý requirement còn mơ hồ một cách có kiểm soát, không tự giả định rồi viết test case ngay.

## Phạm vi module

`F01-auth` bao gồm các nhóm chức năng chính:

- đăng nhập;
- yêu cầu đặt lại mật khẩu;
- đặt mật khẩu mới từ link email;
- đăng xuất;
- quản lý người dùng;
- quản lý vai trò và ACL;
- hồ sơ cá nhân;
- tùy chỉnh sidebar;
- đổi ngôn ngữ giao diện.

| Trường | Giá trị |
|---|---:|
| Module | `F01-auth` |
| Domain | `Foundation` |
| Số feature | 14 |
| Test conditions | 177 |
| Test cases | 419 |
| Open questions | 43 |

## Tài liệu chính

- SRS nguồn: [docs/SRS-F01-auth.md](docs/SRS-F01-auth.md)
- Bản Word SRS: [docs/SRS-F01-auth.docx](docs/SRS-F01-auth.docx)
- Danh sách feature: [artifacts/00-features.md](artifacts/00-features.md)
- RTM tổng hợp: [artifacts/RTM-index.md](artifacts/RTM-index.md)
- Mức sẵn sàng thực thi test: [execution-readiness.md](execution-readiness.md)
- Context chung của module: [artifacts/shared-context.md](artifacts/shared-context.md)
- Registry dạng JSON: [artifacts/inventory.json](artifacts/inventory.json)

## Cấu trúc thư mục

```text
F01-auth/
├─ README.md
├─ execution-readiness.md
├─ docs/
│  ├─ SRS-F01-auth.md
│  ├─ SRS-F01-auth.docx
│  ├─ 01-tong-quan-san-pham.md
│  ├─ 02-danh-muc-module.md
│  ├─ 03-luong-nghiep-vu-chinh.md
│  └─ 04-gap-analysis.md
├─ artifacts/
│  ├─ 00-features.md
│  ├─ inventory.json
│  ├─ RTM-index.md
│  └─ shared-context.md
└─ features/
   └─ F01-<X>-<slug>/
      ├─ feature.json
      ├─ srs-slice.md
      ├─ RTM.md
      ├─ 01-diem-mo-ho.md
      ├─ 02-test-conditions.md
      ├─ 03-test-cases.md
      └─ 04-review-tc.md
```

## Cách review case study

1. Đọc `artifacts/00-features.md` để xem toàn bộ feature của module.
2. Chọn một feature trong thư mục `features/`.
3. Đọc `srs-slice.md` để hiểu phần SRS liên quan đến feature đó.
4. Đọc lần lượt `01-diem-mo-ho.md`, `02-test-conditions.md`, `03-test-cases.md`, `04-review-tc.md`.
5. Mở `RTM.md` của feature để kiểm tra requirement, condition và test case có nối với nhau không.
6. Xem [execution-readiness.md](execution-readiness.md) để biết test case nào đã đủ rõ để chạy.

## Danh sách feature

| Feature Code | Tên feature | Thư mục | Conditions | Test cases | Trạng thái |
|---|---|---|---:|---:|---|
| F01-A | Màn hình đăng nhập | [features/F01-A-man-hinh-dang-nhap](features/F01-A-man-hinh-dang-nhap) | 19 | 47 | Done |
| F01-B | Yêu cầu đặt lại mật khẩu | [features/F01-B-yeu-cau-dat-lai-mat-khau](features/F01-B-yeu-cau-dat-lai-mat-khau) | 11 | 28 | Done |
| F01-C | Đặt mật khẩu mới từ link email | [features/F01-C-dat-mat-khau-moi-tu-link-email](features/F01-C-dat-mat-khau-moi-tu-link-email) | 11 | 28 | Done |
| F01-D | Đăng xuất | [features/F01-D-dang-xuat](features/F01-D-dang-xuat) | 5 | 18 | Done |
| F01-E | Danh sách người dùng | [features/F01-E-danh-sach-nguoi-dung](features/F01-E-danh-sach-nguoi-dung) | 17 | 36 | Done |
| F01-F | Tạo người dùng mới | [features/F01-F-tao-nguoi-dung-moi](features/F01-F-tao-nguoi-dung-moi) | 20 | 40 | Done |
| F01-G | Chỉnh sửa người dùng | [features/F01-G-chinh-sua-nguoi-dung](features/F01-G-chinh-sua-nguoi-dung) | 16 | 37 | Done |
| F01-H | Xóa người dùng | [features/F01-H-xoa-nguoi-dung](features/F01-H-xoa-nguoi-dung) | 7 | 16 | Done |
| F01-I | Danh sách vai trò | [features/F01-I-danh-sach-vai-tro](features/F01-I-danh-sach-vai-tro) | 11 | 18 | Done |
| F01-J | Tạo / Chỉnh sửa vai trò và ACL | [features/F01-J-tao-chinh-sua-vai-tro-va-acl](features/F01-J-tao-chinh-sua-vai-tro-va-acl) | 19 | 46 | Done |
| F01-K | Xóa vai trò | [features/F01-K-xoa-vai-tro](features/F01-K-xoa-vai-tro) | 8 | 17 | Fix applied |
| F01-L | Hồ sơ cá nhân | [features/F01-L-ho-so-ca-nhan](features/F01-L-ho-so-ca-nhan) | 13 | 34 | Fix applied |
| F01-M | Tùy chỉnh Sidebar | [features/F01-M-tuy-chinh-sidebar](features/F01-M-tuy-chinh-sidebar) | 16 | 38 | Fix applied |
| F01-N | Đổi ngôn ngữ giao diện | [features/F01-N-doi-ngon-ngu-giao-dien](features/F01-N-doi-ngon-ngu-giao-dien) | 4 | 16 | Done |
| | **Tổng** | | **177** | **419** | |

## Kết quả review

- 14/14 feature đã có đủ tài liệu từ phân tích yêu cầu đến review test case.
- 3 feature có finding mức HIGH và đã được sửa rồi review lại: F01-K, F01-L, F01-M.
- 43 open question vẫn được giữ lại để thể hiện các điểm cần BA/Product xác nhận.
- 362/419 test case đã đủ rõ để có thể chạy thủ công.
- 57/419 test case đang chờ làm rõ thêm yêu cầu hoặc expected result.

Trong bảng feature, `Done` nghĩa là feature đã có đủ artifact và đã được review trong phạm vi case study. Các test case `Pending` và open question vẫn được giữ lại có chủ đích để thể hiện requirement gap, không có nghĩa là phần review bị bỏ dở.

## Ghi chú

- Các file trong `features/` là phần quan trọng nhất của case study vì chúng cho thấy cách đi từ requirement đến test case.
- Một số metadata trong `inventory.json`, `RTM-index.md` hoặc `feature.json` có thể còn đường dẫn từ lúc tạo tài liệu. Các đường dẫn này là metadata generated, không phải link điều hướng chính cho người đọc.
- Open question không bị xóa vì chúng là bằng chứng cho việc requirement còn thiếu hoặc chưa đủ rõ.


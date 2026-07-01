# Tóm tắt mức sẵn sàng thực thi test - F01-auth

## Tóm tắt

File này tách các test case đã đủ rõ để chạy manual khỏi các test case còn cần BA/Product làm rõ thêm.

Các test case pending không bị xem là thiếu sót. Chúng được giữ lại để thể hiện requirement gap và giúp người review biết phần nào chưa nên tự giả định.

| Chỉ số | Số lượng |
|---|---:|
| Tổng test cases | 419 |
| Sẵn sàng thực thi | 362 |
| Chờ BA/Product làm rõ | 57 |
| Ngoài phạm vi V1 | 0 |

## Theo từng feature

| Feature | Tổng test cases | Sẵn sàng thực thi | Chờ BA/Product làm rõ | Ngoài phạm vi V1 |
|---|---:|---:|---:|---:|
| F01-A - Màn hình đăng nhập | 47 | 36 | 11 | 0 |
| F01-B - Yêu cầu đặt lại mật khẩu | 28 | 21 | 7 | 0 |
| F01-C - Đặt mật khẩu mới từ link email | 28 | 27 | 1 | 0 |
| F01-D - Đăng xuất | 18 | 17 | 1 | 0 |
| F01-E - Danh sách người dùng | 36 | 34 | 2 | 0 |
| F01-F - Tạo người dùng mới | 40 | 38 | 2 | 0 |
| F01-G - Chỉnh sửa người dùng | 37 | 33 | 4 | 0 |
| F01-H - Xóa người dùng | 16 | 13 | 3 | 0 |
| F01-I - Danh sách vai trò | 18 | 14 | 4 | 0 |
| F01-J - Tạo / Chỉnh sửa vai trò và ACL | 46 | 36 | 10 | 0 |
| F01-K - Xóa vai trò | 17 | 16 | 1 | 0 |
| F01-L - Hồ sơ cá nhân | 34 | 32 | 2 | 0 |
| F01-M - Tùy chỉnh Sidebar | 38 | 30 | 8 | 0 |
| F01-N - Đổi ngôn ngữ giao diện | 16 | 15 | 1 | 0 |
| **Tổng** | **419** | **362** | **57** | **0** |

## Cách hiểu

- **Sẵn sàng thực thi**: test case đã có đủ precondition, step, expected result hoặc test data để tester có thể chạy manual.
- **Chờ BA/Product làm rõ**: test case còn bị chặn bởi rule nghiệp vụ, quyền hạn, ngưỡng chấp nhận, expected result hoặc hành vi UI/API chưa rõ.
- **Ngoài phạm vi V1**: test case được loại khỏi phạm vi release hiện tại.

## Ghi chú

Các test case pending nên được giữ lại để đảm bảo truy vết. Chỉ nên xóa hoặc chuyển trạng thái khi BA/Product xác nhận requirement tương ứng không còn thuộc phạm vi.

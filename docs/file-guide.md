# File Guide — Ý nghĩa các file đầu ra

Tài liệu này giải thích ngắn gọn từng file trong case study dùng để làm gì. Tôi giữ tên file theo format cố định để dễ đọc theo thứ tự.

## File cấp module

### `00-features.md`

Danh sách các feature được tách từ SRS.

File này giúp kiểm tra module có bao nhiêu phần cần test và mỗi feature thuộc phạm vi nào.

### `inventory.json`

Danh sách feature ở dạng JSON.

File này không phải file chính để đọc thủ công, nhưng hữu ích khi cần kiểm tra đường dẫn, mã feature hoặc slug.

### `RTM-index.md`

Bảng tổng hợp traceability và tiến độ của toàn module.

Khi muốn xem feature nào đã có test case, feature nào còn open question, tôi dùng file này.

### `shared-context.md`

Các rule hoặc thông tin chung áp dụng cho nhiều feature trong module.

Ví dụ: thuật ngữ chung, rule về tài khoản, rule về phân quyền hoặc hành vi chung của hệ thống.

## File cấp feature

Mỗi feature nằm trong một thư mục riêng dưới `features/`.

### `feature.json`

Thông tin cơ bản của feature như code, tên, slug và một số metadata.

Đây là file hỗ trợ, không phải file chính để review nội dung QA.

### `srs-slice.md`

Phần SRS liên quan trực tiếp đến feature.

Đọc file này trước để hiểu feature đang yêu cầu gì.

### `01-diem-mo-ho.md`

Các điểm yêu cầu chưa rõ, thiếu rule hoặc cần BA/Product xác nhận.

File này giúp tách phần “chưa biết chắc” ra khỏi phần có thể viết test case ngay.

### `02-test-conditions.md`

Danh sách điều kiện kiểm thử.

Đây là bước trung gian giữa requirement và test case. Nó giúp kiểm tra coverage trước khi viết step chi tiết.

### `03-test-cases.md`

Danh sách test case manual được AI hỗ trợ tạo nháp và được rà soát lại.

Mỗi test case có mục tiêu, precondition, steps, expected result, test data và link về requirement/condition. Một số nội dung chi tiết giữ format generated để bảo toàn trace ID và dễ so sánh sau review.

### `04-review-tc.md`

Kết quả review test case.

File này ghi lại finding, mức độ ảnh hưởng và đề xuất sửa nếu test case chưa đủ rõ hoặc chưa cover đúng.

### `RTM.md`

Bảng truy vết của feature.

File này nối requirement, condition và test case lại với nhau để người review biết mỗi test case đến từ đâu.

## Nên đọc theo thứ tự nào?

Với một feature cụ thể, tôi đọc theo thứ tự:

```text
srs-slice.md
→ 01-diem-mo-ho.md
→ 02-test-conditions.md
→ 03-test-cases.md
→ 04-review-tc.md
→ RTM.md
```

Nếu chỉ muốn xem tổng quan toàn module, đọc:

```text
00-features.md
→ RTM-index.md
→ execution-readiness.md
```


# Repo Organization — Cách tôi sắp xếp tài liệu

File này giải thích cách tôi tổ chức repo để người khác có thể đọc case study mà không bị lạc giữa nhiều file.

## 1. README chỉ giữ phần tổng quan

README ở root chỉ trả lời các câu hỏi nhanh:

- repo này là gì;
- case study nói về module nào;
- số liệu chính là gì;
- nên đọc file nào trước.

Các phần chi tiết hơn được tách sang thư mục `docs/` hoặc `case-studies/F01-auth/`.

## 2. Mỗi feature có một thư mục riêng

Trong `case-studies/F01-auth/features/`, mỗi feature có đủ bộ file:

- `srs-slice.md`
- `01-diem-mo-ho.md`
- `02-test-conditions.md`
- `03-test-cases.md`
- `04-review-tc.md`
- `RTM.md`

Cách này giúp review từng feature độc lập. Khi đọc feature đăng nhập, người review không cần mở sang feature vai trò hoặc sidebar.

## 3. File tổng hợp nằm ở `artifacts/`

Các file trong `artifacts/` dùng để nhìn toàn module:

- `00-features.md`: danh sách feature.
- `RTM-index.md`: trạng thái và traceability tổng hợp.
- `shared-context.md`: rule chung.
- `inventory.json`: danh sách feature ở dạng JSON.

Nếu chỉ muốn hiểu toàn cảnh, đọc `README.md`, `00-features.md` và `RTM-index.md` là đủ.

## 4. Traceability được giữ xuyên suốt

Mỗi test case có ID riêng và được nối về condition, requirement. Mục tiêu là để người review có thể hỏi:

> Test case này được viết vì requirement nào?

Và repo có thể trả lời bằng RTM, thay vì chỉ có một danh sách test case rời rạc.

## 5. Giữ lại câu hỏi chưa rõ

Một số requirement chưa đủ rõ để viết expected result chắc chắn. Với các case đó, tôi giữ lại trạng thái pending thay vì tự đoán.

Điều này làm repo nhìn “chưa đóng hết”, nhưng đúng với thực tế QA/BA hơn: không phải requirement nào cũng đủ rõ ngay từ đầu.


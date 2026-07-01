# AGENTS.md

Ghi chú nhanh cho người hoặc công cụ hỗ trợ chỉnh repo này.

## Nên đọc theo thứ tự

1. `README.md`
2. `docs/methodology.md`
3. `docs/file-guide.md`
4. `case-studies/F01-auth/README.md`

## Quy tắc khi chỉnh nội dung

- Không suy diễn hành vi của feature này từ feature khác.
- Không sửa hàng loạt test case nếu yêu cầu chỉ là polish README hoặc docs.
- Giữ nguyên trace ID, condition ID, test case ID và link RTM.
- Nếu sửa đường dẫn trong README, kiểm tra link có tồn tại thật.
- Với các file trong `features/`, ưu tiên giữ nguyên nội dung vì đó là bằng chứng chính của case study.

## Một thư mục feature thường có

- `feature.json`
- `srs-slice.md`
- `RTM.md`
- `01-diem-mo-ho.md`
- `02-test-conditions.md`
- `03-test-cases.md`
- `04-review-tc.md`

## Ý nghĩa các bước

- Bước 1: phân tích điểm mơ hồ của requirement.
- Bước 2: tạo điều kiện kiểm thử.
- Bước 3: sinh nháp và rà soát test case manual.
- Bước 4: review test case và ghi finding.

# Traceability — Cách nối requirement với test case

Traceability giúp trả lời một câu hỏi rất thực tế:

> Test case này đang kiểm tra requirement nào?

Trong case study này, tôi dùng RTM để nối requirement, điểm mơ hồ, test condition và test case lại với nhau.

## Luồng truy vết

```text
SRS
→ srs-slice.md
→ 01-diem-mo-ho.md
→ 02-test-conditions.md
→ 03-test-cases.md
→ 04-review-tc.md
→ RTM.md
→ RTM-index.md
```

Ý nghĩa từng bước:

- `srs-slice.md`: phần yêu cầu gốc của feature.
- `01-diem-mo-ho.md`: các điểm chưa rõ hoặc cần hỏi lại.
- `02-test-conditions.md`: các tình huống cần kiểm thử.
- `03-test-cases.md`: test case manual được AI hỗ trợ tạo nháp và được rà soát lại.
- `04-review-tc.md`: kết quả review test case.
- `RTM.md`: truy vết trong phạm vi một feature.
- `RTM-index.md`: truy vết tổng hợp toàn module.

## Quy ước ID

### Test condition

```text
COND-<MODULE>-<FEATURE_CODE_NO_DASH>-NNN
```

Ví dụ:

```text
COND-F01-auth-F01A-001
```

### Test case

```text
TC-<MODULE>-<FEATURE_CODE_NO_DASH>-<TYPE>-NNN
```

Ví dụ:

```text
TC-F01-auth-F01A-FUNC-001
TC-F01-auth-F01A-UI-001
```

## Ví dụ trong RTM

```text
| Req ID        | Requirement                   | Conditions                         | Test Cases                         | Status |
|---------------|-------------------------------|------------------------------------|------------------------------------|--------|
| REQ-F01-A-001 | Đăng nhập bằng email/password | COND-F01-auth-F01A-001             | TC-F01-auth-F01A-FUNC-001          | Done   |
```

## Nguyên tắc tôi giữ

- Mỗi test case nên trace được về ít nhất một condition hoặc requirement.
- Không đổi ID sau khi đã dùng trong RTM.
- Nếu requirement chưa rõ, giữ trạng thái pending thay vì tự đoán expected result.
- RTM không chỉ để “cho đủ tài liệu”, mà để người review kiểm tra coverage nhanh hơn.


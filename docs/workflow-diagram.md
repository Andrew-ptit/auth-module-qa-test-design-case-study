# Workflow Diagram — Từ SRS đến test case

Sơ đồ này tóm tắt cách tôi đi từ SRS gốc đến test case manual đã được AI hỗ trợ tạo nháp và được review lại.

## Sơ đồ

```mermaid
flowchart LR
    SRS["SRS gốc"]
    FEATURES["00-features.md<br/>Danh sách feature"]
    PREP["Cắt SRS theo feature"]

    SRS --> FEATURES
    FEATURES --> PREP

    subgraph COMMON["File cấp module"]
        SHARED["shared-context.md"]
        RTMIDX["RTM-index.md"]
        INV["inventory.json"]
    end

    subgraph FEATURE["File của từng feature"]
        SLICE["srs-slice.md"]
        RTM["RTM.md"]
    end

    PREP --> COMMON
    PREP --> FEATURE

    subgraph STEPS["Các bước xử lý một feature"]
        S1["Bước 1<br/>Phân tích điểm mơ hồ"] --> O1["01-diem-mo-ho.md"]
        O1 --> S2["Bước 2<br/>Thiết kế test condition"]
        S2 --> O2["02-test-conditions.md"]
        O2 --> S3["Bước 3<br/>Sinh nháp + rà soát test case"]
        S3 --> O3["03-test-cases.md"]
        O3 --> S4["Bước 4<br/>Review test case"]
        S4 --> O4["04-review-tc.md"]
    end

    FEATURE --> S1
    SHARED -.-> S1
    RTMIDX -.-> S4

    O4 -->|"Có finding HIGH"| FIX["Sửa test case"]
    FIX --> S4
```

## Cách đọc sơ đồ

- SRS gốc được tách thành danh sách feature trước.
- Mỗi feature có một `srs-slice.md` riêng để tránh đọc lan sang phần không liên quan.
- Sau khi có test case nháp, tôi review lại và ghi finding vào `04-review-tc.md`.
- Nếu có finding mức HIGH, test case được sửa rồi review lại.

## Các bước chi tiết

### Bước 1: Phân tích điểm mơ hồ

Input: `srs-slice.md`, `shared-context.md`  
Output: `01-diem-mo-ho.md`

Mục tiêu là ghi lại những yêu cầu chưa rõ trước khi viết test case.

### Bước 2: Thiết kế điều kiện kiểm thử

Input: `srs-slice.md`, `01-diem-mo-ho.md`  
Output: `02-test-conditions.md`

Mục tiêu là liệt kê các tình huống cần test: positive, negative, edge case, permission, validation.

### Bước 3: Sinh nháp và rà soát test case

Input: `02-test-conditions.md`, `srs-slice.md`  
Output: `03-test-cases.md`

Mục tiêu là dùng AI hỗ trợ tạo nháp test case manual, rồi rà lại để đủ precondition, step, expected result và test data.

### Bước 4: Review test case

Input: `03-test-cases.md`  
Output: `04-review-tc.md`

Mục tiêu là kiểm tra test case có rõ, đủ coverage và trace được về requirement không.

## Ghi chú

GitHub có thể render Mermaid trực tiếp trong Markdown preview.


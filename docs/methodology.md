# Methodology — Cách tôi đi từ SRS đến test case

Tài liệu này mô tả cách tôi xử lý SRS trước khi chốt test case manual. Tôi cố tình chia nhỏ quy trình để tránh viết test case dựa trên cảm tính hoặc giả định ngầm. AI Harness Engineer được dùng để hỗ trợ tạo nháp và rà soát, còn người manual QA/BA vẫn chịu trách nhiệm kiểm tra nghiệp vụ, expected result và quyết định phần nào cần hỏi lại BA/Product.

## Tổng quan

Quy trình gồm 5 phần chính:

1. Tách SRS thành các feature nhỏ.
2. Cắt riêng phần SRS liên quan đến từng feature.
3. Ghi lại các điểm mơ hồ hoặc thiếu thông tin.
4. Thiết kế điều kiện kiểm thử.
5. Sinh nháp, chỉnh sửa và review test case manual.

Điểm quan trọng là mỗi bước đều tạo ra một file riêng. Nhờ vậy người review có thể nhìn lại được vì sao một test case được viết ra.

## Bước 0: Tách feature

Bước này dùng khi SRS còn dài hoặc nhiều chức năng đang trộn với nhau.

Output chính:

- `artifacts/00-features.md`: danh sách feature của module.
- `artifacts/inventory.json`: thông tin feature ở dạng JSON để dễ tra cứu.

Mục tiêu của bước này là trả lời câu hỏi: module này gồm những phần nào cần test?

## Bước chuẩn bị: Cắt SRS theo từng feature

Sau khi có danh sách feature, tôi cắt SRS thành từng phần nhỏ hơn.

Output chính:

- `features/<feature>/srs-slice.md`: phần SRS riêng của feature.
- `features/<feature>/RTM.md`: bảng traceability của feature.
- `artifacts/shared-context.md`: các rule chung áp dụng cho toàn module.
- `artifacts/RTM-index.md`: bảng theo dõi tổng hợp.

Việc cắt SRS giúp mỗi feature có phạm vi rõ hơn. Khi review feature A, tôi không phải đọc lại toàn bộ SRS hoặc bị nhiễu bởi feature khác.

## Bước 1: Phân tích điểm mơ hồ

Input:

- `srs-slice.md`
- `shared-context.md`

Output:

- `01-diem-mo-ho.md`

Ở bước này tôi tìm các điểm như:

- yêu cầu chưa nói rõ expected result;
- thiếu rule nghiệp vụ;
- chưa rõ quyền của từng vai trò;
- thiếu trạng thái lỗi;
- có thể có mâu thuẫn giữa các câu trong SRS.

Nếu có chỗ chưa rõ, tôi ghi lại thay vì tự đoán. Đây là phần tôi thấy quan trọng nhất với vai trò BA/QA junior, vì test case tốt bắt đầu từ requirement rõ.

## Bước 2: Thiết kế điều kiện kiểm thử

Input:

- `srs-slice.md`
- `01-diem-mo-ho.md`

Output:

- `02-test-conditions.md`

Ở bước này tôi chưa viết step chi tiết ngay. Trước tiên tôi liệt kê các tình huống cần kiểm thử, ví dụ:

- trường hợp hợp lệ;
- trường hợp không hợp lệ;
- boundary value;
- phân quyền;
- trạng thái dữ liệu;
- lỗi UI hoặc lỗi validation.

Cách làm này giúp kiểm tra coverage dễ hơn trước khi đi vào test case dài.

## Bước 3: Sinh nháp và rà soát test case manual

Input:

- `02-test-conditions.md`
- `srs-slice.md`

Output:

- `03-test-cases.md`

AI Harness Engineer hỗ trợ sinh nháp test case từ test condition và SRS slice. Sau đó tôi đọc lại, chỉnh wording, bỏ case trùng, đánh dấu case còn thiếu thông tin và kiểm tra expected result có đủ quan sát được không.

Mỗi test case cố gắng có đủ:

- mục tiêu kiểm thử;
- priority;
- precondition;
- test steps;
- expected result;
- test data nếu cần;
- requirement và condition liên quan.

Tôi tránh viết expected result kiểu chung chung như “hệ thống hoạt động đúng”. Nếu có thể quan sát được trên UI hoặc dữ liệu, tôi ghi rõ điều đó.

## Bước 4: Review test case

Input:

- `03-test-cases.md`

Output:

- `04-review-tc.md`

Khi review, tôi kiểm tra:

- test case có cover hết condition chưa;
- step có đủ rõ để người khác chạy không;
- expected result có quan sát được không;
- có test case nào trùng hoặc mâu thuẫn không;
- traceability về requirement có đủ không.

Finding được chia theo mức HIGH, MEDIUM, LOW. Với finding HIGH, tôi sửa lại test case rồi review lại.

## Vì sao không viết test case ngay?

Nếu viết test case ngay từ SRS, tôi dễ bỏ qua điểm mơ hồ. Khi đó test case nhìn có vẻ đầy đủ nhưng thật ra đang dựa trên giả định.

Quy trình này giúp tôi:

- thấy requirement gap sớm hơn;
- dễ trao đổi lại với BA/Product hơn;
- viết test case có căn cứ hơn;
- chứng minh coverage bằng RTM.

## Quy ước ID

- Condition ID: `COND-F01-auth-<FEATURE_CODE_NO_DASH>-NNN`
- Test case ID: `TC-F01-auth-<FEATURE_CODE_NO_DASH>-<TYPE>-NNN`

Ví dụ:

```text
COND-F01-auth-F01A-001
TC-F01-auth-F01A-FUNC-001
```

ID được giữ ổn định để các link trong RTM không bị gãy.

## Các chỉ số tôi theo dõi

- Tổng số feature
- Tổng số test condition
- Tổng số test case
- Số test case sẵn sàng chạy
- Số test case còn chờ BA/Product làm rõ
- Số open question còn lại

Các chỉ số này không dùng để “làm đẹp” repo, mà để người review hiểu case study đang ở trạng thái nào.


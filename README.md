# QA/BA Test Design Case Study — Authentication & Authorization Module

Đây là một repo portfolio cá nhân về cách phân tích SRS và thiết kế test case manual cho module **Authentication & Authorization**, với AI Harness Engineer hỗ trợ tạo nháp và review artifact.

Mục tiêu của repo là cho thấy cách tôi đọc yêu cầu, tách chức năng, tìm điểm chưa rõ, thiết kế điều kiện kiểm thử, dùng AI để hỗ trợ sinh nháp test case, rồi review lại bằng tư duy manual QA/BA và nối mọi thứ bằng RTM để dễ truy vết.

## Open Mercato là gì?

Open Mercato là một nền tảng mã nguồn mở dùng để xây dựng các hệ thống quản trị doanh nghiệp như CRM, ERP và commerce back office. Có thể hiểu đơn giản đây là phần mềm nội bộ để doanh nghiệp quản lý khách hàng, đơn hàng, sản phẩm, vai trò người dùng, phân quyền và các luồng vận hành khác.

Case study này không kiểm thử toàn bộ Open Mercato. Phạm vi chỉ tập trung vào module **Authentication & Authorization**, tức nhóm chức năng nền tảng giúp người dùng nội bộ đăng nhập, đăng xuất, đặt lại mật khẩu, quản lý tài khoản, quản lý vai trò và kiểm soát quyền truy cập trong hệ thống.

Với góc nhìn QA/BA, đây là một module quan trọng vì nếu xác thực hoặc phân quyền sai, người dùng có thể không vào được hệ thống, thấy dữ liệu không đúng quyền, hoặc thực hiện thao tác quản trị mà họ không được phép làm. Vì vậy các test case trong repo này tập trung vào luồng đăng nhập, bảo mật tài khoản, quản trị user/role, ACL, hồ sơ cá nhân và một số tùy chỉnh giao diện liên quan đến trải nghiệm người dùng sau khi đăng nhập.

## Repo này có gì?

- Một case study hoàn chỉnh cho module `F01-auth`
- SRS gốc ở dạng Markdown và Word
- Danh sách feature được tách từ SRS
- Phân tích điểm mơ hồ của từng feature
- Điều kiện kiểm thử và test case manual được AI hỗ trợ tạo nháp
- Review findings cho test case
- RTM để truy vết từ requirement đến test case
- Tóm tắt test case nào đã sẵn sàng chạy, test case nào còn chờ BA/Product làm rõ

## Vì sao tôi làm repo này?

Khi đọc một SRS dài, nếu nhảy thẳng vào viết test case thì rất dễ bị:

- bỏ sót requirement;
- hiểu sai những chỗ yêu cầu chưa rõ;
- viết test case dựa trên giả định;
- khó chứng minh test case đang cover requirement nào.

Vì vậy tôi chia việc thành từng bước nhỏ hơn. Trước khi viết test case, tôi tách feature, ghi lại điểm mơ hồ và thiết kế điều kiện kiểm thử trước. Cách này chậm hơn một chút ở đầu, nhưng dễ review và dễ kiểm soát hơn.

## AI Harness Engineer hỗ trợ manual QA như thế nào?

Repo này không đi theo hướng manual 100% từ đầu đến cuối. Tôi dùng AI Harness Engineer như một trợ lý hỗ trợ người manual QA/BA trong các việc tốn nhiều thời gian nhưng vẫn cần kiểm soát chặt:

- đọc SRS và tách module thành các feature nhỏ hơn;
- cắt phần SRS liên quan cho từng feature để tránh đọc lẫn phạm vi;
- gợi ý điểm mơ hồ, thiếu rule hoặc thiếu expected result;
- sinh nháp test condition và test case manual từ requirement;
- tạo RTM để nối requirement, condition và test case;
- review lại test case để tìm lỗi coverage, bước test chưa rõ hoặc expected result còn dựa trên giả định.

Vai trò của người manual QA/BA vẫn là phần quyết định: đọc lại requirement, kiểm tra AI có hiểu đúng nghiệp vụ không, sửa wording, loại bỏ test case trùng, đánh dấu những case chưa đủ thông tin và ghi open question cho BA/Product. Nói cách khác, AI giúp tăng tốc phần phân tích và tạo nháp, còn người manual giữ vai trò kiểm soát chất lượng, nghiệp vụ và tính hợp lý của test case.

## Cách tôi làm

![Workflow từ SRS đến test case](workflow-harness-engineer.png)

```text
Bước 0   — Tách feature từ SRS                 → 00-features.md
Chuẩn bị — Cắt SRS thành phần nhỏ theo feature → srs-slice.md, RTM.md
Bước 1   — Phân tích điểm mơ hồ                → 01-diem-mo-ho.md
Bước 2   — Thiết kế điều kiện kiểm thử         → 02-test-conditions.md
Bước 3   — Sinh nháp và rà soát test case       → 03-test-cases.md
Bước 4   — Review test case                    → 04-review-tc.md
Sửa lỗi  — Sửa finding mức HIGH nếu có         → chạy review lại
```

Mỗi feature có một thư mục riêng. Khi review một feature, người đọc có thể đi theo thứ tự từ SRS slice đến test case và RTM.

## Cấu trúc repository

```text
auth-module-qa-test-design-case-study/
├─ README.md
├─ AGENTS.md
├─ .gitignore
│
├─ docs/
│  ├─ methodology.md
│  ├─ workflow-diagram.md
│  ├─ repo-organization.md
│  ├─ file-guide.md
│  └─ traceability.md
│
└─ case-studies/
   └─ F01-auth/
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

## Case study: F01-auth

`F01-auth` là module xác thực và phân quyền, gồm đăng nhập, đặt lại mật khẩu, quản lý người dùng, quản lý vai trò, ACL, hồ sơ cá nhân và một số tùy chỉnh giao diện.

| Chỉ số | Giá trị |
|---|---:|
| Features | 14 |
| Test conditions | 177 |
| Test cases | 419 |
| Test cases sẵn sàng chạy | 362 |
| Test cases chờ BA/Product làm rõ | 57 |
| Features đã review | 14 / 14 |
| Open questions còn giữ lại | 43 |

Chi tiết nằm ở [case-studies/F01-auth/README.md](case-studies/F01-auth/README.md).

## Cách đọc nhanh

1. Đọc [case-studies/F01-auth/README.md](case-studies/F01-auth/README.md) để nắm phạm vi module.
2. Mở [artifacts/00-features.md](case-studies/F01-auth/artifacts/00-features.md) để xem danh sách feature.
3. Chọn một feature trong thư mục `features/`.
4. Đọc theo thứ tự: `srs-slice.md` → `01-diem-mo-ho.md` → `02-test-conditions.md` → `03-test-cases.md` → `04-review-tc.md`.
5. Dùng `RTM.md` để kiểm tra test case đang trace về requirement nào.

## Tài liệu hỗ trợ

- [Methodology](docs/methodology.md): mô tả các bước tôi dùng để đi từ SRS đến test case.
- [Workflow diagram](docs/workflow-diagram.md): sơ đồ luồng làm việc.
- [File guide](docs/file-guide.md): giải thích ý nghĩa từng file đầu ra.
- [Traceability](docs/traceability.md): cách đặt ID và nối requirement với test case.
- [Repo organization](docs/repo-organization.md): cách tôi tổ chức repo để dễ đọc và dễ review.

## Giới hạn

- Repo này là portfolio case study, không phải một công cụ tự động chạy test.
- Artifact chính viết bằng tiếng Việt vì SRS nguồn bằng tiếng Việt.
- Một số test case chi tiết giữ tiếng Việt không dấu và format generated để bảo toàn ID, bảng traceability và khả năng so sánh sau review.
- Một số file JSON hoặc RTM có thể còn đường dẫn metadata từ quá trình tạo tài liệu. Các đường dẫn này được giữ lại để không làm đứt truy vết.
- Một số test case đang để trạng thái chờ BA/Product làm rõ. Đây là phần có chủ đích để thể hiện requirement gap, không phải phần bị bỏ sót.

## Hướng phát triển tiếp

- Thêm case study cho module khác.
- Viết thêm bản tóm tắt tiếng Anh ngắn gọn cho CV/LinkedIn.
- Chuẩn hóa dần các metadata path sang đường dẫn tương đối trong repo.


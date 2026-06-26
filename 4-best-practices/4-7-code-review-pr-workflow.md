# 4.7 Code review và PR workflow

Hãy hình dung một diff sửa refresh token. Code gọn, tên biến rõ, regression test mới đã pass. Nhìn lướt qua, đây là kiểu PR rất dễ nhận một lời nhận xét “LGTM”.

Nhưng một diff có thể đúng với test hiện có mà vẫn log ra token khi upstream ném lỗi. Nó có thể xử lý access token hết hạn nhưng bỏ quên refresh token hết hạn. Nó cũng có thể âm thầm thay đổi cách rotate session mà PR summary không nhắc tới.

Đó là lý do Claude hữu ích nhất trong code review khi đóng vai **reviewer phụ**, không phải người cấp phép merge. Claude có thể đọc diff nhiều lần theo các góc nhìn khác nhau, tìm phần thiếu test và chuẩn bị bằng chứng. Người review vẫn phải đánh giá các finding, hiểu tác động hệ thống và chịu trách nhiệm cho quyết định cuối cùng.

## Một workflow review có điểm dừng

```mermaid
flowchart TD
  A[Đã có diff] --> B[Claude đọc diff]
  B --> C[Báo findings, không sửa file]
  C --> D[Người quyết định sửa gì]
  D --> E[Chạy verification]
  E --> F[Claude viết PR summary]
  F --> G[Reviewer người đọc diff + evidence]
```

Điểm đáng chú ý nằm giữa “báo findings” và “sửa”. Nếu Claude vừa review vừa tự thay đổi code, diff sẽ tiếp tục chuyển động trước khi người dùng kịp đánh giá phát hiện đó có đúng hoặc đáng sửa hay không.

Một review dễ kiểm soát hơn khi diễn ra theo ba lượt:

1. Claude chỉ đọc và báo finding.
2. Người dùng quyết định finding nào cần xử lý.
3. Sau khi sửa và verify, Claude chuẩn bị PR summary.

Workflow này không làm reviewer người bớt quan trọng. Nó giúp reviewer bước vào PR với danh sách điểm cần chú ý và bằng chứng đã được tổ chức tốt hơn.

## Lượt đầu: review diff, không viết lại diff

Bắt đầu bằng một prompt đủ cụ thể để Claude không biến review thành một bản tóm tắt chung chung:

```text
Review diff hiện tại theo:
- Có đúng yêu cầu không.
- Có thay đổi ngoài phạm vi không.
- Test nào thiếu.
- Rủi ro bảo mật hoặc dữ liệu.
- Dependency/cấu hình mới.
- Tác động vận hành.

Chỉ báo cáo findings, không sửa file.
Sắp xếp findings theo mức nghiêm trọng.
Dẫn file liên quan nếu có.
```

Với PR refresh token, cần thêm context về khu vực nhạy cảm:

```text
Diff này sửa refresh token.
Hãy review như security reviewer:
- session fixation
- token reuse
- logging lộ token
- refresh token hết hạn
- test thiếu cho expired access token

Không sửa file.
```

Một đầu ra hữu ích không chỉ nói “cần thêm test”. Nó phải đủ cụ thể để người đọc kiểm tra lại:

```text
High: tests/auth/refresh.test.ts thiếu case refresh token hết hạn.
Medium: src/auth/refresh.ts log error object có thể chứa token nếu
upstream ném full payload.
Question: session rotation có bắt buộc sau refresh không?
```

Claude cũng nên phân biệt finding với câu hỏi. Nếu contract về session rotation chưa được tài liệu hóa, đó có thể là một quyết định cần người sở hữu hệ thống trả lời, không phải một bug mà Claude được tự sửa.

## Lượt hai: buộc PR tự chứng minh mình

Sau khi xử lý các finding hợp lệ, hãy yêu cầu một lượt phản biện khác. Mục tiêu không phải tìm thêm thật nhiều lỗi, mà kiểm tra xem tác giả có thể bảo vệ các quyết định chính bằng code và evidence hay không.

```text
Grill me on this PR.
Hãy đóng vai reviewer khó tính và hỏi các câu khiến tôi phải chứng minh:
- Vì sao thiết kế này đúng.
- Test nào bảo vệ behavior chính.
- Rủi ro rollback là gì.
- Có case biên nào bị bỏ sót không.

Không sửa file.
```

Với PR UI, các câu hỏi sẽ khác. Một filter Orders có thể cần kiểm tra empty state, loading state, query parameter, mobile layout và screenshot hoặc Playwright evidence. Review tốt luôn bám vào loại thay đổi, thay vì dùng một checklist duy nhất cho mọi diff.

## Lượt ba: viết PR summary từ bằng chứng thật

Chỉ nên viết PR summary sau khi diff ổn định và verification đã chạy. Nếu test chưa chạy hoặc bị fail, summary phải nói đúng như vậy; Claude không được suy luận “chắc là pass” từ nội dung code.

```md
## Summary

- Fixed refresh token renewal when access token expires after 30 minutes.
- Added regression test for expired access token with valid refresh token.

## Tests run

- `pnpm test --filter auth` pass
- `pnpm typecheck` pass

## Risk notes

- No public API changes.
- No dependency changes.
- Auth/session behavior touched; reviewer should focus on token expiry edge cases.

## AI assistance

Claude Code helped analyze the auth flow, draft the regression test, and
self-review the diff. Human reviewer remains responsible for final approval.
```

Mục `AI assistance` không cần xuất hiện trong mọi repo, nhưng nếu team có quy ước công khai mức độ dùng AI thì nên ghi ngắn gọn và cụ thể. Điều quan trọng hơn là `Tests run` và `Risk notes` phải phản ánh những gì thực sự đã xảy ra.

## Áp dụng ngay

Có thể dùng prompt sau khi một diff đã sẵn sàng:

```text
Hãy review diff hiện tại theo ba lượt.

Lượt 1 — Findings:
- kiểm tra correctness, scope, test, security, data, dependency và vận hành;
- sắp xếp theo mức nghiêm trọng;
- dẫn file liên quan;
- chỉ báo cáo, không sửa file.

Sau khi tôi quyết định và các finding được xử lý:

Lượt 2 — Verification review:
- đối chiếu diff với yêu cầu ban đầu;
- kiểm tra bằng chứng test/build/lint/screenshot;
- nêu phần chưa được kiểm chứng.

Lượt 3 — PR summary:
- Summary;
- Tests run;
- Risk notes;
- AI assistance nếu repo yêu cầu.
```

## Checklist mang theo

- Claude báo finding trước, không tự sửa trong cùng lượt review.
- Finding có mức nghiêm trọng, lý do và vị trí liên quan.
- Câu hỏi về contract được tách khỏi lỗi đã xác nhận.
- Diff đúng scope và không có dependency hoặc cấu hình ngoài ý muốn.
- Test liên quan đã chạy, hoặc lý do chưa chạy được ghi rõ.
- Không có secret, token hoặc dữ liệu nhạy cảm trong code và log.
- PR summary mô tả behavior trước/sau và vùng cần reviewer tập trung.
- Reviewer người đọc diff cùng evidence và quyết định merge.

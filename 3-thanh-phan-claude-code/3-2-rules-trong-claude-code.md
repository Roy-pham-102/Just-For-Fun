# 3.2 Rules trong Claude Code

Một `CLAUDE.md` ban đầu có thể rất gọn. Rồi repo lớn dần: frontend có convention riêng, API có error shape riêng, auth cần regression test, payment cần review bảo mật. Nếu tất cả tiếp tục được thêm vào file root, sổ tay onboarding sẽ biến thành một bức tường chỉ dẫn mà cả người lẫn agent đều dễ bỏ sót.

Rules là cách tách những chỉ dẫn đó thành các mảnh nhỏ theo chủ đề hoặc đường dẫn. Claude chỉ cần nhận đúng rule cho khu vực đang làm, thay vì mang toàn bộ luật của repo vào mọi task.

Điều cần nhớ là rules vẫn là **hướng dẫn trong context**. Chúng giúp Claude chọn cách làm đúng, nhưng không phải hàng rào kỹ thuật. Nếu một hành động phải bị chặn, hãy dùng permissions, sandbox hoặc hooks.

```mermaid
flowchart TD
  A[Claude đọc repo] --> B[CLAUDE.md: hướng dẫn chung]
  B --> C[.claude/rules: rule theo chủ đề hoặc đường dẫn]
  C --> D[Claude đề xuất plan và sửa code]
  D --> E{Cần chặn cứng?}
  E -->|Có| F[Permissions / hooks / sandbox]
  E -->|Không| G[Rules đủ để định hướng]
```

## Ví dụ cho một rule tốt xuất hiện đúng lúc

Giả sử Claude đang sửa `src/api/orders.ts`. Agent không cần đọc convention của React hay deployment. Nó cần biết request phải được validate, error response có shape nào và lệnh test API là gì.

Một path-specific rule có thể mang đúng context đó:

```md
---
paths:
  - "src/api/**/*.ts"
  - "tests/api/**/*.test.ts"
---

# API rules

- Validate request input before calling service logic.
- Return errors with the standard `{ code, message }` shape.
- Add or update API tests when behavior changes.
- Verify with `pnpm test --filter api`.
```

So với câu “hãy viết API cẩn thận”, rule này nói rõ behavior, phạm vi và bằng chứng cần có. Người review cũng có thể kiểm tra nó như một phần của repo.

## Khi nào nên tạo rule

Rules có giá trị khi một chỉ dẫn:

- Được nhắc lại trong nhiều task hoặc review.
- Chỉ áp dụng cho một domain như auth, payment hoặc frontend.
- Gắn với một nhóm đường dẫn cụ thể.
- Đang làm `CLAUDE.md` root trở nên quá dài.
- Có thể diễn đạt ngắn và kiểm chứng được.

Ngược lại, không nên tạo rule cho một yêu cầu chỉ dùng một lần; hãy viết thẳng vào prompt. Nếu nội dung là quy trình nhiều bước có tài liệu và đầu ra riêng, skill thường phù hợp hơn. Nếu mục tiêu là chặn `.env` hoặc deploy production, rule không đủ mạnh—hãy dùng permission/sandbox hoặc hook.

## Từ một rule mơ hồ đến một rule có ích

Chưa tốt:

```md
# Testing

Always test carefully.
```

Tốt hơn:

```md
# Auth testing

When changing `src/auth/**`:

- Add or update a regression test for the changed login/session behavior.
- Run `pnpm test --filter auth` before reporting done.
- Do not change session duration without product approval.
```

Phiên bản thứ hai cho Claude biết khi nào rule áp dụng, behavior nào cần bảo vệ và điều gì cần người có thẩm quyền quyết định.

## Khi `CLAUDE.md` đã quá tải

Hãy hình dung file root đã vượt 200 dòng và trộn lẫn frontend, backend, auth, payment cùng docs. Thay vì rút gọn bằng cách xóa ngẫu nhiên, có thể tách theo trách nhiệm:

```text
.claude/
  CLAUDE.md
  rules/
    testing.md
    security.md
    frontend/react.md
    backend/api.md
    auth-refresh-token.md
```

Giữ project overview, command chung và sensitive paths trong `CLAUDE.md`. Chuyển convention theo domain sang rules. Mỗi file rule nên có một chủ đề chính và tránh sao chép nội dung đã nằm ở nơi khác.

## Áp dụng ngay

```text
Hãy đọc CLAUDE.md hiện tại và đề xuất tách rules sang `.claude/rules/`.

Ưu tiên:
- rule theo domain hoặc đường dẫn;
- rule có command verify cụ thể;
- rule đang lặp lại giữa nhiều đoạn;
- câu chung chung không kiểm chứng được cần xóa.

Với mỗi rule đề xuất, nêu:
- tên file;
- phạm vi áp dụng;
- nội dung giữ lại;
- nội dung vẫn ở CLAUDE.md.

Chưa sửa file.
```

## Checklist mang theo

- Mỗi rule có một chủ đề và phạm vi rõ.
- Rule nói được behavior hoặc command verify cụ thể.
- Rules không mâu thuẫn hoặc sao chép `CLAUDE.md`.
- Rule không chứa secret, token hoặc dữ liệu khách hàng.
- Yêu cầu cần enforce đã được chuyển sang permission, sandbox hoặc hook phù hợp.
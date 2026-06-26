# 3.5 Skills

Một team có thể đã chuẩn hóa cách thêm REST API: URL dùng kebab-case, response dùng camelCase, pagination phải có cursor, error phải theo một shape chung. Nếu những quy tắc này chỉ nằm trong đầu reviewer, Claude sẽ phải được nhắc lại ở từng endpoint—và đôi lúc vẫn bỏ sót một phần.

Skill đóng gói phần kiến thức lặp lại đó thành một hướng dẫn có tên. Hãy nghĩ skill như một playbook nhỏ: nó nói khi nào nên được dùng, phạm vi là gì, điều gì phải kiểm tra và đầu ra nào cần có.

```mermaid
flowchart LR
  A[Task liên quan API] --> B{Có skill phù hợp?}
  B -->|Có| C[Claude nạp api-conventions]
  B -->|Không| D[Claude chỉ dựa vào prompt/repo]
  C --> E[Implement theo rule API]
  E --> F[Test + docs]
```

## Biến convention thành một playbook dùng lại

Một skill cho REST API có thể nằm ở `.claude/skills/api-conventions/SKILL.md`:

```md
---
name: api-conventions
description: Dùng khi thêm hoặc sửa REST API trong service nội bộ.
---

# API conventions

Khi thêm hoặc sửa endpoint:

1. URL dùng kebab-case: `/v1/order-items`, không dùng `/v1/orderItems`.
2. JSON response dùng camelCase.
3. List endpoint phải có `limit`, `cursor` và `nextCursor`.
4. Error response dùng shape:
   `{ "error": { "code": "...", "message": "..." } }`
5. Nếu đổi public contract, cập nhật OpenAPI spec và contract test.
6. Không thêm breaking change nếu prompt không yêu cầu rõ.

Đầu ra khi hoàn tất:
- Endpoint thay đổi.
- Test đã chạy.
- OpenAPI/contract test có cập nhật hay không.
```

Prompt cho task cụ thể vẫn cần mô tả mục tiêu:

```text
Hãy thêm endpoint GET /v1/order-items theo skill api-conventions.
Đọc endpoint list tương tự trong src/orders trước.
Thêm test cho pagination và error response.
```

Skill không thay thế prompt. Prompt nói việc cần làm hôm nay; skill mang theo kiến thức áp dụng cho nhiều task cùng loại.

## Khi nào một workflow xứng đáng thành skill

Skill phù hợp khi nội dung:

- Được dùng lại ở nhiều task hoặc workflow.
- Có phạm vi chuyên môn rõ như API, review, testing hoặc docs.
- Cần một checklist, tài liệu hoặc script hỗ trợ.
- Có đầu ra và cách kiểm chứng ổn định.
- Dài hoặc giàu ngữ cảnh hơn một rule nhỏ.

Không nên tạo skill cho một task duy nhất hoặc một lời nhắc một dòng. Nếu chỉ cần “chạy test auth khi sửa `src/auth/**`”, rule theo đường dẫn đơn giản hơn. Nếu cần một lệnh gọi nhanh với tham số, command có thể là điểm vào, còn command đó vẫn có thể sử dụng skill.

Với skill có side effect hoặc dễ bị gọi nhầm, có thể tắt auto invocation (tự động gọi) và chỉ cho chạy khi người dùng yêu cầu rõ.

## Áp dụng ngay

```text
Hãy đánh giá checklist sau có nên trở thành skill hay không: [dán checklist].

Kiểm tra:
- Nó có lặp lại ở nhiều task không?
- Phạm vi kích hoạt có mô tả rõ được không?
- Phần nào là rule, phần nào là workflow?
- Có đầu ra và verification cụ thể không?
- Có side effect cần tắt auto invocation không?

Nếu phù hợp, đề xuất cấu trúc SKILL.md tối giản. Chưa tạo file.
```

## Checklist mang theo

- Description nói rõ lúc nào skill nên được dùng.
- Skill có một domain hoặc loại công việc chính.
- Phạm vi, đầu ra và điều không được làm được ghi rõ.
- Verification là một phần của playbook, không phải ghi chú tùy chọn.
- Skill không sao chép nguyên nội dung của rules hoặc command.
- Side effect nhạy cảm chỉ chạy khi người dùng gọi rõ.

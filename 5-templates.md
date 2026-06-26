# 5. Template mẫu dùng ngay với Claude Code

Phần này là bộ mẫu thực hành để copy vào repo hoặc dùng trực tiếp trong phiên Claude Code. Mỗi template ưu tiên ngắn, rõ biến cần thay, có điều kiện dùng và checklist sau khi dùng.

Nguyên tắc: copy trước, customize sau. Đừng cố tạo template hoàn hảo ngay từ đầu; hãy dùng bản nhỏ, review kết quả, rồi cập nhật khi thấy lỗi lặp lại.

```mermaid
flowchart LR
  A[Chọn tình huống] --> B[Copy template]
  B --> C[Điền placeholder]
  C --> D[Claude thực hiện]
  D --> E[Verify]
  E --> F[Cập nhật template nếu cần]
```

## Mục lục phần 5

- [5.1 Prompt templates](./5-templates/5-1-prompt-templates.md)
- [5.2 `CLAUDE.md` template](./5-templates/5-2-claude-md-template.md)
- [5.3 Command templates](./5-templates/5-3-command-templates.md)
- [5.4 Skill templates](./5-templates/5-4-skill-templates.md)
- [5.5 Subagent templates](./5-templates/5-5-subagent-templates.md)
- [5.6 Hooks và permissions templates](./5-templates/5-6-hooks-permissions-templates.md)
- [5.7 MCP templates](./5-templates/5-7-mcp-templates.md)
- [5.8 PR và review templates](./5-templates/5-8-pr-review-templates.md)
- [5.9 Community resources: skills, workflows, MCP, hooks, subagents](./5-templates/5-9-community-resources.md)

## Chọn template theo tình huống

| Tình huống | Template nên dùng |
|---|---|
| Cần hỏi Claude phân tích code | Prompt research codepath |
| Cần sửa bug có test | Prompt bugfix + regression test |
| Cần chuẩn hóa repo | `CLAUDE.md` template |
| Prompt lặp mỗi ngày | Command template |
| Checklist/domain rule lặp lại | Skill template |
| Cần reviewer phụ | Subagent template |
| Cần chặn thao tác nguy hiểm | Permissions + hooks template |
| Cần kéo ticket/design/docs | MCP template |
| Chuẩn bị PR | PR/review template |
| Muốn tham khảo template cộng đồng | Community resources |

## Quy tắc dùng placeholder

- Giữ placeholder dạng `[name]`, `[module]`, `[command]`, `[risk]` để dễ tìm và thay.
- Không để placeholder chưa điền khi gửi Claude.
- Không điền secret thật vào template.
- Sau khi dùng, nếu Claude hiểu sai cùng một chỗ, cập nhật template hoặc `CLAUDE.md`.

## Checklist trước khi dùng template

- Mục tiêu rõ trong một đến ba câu.
- Có file/module liên quan nếu biết.
- Có điều không làm.
- Có cách verify.
- Có mức rủi ro nếu chạm auth, data, payment, infra hoặc dependency.
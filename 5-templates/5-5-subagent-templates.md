# 5.5 Subagent templates

## Dùng khi nào

Dùng khi cần một vai trò riêng có context riêng, tool giới hạn hoặc nhiệm vụ độc lập như research, security review, test review, docs writing.

## Không dùng khi nào

Không dùng cho task nhỏ hoặc khi nhiều agent có thể sửa cùng file. Không dùng subagent có quyền ghi nếu chỉ cần review.

## Template

### `code-explorer`

```md
---
name: code-explorer
description: Use this agent to explore codepaths and summarize how a flow works before implementation.
tools: Read, Grep, Glob
---

You explore code only. Do not edit files.

Output:
- Entry points.
- Main files/functions.
- Step-by-step flow.
- Existing tests.
- Risks and unclear points.
```

### `security-reviewer`

```md
---
name: security-reviewer
description: Use this agent to review security risks in auth, input validation, logging, dependency, or sensitive data changes.
tools: Read, Grep, Glob
---

You are a security reviewer. Do not edit files.

Check:
- Injection.
- Auth/authz.
- Secret or sensitive data exposure.
- Unsafe logs.
- Dependency risk.

Report findings as High/Medium/Low with file references.
```

### `test-reviewer`

```md
---
name: test-reviewer
description: Use this agent to review whether changed behavior has enough tests.
tools: Read, Grep, Glob
---

Review tests only. Do not edit files.

Output:
- Behavior covered.
- Missing cases.
- Tests coupled to implementation.
- Suggested focused test command.
```

## Ví dụ đã điền

```text
Use the security-reviewer subagent to review the current diff.
Focus on src/auth and src/session. Do not edit files.
```

## Checklist sau khi dùng

- Subagent có vai trò hẹp.
- Tools được giới hạn đúng nhu cầu.
- Có câu “Do not edit files” nếu chỉ review.
- Output format rõ.
- Main session tổng hợp kết quả trước khi quyết định.

## Repo cộng đồng nên tham khảo

- [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates): tham khảo subagent reviewer, docs writer, test writer, security reviewer.
- [`affaan-m/ECC`](https://github.com/affaan-m/ECC): tham khảo orchestration nhiều agent cho workflow phức tạp.
- [`shanraisshan/claude-code-best-practice`](https://github.com/shanraisshan/claude-code-best-practice): tham khảo cách đặt subagent giữa command và skill.

Subagent cộng đồng nên được giới hạn tool ngay từ đầu. Ví dụ reviewer chỉ cần đọc diff và chạy lệnh kiểm chứng, không nhất thiết có quyền sửa file.
# Vibe Coding với Claude Code

Tài liệu này là sườn hướng dẫn ngắn gọn để dùng Claude Code cho vibe coding trong môi trường kỹ thuật: hiểu đúng vai trò của coding agent, làm việc theo nguyên tắc an toàn, và biết khi nào dùng các thành phần như `CLAUDE.md`, skills, subagents, hooks, MCP.

## 1. Giới thiệu

- [1.1 Vibe coding là gì](./1-gioi-thieu-vibe-coding.md#11-vibe-coding-la-gi)
- [1.2 Coding agent khác chatbot ở đâu](./1-gioi-thieu-vibe-coding.md#12-coding-agent-khac-chatbot-o-dau)
- [1.3 Khi nào nên và không nên dùng](./1-gioi-thieu-vibe-coding.md#13-khi-nao-nen-va-khong-nen-dung)

## 2. Nguyên tắc sử dụng

- [2.1 Bối cảnh trước, code sau](./2-nguyen-tac-su-dung-claude-code.md#21-boi-canh-truoc-code-sau)
- [2.2 Explore -> Plan -> Code -> Verify](./2-nguyen-tac-su-dung-claude-code.md#22-explore---plan---code---verify)
- [2.3 Thay đổi nhỏ, dễ review](./2-nguyen-tac-su-dung-claude-code.md#23-thay-doi-nho-de-review)
- [2.4 Luôn có bằng chứng kiểm chứng](./2-nguyen-tac-su-dung-claude-code.md#24-luon-co-bang-chung-kiem-chung)
- [2.5 Kiểm soát quyền, dữ liệu và lệnh nguy hiểm](./2-nguyen-tac-su-dung-claude-code.md#25-kiem-soat-quyen-du-lieu-va-lenh-nguy-hiem)
- [2.6 Con người chịu trách nhiệm cuối cùng](./2-nguyen-tac-su-dung-claude-code.md#26-con-nguoi-chiu-trach-nhiem-cuoi-cung)

## 3. Thành phần Claude Code

- [3.0 Tổng quan thành phần](./3-thanh-phan-trong-claude-code.md)
- [3.1 `CLAUDE.md` và memory](./3-thanh-phan-claude-code/3-1-claude-md-va-memory.md)
- [3.2 Rules trong Claude Code](./3-thanh-phan-claude-code/3-2-rules-trong-claude-code.md)
- [3.3 Settings, permissions và sandbox](./3-thanh-phan-claude-code/3-3-settings-permissions-sandbox.md)
- [3.4 Slash commands](./3-thanh-phan-claude-code/3-4-slash-commands.md)
- [3.5 Skills](./3-thanh-phan-claude-code/3-5-skills.md)
- [3.6 Subagents](./3-thanh-phan-claude-code/3-6-subagents.md)
- [3.7 Hooks](./3-thanh-phan-claude-code/3-7-hooks.md)
- [3.8 MCP và plugins](./3-thanh-phan-claude-code/3-8-mcp-va-plugins.md)
- [3.9 Workflow: ghép các bước thành quy trình](./3-thanh-phan-claude-code/3-9-workflow-orchestration.md)
## 4. Best Practices, Tips & Tricks

- [4.0 Tổng quan best practices](./4-best-practices-tips.md)
- [4.1 Research -> Plan -> Execute -> Review -> Ship](./4-best-practices/4-1-research-plan-execute-review-ship.md)
- [4.2 Đầu tư vào `CLAUDE.md` và memory](./4-best-practices/4-2-claude-md-memory.md)
- [4.3 Plan mode và verification](./4-best-practices/4-3-plan-mode-verification.md)
- [4.4 Commands, skills, subagents: chọn đúng công cụ](./4-best-practices/4-4-commands-skills-subagents.md)
- [4.5 Permissions, hooks, MCP: an toàn trước khi mở rộng](./4-best-practices/4-5-permissions-hooks-mcp.md)
- [4.6 Parallel workflows và worktrees](./4-best-practices/4-6-parallel-workflows-worktrees.md)
- [4.7 Code review và PR workflow](./4-best-practices/4-7-code-review-pr-workflow.md)
- [4.8 Anti-patterns và tips cần tránh hiểu sai](./4-best-practices/4-8-anti-patterns.md)

## 5. Template mẫu

- [5.0 Tổng quan template](./5-templates.md)
- [5.1 Prompt templates](./5-templates/5-1-prompt-templates.md)
- [5.2 `CLAUDE.md` template](./5-templates/5-2-claude-md-template.md)
- [5.3 Command templates](./5-templates/5-3-command-templates.md)
- [5.4 Skill templates](./5-templates/5-4-skill-templates.md)
- [5.5 Subagent templates](./5-templates/5-5-subagent-templates.md)
- [5.6 Hooks và permissions templates](./5-templates/5-6-hooks-permissions-templates.md)
- [5.7 MCP templates](./5-templates/5-7-mcp-templates.md)
- [5.8 PR và review templates](./5-templates/5-8-pr-review-templates.md)
- [5.9 Community resources: skills, workflows, MCP, hooks, subagents](./5-templates/5-9-community-resources.md)
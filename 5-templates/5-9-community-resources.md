# 5.9 Community resources: skills, workflows, MCP, hooks, subagents

## Dùng khi nào

Dùng khi team đã có template cơ bản ở phần 5 và muốn tham khảo thêm các repo cộng đồng để tăng tốc: workflow mẫu, skill mẫu, hook mẫu, subagent mẫu hoặc MCP server phổ biến.

## Không dùng khi nào

Không copy repo cộng đồng khi chưa đọc nội dung command/skill/agent/hook. Không bật quyền ghi, deploy, migration hoặc đọc secret chỉ vì template gợi ý. Repo cộng đồng là điểm khởi đầu, không phải chính sách an toàn thay cho team.

## Nguyên tắc chọn repo cộng đồng

```text
1. Fit: repo giải quyết đúng vấn đề của team không?
2. Safety: có yêu cầu quyền rộng, secret, shell command nguy hiểm không?
3. Customization: có dễ rút gọn và đổi theo repo mình không?
4. Maintenance: repo còn được cập nhật, issue/PR có hoạt động không?
5. Verification: có hướng dẫn test hoặc ví dụ đầu ra không?
6. License: có phù hợp để dùng trong tổ chức không?
```

## Quick links

- Workflow/playbook: [`shanraisshan/claude-code-best-practice`](https://github.com/shanraisshan/claude-code-best-practice), [`obra/superpowers`](https://github.com/obra/superpowers), [`affaan-m/ECC`](https://github.com/affaan-m/ECC)
- Spec-driven workflow: [`github/spec-kit`](https://github.com/github/spec-kit), [`bmad-code-org/BMAD-METHOD`](https://github.com/bmad-code-org/BMAD-METHOD)
- Templates: [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates)
- Skills: [`anthropics/skills`](https://github.com/anthropics/skills), [`mattpocock/skills`](https://github.com/mattpocock/skills)
- Hooks: [`shanraisshan/claude-code-hooks`](https://github.com/shanraisshan/claude-code-hooks)
- MCP: [`upstash/context7`](https://github.com/upstash/context7), [`microsoft/playwright-mcp`](https://github.com/microsoft/playwright-mcp), [`github/github-mcp-server`](https://github.com/github/github-mcp-server), [`Figma MCP`](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server), [`Atlassian Rovo MCP`](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/), [`Linear MCP`](https://linear.app/docs/mcp)
## Workflow repositories

| Repo | Dùng để làm gì | Khi nào nên tham khảo | Rủi ro cần kiểm tra |
|---|---|---|---|
| [`shanraisshan/claude-code-best-practice`](https://github.com/shanraisshan/claude-code-best-practice) | Tổng hợp practice, workflow và pattern `Command -> Agent -> Skill` | Khi thiết kế playbook Claude Code cho team | Đừng biến mọi tip thành rule bắt buộc |
| [`obra/superpowers`](https://github.com/obra/superpowers) | Methodology/skills cho agentic coding | Khi muốn chuẩn hóa cách research, plan, execute, review | Có thể quá nặng cho task nhỏ |
| [`affaan-m/ECC`](https://github.com/affaan-m/ECC) | Agent harness, command và workflow tối ưu hóa Claude Code | Khi nghiên cứu orchestration nâng cao | Cần đọc kỹ scope tool/permission |
| [`github/spec-kit`](https://github.com/github/spec-kit) | Spec-driven development trước khi code | Khi feature cần spec rõ, acceptance criteria rõ | Dễ làm chậm nếu task quá nhỏ |
| [`bmad-code-org/BMAD-METHOD`](https://github.com/bmad-code-org/BMAD-METHOD) | Workflow phân vai cho planning, architecture, delivery | Khi team cần quy trình đa vai trò | Không nên áp dụng nguyên xi vào repo nhỏ |
| [`gsd-build/get-shit-done`](https://github.com/gsd-build/get-shit-done) | Workflow thực dụng để ship task | Khi cần template vận hành gọn | Vẫn phải giữ review/test evidence |

## Skills nên tham khảo

| Nguồn | Ý tưởng có thể học | Ví dụ áp dụng |
|---|---|---|
| [`anthropics/skills`](https://github.com/anthropics/skills) | Cách viết skill có mô tả, trigger và tài nguyên đi kèm | Skill `regression-test` cho bugfix |
| [`obra/superpowers`](https://github.com/obra/superpowers) | Skill như một methodology lặp lại | Skill `research-plan-execute-review` |
| [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates) | Mẫu skill/command dùng nhanh | Skill `docs-update` hoặc `security-checklist` |
| [`mattpocock/skills`](https://github.com/mattpocock/skills) | Skill cho workflow TypeScript/dev productivity | Skill review type errors hoặc refactor TS |

Ví dụ copy an toàn:

```text
Hãy đọc skill cộng đồng này và đề xuất bản rút gọn cho repo của tôi.
Giữ lại: mục tiêu, trigger, checklist verify.
Loại bỏ: lệnh deploy, quyền ghi ngoài repo, rule không liên quan.
Chưa sửa file.
```

## Subagents nên tham khảo

| Nguồn | Agent mẫu nên học | Khi nào dùng |
|---|---|---|
| [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates) | reviewer, test writer, docs writer, security reviewer | Khi cần agent phụ có vai trò rõ |
| [`affaan-m/ECC`](https://github.com/affaan-m/ECC) | agent orchestration nâng cao | Khi workflow cần nhiều vai trò tách context |
| [`shanraisshan/claude-code-best-practice`](https://github.com/shanraisshan/claude-code-best-practice) | pattern agent nằm giữa command và skill | Khi muốn command gọi agent chuyên biệt |

Quy tắc an toàn: subagent càng chuyên biệt thì càng nên giới hạn tool. Reviewer thường không cần quyền sửa file. Security reviewer thường không cần chạy deploy hay đọc `.env`.

## MCP servers nên tham khảo

| MCP server/repo | Link | Dùng để làm gì | Cấu hình khuyến nghị |
|---|---|---|---|
| Context7 | [`upstash/context7`](https://github.com/upstash/context7) | Kéo docs/library API mới nhất vào context | Read-only, dùng cho docs và examples |
| Playwright MCP | [`microsoft/playwright-mcp`](https://github.com/microsoft/playwright-mcp) | Kiểm tra UI bằng browser automation | Chạy trên môi trường dev/staging, không dùng production data |
| GitHub MCP | [`github/github-mcp-server`](https://github.com/github/github-mcp-server) | Đọc issue, PR, commit, review context | Read-only trước; quyền ghi comment/PR cần scope rõ |
| Jira / Atlassian Rovo MCP | [Atlassian Rovo MCP setup](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/) | Kéo Jira issue, Confluence page, Compass context | Read-only trước; hành động ghi cần review |
| Linear MCP | [Linear MCP server docs](https://linear.app/docs/mcp) | Kéo issue, project, comment, coding session context | Read-only/API key scope hẹp trước |
| Figma MCP | [Figma MCP server guide](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server) | Kéo design context, frame, component | Ưu tiên remote server/read-only cho dev |
| Docs/browser MCP | [MCP example servers](https://modelcontextprotocol.io/docs/examples) | Tra cứu tài liệu chính thức | Ưu tiên official docs, ghi nguồn trong summary |

Mẫu đánh giá trước khi bật MCP:

```text
MCP này cần quyền gì?
Có đọc secret hoặc dữ liệu khách hàng không?
Có ghi comment, sửa issue, tạo PR hoặc deploy không?
Có audit log không?
Có thể giới hạn read-only không?
```

## Hooks nên tham khảo

| Nguồn | Ý tưởng hook | Khi nào dùng |
|---|---|---|
| [`shanraisshan/claude-code-hooks`](https://github.com/shanraisshan/claude-code-hooks) | Hook format, lint, notification, guardrail | Khi muốn automation deterministic quanh Claude Code |
| [`Official Claude Code hooks docs`](https://code.claude.com/docs/en/hooks) | Event model và cấu hình hook | Khi viết hook cho repo thật |

Hook phù hợp để làm việc chắc chắn và lặp lại, ví dụ format sau edit hoặc secret scan trước commit. Hook không phù hợp để tự deploy, tự migration hoặc tự sửa logic nghiệp vụ phức tạp.

## Template collections

| Repo | Nội dung hữu ích | Cách dùng an toàn |
|---|---|---|
| [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates) | Command, agent, hook, MCP, settings mẫu | Copy từng file, đọc từng quyền |
| [`shanraisshan/claude-code-best-practice`](https://github.com/shanraisshan/claude-code-best-practice) | Danh sách curated và kinh nghiệm vận hành | Dùng làm checklist học tập |
| [`github/spec-kit`](https://github.com/github/spec-kit) | Template spec và workflow feature | Dùng cho feature lớn trước khi code |

## Quy trình copy an toàn

```mermaid
flowchart TD
  A[Chọn repo cộng đồng] --> B[Đọc README và license]
  B --> C[Đọc file command/skill/agent/hook]
  C --> D[Loại quyền không cần]
  D --> E[Chạy ở branch hoặc worktree riêng]
  E --> F[Test với task nhỏ]
  F --> G[Review diff và evidence]
  G --> H[Đưa vào CLAUDE.md hoặc template team]
```

## Checklist sau khi dùng

- Có link nguồn repo trong comment hoặc docs nội bộ.
- Đã đọc toàn bộ file được copy, không chỉ README.
- Đã bỏ quyền không cần và command nguy hiểm.
- Đã chạy thử bằng task nhỏ.
- Đã cập nhật `CLAUDE.md`, command hoặc skill của team nếu pattern hữu ích.

## Nguồn tham khảo

- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Claude Code common workflows](https://code.claude.com/docs/en/common-workflows)
- [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
- [shanraisshan/claude-code-hooks](https://github.com/shanraisshan/claude-code-hooks)
- [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)
- [obra/superpowers](https://github.com/obra/superpowers)
- [affaan-m/ECC](https://github.com/affaan-m/ECC)
- [github/spec-kit](https://github.com/github/spec-kit)
- [upstash/context7](https://github.com/upstash/context7)
- [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- [github/github-mcp-server](https://github.com/github/github-mcp-server)
- [Model Context Protocol docs](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Connect to remote MCP servers](https://modelcontextprotocol.io/docs/develop/connect-remote-servers)
- [Figma MCP server guide](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)
- [Atlassian Rovo MCP setup](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/)
- [Linear MCP server docs](https://linear.app/docs/mcp)
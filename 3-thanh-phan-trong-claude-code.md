# 3. Các thành phần trong Claude Code

Lần đầu mở Claude Code trong một repo, mọi thứ có thể trông khá đơn giản: nhập yêu cầu, để agent đọc code rồi chờ kết quả. Chỉ sau vài task, những câu hỏi khó hơn mới xuất hiện. Làm sao để Claude luôn nhớ lệnh test đúng? Làm sao ngăn agent đọc `.env`? Khi nào nên tạo skill, khi nào chỉ cần một prompt? Và nếu cần Jira, GitHub hoặc Figma, dữ liệu đó đi vào workflow bằng cách nào?

Các thành phần của Claude Code tồn tại để giải quyết những câu hỏi khác nhau đó. Chúng không phải một danh sách tính năng cần bật cho đủ. Hãy hình dung chúng như một bộ dụng cụ: mỗi món có một vai trò, và workflow tốt đến từ việc dùng đúng món ở đúng chỗ.

- `CLAUDE.md` và memory giữ bối cảnh dài hạn.
- Rules đưa chỉ dẫn cụ thể đến đúng domain hoặc đường dẫn.
- Settings, permissions và sandbox đặt ranh giới thực thi.
- Slash commands gọi nhanh một workflow quen thuộc.
- Skills đóng gói kiến thức và checklist dùng lại.
- Subagents tách một vai trò hoặc lượt phân tích riêng.
- Hooks tự động chạy các chốt kiểm tra.
- MCP và plugins đưa công cụ ngoài repo vào workflow.
- Workflow ghép các thành phần trên thành một quy trình có bằng chứng.

Điểm dễ nhầm là nhiều thành phần có vẻ làm cùng một việc. Một rule có thể nói “không sửa `.env`”, permission có thể chặn thao tác đó, còn hook có thể kiểm tra lại trước khi edit. Chúng không thay thế nhau: rule định hướng hành vi, permission giới hạn quyền, hook thực thi một kiểm tra tại thời điểm cụ thể.

## Bắt đầu từ bộ tối thiểu

Một team mới không cần tạo command, skill, subagent và plugin ngay ngày đầu tiên. Bộ khởi đầu thực dụng thường chỉ gồm:

1. Một `CLAUDE.md` ngắn ghi command, convention và sensitive paths.
2. Permissions đủ chặt để chặn secret hoặc thao tác nguy hiểm.
3. Một workflow yêu cầu research, plan và verification trước khi kết thúc.

Sau đó, hãy để sự lặp lại quyết định thành phần tiếp theo. Nếu một rule chỉ liên quan `src/auth/**`, tách nó khỏi file root. Nếu một prompt được dùng hằng ngày, biến nó thành command. Nếu một checklist áp dụng cho nhiều workflow, tạo skill. Nếu cần một lượt review độc lập, dùng subagent. Nếu một bước tuyệt đối không được quên, cân nhắc hook.

## Mục lục phần 3

- [3.1 `CLAUDE.md` và memory](./3-thanh-phan-claude-code/3-1-claude-md-va-memory.md)
- [3.2 Rules](./3-thanh-phan-claude-code/3-2-rules-trong-claude-code.md)
- [3.3 Settings, permissions và sandbox](./3-thanh-phan-claude-code/3-3-settings-permissions-sandbox.md)
- [3.4 Slash commands](./3-thanh-phan-claude-code/3-4-slash-commands.md)
- [3.5 Skills](./3-thanh-phan-claude-code/3-5-skills.md)
- [3.6 Subagents](./3-thanh-phan-claude-code/3-6-subagents.md)
- [3.7 Hooks](./3-thanh-phan-claude-code/3-7-hooks.md)
- [3.8 MCP và plugins](./3-thanh-phan-claude-code/3-8-mcp-va-plugins.md)
- [3.9 Workflow: ghép các bước thành quy trình](./3-thanh-phan-claude-code/3-9-workflow-orchestration.md)

## Bảng chọn nhanh

| Khi bạn cần... | Thành phần nên nghĩ tới trước | Ví dụ |
|---|---|---|
| Claude hiểu repo ngay khi bắt đầu | `CLAUDE.md` | Lệnh build/test, kiến trúc, sensitive paths |
| Ghi nhớ preference hoặc gotcha giữa các phiên | Memory | Command debug riêng của package |
| Chỉ dẫn riêng cho một domain hoặc nhóm file | Rules | Rule cho auth, API hoặc frontend |
| Cho phép, hỏi lại hoặc cấm một hành động | Settings/permissions | Allow test, ask install, deny đọc `.env` |
| Giới hạn filesystem hoặc network | Sandbox | Chỉ ghi trong repo, chặn network không cần thiết |
| Gọi lại một prompt/workflow ngắn | Slash command | `/fix-issue 1234`, `/review-risk` |
| Tái sử dụng convention hoặc checklist | Skill | API conventions, regression testing |
| Có một lượt nghiên cứu/review chuyên trách | Subagent | Explore agent, security reviewer |
| Tự động enforce một bước | Hook | Chặn sensitive files, chạy lint |
| Đọc dữ liệu từ công cụ ngoài repo | MCP | Jira, GitHub, Figma, browser |
| Phân phối cả bộ năng lực cho team | Plugin | Commands + skills + hooks + MCP |
| Điều phối task nhiều bước | Workflow | Research → Plan → Execute → Review → Ship |

## Checklist mang theo

- Bắt đầu bằng ít thành phần nhất có thể.
- Dùng hướng dẫn cho điều cần định hướng; dùng permission/hook cho điều phải enforce.
- Chỉ đóng gói một prompt hoặc checklist sau khi nó thực sự lặp lại.
- Mỗi thành phần nên có một vai trò rõ, không sao chép cùng nội dung khắp nơi.
- Mọi workflow cuối cùng vẫn cần evidence: test, lint, screenshot, log hoặc diff review.

## Nguồn tham khảo

- Claude Code overview: https://code.claude.com/docs/en/overview
- Claude Code best practices: https://code.claude.com/docs/en/best-practices
- Memory / `CLAUDE.md` / rules: https://code.claude.com/docs/en/memory
- Hooks: https://code.claude.com/docs/en/hooks
- Skills: https://code.claude.com/docs/en/skills
- Subagents: https://code.claude.com/docs/en/sub-agents
- MCP: https://code.claude.com/docs/en/mcp

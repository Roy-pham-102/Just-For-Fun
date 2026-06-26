# 4. Best Practices, Tips & Tricks với Claude Code

Claude Code có thể tạo code rất nhanh. Phần khó hơn là giữ cho tốc độ đó đi đúng hướng: agent phải hiểu repo trước khi sửa, thay đổi không lan khỏi scope, quyền không rộng hơn nhu cầu và câu “đã xong” luôn đi kèm bằng chứng.

Hãy hình dung section này như một vòng lặp vận hành, không phải bộ sưu tập mẹo rời rạc. Mỗi task bắt đầu bằng research và plan, đi qua implementation có kiểm soát, kết thúc bằng verification và review, rồi bài học thực sự lặp lại mới được đưa vào `CLAUDE.md`, rules hoặc skills.

```mermaid
flowchart LR
  A[Task] --> B[Research]
  B --> C[Plan]
  C --> D[Execute]
  D --> E[Verify]
  E --> F[Review]
  F --> G[Learn]
  G --> H[Update CLAUDE.md / rules / skills]
```

Nếu mới bắt đầu, chỉ cần nhớ hai nguyên tắc: việc càng mơ hồ càng phải đọc và plan trước; thay đổi càng quan trọng càng cần evidence phù hợp trước khi kết luận.

## Một đường đi thực dụng qua section 4

Các bài được sắp theo hành trình từ một task đơn lẻ đến workflow của cả team:

- [4.1 Research -> Plan -> Execute -> Review -> Ship](./4-best-practices/4-1-research-plan-execute-review-ship.md): quy trình nền tảng cho một thay đổi.
- [4.2 Đầu tư vào `CLAUDE.md` và memory](./4-best-practices/4-2-claude-md-memory.md): biến bài học lặp lại thành context lâu dài.
- [4.3 Plan mode và verification](./4-best-practices/4-3-plan-mode-verification.md): dừng trước khi sửa và chứng minh sau khi sửa.
- [4.4 Commands, skills, subagents: chọn đúng công cụ](./4-best-practices/4-4-commands-skills-subagents.md): đóng gói workflow mà không over-engineer.
- [4.5 Permissions, hooks, MCP: an toàn trước khi mở rộng](./4-best-practices/4-5-permissions-hooks-mcp.md): mở quyền và automation theo rủi ro.
- [4.6 Parallel workflows và worktrees](./4-best-practices/4-6-parallel-workflows-worktrees.md): chạy song song khi task thực sự độc lập.
- [4.7 Code review và PR workflow](./4-best-practices/4-7-code-review-pr-workflow.md): dùng Claude như reviewer phụ và tổ chức evidence.
- [4.8 Anti-patterns và tips cần tránh hiểu sai](./4-best-practices/4-8-anti-patterns.md): nhận ra khi best practice đang bị dùng quá tay.

## Chọn workflow theo tình huống

Một bug production trong auth cần nhiều điểm kiểm soát hơn một typo trong docs. Đừng áp cùng một workflow nặng cho mọi việc; hãy tăng mức nghiêm ngặt theo độ mơ hồ và hậu quả nếu sai.

| Tình huống | Workflow tối thiểu | Bài liên quan |
|---|---|---|
| Sửa bug | Research → Plan → regression test → review → PR summary | 4.1, 4.3, 4.7 |
| Thêm feature nhỏ | Hiểu flow → chốt scope → code → verify UI/API | 4.1, 4.3 |
| Cập nhật docs | Đọc diff → sửa đúng file → kiểm tra link | 4.3 |
| Prompt lặp lại | Thử bằng prompt → đóng gói thành skill | 4.4 |
| Repo nhạy cảm | Thu hẹp permissions → hook guardrail → read-only MCP | 4.5 |
| Nhiều task độc lập | Tách worktree → verify riêng → tổng hợp cuối | 4.6 |
| Chuẩn bị merge | Review findings → xử lý có chọn lọc → verify → summary | 4.7 |

## Ba câu hỏi trước khi thêm công cụ

Khi một workflow bắt đầu phức tạp, hãy hỏi:

1. Vấn đề nào đang lặp lại và đã được hiểu đủ rõ?
2. Công cụ mới loại bỏ bước lặp nào hoặc giảm rủi ro nào?
3. Bằng chứng nào cho thấy workflow mới tốt hơn cách đơn giản?

Nếu chưa trả lời được, prompt thường và một plan rõ thường tốt hơn việc thêm skill, subagent, hook hoặc MCP.

## Áp dụng ngay

```text
Task: [mô tả công việc]

Hãy chọn workflow tối thiểu nhưng đủ an toàn:
- research cần đọc gì;
- plan cần chốt gì;
- quyền hoặc tool ngoài repo có thực sự cần không;
- verification nào chứng minh behavior;
- review nào cần trước khi ship;
- bài học nào đáng đưa vào CLAUDE.md/rules/skills sau task.

Không thêm công cụ chỉ vì chúng có sẵn.
```

## Checklist mang theo

- Research và plan đi trước code khi task chưa rõ hoặc có rủi ro.
- Verification được chọn theo behavior thay đổi.
- Diff và quyền đều giữ ở phạm vi nhỏ nhất cần thiết.
- Workflow lặp lại mới được đóng gói thành skill hoặc automation.
- Agent phụ và worktree chỉ dùng khi nhiệm vụ độc lập, có người tổng hợp.
- Human review vẫn quyết định merge và hành động có tác động lớn.
- Bài học được lưu lại có chọn lọc, không biến context thành kho chứa mọi thứ.

## Nguồn chính

- Claude Code best practices: https://code.claude.com/docs/en/best-practices
- Memory: https://code.claude.com/docs/en/memory
- Permissions: https://code.claude.com/docs/en/permissions
- Hooks: https://code.claude.com/docs/en/hooks
- Skills: https://code.claude.com/docs/en/skills
- Subagents: https://code.claude.com/docs/en/sub-agents
- MCP: https://code.claude.com/docs/en/mcp

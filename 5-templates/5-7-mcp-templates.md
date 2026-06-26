# 5.7 MCP templates

## Dùng khi nào

Dùng khi Claude cần bối cảnh ngoài repo như ticket, PR, design, docs, browser hoặc log đã lọc.

## Không dùng khi nào

Không dùng MCP nếu chỉ cần đọc code local. Không bật quyền ghi khi read-only đã đủ.

## Template

### `.mcp.json` read-only mẫu

```json
{
  "mcpServers": {
    "docs": {
      "type": "http",
      "url": "https://mcp.example.com/docs?token=${MCP_DOCS_TOKEN}"
    },
    "jira-readonly": {
      "type": "http",
      "url": "https://mcp.example.com/jira?token=${MCP_JIRA_TOKEN}"
    },
    "figma-readonly": {
      "type": "http",
      "url": "https://mcp.example.com/figma?token=${MCP_FIGMA_TOKEN}"
    }
  }
}
```

### Prompt dùng MCP đọc ticket/design

```text
Hãy đọc ticket [ticket-id] qua MCP và design [figma-link] nếu có.
Chỉ phân tích trước, chưa sửa file.

Đầu ra:
- User story.
- Acceptance criteria.
- Component/module liên quan.
- Rủi ro responsive/accessibility/security.
- Plan implement và verify.
```

## Ví dụ đã điền

```text
Hãy đọc ticket PROJ-1842 qua Jira MCP và frame Figma trong ticket.
Chỉ phân tích, chưa sửa file.
Tập trung vào component checkout summary và mobile viewport.
```

## Bảng risk trước khi bật quyền ghi

| Nhu cầu | Gợi ý |
|---|---|
| Đọc ticket/design | Read-only MCP |
| Comment vào ticket | Ask hoặc scope riêng |
| Tạo PR/comment PR | Cần log và policy rõ |
| Đọc log production | Chỉ log đã lọc dữ liệu nhạy cảm |
| Query database | Dùng readonly account, giới hạn dataset |

## Checklist sau khi dùng

- Token dùng env var, không commit secret.
- Server scope rõ: project/user/subagent.
- Read-only trước khi mở write.
- Có owner cho MCP server.
- Có cách audit dữ liệu Claude đã đọc/ghi.

## MCP server cộng đồng/chính thức nên tham khảo

| MCP server | Link | Dùng để làm gì | Cấu hình khuyến nghị |
|---|---|---|---|
| Context7 | [`upstash/context7`](https://github.com/upstash/context7) | Kéo docs/library API mới nhất | Read-only, ưu tiên docs chính thức |
| Playwright MCP | [`microsoft/playwright-mcp`](https://github.com/microsoft/playwright-mcp) | Kiểm tra UI bằng browser automation | Chỉ dùng dev/staging data |
| GitHub MCP | [`github/github-mcp-server`](https://github.com/github/github-mcp-server) | Đọc repo, issue, PR, Actions | Read-only trước; quyền ghi PR/comment cần scope rõ |
| MCP official docs | [modelcontextprotocol.io](https://modelcontextprotocol.io/docs/getting-started/intro) | Hiểu chuẩn MCP, local/remote server, ví dụ server | Dùng để kiểm tra cách cấu hình chuẩn |
| MCP example servers | [Example Servers](https://modelcontextprotocol.io/docs/examples) | Tham khảo server mẫu trước khi tự viết | Không copy server mẫu vào production nếu chưa harden |
| Figma MCP | [Figma MCP server guide](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server) | Kéo design context, frame, component | Ưu tiên remote server/read-only cho dev |
| Jira / Atlassian Rovo MCP | [Atlassian Rovo MCP setup](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/) | Kéo Jira issue, Confluence page, Compass context | Read-only trước; hành động ghi cần review |
| Linear MCP | [Linear MCP server docs](https://linear.app/docs/mcp) | Kéo issue, project, comment, coding session context | Read-only/API key scope hẹp trước |
Trước khi bật quyền ghi cho MCP, cần trả lời: ghi vào đâu, ai chịu trách nhiệm, có audit log không, có thể rollback không.
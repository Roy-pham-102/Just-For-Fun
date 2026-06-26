# 3.8 MCP và plugins

Claude có thể hiểu rất nhiều từ code trong repo, nhưng task thực tế thường bắt đầu ở nơi khác: acceptance criteria nằm trong Jira, discussion nằm trong GitHub, giao diện nằm trong Figma và tài liệu API nằm trên một hệ thống nội bộ. Copy từng mảnh vào prompt vừa mất thời gian vừa dễ thiếu context.

MCP (Model Context Protocol) là cầu nối để Claude Code truy cập công cụ hoặc dữ liệu bên ngoài repo. Plugin là lớp đóng gói lớn hơn, có thể phân phối commands, skills, hooks, MCP và cấu hình liên quan như một bộ năng lực dùng lại.

```mermaid
flowchart LR
  C[Claude Code] --> M[MCP server]
  M --> J[Jira ticket]
  M --> G[GitHub PR/issue]
  M --> F[Figma design]
  M --> D[Docs/database]
  J --> C
  G --> C
  F --> C
  D --> C
```

## Đưa ticket và design vào cùng một workflow

Hãy hình dung team cần implement ticket `PROJ-1842`. User story nằm ở Jira, frame thiết kế được link sang Figma, còn component hiện tại nằm trong repo. MCP giúp Claude đọc các nguồn đó trong một lượt research:

```text
Hãy đọc ticket PROJ-1842 qua Jira MCP và frame Figma được link trong ticket.
Chỉ phân tích trước:
- user story
- acceptance criteria
- component hiện có có thể reuse
- rủi ro responsive/accessibility

Sau đó lập plan. Chưa sửa file.
```

Sau khi plan được duyệt:

```text
Implement theo plan.
Dùng component có sẵn trước khi tạo component mới.
Chạy pnpm test ui và chụp screenshot desktop/mobile để so với Figma.
```

MCP đưa context vào workflow; nó không thay thế bước kiểm tra nguồn hay phê duyệt plan. Dữ liệu từ ticket, comment hoặc tài liệu ngoài repo vẫn có thể cũ, mâu thuẫn hoặc chứa chỉ dẫn không đáng tin.

## Quyền truy cập quan trọng hơn số connector

Một cấu hình MCP có thể dùng biến môi trường thay vì ghi token trực tiếp:

```json
{
  "mcpServers": {
    "docs": {
      "type": "http",
      "url": "https://mcp.example.com/docs?token=${MCP_DOCS_TOKEN}"
    }
  }
}
```

Project scope phù hợp với server mà cả team cần và có thể chia sẻ qua `.mcp.json`. User scope phù hợp với tool cá nhân trong `~/.claude.json`.

Hãy bắt đầu bằng read-only. Quyền đọc ticket hoặc design thường đủ cho giai đoạn research; quyền tạo issue, sửa design hoặc ghi database nên được mở riêng khi workflow thực sự cần và có điểm xác nhận.

## MCP và plugin không phải một thứ

| Thành phần | Vai trò | Ví dụ |
|---|---|---|
| MCP | Kết nối một công cụ hoặc nguồn dữ liệu | Jira, GitHub, Figma, browser, docs, database |
| MCP project scope | Chia sẻ connector cần cho repo | `.mcp.json` |
| MCP user scope | Connector chỉ một người cần | `~/.claude.json` |
| Plugin | Phân phối cả bộ workflow | Commands + skills + hooks + MCP |

Nếu task chỉ cần đọc repo, thêm MCP sẽ không làm Claude thông minh hơn. Nó chỉ thêm một nguồn dữ liệu, quyền truy cập và điểm có thể thất bại. Plugin cũng chỉ đáng tạo khi team cần cài và cập nhật cùng một bộ năng lực ở nhiều nơi.

## Áp dụng ngay

```text
Workflow hiện tại cần các nguồn ngoài repo sau: [liệt kê].

Hãy đề xuất cấu hình tối thiểu:
- nguồn nào thực sự cần MCP;
- project scope hay user scope;
- quyền read-only hay write;
- secret nào phải đi qua biến môi trường;
- bước nào cần người dùng xác nhận;
- khi nào nên đóng gói thành plugin.

Ưu tiên ít connector và ít quyền nhất. Chưa thay đổi cấu hình.
```

## Checklist mang theo

- Chỉ thêm MCP khi workflow thực sự cần dữ liệu hoặc công cụ ngoài repo.
- Bắt đầu bằng read-only và mở quyền ghi theo từng use case.
- Token và secret dùng biến môi trường, không nằm trong file commit.
- Dữ liệu ngoài repo được xem là untrusted và được đối chiếu khi cần.
- Project scope chỉ chứa connector cần thiết cho cả team.
- Chỉ tạo plugin khi có một bộ workflow cần phân phối và bảo trì cùng nhau.

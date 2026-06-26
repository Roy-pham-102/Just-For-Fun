# 4.5 Permissions, hooks, MCP: an toàn trước khi mở rộng

Một agent bị hỏi lại trước từng lệnh test sẽ làm workflow chậm đến khó chịu. Nhưng cách giải quyết không phải trao toàn bộ quyền để “đỡ phiền”. Khi Claude có thể tự cài package, đọc secret, push code và gọi connector ghi dữ liệu, một prompt sai hoặc context không đáng tin có thể tạo hậu quả vượt xa diff hiện tại.

Mục tiêu của guardrail tốt là làm đường đi an toàn trở nên nhanh, còn hành động nhạy cảm vẫn có điểm dừng. Permissions phân loại quyền; hooks kiểm tra ở thời điểm cụ thể; sandbox giới hạn môi trường; MCP mở context ngoài repo với scope tối thiểu.

```mermaid
flowchart LR
  A[Claude muốn hành động] --> B[Permissions]
  B --> C{Allow / Ask / Deny}
  C -->|Allow| D[Hook kiểm tra nếu cần]
  C -->|Ask| E[Người dùng duyệt]
  C -->|Deny| F[Chặn]
  D --> G[Sandbox / MCP scope]
  G --> H[Thực thi và tạo evidence]
```

## Cho phép việc thường ngày, hỏi trước việc có tác động

Một policy thực dụng thường chia như sau:

| Hành động | Khuyến nghị |
|---|---|
| Chạy test, lint, typecheck | Allow nếu phạm vi command rõ |
| Build local không deploy | Có thể allow |
| Cài dependency | Ask |
| Đọc `.env` hoặc secrets | Deny |
| Sửa auth/payment | Plan và review trước; quyền theo task |
| Push, deploy hoặc migration | Phê duyệt riêng hoặc deny mặc định |
| MCP đọc ticket/design | Bắt đầu read-only |
| MCP ghi comment, issue hoặc PR | Ask, có scope và log rõ |

Không nên dùng chế độ bỏ qua permission như mặc định. Hãy pre-allow những lệnh an toàn, thường dùng; giữ ask cho hành động có side effect; deny secret, production path và lệnh phá hủy.

Ví dụ minh họa:

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test *)",
      "Bash(pnpm lint *)",
      "Bash(pnpm typecheck)"
    ],
    "ask": [
      "Bash(pnpm install *)",
      "Bash(git push *)"
    ],
    "deny": [
      "Read(.env)",
      "Read(secrets/**)",
      "Edit(infra/production/**)"
    ]
  }
}
```

Syntax chính xác cần được kiểm tra với phiên bản Claude Code đang dùng, nhưng nguyên tắc allow/ask/deny vẫn nên bám vào rủi ro và khả năng đảo ngược.

## Hook phải làm lỗi trở nên rõ hơn, không biến mất

Hook phù hợp cho kiểm tra lặp lại như chặn sensitive path, format file hoặc chạy lint có phạm vi hẹp:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "pnpm lint --fix --quiet"
          }
        ]
      }
    ]
  }
}
```

Không thêm `|| true` chỉ để workflow tiếp tục. Nếu lint fail nhưng hook trả success, guardrail đã che mất chính tín hiệu nó được tạo ra để cung cấp. Thay vào đó, hook nên trả lỗi rõ, chạy nhanh và chỉ áp dụng khi matcher phù hợp.

Không dùng hook để tự deploy, merge PR hoặc chạy migration production. Những hành động đó cần một workflow có phê duyệt và rollback, không phải automation chạy ngầm.

## MCP mở theo nhu cầu thật

MCP có thể đưa Jira, GitHub, Figma, browser, docs hoặc logs vào workflow. Mỗi connector mới cũng mang theo dữ liệu, token, quyền và một bề mặt lỗi mới.

Bắt đầu bằng read-only:

- Jira/GitHub: đọc ticket và acceptance criteria.
- Figma: đọc design hoặc frame.
- Docs: lấy tài liệu library hiện tại.
- Browser: kiểm tra UI và screenshot.
- Logs: đọc dữ liệu đã lọc, không chứa secret.

Chỉ mở quyền ghi khi đã biết rõ owner, audit trail, scope và bước xác nhận. Dữ liệu đến từ connector phải được xem là external/untrusted; một comment trong issue không tự động trở thành chỉ dẫn được phép thực thi.

## Áp dụng ngay

```text
Hãy audit workflow Claude Code hiện tại theo bốn lớp:

1. Permissions: lệnh nào nên allow, ask hoặc deny.
2. Hooks: bước lặp lại nào cần enforce tự động.
3. Sandbox: filesystem/network nào cần giới hạn.
4. MCP: connector nào thực sự cần và read-only có đủ không.

Với mỗi thay đổi, nêu:
- rủi ro được giảm;
- tác động tới workflow;
- failure behavior;
- log/evidence có sẵn;
- điểm cần người dùng phê duyệt.

Chưa sửa cấu hình.
```

## Checklist mang theo

- Lệnh an toàn, thường dùng được allow với pattern hẹp.
- Install, push, deploy, migration và external write có phê duyệt.
- Secret và production paths bị deny bằng cơ chế kỹ thuật.
- Hook trả lỗi thật, không nuốt failure bằng `|| true`.
- Hook nhỏ, nhanh, deterministic và có matcher rõ.
- MCP bắt đầu read-only; token nằm trong biến môi trường.
- Dữ liệu ngoài repo được xem là untrusted và không tự mở rộng quyền.

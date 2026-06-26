# 3.3 Settings, permissions và sandbox

Một agent cần đủ quyền để làm việc: đọc code, sửa file và chạy test. Nhưng “đủ quyền” không có nghĩa là “mọi quyền”. Nếu Claude được phép tự cài package, đọc `.env`, xóa thư mục hoặc push branch mà không có điểm dừng, một task đơn giản có thể nhanh chóng vượt khỏi phạm vi ban đầu.

Settings, permissions và sandbox tạo ra ranh giới thực thi. Nếu `CLAUDE.md` và rules là lời hướng dẫn, đây là lớp quyết định hành động nào được chạy ngay, hành động nào phải hỏi và hành động nào bị chặn.

```mermaid
flowchart LR
  A[Claude muốn dùng tool] --> B{Permission rule?}
  B -->|allow| C[Chạy ngay]
  B -->|ask| D[Hỏi người dùng]
  B -->|deny| E[Bị chặn]
  C --> F{Sandbox cho phép?}
  F -->|Có| G[Thực thi]
  F -->|Không| E
```

## Cho phép việc thường ngày, giữ điểm dừng cho việc nhạy cảm

Hãy lấy một repo cần Claude tự chạy test và lint. Nếu agent phải xin phép từng lệnh kiểm chứng, workflow sẽ bị ngắt liên tục. Nhưng install dependency, push code hoặc đụng production vẫn cần người dùng quyết định.

Một cấu hình minh họa có thể phân loại như sau:

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test *)",
      "Bash(pnpm typecheck)",
      "Bash(pnpm lint *)"
    ],
    "ask": [
      "Bash(pnpm install *)",
      "Bash(git push *)"
    ],
    "deny": [
      "Read(.env)",
      "Read(secrets/**)",
      "Edit(infra/production/**)",
      "Bash(rm -rf *)"
    ]
  }
}
```

Ý tưởng không phải tạo một danh sách cấm thật dài. Mục tiêu là làm cho đường đi an toàn trở nên thuận tiện: test và lint chạy ngay, hành động có tác động bên ngoài phải hỏi, còn secret hoặc lệnh phá hủy bị chặn.

## Ba lớp có vai trò khác nhau

| Thành phần | Vai trò | Ví dụ |
|---|---|---|
| Settings | Lưu cấu hình project hoặc cá nhân | Permissions, hooks, MCP, model, UI settings |
| Permissions | Phân loại tool thành allow/ask/deny | Allow test, ask install, deny đọc `.env` |
| Sandbox | Giới hạn môi trường kỹ thuật | Chỉ ghi trong repo, giới hạn network |

`.claude/settings.json` phù hợp với cấu hình team muốn chia sẻ. `.claude/settings.local.json` phù hợp với path hoặc command riêng của máy cá nhân và thường không nên commit.

Sandbox là lớp phòng thủ bổ sung. Một lệnh có thể được permission cho phép nhưng vẫn không thể ghi ra ngoài workspace hoặc truy cập network nếu sandbox không cho phép. Đây là lý do không nên xem một cơ chế đơn lẻ là đủ cho mọi rủi ro.

Khả năng sandbox phụ thuộc nền tảng. Theo tài liệu hiện tại, Bash sandbox được hỗ trợ trên macOS, Linux và WSL2; trên Windows native, cần kiểm tra môi trường thực tế thay vì giả định lớp cô lập này luôn có sẵn.

## Quyền nên bám theo task

Task sửa typo trong docs và task thay đổi payment không cần cùng một mức quyền. Khi công việc nhạy cảm hơn, nên thu hẹp tool, filesystem và network thay vì chỉ thêm lời nhắc “hãy cẩn thận”.

Các dấu hiệu cần siết quyền gồm:

- Claude thường xuyên đề xuất cài dependency mới.
- Agent đọc hoặc sửa file ngoài phạm vi task.
- Công việc chạm auth, payment, production data hoặc hạ tầng.
- Repo thiếu test để phát hiện thay đổi ngoài ý muốn.
- Workflow có khả năng push, deploy hoặc gọi dịch vụ bên ngoài.

## Áp dụng ngay

```text
Hãy audit cấu hình Claude Code của repo theo ba nhóm:

1. Allow: lệnh read-only, test, lint hoặc typecheck an toàn nên chạy ngay.
2. Ask: install dependency, network access, git push hoặc thay đổi khó đảo ngược.
3. Deny: secret, production paths và lệnh phá hủy.

Với mỗi đề xuất, giải thích:
- rủi ro được giảm;
- workflow nào bị ảnh hưởng;
- rule có quá rộng hay không.

Chưa sửa settings.
```

## Checklist mang theo

- Allow chỉ chứa thao tác thường ngày, phạm vi rõ và dễ đảo ngược.
- Install, push, deploy hoặc network write có điểm xin phép.
- Secret và production paths được chặn bằng cơ chế kỹ thuật.
- Cấu hình cá nhân không bị commit nhầm vào repo.
- Permission và sandbox được kiểm tra lại khi task trở nên nhạy cảm hơn.

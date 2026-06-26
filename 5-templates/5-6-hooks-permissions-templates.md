# 5.6 Hooks và permissions templates

## Dùng khi nào

Dùng khi muốn Claude tự chạy việc an toàn như test/lint, nhưng vẫn chặn file/lệnh nguy hiểm.

## Không dùng khi nào

Không dùng hook để deploy, migration production, tự merge PR hoặc gửi dữ liệu nhạy cảm ra ngoài.

## Template

### Permissions an toàn

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test *)",
      "Bash(pnpm lint *)",
      "Bash(pnpm typecheck)",
      "Bash(git diff *)",
      "Bash(git status *)"
    ],
    "ask": [
      "Bash(pnpm install *)",
      "Bash(git push *)"
    ],
    "deny": [
      "Read(.env)",
      "Read(.env.*)",
      "Read(secrets/**)",
      "Edit(infra/production/**)",
      "Bash(rm -rf *)"
    ]
  }
}
```

### Hook format/lint sau edit

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "pnpm lint --fix --quiet || true"
          }
        ]
      }
    ]
  }
}
```

### Hook chặn file nhạy cảm

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node .claude/hooks/block-sensitive-files.js"
          }
        ]
      }
    ]
  }
}
```

## Ví dụ đã điền

Repo Node.js có thể allow:

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test --filter *)",
      "Bash(pnpm typecheck)",
      "Bash(pnpm lint *)"
    ],
    "deny": [
      "Read(.env)",
      "Read(secrets/**)",
      "Edit(infra/production/**)"
    ]
  }
}
```

## Checklist sau khi dùng

- Không allow command deploy/migration.
- Không allow đọc secret.
- Lệnh allow là lệnh nhóm đã tin tưởng.
- Hook không che lỗi quan trọng.
- Có owner review settings trước khi commit.

## Repo cộng đồng nên tham khảo

- [`shanraisshan/claude-code-hooks`](https://github.com/shanraisshan/claude-code-hooks): tham khảo hook format, lint, notification và guardrail.
- [Official Claude Code hooks docs](https://code.claude.com/docs/en/hooks)

Hook tốt là automation deterministic: format, lint, secret scan, block path nhạy cảm. Không dùng hook để tự deploy, tự migration hoặc sửa logic nghiệp vụ.
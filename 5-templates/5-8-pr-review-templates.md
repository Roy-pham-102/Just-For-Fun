# 5.8 PR và review templates

## Dùng khi nào

Dùng trước khi mở PR, khi tự review diff, hoặc khi muốn Claude tạo summary dựa trên thay đổi và test đã chạy.

## Không dùng khi nào

Không dùng để thay reviewer người. Không dùng nếu chưa đọc diff hoặc chưa có bằng chứng verify.

## Template

### Self-review prompt

```text
Review diff hiện tại theo:
- Đúng yêu cầu.
- Thay đổi ngoài phạm vi.
- Test thiếu.
- Rủi ro bảo mật.
- Dependency mới.
- Tác động vận hành.

Chỉ báo cáo findings, không sửa file.
Sắp xếp findings theo High/Medium/Low.
```

### PR description

```md
## Summary

- [changed behavior 1]
- [changed behavior 2]

## Tests run

- `[command]` pass/fail
- `[command]` pass/fail

## Risk notes

- [risk or none]
- [rollback note if relevant]

## AI assistance

Claude Code helped with [research/tests/docs/review]. Human reviewer remains responsible for final approval.
```

### Release notes ngắn

```md
## Release note

[User-facing change in one or two sentences.]

## Operational note

[Migration/config/rollback note if any. Use "None" if not applicable.]
```

## Ví dụ đã điền

```md
## Summary

- Fixed refresh token renewal when access token expires after 30 minutes.
- Added regression test for expired access token with valid refresh token.

## Tests run

- `pnpm test --filter auth` pass
- `pnpm typecheck` pass

## Risk notes

- No public API changes.
- Auth/session behavior changed; reviewer should focus on token expiry edge cases.

## AI assistance

Claude Code helped analyze the auth flow, draft the regression test, and self-review the diff. Human reviewer remains responsible for final approval.
```

## Checklist sau khi dùng

- Summary nói behavior, không chỉ nói file.
- Tests run có command thật.
- Risk notes không để trống nếu chạm auth/data/infra.
- AI assistance scope rõ nếu policy yêu cầu.
- Reviewer người vẫn đọc diff.
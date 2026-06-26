# 5.2 `CLAUDE.md` template

## Dùng khi nào

Dùng khi thiết lập repo để Claude Code hiểu command, cấu trúc, rủi ro và definition of done của dự án.

## Không dùng khi nào

Không dùng để nhét toàn bộ tài liệu dự án, API reference dài hoặc preference cá nhân. Những nội dung đó nên link ra file khác hoặc để local memory.

## Template

```md
# Agent instructions

## Project overview

[Project name] là [mô tả ngắn]. Người dùng chính là [audience].
Khu vực rủi ro cao: [auth/payment/data/infra].

## Commands

- Install: `[install command]`
- Run local: `[run command]`
- Test focused: `[focused test command]`
- Test all: `[full test command]`
- Lint: `[lint command]`
- Typecheck: `[typecheck command]`

## Architecture rules

- [rule cụ thể về layer/module]
- [rule cụ thể về API/data flow]
- [rule cụ thể về error handling/logging]

## Coding conventions

- [naming/style rule]
- [test style rule]
- [dependency rule]

## Sensitive paths

- Do not read or edit `.env` without approval.
- Do not edit `secrets/**` without approval.
- Do not edit `[production infra path]` without approval.

## Do not do

- Do not add dependencies without explaining why and asking first.
- Do not change public API/schema unless the task explicitly asks.
- Do not run deploy, migration, or production data commands.

## Verification

- When changing `[module/path]`, run `[command]`.
- For UI changes, include desktop/mobile screenshot or explain why unavailable.
- For bugfixes, add or update a regression test.

## PR summary

Include:
- Changed behavior.
- Tests run.
- Risk notes.
- AI assistance scope if required by policy.
```

## Ví dụ đã điền

```md
# Agent instructions

## Project overview

OrderHub là hệ thống quản lý đơn hàng nội bộ. Người dùng chính là support và ops.
Khu vực rủi ro cao: auth, payment, customer data, production migrations.

## Commands

- Install: `pnpm install`
- Run local: `pnpm dev`
- Test focused: `pnpm test --filter [package]`
- Test all: `pnpm test`
- Lint: `pnpm lint`
- Typecheck: `pnpm typecheck`

## Architecture rules

- API handlers call service layer, not repositories directly.
- Payment code must not log customer email, card data, or auth tokens.
- Public API changes require OpenAPI and contract test updates.

## Sensitive paths

- Do not read or edit `.env` without approval.
- Do not edit `secrets/**` without approval.
- Do not edit `infra/production/**` without approval.

## Verification

- When changing `src/auth/**`, run `pnpm test --filter auth`.
- For bugfixes, add or update a regression test.
```

## Checklist sau khi dùng

- File dưới khoảng 80-120 dòng nếu có thể.
- Mỗi rule quan trọng có command hoặc hành vi cụ thể.
- Không có secret hoặc dữ liệu thật.
- Không có rule mâu thuẫn với code hiện tại.
- Có owner review khi cập nhật rule chung.
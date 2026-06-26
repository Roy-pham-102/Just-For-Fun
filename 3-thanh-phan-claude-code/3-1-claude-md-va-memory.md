# 3.1 `CLAUDE.md` và memory

Hãy hình dung Claude vừa mở một repo Node.js lần đầu. Agent thấy `package.json`, vài thư mục service và hàng chục script. Nó có thể tự tìm cách chạy test, nhưng rất dễ chọn full test suite mất 20 phút thay vì test auth trong 30 giây. Nó cũng không thể tự biết `infra/production/**` là khu vực team muốn giữ nguyên nếu không được nói rõ.

`CLAUDE.md` giải quyết phần onboarding đó. Đây là sổ tay đặt ngay trong repo, giúp Claude biết dự án vận hành ra sao, convention nào quan trọng, vùng nào nhạy cảm và bằng chứng nào cần có trước khi báo hoàn thành.

Memory giải quyết một nhu cầu gần nhưng khác: giữ lại những preference hoặc gotcha hữu ích giữa các phiên. Nếu `CLAUDE.md` là kiến thức chung của dự án, memory thường là những điều Claude đã học được trong quá trình làm việc hoặc preference của người dùng.

```mermaid
flowchart TD
  A[Claude Code start] --> B[Đọc CLAUDE.md ở repo]
  B --> C[Đọc rule gần thư mục đang làm]
  C --> D[Đọc memory liên quan]
  D --> E[Áp dụng khi đọc/sửa/chạy test]
```

## Một sổ tay tốt thay đổi cách agent làm việc

Quay lại repo có auth service. Vấn đề không phải Claude không biết chạy test; vấn đề là nó chưa biết lệnh nào phù hợp với task và giới hạn nào team xem là quan trọng.

Một `CLAUDE.md` ngắn có thể cung cấp đúng phần context còn thiếu:

```md
# Commands

- Install: `pnpm install`
- Typecheck: `pnpm typecheck`
- Auth tests: `pnpm test --filter auth`
- Full test suite is slow; prefer focused tests while developing.

# Sensitive files

- Do not edit `.env`, `secrets/**`, or `infra/production/**` without approval.
- When changing `src/auth/**`, run `pnpm test --filter auth` before reporting done.

# PR summary

Include changed behavior, tests run, and remaining risks.
```

Không có dòng nào ở đây dạy Claude cách viết JavaScript. File chỉ ghi những điều riêng của repo mà agent khó suy ra chắc chắn từ code: command nhanh nhất, khu vực cần xin phép và tiêu chuẩn bàn giao.

## `CLAUDE.md`, rules và memory chia việc thế nào

Ba khái niệm này cùng đưa thông tin vào context, nhưng nên giữ vai trò khác nhau:

| Thành phần | Vai trò phù hợp | Ví dụ |
|---|---|---|
| `CLAUDE.md` | Hướng dẫn bền vững, dùng chung cho repo | Command, kiến trúc, sensitive paths, definition of done |
| [Rules trong Claude Code](./3-2-rules-trong-claude-code.md) | Chỉ dẫn nhỏ theo domain hoặc đường dẫn | Rule riêng cho frontend, backend hoặc payment |
| Auto memory | Preference và gotcha hữu ích giữa các phiên | Package này dùng một command test khác thông thường |

Với monorepo, giữ phần chung ở root và đặt hướng dẫn cụ thể gần khu vực code. Một rule cho payment không cần chiếm context khi Claude chỉ sửa docs.

## Điều gì đáng được ghi lại

Nên đưa vào `CLAUDE.md`:

- Lệnh test, build, lint và typecheck thực tế.
- Convention khác với mặc định của framework hoặc ngôn ngữ.
- Kiến trúc hoặc quyết định thiết kế ảnh hưởng đến nhiều task.
- Sensitive paths và hành động cần xin phép.
- Checklist trước khi kết luận hoàn thành.

Không nên đưa vào:

- Tài liệu API dài có thể liên kết tới nguồn khác.
- Mô tả từng file mà Claude có thể tự đọc.
- Lời khuyên chung như “viết code sạch” hoặc “hãy cẩn thận”.
- Thông tin thay đổi quá thường xuyên.
- Secret, token hoặc dữ liệu khách hàng.

Một nguyên tắc hữu ích: nếu Claude có thể tự xác nhận điều đó bằng cách đọc repo trong vài giây, chưa chắc nó cần nằm trong `CLAUDE.md`. Hãy dành context cho những quyết định mà code không tự giải thích được.

## Áp dụng ngay

Dùng prompt này để kiểm tra file hiện tại trước khi thêm nội dung mới:

```text
Hãy đọc CLAUDE.md hiện tại và chỉ ra:
1. Rule nào quá chung chung.
2. Rule nào Claude có thể tự suy ra từ code nên bỏ.
3. Rule nào thiếu command kiểm chứng.
4. Nội dung nào nên chuyển sang rule theo domain hoặc đường dẫn.
5. Đề xuất bản rút gọn dưới 80 dòng.

Chưa sửa file.
```

## Checklist mang theo

- `CLAUDE.md` chỉ giữ kiến thức bền vững và riêng của repo.
- Mỗi yêu cầu quan trọng nên cụ thể và có thể kiểm chứng.
- Rule chuyên biệt được đặt gần domain thay vì dồn hết vào root.
- Memory không trở thành nơi lưu secret hoặc quyết định team chưa thống nhất.
- Khi command, kiến trúc hoặc ranh giới thay đổi, tài liệu được cập nhật cùng code.

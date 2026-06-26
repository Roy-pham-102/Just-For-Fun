# 4.2 Đầu tư vào `CLAUDE.md` và memory

Hãy hình dung team vừa mất nửa giờ vì Claude chạy full test suite cho một thay đổi nhỏ trong auth. Tuần sau, một phiên khác lặp lại đúng lỗi đó. Team sửa prompt, công việc tiếp tục—rồi một tháng sau chuyện tương tự lại xảy ra.

Nếu một sai sót chỉ được sửa trong conversation hiện tại, bài học biến mất khi phiên kết thúc. `CLAUDE.md`, rules và memory là cách biến những bài học có giá trị lâu dài thành context mà Claude nhận được ở lần làm việc tiếp theo.

Mục tiêu không phải ghi lại mọi điều team biết về repo. Một file hướng dẫn tốt chỉ giữ những thông tin Claude khó tự suy ra, thường xuyên cần đến và có thể kiểm chứng.

## Đặt hướng dẫn gần nơi nó được sử dụng

Trong monorepo, một file root không nên gánh toàn bộ quy tắc của frontend, backend và API. Hướng dẫn chung đặt ở root; hướng dẫn chuyên biệt đặt gần khu vực code.

```mermaid
flowchart TD
  Root[repo/CLAUDE.md] --> FE[frontend/CLAUDE.md]
  Root --> BE[backend/CLAUDE.md]
  Root --> API[api/CLAUDE.md]
  FE --> Work[Claude làm việc trong frontend]
```

Cách phân lớp thực dụng:

- Root `CLAUDE.md`: project overview, command chung, sensitive paths và definition of done.
- Nested `CLAUDE.md` hoặc `.claude/rules/`: convention theo package, domain hoặc đường dẫn.
- Memory cá nhân: preference và gotcha local không nên áp dụng cho cả team.
- Agent memory: kiến thức riêng của một subagent, chẳng hạn checklist auth cho security reviewer.

Rule càng gần code đang sửa thì càng nên cụ thể. Một hướng dẫn Playwright của frontend không cần xuất hiện khi Claude đang thay đổi backend migration.

## Rule tốt phải thay đổi được hành vi

Một rule yếu nghe hợp lý nhưng không giúp Claude quyết định phải làm gì:

| Rule yếu | Vì sao yếu | Rule tốt hơn |
|---|---|---|
| Write clean code | Không kiểm chứng được | Keep diffs focused and avoid unrelated refactors |
| Remember security | Quá chung | Do not log tokens, emails, card data, or auth headers |
| Test your work | Thiếu lệnh cụ thể | When changing `src/auth/**`, run `pnpm test --filter auth` |
| Follow our architecture | Không chỉ ra kiến trúc nào | New API handlers must call service layer, not repositories directly |

Một rule đáng giữ thường có ba đặc điểm: chỉ ra phạm vi, mô tả behavior và nêu cách kiểm chứng. Nếu câu chữ không giúp người review phân biệt đúng với sai, nó chỉ tiêu tốn context.

## Biến lỗi lặp lại thành bài học có chọn lọc

Không phải mọi lỗi của Claude đều cần một rule mới. Trước khi cập nhật `CLAUDE.md`, hãy hỏi:

1. Lỗi này có khả năng lặp lại ở nhiều task không?
2. Claude có thể tự suy ra điều đúng từ code hoặc tooling không?
3. Hướng dẫn nên áp dụng cho cả repo hay chỉ một khu vực?
4. Có thể viết nó thành một câu cụ thể, kiểm chứng được không?

Nên cập nhật khi Claude liên tục chạy sai command, sửa nhầm sensitive path, bỏ qua một convention quan trọng hoặc khiến CI fail vì thiếu bước verify rõ ràng.

Không nên cập nhật khi đó chỉ là preference cá nhân, yêu cầu dùng một lần, tài liệu dài có thể liên kết hoặc một rule đã mâu thuẫn với code hiện tại. Hướng dẫn cũ nhưng vẫn nằm trong repo nguy hiểm hơn việc chưa có hướng dẫn: nó khiến agent tự tin làm sai.

## Áp dụng ngay

```text
Hãy đọc CLAUDE.md, các nested CLAUDE.md và `.claude/rules/` hiện tại.

Đề xuất chỉnh sửa để:
1. Bỏ câu quá chung chung hoặc có thể tự suy ra từ code.
2. Thêm command verification bị thiếu.
3. Chuyển rule theo domain/path ra khỏi file root.
4. Thêm rule ngắn cho lỗi vừa xảy ra nếu lỗi có khả năng lặp lại.
5. Giữ mỗi file tập trung và ngắn nhất có thể.

Với mỗi đề xuất, nêu lý do và nơi nên đặt rule.
Chưa sửa file; trả diff đề xuất trước.
```

Sau một sự cố, có thể dùng câu hỏi ngắn hơn:

```text
Lỗi này có nên trở thành hướng dẫn lâu dài không?
Nếu có, hãy đề xuất một rule ngắn, có phạm vi và cách kiểm chứng rõ.
Nếu không, giải thích vì sao prompt của task là đủ.
```

## Checklist mang theo

- Chỉ ghi lại kiến thức riêng của repo và có giá trị lâu dài.
- Root file giữ phần chung; rule chuyên biệt nằm gần domain hoặc path.
- Mỗi rule mô tả behavior hoặc command có thể kiểm chứng.
- Preference cá nhân không bị áp dụng nhầm cho cả team.
- Secret và dữ liệu khách hàng không đi vào memory.
- Rule cũ được cập nhật hoặc xóa khi code và workflow thay đổi.

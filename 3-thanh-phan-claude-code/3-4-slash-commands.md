# 3.4 Slash commands

Có những prompt bạn chỉ dùng một lần. Cũng có những prompt được copy vào mỗi buổi sáng: đọc issue, tìm code liên quan, lập plan, chờ duyệt, sửa nhỏ nhất, chạy test rồi viết summary. Sau lần thứ năm, vấn đề không còn là viết prompt cho hay; vấn đề là team đang lặp lại một thao tác đã đủ ổn định để đặt tên.

Slash command là cách gọi bắt đầu bằng `/` để chạy một chức năng hoặc workflow quen thuộc. Một số slash command là lệnh có sẵn của Claude Code; một số khác là skill có thể gọi trực tiếp. Giao diện `/name` giúp người dùng khởi động đúng quy trình mà không phải nhớ và gõ lại toàn bộ prompt.

```mermaid
flowchart TD
  A[Người dùng gõ /fix-issue 1234] --> B[Command đọc issue]
  B --> C[Tìm file liên quan]
  C --> D[Lập plan]
  D --> E[Sửa code]
  E --> F[Chạy test/lint]
  F --> G[Trả PR summary]
```

## Đặt tên cho một workflow lặp lại

Giả sử team thường xuyên xử lý GitHub issue theo cùng một quy trình. Cách đóng gói được khuyến nghị là tạo skill có thể gọi bằng slash tại `.claude/skills/fix-issue/SKILL.md`:

```md
---
name: fix-issue
description: Fix một GitHub issue theo quy trình có kiểm chứng.
argument-hint: [issue-number]
---

Issue: $ARGUMENTS

Quy trình:
1. Dùng `gh issue view $ARGUMENTS` để đọc issue.
2. Tóm tắt bug, expected behavior và acceptance criteria.
3. Tìm file liên quan, chưa sửa file.
4. Lập plan ngắn và nêu test cần chạy.
5. Sau khi được duyệt, sửa code nhỏ nhất có thể.
6. Thêm hoặc cập nhật regression test.
7. Chạy test liên quan, typecheck nếu có.
8. Trả về summary gồm diff chính, test output và rủi ro còn lại.
```

Cách gọi trở nên ngắn và khó dùng sai hơn:

```bash
/fix-issue 1234
```

Giá trị của slash workflow không nằm ở việc tiết kiệm vài lần copy-paste. Nó tạo một điểm vào thống nhất: hai người trong team dùng cùng lệnh sẽ bắt đầu bằng cùng checklist và mong đợi cùng loại đầu ra.

Các file cũ trong `.claude/commands/` vẫn hoạt động và cũng tạo lệnh `/name`, nhưng custom commands đã được hợp nhất vào skills. Với nội dung mới, skills thường là lựa chọn tốt hơn vì có thể đi kèm file hỗ trợ và nhiều tùy chọn điều khiển invocation.

## Command nên điều phối, không nên chứa cả thế giới

Slash command phù hợp với workflow ngắn hoặc thao tác session thường dùng. Claude Code có các command built-in và các bundled skills cùng xuất hiện qua giao diện `/`; danh sách cụ thể có thể thay đổi theo phiên bản.

Một slash workflow bắt đầu có mùi khi file ngày càng dài, trộn domain knowledge, script, nhiều vai trò review và hàng loạt ngoại lệ. Khi đó, skill gọi bằng slash nên giữ phần điều phối ngắn, còn lượt review chuyên trách chuyển sang subagent và tài liệu hỗ trợ được tách thành file riêng trong thư mục skill.

Một cách phân biệt thực dụng:

- Slash invocation trả lời: “Tôi muốn bắt đầu workflow nào?”
- Skill trả lời: “Workflow đó được đóng gói với hướng dẫn và tài nguyên gì?”
- Subagent trả lời: “Ai sẽ thực hiện một lượt phân tích chuyên trách?”

## Áp dụng ngay

```text
Hãy tìm các prompt hoặc workflow đang được lặp lại trong docs, issue template
và lịch sử làm việc của repo.

Với mỗi ứng viên skill gọi bằng slash, nêu:
- tên command;
- argument cần nhận;
- các bước điều phối;
- điểm phải chờ người dùng;
- đầu ra cuối cùng;
- tài liệu hoặc script nào nên tách thành tài nguyên của skill.

Chưa tạo file.
```

## Checklist mang theo

- Slash workflow giải quyết một nhu cầu được lặp lại thật sự.
- Tên và argument giúp người dùng đoán được cách gọi.
- Các bước có điểm dừng trước thay đổi nhạy cảm.
- Đầu ra cuối cùng được mô tả rõ.
- Domain knowledge dài hoặc checklist dùng chung được chuyển sang skill.
- Skill gọi bằng slash không tự mở rộng quyền, deploy hoặc push ngoài ý muốn.

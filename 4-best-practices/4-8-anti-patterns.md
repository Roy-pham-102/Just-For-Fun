# 4.8 Anti-patterns và tips cần tránh hiểu sai

Hãy hình dung một team vừa khám phá Claude Code và quyết định “làm cho đúng bài”: tạo nhiều skills, mở vài MCP server, cho ba agent chạy song song và thêm hook tự động sửa mọi lỗi. Trên giấy, hệ thống trông rất trưởng thành. Trong thực tế, một task nhỏ tạo ra nhiều context hơn code, quyền truy cập khó audit và những diff không ai chắc agent nào chịu trách nhiệm.

Best practice không phải danh sách tính năng cần bật. Mỗi kỹ thuật chỉ có ích khi nó giải quyết một vấn đề team đã hiểu. Dùng quá sớm hoặc quá rộng thường biến guardrail thành ma sát và automation thành rủi ro.

```mermaid
flowchart LR
  A[Task chưa rõ] --> B[Thêm nhiều công cụ]
  B --> C[Context và quyền phình to]
  C --> D[Diff khó kiểm soát]
  D --> E[Quay lại: thu nhỏ scope]
  E --> F[Plan + verify trước]
```

## Anti-pattern 1: đóng gói trước khi hiểu

Một prompt mới dùng một lần chưa phải workflow. Nếu lập tức biến nó thành skill, subagent hoặc plugin, team sẽ đóng băng cả những bước thừa và giả định chưa được kiểm chứng.

Dấu hiệu thường gặp:

- Skill chỉ phục vụ một issue.
- `CLAUDE.md` chứa cả quy trình dài thay vì kiến thức bền vững.
- Nhiều file orchestration nhưng không ai dùng lại.
- Cùng một checklist bị sao chép vào command, skill và agent.

Cách sửa: quay về prompt thường. Chạy workflow vài lần, bỏ phần thừa, xác định đầu ra và điểm phê duyệt, rồi mới đóng gói phiên bản nhỏ nhất.

## Anti-pattern 2: tăng tốc trước khi có khả năng kiểm soát

Chạy nhiều Claude song song nghe như cách nhân năng suất. Nếu repo thiếu test, task chạm cùng file hoặc không có người tổng hợp, nó chỉ nhân số diff cần giải thích.

Tương tự, mở quyền rộng để agent bớt hỏi có thể làm task nhanh hơn trong vài phút nhưng tăng rủi ro install, push, secret access hoặc external write ngoài ý muốn.

Quy tắc đơn giản: chỉ tăng concurrency và autonomy sau khi có ranh giới task, verification và owner rõ.

## Anti-pattern 3: biến context thành kho chứa mọi thứ

`CLAUDE.md` dài không đồng nghĩa Claude hiểu repo tốt hơn. Rules mâu thuẫn, docs cũ và lời khuyên chung khiến tín hiệu quan trọng chìm trong nhiễu.

Nếu Claude tiếp tục sai dù hướng dẫn ngày càng dài, đừng thêm một đoạn nữa. Hãy audit:

- Rule có cụ thể và kiểm chứng được không?
- Nó có đúng phạm vi không?
- Có trùng hoặc mâu thuẫn với nơi khác không?
- Đây là hướng dẫn hay một hành động cần permission/hook enforce?

Context tốt là context được chọn lọc.

## Anti-pattern 4: automation che mất failure

Một hook chạy lint rồi thêm `|| true`, một script tự sửa output hoặc một agent tuyên bố test pass mà không đưa bằng chứng đều có cùng vấn đề: hệ thống trông trơn tru vì tín hiệu lỗi đã bị giấu.

Automation nên làm failure xuất hiện sớm và dễ hiểu hơn. Không dùng hook để tự deploy, migration hoặc merge. Không tắt rule, suppress type error hoặc bỏ qua test chỉ để đưa workflow về màu xanh.

## Anti-pattern 5: tin bằng chứng không phù hợp

Test pass không chứng minh UI đúng layout. Typecheck không chứng minh bug runtime đã hết. Screenshot không chứng minh API authorization an toàn. Và không bằng chứng nào thay thế việc đọc diff.

Hãy chọn evidence theo behavior thay đổi, rồi vẫn review scope và rủi ro. “Có verification” chưa đủ; verification phải có khả năng bắt đúng loại lỗi đang quan tâm.

## Một prompt xấu và cách thu nhỏ nó

Chưa tốt:

```text
Hãy dùng subagents, MCP, auto mode để refactor toàn bộ auth module.
```

Prompt này quyết định công cụ trước khi hiểu vấn đề, mở scope toàn module và không nói bằng chứng nào cần có.

Tốt hơn:

```text
Chỉ research auth module trước.
Dùng subagent read-only nếu cần scan rộng.
Chưa sửa file.

Trả về:
- flow hiện tại;
- vấn đề đã xác nhận;
- plan chia thành PR nhỏ;
- regression test cần có;
- rủi ro bảo mật;
- quyền hoặc dữ liệu ngoài repo thực sự cần thiết.
```

## Áp dụng ngay

```text
Hãy audit workflow hiện tại để tìm dấu hiệu over-engineering.

Kiểm tra:
- thành phần nào chưa được dùng lại;
- rule nào quá chung hoặc mâu thuẫn;
- quyền hoặc MCP nào rộng hơn nhu cầu;
- hook nào che failure hoặc có side effect lớn;
- task nào đang chạy song song nhưng không độc lập;
- verification nào không chứng minh behavior thay đổi.

Đề xuất những thứ có thể xóa hoặc thu nhỏ trước khi thêm công cụ mới.
```

## Checklist mang theo

- Tự động hóa việc đã hiểu rõ, không tự động hóa sự mơ hồ.
- Đóng gói sau khi workflow lặp lại và ổn định.
- Tăng song song sau khi có test, ranh giới và người tổng hợp.
- Mở quyền theo nhu cầu nhỏ nhất và khả năng đảo ngược.
- Context ngắn, cụ thể và không mâu thuẫn.
- Failure được hiển thị rõ, không bị suppress để tạo cảm giác thành công.
- Nếu không verify được, không coi task là hoàn thành.

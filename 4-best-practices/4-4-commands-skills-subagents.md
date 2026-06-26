# 4.4 Commands, skills, subagents: chọn đúng công cụ

Một prompt tốt thường bắt đầu rất vô tư. Team dùng nó để sửa issue, rồi copy lại cho issue tiếp theo. Sau vài tuần, prompt có thêm checklist regression test, quy ước API, security review và PR summary. Cuối cùng, không ai còn nhớ phần nào là workflow, phần nào là kiến thức domain và phần nào cần một reviewer độc lập.

Đây là lúc nên đóng gói—nhưng không phải bằng cách nhét mọi thứ vào một file lớn hơn.

Cách chọn công cụ đơn giản nhất là nhìn vào trách nhiệm:

```text
Prompt = yêu cầu cụ thể của task hôm nay
Skill = hướng dẫn hoặc workflow dùng lại, có thể gọi bằng /name
Subagent = một vai trò chạy trong context riêng
```

Custom commands đã được hợp nhất vào skills. File cũ trong `.claude/commands/` vẫn hoạt động và tạo slash command, nhưng với nội dung mới, `.claude/skills/<name>/SKILL.md` thường là lựa chọn tốt hơn vì hỗ trợ file đi kèm, invocation control và subagent execution.

## Bắt đầu bằng prompt, đóng gói sau khi hiểu workflow

```mermaid
flowchart TD
  A[Việc này đã lặp lại ổn định?] -->|Chưa| B[Prompt thường]
  A -->|Rồi| C{Là hướng dẫn hoặc quy trình dùng lại?}
  C -->|Có| D[Skill]
  C -->|Không| B
  D --> E{Cần context hoặc vai trò riêng?}
  E -->|Có| F[Skill gọi subagent hoặc subagent riêng]
  E -->|Không| G[Skill chạy trong session hiện tại]
```

Đừng tạo skill cho một workflow chưa ổn định. Prompt thường rẻ hơn để sửa, dễ quan sát điểm thừa và giúp team hiểu điều gì thật sự lặp lại. Khi các bước, đầu ra và điểm phê duyệt đã rõ, skill mới bắt đầu mang lại giá trị.

## Từ prompt sửa issue đến skill gọi bằng slash

Ban đầu, team có thể dùng:

```text
Hãy đọc issue 1234, research code liên quan, lập plan, chờ duyệt,
sửa nhỏ nhất, chạy test liên quan và viết PR summary.
```

Khi workflow đã lặp lại đủ nhiều, tạo `.claude/skills/fix-issue/SKILL.md` và gọi:

```text
/fix-issue 1234
```

Skill giữ các bước ổn định:

```text
1. Đọc issue.
2. Research code và tests.
3. Trả plan cùng rủi ro.
4. Chờ duyệt.
5. Sửa code và regression test.
6. Verify.
7. Viết PR summary.
```

Nếu đây là workflow chỉ nên do người dùng khởi động, cấu hình skill để không tự invoke. Một slash entry point không được đồng nghĩa với quyền tự chạy install, push hoặc deploy.

## Dùng skill cho kiến thức lặp lại

Task nào chạm REST API cũng cần cùng convention: validate input, response shape, pagination, error format và contract test. Đừng chép checklist này vào từng prompt; đặt nó trong skill `api-conventions`.

```text
Khi sửa hoặc thêm endpoint API:
- Validate input trước service logic.
- Response list phải có items và nextCursor.
- Error dùng shape { code, message }.
- Cập nhật OpenAPI nếu contract đổi.
- Chạy pnpm test --filter api.
```

Skill có thể chứa cả reference content lẫn task workflow, nhưng nên giữ phần chính ngắn. Template, ví dụ và script dài có thể tách thành file hỗ trợ để chỉ được tải khi cần.

## Dùng subagent khi cần một góc nhìn riêng

Subagent không phải phiên bản “mạnh hơn” của skill. Nó hữu ích khi nhiệm vụ cần context riêng, tool riêng hoặc một lượt đánh giá độc lập.

```text
Subagent: security-reviewer
Nhiệm vụ: đọc diff, tìm rủi ro auth/session/input/logging.
Tools: read-only, không sửa file.
Đầu ra: findings theo severity, file liên quan, câu hỏi còn mở.
```

Một skill có thể chạy trong forked subagent context khi cần. Điều quan trọng là vai trò phải hẹp và kết quả vẫn quay về main session hoặc người dùng để tổng hợp.

## Áp dụng ngay

```text
Hãy phân tích workflow sau: [dán prompt hoặc checklist].

Đề xuất cấu trúc tối giản:
- phần nào chỉ thuộc task hiện tại và nên ở prompt;
- phần nào lặp lại và nên thành skill;
- skill có cần gọi bằng slash hay auto invoke;
- phần nào cần subagent/context riêng;
- tools tối thiểu;
- điểm phải chờ người dùng;
- đầu ra và verification.

Ưu tiên một skill nhỏ trước khi tách thêm thành phần.
Chưa tạo file.
```

## Checklist mang theo

- Prompt được thử và ổn định trước khi đóng gói.
- Workflow mới ưu tiên skills; `.claude/commands/` chỉ là tương thích cũ.
- Skill có trigger, phạm vi, đầu ra và verification rõ.
- Supporting files giữ nội dung dài khỏi `SKILL.md` chính.
- Subagent chỉ dùng khi cần context, tools hoặc góc nhìn độc lập.
- Mỗi thành phần có một trách nhiệm; không tạo orchestration chỉ để trông “agentic”.

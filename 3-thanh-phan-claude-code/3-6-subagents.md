# 3.6 Subagents

Một task lớn thường kéo conversation chính theo nhiều hướng: phải scan repo để hiểu codepath, review bảo mật, soi test thiếu rồi mới tổng hợp plan. Nếu một agent giữ tất cả các vai trò trong cùng context, kết quả dễ trở thành một dòng suy nghĩ dài, nơi finding nghiên cứu và quyết định implementation trộn vào nhau.

Subagent là một agent phụ được giao vai trò hẹp. Nó giống việc nhờ một người khác trong team đọc code với một câu hỏi cụ thể, sau đó trả findings về cho người điều phối.

```mermaid
flowchart TB
  M[Main Claude session] --> A[Explore agent
đọc nhiều file]
  M --> B[Security reviewer
chỉ review rủi ro]
  M --> C[Test reviewer
soi test thiếu]
  A --> R[Tổng hợp findings]
  B --> R
  C --> R
  R --> M
```

## Tách góc nhìn mà không tách trách nhiệm

Giả sử diff hiện tại thay đổi auth và session. Main agent có thể gọi một security reviewer chỉ với quyền đọc:

```md
---
name: security-reviewer
description: Review diff để tìm rủi ro bảo mật. Dùng khi thay đổi auth, input validation, logging hoặc dependency.
tools: Read, Grep, Glob
---

Bạn là security reviewer. Chỉ đọc code và báo cáo, không sửa file.

Kiểm tra:
- Injection: SQL, XSS, command injection.
- Auth/authz: thiếu kiểm tra quyền, session fixation, token expiry.
- Secret: token, password, key bị commit hoặc log ra.
- Data exposure: trả dữ liệu quá mức trong API response.
- Dependency mới: package có cần thiết không.

Đầu ra:
- Findings theo mức High/Medium/Low.
- File và dòng liên quan nếu có.
- Test hoặc kiểm tra nên bổ sung.
```

Prompt gọi subagent giữ nhiệm vụ thật hẹp:

```text
Use the security-reviewer subagent to review the current diff.
Focus on src/auth and src/session. Do not edit files.
```

Tool giới hạn là một phần của thiết kế. Reviewer không cần quyền edit, và explore agent thường chỉ cần đọc, tìm kiếm. Ít quyền hơn giúp vai trò rõ hơn và giảm khả năng một lượt phân tích vô tình thay đổi workspace.

## Song song chỉ hữu ích khi câu hỏi độc lập

Có thể giao song song một lượt scan code, một lượt review security và một lượt soi test nếu chúng chỉ tạo findings. Không nên tách các phần phụ thuộc chặt—chẳng hạn một agent đổi contract trong khi agent khác implement consumer dựa trên contract chưa chốt.

Subagent cũng không tự giải quyết vấn đề tổng hợp. Main agent hoặc người dùng vẫn phải:

- Đọc finding và kiểm tra nguồn.
- Loại bỏ kết luận trùng hoặc mâu thuẫn.
- Quyết định finding nào ảnh hưởng plan.
- Chạy verification trên kết quả cuối cùng.

## Áp dụng ngay

```text
Task này cần các góc nhìn sau: [mô tả task].

Hãy đề xuất tối đa 3 subagent thực sự độc lập. Với mỗi subagent, nêu:
- câu hỏi duy nhất cần trả lời;
- phạm vi file;
- tools tối thiểu;
- đầu ra mong muốn;
- việc tuyệt đối không được làm;
- ai sẽ tổng hợp kết quả.

Chưa gọi subagent.
```

## Checklist mang theo

- Mỗi subagent có một vai trò và câu hỏi rõ.
- Tools được giới hạn theo nhiệm vụ, ưu tiên read-only cho review.
- Các task song song không cùng sửa một behavior hoặc file.
- Finding có bằng chứng, file hoặc dòng liên quan khi có thể.
- Main agent hoặc người dùng chịu trách nhiệm tổng hợp.
- Kết luận của subagent không được tự động xem là đúng hoặc tự động merge.

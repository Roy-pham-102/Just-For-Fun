# 3.9 Workflow: ghép các bước thành quy trình

Hãy hình dung một tình huống giả định: bạn nhờ Claude sửa một lỗi đăng nhập. Claude đọc vài file, nhanh chóng tìm thấy đoạn code đáng ngờ rồi bắt đầu chỉnh sửa. Mười phút sau, lỗi cũ có vẻ đã hết, nhưng diff lại chạm sang session, middleware và cấu hình logging. Bạn không còn chắc thay đổi nào thực sự cần thiết, test nào đã chạy, hay một lỗi khác vừa được tạo ra.

Vấn đề không hẳn nằm ở khả năng viết code của Claude. Vấn đề là yêu cầu ban đầu chỉ mô tả **đích đến**, nhưng không quy định **cách đi đến đó**.

Workflow lấp khoảng trống này. Nó biến một yêu cầu mở thành một chuỗi bước có thứ tự, đầu ra và điểm dừng rõ ràng. Claude vẫn có không gian để phân tích, nhưng không được vừa đoán vừa sửa rồi tự tuyên bố hoàn thành.

```mermaid
flowchart LR
  A[Việc cần làm] --> B[Hiểu bối cảnh]
  B --> C[Lập plan]
  C --> D[Sửa nhỏ]
  D --> E[Verify]
  E --> F[Review]
  F --> G[PR summary]
```

## Workflow không nhất thiết phải là một hệ thống phức tạp

Với người mới, workflow tốt nhất thường chỉ là một prompt viết rõ các bước. Ta chưa cần tạo command, skill hay subagent ngay từ đầu.

Ví dụ, thay vì nói:

```text
Sửa lỗi refresh token giúp tôi.
```

Ta có thể đặt đường ray cho công việc:

```text
Hãy làm theo workflow:
1. Đọc code liên quan, chưa sửa file.
2. Tóm tắt nguyên nhân hoặc cách hệ thống đang chạy.
3. Đề xuất plan nhỏ, nêu file sẽ sửa và test sẽ chạy.
4. Chờ tôi duyệt plan.
5. Sau khi duyệt, sửa code.
6. Chạy verify và báo kết quả.
7. Tự review diff, nêu rủi ro còn lại.
```

Điểm quan trọng không phải Claude có tuân thủ đúng tên gọi của từng bước hay không. Điều quan trọng là mỗi giai đoạn tạo ra một thứ người dùng có thể kiểm tra: một bản tóm tắt hiện trạng, một plan, một diff, kết quả test hoặc danh sách rủi ro.

## Từ prompt dùng một lần đến workflow dùng lại

Giả sử team thường xuyên xử lý bug từ issue. Lần đầu, một prompt có thứ tự là đủ. Sau vài lần, team nhận ra mình luôn lặp lại cùng một chuỗi:

```text
Issue -> Research -> Plan -> Fix -> Test -> PR summary
```

Đây là lúc các thành phần Claude Code bắt đầu có ích. Không phải vì workflow cần “nâng cấp”, mà vì một số phần đã đủ ổn định để tái sử dụng:

- Prompt mô tả quy trình cho một task cụ thể.
- Command lưu một chuỗi thao tác được dùng thường xuyên.
- Skill mang theo convention hoặc checklist áp dụng cho nhiều task.
- Subagent đảm nhận một góc nhìn riêng như nghiên cứu, review hoặc security.
- Hook tự động chạy những kiểm tra không nên bị quên.
- MCP cung cấp context từ issue tracker, tài liệu, Figma hoặc GitHub.

Ta có thể hình dung chúng như các vai trò khác nhau trong cùng một dây chuyền. Command khởi động quy trình, skill nhắc các quy tắc chuyên môn, subagent tạo một lượt đánh giá độc lập, hook bảo đảm bước máy móc được chạy, còn MCP đưa dữ liệu bên ngoài vào đúng lúc.

Không phải workflow nào cũng cần đủ sáu thành phần. Nếu một prompt đơn giản đã giải quyết được việc, thêm orchestration chỉ làm tăng số thứ cần hiểu và bảo trì.

## Một tình huống được nâng cấp dần

Quay lại lỗi refresh token. Ở lần xử lý đầu tiên, workflow có thể chỉ là:

```text
Mục tiêu: user bị logout sau 30 phút dù refresh token còn hạn.

Workflow:
1. Research src/auth, src/session và test auth. Chưa sửa file.
2. Nêu flow token hiện tại bằng 5-7 dòng.
3. Plan sửa nhỏ nhất, thêm regression test.
4. Sau khi tôi duyệt, implement.
5. Chạy pnpm test --filter auth.
6. Review diff theo auth/security/session.
```

Nếu loại bug này xuất hiện nhiều lần, team có thể đóng gói phần lặp lại:

```text
Command: /fix-auth-bug [issue-id]
Skill: regression-test
Subagent: security-reviewer chỉ đọc diff và báo findings
Hook: chạy secret scan trước khi chuẩn bị PR
```

Workflow lúc này không thay đổi về bản chất. Nó vẫn đi từ hiểu vấn đề đến tạo bằng chứng. Khác biệt là các bước lặp lại đã được đặt tên, lưu lại và giao cho đúng công cụ.

## Khi nào chỉ cần prompt thường

Không phải task nào cũng đáng để dựng workflow. Một prompt trực tiếp thường phù hợp khi việc nhỏ, ít rủi ro và đầu ra dễ kiểm tra, chẳng hạn:

- Giải thích một hàm.
- Sửa typo trong docs.
- Thêm một test nhỏ khi đã biết rõ file.
- Đổi copy UI không chạm logic.

```text
Hãy giải thích hàm calculateInvoiceTotal trong src/billing.
Tập trung vào input, output và case dễ sai. Không sửa file.
```

Ngược lại, nên chuẩn hóa workflow khi công việc lặp lại, đi qua nhiều bước hoặc dễ gây lỗi nếu bỏ sót một bước. Các ví dụ điển hình là sửa bug từ issue, thêm endpoint, review diff trước PR, cập nhật docs từ code hoặc thay đổi auth và payment.

## Áp dụng ngay

Khi thiết kế một workflow mới, hãy bắt đầu bằng bốn câu hỏi:

1. Claude cần đọc gì trước khi hành động?
2. Đầu ra nào cần được người dùng duyệt?
3. Bằng chứng nào chứng minh thay đổi hoạt động?
4. Rủi ro nào cần một lượt review riêng?

Sau đó dùng mẫu tối giản:

```text
Mục tiêu: [kết quả cần đạt]
Bối cảnh: [issue, file, log hoặc link liên quan]
Giới hạn: [những gì không được thay đổi]

Workflow:
1. Research hiện trạng, chưa sửa file.
2. Tóm tắt phát hiện và giả định.
3. Lập plan nhỏ, nêu file và cách verify.
4. Chờ duyệt trước khi sửa.
5. Thực hiện đúng plan.
6. Chạy verification và báo bằng chứng.
7. Review diff, nêu rủi ro còn lại.
```

## Checklist mang theo

- Bắt đầu bằng prompt rõ bước; chỉ đóng gói khi quy trình thực sự lặp lại.
- Mỗi bước phải tạo ra một đầu ra có thể đọc hoặc kiểm tra.
- Luôn có điểm dừng trước thay đổi lớn, nhạy cảm hoặc khó đảo ngược.
- Workflow phải kết thúc bằng evidence: test, lint, screenshot, log hoặc diff review.
- Nếu Claude bắt đầu sửa nhiều hơn plan, quay lại bước lập kế hoạch.
- Chỉ thêm command, skill, subagent, hook hoặc MCP khi chúng loại bỏ một phần lặp lại rõ ràng.

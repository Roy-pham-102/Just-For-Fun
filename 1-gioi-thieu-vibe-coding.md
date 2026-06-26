# 1. Giới thiệu về vibe coding và coding agent

Hãy hình dung bạn có một ý tưởng nhỏ vào tối cuối tuần: một trang web theo dõi chi tiêu cá nhân. Thay vì tự tạo project, viết từng component và tra từng lỗi, bạn mô tả điều muốn thấy. AI dựng giao diện, bạn chạy thử, gửi lại lỗi, rồi tiếp tục yêu cầu thay đổi. Chỉ sau một lúc, một ứng dụng đã xuất hiện dù bạn gần như không chạm vào code.

Cảm giác ấy—ý tưởng chuyển thành phần mềm qua một cuộc hội thoại—là lý do “vibe coding” trở thành một cách nói hấp dẫn. Nhưng chính sự nhẹ nhàng đó cũng tạo ra câu hỏi quan trọng: bạn đang dùng AI để khám phá một ý tưởng, hay đang chuẩn bị đưa code mà mình chưa hiểu vào một hệ thống thật?

Tài liệu này giữ lại tốc độ và khả năng thử nghiệm của vibe coding, nhưng đặt nó trong một workflow kỹ thuật có research, plan, verification và human review. Nói cách khác: ta có thể bắt đầu từ “vibe”, nhưng không ship production chỉ dựa vào cảm giác.

## 1.1 Vibe coding là gì

Theo nghĩa hẹp ban đầu, vibe coding mô tả cách làm phần mềm bằng việc nói điều mình muốn, để AI tạo code, chạy thử rồi tiếp tục điều chỉnh theo kết quả—đôi khi không đọc kỹ diff hoặc không hiểu toàn bộ code bên dưới. Cách này đặc biệt hấp dẫn với prototype, dự án thử nghiệm và những lúc mục tiêu là khám phá nhanh một ý tưởng.

Trong thực tế, cụm từ này cũng thường được dùng rộng hơn cho mọi hình thức viết phần mềm bằng ngôn ngữ tự nhiên. Vì vậy, cần phân biệt hai cách làm:

- **Vibe coding thuần túy:** ưu tiên flow và kết quả nhìn thấy được; chấp nhận mức hiểu code thấp hơn.
- **AI-assisted hoặc agentic coding có kiểm soát:** AI vẫn viết phần lớn code, nhưng con người yêu cầu plan, đọc diff, chạy test và hiểu thay đổi trước khi chấp nhận.

Tài liệu này tập trung vào cách thứ hai. Claude Code không chỉ là nơi nhập prompt; nó có thể đọc repo, chỉnh file và chạy công cụ thật. Sức mạnh đó chỉ hữu ích lâu dài khi được đặt trong một vòng lặp có kiểm soát:

```mermaid
flowchart LR
  A[Ý tưởng hoặc ticket] --> B[Viết yêu cầu rõ]
  B --> C[Claude đọc repo]
  C --> D[Claude lập plan]
  D --> E[Kỹ sư duyệt phạm vi]
  E --> F[Claude sửa code]
  F --> G[Claude chạy test/build/lint]
  G --> H[Kỹ sư review diff]
```

Hãy xem một yêu cầu sửa login. Phiên bản đầu tiên nghe tự nhiên, nhưng để agent tự đoán gần như mọi thứ:

```text
Sửa login.
```

Phiên bản tốt hơn không cần dài dòng; nó chỉ làm rõ symptom, phạm vi, thứ tự và bằng chứng:

```text
Người dùng bị logout sau 30 phút và không refresh được token.
Hãy đọc src/auth, src/session và test liên quan.

Đầu tiên chỉ phân tích root cause và lập plan, chưa sửa file.
Sau khi được duyệt:
- thêm regression test cho case token hết hạn;
- sửa code nhỏ nhất có thể;
- chạy pnpm test --filter auth và báo output chính.

Không đổi public API và không thêm dependency.
```

Khác biệt không nằm ở việc prompt thứ hai “thông minh” hơn. Nó tạo ra các điểm mà con người có thể kiểm tra trước khi agent đi quá xa.

## 1.2 Coding agent khác chatbot ở đâu

Một chatbot thường trả lời bằng văn bản. Coding agent có thể hành động trong môi trường phát triển: tự tìm file, sửa workspace, chạy shell, đọc issue và tạo diff. Nó không chỉ nói “bạn có thể thử sửa dòng này”; nó có thể trực tiếp thay đổi dòng đó.

| Khía cạnh | Chatbot | Coding agent |
|---|---|---|
| Bối cảnh | Chủ yếu dựa vào nội dung được gửi vào chat | Có thể tự tìm file, test và cấu hình liên quan |
| Code | Gợi ý snippet hoặc giải thích | Có thể chỉnh file trong workspace |
| Công cụ | Thường mô tả lệnh cần chạy | Có thể chạy test, lint, build và script |
| Tích hợp | Giới hạn trong conversation | Có thể dùng git, browser, MCP, issue tracker |
| Đầu ra | Câu trả lời | Diff, command output, tài liệu hoặc PR summary |

```mermaid
flowchart TB
  U[Người dùng] -->|Mục tiêu + ràng buộc| A[Claude Code]
  A -->|Read / Search| R[Repo]
  A -->|Edit / Write| D[Diff]
  A -->|Shell| T[Test, lint, build]
  A -->|MCP| X[Jira, GitHub, Figma, docs]
  D --> V[Kỹ sư review]
  T --> V
```

Khả năng hành động thay đổi bản chất của rủi ro. Một chatbot trả lời sai có thể làm bạn mất thời gian. Một agent hành động sai có thể sửa nhầm file, thêm dependency không cần thiết, chạy lệnh nguy hiểm hoặc đưa dữ liệu nhạy cảm ra ngoài phạm vi dự kiến.

Vì thế, prompt cho coding agent nên giống một task brief hơn là một câu hỏi ngẫu hứng. Nó cần mục tiêu, phạm vi, giới hạn, quyền và cách chứng minh kết quả.

## 1.3 Khi nào nên và không nên dùng

Coding agent hoạt động tốt nhất khi nhiệm vụ có một vòng phản hồi rõ: agent có thể đọc hiện trạng, tạo thay đổi nhỏ và kiểm tra kết quả bằng test, build, screenshot hoặc diff review.

Các nhiệm vụ phù hợp gồm:

- Tìm hiểu một codepath trong repo.
- Sửa bug có symptom hoặc cách tái hiện rõ.
- Thêm test, cập nhật docs hoặc refactor nhỏ.
- Tạo bản nháp cho feature đã có acceptance criteria.
- Review diff theo checklist về scope, test và security.

Ví dụ, thêm test cho `validateEmail` là một task hẹp, dễ kiểm chứng:

```text
Hãy thêm test cho hàm validateEmail với các case:
- user@example.com -> true
- invalid -> false
- user@.com -> false

Chạy test liên quan và báo kết quả.
```

Ngược lại, mức kiểm soát cần tăng khi task chạm auth, payment, production data, migration, secret, hạ tầng hoặc dependency lớn. Điều này không luôn có nghĩa là “không dùng Claude”; thường nó có nghĩa là chỉ giao bước research trước, thu hẹp quyền và giữ quyết định rủi ro ở con người.

| Tình huống | Cách dùng phù hợp |
|---|---|
| Thêm test cho hàm thuần | Cho agent implement và chạy test liên quan |
| Sửa refresh token | Research và regression test trước; review security sau |
| Tối ưu payment service | Phân tích bottleneck và plan trước, chưa sửa |
| Chạy migration production | Không tự động; cần backup, phê duyệt và operator chịu trách nhiệm |

Một yêu cầu quá rộng:

```text
Hãy tối ưu toàn bộ hệ thống thanh toán.
```

Có thể thu nhỏ thành:

```text
Chỉ phân tích luồng thanh toán hiện tại, chưa sửa file.

Liệt kê:
- file và service chính;
- bottleneck có bằng chứng;
- test và observability hiện có;
- rủi ro về dữ liệu, idempotency và rollback;
- plan chia thành các thay đổi nhỏ.
```

## Áp dụng ngay

Trước khi giao một task cho coding agent, dùng mẫu ngắn này:

```text
Mục tiêu: [behavior hoặc kết quả cần đạt]
Bối cảnh: [symptom, ticket, log hoặc file liên quan]
Phạm vi: [khu vực cần đọc hoặc sửa]
Giới hạn: [không đổi gì, không dùng quyền gì]
Verification: [test, build, screenshot hoặc diff review]

Bắt đầu bằng research và plan. Chưa sửa file cho đến khi phạm vi rõ.
```

## Checklist mang theo

- Phân biệt prototype “vibe coding” với code cần bảo trì hoặc đưa vào production.
- Coding agent có thể hành động, nên prompt phải nêu quyền và giới hạn.
- Task tốt có symptom, phạm vi và bằng chứng kiểm chứng rõ.
- Task nhạy cảm bắt đầu bằng research, không bắt đầu bằng quyền rộng.
- AI có thể tạo diff; con người vẫn phải hiểu, review và chịu trách nhiệm cho thay đổi.

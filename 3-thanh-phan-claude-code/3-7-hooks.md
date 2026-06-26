# 3.7 Hooks

Một rule có thể nhắc Claude không sửa `.env`. Nhưng nếu đây là ranh giới quan trọng, team không nên đặt toàn bộ niềm tin vào việc agent luôn nhớ đúng câu đó trong mọi task. Tương tự, lời nhắc “hãy chạy lint sau khi edit” rất dễ bị bỏ qua khi conversation dài.

Hook biến một yêu cầu như vậy thành hành động tự động tại một thời điểm cụ thể: trước khi dùng tool, sau khi sửa file hoặc trước khi agent kết thúc.

```mermaid
flowchart TD
  A[Claude chuẩn bị sửa file] --> B{PreToolUse hook}
  B -->|file an toàn| C[Sửa file]
  B -->|.env hoặc secrets| X[Chặn]
  C --> D{PostToolUse hook}
  D --> E[Chạy formatter/lint]
  E --> F{Stop hook}
  F -->|test pass| G[Kết thúc]
  F -->|test fail| H[Yêu cầu Claude sửa tiếp]
```

## Từ lời nhắc thành chốt kiểm tra

Giả sử team muốn chặn sensitive files và chạy lint sau khi edit. Cấu hình minh họa trong `.claude/settings.json` có thể gắn script vào đúng sự kiện:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "node .claude/hooks/block-sensitive-files.js"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "pnpm lint --fix --quiet"
          }
        ]
      }
    ]
  }
}
```

Script `block-sensitive-files.js` có thể từ chối các path như:

```text
.env
.env.*
secrets/**
infra/production/**
```

PreToolUse phù hợp để kiểm tra trước hành động. PostToolUse phù hợp cho bước cơ học sau thay đổi. Stop hook có thể ngăn agent kết thúc nếu verification bắt buộc chưa đạt.

## Hook nên nhỏ, nhanh và dễ đoán

Hook chạy tự động nên mọi chi phí hoặc side effect của nó sẽ lặp lại nhiều lần. Một formatter nhanh sau edit có thể hợp lý; full test suite 20 phút sau mỗi lần ghi file thì không. Một hook khó đoán cũng khiến agent và người dùng khó hiểu vì sao thao tác bị chặn.

Không nên dùng hooks để:

- Tự deploy production.
- Tự chạy migration thật.
- Tự merge PR.
- Gửi dữ liệu nhạy cảm ra ngoài.
- Tự sửa finding bảo mật mà không có review.

Những hành động này có tác động bên ngoài hoặc khó đảo ngược, nên cần một workflow có phê duyệt rõ thay vì automation âm thầm.

## Áp dụng ngay

```text
Hãy audit các bước team thường xuyên quên trong workflow hiện tại.

Phân loại từng bước thành:
- Rule: chỉ cần hướng dẫn.
- PreToolUse hook: cần kiểm tra trước hành động.
- PostToolUse hook: bước cơ học sau hành động.
- Stop hook: điều kiện phải đạt trước khi kết thúc.
- Không nên tự động hóa: side effect hoặc rủi ro quá lớn.

Với hook đề xuất, nêu matcher, command, thời gian chạy dự kiến và failure behavior.
Chưa sửa settings.
```

## Checklist mang theo

- Hook giải quyết một bước lặp lại và thực sự cần enforce.
- Matcher hẹp, tránh chạy trên thao tác không liên quan.
- Command nhanh, deterministic và có thông báo lỗi rõ.
- Hook không đọc hoặc gửi dữ liệu nhạy cảm ngoài ý muốn.
- Deploy, migration, merge và external write vẫn có phê duyệt của người dùng.
- Có cách debug hoặc tắt hook khi chính hook gặp lỗi.

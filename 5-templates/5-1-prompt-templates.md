# 5.1 Prompt templates

## Dùng khi nào

Dùng khi bạn muốn giao việc trực tiếp cho Claude trong phiên hiện tại mà chưa cần tạo command hoặc skill lâu dài.

## Không dùng khi nào

Không dùng nếu prompt này đã lặp lại nhiều lần mỗi ngày. Khi đó hãy chuyển thành slash command hoặc skill.

## Template

### Research codepath

```text
Mục tiêu: hiểu luồng xử lý [flow/module].

Bối cảnh:
- Entry point: [api/component/job]
- File nghi ngờ: [files]

Giới hạn:
- Chỉ đọc code và tài liệu liên quan.
- Chưa sửa file.

Đầu ra cần có:
1. File/hàm chính trong luồng.
2. Luồng xử lý từng bước.
3. Dữ liệu vào/ra.
4. Test hiện có.
5. Rủi ro hoặc điểm chưa rõ.
```

### Bugfix có regression test

```text
Lỗi: [bug summary]
Cách tái hiện: [steps/log]
Hành vi mong muốn: [expected behavior]

Giới hạn:
- Không đổi public API.
- Không thêm dependency.
- Không sửa ngoài phạm vi lỗi.

Yêu cầu:
1. Research root cause, chưa sửa file.
2. Lập plan gồm file cần sửa và test cần thêm.
3. Sau khi plan được duyệt, thêm regression test.
4. Sửa code nhỏ nhất có thể.
5. Chạy [test command] và báo kết quả.
```

### Feature nhỏ

```text
Mục tiêu: thêm [feature] cho [user/workflow].

Acceptance criteria:
- [criterion 1]
- [criterion 2]

Giới hạn:
- Reuse component/helper hiện có trước.
- Không đổi schema/API nếu chưa hỏi.
- Không thêm dependency.

Hãy đọc code liên quan, lập plan trước, chưa sửa file.
Plan cần có file dự kiến sửa, test cần thêm và cách verify.
```

### Review bảo mật

```text
Review diff hiện tại cho rủi ro bảo mật.

Tập trung vào:
- Auth/authz.
- Input validation.
- Logging dữ liệu nhạy cảm.
- Secret/token.
- Dependency mới.

Không sửa file.
Trả findings theo High/Medium/Low, kèm file liên quan và test nên bổ sung.
```

### UI verification

```text
Mục tiêu: verify thay đổi UI cho [screen/component].

Yêu cầu:
1. Chạy app bằng [run command] nếu có thể.
2. Kiểm tra viewport [desktop size] và [mobile size].
3. Chụp screenshot hoặc mô tả rõ trạng thái nếu không chụp được.
4. Kiểm tra text không tràn, button không overlap, state chính hiển thị đúng.

Nếu không thể chạy UI, nói rõ lý do và đề xuất bước kiểm chứng thủ công.
```

## Ví dụ đã điền

```text
Lỗi: user bị logout sau 30 phút dù refresh token còn hạn.
Cách tái hiện: login, đợi access token hết hạn, gọi GET /me.
Hành vi mong muốn: access token được refresh và user vẫn authenticated.

Giới hạn:
- Không đổi public API.
- Không thêm dependency.
- Không đọc .env.

Yêu cầu:
1. Research root cause trong src/auth và src/session, chưa sửa file.
2. Lập plan gồm file cần sửa và regression test cần thêm.
3. Sau khi plan được duyệt, thêm regression test.
4. Sửa code nhỏ nhất có thể.
5. Chạy pnpm test --filter auth và báo kết quả.
```

## Checklist sau khi dùng

- Đã thay hết placeholder.
- Có ràng buộc “chưa sửa file” nếu cần plan trước.
- Có lệnh verify cụ thể.
- Có điều không làm.
- Có yêu cầu báo test output/risk notes.
# 5.4 Skill templates

## Dùng khi nào

Dùng khi có checklist, convention hoặc domain knowledge lặp lại nhiều lần và Claude nên tự áp dụng khi intent phù hợp.

## Không dùng khi nào

Không dùng cho workflow chỉ người dùng chủ động gọi theo issue id; việc đó nên là command. Không dùng cho task chỉ xảy ra một lần.

## Template

### `api-conventions`

```md
---
name: api-conventions
description: Dùng khi thêm hoặc sửa REST API trong service nội bộ.
---

Khi thêm hoặc sửa endpoint:

1. URL dùng kebab-case.
2. JSON response dùng camelCase.
3. List endpoint phải có pagination.
4. Error response dùng `{ "error": { "code": "...", "message": "..." } }`.
5. Nếu đổi public contract, cập nhật OpenAPI spec và contract test.
6. Không tạo breaking change nếu task không yêu cầu rõ.

Đầu ra khi hoàn tất:
- Endpoint thay đổi.
- Test đã chạy.
- OpenAPI/contract test có cập nhật hay không.
```

### `regression-test`

```md
---
name: regression-test
description: Dùng khi sửa bug cần test hồi quy chứng minh lỗi cũ không quay lại.
---

Quy trình:
1. Viết test fail với behavior lỗi hiện tại nếu có thể.
2. Test nên kiểm tra behavior, không khóa chi tiết implementation.
3. Sửa code nhỏ nhất để test pass.
4. Chạy test liên quan.
5. Ghi rõ test nào bảo vệ bug.
```

### `security-checklist`

```md
---
name: security-checklist
description: Dùng khi thay đổi auth, input validation, logging, dependency hoặc dữ liệu nhạy cảm.
---

Kiểm tra:
- Auth/authz có bị bypass không.
- Input có validate/sanitize đúng không.
- Log có lộ token, email, card data, secret không.
- Error response có lộ stack/internal detail không.
- Dependency mới có thật sự cần không.

Chỉ báo cáo findings nếu đang ở chế độ review.
```

## Ví dụ đã điền

```text
Hãy thêm endpoint GET /v1/order-items theo skill api-conventions.
Yêu cầu pagination bằng limit/cursor và test cho nextCursor.
```

## Checklist sau khi dùng

- Skill có `description` đủ rõ để Claude biết khi nào dùng.
- Nội dung là checklist/domain rule, không phải tài liệu dài.
- Có đầu ra mong muốn.
- Có điều không được làm nếu rủi ro.
- Nếu skill dễ dùng nhầm, cân nhắc `disable-model-invocation: true`.

## Repo cộng đồng nên tham khảo

- [`anthropics/skills`](https://github.com/anthropics/skills): tham khảo cấu trúc skill chính thống và cách đóng gói tài nguyên đi kèm.
- [`obra/superpowers`](https://github.com/obra/superpowers): tham khảo skill như methodology lặp lại cho agentic coding.
- [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates): tham khảo skill/checklist dùng nhanh.
- [`mattpocock/skills`](https://github.com/mattpocock/skills): tham khảo skill thiên về TypeScript/dev workflow.

Khi copy skill, giữ phần trigger và checklist verify; bỏ domain rule không thuộc repo của mình.
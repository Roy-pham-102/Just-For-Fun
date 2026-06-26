# 5.3 Command templates

## Dùng khi nào

Dùng khi workflow được gọi chủ động bằng `/command` và lặp lại thường xuyên.

## Không dùng khi nào

Không dùng cho domain knowledge tự động áp dụng theo ý định; việc đó nên là skill. Không dùng cho task cần context riêng nặng; việc đó nên dùng subagent.

## Template

### `/fix-issue`

```md
---
name: fix-issue
description: Fix một issue theo quy trình research, plan, code, verify.
argument-hint: [issue-number]
---

Issue: $ARGUMENTS

Quy trình:
1. Đọc issue bằng tool phù hợp hoặc yêu cầu người dùng paste nội dung.
2. Tóm tắt bug, expected behavior và acceptance criteria.
3. Tìm file liên quan, chưa sửa file.
4. Lập plan gồm file cần sửa, test cần thêm, rủi ro.
5. Sau khi plan được duyệt, sửa code nhỏ nhất có thể.
6. Thêm hoặc cập nhật regression test.
7. Chạy test liên quan và báo output chính.
8. Trả PR summary ngắn.
```

### `/review-risk`

```md
---
name: review-risk
description: Review diff hiện tại theo scope, test, security, dependency và vận hành.
---

Review git diff hiện tại. Không sửa file.

Trả kết quả theo:
- Findings theo High/Medium/Low.
- Thay đổi ngoài phạm vi.
- Test còn thiếu.
- Rủi ro bảo mật hoặc vận hành.
- Dependency hoặc config mới.
- Lệnh nên chạy để verify.
```

### `/prepare-pr`

```md
---
name: prepare-pr
description: Chuẩn bị PR summary từ diff hiện tại và test đã chạy.
---

Đọc diff hiện tại và tạo PR summary gồm:
- Summary.
- Changed behavior.
- Tests run.
- Risk notes.
- AI assistance scope.

Không commit, không push, không mở PR nếu chưa được yêu cầu rõ.
```

## Ví dụ đã điền

```text
/fix-issue 1842
```

Claude sẽ đọc issue 1842, research repo, lập plan trước, sau đó mới sửa khi được duyệt.

## Checklist sau khi dùng

- Command có `description` rõ.
- Có `argument-hint` nếu cần tham số.
- Có bước “chưa sửa file” trước plan cho task rủi ro.
- Có bước verify.
- Không tự merge hoặc deploy.

## Repo cộng đồng nên tham khảo

- [`shanraisshan/claude-code-best-practice`](https://github.com/shanraisshan/claude-code-best-practice): tham khảo pattern `Command -> Agent -> Skill` và cách chia command theo workflow.
- [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates): tham khảo command mẫu cho fix issue, review, docs và test.
- [`github/spec-kit`](https://github.com/github/spec-kit): tham khảo workflow/command theo hướng spec-driven development.
- [`gsd-build/get-shit-done`](https://github.com/gsd-build/get-shit-done): tham khảo workflow gọn để đi từ task đến PR.

Khi copy command cộng đồng, hãy xóa bước tự commit, tự push, deploy hoặc migration nếu team chưa có phê duyệt rõ.
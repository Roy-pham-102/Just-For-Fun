# 4.6 Parallel workflows và worktrees

Hãy hình dung một buổi sáng có ba việc cùng chờ: sửa lỗi refresh token, cập nhật tài liệu `CLAUDE.md` và tách một nhóm test đang quá lớn. Cả ba đều quan trọng, nhưng không việc nào phụ thuộc trực tiếp vào việc còn lại.

Phản xạ tự nhiên là mở ba terminal, giao mỗi task cho một Claude rồi để chúng chạy song song. Nếu mọi thứ diễn ra đúng, team hoàn thành ba việc trong thời gian gần bằng một việc. Nếu chia sai, ba agent cùng sửa một module, test lần lượt vỡ và phần thời gian tiết kiệm được biến thành thời gian xử lý conflict.

Chạy song song không tự động làm công việc nhanh hơn. Nó chỉ tăng throughput khi các task đã được tách đủ sạch. Worktree là cơ chế giúp mỗi task có một workspace và branch riêng, nhưng nó không thể cứu một cách chia việc thiếu ranh giới.

## Worktree tạo ra sự tách biệt như thế nào

```mermaid
flowchart LR
  Main[main branch] --> W1[worktree: bug-auth]
  Main --> W2[worktree: docs-update]
  Main --> W3[worktree: refactor-tests]
  W1 --> PR1[PR nhỏ]
  W2 --> PR2[PR nhỏ]
  W3 --> PR3[PR nhỏ]
```

Mỗi worktree là một thư mục làm việc riêng gắn với một branch. Claude trong worktree `bug-auth` có thể sửa và chạy test auth mà không làm thay đổi working tree của phiên đang cập nhật docs.

Sự tách biệt này giải quyết hai vấn đề thực tế:

- Các agent không giẫm lên file chưa commit của nhau.
- Mỗi task giữ được một diff, lịch sử và tập verification riêng.

Nhưng worktree không loại bỏ conflict ở thời điểm merge. Nếu hai task cùng thay đổi một file hoặc cùng thay đổi một behavior, xung đột chỉ được dời về sau. Vì vậy, quyết định quan trọng nhất vẫn là: **các task có thực sự độc lập không?**

## Thử chia ba task giả định

Với ba việc ở đầu bài, cách chia sau tương đối an toàn:

| Worktree | Mục tiêu | Verification |
|---|---|---|
| `bug-auth-refresh` | Sửa refresh token | `pnpm test --filter auth` |
| `docs-claude-md` | Rút gọn `CLAUDE.md` | Kiểm tra link và Markdown |
| `refactor-user-tests` | Tách test user service | `pnpm test --filter user` |

Mỗi task có mục tiêu riêng, vùng file tương đối khác nhau và một cách kiểm chứng cục bộ. Mỗi Claude session cũng chỉ cần giữ một câu chuyện trong context.

Một cách chia kém hơn là tạo ba task như “sửa auth service”, “cập nhật session store” và “thêm test refresh token”. Ba nhánh này cùng tham gia một behavior và có khả năng chạm cùng file. Chúng không phải ba đơn vị công việc độc lập; chúng là ba bước của một thay đổi duy nhất.

## Khi chạy song song thực sự có ích

Parallel workflow phù hợp khi:

- Các task có thể hoàn thành và review độc lập.
- Mỗi task chủ yếu sửa một khu vực file khác nhau.
- Mỗi worktree có test, lint hoặc cách kiểm chứng riêng.
- Kết quả có thể đi vào các PR nhỏ thay vì một PR tổng khổng lồ.
- Có một người hoặc một phiên chính chịu trách nhiệm tổng hợp.

Điểm cuối thường bị bỏ quên. Nhiều agent có thể tạo ra nhiều output, nhưng ai đó vẫn phải kiểm tra các giả định có mâu thuẫn không, thứ tự merge có quan trọng không và toàn bộ hệ thống còn hoạt động sau khi ghép lại hay không.

## Khi song song chỉ tạo thêm hỗn loạn

Đừng dùng nhiều worktree chỉ vì công cụ cho phép. Một phiên tuần tự thường tốt hơn khi:

- Task nhỏ, có thể hoàn thành trong một lượt.
- Nhiều nhánh phải sửa cùng một file hoặc module nóng.
- Repo thiếu test nên không thể verify riêng từng phần.
- Thay đổi chạm migration, production data hoặc một đợt deploy duy nhất.
- Team chưa có thói quen đọc và tổng hợp diff do agent tạo.

Cũng nên tránh dùng song song để né một quyết định kiến trúc chưa được chốt. Nếu hai agent cần tự đoán cùng một contract, kết quả thường là hai cách hiểu hợp lý nhưng không tương thích.

## Áp dụng ngay

Trước khi mở nhiều phiên, hãy viết bảng phân chia ngắn:

```text
Task 1: [mục tiêu duy nhất]
Phạm vi file: [thư mục/module dự kiến]
Không chạm: [vùng thuộc task khác]
Verify: [lệnh hoặc bằng chứng]
Đầu ra: [commit/PR/report]

Task 2: ...

Điểm tích hợp cuối:
- Ai review từng diff?
- Merge theo thứ tự nào?
- Chạy verification toàn cục nào sau khi merge?
```

Nếu không thể điền rõ “Không chạm” hoặc “Verify” cho từng task, đó là dấu hiệu chưa nên chạy song song.

Khi task đã đủ độc lập, giữ mỗi phiên thật hẹp:

```text
Bạn đang làm việc trong worktree bug-auth-refresh.
Mục tiêu duy nhất: sửa lỗi refresh token đã mô tả.
Không sửa docs hoặc refactor test ngoài phạm vi auth.
Trước khi kết thúc:
1. chạy pnpm test --filter auth;
2. review diff;
3. báo file đã thay đổi và rủi ro còn lại.
```

## Checklist mang theo

- Một worktree chỉ phục vụ một task và một mục tiêu.
- Không giao hai agent sửa cùng file hoặc cùng một behavior.
- Mỗi worktree có verification riêng trước khi merge.
- Mỗi task tạo một diff hoặc PR nhỏ, dễ review.
- Có người tổng hợp, quyết định thứ tự merge và chạy verification toàn cục.
- Đặt tên terminal tab, branch và worktree theo task để tránh gửi prompt nhầm phiên.
- Nếu ranh giới task không rõ, làm tuần tự trước; song song sau.

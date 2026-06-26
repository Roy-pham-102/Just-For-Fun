# 4.3 Plan mode và verification

Một task có thể trông rất cụ thể: “sửa build đang fail”. Nhưng từ một dòng log, Claude có thể chọn nhiều hướng—sửa type, đổi config, thêm cast hoặc tắt rule. Nếu agent bắt đầu code trước khi hiểu nguyên nhân, giải pháp nhanh nhất đôi khi chỉ là cách che lỗi nhanh nhất.

Plan mode tạo một khoảng dừng có chủ đích trước khi workspace thay đổi. Verification buộc giải pháp sau đó phải tự chứng minh. Hai phần này đi cùng nhau: plan mà không verify chỉ là dự đoán; verify mà không plan có thể chứng minh một thay đổi ngoài phạm vi vẫn “chạy được”.

```mermaid
flowchart LR
  A[Prompt mơ hồ] --> B[Plan mode]
  B --> C[Claude đọc repo và log]
  C --> D[Plan có file, test, rủi ro]
  D --> E[Kỹ sư duyệt]
  E --> F[Code]
  F --> G[Verify bằng evidence]
```

## Plan tốt làm rõ điều chưa biết

Với build failure, đừng bắt đầu bằng “hãy fix”. Hãy yêu cầu Claude giải thích lỗi, phân biệt root cause với symptom và nêu thay đổi nhỏ nhất:

```text
Build đang fail với log dưới đây.

Hãy:
1. Giải thích root cause và dẫn file liên quan.
2. Nêu thông tin còn thiếu hoặc giả định chưa xác nhận.
3. Lập plan sửa nhỏ nhất.
4. Nêu lệnh verification sẽ chạy.

Chưa sửa file.
Không suppress lỗi bằng `any`, `ignore` hoặc tắt rule nếu chưa giải thích.
```

Một plan hữu ích không cần dài. Nó cần đủ cụ thể để người dùng thấy file nào sẽ đổi, behavior nào được bảo vệ, test nào chứng minh thay đổi và rủi ro nào còn mở.

Nếu trong lúc thực hiện xuất hiện dependency mới, migration, public API change hoặc nhiều file ngoài dự kiến, hãy quay lại Plan thay vì coi đó là chi tiết implementation.

## Verification phải khớp với loại thay đổi

“Đã chạy test” không phải lúc nào cũng là bằng chứng phù hợp. Mỗi loại task cần một cách chứng minh khác nhau:

| Loại task | Evidence phù hợp |
|---|---|
| Backend logic | Unit hoặc integration test liên quan |
| UI | Screenshot, browser check hoặc Playwright |
| Build/type | Build và typecheck thật |
| Bugfix | Regression test tái hiện lỗi cũ |
| Refactor | Test hiện có cùng diff review |
| Docs | Link/file đã cập nhật và kiểm tra liên kết |
| Security | Test cùng checklist auth/input/log/dependency |

Một UI regression cần viewport và ảnh trước/sau, không chỉ typecheck:

```text
Button Save bị lệch trên mobile sau PR này.
Hãy đọc component và CSS liên quan, chưa sửa file.

Plan cần có:
- nguyên nhân layout;
- breakpoint bị ảnh hưởng;
- thay đổi nhỏ nhất;
- cách verify bằng screenshot desktop/mobile.

Sau khi sửa, chụp lại screenshot và ghi rõ viewport.
```

Tương tự, một bugfix nên có regression test có khả năng fail với behavior cũ. Nếu chỉ chạy test vốn đã pass trước thay đổi, bằng chứng đó chưa chứng minh bug được sửa.

## “Done” là một tuyên bố cần bằng chứng

Claude không nên kết luận hoàn thành chỉ vì code đã được viết hoặc command đã được gọi. Báo cáo cuối cần nói rõ:

```text
- Lệnh hoặc kiểm tra đã chạy.
- Kết quả pass/fail thực tế.
- File và behavior chính đã thay đổi.
- Phần chưa thể verify và lý do.
- Rủi ro còn lại.
```

Nếu môi trường không cho chạy browser, database hoặc integration test, câu trả lời đúng là nêu giới hạn đó và đề xuất bước manual verification. Không có bằng chứng thì trạng thái là “đã triển khai nhưng chưa verify đầy đủ”, không phải “xong”.

## Áp dụng ngay

```text
Prove this works.

Hãy:
1. Đối chiếu diff với plan đã duyệt.
2. Chọn verification phù hợp với behavior thay đổi.
3. Chạy command hoặc kiểm tra thực tế.
4. Báo kết quả pass/fail, không suy đoán.
5. Nếu không thể verify, nói rõ giới hạn và đưa checklist kiểm tra thủ công.
6. Nêu rủi ro còn lại trước khi kết luận.
```

## Checklist mang theo

- Task mơ hồ, nhiều file hoặc nhạy cảm bắt đầu bằng Plan mode.
- Plan nêu file, behavior, verification và rủi ro.
- Phát hiện mới làm thay đổi scope phải quay lại Plan.
- Evidence khớp với loại thay đổi, không dùng một lệnh cho mọi task.
- Bugfix có regression test; UI có visual evidence khi phù hợp.
- Kết quả pass/fail được báo từ output thực tế.
- Phần chưa verify được nói rõ, không bị biến thành tuyên bố hoàn thành.

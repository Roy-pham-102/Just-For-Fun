# 4.1 Research -> Plan -> Execute -> Review -> Ship

Một bug nghe có vẻ rất nhỏ: người dùng bị logout sau 30 phút, dù refresh token vẫn còn hạn. Bạn có thể đưa mô tả đó cho Claude và yêu cầu “sửa giúp tôi”. Có thể Claude sẽ tìm đúng chỗ và sửa đúng ngay lần đầu.

Nhưng với code liên quan đến auth và session, “có thể” là một tiêu chuẩn khá thấp.

Điều ta cần không chỉ là một diff trông hợp lý. Ta cần biết Claude đã hiểu flow hiện tại, đang dựa trên giả định nào, thay đổi có nằm đúng phạm vi không và bằng chứng nào cho thấy lỗi cũ không quay lại. Workflow **Research -> Plan -> Execute -> Review -> Ship** tạo ra các điểm kiểm soát đó.

```mermaid
flowchart LR
  A[Research: hiểu hiện trạng] --> B[Plan: chọn cách làm]
  B --> C[Execute: sửa nhỏ]
  C --> D[Review: soi lại diff]
  D --> E[Ship: chuẩn bị PR]
```

Hãy đi qua workflow này bằng chính tình huống refresh token.

## Research: hiểu hệ thống trước khi sửa

Ở bước đầu tiên, mục tiêu chưa phải tìm một dòng code để thay. Mục tiêu là dựng lại flow đủ chính xác để biết lỗi có thể nằm ở đâu.

Claude cần đọc phần xử lý auth, session store và các test liên quan. Đầu ra mong muốn là một bản tóm tắt ngắn: access token được kiểm tra ở đâu, refresh token được dùng khi nào, token mới được ghi lại như thế nào và nhánh nào khiến user bị logout.

Prompt có thể viết như sau:

```text
User bị logout sau 30 phút dù refresh token còn hạn.

Hãy đọc src/auth, src/session và các test auth liên quan.
Chưa sửa file.

Tóm tắt:
- flow access token và refresh token hiện tại;
- điểm có thể khiến session không được cập nhật;
- file liên quan;
- thông tin còn thiếu hoặc giả định chưa được xác nhận.
```

Một lượt research tốt làm giảm khả năng Claude bám vào đoạn code đầu tiên trông có vẻ đáng ngờ. Nếu chưa giải thích được hệ thống đang chạy thế nào, chưa có lý do để bắt đầu sửa.

## Plan: biến phát hiện thành một thay đổi nhỏ

Giả sử research cho thấy refresh handler nhận được access token mới nhưng không ghi token đó vào session store. Đây vẫn mới là một giả thuyết. Bước Plan phải biến giả thuyết thành một thay đổi có thể review và kiểm chứng.

Một plan hữu ích nên trả lời bốn điều:

- File nào cần sửa và vì sao.
- Behavior nào thay đổi, behavior nào phải giữ nguyên.
- Regression test nào tái hiện lỗi cũ.
- Lệnh nào sẽ được dùng để verify.

Ví dụ:

```text
- File cần đọc/sửa: src/auth/refresh.ts, src/session/store.ts,
  tests/auth/refresh.test.ts
- Giả định root cause: refresh flow không ghi access token mới
  vào session store
- Sửa dự kiến: cập nhật refresh handler, giữ nguyên API response
- Test: expired access token + valid refresh token phải nhận session mới
- Verify: pnpm test --filter auth && pnpm typecheck
- Rủi ro: ảnh hưởng logout/session expiry, cần reviewer auth
```

Plan cũng là nơi phát hiện task đã lớn hơn mô tả ban đầu. Nếu giải pháp đòi đổi public API, migration, dependency hoặc cơ chế rotation của session, ta nên dừng và đánh giá lại thay vì âm thầm mở rộng phạm vi.

## Execute: làm đúng phần đã thống nhất

Khi plan đã rõ, Execute thường là bước ít kịch tính nhất. Claude sửa handler, cập nhật session store nếu cần và thêm regression test.

Kỷ luật ở đây là giữ diff bám vào plan. Nếu trong lúc sửa Claude phát hiện một refactor “tiện thể làm luôn”, một lỗi khác ở module lân cận hoặc nhu cầu thêm dependency, đó không còn là Execute. Đó là tín hiệu quay lại Plan.

Một thay đổi tốt không được đánh giá bằng số dòng code Claude viết được, mà bằng số dòng thực sự cần thiết để bảo vệ behavior mong muốn.

## Review: đọc diff như thể người khác vừa viết

Test pass chưa có nghĩa diff đã tốt. Test chỉ chứng minh những điều đã được hỏi; nó không phát hiện mọi thay đổi ngoài phạm vi, log chứa token hoặc nhánh session expiry chưa được bao phủ.

Ở bước Review, hãy yêu cầu Claude tạm quên vai trò tác giả và nhìn diff như một reviewer:

```text
Review diff hiện tại theo các tiêu chí:
- Có đúng plan đã duyệt không?
- Có thay đổi ngoài phạm vi không?
- Regression test có thực sự tái hiện lỗi cũ không?
- Có rủi ro token reuse, session fixation hoặc logging lộ token không?
- Case refresh token hết hạn đã được bảo vệ chưa?

Chỉ báo cáo findings, chưa sửa thêm.
Sắp xếp findings theo mức nghiêm trọng.
```

Việc tách “báo findings” khỏi “sửa findings” giữ quyền quyết định ở người review. Nó cũng ngăn một vòng lặp khó theo dõi, trong đó Claude vừa tự phát hiện vấn đề vừa tiếp tục thay đổi diff.

## Ship: đóng gói bằng chứng, không chỉ đóng gói code

Ship không đơn thuần là mở PR. Đây là lúc gom lại câu chuyện của thay đổi để reviewer không phải tự suy đoán:

```md
## Summary

- Fixed refresh token renewal when the access token expires.
- Added a regression test for an expired access token with a valid
  refresh token.

## Tests run

- `pnpm test --filter auth` pass
- `pnpm typecheck` pass

## Risk notes

- No public API changes.
- No dependency changes.
- Auth/session behavior changed; review token expiry edge cases closely.
```

Một PR summary tốt nói rõ behavior trước và sau, bằng chứng đã có và vùng rủi ro còn lại. Nó không thay thế việc đọc diff, nhưng giúp người review tập trung đúng chỗ.

## Khi nào phải quay lại Plan

Workflow không phải đường thẳng bắt buộc phải đi đến cuối. Hãy quay lại Plan khi:

- Claude muốn sửa nhiều file hơn dự kiến.
- Test fail theo một hướng chưa hiểu nguyên nhân.
- Cần thêm dependency, đổi schema, đổi API hoặc migration.
- Task chạm auth, payment, permission hoặc production data.
- Bạn không thể giải thích diff sau khi đọc summary.

Quay lại Plan không phải thất bại. Đó là cơ chế giúp một phát hiện mới không lén biến thành một quyết định kỹ thuật chưa được duyệt.

## Áp dụng ngay

```text
Hãy làm theo workflow Research -> Plan -> Execute -> Review -> Ship.

Mục tiêu: [mô tả task]
Bối cảnh: [ticket/log/link/file nếu có]
Giới hạn: [không làm gì]
Verify: [lệnh test/build/lint/screenshot]

Bước 1: chỉ Research và Plan, chưa sửa file.
Plan phải nêu:
- file liên quan;
- giả định hoặc root cause;
- thay đổi nhỏ nhất;
- test cần thêm hoặc chạy;
- rủi ro cần review.

Chỉ khi tôi duyệt plan mới được Execute.
Sau khi sửa, hãy chạy verification, review diff rồi chuẩn bị PR summary.
```

## Checklist mang theo

- Claude đã giải thích flow hiện tại trước khi sửa.
- Plan nêu rõ file, behavior, test và rủi ro.
- Diff bám đúng scope đã duyệt.
- Có test, build, lint, screenshot hoặc log phù hợp.
- Nếu verification fail, nguyên nhân và phần chưa kiểm chứng được ghi rõ.
- PR summary mô tả behavior trước/sau và risk notes.
- Reviewer người vẫn đọc diff và quyết định merge.

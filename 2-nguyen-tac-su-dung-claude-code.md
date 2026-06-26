# 2. Nguyên tắc sử dụng Claude Code

Hãy hình dung bạn giao cho Claude một task nghe rất hợp lý: “tối ưu API orders”. Agent tìm thấy một query lớn, thêm cache, đổi response shape và cài thêm package. Benchmark nhanh hơn, nhưng frontend bắt đầu lỗi, cache không có chiến lược invalidation và không ai nhớ vì sao public API bị thay đổi.

Vấn đề không phải agent thiếu khả năng viết code. Yêu cầu ban đầu thiếu bối cảnh, giới hạn và tiêu chuẩn hoàn thành. Khi coding agent có thể tự đọc, sửa và chạy lệnh, chất lượng đầu ra phụ thuộc rất nhiều vào cách công việc được đóng khung.

Sáu nguyên tắc dưới đây cùng bảo vệ một điều: giữ cho mỗi bước của agent có thể hiểu, kiểm tra và đảo ngược.

## 2.1 Bối cảnh trước, code sau

Claude có thể tự khám phá repo, nhưng không thể tự biết mục tiêu kinh doanh, quyết định kiến trúc chưa được ghi lại hoặc điều gì team tuyệt đối không muốn thay đổi. Nếu những điều đó quan trọng, đừng bắt agent đoán.

Một yêu cầu mơ hồ:

```text
Tối ưu API này.
```

Có thể được chuyển thành một task có ranh giới:

```text
API GET /orders chậm khi user có hơn 1.000 đơn.
Hãy đọc src/orders, query liên quan và test hiện có.

Chưa sửa file. Trả về:
- file và hàm chính trong luồng xử lý;
- query hoặc đoạn code có khả năng gây chậm;
- evidence hiện có và cách đo lại;
- plan nhỏ, không đổi database schema trong bước này.
```

Context tốt thường có năm phần: mục tiêu, symptom hoặc hiện trạng, phạm vi, giới hạn và cách verify. Không cần viết một đặc tả dài nếu task nhỏ; chỉ cần làm rõ những quyết định mà code không thể tự nói cho Claude biết.

## 2.2 Explore -> Plan -> Code -> Verify

Với việc không đơn giản, hãy tách nghiên cứu khỏi thực thi. Agent cần cơ hội đọc code và test trước khi cam kết một giải pháp; người dùng cần cơ hội kiểm tra plan trước khi workspace thay đổi.

```mermaid
sequenceDiagram
  participant E as Kỹ sư
  participant C as Claude Code
  participant R as Repo
  participant T as Test/Build

  E->>C: Mục tiêu + ràng buộc + yêu cầu plan
  C->>R: Đọc file, test và log liên quan
  C-->>E: Plan + giả định + rủi ro
  E->>C: Duyệt hoặc chỉnh plan
  C->>R: Sửa code và test
  C->>T: Chạy verification
  T-->>C: Pass/fail output
  C-->>E: Diff summary + evidence
```

Giả sử task là thêm Google OAuth. Một workflow an toàn hơn “hãy thêm Google login” có thể là:

```text
Explore:
- đọc src/auth, src/session, callback routes và cách app quản lý secret;
- xác định OAuth client hiện có và flow login hiện tại;
- chưa sửa file.

Plan:
- nêu contract, file cần sửa, test cần thêm;
- nêu biến môi trường và rủi ro CSRF/session/account linking;
- dừng nếu cần dependency mới.

Code:
- chỉ implement sau khi plan được duyệt;
- giữ public behavior hiện có ngoài OAuth flow.

Verify:
- chạy auth tests và typecheck;
- kiểm tra callback success/failure;
- ghi rõ phần cần cấu hình hoặc manual test.
```

Workflow không phải đường thẳng một chiều. Nếu trong lúc code xuất hiện một thay đổi lớn hơn plan—dependency, migration, API contract hoặc quyền mới—hãy quay lại Plan.

## 2.3 Thay đổi nhỏ, dễ review

Agent có thể sửa nhiều file nhanh hơn con người đọc chúng. Vì vậy, tốc độ tạo diff không nên quyết định kích thước thay đổi. Một diff tốt đủ nhỏ để reviewer giải thích được behavior trước/sau và nhận ra dòng nào nằm ngoài phạm vi.

Yêu cầu quá rộng:

```text
Refactor toàn bộ module user.
```

Phiên bản hẹp hơn:

```text
Chỉ tách logic validate user profile trong UserService sang hàm riêng.
Giữ nguyên public API và database schema.
Không sửa module ngoài user.
Chạy test hiện có cho user module và review diff trước khi kết thúc.
```

Task lớn có thể được chia thành những lát nhỏ, mỗi lát để lại hệ thống ở trạng thái kiểm chứng được:

```mermaid
flowchart TD
  A[Feature lớn] --> B[Đọc hiện trạng]
  B --> C[Thêm test cho behavior hiện có]
  C --> D[Sửa một luồng nhỏ]
  D --> E[Chạy test liên quan]
  E --> F[Review diff]
  F --> G{Còn phần tiếp theo?}
  G -->|Có| D
  G -->|Không| H[PR nhỏ]
```

Thay đổi nhỏ không có nghĩa chia một behavior thành nhiều PR không hoạt động. Mỗi increment vẫn phải hoàn chỉnh theo một mục tiêu hẹp, có test riêng và có thể rollback mà không kéo theo cả dự án.

## 2.4 Luôn có bằng chứng kiểm chứng

“Claude nói đã xong” không phải bằng chứng. “Command đã được gọi” cũng chưa đủ; cần biết command nào, kết quả gì và nó có thực sự chứng minh behavior thay đổi hay không.

| Loại thay đổi | Evidence phù hợp |
|---|---|
| Logic backend | Unit hoặc integration test liên quan |
| TypeScript/API | Typecheck và contract test nếu có |
| UI | Screenshot, browser check hoặc Playwright |
| Build failure | Lệnh build chạy lại thành công |
| Bug production | Regression test tái hiện lỗi cũ |
| Docs | File/link đã cập nhật và kiểm tra liên kết |

Ví dụ với build failure:

```text
Build đang fail với log dưới đây.

Hãy:
1. Phân tích root cause trước khi sửa.
2. Sửa nhỏ nhất có thể.
3. Chạy lại npm run build.
4. Báo exit code và 20 dòng output cuối.

Không dùng `any`, ignore hoặc tắt rule để suppress lỗi nếu chưa giải thích.
```

Nếu môi trường không cho chạy verification, agent phải nói rõ giới hạn và đưa checklist manual. Trạng thái khi đó là “đã sửa nhưng chưa kiểm chứng đầy đủ”, không phải “hoàn thành”.

## 2.5 Kiểm soát quyền, dữ liệu và lệnh nguy hiểm

Coding agent có thể dùng filesystem, shell, browser và connector ngoài repo. Quyền càng rộng, hậu quả của một giả định sai càng lớn. Đường đi an toàn nên thuận tiện; hành động có side effect phải có điểm dừng.

Các hành động thường cần hỏi trước hoặc bị chặn mặc định:

- Cài hoặc nâng cấp dependency.
- Đọc secret, `.env` hoặc dữ liệu khách hàng.
- Sửa auth, permission hoặc encryption.
- Push code, gọi API ghi dữ liệu hoặc gửi comment bên ngoài.
- Chạy migration, deploy hoặc seed dữ liệu thật.
- Xóa file, reset git hoặc thay đổi hạ tầng.

Thay vì trao quyền cài package tùy ý:

```text
Nếu cần thì cài thêm package.
```

Hãy tạo một điểm phê duyệt:

```text
Không thêm dependency mới.
Nếu thấy cần dependency, hãy dừng lại và nêu:
1. Vì sao thư viện hiện tại hoặc standard library không đủ.
2. Package đề xuất và phạm vi sử dụng.
3. Rủi ro bảo trì, bảo mật và license.
4. Manifest/lockfile nào sẽ thay đổi.
5. Cách giải quyết nếu không được duyệt.
```

Quyền nên bám theo task. Một thay đổi docs không cần network write; một security review thường chỉ cần read-only; production migration không nên được kích hoạt như một bước phụ trong workflow coding.

## 2.6 Con người chịu trách nhiệm cuối cùng

Claude có thể viết code, chạy test và tự review diff. Nó không sở hữu product decision, production impact hoặc trách nhiệm với code được merge.

Trước khi chấp nhận thay đổi, người review cần kiểm tra:

- Diff có giải quyết đúng yêu cầu không?
- Có thay đổi ngoài phạm vi hoặc behavior không được nhắc tới không?
- Test có bảo vệ behavior thật hay chỉ kiểm tra implementation?
- Có tác động tới security, privacy, data hoặc performance không?
- Có dependency, config hoặc vận hành mới không?
- Evidence có được tạo từ lần chạy thực tế không?
- Rủi ro còn lại và rollback đã rõ chưa?

Không nên merge chỉ vì agent nói test pass. Có thể dùng chính Claude làm reviewer phụ, nhưng tách review khỏi sửa:

```text
Hãy review diff hiện tại theo:
- đúng yêu cầu;
- thay đổi ngoài phạm vi;
- test còn thiếu;
- rủi ro bảo mật và dữ liệu;
- dependency hoặc cấu hình mới;
- tác động vận hành và rollback.

Chỉ báo cáo findings theo severity. Không sửa file.
```

Agent giúp tăng số góc nhìn. Quyết định chấp nhận, trì hoãn hoặc rollback vẫn thuộc về con người có context và thẩm quyền.

## Áp dụng ngay

Dùng mẫu này làm điểm bắt đầu cho hầu hết task:

```text
Mục tiêu:

Bối cảnh hoặc symptom:

Phạm vi file/domain:

Giới hạn và quyền:

Điều kiện hoàn thành:

Verification:

Hãy đọc repo và lập plan trước, chưa sửa file.
Plan phải nêu giả định, file liên quan, thay đổi nhỏ nhất, test và rủi ro.
Nếu có điểm mơ hồ ảnh hưởng đến thiết kế, dữ liệu hoặc quyền, hãy hỏi lại.
```

## Checklist mang theo

- Cung cấp context mà code không thể tự giải thích.
- Explore và Plan được tách khỏi Code với task không đơn giản.
- Diff được chia theo behavior nhỏ, hoàn chỉnh và dễ rollback.
- Verification khớp với loại thay đổi và có output thực tế.
- Quyền nhạy cảm có điểm phê duyệt; secret và production được bảo vệ.
- Claude có thể đề xuất và kiểm tra; con người vẫn hiểu diff và quyết định merge.

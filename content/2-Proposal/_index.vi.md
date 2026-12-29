---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Phân vùng địa hình sao Hỏa có xét đến độ bất định trên AWS

![Ảnh minh họa địa hình sao Hỏa](../../images/2-Proposal/mars-triage-terrain.jpg)

*Nguồn ảnh: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Tóm tắt điều hành

MarsTriage AI là đề xuất dự án nhóm kết hợp thị giác máy tính, hạ tầng AWS và AI đáng tin cậy. Dự án hướng đến phân tích ảnh rover Sao Hỏa bằng semantic segmentation, đánh giá độ bất định của dự đoán và đánh dấu các trường hợp khó cần con người kiểm tra. Dashboard sẽ hiển thị kết quả phân vùng, bản đồ độ bất định, đề xuất review và bằng chứng xử lý.

Dự án dự kiến sử dụng bộ dữ liệu NASA AI4MARS, khởi đầu với khoảng 1.000–2.000 ảnh. Sản phẩm chính là demo end-to-end có kết quả đánh giá mô hình thực tế và quy trình triển khai cloud có thể tái lập. Đây là bản đề xuất ban đầu, không phải báo cáo xác nhận kết quả đã hoàn thành.

### 2. Phát biểu vấn đề

#### Vấn đề hiện tại

Mô hình phân vùng có thể nhận diện soil, bedrock, sand và big rock, nhưng ảnh khó, vùng bị che khuất hoặc điều kiện thị giác thay đổi có thể làm dự đoán kém ổn định. Hệ thống chỉ hiển thị kết quả cuối dễ che khuất độ bất định và tạo sự tin tưởng quá mức.

#### Giải pháp

MarsTriage AI sẽ tạo segmentation mask, uncertainty map và đề xuất có thể giải thích về việc tự động chấp nhận dự đoán hay yêu cầu con người kiểm tra. Bản ghi review sẽ tách biệt với nhãn ground truth gốc.

Câu hỏi nghiên cứu chính: **Liệu cơ chế review dựa trên độ bất định có giảm số dự đoán sai được tự động chấp nhận mà không chuyển quá nhiều ảnh cho con người kiểm tra hay không?**

#### Lợi ích và tỷ suất hoàn vốn (ROI)

Quy trình đề xuất có thể hỗ trợ người review ưu tiên ảnh khó, tăng khả năng truy xuất nguồn gốc và đo lường sự đánh đổi giữa chất lượng dự đoán và khối lượng review. Dự án cũng tạo cơ hội thực hành thị giác máy tính trên AWS và quy trình kỹ thuật có thể tái lập. ROI tài chính chưa được định lượng trong đề xuất ban đầu, phụ thuộc vào chi phí xử lý và công sức review thực tế.

### 3. Kiến trúc giải pháp

Giải pháp đề xuất áp dụng kiến trúc hướng sự kiện trên AWS để upload ảnh lớn và inference kéo dài không làm chặn API tương tác với người dùng. Thiết kế giữ EventBridge và Step Functions từ đề xuất ban đầu, đồng thời bổ sung Cognito, kiểm soát quyền sở hữu job và xử lý lỗi có kiểm soát. Region AWS và phương thức hosting frontend vẫn cần được chốt.

**Sơ đồ kiến trúc**

![Kiến trúc AWS đề xuất cho MARSTRIAGE-AI](../../images/2-Proposal/mars-triage-aws-architecture.vi.png)

*Kiến trúc AWS đề xuất. Trình duyệt truyền tệp trực tiếp qua S3. Step Functions khởi chạy tác vụ suy luận trên Fargate trong mạng con riêng.*

#### Quy trình hoạt động end-to-end

Trình duyệt gửi yêu cầu xử lý qua API Gateway và Lambda, sau đó dùng URL có chữ ký để tải ảnh trực tiếp lên S3. EventBridge chuyển sự kiện tải ảnh lên cho Step Functions để khởi chạy tác vụ suy luận trên ECS Fargate. Trình duyệt tra cứu trạng thái qua API và tải mặt nạ phân vùng cùng bản đồ độ bất định từ S3.

![Quy trình xử lý ảnh trên AWS: DynamoDB lưu trạng thái tác vụ, còn S3 lưu ảnh đầu vào và kết quả suy luận trên Fargate.](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[Xem sơ đồ ở kích thước đầy đủ](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

**A. Đăng nhập và tải ảnh lên**

1. **Tạo tác vụ.** Sau khi người dùng đăng nhập qua Cognito, trình duyệt gọi `POST /jobs`. API Gateway xác thực token truy cập. Lambda ghi chủ sở hữu, mã tác vụ, khóa ảnh đầu vào và trạng thái `PENDING_UPLOAD` vào DynamoDB, rồi trả về mã tác vụ cùng URL PUT có chữ ký và thời hạn ngắn.
2. **Tải ảnh trực tiếp lên S3.** Trình duyệt ghi ảnh vào đúng khóa được cấp trong bucket đầu vào riêng tư đã bật tính năng quản lý phiên bản. Yêu cầu đã ký bắt buộc có tiêu đề `If-None-Match: *` để tránh ghi đè.

**B. Xử lý ảnh**

3. **Bắt đầu xử lý.** EventBridge chỉ nhận sự kiện S3 `Object Created` có tiền tố dành cho ảnh đầu vào, rồi chuyển tên bucket, khóa và mã phiên bản ảnh cho quy trình Standard của Step Functions. Việc ghi tệp vào bucket kết quả không kích hoạt tác vụ mới.
4. **Ngăn xử lý trùng.** Sau khi đối chiếu khóa ảnh, quy trình chỉ ghi mã phiên bản và chuyển trạng thái trong DynamoDB từ `PENDING_UPLOAD` sang `PROCESSING` nếu tác vụ vẫn đang chờ tải lên. Các lượt xử lý trùng dừng tại đây.
5. **Kiểm tra ảnh.** Lambda kiểm tra dung lượng, định dạng và kích thước theo pixel của đúng phiên bản ảnh đã ghi nhận. Nếu ảnh không hợp lệ, tác vụ chuyển sang `FAILED` mà không khởi chạy container.
6. **Chạy mô hình.** Step Functions dùng `ecs:runTask.sync` để khởi chạy và chờ tác vụ ECS trên Fargate. Tác vụ lấy đúng phiên bản container mô hình từ ECR, đọc ảnh đã kiểm tra và ghi mặt nạ phân vùng địa hình cùng bản đồ độ bất định theo từng pixel vào bucket S3 riêng tư.
7. **Xác định ảnh cần kiểm tra.** Sau khi tác vụ ECS kết thúc thành công, quy trình xác minh cả hai tệp rồi lưu khóa S3, phiên bản mô hình và điểm bất định vào DynamoDB. Nếu điểm bằng hoặc vượt ngưỡng đã chọn trên tập xác thực, trạng thái là `REVIEW_REQUIRED`. Nếu thấp hơn ngưỡng, trạng thái là `SUCCEEDED`.

**C. Xem và kiểm tra kết quả**

8. **Hiển thị kết quả.** Trình duyệt gọi định kỳ `GET /jobs/{id}`. API kiểm tra quyền sở hữu trước khi trả về trạng thái. Với cả hai trạng thái có kết quả ở bước 7, API trả thêm URL GET có chữ ký và thời hạn ngắn. Trình duyệt tải hai tệp từ S3 rồi chồng mặt nạ lên ảnh gốc.
9. **Lưu đánh giá.** Với ảnh được gắn cờ, người có quyền đánh giá xác nhận hoặc hiệu chỉnh dự đoán qua API. DynamoDB lưu quyết định theo mã tác vụ và phiên bản mô hình, giữ nguyên mặt nạ dự đoán ban đầu và nhãn gốc của bộ dữ liệu.

**Xử lý lỗi.** Nếu EventBridge không thể khởi chạy quy trình sau các lần thử lại, sự kiện sẽ vào hàng đợi SQS dành cho lỗi chuyển phát. Khi quy trình đã bắt đầu, Step Functions thử lại có giới hạn với lỗi tạm thời. Nếu không thể khắc phục, quy trình ghi trạng thái `FAILED` và không cấp liên kết tải kết quả chưa hoàn chỉnh.

#### Các dịch vụ AWS sử dụng

| Dịch vụ AWS | Mục đích dự kiến |
|---|---|
| Amazon Cognito | Xác thực người dùng và cấp token. |
| Amazon API Gateway và AWS Lambda | Phân quyền yêu cầu, kiểm tra quyền sở hữu job, API upload, trạng thái và review. |
| Amazon S3 | Lưu input, dữ liệu trung gian và kết quả riêng tư với mã hóa, quyền truy cập giới hạn và lifecycle. |
| Amazon EventBridge | Định tuyến sự kiện upload S3 đã lọc tới workflow. |
| AWS Step Functions | Điều phối bất đồng bộ, retry lỗi tạm thời và ghi trạng thái cuối. |
| Amazon ECS và AWS Fargate | Chạy inference task container theo nhu cầu trong private subnet của VPC, không có IP công khai. |
| Amazon ECR | Lưu image inference theo phiên bản. |
| Amazon DynamoDB | Lưu job ID, chủ sở hữu, trạng thái, metadata kết quả và quyết định review. |
| Amazon SQS | Nhận lỗi EventBridge gửi sự kiện tới target thông qua dead-letter queue (DLQ). |
| Amazon CloudWatch | Thu thập log, metric API, workflow và inference; cảnh báo lỗi và job thất bại. |
| AWS IAM và Amazon VPC | Tách quyền dịch vụ và giới hạn truy cập mạng của worker. |
| Amazon Bedrock (tùy chọn) | Diễn giải kết quả có căn cứ sau khi MVP được kiểm chứng và ngân sách được duyệt. |

#### Thiết kế thành phần theo AWS Well-Architected

- **Bảo mật:** yêu cầu access token Cognito và kiểm tra quyền sở hữu job tại API; chặn truy cập S3 công khai, mã hóa object và metadata, dùng presigned URL ngắn hạn theo object, cấu hình CORS giới hạn và tách IAM Role tối thiểu cho API, workflow, ECS task và execution. Dùng GitHub Actions OIDC thay cho access key dài hạn.
- **Độ tin cậy:** xác định trạng thái job (chờ upload, đang xử lý, thành công, cần review hoặc thất bại), claim job có điều kiện, retry giới hạn với backoff cho lỗi tạm thời và Catch ghi lỗi cuối. EventBridge DLQ xử lý lỗi gửi sự kiện; lỗi thực thi workflow phải có nhánh xử lý riêng.
- **Mạng:** Fargate chạy trong private subnet và cấu hình đường truy cập cần thiết tới ECR, S3, CloudWatch Logs qua VPC endpoint hoặc NAT theo yêu cầu kết nối và chi phí. Worker không cần endpoint inbound công khai. Availability Zone và chi phí mạng sẽ được rà soát trước khi triển khai.
- **Hiệu năng và chi phí:** lựa chọn Lambda container hay ECS Fargate theo bộ nhớ, kích thước model, thời gian chạy và chi phí đo thực tế. Truyền ảnh ngoài API, chỉ inference theo nhu cầu, giới hạn concurrency và áp dụng quy tắc lưu giữ.
- **Vận hành:** sử dụng log có cấu trúc kèm job ID, CloudWatch metric và alarm, container theo phiên bản, triển khai có thể tái lập và smoke test. Ghi nhận tỷ lệ job thành công, độ trễ và tỷ lệ review, thiết lập cleanup và rollback.

**Tài liệu kiến trúc:** [AWS Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/general-design-principles.html) · [API Gateway JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Tích hợp Step Functions với ECS/Fargate](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html) · [ECS VPC endpoints](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/vpc-endpoints.html). Biểu tượng: [AWS Labs AWS Icons for PlantUML](https://github.com/awslabs/aws-icons-for-plantuml).

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. Kiểm tra bộ dữ liệu NASA AI4MARS, giấy phép và chọn subset có nhãn.
2. Chuẩn bị cặp ảnh/mask, tách riêng train, validation và test set.
3. Huấn luyện mô hình phân vùng baseline, đánh giá và xác lập ngưỡng review trên validation set.
4. Xây dựng pipeline AWS từ upload, tiền xử lý, inference đến lưu kết quả.
5. Xây dựng dashboard, thiết lập CI, đóng gói container và hướng dẫn triển khai.
6. Kiểm thử toàn bộ pipeline, đo hiệu năng, viết hướng dẫn workshop và quy trình cleanup.

#### Yêu cầu kỹ thuật

- **Dữ liệu:** khởi đầu với khoảng 1.000–2.000 ảnh; ưu tiên một rover và ảnh có nhãn đầy đủ. Bỏ qua pixel không có nhãn khi đánh giá.
- **Mô hình:** semantic segmentation baseline, độ bất định theo pixel và cơ chế quyết định review. AI4MARS không có sẵn nhãn cần con người review.
- **Đánh giá:** IoU từng lớp, mIoU, precision/recall và confusion matrix; tỷ lệ chuyển review, calibration và lỗi còn lại trong các dự đoán được chấp nhận. Không dùng test set để chọn ngưỡng.
- **Cloud và bảo mật:** S3 riêng tư, presigned upload, IAM least privilege, không hard-code credential và giám sát job.
- **DevOps:** GitHub Actions chạy lint, pytest và Docker build; lưu image theo commit SHA trên ECR. CD dự kiến có approval, smoke test và rollback; đề xuất sử dụng Terraform hoặc AWS CDK cùng OIDC và IAM Role.
- **Phạm vi MVP:** kiểm tra dataset, segmentation, uncertainty scoring, AWS inference, dashboard, CloudWatch, CI, ECR image và demo. Full review queue, risk–coverage, calibration mở rộng, CD tự động và Bedrock là mục tiêu bổ sung.
- **Ngoài phạm vi:** điều hướng rover thực tế, video thời gian thực, huấn luyện liên tục, production SLA và hỗ trợ mọi rover ngay từ đầu.

### 5. Lộ trình và cột mốc

Các mốc dự kiến trong bản đề xuất ban đầu:

| Thời gian dự kiến (2026) | Kết quả cần hoàn thành |
|---|---|
| 06–12/11 | Kiểm tra dataset, thống nhất đề xuất, kiến trúc và phạm vi AWS. |
| 13–22/11 | Segmentation baseline, đánh giá và uncertainty scoring. |
| 23/11–02/12 | AWS ingestion, inference, giám sát và ECR. |
| 03–09/12 | Dashboard, CI/CD, smoke test, benchmark và rà soát chi phí. |
| 10–15/12 | Demo, ảnh minh chứng, hướng dẫn workshop, cleanup và báo cáo. |

Đây là mốc kế hoạch của đề xuất ban đầu, không phải ngày hoàn thành đã được xác minh.

### 6. Ước tính ngân sách

Bản đề xuất ban đầu chưa cung cấp Region chính thức, lưu lượng dự kiến hoặc tổng chi phí từ AWS Pricing Calculator. Nhóm sẽ xác định ngân sách tối đa và tính chi phí theo cấu hình được chọn trước khi triển khai.

| Hạng mục | Căn cứ ước tính dự kiến |
|---|---|
| S3 | Dung lượng ảnh, kết quả, request và truyền dữ liệu. |
| API Gateway và Lambda | Lượng API, bộ nhớ và thời gian chạy function. |
| EventBridge, Step Functions và SQS DLQ | Số sự kiện, chuyển trạng thái và request hàng đợi. |
| Cognito | Số người dùng hoạt động và các tính năng xác thực. |
| VPC | Chi phí VPC endpoint hoặc NAT và truyền dữ liệu nếu cần. |
| Lambda container hoặc ECS Fargate | Workload inference, bộ nhớ, CPU và thời gian xử lý mỗi ảnh. |
| DynamoDB | Bản ghi job/review, request đọc ghi và lưu trữ. |
| ECR và CloudWatch | Lưu container image, log, metric và thời gian lưu giữ. |
| Bedrock (tùy chọn) | Request hoặc token của model nếu kích hoạt. |
| **Tổng chi phí ước tính mỗi tháng** | **Chờ ước tính AWS Pricing Calculator.** |

Ưu tiên inference theo nhu cầu, giới hạn dung lượng dataset tải lên, chính sách lưu giữ và giám sát ngân sách. Chi phí thực tế sẽ được ghi nhận trong quá trình kiểm thử; giá ước tính không phải hóa đơn thực tế.

[AWS Pricing Calculator](https://calculator.aws/)

### 7. Đánh giá rủi ro

| Rủi ro | Biện pháp giảm thiểu |
|---|---|
| Chất lượng dữ liệu hạn chế hoặc nhãn không hợp lệ | Kiểm tra dataset, tách tập dữ liệu rõ ràng và bỏ qua pixel không có nhãn. |
| Dự đoán quá tự tin | Hiệu chỉnh ngưỡng review và đánh giá lỗi trên tập test độc lập. |
| Khối lượng human review quá lớn | Đo tỷ lệ chuyển review và sự đánh đổi giữa chất lượng và độ bao phủ. |
| Lỗi inference hoặc hạ tầng | Benchmark runtime, giám sát lỗi, retry có kiểm soát và lưu trạng thái job. |
| Truy cập dữ liệu trái phép | IAM least privilege, S3 riêng tư và tránh credential dài hạn. |
| Vượt ngân sách | Chốt ngân sách, theo dõi mức sử dụng và cleanup tài nguyên không dùng. |
| Thiếu thời gian hoặc mở rộng phạm vi | Ưu tiên MVP; hoãn Bedrock, đánh giá nâng cao và chức năng review mở rộng. |

**Kế hoạch dự phòng:** nếu inference trên cloud không phù hợp với ngân sách hoặc tiến độ, thử runtime thay thế, giữ baseline local và thu hẹp demo thay vì tuyên bố có kết quả cloud chưa được xác minh.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

- Mô hình phân vùng baseline có thể tái lập và đánh giá trên test set độc lập.
- Cơ chế đề xuất tự động chấp nhận hoặc human review dựa trên độ bất định.
- Demo AWS hoàn chỉnh từ upload ảnh đến hiển thị kết quả với metadata job và bằng chứng giám sát.
- Tài liệu triển khai, kiểm chứng và cleanup cùng CI và container theo phiên bản.

#### Giá trị dài hạn

Dự án tạo nền tảng nghiên cứu độ tin cậy của mô hình, so sánh chiến lược review và mở rộng sang dữ liệu rover khác. Đồng thời, nhóm có tài liệu workshop và quy trình cloud có thể tái sử dụng. Hệ thống là demo nghiên cứu, không phải công cụ điều hướng rover hoặc hệ thống được chứng nhận an toàn.

**Nguồn dữ liệu:** [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars). Đề xuất ban đầu ghi nhận khoảng 35.000 ảnh và 326.000 nhãn đóng góp từ cộng đồng; cần xác minh phiên bản và giấy phép trước khi sử dụng.

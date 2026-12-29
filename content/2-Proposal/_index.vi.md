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

Giai đoạn đầu dự kiến sử dụng khoảng 1.000–2.000 ảnh từ bộ dữ liệu AI4MARS của NASA. Nhóm đã có thể chạy mô hình và kiểm tra dự đoán trên máy cá nhân. Quy trình kết hợp S3, SQS và ECS dưới đây là phương án đề xuất cho AWS. Nhóm vẫn cần kiểm thử toàn bộ quy trình trên đám mây.

### 2. Phát biểu vấn đề

#### Vấn đề hiện tại

Mô hình phân vùng có thể nhận diện soil, bedrock, sand và big rock, nhưng ảnh khó, vùng bị che khuất hoặc điều kiện thị giác thay đổi có thể làm dự đoán kém ổn định. Hệ thống chỉ hiển thị kết quả cuối dễ che khuất độ bất định và tạo sự tin tưởng quá mức.

#### Giải pháp

MarsTriage AI sẽ tạo segmentation mask, uncertainty map và đề xuất có thể giải thích về việc tự động chấp nhận dự đoán hay yêu cầu con người kiểm tra. Bản ghi review sẽ tách biệt với nhãn ground truth gốc.

Câu hỏi nghiên cứu chính: **Liệu cơ chế review dựa trên độ bất định có giảm số dự đoán sai được tự động chấp nhận mà không chuyển quá nhiều ảnh cho con người kiểm tra hay không?**

#### Lợi ích và tỷ suất hoàn vốn (ROI)

Quy trình đề xuất có thể hỗ trợ người review ưu tiên ảnh khó, tăng khả năng truy xuất nguồn gốc và đo lường sự đánh đổi giữa chất lượng dự đoán và khối lượng review. Dự án cũng tạo cơ hội thực hành thị giác máy tính trên AWS và quy trình kỹ thuật có thể tái lập. ROI tài chính chưa được định lượng trong đề xuất ban đầu, phụ thuộc vào chi phí xử lý và công sức review thực tế.

### 3. Kiến trúc giải pháp

Người dùng có thể tải ảnh từ xe tự hành lên rồi đóng trang trong lúc mô hình xử lý. Trình duyệt gửi yêu cầu tạo tác vụ qua API và tải ảnh trực tiếp lên Amazon S3. Một tiến trình trong mạng con riêng sẽ xử lý ảnh ở chế độ nền. Khi quay lại, người dùng có thể tra cứu kết quả bằng mã tác vụ.

**Sơ đồ kiến trúc AWS đề xuất**

![Kiến trúc AWS của MarsTriage AI. API Gateway và Lambda quản lý tác vụ trong DynamoDB. S3 gửi thông báo đến SQS để tiến trình ECS trong mạng con riêng xử lý ảnh và lưu kết quả vào S3.](../../images/2-Proposal/mars-triage-aws-architecture.webp)

[Xem sơ đồ kiến trúc ở kích thước đầy đủ](../../images/2-Proposal/mars-triage-aws-architecture.webp)

*Hàng trên: yêu cầu API và trạng thái tác vụ. Hàng giữa: tải ảnh, xếp hàng và chạy mô hình. Hàng dưới: triển khai container và giám sát hệ thống.*

#### Quy trình hoạt động end-to-end

1. **Tạo tác vụ.** Giao diện gọi `POST /jobs` qua Amazon API Gateway. AWS Lambda kiểm tra quyền truy cập, tạo bản ghi `PENDING_UPLOAD` trong Amazon DynamoDB rồi trả về mã tác vụ và URL tải lên có chữ ký, hiệu lực ngắn.
2. **Tải ảnh lên.** Trình duyệt ghi ảnh trực tiếp vào đúng vị trí được cấp trong bucket S3 đầu vào. Khi có ảnh mới, S3 gửi tên bucket, khóa đối tượng và mã phiên bản ảnh đến Amazon SQS. Chỉ ảnh tải lên vùng đầu vào mới kích hoạt xử lý.
3. **Chạy mô hình.** Tiến trình xử lý trên Amazon Elastic Container Service (ECS) đọc thông điệp từ SQS, đối chiếu ảnh với tác vụ và chỉ chuyển trạng thái sang `PROCESSING` nếu tác vụ đang chờ xử lý. Tiến trình tải ảnh từ S3, kiểm tra tính hợp lệ rồi chạy mô hình phân vùng địa hình. Thông báo trùng cho tác vụ đã hoàn tất không làm mô hình chạy lại.
4. **Lưu kết quả.** Tiến trình ghi mặt nạ phân vùng, ảnh chồng lớp và bản đồ độ bất định vào bucket kết quả. Trước khi xóa thông điệp khỏi hàng đợi, tiến trình lưu vị trí các tệp, phiên bản mô hình và điểm bất định vào DynamoDB. Nếu điểm bằng hoặc vượt ngưỡng đã chọn trên tập xác thực, trạng thái là `REVIEW_REQUIRED`; nếu thấp hơn, trạng thái là `SUCCEEDED`.
5. **Kiểm tra dự đoán.** Giao diện gọi `GET /jobs/{id}`. Lambda kiểm tra quyền sở hữu rồi trả về trạng thái và liên kết có chữ ký khi kết quả đã sẵn sàng. Người đánh giá có thể kiểm tra vùng có độ bất định cao và lưu bản hiệu chỉnh riêng, giữ nguyên dự đoán ban đầu và nhãn gốc của bộ dữ liệu.

**Xử lý lỗi.** Thiết kế đề xuất dùng một hàng đợi SQS để phân phối tác vụ và một hàng đợi lỗi riêng cho các thông điệp đã hết lượt thử lại. Với ảnh không hợp lệ, tiến trình ghi trạng thái `FAILED` rồi xóa thông điệp. Với lỗi tạm thời, hệ thống cho phép thử lại khi hết thời gian ẩn thông điệp. Khi thông điệp vào hàng đợi lỗi, tiến trình khôi phục chuyển tác vụ chưa hoàn tất sang `FAILED` và gửi cảnh báo cho nhóm.

#### Các dịch vụ AWS sử dụng

| Thành phần | Vai trò trong kiến trúc đề xuất |
|---|---|
| Amazon API Gateway và AWS Lambda | Tiếp nhận yêu cầu, kiểm tra quyền truy cập và cấp liên kết S3 ngắn hạn. |
| Amazon DynamoDB | Lưu chủ sở hữu, trạng thái tác vụ, phiên bản mô hình, vị trí kết quả và quyết định đánh giá. |
| Amazon S3 | Lưu ảnh đầu vào và kết quả trong hai bucket riêng tư. |
| Amazon SQS | Giữ thông báo tải ảnh trong hàng đợi cho đến khi có tiến trình sẵn sàng xử lý. |
| Amazon ECS và Amazon VPC | Chạy container suy luận trong mạng con riêng, không cấp địa chỉ IP công khai. |
| GitHub Actions và Amazon ECR | GitHub Actions tạo ảnh container từ mã nguồn đã duyệt và đẩy lên ECR. ECS tải đúng phiên bản này khi khởi chạy. |
| Amazon CloudWatch | Thu thập nhật ký và cảnh báo khi tác vụ bị treo hoặc liên tục gặp lỗi. |

#### Thiết kế thành phần theo AWS Well-Architected

- **Quyền truy cập:** Lambda kiểm tra chủ sở hữu tác vụ trước khi cấp liên kết. Tiến trình suy luận được đọc ảnh đầu vào và ghi kết quả nhưng không được công khai hai bucket.
- **Độ tin cậy:** dùng mã tác vụ và phiên bản ảnh để nhận diện mỗi lần tải lên. Tiến trình cập nhật DynamoDB có điều kiện để giành quyền xử lý tác vụ trong thời gian giới hạn. Nếu tiến trình dừng trước khi lưu kết quả, tiến trình khác có thể tiếp quản khi quyền xử lý hết hạn.
- **Kết nối mạng:** đặt tiến trình suy luận trong mạng con riêng. Dùng VPC endpoint hoặc NAT gateway để kết nối đến các dịch vụ lưu trữ, hàng đợi, kho ảnh container và hệ thống ghi nhật ký.
- **Tài nguyên và chi phí:** Amazon ECS quản lý tiến trình suy luận. Lần đo hiệu năng đầu tiên dự kiến dùng AWS Fargate theo [thiết kế của dự án](https://github.com/LUONGDUCTHINH/marstriage-ai#system-architecture). Amazon EC2 là phương án khác để chạy tác vụ ECS, không phải một bước suy luận thứ hai.
- **Vận hành:** dùng mã tác vụ để tra cứu phiên bản container và nhật ký. Theo dõi thời gian chờ trong hàng đợi, thời gian xử lý, tỷ lệ lỗi và tỷ lệ ảnh cần người kiểm tra.

**Tài liệu kiến trúc:** [Thông báo sự kiện S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) · [Hàng đợi lỗi SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) · [Các lựa chọn hạ tầng cho ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-configuration.html).

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. Kiểm tra bộ dữ liệu NASA AI4MARS, giấy phép và chọn subset có nhãn.
2. Chuẩn bị cặp ảnh/mask, tách riêng train, validation và test set.
3. Huấn luyện mô hình phân vùng baseline, đánh giá và xác lập ngưỡng review trên validation set.
4. Kết nối API quản lý tác vụ với DynamoDB, cấu hình S3 gửi thông báo tải ảnh đến SQS và chạy thử tiến trình ECS với một ảnh mẫu.
5. Xây dựng dashboard, thiết lập CI, đóng gói container và hướng dẫn triển khai.
6. Kiểm thử với ảnh hợp lệ, tệp không hợp lệ, thông báo trùng và tiến trình bị gián đoạn. Ghi lại thời gian xử lý, chụp giao diện và nhật ký CloudWatch rồi viết hướng dẫn dọn dẹp tài nguyên.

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
| 23/11–02/12 | Tải ảnh lên S3, gửi thông báo qua SQS, chạy mô hình trên ECS, lưu ảnh container trong ECR và giám sát bằng CloudWatch. |
| 03–09/12 | Dashboard, CI/CD, smoke test, benchmark và rà soát chi phí. |
| 10–15/12 | Demo, ảnh minh chứng, hướng dẫn workshop, cleanup và báo cáo. |

Đây là mốc kế hoạch của đề xuất ban đầu, không phải ngày hoàn thành đã được xác minh.

### 6. Ước tính ngân sách

Bản đề xuất ban đầu chưa cung cấp Region chính thức, lưu lượng dự kiến hoặc tổng chi phí từ AWS Pricing Calculator. Nhóm sẽ xác định ngân sách tối đa và tính chi phí theo cấu hình được chọn trước khi triển khai.

| Hạng mục | Căn cứ ước tính dự kiến |
|---|---|
| S3 | Dung lượng ảnh, kết quả, request và truyền dữ liệu. |
| API Gateway và Lambda | Lượng API, bộ nhớ và thời gian chạy function. |
| SQS | Số yêu cầu gửi, nhận, thử lại và xóa thông điệp, kể cả lần đọc khi hàng đợi trống và yêu cầu đến hàng đợi lỗi. |
| VPC | Chi phí VPC endpoint hoặc NAT và truyền dữ liệu nếu cần. |
| Tiến trình ECS | Tính chi phí vCPU và bộ nhớ Fargate trong toàn bộ thời gian chạy, kể cả lúc chờ. Nếu dùng EC2 thay thế, tính số giờ chạy máy và dung lượng lưu trữ. |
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
| Thông báo trùng hoặc gián đoạn suy luận | Kiểm tra mã tác vụ và phiên bản ảnh, thử lại khi gặp lỗi tạm thời và cảnh báo khi có thông điệp trong hàng đợi lỗi. |
| Truy cập dữ liệu trái phép | IAM least privilege, S3 riêng tư và tránh credential dài hạn. |
| Vượt ngân sách | Chốt ngân sách, theo dõi mức sử dụng và cleanup tài nguyên không dùng. |
| Thiếu thời gian hoặc mở rộng phạm vi | Ưu tiên MVP; hoãn Bedrock, đánh giá nâng cao và chức năng review mở rộng. |

**Kế hoạch dự phòng:** nếu việc kiểm thử trên AWS vẫn tạm dừng, nhóm sẽ trình diễn mô hình trên CPU tại máy cá nhân và báo cáo riêng các số đo. Chỉ xác nhận chạy thành công trên AWS sau khi kiểm chứng hàng đợi, kết nối mạng riêng và việc tải kết quả.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

- Mô hình phân vùng baseline có thể tái lập và đánh giá trên test set độc lập.
- Cơ chế đề xuất tự động chấp nhận hoặc human review dựa trên độ bất định.
- Bản trình diễn AWS cho phép theo dõi một mã tác vụ từ lúc tải ảnh lên đến khi xem kết quả trên giao diện, kèm tệp đầu ra, trạng thái DynamoDB và nhật ký CloudWatch.
- Tài liệu triển khai, kiểm chứng và cleanup cùng CI và container theo phiên bản.

#### Giá trị dài hạn

Dự án tạo nền tảng nghiên cứu độ tin cậy của mô hình, so sánh chiến lược review và mở rộng sang dữ liệu rover khác. Đồng thời, nhóm có tài liệu workshop và quy trình cloud có thể tái sử dụng. Hệ thống là demo nghiên cứu, không phải công cụ điều hướng rover hoặc hệ thống được chứng nhận an toàn.

**Nguồn dữ liệu:** [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars). Đề xuất ban đầu ghi nhận khoảng 35.000 ảnh và 326.000 nhãn đóng góp từ cộng đồng; cần xác minh phiên bản và giấy phép trước khi sử dụng.

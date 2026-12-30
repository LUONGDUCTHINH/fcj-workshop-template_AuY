---
title: "Nhật ký công việc tuần 9"
date: 2026-12-07
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Thời gian:** 07/12/2026 – 11/12/2026

### Mục tiêu tuần 9:

- Xác định nhật ký và chỉ số giúp tìm nguyên nhân tác vụ xử lý ảnh bị chậm hoặc thất bại.
- Phân biệt minh chứng của quy trình E0 với các bước còn phải kiểm chứng cho E1.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Phạm vi giám sát:** <br>&emsp; - Đọc ghi chú bảo mật RC6 ngày 14/12. Liệt kê nhật ký E0 có thể xem và các bước kiểm tra E1 trên AWS còn chờ phê duyệt. | 07/12/2026 | 07/12/2026 | [Khắc phục bảo mật RC6](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/e70edbebae9dd11bf08c8b34b3b0edea05c83848) |
| 3 | **Giám sát EC2 và Fargate:** <br>&emsp; - So sánh chỉ số CPU và trạng thái EC2 với nhật ký tác vụ ECS. Xác định nơi cần kiểm tra khi container suy luận dừng bất thường. | 08/12/2026 | 08/12/2026 | [Chỉ số EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html) <br> [Log ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |
| 4 | **Theo dõi một tác vụ:** <br>&emsp; - Dùng mã tác vụ mẫu để liên kết yêu cầu API, trạng thái DynamoDB và nhật ký worker. Ghi cách đối chiếu mốc thời gian mà không lưu token hay URL ký sẵn. | 09/12/2026 | 09/12/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [Log ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |
| 5 | **Tác vụ tồn đọng trong hàng đợi:** <br>&emsp; - Đối chiếu tuổi của tin nhắn cũ nhất với số tin nhắn đang chờ trong SQS. Phác thảo cảnh báo khi hàng đợi tồn đọng kéo dài và liệt kê nhật ký worker cần xem. | 10/12/2026 | 10/12/2026 | [Chỉ số SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) <br> [Cảnh báo CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| 6 | **Minh chứng tích hợp:** <br>&emsp; - Liệt kê minh chứng cần có cho lần chạy E0 thành công: trạng thái tác vụ, nhật ký worker và 7 tệp đã xác minh. Đánh dấu ảnh chụp còn thiếu và các bước kiểm tra E1 trên AWS là chưa hoàn tất. | 11/12/2026 | 11/12/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [Log ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |

### Kết quả đạt được tuần 9:

Tôi học cách dùng mã tác vụ để đối chiếu các mốc thời gian trong CloudWatch, từ đó phân biệt thời gian chờ trong hàng đợi với thời gian chạy mô hình.

- Tôi biết cách phân biệt tác vụ còn chờ trong SQS với tác vụ đã khởi chạy nhưng gặp lỗi.
- Tôi xác định được các dòng nhật ký, mốc thời gian và tệp kết quả cần có trong báo cáo kiểm thử.
- Tôi tách kết quả kiểm tra E1 cục bộ khỏi minh chứng xử lý tác vụ E0 trên AWS.

### Đọc thêm

- [Log ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html)
- [Chỉ số SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)

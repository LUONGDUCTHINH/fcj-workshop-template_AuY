---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

#### Tổng quan

Theo dõi một ảnh địa hình sao Hỏa qua **MARSTRIAGE-AI**. Bạn sẽ xem mặt nạ phân vùng, tìm vùng dự đoán chưa chắc chắn và thử sửa một vùng trên máy cá nhân.

**Chọn cách thực hành**

- **Có máy đã chuẩn bị mô hình:** làm theo mục 5.2 và 5.7 để chạy bằng CPU. Bạn có thể xuất bản sửa mà không cần tài khoản AWS.
- **Chỉ có mã nguồn:** đọc cấu hình ở mục 5.3–5.6, sau đó đối chiếu số liệu phiên E1.73 ở mục 5.7–5.8. Có thể dùng gói demo ngoại tuyến đã dựng sẵn nếu nhóm cung cấp.
- **AWS On-demand:** đăng nhập Cognito trên giao diện E1.73 đã cấu hình, gửi một ảnh và theo dõi trạng thái ở mục 5.7.

**E1.73 On-demand** xử lý một ảnh mỗi lượt và một tác vụ tại một thời điểm. Cả môi trường dùng chung 10 lượt mỗi ngày, đặt lại lúc 00:00 giờ Việt Nam. Hệ thống tính lượt khi chấp nhận ảnh sau bước xác minh trên S3, kể cả khi suy luận sau đó thất bại.

Ngày 30/12/2026, tác vụ **E1.73 On-demand** tại Sydney đạt trạng thái `SUCCEEDED`. Cả 13 tệp trong `E1.73-results.zip` khớp SHA-256 trong `completed.json`. E1.72 là mốc thử nghiệm trước đó.

#### Nội dung

1. [Giới thiệu](5.1-introduction/)
2. [Chuẩn bị môi trường và tài nguyên](5.2-environment-and-resource-preparation/)
3. [Triển khai backend với AWS Lambda và API Gateway](5.3-lambda-api-gateway/)
4. [Cấu hình Amazon S3 và Amazon SQS](5.4-s3-sqs/)
5. [Triển khai mô hình AI với Amazon ECS và AWS Fargate](5.5-ecs-fargate/)
6. [Cấu hình giám sát bằng Amazon CloudWatch](5.6-configure-cloudwatch/)
7. [Tích hợp và kiểm thử hệ thống](5.7-system-integration-and-testing/)
8. [Dọn dẹp và quản lý chi phí](5.8-cleanup-and-cost-management/)

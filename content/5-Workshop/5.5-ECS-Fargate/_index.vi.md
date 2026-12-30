---
title: "Triển khai mô hình AI với Amazon ECS và AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/vi/5-workshop/5.5-configure-cloudfront/"]
---

### 1. Kiểm tra bản phát hành

1. Xác định mô hình `segformer-b0-e1-20261201`. Phân biệt gói mô hình riêng với hai ZIP Lambda ở phần 5.3.
2. Trong ECR, tìm ảnh container của worker đã duyệt. So sánh digest với cấu hình triển khai và kiểm tra kết quả quét của đúng digest đó. Nếu chỉ có tên thẻ, chưa đủ căn cứ để chọn phiên bản.
3. Trong `integration/worker.tf`, so sánh định nghĩa tác vụ với bảng dưới. Xác nhận vai trò thực thi có thể lấy ảnh và ghi log, còn vai trò tác vụ có quyền xử lý dữ liệu cần thiết.

![Kho ECR marstriage-ai/dev/inference hiển thị ảnh SegFormer-B0 E1 phiên bản RC8, kích thước 385,56 MB.](../../../images/5-Workshop/console/ecr-images.jpg)

*Kho ECR marstriage-ai/dev/inference hiển thị ảnh SegFormer-B0 E1 phiên bản RC8, kích thước 385,56 MB.*

| Thuộc tính | Giá trị tham chiếu |
|---|---|
| Runtime | AWS Fargate · Linux/ARM64 |
| CPU | 2048 units (2 vCPU) |
| RAM | 4096 MiB (4 GiB) |
| Network | awsvpc |

![Revision 1 của worker E1 dùng Fargate, Linux/ARM64, mạng awsvpc, 2 vCPU và 4 GiB RAM.](../../../images/5-Workshop/console/ecs-definition.jpg)

*Revision 1 của worker E1 dùng Fargate, Linux/ARM64, mạng awsvpc, 2 vCPU và 4 GiB RAM.*

![Trường Image của worker ghim phiên bản bằng SHA-256. Mở chi tiết RC8 trong ECR để đối chiếu toàn bộ mã băm.](../../../images/5-Workshop/console/worker-image.jpg)

*Trường Image của worker ghim phiên bản bằng SHA-256. Mở chi tiết RC8 trong ECR để đối chiếu toàn bộ mã băm.*

### 2. Theo dõi một tác vụ

1. Kiểm tra đường mạng từ subnet của worker đến ECR, S3, SQS, DynamoDB và CloudWatch Logs. Nếu tác vụ dừng trước khi chạy, đọc lý do dừng và kiểm tra quyền tải container.
2. Với E1.73 On-demand, để Dispatcher gọi `RunTask`. Không khởi chạy thêm bản sao thủ công. Theo dõi trạng thái ECS từ PENDING đến RUNNING rồi STOPPED.
3. Đối chiếu mã thoát container, trạng thái ứng dụng và kết quả S3. Worker nhận mã qua SQS, đọc ảnh, chạy mô hình rồi lưu kết quả. Chỉ xác nhận thành công khi bản ghi là `SUCCEEDED` và bộ tệp khớp như phần 5.7.

Ngân sách 12 phút bắt đầu trước lệnh `RunTask`. Nếu tác vụ vẫn chạy ở giây thứ 630, hệ thống yêu cầu dừng để dành thời gian kết thúc. Cần kiểm tra thời điểm dừng thực tế. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)

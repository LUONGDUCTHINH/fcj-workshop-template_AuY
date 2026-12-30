---
title: "Triển khai backend với AWS Lambda và API Gateway"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/vi/5-workshop/5.3-deploy-backend-ec2/"]
---

### 1. Đối chiếu ba hàm Lambda

1. Trong Lambda, tìm tiền tố `marstriage-ai-e1-dev-`. Xác định API (`review-api`), điều phối (`dispatcher`) và giám sát thời hạn (`deadline`).
2. Trong `lambda.tf`, đối chiếu tệp ZIP, mã băm, vai trò và cấu hình của từng hàm với bản phát hành được duyệt. Kiểm tra bảng lưu tác vụ và bảng lưu đánh giá trong cấu hình DynamoDB.
3. Chạy lại kiểm tra ở 5.2 nếu thay đổi cấu hình. Người vận hành rà soát kế hoạch Terraform của E1 trước khi triển khai. Dừng nếu kế hoạch thay thế bảng dữ liệu hoặc tác động môi trường E0.

### 2. Kiểm tra đường đi của yêu cầu

1. Mở `integration/web.tf`. Xác định HTTP API, Lambda integration và JWT authorizer. Đối chiếu issuer và audience với Cognito, rồi kiểm tra CORS cho đúng địa chỉ giao diện.
2. Tìm bốn tuyến On-demand dưới đây trong cấu hình API. Các tuyến đánh giá là phần riêng của thiết kế E1.
3. Đăng nhập bằng Cognito PKCE. Khi gửi ảnh, trình duyệt tạo mã mới bắt đầu bằng `e173`. Kiểm tra phản hồi cấp URL tải lên có thời hạn.

```text
POST /web/jobs
POST /web/jobs/{job_id}/complete-upload
GET  /web/jobs/{job_id}
GET  /web/jobs/{job_id}/results
```

Tải ảnh lên S3 giữa hai lệnh POST. Với lỗi xác thực, kiểm tra phiên và quyền trước khi thử lại. Không ghi token hoặc URL có chữ ký vào báo cáo.

![Các tuyến API được bảo vệ bằng JWT](../../../images/5-Workshop/api-authorization.png)

**Tài liệu nền E1.72**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)

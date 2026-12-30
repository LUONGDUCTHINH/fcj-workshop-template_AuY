---
title: "Dọn dẹp và quản lý chi phí"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## 5.8.1 Theo dõi chi phí AWS

1. Để đối chiếu với AWS Budgets, chọn cùng kỳ, phạm vi và cách tính chi phí trong Cost Explorer. Kiểm tra các bộ lọc đang áp dụng trước khi so sánh. Để xem riêng phần chi phí dự án tại Sydney, lọc theo khu vực và thẻ dự án nếu đã bật thẻ phân bổ chi phí.
2. Tách Fargate khỏi S3, ECR, DynamoDB, CloudWatch và mạng. Ghi riêng phần tài nguyên dùng chung chưa phân bổ được. Tính thêm thời gian Lambda của Dispatcher và lịch Observer mỗi phút khi bật On-demand.
3. Đối chiếu cấu hình 2 vCPU và 4 GiB với thời gian ở 5.6. Ghi riêng hóa đơn thực tế, ước tính trong Proposal và ngân sách tài khoản.

![Cả hai ngân sách tháng đều hiển thị mức 100 USD, đã dùng 2,77 USD và dự báo 2,90 USD. Ảnh chưa tách chi phí riêng của MARSTRIAGE-AI.](../../../images/5-Workshop/console/budget.jpg)

*Cả hai ngân sách tháng đều hiển thị mức 100 USD, đã dùng 2,77 USD và dự báo 2,90 USD. Ảnh chưa tách chi phí riêng của MARSTRIAGE-AI.*

![Chi phí theo ngày trong Cost Explorer từ 30/11 đến 30/12/2026](../../../images/5-Workshop/console/cost-daily.jpg)

*Chi phí theo ngày trong Cost Explorer từ 30/11 đến 30/12/2026. Biểu đồ gộp các dịch vụ (`Group by = None`) và áp dụng 4 bộ lọc. Tổng hiển thị `-$0.00` chưa đủ để kết luận dự án không phát sinh chi phí. Để xem chi phí theo dịch vụ, chọn 01–30/12/2026, giữ Daily, chọn Group by → Dimension → Service và Filters → Region → Asia Pacific (Sydney).*

## 5.8.2 Quản lý và dọn dẹp tài nguyên

1. Xuất lịch sử trước khi đóng giao diện Local. Nhấn Control+C trong Terminal của ứng dụng.
2. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.
3. Kiểm tra ECS, số thông điệp chờ, đang xử lý, bị trì hoãn trong SQS và DLQ. Nếu trạng thái chưa rõ, báo người vận hành và giữ nguyên bản ghi điều phối.
4. Liệt kê phiên bản S3, ảnh ECR, bảng DynamoDB và log cần giữ. Chỉ xóa tài nguyên tạm đã được phép dọn dẹp. Đặt lịch kiểm tra lại chi phí.

![Lúc 20:41 ngày 30/12/2026 (UTC+7), cụm E1 vẫn Active với 0 tác vụ chạy và 0 tác vụ chờ.](../../../images/5-Workshop/console/ecs-check.jpg)

*Lúc 20:41 ngày 30/12/2026 (UTC+7), cụm E1 vẫn Active với 0 tác vụ chạy và 0 tác vụ chờ.*

Đối chiếu [ảnh SQS ở mục 5.4](../5.4-s3-sqs/). Hai ảnh ghi nhận trạng thái tại từng thời điểm và không đủ để kết luận chi phí đã về 0.

**Tạm ngưng dịch vụ.** Khi cần tạm ngưng, người vận hành chặn lượt mới trước và giữ Dispatcher cùng Observer hoạt động đến khi xác nhận các tác vụ đã dừng. Bảng dưới chỉ ghi số liệu lịch sử E1.72.

| Sau E1.72 · 30/12/2026 02:45 UTC | Giá trị |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

Số liệu SQS là giá trị gần đúng tại thời điểm kiểm tra. Các số 0 không xác nhận toàn bộ tài nguyên đã bị xóa hoặc chi phí đã về 0.

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)

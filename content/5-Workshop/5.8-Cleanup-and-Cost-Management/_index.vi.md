---
title: "Dọn dẹp và quản lý chi phí"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

**Đi tới mục** [5.8.1](#part-5-8-1) · [5.8.2](#part-5-8-2) · [5.8.3](#part-5-8-3) · [5.8.4](#part-5-8-4) · [5.8.5](#part-5-8-5) · [5.8.6](#part-5-8-6) · [5.8.7](#part-5-8-7)

## 5.8.1 Xác định phạm vi chi phí {#part-5-8-1}

1. Để đối chiếu với AWS Budgets, chọn cùng kỳ, phạm vi và cách tính chi phí trong Cost Explorer. Kiểm tra các bộ lọc đang áp dụng trước khi so sánh. Để xem riêng phần chi phí dự án tại Sydney, lọc theo khu vực và thẻ dự án nếu đã bật thẻ phân bổ chi phí.
2. Tách Fargate khỏi S3, ECR, DynamoDB, CloudWatch và mạng. Ghi riêng phần tài nguyên dùng chung chưa phân bổ được. Tính thêm thời gian Lambda của Dispatcher và lịch Observer mỗi phút khi bật On-demand.
3. Đối chiếu cấu hình 2 vCPU và 4 GiB với thời gian ở 5.6. Ghi riêng hóa đơn thực tế, ước tính trong Proposal và ngân sách tài khoản.

Chi phí xử lý một ảnh và chi phí duy trì môi trường phát triển trả lời hai câu hỏi khác nhau. Ghi khoảng thời gian chạy rồi liệt kê các thành phần còn tồn tại sau khi dừng. Ảnh container, phiên bản S3 cũ, log và lịch gọi hàm có thể vẫn còn khi số task đang chạy đã về 0.

## 5.8.2 Ước tính một lượt chạy từ số liệu đo {#part-5-8-2}

| Dịch vụ | Đại lượng cần thu thập |
|---|---|
| Fargate | Nhân giờ tính phí với tổng đơn giá của 2 vCPU và 4 GiB RAM Linux ARM64 tại Sydney. |
| Lambda | Với từng hàm, nhân thời gian giây với số GiB cấp phát rồi tính thêm phí yêu cầu. |
| S3, ECR | Ghi GB-tháng lưu trữ, phiên bản giữ lại và phí yêu cầu tương ứng. |
| API Gateway, SQS, DynamoDB | Đếm cả lượt hỏi tiến độ, thao tác hàng đợi và các lượt đọc ghi bảng. |
| CloudWatch, mạng | Xem lượng log ghi vào, thời gian lưu, đường truyền và tài nguyên mạng đã cấp. |

Ví dụ giả định một tác vụ được tính phí 90 giây. Khi đó mức dùng là 0,05 vCPU-giờ và 0,10 GiB-giờ. Đưa lượng dùng và đơn giá hiện hành của Sydney vào [AWS Pricing Calculator](https://calculator.aws/). Mốc 90 giây chỉ là giả định. Đối chiếu dữ liệu tính phí thực trước khi công bố số tiền.

## 5.8.3 Đọc Cost Explorer {#part-5-8-3}

Mở **Billing and Cost Management → Cost Explorer**. Xóa bộ lọc cũ, chọn ngày chạy và nhóm chi phí hằng ngày theo dịch vụ. Lưu góc nhìn toàn tài khoản trước. Sau đó tạo góc nhìn thứ hai lọc Sydney và thẻ dự án đã kích hoạt. Kiểm tra khoản tín dụng hoặc tài nguyên dùng chung có giải thích được chênh lệch hay không.

![Chi phí theo ngày trong Cost Explorer từ 30/11 đến 30/12/2026](../../../images/5-Workshop/console/cost-daily.jpg)

*Chi phí theo ngày trong Cost Explorer từ 30/11 đến 30/12/2026. Biểu đồ gộp các dịch vụ (`Group by = None`) và áp dụng 4 bộ lọc. Tổng hiển thị `-$0.00` chưa đủ để kết luận dự án không phát sinh chi phí. Để xem chi phí theo dịch vụ, chọn 01–30/12/2026, giữ Daily, chọn Group by → Dimension → Service và Filters → Region → Asia Pacific (Sydney).*

## 5.8.4 Cấu hình AWS Budgets {#part-5-8-4}

Trong **Budgets → Create budget**, chọn ngân sách chi phí theo tháng và kiểm tra phạm vi, số tiền cùng người nhận. Ví dụ đặt ngưỡng 50%, 80% và 100% để có thời gian xử lý. Kiểm tra cả thông báo thực chi và dự báo. Cảnh báo đơn thuần không dừng tác vụ. Xem các ngân sách đã có trước khi tạo thêm.

![Cả hai ngân sách tháng đều hiển thị mức 100 USD, đã dùng 2,77 USD và dự báo 2,90 USD. Ảnh chưa tách chi phí riêng của MARSTRIAGE-AI.](../../../images/5-Workshop/console/budget.jpg)

*Cả hai ngân sách tháng đều hiển thị mức 100 USD, đã dùng 2,77 USD và dự báo 2,90 USD. Ảnh chưa tách chi phí riêng của MARSTRIAGE-AI.*

## 5.8.5 Giảm chi phí có thể tránh {#part-5-8-5}

Duy trì giới hạn On-demand và đo thời gian khởi động trước khi tăng số lượt song song. Chỉ so ARM64 với nền tảng khác trên cùng tải. Sau khi xuất bằng chứng, rà lại thời hạn lưu log. Cân nhắc chính sách vòng đời cho phiên bản S3 cũ và ảnh ECR không dùng, đồng thời giữ những digest và phiên bản cần để tái lập kết quả.

## 5.8.6 Dọn dẹp theo thứ tự phụ thuộc {#part-5-8-6}

1. Xuất lịch sử trước khi đóng giao diện Local. Nhấn Control+C trong Terminal của ứng dụng.
2. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.
3. Kiểm tra ECS, số thông điệp chờ, đang xử lý, bị trì hoãn trong SQS và DLQ. Nếu trạng thái chưa rõ, báo người vận hành và giữ nguyên bản ghi điều phối.
4. Liệt kê phiên bản S3, ảnh ECR, bảng DynamoDB và log cần giữ. Chỉ xóa tài nguyên tạm đã được phép dọn dẹp. Đặt lịch kiểm tra lại chi phí.

Khi ngừng hẳn một môi trường riêng, trước tiên liệt kê nguồn kích hoạt và quyền truy cập API. Kiểm tra tác vụ đang hoạt động trước khi gỡ bộ phận giám sát. Đối chiếu hàng đợi, sao lưu bảng và tệp cần giữ rồi cùng chủ tài nguyên rà ảnh tạm, log và tài nguyên mạng. Giữ các thành phần dùng chung.

`terraform destroy` tác động đến những tài nguyên do state đã chọn quản lý. Trước khi xóa, xem workspace và kế hoạch hủy. Cả hai hàng đợi đều khai báo `prevent_destroy`. Khi kế hoạch bị chặn, cần kiểm tra lại quyền sở hữu. Bài thực hành không yêu cầu xóa tài nguyên.

## 5.8.7 Kiểm tra cuối buổi {#part-5-8-7}

![Lúc 20:41 ngày 30/12/2026 (UTC+7), cụm E1 vẫn Active với 0 tác vụ chạy và 0 tác vụ chờ.](../../../images/5-Workshop/console/ecs-check.jpg)

*Lúc 20:41 ngày 30/12/2026 (UTC+7), cụm E1 vẫn Active với 0 tác vụ chạy và 0 tác vụ chờ.*

Đối chiếu [ảnh SQS ở mục 5.4](../5.4-s3-sqs/). Hai ảnh ghi nhận trạng thái tại từng thời điểm và không đủ để kết luận chi phí đã về 0.

**Tạm ngưng dịch vụ.** Khi cần tạm ngưng, người vận hành chặn lượt mới trước và giữ Dispatcher cùng Observer hoạt động đến khi xác nhận các tác vụ đã dừng. Bảng dưới chỉ ghi số liệu lịch sử E1.72.

| Sau E1.72 · 30/12/2026 02:45 UTC | Giá trị |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

Số liệu SQS là giá trị gần đúng tại thời điểm kiểm tra. Các số 0 không xác nhận toàn bộ tài nguyên đã bị xóa hoặc chi phí đã về 0.

Lưu trạng thái task cuối cùng, số tin gồm cả DLQ, danh sách tài nguyên giữ lại và ngày kiểm tra lại chi phí. Giao người phụ trách từng mục chưa xác minh. Kiểm tra hàng đợi và xác minh kết quả là hai bước riêng.

**Nội dung bàn giao.** Ghi kỳ tính phí, khu vực, phạm vi tài khoản, mức bao phủ của thẻ và cách tính chi phí. Với mỗi tài nguyên giữ lại, ghi lý do và ngày rà soát. Ví dụ giữ đúng manifest ECR trong thời gian nhóm cần tái lập bản demo rồi xem lại khi đổi bản phát hành. Tách dự toán của dự án khỏi dự báo của toàn tài khoản.

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)

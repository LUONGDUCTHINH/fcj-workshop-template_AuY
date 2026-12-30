---
title: "Cấu hình Amazon S3 và Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/vi/5-workshop/5.4-host-frontend-s3/"]
---

### 1. Từ ảnh đầu vào đến trạng thái UPLOADED

1. Trong `s3.tf`, xác định bucket dữ liệu và cấu hình quản lý phiên bản. Với phiên AWS được duyệt, kiểm tra phiên bản đối tượng trong S3 sau khi tải lên.
2. Chọn một ảnh thử. Trình duyệt dùng URL được cấp để PUT ảnh vào đúng khóa S3. Ghi nhận kích thước, phiên bản và SHA-256 trong hồ sơ nội bộ.
3. API kiểm tra phiên bản ảnh, kích thước, định dạng, SHA-256 và mã hóa trên S3. Giao dịch DynamoDB chốt phiên bản, ghi `ARMED` và tăng bộ đếm ngày. API gọi Dispatcher bất đồng bộ. Dispatcher chờ tín hiệu của Observer và chuyển sang `SPENT` trước khi gửi thông điệp qua SQS và gọi Fargate.

Trong S3, mở `inputs/jobs/<job_id>/image.jpg`. Tìm thư mục trong `predictions/` có tên bắt đầu bằng cùng mã tác vụ. Với E1.73, tìm mã bắt đầu bằng `e173`. Hai hình dưới minh họa phiên E1.72 trước đó.

![E1.72 lưu một ảnh đầu vào image.jpg dung lượng 312,2 KB.](../../../images/5-Workshop/console/s3-input.jpg)

*E1.72 lưu một ảnh đầu vào image.jpg dung lượng 312,2 KB.*

![S3 đếm 14 đối tượng gồm 13 tệp kết quả và bản ghi completed.json dùng để xác minh bộ tệp.](../../../images/5-Workshop/console/s3-results.jpg)

*S3 đếm 14 đối tượng gồm 13 tệp kết quả và bản ghi completed.json dùng để xác minh bộ tệp.*

### 2. Theo dõi thông điệp trong SQS

1. Trong `demand_runtime.py`, lần theo hàm `dispatch`. Kiểm tra mã tác vụ của thông điệp SQS trùng với lượt đã được chấp nhận.

   ```json
   {"schema_version": 1, "job_id": "example-job"}
   ```

2. Trong `sqs.tf`, đối chiếu thời gian chờ nhận 20 giây, thời gian ẩn thông điệp 900 giây và `maxReceiveCount = 5`. Xác định hàng đợi lỗi (DLQ) nhận thông điệp vượt giới hạn.
3. Quan sát số thông điệp chờ và đang xử lý. Không bấm nhận hoặc xóa thông điệp trên hàng đợi thật để minh họa. Nếu có lỗi, đối chiếu số lần thử trong DynamoDB trước khi xem xét gửi lại.

![Hai dòng cuối là hàng đợi E1 và DLQ. Cả hai đều hiển thị 0 thông điệp chờ và 0 thông điệp đang xử lý.](../../../images/5-Workshop/console/sqs-list.jpg)

*Hai dòng cuối là hàng đợi E1 và DLQ. Cả hai đều hiển thị 0 thông điệp chờ và 0 thông điệp đang xử lý.*

![Hàng đợi E1 bật DLQ, lưu thông điệp 4 ngày, ẩn thông điệp trong 15 phút sau khi nhận và chờ tối đa 20 giây mỗi lần nhận.](../../../images/5-Workshop/console/sqs-e1.jpg)

*Hàng đợi E1 bật DLQ, lưu thông điệp 4 ngày, ẩn thông điệp trong 15 phút sau khi nhận và chờ tối đa 20 giây mỗi lần nhận.*

**Tự kiểm tra:** chỉ ra nơi lưu ảnh (S3), trạng thái (DynamoDB) và mã tác vụ chờ xử lý (SQS).

**Tài liệu nền E1.72**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)

---
title: "Cấu hình giám sát bằng Amazon CloudWatch"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### 1. Tra cứu tác vụ

1. Ghi mã tác vụ và khung giờ UTC. Khi chia sẻ, thay mã thật bằng cùng một bí danh trong mọi bảng.
2. Mở CloudWatch Logs tại Sydney, chọn nhóm log API, Dispatcher và worker. Tra đường dẫn `/ecs/<prefix>/worker` trong Terraform. Log của worker và Deadline được giữ 7 ngày, còn log của Dispatcher và Review API được giữ 14 ngày.
3. Trong Logs Insights, thay `JOB_ID_HERE` bằng mã nội bộ, chọn khoảng thời gian của phiên và chạy truy vấn.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

![CloudWatch lưu log E1 của worker và Deadline trong 1 tuần, Dispatcher và Review API trong 2 tuần.](../../../images/5-Workshop/console/log-groups.jpg)

*CloudWatch lưu log E1 của worker và Deadline trong 1 tuần, Dispatcher và Review API trong 2 tuần.*

![Nhóm worker có 7 luồng. Mở dòng có sự kiện cuối lúc 09:16:51 UTC để xem nội dung log.](../../../images/5-Workshop/console/worker-streams.jpg)

*Nhóm worker có 7 luồng. Mở dòng có sự kiện cuối lúc 09:16:51 UTC để xem nội dung log.*

![Ngày 30/12/2026 lúc 09:16:51 UTC (16:16:51 giờ Việt Nam), worker ghi “Job succeeded” và kết thúc lô với một thông điệp đã nhận.](../../../images/5-Workshop/console/worker-events.jpg)

*Ngày 30/12/2026 lúc 09:16:51 UTC (16:16:51 giờ Việt Nam), worker ghi “Job succeeded” và kết thúc lô với một thông điệp đã nhận.*

### 2. Đọc chỉ số

1. Nếu thiếu log, kiểm tra múi giờ, hạn lưu và luồng log của task ECS. Một số sự kiện chỉ ghi mã yêu cầu.
2. So sánh Errors, Throttles và Duration của từng hàm Lambda với tuổi thông điệp cũ nhất và số tin trong DLQ. Nếu hàng đợi tăng, kiểm tra Dispatcher và lý do dừng ECS.
3. Trừ `createdAt` và `startedAt` lần lượt khỏi `stoppedAt`. Cả hai khoảng đều bao gồm công việc ngoài bước suy luận.

![Dispatcher ghi nhận 5 lượt gọi, thời lượng trung bình 71,461 giây và 0 lỗi trong khoảng hiển thị.](../../../images/5-Workshop/console/dispatcher.jpg)

*Dispatcher ghi nhận 5 lượt gọi, thời lượng trung bình 71,461 giây và 0 lỗi trong khoảng hiển thị.*

![Hàm Deadline ghi nhận 179 lượt gọi, trung bình 430 ms và 0 lỗi. Đây là lượt giám sát, không phải số ảnh được xử lý.](../../../images/5-Workshop/console/deadline.jpg)

*Hàm Deadline ghi nhận 179 lượt gọi, trung bình 430 ms và 0 lỗi. Đây là lượt giám sát, không phải số ảnh được xử lý.*

**E1.73 On-demand.** Đối chiếu log của API, Dispatcher, Observer và worker theo cùng khung giờ. Khi bật On-demand, Observer chạy mỗi phút. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

**E1.72** · Tác vụ ECS mất **72,946 giây** từ khi tạo đến khi dừng, trong đó **31,679 giây** từ khi bắt đầu chạy đến khi dừng.

**Tài liệu nền E1.72**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)

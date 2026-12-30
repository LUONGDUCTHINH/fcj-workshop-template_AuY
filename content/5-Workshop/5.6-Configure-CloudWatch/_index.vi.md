---
title: "Cấu hình giám sát bằng Amazon CloudWatch"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

**Đi tới mục** [5.6.1](#part-5-6-1) · [5.6.2](#part-5-6-2) · [5.6.3](#part-5-6-3) · [5.6.4](#part-5-6-4) · [5.6.5](#part-5-6-5) · [5.6.6](#part-5-6-6) · [5.6.7](#part-5-6-7)

## 5.6.1 Chọn bằng chứng phù hợp {#part-5-6-1}

Chỉ số cho biết một hiện tượng xuất hiện bao nhiêu lần trong một khoảng thời gian. Nhật ký ghi một sự kiện cụ thể. Cảnh báo đánh giá điều kiện qua một hoặc nhiều khoảng thời gian. Hãy bắt đầu từ thời điểm và triệu chứng rồi thu hẹp về một yêu cầu. Ghi kèm múi giờ cho mỗi ảnh chụp.

![Truy tìm kết quả bị thiếu](../../../images/5-Workshop/guides/08-vi.svg)

*Hình 8. Đây là thứ tự kiểm tra. Dừng ở mắt xích thiếu bằng chứng đầu tiên và kiểm tra khung giờ trước khi gửi lại.*

## 5.6.2 Chọn nhóm và luồng nhật ký {#part-5-6-2}

1. Ghi mã tác vụ và khung giờ UTC. Khi chia sẻ, thay mã thật bằng cùng một bí danh trong mọi bảng.
2. Mở CloudWatch Logs tại Sydney, chọn nhóm log API, Dispatcher và worker. Tra đường dẫn `/ecs/<prefix>/worker` trong Terraform. Log của worker và Deadline được giữ 7 ngày, còn log của Dispatcher và Review API được giữ 14 ngày.

![CloudWatch lưu log E1 của worker và Deadline trong 1 tuần, Dispatcher và Review API trong 2 tuần.](../../../images/5-Workshop/console/log-groups.jpg)

*CloudWatch lưu log E1 của worker và Deadline trong 1 tuần, Dispatcher và Review API trong 2 tuần.*

![Nhóm worker có 7 luồng. Mở dòng có sự kiện cuối lúc 09:16:51 UTC để xem nội dung log.](../../../images/5-Workshop/console/worker-streams.jpg)

*Nhóm worker có 7 luồng. Mở dòng có sự kiện cuối lúc 09:16:51 UTC để xem nội dung log.*

![Ngày 30/12/2026 lúc 09:16:51 UTC (16:16:51 giờ Việt Nam), worker ghi “Job succeeded” và kết thúc lô với một thông điệp đã nhận.](../../../images/5-Workshop/console/worker-events.jpg)

*Ngày 30/12/2026 lúc 09:16:51 UTC (16:16:51 giờ Việt Nam), worker ghi “Job succeeded” và kết thúc lô với một thông điệp đã nhận.*

## 5.6.3 Truy vấn lượt thành công và lỗi {#part-5-6-3}

Trong Logs Insights, thay `JOB_ID_HERE` bằng mã nội bộ, chọn khoảng thời gian của phiên và chạy truy vấn.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

Bộ lọc theo mã có thể bỏ qua lỗi khởi động container hoặc dòng tổng kết lô. Mở luồng tương ứng và bỏ bộ lọc để xem các dòng lân cận. Để xem tổng quan, chọn nhóm worker và chạy truy vấn sau trong khung giờ hẹp. Số đếm là số dòng log và có thể chứa lần thử lại.

```text
fields @timestamp, @logStream, @message
| filter @message like /Job succeeded|ERROR|Exception|Job failed/
| stats count(*) as events by @logStream, bin(5m)
```

## 5.6.4 Đọc chỉ số Lambda {#part-5-6-4}

1. Nếu thiếu log, kiểm tra múi giờ, hạn lưu và luồng log của task ECS. Một số sự kiện chỉ ghi mã yêu cầu.
2. So sánh Errors, Throttles và Duration của từng hàm Lambda với tuổi thông điệp cũ nhất và số tin trong DLQ. Nếu hàng đợi tăng, kiểm tra Dispatcher và lý do dừng ECS.
3. Trừ `createdAt` và `startedAt` lần lượt khỏi `stoppedAt`. Cả hai khoảng đều bao gồm công việc ngoài bước suy luận.

![Dispatcher ghi nhận 5 lượt gọi, thời lượng trung bình 71,461 giây và 0 lỗi trong khoảng hiển thị.](../../../images/5-Workshop/console/dispatcher.jpg)

*Dispatcher ghi nhận 5 lượt gọi, thời lượng trung bình 71,461 giây và 0 lỗi trong khoảng hiển thị.*

![Hàm Deadline ghi nhận 179 lượt gọi, trung bình 430 ms và 0 lỗi. Đây là lượt giám sát, không phải số ảnh được xử lý.](../../../images/5-Workshop/console/deadline.jpg)

*Hàm Deadline ghi nhận 179 lượt gọi, trung bình 430 ms và 0 lỗi. Đây là lượt giám sát, không phải số ảnh được xử lý.*

**E1.73 On-demand.** Đối chiếu log của API, Dispatcher, Observer và worker theo cùng khung giờ. Khi bật On-demand, Observer chạy mỗi phút. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

**E1.72** · Tác vụ ECS mất **72,946 giây** từ khi tạo đến khi dừng, trong đó **31,679 giây** từ khi bắt đầu chạy đến khi dừng.

## 5.6.5 Phân tích số liệu đã ghi nhận {#part-5-6-5}

| Lambda | Lượt gọi | Thời lượng trung bình | Lỗi | Bị giới hạn | Thành công |
|---|---:|---:|---:|---:|---:|
| Dispatcher | 5 | 71.461 s | 0 | 0 | 100% |
| Deadline | 179 | 430 ms | 0 | 0 | 100% |

Hai ảnh dùng các khoảng thời gian khác nhau. Deadline chạy theo lịch nên vẫn có lượt gọi khi không có ảnh. Dispatcher có thể dành phần lớn thời gian để chờ ECS. Cả hai giá trị trung bình đều không đo riêng thời gian mô hình suy luận. Lambda chạy thành công vẫn có thể trả về thông báo từ chối vì hệ thống bận.

## 5.6.6 Thiết kế cảnh báo {#part-5-6-6}

Bài tập đề xuất trong **CloudWatch → Alarms → Create alarm**. Chọn đúng tài nguyên, phép thống kê và chu kỳ đánh giá. Xem lịch sử trước khi chọn ngưỡng. Các quy tắc dưới đây là đề xuất, ảnh hiện có chưa xác nhận đã cài đặt chúng.

- Lambda `Errors` và `Throttles` — xem tổng theo từng hàm. Có thể bắt đầu bằng cảnh báo khi phát sinh một lỗi trong buổi demo.
- Hàng đợi chính — so tuổi tin cũ nhất với thời gian điều phối thông thường. Với DLQ, kiểm tra ngay khi thấy tin.
- Deadline — tạo tín hiệu riêng khi chưa xác nhận dừng và thử đường thông báo bằng sự kiện kiểm soát. Ghi rõ ai phụ trách đối chiếu tác vụ.

## 5.6.7 Đọc lại một đoạn log thực tế {#part-5-6-7}

Lúc 09:16:45.861 UTC, RC8 vượt qua bước kiểm tra khởi động. Lúc 09:16:51.859 UTC, worker báo thành công và kết thúc lô. Hai mốc cách nhau 5,998 giây. Khoảng này chưa tính thời gian cấp tài nguyên trước đó và dừng task sau đó. Nếu thiếu dòng cuối, hãy xem luồng log, lý do thoát và trạng thái tác vụ trước khi quyết định chạy lại.

**Bài tập tình huống.** Người dùng đã thấy kết quả nhưng lượt tiếp theo bị từ chối vì bận. Ghi thời điểm worker báo thành công. Tìm thời điểm dừng ECS của chính tác vụ đó và lần chuyển pha cuối. Nếu kết quả xuất hiện trước khi dừng, việc hệ thống còn bận một lúc phù hợp với cơ chế điều phối. Nếu task đã dừng mà lượt vẫn SPENT, giữ cả hai bản ghi để đối chiếu.

Khi bàn giao, ghi khoảng thời gian UTC, bí danh tác vụ, bước cuối thành công, tín hiệu đầu tiên còn thiếu và phép kiểm tra chỉ đọc tiếp theo. Loại bỏ token, URL ký sẵn và thông tin nhận dạng cá nhân khỏi ảnh chụp chia sẻ.

**Tài liệu nền E1.72**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)

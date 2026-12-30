---
title: "Cấu hình Amazon S3 và Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/vi/5-workshop/5.4-host-frontend-s3/"]
---

**Đi tới mục** [5.4.1](#part-5-4-1) · [5.4.2](#part-5-4-2) · [5.4.3](#part-5-4-3) · [5.4.4](#part-5-4-4) · [5.4.5](#part-5-4-5) · [5.4.6](#part-5-4-6)

## 5.4.1 Tách dữ liệu ảnh khỏi trạng thái xử lý {#part-5-4-1}

Bắt đầu với một tệp JPEG và ghi lại ba giá trị. **Mã tác vụ** nối các sự kiện giữa dịch vụ. **Khóa đối tượng** xác định tên tệp trên S3. **Mã phiên bản** chỉ đúng dữ liệu worker đã dùng. Nếu xuất hiện phiên bản khác cùng khóa, chỉ đọc bản mới nhất có thể khiến việc so sánh với mặt nạ lưu trước đó mất ý nghĩa.

Mở bucket E1 trong S3. Trong **Properties**, kiểm tra quản lý phiên bản và mã hóa mặc định. Trong **Permissions**, xác nhận Block Public Access đang bật. Trong **Objects**, bật hiển thị phiên bản. Ảnh JPEG có tên `image.jpg`, ảnh PNG có tên `image.png`. Tiền tố chỉ giúp nhóm các khóa khi duyệt. Thấy thư mục kết quả chưa đủ để xác nhận bộ tệp hoàn chỉnh.

## 5.4.2 Theo dõi lượt tải bằng URL ký sẵn {#part-5-4-2}

URL ký sẵn cho phép trình duyệt thực hiện một thao tác cụ thể trong thời gian ngắn. Trong `frontend/e1-offline/local/aws_bridge.js`, giao diện kiểm tra phương thức PUT và thời hạn 600 giây. Trình duyệt đặt độ dài tệp, còn ứng dụng kiểm tra các header bắt buộc trước khi gửi. Nếu một trình sửa ảnh mã hóa lại JPEG giữa lúc chọn và gửi, dữ liệu sẽ đổi dù mắt thường thấy hai ảnh giống nhau.

| Trường | Tình huống có thể phát hiện hoặc ngăn chặn |
|---|---|
| `Content-Type`, `Content-Length` | Sai loại dữ liệu hoặc tệp bị cắt ngắn. |
| `If-None-Match: *` | PUT ghi đè đối tượng hiện có tại khóa đích. |
| `x-amz-checksum-sha256` | Dữ liệu tải lên thay đổi. S3 nhận mã băm biểu diễn bằng Base64. |
| `x-amz-server-side-encryption` | Cấu hình không khớp yêu cầu `AES256`. |

1. Trong `s3.tf`, xác định bucket dữ liệu và cấu hình quản lý phiên bản. Với phiên AWS được duyệt, kiểm tra phiên bản đối tượng trong S3 sau khi tải lên.
2. Chọn một ảnh thử. Trình duyệt dùng URL được cấp để PUT ảnh vào đúng khóa S3. Ghi nhận kích thước, phiên bản và SHA-256 trong hồ sơ nội bộ.
3. API kiểm tra phiên bản ảnh, kích thước, định dạng, SHA-256 và mã hóa trên S3. Giao dịch DynamoDB chốt phiên bản, ghi `ARMED` và tăng bộ đếm ngày. API gọi Dispatcher bất đồng bộ. Dispatcher chờ tín hiệu của Observer và chuyển sang `SPENT` trước khi gửi thông điệp qua SQS và gọi Fargate.

Trong S3, mở `inputs/jobs/<job_id>/image.jpg`. Tìm thư mục trong `predictions/` có tên bắt đầu bằng cùng mã tác vụ. Với E1.73, tìm mã bắt đầu bằng `e173`. Hai hình dưới minh họa phiên E1.72 trước đó.

![E1.72 lưu một ảnh đầu vào image.jpg dung lượng 312,2 KB.](../../../images/5-Workshop/console/s3-input.jpg)

*E1.72 lưu một ảnh đầu vào image.jpg dung lượng 312,2 KB.*

![S3 đếm 14 đối tượng gồm 13 tệp kết quả và bản ghi completed.json dùng để xác minh bộ tệp.](../../../images/5-Workshop/console/s3-results.jpg)

*S3 đếm 14 đối tượng gồm 13 tệp kết quả và bản ghi completed.json dùng để xác minh bộ tệp.*

**Kiểm tra chỉ đọc.** Dùng bucket, khóa và phiên bản thuộc cùng tác vụ được cấp quyền. Đối chiếu kết quả sau với `demand_api.complete`. Đưa mã băm về cùng cách biểu diễn trước khi so sánh. Không dùng ETag thay cho SHA-256 đã lưu.

```sh
aws s3api head-object --bucket "$BUCKET" --key "$INPUT_KEY" --version-id "$VERSION_ID" --checksum-mode ENABLED --query '[VersionId,ContentLength,ContentType,ChecksumSHA256,ServerSideEncryption]'
```

## 5.4.3 Vì sao dùng hàng đợi Standard? {#part-5-4-3}

SQS cho phép bên gửi hoàn tất việc đưa tin vào hàng đợi trước khi bên nhận sẵn sàng. Dispatcher gửi một thông điệp JSON nhỏ. Sau đó tác vụ Fargate nhận mã, tìm bản ghi tác vụ chính thức và đọc đúng phiên bản ảnh. Nhờ vậy hàng đợi không phải chứa ảnh. Ứng dụng nhận diện công việc bằng mã và có thể xử lý tin được giao lại mà không phụ thuộc thứ tự.

![Vòng đời thông điệp SQS](../../../images/5-Workshop/guides/05-vi.svg)

*Hình 5. Sau lỗi, tin có thể hiện lại. Việc chuyển sang DLQ phụ thuộc số lần nhận. Worker ghi thành công trước khi xóa tin.*

1. Trong `demand_runtime.py`, lần theo hàm `dispatch`. Kiểm tra mã tác vụ của thông điệp SQS trùng với lượt đã được chấp nhận.

   ```json
   {"schema_version": 1, "job_id": "e1730123456789abcdef0123456789ab"}
   ```

2. Trong `sqs.tf`, đối chiếu thời gian chờ nhận 20 giây, thời gian ẩn thông điệp 900 giây và `maxReceiveCount = 5`. Xác định hàng đợi lỗi (DLQ) nhận thông điệp vượt giới hạn.
3. Quan sát số thông điệp chờ và đang xử lý. Không bấm nhận hoặc xóa thông điệp trên hàng đợi thật để minh họa. Nếu có lỗi, đối chiếu số lần thử trong DynamoDB trước khi xem xét gửi lại.

![Hai dòng cuối là hàng đợi E1 và DLQ. Cả hai đều hiển thị 0 thông điệp chờ và 0 thông điệp đang xử lý.](../../../images/5-Workshop/console/sqs-list.jpg)

*Hai dòng cuối là hàng đợi E1 và DLQ. Cả hai đều hiển thị 0 thông điệp chờ và 0 thông điệp đang xử lý.*

![Hàng đợi E1 bật DLQ, lưu thông điệp 4 ngày, ẩn thông điệp trong 15 phút sau khi nhận và chờ tối đa 20 giây mỗi lần nhận.](../../../images/5-Workshop/console/sqs-e1.jpg)

*Hàng đợi E1 bật DLQ, lưu thông điệp 4 ngày, ẩn thông điệp trong 15 phút sau khi nhận và chờ tối đa 20 giây mỗi lần nhận.*

**Tự kiểm tra:** chỉ ra nơi lưu ảnh (S3), trạng thái (DynamoDB) và mã tác vụ chờ xử lý (SQS).

## 5.4.4 Đọc cấu hình theo dòng thời gian {#part-5-4-4}

| Thông số | Ảnh hưởng đến bài thực hành |
|---|---|
| Standard | Tin có thể xuất hiện lại. Kiểm tra trạng thái đã lưu trước khi suy luận. |
| Long polling · 20 giây | Lệnh nhận có thể trả về ngay khi có tin. Tác vụ sẵn sàng không phải đợi đủ 20 giây. |
| Thời gian ẩn · 900 giây | Sau khi nhận, tin tạm ẩn. Khi nhận quyền xử lý, worker cũng giữ quyền trong 900 giây. |
| Lưu tin · 4 ngày | Giới hạn thời gian giữ tin trong hàng đợi chính. Tệp S3 có vòng đời riêng. |
| SSE-SQS | SQS quản lý mã hóa khi lưu. Vai trò của tác vụ vẫn cần quyền truy cập hàng đợi. |
| DLQ · 14 ngày | Hàng đợi riêng lưu những tin bị chuyển theo chính sách redrive để điều tra. |

## 5.4.5 Phân biệt số lần nhận tin với số lần thử suy luận {#part-5-4-5}

Mở đồng thời `services/research_v1/inference/queue_worker.py` và `infra/aws-e1/sqs.tf`. Worker giới hạn **3 lần thử** ở tầng ứng dụng. Hàng đợi đặt ngưỡng **5 lần nhận**. Một lần nhận tin có thể gặp bản ghi đã hoàn tất hoặc không giành được quyền xử lý. Cả hai tình huống này đều không tạo lần suy luận mới. Vì vậy tác vụ mang trạng thái FAILED có thể chưa có trong DLQ.

**Tình huống A.** Suy luận phát sinh ngoại lệ sau khi worker đã nhận quyền. Worker ghi `RETRY_PENDING` hoặc `FAILED` theo bộ đếm và yêu cầu đặt thời gian ẩn thành 60 giây trên nhánh lỗi này. Tin hiện lại không tự khởi chạy Fargate. Hãy kiểm tra bộ điều phối trước khi lập kế hoạch khôi phục.

**Tình huống B.** Worker đã ghi `SUCCEEDED` nhưng xóa tin thất bại. Khi nhận lại, worker đọc trạng thái thành công để xác nhận tin mà không chạy mô hình lần hai. Đối chiếu phiên bản kết quả và nhật ký trước khi tính đây là hai tác vụ.

## 5.4.6 Xác minh một chu trình đầy đủ {#part-5-4-6}

1. Trước bài thử riêng, ghi số tin đang chờ, trì hoãn, đang xử lý và số tin trong DLQ. Dùng thẻ Monitoring. Thao tác nhận tin thủ công sẽ làm thay đổi những gì worker quan sát được.
2. Với cùng một mã, ghi phiên bản đầu vào, giờ log của worker và tiền tố kết quả. Một tác vụ ngắn có thể kết thúc giữa hai lần lấy mẫu. Hàng đợi trống chưa chứng minh tác vụ thành công.
3. Tìm `completed.json` bên cạnh 13 tệp kết quả. Đối chiếu tên và mã băm trước khi mở ảnh xem trước. Nếu thiếu tệp, giữ bản kê, đánh dấu bộ kết quả chưa đủ và đọc log worker trước khi gửi lại.

### Thực hành · Đọc thuộc tính hàng đợi mà không nhận tin

Đặt `QUEUE_URL` theo URL hàng đợi E1 trong Console. Giữ phản hồi ở máy cá nhân nếu có mã tài khoản. Ghi ba số đếm gần đúng kèm thời điểm. Lặp lại sau khi worker thoát rồi đối chiếu cả hai lần với nhật ký worker.

```sh
aws sqs get-queue-attributes --region ap-southeast-2 \
  --queue-url "$QUEUE_URL" \
  --attribute-names VisibilityTimeout MessageRetentionPeriod \
    ReceiveMessageWaitTimeSeconds ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
  --query Attributes
```

Nếu số tin chờ bằng 0 và số tin ẩn là 1, một tiến trình có thể vẫn đang giữ tin. Nếu cả hai bằng 0 nhưng số tin trì hoãn dương, tin có thể hiện sau đó. Nếu cả ba bằng 0 mà tác vụ vẫn UPLOADED, hãy kiểm tra Dispatcher và đúng tên hàng đợi. Kiểm tra riêng DLQ bằng URL của nó.

**Tài liệu nền E1.72**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)

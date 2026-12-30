---
title: "Triển khai backend với AWS Lambda và API Gateway"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/vi/5-workshop/5.3-deploy-backend-ec2/"]
---

**Đi tới mục** [5.3.1](#part-5-3-1) · [5.3.2](#part-5-3-2) · [5.3.3](#part-5-3-3) · [5.3.4](#part-5-3-4) · [5.3.5](#part-5-3-5) · [5.3.6](#part-5-3-6)

## 5.3.1 API nên xử lý đến đâu? {#part-5-3-1}

Giả sử người dùng gửi ảnh 6 MiB rồi tải lại trang khi mô hình đang khởi động. Nếu API giữ kết nối đến cuối quá trình, người dùng phải chờ cả thời gian khởi động container. Ở đây API trả về mã tác vụ. Mỗi lần hỏi tiến độ, hệ thống đọc trạng thái đã lưu. Ảnh được chuyển thẳng tới S3, vì vậy Lambda xử lý yêu cầu không cần chuyển tiếp từng byte ảnh.

API Gateway ghép phương thức HTTP với đường dẫn, xác minh token rồi gọi Lambda. Lambda chạy hàm xử lý tương ứng. Máy chủ web trên EC2 cũng có thể cung cấp các API này, nhưng nhóm sẽ phải duy trì môi trường chạy, năng lực phục vụ và cập nhật máy chủ giữa các lượt truy cập. E1 giao phần vận hành API cho dịch vụ quản lý và vẫn tự kiểm soát container suy luận.

## 5.3.2 Cognito và quyền sở hữu tác vụ {#part-5-3-2}

![Xác thực và API](../../../images/5-Workshop/guides/03-vi.svg)

*Hình 3. Sau khi xác minh token, API vẫn kiểm tra chủ sở hữu. Nhánh đỏ là yêu cầu bị từ chối. URL đã ký chỉ dùng để tải ảnh lên.*

1. Trong Cognito, tìm **User Pool** của môi trường. Đây là nơi quản lý người dùng và xác định bên phát hành token. Mở **App Client** của trình duyệt và so sánh URL chuyển hướng với tên miền, cổng và đường dẫn thật. Chỉ cần sai cổng là trình duyệt có thể không quay lại ứng dụng sau đăng nhập.
2. Với PKCE, trình duyệt tạo một chuỗi xác minh, gửi giá trị thử thách dẫn xuất từ chuỗi đó rồi trình chuỗi gốc khi đổi mã ủy quyền lấy token. Ứng dụng giữ token trong bộ nhớ. Hãy đăng nhập từ giao diện và giữ tab mở trong lúc thực hành.
3. Đối chiếu issuer và audience của bộ xác thực JWT với User Pool và App Client. Sau đó ứng dụng đối chiếu chủ sở hữu đã xác thực với mã băm cấu hình. Tài khoản hợp lệ vẫn có thể gặp `403`. Biết mã tác vụ chưa đủ để đọc kết quả.

## 5.3.3 Triển khai và xác minh ba hàm xử lý {#part-5-3-3}

1. Trong Lambda, tìm tiền tố `marstriage-ai-e1-dev-`. Xác định API (`review-api`), điều phối (`dispatcher`) và giám sát thời hạn (`deadline`).
2. Trong `lambda.tf`, đối chiếu tệp ZIP, mã băm, vai trò và cấu hình của từng hàm với bản phát hành được duyệt. Kiểm tra bảng lưu tác vụ và bảng lưu đánh giá trong cấu hình DynamoDB.
3. Chạy lại kiểm tra ở 5.2 nếu thay đổi cấu hình. Người vận hành rà soát kế hoạch Terraform của E1 trước khi triển khai. Dừng nếu kế hoạch thay thế bảng dữ liệu hoặc tác động môi trường E0.

| Hàm | Cấu hình cần đối chiếu | Bằng chứng sau khi chạy |
|---|---|---|
| Review API | 512 MiB, 30 giây. Đọc danh tính, kiểm tra metadata của S3 và yêu cầu điều phối. | Mã tác vụ và phiên bản đầu vào đã chốt. |
| Dispatcher | 256 MiB, 900 giây khi E1.73 hoạt động. Gửi mã và khởi chạy tác vụ. | Tác vụ ECS khớp mã và trạng thái điều phối cuối. |
| Deadline | 128 MiB, tối đa 180 giây mỗi lượt gọi. Kiểm tra độc lập theo lịch. | Tín hiệu giám sát gắn với lượt đặt chỗ hiện tại. |

Đọc `lambda.tf` cùng `activation/main.tf`. Cấu hình gốc có thể hiển thị timeout hoặc giới hạn đồng thời khác lúc kích hoạt. Đối chiếu tên hàm và mã băm gói do `ondemand/package.py` tạo, rồi xem thay đổi về quyền thực thi, biến môi trường và số lượt chạy đồng thời. Người vận hành triển khai cấu hình đã duyệt. Kiểm tra lại giá trị đang áp dụng trong **Configuration** trước khi tiếp nhận yêu cầu.

API có thể gọi Dispatcher mà không cần trực tiếp chạy ECS. Dispatcher cần đúng task definition, cluster và các vai trò được phép chuyển cho ECS. Khi gặp lỗi quyền, hãy tìm hàm phát sinh lỗi trước khi cân nhắc sửa chính sách.

### Thực hành · Đối chiếu bản phát hành mà không gọi hàm

Lệnh sau chỉ đọc các trường được chọn. Đối chiếu từng dòng với bảng trên. Nếu Dispatcher hiển thị 60 giây, kiểm tra xem bạn có đang xem cấu hình gốc chưa kích hoạt hay không. Xác minh trạng thái môi trường trước khi thử gửi ảnh.

```sh
for suffix in review-api dispatcher deadline; do
  aws lambda get-function-configuration \
    --region ap-southeast-2 \
    --function-name "marstriage-ai-e1-dev-$suffix" \
    --query '[FunctionName,Handler,MemorySize,Timeout,LastUpdateStatus]' \
    --output table
done
```

Đọc `services/research_v1/ondemand/package.py` trước khi đối chiếu mã băm. Script kiểm tra các ZIP gốc rồi bổ sung module On-demand tương ứng. Sửa tệp Python trong thư mục làm việc chưa thay đổi Lambda đang chạy. Gói triển khai phải chứa module mới và chọn đúng hàm xử lý. Nếu mã nguồn đúng mà API vẫn trả HOLD, hãy kiểm tra handler đã triển khai và cấu hình kích hoạt trước.

## 5.3.4 Cấu hình HTTP API và lần theo một lượt gửi {#part-5-3-4}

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

| Bước | Nội dung cần xem tại thẻ Network của trình duyệt |
|---|---|
| Tạo | Phản hồi có `UPLOAD_PENDING`, mã tác vụ và hướng dẫn PUT tạm thời. Bước này chưa cần worker. |
| PUT tới S3 | Kiểm tra khóa đối tượng, MIME và số byte. Máy chủ nhận ảnh khác với máy chủ API. |
| Xác nhận | Sau khi tiếp nhận, API trả `UPLOADED` và `input_version_id`. |
| Hỏi tiến độ | Mỗi phản hồi phải khớp mã tác vụ, checksum và phiên bản. Việc đọc tiến độ không tạo công việc mới. |
| Kết quả | Sau khi thành công, đối chiếu bộ tệp với mục 5.7. |

Trong API Gateway, theo **Routes → Integration** cho từng phương thức. Kiểm tra Lambda đích và stage đã triển khai. Đối chiếu nguồn được phép với đúng origin của trình duyệt. Nếu API hoạt động nhưng trình duyệt chặn PUT lên S3, hãy kiểm tra riêng CORS của bucket. Đọc phản hồi OPTIONS trước khi kết luận Lambda lỗi.

## 5.3.5 DynamoDB và cập nhật có điều kiện {#part-5-3-5}

![Trạng thái tác vụ và lượt chạy](../../../images/5-Workshop/guides/04-vi.svg)

*Hình 4. Hai hàng trên mô tả tác vụ. Hàng cuối mô tả lượt chạy riêng, chỉ kết thúc khi đã xác nhận dừng. Thử lại cần một lượt nhận hợp lệ khác.*

Trong **Explore items**, chọn bảng jobs và tra bằng khóa phân vùng `job_id`. Đọc `status`, `input_key`, `input_version_id` và `attempt_count` nếu có. Truy vấn trực tiếp bằng khóa phù hợp với việc đọc tiến độ nhiều lần. Lịch sử rà soát lưu riêng để việc sửa nhãn vẫn giữ được dự đoán ban đầu.

Bảng điều phối dùng khóa `name`. Giao dịch tiếp nhận cập nhật tác vụ đang đợi, giữ lượt chạy duy nhất và tăng bộ đếm ngày cùng lúc. Giả sử hai trình duyệt nhận URL khi hệ thống đang rảnh. Cả hai có thể tải ảnh lên, nhưng điều kiện giao dịch chỉ cho phép một lượt chạy hoạt động. Trình duyệt còn lại cần đọc phản hồi trước khi thao tác tiếp.

### Điều gì xảy ra khi qua ngày mới?

Giả sử URL được cấp lúc 23:59 giờ Việt Nam. Trình duyệt hoàn tất PUT sau vài giây nhưng giao dịch chấp nhận ảnh diễn ra lúc 00:01. Lượt này được tính vào hạn mức mười lượt của ngày mới. Khi đối soát bộ đếm, dùng thời điểm tiếp nhận. Giờ đăng nhập và dòng cuối của nhật ký container không quyết định ngày tính lượt.

Một ranh giới khác nằm giữa giao dịch cơ sở dữ liệu và lệnh gọi bất đồng bộ. Nếu API mất xác nhận tại đây, người dùng có thể thấy lỗi khi bộ đếm đã tăng. Hãy đọc tác vụ theo mã cũ và kiểm tra lượt chạy trước khi quyết định có nên gửi yêu cầu khác.

## 5.3.6 Đọc phản hồi và chẩn đoán lỗi {#part-5-3-6}

Ví dụ dưới đây mô tả cấu trúc yêu cầu ban đầu và phản hồi khi xác nhận tải xong. Kích thước, mã tác vụ và giá trị rút gọn chỉ để minh họa. Hãy để ứng dụng tính checksum từ tệp thực.

```http
POST /web/jobs
Content-Type: application/json

{"request_id":"e1730123456789abcdef0123456789ab","content_type":"image/jpeg","size_bytes":320000,"sha256":"…"}

POST /web/jobs/e1730123456789abcdef0123456789ab/complete-upload
Content-Type: application/json

{}

HTTP/1.1 200 OK
{"job_id":"e1730123456789abcdef0123456789ab","status":"UPLOADED","input_version_id":"…"}
```

Để kiểm tra chỉ đọc trong Postman, dùng phiên OAuth đã cấu hình và gọi GET cho tác vụ hiện có của bạn. Đối chiếu trạng thái và phiên bản với trình duyệt. Trong môi trường kiểm thử, thử GET không kèm thông tin xác thực. Kết quả mong đợi là yêu cầu bị từ chối và không trả dữ liệu tác vụ.

| Phản hồi | Cách xử lý |
|---|---|
| 400 | Kiểm tra mã gồm `e173` và 28 ký tự thập lục phân viết thường. |
| 401 / 403 | Kiểm tra đăng nhập, chủ sở hữu và máy chủ trả lỗi. |
| 409 | Đọc thông báo để phân biệt ảnh không hợp lệ, yêu cầu trùng và lượt chạy đang bận. |
| 429 | Đối chiếu hạn mức chung và ngày tiếp nhận theo UTC+7. |
| 503 | Phân biệt HOLD và chưa xác nhận điều phối. Kiểm tra tác vụ cũ trước khi cân nhắc gửi mới. |

**Tài liệu nền E1.72**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)

---
title: "Triển khai mô hình AI với Amazon ECS và AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/vi/5-workshop/5.5-configure-cloudfront/"]
---

**Đi tới mục** [5.5.1](#part-5-5-1) · [5.5.2](#part-5-5-2) · [5.5.3](#part-5-5-3) · [5.5.4](#part-5-5-4) · [5.5.5](#part-5-5-5) · [5.5.6](#part-5-5-6) · [5.5.7](#part-5-5-7) · [5.5.8](#part-5-5-8) · [5.5.9](#part-5-5-9) · [5.5.10](#part-5-5-10)

## 5.5.1 Đóng gói môi trường suy luận {#part-5-5-1}

Kết quả dự đoán trên máy cá nhân phụ thuộc cả bộ giải mã ảnh, bước tiền xử lý, thư viện tensor và bảng màu lớp. Container đóng gói các thành phần đó cùng chương trình khởi chạy worker. Khi lưu digest của ảnh container, người vận hành có thể truy lại chính xác phiên bản được yêu cầu cho một lượt chạy.

## 5.5.2 Chọn dịch vụ thực thi {#part-5-5-2}

| Phương án | Khi nào phù hợp | Điểm cần cân nhắc với E1 |
|---|---|---|
| EC2 | Tải liên tục hoặc cần kiểm soát máy chủ và phần cứng. | Phải quản lý bản vá, công suất nhàn rỗi và vòng đời máy. |
| Lambda | Xử lý API ngắn và điều phối sự kiện. | Nếu chuyển mô hình sang đây, cần đánh giá kích thước gói, thời gian nạp và giới hạn thực thi. |
| ECS trên Fargate | Container CPU kết thúc sau một lô giới hạn. | Mỗi lượt khởi động mới cần thời gian cấp tài nguyên và tải ảnh. |
| SageMaker | Cần quy trình triển khai và phục vụ mô hình được quản lý. | Cân nhắc loại endpoint, công tích hợp và chi phí theo lưu lượng thực tế. |

E1 có một lượt xử lý đồng thời và nhu cầu gián đoạn. Nhóm có thể chấp nhận thời gian khởi động để dừng tài nguyên tính toán giữa các lượt. Nếu tải trở nên liên tục, hãy đo thời gian chờ và chi phí khởi tạo lặp lại trước khi quyết định duy trì worker.

## 5.5.3 Dựng lại RC8 {#part-5-5-3}

Đọc `offline/rc8/Dockerfile` từ trên xuống. Ảnh nền ghim Python 3.13 slim bằng digest. Quá trình dựng kiểm tra ARM64, cài wheel nội bộ kèm kiểm tra mã băm và chạy `pip check`. Sau đó Docker sao chép bundle, metadata triển khai, `aws_job.py` và `queue_worker.py`. Khi container khởi động, chương trình nhận tin chạy với UID 10001. Chế độ ngoại tuyến giúp tránh việc mô hình bị thay đổi do tải lại lúc chạy.

Dùng máy đã chuẩn bị theo `offline/rc8/README.md`. Cần ảnh nền đã lưu, RC7, trọng số riêng, các wheel ARM64 đã khóa phiên bản và dữ liệu kiểm thử. Script dựng chuẩn bị cả những tệp phát sinh trong ngữ cảnh build. Chạy Docker trực tiếp trên bản clone mới sẽ thiếu các đầu vào đó. Nếu đã có bản candidate, bắt đầu từ bước xác minh.

```sh
.venv/bin/python -IB offline/rc8/build.py
sh offline/rc8/validate.sh
.venv/bin/python -IB offline/check_ci.py
```

Ghi thư mục kết quả kiểm thử và kiểm tra bằng `offline/rc8/scan.sh`. Kết quả đạt trên máy cá nhân chỉ chứng minh hành vi ở môi trường đó. Cần đối chiếu thêm bản ghi ECR và định nghĩa tác vụ đã triển khai.

## 5.5.4 Đưa ảnh lên ECR và xác định đúng phiên bản {#part-5-5-4}

Trong **ECR → Private repositories**, tìm `marstriage-ai/dev/inference` tại Sydney. Với môi trường mới, tạo kho riêng một lần theo quy trình hạ tầng rồi xem cấu hình thẻ và quét ảnh. Ví dụ sau dành cho người phát hành đã có ảnh được duyệt và thẻ mới. Khi theo bài thực hành, dùng digest đã có.

```sh
REPO=marstriage-ai/dev/inference
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin "$REGISTRY"
docker tag "$APPROVED_IMAGE" "$REGISTRY/$REPO:$RELEASE_TAG"
docker push "$REGISTRY/$REPO:$RELEASE_TAG"
aws ecr describe-images --repository-name "$REPO" --image-ids imageTag="$RELEASE_TAG" --query 'imageDetails[0].imageDigest'
```

`REGISTRY` là tên máy chủ ECR Sydney của tài khoản. Kiểm tra digest thuộc danh mục đa nền tảng hay manifest Linux ARM64. Một danh mục có thể trỏ đến nhiều manifest. Mở đúng mục ARM64 và đối chiếu digest tương ứng với ảnh đã ghim trong tác vụ. So sánh toàn bộ mã thay vì chọn thẻ được đẩy lên gần nhất.

1. Xác định mô hình `segformer-b0-e1-20261201`. Phân biệt gói mô hình riêng với các gói Lambda ở phần 5.3.
2. Trong ECR, tìm ảnh container của worker đã duyệt. So sánh digest với cấu hình triển khai và kiểm tra kết quả quét của đúng digest đó. Nếu chỉ có tên thẻ, chưa đủ căn cứ để chọn phiên bản.

![Kho ECR marstriage-ai/dev/inference hiển thị ảnh SegFormer-B0 E1 phiên bản RC8, kích thước 385,56 MB.](../../../images/5-Workshop/console/ecr-images.jpg)

*Kho ECR marstriage-ai/dev/inference hiển thị ảnh SegFormer-B0 E1 phiên bản RC8, kích thước 385,56 MB.*

## 5.5.5 Đọc đúng thông tin cluster {#part-5-5-5}

Cluster tập hợp các tải công việc. Task definition là cấu hình có phiên bản. Task là một lần chạy theo cấu hình đó. Service duy trì số lượng task mong muốn và có thể tạo task thay thế khi task cũ thoát. Với worker được thiết kế để thoát sau một tin, tự thay thế sẽ tạo thêm lượt chạy. E1 dùng tác vụ độc lập do Dispatcher khởi chạy.

Mở **Clusters → marstriage-ai-e1-dev → Tasks** và kiểm tra cả tác vụ đang chạy lẫn đã dừng trong khung giờ cần xem. Thẻ Services trống phù hợp với thiết kế này. Với lượt cũ không còn trong danh sách ECS, dùng CloudWatch và thông tin tác vụ đã lưu.

## 5.5.6 Kiểm tra task definition phiên bản 1 {#part-5-5-6}

Trong `integration/worker.tf`, so sánh định nghĩa tác vụ với bảng dưới. Xác nhận vai trò thực thi có thể lấy ảnh và ghi log, còn vai trò tác vụ có quyền xử lý dữ liệu cần thiết.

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

CPU và RAM trong bảng áp dụng cho toàn tác vụ. Trường CPU ở container có thể hiển thị 0 khi worker dùng tài nguyên chung của task. RC8 đặt hai luồng cho OpenMP và MKL, phù hợp cấu hình hai vCPU. Trước khi giảm 4 GiB, cần đo bộ nhớ cực đại. Kích thước ảnh container nén không cho biết lượng RAM tensor cần lúc chạy.

| Biến | Điều cần kiểm tra trước khi chạy |
|---|---|
| `QUEUE_URL` | Trỏ đúng hàng đợi suy luận E1 tại Sydney. |
| `JOBS_TABLE` | Worker và API cùng đọc một bảng tác vụ. |
| `MAX_MESSAGES=1` | Mỗi lượt chạy xử lý tối đa một thông điệp. |
| `EXPECTED_ACCOUNT_ID` | Tài khoản khớp môi trường phát triển dự kiến. |
| `AWS_EC2_METADATA_DISABLED=true` | SDK bỏ qua tra cứu metadata máy EC2. Ứng dụng nhận quyền qua task role. |

## 5.5.7 Kiểm tra mạng và phân quyền {#part-5-5-7}

Với `awsvpc`, kiểm tra card mạng của tác vụ, VPC, bảng định tuyến subnet và security group. Đối chiếu DNS cùng đường ra tới từng dịch vụ qua route hoặc endpoint thực tế. Tải ảnh thành công từ máy cá nhân chưa chứng minh subnet kết nối được ECR. Worker chủ động nhận tin nên không cần mở cổng web công khai để nhận tác vụ.

Trước lúc tiến trình chạy, **execution role** hỗ trợ tải ảnh và khởi tạo log. Sau khi khởi động, **task role** cấp quyền gọi SQS, S3 và DynamoDB. Đối chiếu dòng khởi động RC8 với `uid=10001`, `NoNewPrivs=1`, `caps=0` và `root=ro`. Các giá trị này mô tả tiến trình trong container. Cần kiểm tra quyền AWS riêng.

## 5.5.8 Kiểm tra từng bước suy luận {#part-5-5-8}

![Suy luận SegFormer](../../../images/5-Workshop/guides/07-vi.svg)

*Hình 7. Ảnh phủ thể hiện lớp dự đoán. Điểm rà soát dùng nhóm pixel bất định nhất trên bản đồ entropy chưa hiệu chỉnh.*

1. Nhận mã và giành quyền xử lý bằng cập nhật có điều kiện. Đối chiếu phiên bản đã lưu với ảnh S3. Tin trùng của tác vụ hoàn tất đi theo nhánh xử lý ngắn hơn.
2. Đọc `bundle/predict.py`. Quy trình chuyển ảnh sang RGB, co giãn theo tỷ lệ và đệm thành khung 256 × 256. Phân biệt phần đệm này với thao tác cắt ảnh trên giao diện trước khi gửi.
3. Mô hình tạo điểm cho từng lớp. Lấy lớp có điểm cao nhất tại mỗi pixel để tạo mặt nạ mã lớp. Dùng bảng màu để hiển thị mã. Đọc riêng các mảng bất định vì sau khi chỉ giữ lớp đứng đầu, ta không còn thấy khoảng cách giữa hai lớp dẫn đầu.
4. Lưu kết quả và kiểm tra bản ghi hoàn tất. Sau khi ghi trạng thái thành công, xác nhận tin. Đối chiếu tổng kết lô với số tin dự kiến rồi kiểm tra trạng thái cuối của tác vụ.

### Ví dụ · Vì sao hai bản đồ có thể khác nhau?

Đọc `terrain_weights` và `uncertainty_weight` trong `bundle/pipeline.json`. Trọng số của đất, đá nền, cát và đá lớn lần lượt là 0,25, 0,35, 0,65 và 1,00. Nhân từng trọng số với xác suất lớp đã hiệu chỉnh rồi cộng các tích để có giá trị địa hình kỳ vọng. Lớp mức lưu ý kết hợp 75% giá trị này với 25% entropy chuẩn hóa đã hiệu chỉnh.

Ví dụ đất và cát có xác suất bằng nhau, hai lớp còn lại bằng 0. Giá trị kỳ vọng là 0,45 và entropy chuẩn hóa là 0,50. Điểm kết hợp là 0,4625. Nếu một pixel chắc chắn thuộc lớp đá lớn, entropy bằng 0 nhưng điểm kết hợp là 0,75. Trường hợp thứ hai có điểm cao hơn do trọng số địa hình dù dự đoán lớp chắc chắn hơn.

## 5.5.9 Lần theo một lượt On-demand {#part-5-5-9}

![Vòng đời tác vụ Fargate](../../../images/5-Workshop/guides/06-vi.svg)

*Hình 6. Tại giây 630, bộ điều phối yêu cầu dừng nếu cần. Phải xác nhận STOPPED đúng tác vụ trước khi kết thúc lượt chạy.*

Ở pha `ARMED`, Dispatcher chờ tín hiệu giám sát khớp cả mã tác vụ và thời điểm hết hạn. Lượt giữ chỗ chưa dùng hết hạn sau 115 giây. Chuyển sang `SPENT` theo điều kiện ngăn hai lần gọi cùng sử dụng một lượt. Khi đã sử dụng lượt mà kết quả không rõ, cần đối chiếu kể cả khi quá hạn.

1. Kiểm tra đường mạng từ subnet của worker đến ECR, S3, SQS, DynamoDB và CloudWatch Logs. Nếu tác vụ dừng trước khi chạy, đọc lý do dừng và kiểm tra quyền tải container.
2. Với E1.73 On-demand, để Dispatcher gọi `RunTask`. Không khởi chạy thêm bản sao thủ công. Theo dõi trạng thái ECS từ PENDING đến RUNNING rồi STOPPED.
3. Đối chiếu mã thoát container, trạng thái ứng dụng và kết quả S3. Worker nhận mã qua SQS, đọc ảnh, chạy mô hình rồi lưu kết quả. Chỉ xác nhận thành công khi bản ghi là `SUCCEEDED` và bộ tệp khớp như phần 5.7.

Ngân sách 12 phút bắt đầu trước lệnh `RunTask`. Nếu tác vụ vẫn chạy ở giây thứ 630, hệ thống yêu cầu dừng để dành thời gian kết thúc. Cần kiểm tra thời điểm dừng thực tế. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

## 5.5.10 Khoanh vùng lỗi từ bước thành công cuối {#part-5-5-10}

| Hiện tượng | Bằng chứng cần thu thập |
|---|---|
| Đã tải ảnh nhưng chưa có task | Đối chiếu tiếp nhận, tín hiệu giám sát và log Dispatcher trước khi tìm lỗi mô hình. |
| Không tải được ảnh container | Kiểm tra manifest ARM64, digest, execution role và đường mạng đến ECR, S3. |
| Nghi thiếu RAM | Ghi lý do dừng, mã thoát và số liệu bộ nhớ nếu có. Riêng mã thoát chưa đủ kết luận. |
| Không nhận tin | Kiểm tra URL hàng đợi, khu vực, số tin hiển thị và khả năng một tiến trình khác đã nhận tin. |
| Bị từ chối ghi S3 | Đối chiếu khóa, thao tác ghi với task role và bucket policy. Giữ tệp đã ghi để điều tra. |

### Thực hành · Dựng lại diễn biến của tác vụ gần nhất

Dùng đúng ARN tác vụ trong bản ghi điều phối. Một cluster có thể có nhiều lượt ngắn cách nhau vài phút. Nếu chỉ lấy dòng mới nhất, bạn có thể gán nhầm mã thoát cho tác vụ đang kiểm tra.

```sh
aws ecs describe-tasks --region ap-southeast-2 \
  --cluster marstriage-ai-e1-dev --tasks "$TASK_ARN" \
  --query '{tasks:tasks[].{revision:taskDefinitionArn,state:lastStatus,created:createdAt,started:startedAt,stopped:stoppedAt,reason:stoppedReason,exit:containers[].exitCode},failures:failures}'
```

Đọc `failures` trước. Danh sách task trống chưa chứng minh tác vụ đã dừng bình thường. Khi có bản ghi, đối chiếu phiên bản rồi đọc lần lượt từng mốc. Nếu thiếu thời điểm bắt đầu, ưu tiên kiểm tra quá trình cấp tài nguyên. Nếu tiến trình đã chạy và thoát với mã 0, vẫn cần kiểm tra số tin trong lô. Worker có thể kết thúc khi chưa nhận được tin dự kiến.

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)

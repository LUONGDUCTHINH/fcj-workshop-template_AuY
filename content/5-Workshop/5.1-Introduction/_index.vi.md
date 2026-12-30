---
title: "Giới thiệu"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Trong ảnh chụp bề mặt sao Hỏa, một vệt tối sát tảng đá có thể là bóng đổ hoặc một vùng đất khác màu. Nếu mô hình tô cả hai thành một khối, người rà soát sẽ phát hiện sai lệch bằng cách nào?

Trong Workshop này, bạn sẽ theo dõi **một ảnh địa hình qua toàn bộ quy trình MarsTriage AI**. Bạn sẽ xem cách mô hình phân vùng ảnh, cách AWS xử lý yêu cầu và cách kiểm tra kết quả trước khi chấp nhận hoặc sửa nhãn.

## 5.1.1 Từ ảnh gốc đến bản đồ địa hình {#part-5-1-1}

Một ảnh có thể chứa cả đất, đá nền, cát và đá lớn. Để biết mỗi loại nằm ở đâu, MarsTriage AI dùng **phân vùng ngữ nghĩa**. Mô hình SegFormer-B0 E1 dự đoán một trong bốn lớp cho từng điểm ảnh trên lưới 256 × 256. Khi gán màu cho các lớp và phủ lên ảnh gốc, ta có thể thấy đường biên nào bám theo địa hình và đường biên nào cần xem lại.

![Đối chiếu mặt nạ màu với ảnh gốc](../../../images/5-Workshop/demo/aws-mask.jpg)

*Hãy chọn một tảng đá có bóng đổ. Đối chiếu đường viền trên lớp màu với mép đá trong ảnh gốc. Mô hình đã dừng ở mép đá hay tô cả phần bóng?*

## 5.1.2 Hai cách thực hành với cùng một ảnh {#part-5-1-2}

- **Local** — Trên máy đã có mô hình, chạy suy luận bằng CPU, chỉnh một vùng nhỏ và xuất riêng mặt nạ gốc cùng bản hiệu chỉnh. Nếu chỉ có bản demo ngoại tuyến, bạn có thể xem ví dụ dựng sẵn.
- **AWS On-demand** — Đăng nhập, gửi ảnh và theo dõi mã tác vụ cho đến khi nhận đủ 13 tệp. Dùng cùng mã này để tìm phiên bản ảnh trên S3, trạng thái trong DynamoDB và nhật ký của worker trên CloudWatch.

Khi so sánh hai lượt, hãy kiểm tra vùng cắt và phần đệm trước. Nếu hai ảnh đầu vào lệch nhau, cùng một tọa độ có thể chỉ vào hai vùng địa hình khác nhau.

## 5.1.3 Đọc dự đoán và độ bất định {#part-5-1-3}

Mô hình học từ ảnh có nhãn của bộ dữ liệu AI4MARS. Khi xem kết quả, hãy đọc ba lớp thông tin cùng nhau.

| Lớp kết quả | Câu hỏi cần trả lời |
|---|---|
| **Mask** | Mô hình chọn lớp nào? Mã 0 là đất, 1 là đá nền, 2 là cát và 3 là đá lớn. |
| **Confidence** | Xác suất sau hiệu chỉnh của lớp được chọn cao đến đâu? |
| **Entropy** | Xác suất tập trung vào một lớp hay phân tán giữa nhiều lớp? |

Quay lại mép đá đã chọn. Nếu entropy cao dọc đường biên, hãy phóng to vùng đó. Sau đó kiểm tra cả một vùng có độ tin cậy cao để tìm lỗi mà mô hình không cảnh báo. Ghi lý do chỉnh sửa để người khác có thể kiểm tra lại quyết định của bạn.

## 5.1.4 Kiến trúc AWS và đường đi của dữ liệu {#part-5-1-4}

Đọc sơ đồ từ **Web browser** bên trái. Mũi tên xanh dương chỉ đường đi của ảnh và tệp kết quả. Mũi tên đen nối các bước xác thực, điều phối và cập nhật trạng thái. Đường nét đứt phía trên cho thấy cơ chế giám sát vẫn hoạt động độc lập với trình duyệt.

![Chín bước xử lý ảnh trên AWS từ Cognito đến ECS Fargate và S3](../../../images/5-Workshop/guides/end-to-end-workflow.png)

*Quy trình E1.73 trên AWS. S3 lưu ảnh và kết quả, SQS chuyển mã tác vụ, còn DynamoDB ghi trạng thái, lượt chạy đang được giữ và hạn mức ngày.*

### Tổng quan môi trường AWS

Môi trường phát triển E1 đặt tại **Asia Pacific (Sydney)** (`ap-southeast-2`). Khi tra cứu trong AWS Console, thêm tiền tố `marstriage-ai-e1-dev-` vào tên rút gọn của hàm Lambda, bảng DynamoDB, hàng đợi SQS, định nghĩa tác vụ ECS và vai trò IAM. Ví dụ, tên đầy đủ của Dispatcher là `marstriage-ai-e1-dev-dispatcher`.

| Tài nguyên AWS | Tên / Cấu hình | Vai trò trong hệ thống |
|---|---|---|
| **Amazon Cognito** | User Pool · OAuth 2.0 + PKCE | Xác thực người rà soát trước khi gửi ảnh. |
| **Amazon API Gateway** | HTTP API · JWT · `/web/jobs` | Xác minh token và chuyển yêu cầu đến Review API. |
| **AWS Lambda** | `review-api` | Kiểm tra quyền sở hữu, cấp URL tải lên và xác minh ảnh đã tải. |
| **Amazon S3** | `inputs/jobs/` · `predictions/` | Lưu phiên bản ảnh đầu vào, 13 tệp kết quả và bản kê hoàn tất. |
| **Amazon DynamoDB** | `jobs` · `job_id` | Theo dõi tác vụ và phiên bản ảnh. Bảng điều phối riêng quản lý lượt chạy và hạn mức ngày. |
| **AWS Lambda** | `dispatcher` | Kiểm tra lượt đã giữ, đưa mã tác vụ vào hàng đợi và khởi chạy Fargate. |
| **Amazon SQS** | `inference-jobs` · Standard + DLQ | Chuyển mã tác vụ cho worker và đưa tin vượt ngưỡng nhận vào hàng đợi lỗi. |
| **Amazon ECR** | `marstriage-ai/dev/inference` | Lưu ảnh container RC8 mà định nghĩa tác vụ tham chiếu bằng digest. |
| **Amazon ECS on AWS Fargate** | `queue-worker:1` · ARM64 · 2 vCPU · 4 GiB | Chạy SegFormer-B0 trên ảnh đã chọn và ghi kết quả lên S3. |
| **Amazon EventBridge** | `rate(1 minute)` | Gọi hàm giám sát mỗi phút khi bật On-demand. |
| **AWS Lambda** | `deadline` | Gửi tín hiệu giám sát và yêu cầu dừng nếu tác vụ còn chạy ở giây 630. |
| **AWS IAM** | `worker-execution` · `worker-task` | Tách quyền tải ảnh container và ghi log khỏi quyền truy cập dữ liệu và hàng đợi. |
| **Amazon CloudWatch Logs** | `/ecs/marstriage-ai-e1-dev/worker` | Lưu nhật ký worker trong 7 ngày để truy vết theo mã tác vụ. |

## 5.1.5 Chín bước từ đăng nhập đến nhận kết quả {#part-5-1-5}

### Bước 1–3 · Đăng nhập và tải ảnh

1. **Amazon Cognito** xác thực người dùng qua OAuth 2.0 với PKCE. Trình duyệt nhận token để gọi API.
2. **API Gateway** xác minh JWT. Review API chạy trên Lambda kiểm tra quyền, tạo bản ghi tác vụ trong DynamoDB và trả URL tải lên có thời hạn.
3. **Trình duyệt** gửi ảnh trực tiếp đến S3 qua URL được cấp. Sau khi xử lý xong, trình duyệt cũng tải kết quả từ S3 theo chiều ngược lại.

### Bước 4–6 · Xác minh ảnh và xếp hàng

4. **Review API** gọi `HeadObject` để kiểm tra phiên bản, kích thước, kiểu tệp, mã băm và mã hóa. Khi chấp nhận tác vụ, hệ thống chốt phiên bản ảnh, giữ lượt chạy và tăng bộ đếm ngày trong cùng một giao dịch DynamoDB.
5. **Review API** gọi Dispatcher bất đồng bộ. Dispatcher kiểm tra lượt chạy và chờ tín hiệu giám sát khớp với tác vụ.
6. **Dispatcher** gửi mã tác vụ vào SQS. Worker sẽ dùng mã này để tra phiên bản ảnh cần đọc.

### Bước 7–9 · Chạy mô hình và lưu kết quả

7. **Dispatcher** gọi `RunTask` để khởi chạy một tác vụ ECS trên Fargate.
8. **Worker** chủ động nhận thông điệp từ SQS và kiểm tra quyền xử lý tác vụ trong DynamoDB để tránh chạy lại công việc đã hoàn tất.
9. **Worker** đọc đúng phiên bản ảnh từ S3, chạy SegFormer-B0, ghi 13 tệp kết quả cùng bản kê `completed.json` và cập nhật trạng thái. Trình duyệt đọc tiến độ qua API rồi tải bộ kết quả ở bước 3.

**Vì sao đã thấy kết quả mà hệ thống vẫn báo bận?** Worker có thể ghi `SUCCEEDED` trước khi container thoát. Dispatcher chỉ giải phóng lượt chạy sau khi xác nhận đúng tác vụ ECS đã `STOPPED`. Khi bật On-demand, EventBridge gọi Observer Lambda mỗi phút để theo dõi thời hạn độc lập.

**E1.73 On-demand** xử lý một ảnh mỗi lượt và một tác vụ tại một thời điểm. Cả môi trường dùng chung 10 lượt mỗi ngày, đặt lại lúc 00:00 giờ Việt Nam. Hệ thống tính lượt khi chấp nhận ảnh sau bước xác minh trên S3, kể cả khi suy luận sau đó thất bại. Ngân sách 12 phút bắt đầu trước lệnh `RunTask`. Nếu tác vụ vẫn chạy ở giây thứ 630, hệ thống yêu cầu dừng để dành thời gian kết thúc. Cần kiểm tra thời điểm dừng thực tế.

<details>
<summary>Xem thêm hai sơ đồ rút gọn về kiến trúc và trình tự xử lý</summary>

![Kiến trúc AWS](../../../images/5-Workshop/guides/01-vi.svg)

![Một ảnh, một tác vụ](../../../images/5-Workshop/guides/02-vi.svg)

</details>

## 5.1.6 Kết quả cần đạt {#part-5-1-6}

Sau bài thực hành, hãy dùng một mã tác vụ để trả lời ba câu hỏi. Worker đã đọc phiên bản ảnh nào? Bộ kết quả có đủ 13 tệp và khớp mã băm không? Tác vụ ECS đã dừng chưa? Cuối cùng, chọn một đường biên trên mặt nạ và giải thích vì sao bạn giữ hoặc sửa dự đoán đó.

Dự trù 20 phút để đọc ví dụ hoặc 45–60 phút để lần theo một lượt trên môi trường đã chuẩn bị. Xem [cách ước tính chi phí](../5.8-cleanup-and-cost-management/) trước khi chạy trên AWS.

**Tiếp theo · [5.2 Chuẩn bị môi trường và tài nguyên](../5.2-environment-and-resource-preparation/)**

**Tài liệu nền E1.72**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)

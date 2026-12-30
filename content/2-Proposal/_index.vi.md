---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Phân vùng địa hình sao Hỏa có xét đến độ bất định trên AWS

![Ảnh minh họa địa hình sao Hỏa](../../images/2-Proposal/mars-triage-terrain.jpg)

*Nguồn ảnh: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Tóm tắt điều hành

Nếu chỉ có thời gian kiểm tra 20 trong 100 ảnh do xe tự hành gửi về, **người đánh giá nên xem ảnh nào trước?** MarsTriage AI đề xuất một giao diện phân vùng địa hình, chỉ ra những vùng mô hình còn phân vân và ưu tiên các ảnh có khả năng chứa lỗi. Người đánh giá có thể đối chiếu với ảnh gốc và lưu phần chỉnh sửa mà vẫn giữ nguyên dự đoán ban đầu.

Trên máy cá nhân, nhóm đã chạy mô hình bằng CPU, hiệu chỉnh vùng dự đoán và xuất mặt nạ gốc, bản sửa cùng lịch sử đánh giá. Trong 690 ảnh dùng để đánh giá ở giai đoạn phát triển, quy tắc sàng lọc chọn 145 ảnh, trong đó có 44,53% tổng số ảnh có tỷ lệ lỗi cao. Bước tiếp theo là đo số lỗi mà người đánh giá thực sự sửa được và chi phí cho mỗi tác vụ hoàn tất. Ngày 30/12/2026, tác vụ **E1.73 On-demand** tại Sydney đạt trạng thái `SUCCEEDED`. Cả 13 tệp trong `E1.73-results.zip` khớp SHA-256 trong `completed.json`.

### 2. Phát biểu vấn đề

#### Vấn đề hiện tại

Mô hình gán một lớp địa hình cho từng điểm ảnh. Chẳng hạn, mô hình có thể nhầm một mảng đá nền với một tảng đá lớn. Đường biên trên ảnh phân vùng có thể trông rất rõ dù mô hình chưa chắc chắn. Ngược lại, mô hình cũng có thể dự đoán sai với độ tin cậy cao. Kiểm tra toàn bộ ảnh tốn thời gian, còn bỏ qua mọi ảnh không bị gắn cờ sẽ khiến một số lỗi lọt qua.

#### Giải pháp

Mô hình dự đoán bốn lớp trong bộ dữ liệu AI4MARS của NASA: đất, đá nền, cát và đá lớn. Giao diện hiển thị mặt nạ phân vùng, ảnh chồng lớp và bản đồ độ bất định. Người đánh giá có thể kiểm tra vùng được đánh dấu, sửa nhãn và xuất bản hiệu chỉnh. Mỗi bản hiệu chỉnh đều liên kết với ảnh đầu vào, dự đoán ban đầu và phiên bản mô hình.

**Câu hỏi nghiên cứu:** với cùng số ảnh cần kiểm tra, việc ưu tiên theo độ bất định giúp người đánh giá sửa thêm bao nhiêu lỗi so với chọn ảnh ngẫu nhiên?

#### Lợi ích và tỷ suất hoàn vốn (ROI)

Nhóm sẽ lập hai danh sách có cùng số ảnh từ tập dữ liệu dành riêng cho đánh giá. Người đánh giá ghi lại thời gian xử lý và số lỗi trước, sau khi sửa. Nhóm sẽ báo cáo số điểm ảnh sửa đúng trên mỗi giờ làm việc và chi phí AWS cho mỗi tác vụ hoàn tất. Để tính tỷ suất hoàn vốn, cần có số giờ thực tế tiết kiệm được, đơn giá nhân công và hóa đơn vận hành. Kết quả hiện có chỉ cho phép đánh giá cách ưu tiên ảnh.

### 3. Kiến trúc giải pháp

Trình duyệt gửi yêu cầu tạo tác vụ qua API rồi tải ảnh trực tiếp lên S3. Nhờ đó, trình duyệt không phải duy trì kết nối HTTP trong suốt quá trình suy luận. Trong phiên E1, giữ nguyên tab cho đến khi giao diện hiển thị kết quả.

**E1.73 On-demand** xử lý một ảnh mỗi lượt và một tác vụ tại một thời điểm. Cả môi trường dùng chung 10 lượt mỗi ngày, đặt lại lúc 00:00 giờ Việt Nam. Hệ thống tính lượt khi chấp nhận ảnh sau bước xác minh trên S3, kể cả khi suy luận sau đó thất bại.

**Kiến trúc AWS đề xuất**

![Kiến trúc AWS: API Gateway và Lambda quản lý tác vụ trong DynamoDB. ECS xử lý ảnh từ S3 qua hàng đợi SQS.](../../images/2-Proposal/job-flow-vi.svg)

[Xem sơ đồ kiến trúc ở kích thước gốc](../../images/2-Proposal/job-flow-vi.svg)

Trình duyệt tải ảnh trực tiếp lên S3. Luồng phía trên quản lý tác vụ, còn hàng đợi SQS chuyển mã tác vụ đến tiến trình xử lý trên Fargate.

#### Quy trình hoạt động end-to-end

1. **Tạo tác vụ.** Sau khi đăng nhập Cognito, trình duyệt tạo mã mới có tiền tố `e173` khi người dùng gửi ảnh. API kiểm tra khả năng tiếp nhận và cấp URL tải lên có thời hạn.
2. **Tải ảnh và điều phối.** Trình duyệt tải ảnh lên S3. API kiểm tra phiên bản ảnh, kích thước, định dạng, SHA-256 và mã hóa trên S3. Giao dịch DynamoDB chốt phiên bản, ghi `ARMED` và tăng bộ đếm ngày. API gọi Dispatcher bất đồng bộ. Dispatcher chờ tín hiệu của Observer và chuyển sang `SPENT` trước khi gửi thông điệp qua SQS và gọi Fargate.
3. **Xử lý ảnh.** Tiến trình ECS chạy trên AWS Fargate nhận thông báo, kiểm tra mã tác vụ và phiên bản ảnh, nhận quyền xử lý rồi đọc ảnh từ S3. Mô hình phân vùng địa hình và tính điểm để quyết định có cần kiểm tra hay không.
4. **Lưu kết quả.** Tiến trình ghi mặt nạ, ảnh chồng lớp và bản đồ độ bất định vào vùng lưu kết quả trên S3. Sau khi lưu đường dẫn, phiên bản mô hình, điểm số và trạng thái vào DynamoDB, tiến trình mới xóa thông báo khỏi hàng đợi.
5. **Xem và hiệu chỉnh.** Giao diện truy vấn trạng thái qua API. Lambda kiểm tra quyền sở hữu trước khi cấp liên kết tải xuống tạm thời. Bản Local hỗ trợ hiệu chỉnh và lưu riêng bản sửa.

Ngân sách 12 phút bắt đầu trước lệnh `RunTask`. Nếu tác vụ vẫn chạy ở giây thứ 630, hệ thống yêu cầu dừng để dành thời gian kết thúc. Cần kiểm tra thời điểm dừng thực tế. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

Ảnh chụp S3 cho thấy hai tiền tố `inputs/` và `predictions/` trong cùng một bucket. Sơ đồ nhóm cả hai dưới Amazon S3.

#### Các dịch vụ AWS sử dụng

| Thành phần | Chức năng |
|---|---|
| Cognito, API Gateway và Lambda | Xác thực người dùng, kiểm tra quyền sở hữu và cấp liên kết có chữ ký. |
| DynamoDB | Lưu trạng thái, phiên bản ảnh, vị trí tệp kết quả và lịch sử đánh giá theo mã tác vụ. |
| Amazon S3 | Lưu riêng ảnh đầu vào và kết quả trong các tiền tố riêng tư của bucket. Tách bản hiệu chỉnh khỏi dự đoán gốc. |
| Amazon SQS | Giữ thông báo chờ xử lý và chuyển thông báo lỗi nhiều lần sang hàng đợi riêng. |
| Amazon ECS, Fargate và VPC | Chạy container suy luận trong mạng con riêng, có đường kết nối đến các dịch vụ cần thiết. |
| GitHub Actions và Amazon ECR | Kiểm thử mã nguồn, tạo ảnh container và xác định bản đã duyệt theo mã băm. |
| CloudWatch | Tra cứu nhật ký theo mã tác vụ, theo dõi thời gian chờ, lỗi và thời gian xử lý. |

#### Thiết kế thành phần theo AWS Well-Architected

- **Phân quyền:** chặn truy cập công khai vào bucket S3. Chỉ cấp cho tiến trình xử lý quyền cần thiết trên tệp, hàng đợi và bản ghi tác vụ. Thử dùng tài khoản thứ hai để xác nhận không thể tải kết quả của người khác.
- **Khôi phục:** dùng cập nhật có điều kiện trong DynamoDB để nhận tác vụ. Nếu tiến trình dừng giữa chừng, tiến trình khác có thể tiếp nhận sau khi quyền xử lý hết hạn. Thông báo trùng không được ghi đè kết quả đã hoàn tất.
- **Vận hành:** lưu mã băm ảnh container và phiên bản mô hình cho từng lần chạy. Cảnh báo khi tác vụ chờ quá lâu, kiểm tra nguyên nhân trước khi xử lý lại và giữ phiên bản trước để có thể khôi phục.

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. **Chuẩn bị dữ liệu.** Chia dữ liệu theo địa điểm và chặng di chuyển của xe tự hành. Kiểm tra ảnh trùng giữa các tập và bỏ qua điểm ảnh không có nhãn khi chấm điểm.
2. **Chọn mô hình.** So sánh các mô hình trên tập xác thực. Tính mIoU bằng cách lấy trung bình tỷ lệ diện tích giao trên diện tích hợp giữa vùng dự đoán và vùng tham chiếu của từng lớp. Báo cáo riêng kết quả của lớp đá lớn.
3. **Đặt quy tắc sàng lọc.** Lấy trung bình 10% giá trị entropy chuẩn hóa cao nhất trên toàn bộ đầu ra trước khi hiệu chỉnh, kể cả vùng đệm. Gắn cờ nếu điểm đạt từ `0.5229944672944172` trở lên. Giữ nguyên quy tắc này khi đánh giá, tách biệt với độ tin cậy đã hiệu chỉnh theo nhiệt độ.
4. **Kiểm tra tại máy cá nhân.** Chạy mô hình trên CPU, so sánh mặt nạ, ảnh chồng lớp và bản đồ độ bất định với kết quả tham chiếu. Lưu bản hiệu chỉnh và xác nhận dự đoán gốc không thay đổi.
5. **Kiểm thử bổ sung.** Sau phiên E1.73, lên kế hoạch kiểm tra tệp không hợp lệ, thông điệp trùng và worker bị ngắt trong môi trường được duyệt.

#### Yêu cầu kỹ thuật

Mô hình được chọn là **SegFormer-B0 E1**, với đầu vào 256 × 256 điểm ảnh. Cấu hình E1 đóng gói mô hình và thư viện trong container ARM64 có phiên bản, dùng Terraform để rà soát các thay đổi hạ tầng tại Sydney (`ap-southeast-2`). Không đưa tệp mô hình riêng hoặc thông tin xác thực vào Git. Trước khi nghiệm thu, cần kiểm tra kết nối từ tiến trình suy luận đến hàng đợi, kho lưu trữ, kho ảnh container và hệ thống ghi nhật ký.

**Minh chứng E1.72.** Bản ghi hoàn thành ghi nhận `SUCCEEDED` sau một lần thử. Mã thoát container là 0. Tác vụ ECS mất **72,946 giây** từ khi tạo đến khi dừng, trong đó **31,679 giây** từ khi bắt đầu chạy đến khi dừng. Hai khoảng này đều bao gồm thao tác ngoài suy luận.

Ngày 30/12/2026, tác vụ **E1.73 On-demand** tại Sydney đạt trạng thái `SUCCEEDED`. Cả 13 tệp trong `E1.73-results.zip` khớp SHA-256 trong `completed.json`. [Kiểm tra bộ tệp E1.73 tại mục 5.7](../5-workshop/5.7-system-integration-and-testing/)

### 5. Lộ trình và cột mốc

Lộ trình MARSTRIAGE-AI theo 12 tuần của chương trình FCAJ, từ **14/10 đến 31/12/2026**. Chọn tên từng tuần để xem nhật ký chi tiết. Các liên kết GitHub ghi nhận thời điểm nhóm hợp nhất mã nguồn.

| Tuần | Thời gian | Nội dung học tập | Tiến độ và kế hoạch |
|---|---|---|---|
| 1 | 14/10/2026 – 16/10/2026 | [Làm quen với FCAJ và AWS Cloud](../1-worklog/1.1-week1/) | Xác định nhu cầu tính toán, lưu trữ và kết nối mạng của một ứng dụng xử lý ảnh. |
| 2 | 19/10/2026 – 23/10/2026 | [Làm quen với EC2, IAM và VPC](../1-worklog/1.2-week2/) | Phân biệt quyền truy cập tài nguyên qua IAM với đường kết nối mạng trong VPC. |
| 3 | 26/10/2026 – 30/10/2026 | [Truy cập S3 qua mạng riêng và làm quen với Terraform](../1-worklog/1.3-week3/) | Đọc cấu hình Terraform và lần theo đường truy cập S3 qua gateway endpoint. |
| 4 | 02/11/2026 – 06/11/2026 | [Khởi tạo dự án và bộ dữ liệu AI4MARS](../1-worklog/1.4-week4/) | Xác định bài toán phân vùng địa hình sao Hỏa và cách ghép ảnh AI4MARS với mặt nạ nhãn. |
| 5 | 09/11/2026 – 13/11/2026 | [Kiến trúc đám mây và yêu cầu của mô hình](../1-worklog/1.5-week5/) | Xác định đầu vào, đầu ra của mô hình và cách lưu ảnh trên S3, trạng thái tác vụ trong DynamoDB. |
| 6 | 16/11/2026 – 20/11/2026 | [EC2, Fargate và xử lý tác vụ qua hàng đợi](../1-worklog/1.6-week6/) | So sánh EC2 với Fargate và tìm hiểu cách SQS giữ tác vụ trong lúc chờ xử lý. |
| 7 | 23/11/2026 – 27/11/2026 | [Tích hợp quy trình AWS E0 và giao diện web](../1-worklog/1.7-week7/) | Lần theo mã tác vụ E0 từ giao diện qua API, Job Dispatcher và SQS đến các tệp kết quả. |
| 8 | 30/11/2026 – 04/12/2026 | [Phân phối giao diện web qua S3 và CloudFront](../1-worklog/1.8-week8/) | Ngày 30/11, nhóm hợp nhất bản demo web ([#4](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/4)). S3 và CloudFront là phương án phân phối giao diện được khảo sát trong bài tập. |
| 9 | 07/12/2026 – 11/12/2026 | [Giám sát bằng CloudWatch và kiểm tra tích hợp](../1-worklog/1.9-week9/) | Đối chiếu thời gian chờ và thời gian xử lý trong bài tập CloudWatch. Ngày 08/12, nhóm tích hợp bản nghiên cứu E1, bổ sung hỗ trợ CPU Linux ARM64 và tăng cường bảo mật container ([#7](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/7)–[#9](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/9)). |
| 10 | 14/12/2026 – 18/12/2026 | [Kiểm thử tích hợp, chi phí và dọn dẹp tài nguyên](../1-worklog/1.10-week10/) | Dự kiến kiểm thử, rà soát chi phí và dọn dẹp tài nguyên. Từ 14–17/12, nhóm đã hợp nhất bản vá container, cấu hình DynamoDB và IAM cho quy trình đánh giá E1, bước kiểm tra PNG và quy trình đóng gói Lambda ([#10](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/10)–[#13](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/13)). |
| 11 | 21/12/2026 – 25/12/2026 | [Chuẩn bị demo E1 và rà soát hạ tầng AWS](../1-worklog/1.11-week11/) | Dự kiến rà soát Terraform, chuẩn bị ảnh thử và kịch bản hiệu chỉnh trên máy cá nhân. Chưa xác nhận hoàn thành. |
| 12 | 28/12/2026 – 31/12/2026 | [Ứng dụng E1, hiệu chỉnh kết quả và tích hợp AWS](../1-worklog/1.12-week12/) | Ngày 28/12, nhóm hoàn thiện ứng dụng E1 cục bộ và quy trình hiệu chỉnh ([#15](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/15)). Ngày 29/12, nhóm bổ sung xem trước ảnh và suy luận trên CPU ([#16](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/16)). Ngày 30/12, nhóm tích hợp mã đăng nhập Cognito, suy luận Fargate và xem kết quả trong cùng tab ([#17](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/17)). Phiên E1.72 thành công với 13 tệp đã xác minh. Tiếp đó, nhóm kiểm tra E1.73 On-demand với mã tác vụ mới và xác minh đủ 13 tệp. **Dự kiến bàn giao ngày 31/12.** |

**Hai mốc thử nghiệm.** E1.72 là phiên kiểm soát trước đó. E1.73 dùng cùng ảnh đầu vào và mô hình SegFormer-B0 E1 nhưng có mã tác vụ riêng. Các số đo thời gian của E1.72 chỉ áp dụng cho phiên cũ.

Nhóm học máy phụ trách mô hình và đánh giá. Người triển khai AWS xác nhận cấu hình và thu thập bằng chứng vận hành. Nhóm giao diện kiểm tra thao tác trên trình duyệt. Trưởng nhóm rà soát kết quả trước khi cho phép thử nghiệm trên AWS.

### 6. Ước tính ngân sách

[Mô phỏng chi phí của dự án](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#local-performance-and-cost) giả định **1.000 tác vụ mỗi ngày trong 30 ngày**, lưu dữ liệu trong 30 ngày và chạy một tác vụ Fargate cho mỗi ảnh với 2 vCPU và 4 GiB bộ nhớ. Mô phỏng dùng đơn giá minh họa cho khu vực Sydney. Thời gian khởi động, xử lý và kết thúc tác vụ ảnh hưởng trực tiếp đến chi phí.

| Thời gian tồn tại của tác vụ | Tổng số giờ tác vụ mỗi tháng | Chi phí ước tính một phần (USD/tháng) |
|---|---:|---:|
| 60 giây | 500 | 54,10 |
| 120 giây | 1.000 | 103,10 |
| 300 giây | 2.500 | 250,10 |

Ở mức 120 giây, 30.000 lượt xử lý tương ứng với 1.000 giờ tác vụ. Mô phỏng tính chi phí xử lý cùng một số khoản lưu trữ, yêu cầu, hàng đợi, API, cơ sở dữ liệu, thực thi hàm và tiếp nhận nhật ký. Các khoản chưa tính gồm hạ tầng mạng, truyền dữ liệu, lưu ảnh container, xác thực, truy vấn hàng đợi khi không có việc và lưu nhật ký dài hạn. Đây là số liệu mô phỏng, chưa phải hóa đơn hay báo giá đã xác minh theo khu vực.

Trước khi chạy thử, nhóm cần kiểm tra đơn giá trên [AWS Pricing Calculator](https://calculator.aws/), xác nhận người nhận cảnh báo ngân sách và giới hạn số ảnh thử nghiệm. Sau đó, dùng thời gian chạy và hóa đơn thực tế để tính chi phí cho mỗi tác vụ thành công, kể cả các lần thử lại.

Khi bật On-demand, cần tính thêm thời gian Lambda của Dispatcher và Observer chạy mỗi phút, kể cả lúc không có ảnh mới.

### 7. Đánh giá rủi ro

| Rủi ro | Cách phát hiện và xử lý |
|---|---|
| Mô hình dự đoán sai với độ tin cậy cao | Kiểm tra ngẫu nhiên các ảnh không bị gắn cờ và thống kê lỗi theo từng lớp địa hình. |
| Kết quả bị trùng hoặc thiếu | Gửi lại thông báo và ngắt tiến trình thử nghiệm. Đối chiếu để mỗi phiên bản ảnh chỉ có một bộ kết quả hoàn chỉnh. |
| Người khác xem được kết quả | Thử bằng tài khoản thứ hai. Từ chối yêu cầu trái phép trước khi cấp liên kết. |
| Kết quả trên AWS khác kết quả tại máy cá nhân | So sánh cùng ảnh đầu vào, mã băm mô hình và các tệp đầu ra. Làm rõ sai khác trước khi nghiệm thu. |
| Tài nguyên tiếp tục phát sinh phí | Kiểm tra tác vụ đang chạy, các phiên bản tệp, nhật ký và tài nguyên mạng. Đối chiếu chi phí sau khi dọn dẹp. |

Khi trình diễn lại, ghi rõ kết quả AWS đã lưu, kết quả Local và tác vụ mới nếu có. Chỉ sử dụng mã tác vụ mới cho phiên tiếp theo.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

**Mốc so sánh mô hình.** E1 đạt mIoU 83,11% trên tập xác thực, nhỉnh hơn E0 ở mức 83,04%. Trên tập kiểm thử chính (`test_min3`), E1 đạt 76,97%, còn DeepLabV3+ đạt 83,35%. Riêng lớp đá lớn, IoU của E1 là 22,88%. Nhóm giữ E1 cho thí nghiệm sàng lọc theo quy tắc chọn mô hình trên tập xác thực và báo cáo cả kết quả tốt hơn của DeepLabV3+ trên tập kiểm thử.

**Khối lượng đánh giá.** Quy tắc sàng lọc chọn 145 trong 690 ảnh (21,01%). Nhóm ảnh này chứa 44,53% số ảnh có từ 5% điểm ảnh hợp lệ bị dự đoán sai và 80,92% tổng số điểm ảnh bị gán nhầm thành đá lớn. Hơn một nửa số ảnh có tỷ lệ lỗi cao vẫn nằm ngoài danh sách. Các tỷ lệ này cho biết người đánh giá có thể nhìn thấy những lỗi nào, chưa cho biết họ đã sửa được bao nhiêu lỗi.

**Phạm vi nghiệm thu.** E1.73 On-demand xác nhận một lượt suy luận AWS với 13 tệp đầu ra. Phần hiệu chỉnh được thực hiện riêng trên Local. Trước khi mở rộng, nhóm cần đánh giá khả năng phục hồi, chi phí thực tế và hiệu quả hiệu chỉnh trên nhiều ảnh.

#### Giá trị dài hạn

Việc giữ riêng dự đoán, bản hiệu chỉnh và nhãn tham chiếu cho phép nhóm đo mức cải thiện khi dành cùng thời lượng kiểm tra. Nhóm có thể thử ngưỡng khác hoặc thay mô hình mà vẫn giữ được lịch sử đánh giá. Nguyên mẫu phục vụ nghiên cứu ảnh xe tự hành, không dùng để điều khiển xe tự động.

**Nguồn:** [Dự án và kết quả đánh giá](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#research-results) · [Thông báo sự kiện S3 và đích nhận](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) · [Thông tin mô hình](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/services/research_v1/inference/bundle/MODEL_CARD.md) · [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars).

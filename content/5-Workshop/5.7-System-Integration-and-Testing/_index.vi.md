---
title: "Tích hợp và kiểm thử hệ thống"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### 1. Kết nối giao diện với API

1. Ở chế độ **Local** của mục 5.2, tải JPEG hoặc PNG tối đa 10 MiB và 4096 pixel mỗi chiều. Kiểm tra vùng cắt giữa rồi chọn **Phân tích AI**.
2. Thử chọn tệp văn bản. Giao diện cần từ chối hoặc không cho chọn. Quay lại ảnh hợp lệ.
3. Chọn **AWS Cloud · On-demand**, đăng nhập Cognito và kiểm tra ảnh xem trước.
4. Nhấn **Phân tích AI** một lần và giữ nguyên tab. Nếu hệ thống bận, chờ lượt trước kết thúc. Khi hiện 13/13, tải ZIP và ghi mã tác vụ vào hồ sơ nội bộ.

**E1.73 On-demand** xử lý một ảnh mỗi lượt và một tác vụ tại một thời điểm. Cả môi trường dùng chung 10 lượt mỗi ngày, đặt lại lúc 00:00 giờ Việt Nam. Hệ thống tính lượt khi chấp nhận ảnh sau bước xác minh trên S3, kể cả khi suy luận sau đó thất bại.

#### Chạy thử trên CPU

![Chọn Local rồi bấm “Chọn ảnh trên máy” hoặc kéo ảnh vào vùng tải lên.](../../../images/5-Workshop/demo/frame-9.jpg)

*Hình 5.7.1 — Chọn Local rồi bấm “Chọn ảnh trên máy” hoặc kéo ảnh vào vùng tải lên.*

![Kiểm tra ảnh Mars.jpg kích thước 1024 × 1024 trước khi phân tích.](../../../images/5-Workshop/demo/frame-6.jpg)

*Hình 5.7.2 — Kiểm tra ảnh Mars.jpg kích thước 1024 × 1024 trước khi phân tích.*

![Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.](../../../images/5-Workshop/demo/frame-7.jpg)

*Hình 5.7.3 — Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.*

#### Đăng nhập và theo dõi tác vụ AWS

![Trong phiên AWS Cloud, chọn “Đăng nhập AWS Cognito” để bắt đầu xác thực.](../../../images/5-Workshop/demo/frame-5.jpg)

*Hình 5.7.4 — Trong phiên AWS Cloud, chọn “Đăng nhập AWS Cognito” để bắt đầu xác thực.*

![Biểu mẫu đăng nhập Cognito. Thông tin tài khoản đã được che.](../../../images/5-Workshop/demo/cognito.jpg)

*Hình 5.7.5 — Biểu mẫu đăng nhập Cognito. Thông tin tài khoản đã được che.*

![Sau khi gửi ảnh, giữ nguyên tab để theo dõi trạng thái tác vụ. Mã tác vụ đã được che.](../../../images/5-Workshop/demo/aws-job.jpg)

*Hình 5.7.6 — Sau khi gửi ảnh, giữ nguyên tab để theo dõi trạng thái tác vụ. Mã tác vụ đã được che.*

### 2. Kiểm tra kết quả phân vùng và hiệu chỉnh

1. Mở ảnh chồng lớp, thay đổi độ phủ và chọn một ranh giới khó phân biệt. Đối chiếu với bản đồ độ tin cậy và entropy.
2. Trên Local, chọn lớp đúng, sửa một vùng nhỏ và xác nhận. Xuất mặt nạ gốc, bản sửa và lịch sử trước khi tải lại trang. Kiểm tra hai mặt nạ chỉ khác nhau tại vùng đã sửa.
3. Đối chiếu bộ AWS bên dưới gồm 4 ảnh đầu vào và phân vùng, 4 mảng NumPy, 4 ảnh xem trước và 1 JSON. Bản sửa thủ công được xuất riêng.

#### So sánh kết quả AWS và Local

![Giao diện AWS xác nhận 13/13 tệp. Chọn “Phân đoạn” để đối chiếu mặt nạ với ảnh gốc.](../../../images/5-Workshop/demo/aws-mask.jpg)

*Hình 5.7.7 — Giao diện AWS xác nhận 13/13 tệp. Chọn “Phân đoạn” để đối chiếu mặt nạ với ảnh gốc.*

![Trên AWS, kéo thanh chia ở lớp “Mức lưu ý” để đối chiếu vùng đá với ảnh gốc.](../../../images/5-Workshop/demo/frame-3.jpg)

*Hình 5.7.8 — Trên AWS, kéo thanh chia ở lớp “Mức lưu ý” để đối chiếu vùng đá với ảnh gốc.*

![Trên Local, đối chiếu lớp “Mức lưu ý” rồi mở thẻ “Đánh giá” để bắt đầu hiệu chỉnh.](../../../images/5-Workshop/demo/frame-8.jpg)

*Hình 5.7.9 — Trên Local, đối chiếu lớp “Mức lưu ý” rồi mở thẻ “Đánh giá” để bắt đầu hiệu chỉnh.*

#### Xác minh bộ kết quả E1.73 On-demand

Ngày 30/12/2026, tác vụ **E1.73 On-demand** tại Sydney đạt trạng thái `SUCCEEDED`. Cả 13 tệp trong `E1.73-results.zip` khớp SHA-256 trong `completed.json`. Ảnh chụp minh họa thao tác. Chỉ so sánh mã băm bên dưới với ZIP của đúng lượt đã lưu, kể cả khi lượt mới dùng cùng ảnh.

Nếu có ZIP gốc, lưu đoạn sau thành `verify.py` cạnh ZIP rồi chạy `python3 verify.py`. So sánh từng dòng với danh sách E1.73. Dừng xác nhận nếu bất kỳ tệp nào thiếu hoặc khác mã.

```python
from hashlib import sha256
from zipfile import ZipFile
with ZipFile("E1.73-results.zip") as archive:
    names = sorted(archive.namelist())
    if len(names) != 13 or len(set(names)) != 13:
        raise SystemExit("Unexpected file list")
    for name in names:
        print(name, sha256(archive.read(name)).hexdigest())
```

```text
calibrated_entropy.npy 5f295cd1cc6da37f2af90d6e3573174773ce4fbe591e11a2f20d14204cc7427a
calibrated_entropy_preview.png e90c712e666444c641315063c8cb776a6f78f5982cb8d6af3b19c57ba6228532
confidence.npy 06a2fb0d2b9fa502e6604fe939ba75244f98cff0e0a6bf0f93d8d73186eead46
confidence_preview.png 9369049bf27167d22368d15809c9832a8473d8a66c0b0eaf981b3a35110693c3
entropy.npy bc938dfe8d81e8c9b3c1ebafb3630199083fea7738b94dcabe44c48f8c500eea
entropy_preview.png 4e99dce0efc6250d18841292d661ecb47e02858e784f33ba7e024104bda75583
input_resized.png ba91a6e63f47be2761689b5434f4abb1b5828d8bdb040392eef88fd3434c8166
mask_color.png 2cdd5bc6ef1c4a0c531f6bc59656395d83f4ab5c21f98c89b53b84d50a472669
mask_ids.png 79552072763fa0ebe1ad354c7c6359bcf9ced542bd735a61dfe0db4b276e1511
overlay.png 2c6396b1dd3a277ff9dad3475fe8bc1b209f0862efe5baa3eb6ef89afa521787
result.json fd09a391e4457397f8142f72b0f02a49e3159a93ff7da39c98f44f027d891ea6
terrain_concern.npy 5f8fff858b08c3b2661945845da3b50b3f5e3bec058f653773852a1c040e2127
terrain_concern_preview.png 6e7bf0a59017732b2a7bcf164459a4470e9e24474752960aee50ecd33921737f
```

### 3. Đối chiếu nhật ký CloudWatch

Dùng truy vấn ở 5.6 để đối chiếu mã tác vụ và thời gian với DynamoDB. E1.72 là lượt thử cũ, có mã riêng. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)

---
title: "Tích hợp và kiểm thử hệ thống"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

**Đi tới mục** [5.7.1](#part-5-7-1) · [5.7.2](#part-5-7-2) · [5.7.3](#part-5-7-3) · [5.7.4](#part-5-7-4) · [5.7.5](#part-5-7-5) · [5.7.6](#part-5-7-6) · [5.7.7](#part-5-7-7) · [5.7.8](#part-5-7-8)

## 5.7.1 Chuẩn bị một phép so sánh có thể lặp lại {#part-5-7-1}

Dùng một ảnh nguồn và một người rà soát. Trước khi chọn chế độ, ghi mã băm tệp, kích thước gốc, phiên bản ứng dụng, phiên bản mô hình và múi giờ. Đặt tên L1 cho lượt Local và C1 cho lượt Cloud. Giữ nguyên tệp gốc để phát hiện khác biệt do cắt, chuyển định dạng hoặc xoay ảnh.

Vùng đầu vào giúp xác nhận ảnh đã gửi. Khu vực tiến độ cho biết giao diện đang chờ thao tác nào. Trình xem cho phép so sánh các lớp ảnh, còn công cụ rà soát ghi quyết định của người dùng. Bản demo lưu sẵn giúp làm quen thao tác nhưng chưa chứng minh được dịch vụ đang hoạt động.

## 5.7.2 Chạy lượt đối chứng trên máy cá nhân {#part-5-7-2}

1. Ở chế độ **Local** của mục 5.2, tải JPEG hoặc PNG tối đa 10 MiB và 4096 pixel mỗi chiều. Kiểm tra vùng cắt giữa rồi chọn **Phân tích AI**.
2. Thử chọn tệp văn bản. Giao diện cần từ chối hoặc không cho chọn. Quay lại ảnh hợp lệ.

#### Chạy thử trên CPU

![Chọn Local rồi bấm “Chọn ảnh trên máy” hoặc kéo ảnh vào vùng tải lên.](../../../images/5-Workshop/demo/frame-9.jpg)

*Hình 5.7.1 — Chọn Local rồi bấm “Chọn ảnh trên máy” hoặc kéo ảnh vào vùng tải lên.*

![Kiểm tra ảnh Mars.jpg kích thước 1024 × 1024 trước khi phân tích.](../../../images/5-Workshop/demo/frame-6.jpg)

*Hình 5.7.2 — Kiểm tra ảnh Mars.jpg kích thước 1024 × 1024 trước khi phân tích.*

![Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.](../../../images/5-Workshop/demo/frame-7.jpg)

*Hình 5.7.3 — Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.*

Khi có kết quả, giữ mặt nạ ban đầu. Chọn một vùng nằm giữa bề mặt đồng nhất và một vùng cắt qua đường biên. Ghi tọa độ trên ảnh đã đổi kích thước. Đây là hai vị trí cần đối chiếu tiếp trên kết quả Cloud.

## 5.7.3 Chạy một yêu cầu AWS On-demand {#part-5-7-3}

1. Chọn **AWS Cloud · On-demand**, đăng nhập Cognito và kiểm tra ảnh xem trước.
2. Nhấn **Phân tích AI** một lần và giữ nguyên tab. Nếu hệ thống bận, chờ lượt trước kết thúc. Khi hiện 13/13, tải ZIP và ghi mã tác vụ vào hồ sơ nội bộ.

**E1.73 On-demand** xử lý một ảnh mỗi lượt và một tác vụ tại một thời điểm. Cả môi trường dùng chung 10 lượt mỗi ngày, đặt lại lúc 00:00 giờ Việt Nam. Hệ thống tính lượt khi chấp nhận ảnh sau bước xác minh trên S3, kể cả khi suy luận sau đó thất bại.

#### Đăng nhập và theo dõi tác vụ AWS

![Trong phiên AWS Cloud, chọn “Đăng nhập AWS Cognito” để bắt đầu xác thực.](../../../images/5-Workshop/demo/frame-5.jpg)

*Hình 5.7.4 — Trong phiên AWS Cloud, chọn “Đăng nhập AWS Cognito” để bắt đầu xác thực.*

![Biểu mẫu đăng nhập Cognito. Thông tin tài khoản đã được che.](../../../images/5-Workshop/demo/cognito.jpg)

*Hình 5.7.5 — Biểu mẫu đăng nhập Cognito. Thông tin tài khoản đã được che.*

![Sau khi gửi ảnh, giữ nguyên tab để theo dõi trạng thái tác vụ. Mã tác vụ đã được che.](../../../images/5-Workshop/demo/aws-job.jpg)

*Hình 5.7.6 — Sau khi gửi ảnh, giữ nguyên tab để theo dõi trạng thái tác vụ. Mã tác vụ đã được che.*

Sau lần đọc đầu tiên, giao diện hỏi tiến độ khoảng năm giây một lần. Cửa sổ theo dõi có thể kéo dài tới 840 giây. Khi giao diện hết thời gian chờ, điều chắc chắn là quá trình quan sát đã kết thúc. Hãy kiểm tra riêng bản ghi và tác vụ ECS. Gửi mới có thể tiêu tốn thêm một lượt trong ngày.

## 5.7.4 Đọc các lớp kết quả {#part-5-7-4}

| Tệp hoặc lớp ảnh | Câu hỏi cần trả lời |
|---|---|
| `input_resized.png` | Hai lượt có cùng mốc địa hình và vùng đệm không? Căn chỉnh trước khi so từng pixel. |
| `mask_ids.png` | Mô hình gán lớp nào? Đọc mã số nguyên để đếm pixel. |
| `mask_color.png` và `overlay.png` | Biên dự đoán đi theo ranh giới thật hay bóng đổ? Thay độ trong suốt để xem cả hai lớp. |
| `confidence.npy` | Lớp đứng đầu nhận bao nhiêu xác suất sau hiệu chỉnh? |
| `entropy.npy` và `calibrated_entropy.npy` | Vùng nào có xác suất phân tán giữa các lớp? So hai bản đồ trước và sau hiệu chỉnh nhiệt độ. |
| `terrain_concern.npy` | Trọng số địa hình kết hợp với độ bất định đã hiệu chỉnh ra sao? Lớp minh họa này không chứng nhận an toàn tuyến đường. |

Mở ảnh chồng lớp, thay đổi độ phủ và chọn một ranh giới khó phân biệt. Đối chiếu với bản đồ độ tin cậy và entropy.

#### So sánh kết quả AWS và Local

![Giao diện AWS xác nhận 13/13 tệp. Chọn “Phân đoạn” để đối chiếu mặt nạ với ảnh gốc.](../../../images/5-Workshop/demo/aws-mask.jpg)

*Hình 5.7.7 — Giao diện AWS xác nhận 13/13 tệp. Chọn “Phân đoạn” để đối chiếu mặt nạ với ảnh gốc.*

![Trên AWS, kéo thanh chia ở lớp “Mức lưu ý” để đối chiếu vùng đá với ảnh gốc.](../../../images/5-Workshop/demo/frame-3.jpg)

*Hình 5.7.8 — Trên AWS, kéo thanh chia ở lớp “Mức lưu ý” để đối chiếu vùng đá với ảnh gốc.*

![Trên Local, đối chiếu lớp “Mức lưu ý” rồi mở thẻ “Đánh giá” để bắt đầu hiệu chỉnh.](../../../images/5-Workshop/demo/frame-8.jpg)

*Hình 5.7.9 — Trên Local, đối chiếu lớp “Mức lưu ý” rồi mở thẻ “Đánh giá” để bắt đầu hiệu chỉnh.*

Pixel có xác suất [0.50, 0.50, 0, 0] có entropy chuẩn hóa bằng 0,5. Pixel có xác suất [0.50, 0.25, 0.25, 0] có entropy bằng 0,75. Cả hai đều có cùng xác suất lớn nhất. Hãy xem những lớp nào cạnh tranh trước khi kết luận về vùng sáng trên bản đồ entropy.

### Thực hành · Tính lại điểm rà soát

Tại thư mục đã giải nén, mở mảng entropy chưa hiệu chỉnh. Khung 256 × 256 có 65.536 giá trị. Lấy 10% và làm tròn lên được 6.554 pixel. Phép tính sau giữ phần đệm và dùng ngưỡng trong cấu hình E1.

```python
import math
import numpy as np

h = np.load("entropy.npy", allow_pickle=False)
assert h.shape == (256, 256) and np.isfinite(h).all()
assert h.min() >= 0 and h.max() <= 1
k = math.ceil(0.1 * h.size)
score = np.sort(h.ravel())[-k:].mean(dtype=np.float64)
print(k, score, score >= 0.5229944672944172)
```

Đối chiếu điểm với `uncertainty_top10_mean_entropy` trong `result.json`. Sai số nhỏ có thể do độ chính xác số học. Nếu chênh lệch lớn, kiểm tra xem có dùng nhầm mảng đã hiệu chỉnh, ảnh PNG xem trước hay bộ kết quả của lượt khác không. Khi gần ngưỡng, hãy xem giá trị gốc trước khi kết luận cờ rà soát thay đổi.

## 5.7.5 Ghi lại hiệu chỉnh của người rà soát {#part-5-7-5}

Trên Local, chọn lớp đúng, sửa một vùng nhỏ và xác nhận. Xuất mặt nạ gốc, bản sửa và lịch sử trước khi tải lại trang. Kiểm tra hai mặt nạ chỉ khác nhau tại vùng đã sửa.

Ghi lý do ngắn, chẳng hạn “đường biên đi theo bóng đổ trên đá”. Nếu chưa đủ căn cứ, hãy giữ dự đoán và ghi nhận điểm còn tranh luận. Nhãn do người rà soát sửa cần được kiểm tra độc lập trước khi dùng làm nhãn chuẩn. Lưu bản sửa bên ngoài gói 13 tệp gốc.

Bài kiểm tra Local tùy chọn dưới đây dùng hai ảnh mã lớp một kênh đã căn chỉnh. Phép kiểm tra báo lỗi nếu pixel thay đổi nằm ngoài hình chữ nhật đã ghi. Đặt tọa độ đúng vùng bạn vừa sửa trước khi chạy.

```python
from PIL import Image
import numpy as np

before = np.asarray(Image.open("mask_ids.png"))
after = np.asarray(Image.open("corrected_ids.png"))
assert before.ndim == 2 and before.shape == after.shape
x0, y0, x1, y1 = 40, 60, 80, 90
changed = before != after
outside = changed.copy()
outside[y0:y1, x0:x1] = False
assert changed.any() and not outside.any()
print(int(changed.sum()))
```

## 5.7.6 Ca kiểm thử và bằng chứng {#part-5-7-6}

Bảng tách quan sát đã lưu khỏi các bài cần thực hiện. Dùng môi trường mô phỏng cho kịch bản hạn mức và lỗi. Với mỗi kết quả, ghi thời điểm và nơi lưu bằng chứng.

| Mã | Đầu vào và thao tác | Mong đợi | Bằng chứng hiện có | Trạng thái |
|---|---|---|---|---|
| TC01 | Chọn JPEG hợp lệ ở Local. | Xem trước đúng ảnh. | Ảnh chụp hiển thị Mars.jpg 1024 × 1024. | Đã quan sát |
| TC02 | Chọn tệp văn bản. | Không chạy AI. | Chưa có bản ghi. | Chờ thử |
| TC03 | Chọn ảnh lớn hơn 10 MiB. | Chặn tải lên. | Có giới hạn trong mã. | Chờ thử |
| TC04 | Gửi một ảnh E1.73. | Tác vụ đạt SUCCEEDED. | Log worker báo thành công. | Đã quan sát |
| TC05 | Đọc khi chưa đăng nhập. | Từ chối, không trả dữ liệu. | Chưa có phản hồi lưu lại. | Chờ thử |
| TC06 | Mô phỏng đã nhận 10 lượt rồi xin thêm. | 429, không tạo task. | Có quy tắc trong mã. | Chờ thử |
| TC07 | Sửa một vùng xác định. | Chỉ vùng đó đổi. | Cần so pixel. | Chờ thử |
| TC08 | Tải kết quả AWS. | Mở được ZIP có 13 tệp riêng biệt. | Danh sách E1.73. | Đã quan sát |
| TC09 | Đối chiếu ARN sau khi hoàn tất. | STOPPED và FINISHED. | Ảnh cluster rảnh chưa đủ. | Cần xác minh |
| TC10 | So mã băm của gói đã lưu. | Khớp 13 tệp. | E1.73 ghi nhận 13/13. | Đã quan sát |

Đối chiếu bộ AWS bên dưới gồm 4 ảnh đầu vào và phân vùng, 4 mảng NumPy, 4 ảnh xem trước và 1 JSON. Bản sửa thủ công được xuất riêng.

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

## 5.7.7 Tách riêng các khoảng thời gian {#part-5-7-7}

Dùng truy vấn ở 5.6 để đối chiếu mã tác vụ và thời gian với DynamoDB. E1.72 là lượt thử cũ, có mã riêng. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

| Khoảng thời gian | Cách tính | Ý nghĩa |
|---|---|---|
| Khởi động ECS | `startedAt − createdAt` | E1.72 mất 41,267 giây trước RUNNING. |
| Thời gian task chạy | `stoppedAt − startedAt` | E1.72 mất 31,679 giây gồm cả dừng. |
| Vòng đời task | `stoppedAt − createdAt` | Tổng cộng 72,946 giây với E1.72. |
| Người dùng chờ | Lúc xác minh xong trừ lúc nhấn chạy. | Gồm tải ảnh, tiếp nhận, hỏi tiến độ và nhận kết quả. |

Để so Local với AWS, dùng cùng mốc đầu và cuối, cùng mã băm ảnh và phiên bản mô hình. Tách lượt đầu khỏi các lượt tiếp theo, ghi phần cứng và số mẫu. Đoạn log E1.73 ở 5.6 dùng mốc khác với E1.72 nên chưa thể kết luận tốc độ đã cải thiện.

### So sánh thời gian mô hình và thời gian người dùng chờ

Tìm `model_load_seconds` và `single_warm_forward_and_postprocess_seconds` trong metadata kết quả nếu có. Trường đầu mô tả khởi tạo mô hình. Trong `predict.py`, đồng hồ của trường sau bắt đầu trước khi chuẩn bị ảnh và kết thúc sau khi tính các bản đồ dự đoán. Thời gian này chưa gồm tải ảnh lên từ trình duyệt hay tải ZIP về. Ghi rõ phạm vi từng khoảng khi lập bảng hiệu năng.

Nếu thời gian mô hình của hai lượt gần nhau nhưng một lượt khiến người dùng chờ lâu hơn, hãy xem khoảng từ lúc gửi đến khi task bắt đầu. Sau đó so khoảng từ lúc worker báo thành công đến lần trình duyệt đọc được kết quả. Hai kiểm tra này giúp phân biệt chậm khởi động với chậm phát hiện kết quả đã có.

## 5.7.8 Đánh giá chất lượng mô hình {#part-5-7-8}

Với một lớp, đếm số pixel dự đoán đúng (TP), số pixel bị gán nhầm vào lớp đó (FP) và số pixel thuộc lớp trong nhãn chuẩn nhưng bị bỏ sót (FN). Ví dụ có 80 TP, 10 FP và 20 FN, precision là 80/90, recall là 80/100 và IoU là 80/110. Tính IoU từng lớp rồi lấy trung bình các lớp hợp lệ theo quy trình đánh giá để có mIoU.

Thẻ mô hình E1 ghi mIoU trên tập validation là **0,831145** và trên tập `test_min3` trước đó là **0,769658**. Việc chọn mô hình dựa vào validation. Các kết quả này có trước quy trình kết hợp hiệu chỉnh xác suất và rà soát. Chưa có phép đo độc lập về mức cải thiện nhờ sửa tay.

E1 lấy trung bình 10% giá trị entropy chuẩn hóa chưa hiệu chỉnh cao nhất, kể cả phần đệm. Từ ngưỡng xấp xỉ 0,523 trở lên, ảnh được gắn cờ rà soát. Bản đồ hiệu chỉnh dùng nhiệt độ khoảng 2,135. Hướng đánh giá tiếp theo là đối chiếu cả ảnh có cờ lẫn không có cờ với nhãn độc lập, nhất là địa hình hiếm và vùng bóng đổ. Kiểm tra quyền sử dụng dữ liệu trước khi chia sẻ ảnh.

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)

---
title: "Giới thiệu"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Từ ảnh gốc đến quyết định hiệu chỉnh

1. Quan sát ảnh gốc và chọn một vùng khó phân biệt giữa đất, nền đá, cát và đá lớn. Đây là bốn lớp địa hình của bài toán AI4MARS.
2. Xem mặt nạ màu do SegFormer-B0 E1 tạo ra ở độ phân giải 256 × 256. Mỗi màu biểu thị một lớp. Dùng ảnh chồng lớp để kiểm tra ranh giới.
3. Đối chiếu vùng đã chọn với bản đồ entropy. Entropy cao cho biết mô hình phân vân giữa các lớp. Vẫn cần kiểm tra bằng mắt vì mô hình có thể tự tin nhưng dự đoán sai.
4. Trên bản Local, lưu phần sửa riêng để so sánh với dự đoán gốc. Điểm ưu tiên chỉ phục vụ việc chọn ảnh cần xem xét.

![Luồng tác vụ AWS](../../../images/2-Proposal/job-flow-vi.svg)

**Bài tập đọc sơ đồ.** Lần theo hai đường đi. Trình duyệt tải ảnh vào S3. API ghi trạng thái vào DynamoDB, Job Dispatcher gửi mã tác vụ qua SQS và khởi chạy worker Fargate. Khi so sánh các bước, dùng cùng một mã tác vụ đã ẩn danh.

**E1.73 On-demand** xử lý một ảnh mỗi lượt và một tác vụ tại một thời điểm. Cả môi trường dùng chung 10 lượt mỗi ngày, đặt lại lúc 00:00 giờ Việt Nam. Hệ thống tính lượt khi chấp nhận ảnh sau bước xác minh trên S3, kể cả khi suy luận sau đó thất bại. Ngân sách 12 phút bắt đầu trước lệnh `RunTask`. Nếu tác vụ vẫn chạy ở giây thứ 630, hệ thống yêu cầu dừng để dành thời gian kết thúc. Cần kiểm tra thời điểm dừng thực tế.

**Tài liệu nền E1.72**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)

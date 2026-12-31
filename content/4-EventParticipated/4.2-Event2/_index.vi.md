---
title: "Sự kiện 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Cloud Ops: Enterprise in Action

**12/12/2026 · Bắt đầu lúc 09:00 · Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh**

### Khi một bản cập nhật gặp lỗi

Qua phần chia sẻ của Khiem, Luc, Khang và Hao, em thử nhìn một lần phát hành từ vị trí của người trực vận hành. Nếu số lỗi tăng ngay sau khi bật tính năng mới, đội trực cần biết cách hạn chế ảnh hưởng trong lúc tìm nguyên nhân.

| Thời điểm | Việc cần chuẩn bị |
|---|---|
| Trước khi phát hành | Rà soát rủi ro từ thư viện phụ thuộc và kiểm tra giới hạn tài nguyên. |
| Khi mở tính năng | Dùng cờ tính năng để kiểm soát phạm vi áp dụng và theo dõi lỗi phát sinh. |
| Khi cần khôi phục | Làm theo quy trình đã diễn tập, xác nhận dịch vụ hoạt động trở lại rồi mới chọn bước phù hợp để tự động hóa. |

### Từ sơ đồ mạng đến tình huống mất kết nối

VPC Peering giúp em hình dung một đường kết nối trực tiếp giữa hai VPC. Khi số VPC tăng, việc theo dõi từng cặp kết nối trở nên phức tạp. AWS Transit Gateway cho phép quản lý các kết nối qua một đầu mối. Phần thảo luận về sự cố tại một Availability Zone gợi thêm một câu hỏi khi đọc sơ đồ mạng. Nếu một vùng khả dụng ngừng hoạt động, đường đi nào của dữ liệu vẫn còn dùng được?

### Áp dụng vào hàng đợi xử lý ảnh

Với MarsTriage AI, em sẽ kiểm tra cùng một mã tác vụ ở hai nơi. Nhật ký CloudWatch cho biết worker đã chạy đến bước nào, còn bản ghi DynamoDB cho biết trạng thái mà giao diện có thể hiển thị. Nếu hàng đợi SQS trống, em vẫn cần đối chiếu kết quả trên S3 trước khi kết luận ảnh đã được xử lý thành công.

![Năm thành viên chụp ảnh tại Cloud Ops](../../../images/4-EventParticipated/cloudops-group.png)

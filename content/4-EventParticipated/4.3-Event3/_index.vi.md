---
title: "Sự kiện 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# The Software Factory: What It Means for the Next Generation

**19/12/2026 · 09:00–12:00 · Văn phòng AWS, Bitexco Financial Tower, TP. Hồ Chí Minh**

### Từ yêu cầu đến bản phát hành

Tại workshop do DurrowJones và AWS FCAJ tổ chức, Anurag (Anu) Chawla, CEO của DurrowJones, và Nguyen Hoai Nhan, AI Engineering Lead, giới thiệu mô hình *software factory*. Em hình dung mô hình này qua hành trình của một thay đổi nhỏ trong ứng dụng.

1. **Giao việc.** Kỹ sư mô tả hành vi mong muốn, chọn phần mã liên quan và xác định phạm vi agent được phép sửa.
2. **Phối hợp.** Khi nhiều agent cùng tham gia, mỗi bước cần chuyển cho bước sau cả kết quả và những giả định đã dùng.
3. **Kiểm chứng.** Người duyệt đọc thay đổi, xem kết quả kiểm thử và cân nhắc chi phí bảo trì trước khi cho phép phát hành.
4. **Theo dõi.** Phản hồi sau triển khai giúp nhóm phát hiện những tình huống còn thiếu trong bộ kiểm thử.

### Một tiêu chí cụ thể cho MarsTriage AI

Giả sử em nhờ agent sửa cách hiển thị trạng thái xử lý ảnh. Em sẽ đưa ra hai trường hợp để kiểm tra. Khi worker còn chạy, giao diện cần cho người dùng biết họ đang chờ kết quả. Khi worker dừng trước khi ghi đủ tệp, giao diện cần tránh báo hoàn tất.

Viết được hai trường hợp này buộc em phải hiểu mối liên hệ giữa worker, dữ liệu lưu trữ và giao diện. Đó cũng là kỹ năng em muốn rèn thêm khi dùng AI để viết mã.

![Workshop The Software Factory](../../../images/4-EventParticipated/event-3.png)

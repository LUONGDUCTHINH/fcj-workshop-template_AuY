---
title: "Nhật ký công việc tuần 11"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian:** 21/12/2026 – 25/12/2026

**Trạng thái:** Công việc và kết quả dự kiến, chưa xác nhận hoàn thành.

### Mục tiêu tuần 11:

- Tìm hiểu cách E1 lưu dữ liệu đánh giá và kiểm tra ảnh đầu vào.
- Chuẩn bị kịch bản thử trên máy cá nhân trước khi xem xét tích hợp AWS.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Hạ tầng E1** <br> Đọc cấu hình Terraform để xác định tài nguyên dành riêng cho E1 và vai trò IAM dùng để truy cập dữ liệu đánh giá. | 21/12/2026 | Dự kiến: 21/12/2026 | [PR #11](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/11) |
| 3 | **Dữ liệu đánh giá** <br> Phác thảo cách liên kết ảnh đầu vào, dự đoán gốc và bản sửa của người đánh giá theo mã tác vụ. | 22/12/2026 | Dự kiến: 22/12/2026 | [PR #11](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/11) |
| 4 | **Kiểm tra ảnh đầu vào** <br> Đọc quy tắc kiểm tra PNG và chuẩn bị hai trường hợp thử với một ảnh hợp lệ và một tệp hỏng. | 23/12/2026 | Dự kiến: 23/12/2026 | [PR #12](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/12) |
| 5 | **Đóng gói Lambda** <br> Tìm hiểu cách cố định phiên bản thư viện và kiểm tra gói Lambda cho môi trường ARM64. | 24/12/2026 | Dự kiến: 24/12/2026 | [PR #13](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/13) |
| 6 | **Kịch bản demo** <br> Lập danh sách các bước cần trình diễn trên máy cá nhân, từ chọn ảnh đến sửa một vùng và xuất kết quả. Ghi riêng các bước cần quyền AWS. | 25/12/2026 | Dự kiến: 25/12/2026 | [PR #13](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/13) |

### Kết quả đạt được tuần 11 (dự kiến):

Tôi dự kiến chuẩn bị một bộ ảnh thử, sơ đồ liên kết các tệp kết quả và danh sách kiểm tra cho buổi demo. Tiêu chí quan trọng nhất là người đánh giá có thể sửa một vùng mà vẫn giữ được dự đoán ban đầu.

### Đọc thêm

- [MARSTRIAGE-AI](https://github.com/LUONGDUCTHINH/marstriage-ai/)

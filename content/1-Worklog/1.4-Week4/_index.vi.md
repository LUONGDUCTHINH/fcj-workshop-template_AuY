---
title: "Nhật ký công việc tuần 4"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Thời gian:** 02/11/2026 – 06/11/2026

### Mục tiêu tuần 4:

- Xác định phạm vi dự án và hiểu mục tiêu nghiên cứu.
- Liên hệ khả năng tái lập dữ liệu và tổ chức kho mã nguồn với việc triển khai đám mây sau này.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **State và cấu hình Terraform:** <br>&emsp; - Ôn tập state, variable và output trong Terraform <br>&emsp; - xem xét cách tách cấu hình phát triển khỏi mã nguồn | 02/11/2026 | 02/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) |
| 3 | **Phạm vi và kiến trúc dự án:** <br>&emsp; - Lập kế hoạch dự án xoay quanh phân đoạn địa hình, độ bất định và đánh giá của con người <br>&emsp; - thảo luận trách nhiệm của từng dịch vụ | 03/11/2026 | 03/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 4 | **Nền tảng dự án và AI4MARS:** <br>&emsp; - Xem xét các commit ngày 11/11 về khởi tạo dự án và trình nạp dữ liệu AI4MARS được cố định phiên bản | 04/11/2026 | 04/11/2026 | [Khởi tạo dự án](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/69ead1b7dcf894f88905be07dfef9cfc7c76af81) <br> [Trình nạp AI4MARS cố định phiên bản](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab) |
| 5 | **Lớp địa hình và dữ liệu:** <br>&emsp; - Tìm hiểu bốn lớp địa hình, ảnh đầu vào và tầm quan trọng của việc sử dụng phiên bản dữ liệu nhất quán | 05/11/2026 | 05/11/2026 | [Trình nạp AI4MARS cố định phiên bản](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab) <br> [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **Kho mã nguồn và yêu cầu:** <br>&emsp; - Xem xét cấu trúc kho mã nguồn, xác định các yêu cầu ban đầu về hạ tầng, mô hình và API | 06/11/2026 | 06/11/2026 | [Video 3](https://youtu.be/OGYEXGy8ca4) <br> [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Kết quả đạt được tuần 4:

Với AI4MARS, tôi nhận ra cần giữ liên kết giữa ảnh gốc và mặt nạ nhãn. Nếu lưu trên S3, tôi sẽ dùng cùng mã ảnh để tìm lại đúng cặp dữ liệu.

- Nhóm đã khởi tạo dự án trên GitHub và bổ sung trình nạp dữ liệu AI4MARS được cố định phiên bản vào ngày 11/11.
- Hiểu sự khác biệt giữa ảnh đầu vào, mặt nạ phân đoạn và siêu dữ liệu mô hình.
- Liên hệ khả năng tái lập và quản lý cấu hình với kiến trúc đám mây đề xuất.

### Video học tập

**Complete Terraform Course — From Beginner to Pro (DevOps Directive)** — State, variable và output.

{{< youtube 7xngnjfIlK4 >}}

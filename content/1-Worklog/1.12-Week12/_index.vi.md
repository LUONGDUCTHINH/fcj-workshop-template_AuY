---
title: "Nhật ký công việc tuần 12"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Thời gian:** 28/12/2026 – 31/12/2026

**Trạng thái:** Đã tích hợp mã nguồn và xác minh kết quả E1.72 và E1.73 On-demand ngày 30/12. Dự kiến bàn giao ngày 31/12.

### Mục tiêu tuần 12:

- Theo dõi quy trình phân tích ảnh và hiệu chỉnh kết quả trên máy cá nhân.
- Theo dõi một lượt On-demand từ lúc đăng nhập đến khi xác minh kết quả và kiểm tra trạng thái ECS.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Đánh giá thủ công** <br> Nhóm hoàn thiện ứng dụng E1 chạy cục bộ. Người dùng có thể đối chiếu ảnh với mặt nạ phân vùng, sửa một vùng và xuất cả bản gốc, bản sửa cùng lịch sử đánh giá. | 28/12/2026 | 28/12/2026 | [PR #15](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/15) |
| 3 | **Phân tích trên CPU** <br> Nhóm bổ sung chức năng xem trước ảnh trên localhost và chạy mô hình bằng CPU. Giao diện demo phân biệt chế độ cục bộ với luồng AWS có điều kiện truy cập. | 29/12/2026 | 29/12/2026 | [PR #16](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/16) |
| 4 | **Tích hợp giao diện AWS** <br> Nhóm tích hợp mã đăng nhập Cognito, luồng suy luận qua Fargate và chức năng xem kết quả ngay trong tab hiện tại. Phiên E1.72 tại Sydney hoàn tất sau một lần thử. Cả 13 tệp khớp SHA-256. Với E1.73 On-demand, nhóm kiểm tra một tác vụ mới và xác minh đủ 13 tệp. | 30/12/2026 | 30/12/2026 | [PR #17](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/17) · [Workshop 5.7](../../5-workshop/5.7-system-integration-and-testing/) |
| 5 | **Bàn giao demo** <br> Dự kiến tổng hợp hướng dẫn khởi chạy, tệp kết quả mẫu và các bước còn cần xác minh trên AWS trước khi bàn giao. | 31/12/2026 | Dự kiến: 31/12/2026 | [PR #17](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/17) |

### Kết quả đạt được tuần 12:

Qua phiên bản E1, tôi hiểu vì sao cần lưu riêng mặt nạ gốc và bản hiệu chỉnh. Khi xem lại một vùng địa hình, người đánh giá có thể xác định phần nào do mô hình dự đoán và phần nào do con người sửa.

**E1.72** · Tác vụ ECS mất **72,946 giây** từ khi tạo đến khi dừng, trong đó **31,679 giây** từ khi bắt đầu chạy đến khi dừng. Tôi học cách phân biệt thời gian tồn tại của tác vụ với thời gian chạy mô hình và cách kiểm tra tính toàn vẹn của từng tệp trước khi bàn giao.

Ngày 30/12/2026, tác vụ **E1.73 On-demand** tại Sydney đạt trạng thái `SUCCEEDED`. Cả 13 tệp trong `E1.73-results.zip` khớp SHA-256 trong `completed.json`. Tôi học cách phân biệt hạn mức 10 lượt chung mỗi ngày với thời hạn xử lý 12 phút của từng lượt. Kết quả có thể xuất hiện trước khi Fargate dừng. Dispatcher chỉ chuyển trạng thái điều phối sang `FINISHED` sau khi xác nhận đúng tác vụ ECS đã `STOPPED`.

### Đọc thêm

- [MARSTRIAGE-AI](https://github.com/LUONGDUCTHINH/marstriage-ai/)

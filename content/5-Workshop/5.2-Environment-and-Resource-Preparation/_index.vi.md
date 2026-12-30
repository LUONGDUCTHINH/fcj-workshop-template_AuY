---
title: "Chuẩn bị môi trường và tài nguyên"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Chuẩn bị máy

1. Mở Terminal tại thư mục dự án. Commit `27c7a0f` là mốc E1.72. Bản E1.73 cần thêm `services/research_v1/ondemand/` và `frontend/e1-offline/cloud/demand.js`.
2. Trên máy Mac đã chuẩn bị, kiểm tra môi trường Python và thư mục mô hình riêng. Bản sao Git mới không chứa trọng số mô hình.
3. Các lệnh sau dành cho Local. Lệnh cuối khởi chạy phiên bản cũ và chỉ dùng khi cổng 5173 trống. Nếu On-demand đang mở, dùng ngay tab đó.

```sh
git rev-parse --short HEAD
.venv/bin/python --version
ls -d artifacts/docker-build-e1-rc5/bundle
.venv/bin/python -I -B frontend/e1-offline/dual/app.py --open
```

Giữ Terminal mở. Tại [localhost:5173](http://localhost:5173/), chọn **Local**. Nếu thiếu mô hình, mở tệp HTML của gói demo ngoại tuyến do nhóm cung cấp và dùng dữ liệu tổng hợp có sẵn. Gói này không chạy suy luận mới.

**E1.73 trên máy đã cấu hình.** Kiểm tra nhãn **AWS Cloud · On-demand** tại localhost:5173. Bộ khởi chạy dùng `app.serve(demand=True)` với cấu hình riêng đã xác minh. Nếu thấy HOLD, bạn đang ở chế độ cũ. Các lệnh kiểm tra bên dưới không bật AWS.

### 2. Chuẩn bị phần AWS

1. Đối chiếu khu vực Sydney (`ap-southeast-2`), môi trường E1 và vai trò được cấp. Tách quyền chạy Lambda, quyền khởi động tác vụ ECS và quyền đọc dữ liệu của worker.
2. Đối chiếu Terraform 1.17.2, AWS provider 6.73.0 và tệp khóa. Kiểm tra gói API, Dispatcher và Observer theo `services/research_v1/ondemand/package.py`.
3. Chạy hai phép kiểm tra ngoại tuyến sau từ gốc dự án. Nếu thiếu gói hoặc provider, ghi lại thành phần thiếu và đọc cấu hình ở các mục tiếp theo.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

**Kết quả mong đợi:** các kiểm tra cấu hình và kế hoạch giả lập hoàn tất mà không truy cập trạng thái AWS thật. Chúng không cấp quyền chạy tác vụ.

![Giao diện chọn ảnh trên máy cá nhân](../../../images/5-Workshop/local-dashboard.png)

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)

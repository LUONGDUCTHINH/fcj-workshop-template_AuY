---
title: "Chuẩn bị môi trường và tài nguyên"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

**Đi tới mục** [5.2.1](#part-5-2-1) · [5.2.2](#part-5-2-2) · [5.2.3](#part-5-2-3) · [5.2.4](#part-5-2-4) · [5.2.5](#part-5-2-5) · [5.2.6](#part-5-2-6) · [5.2.7](#part-5-2-7)

## 5.2.1 Chọn môi trường {#part-5-2-1}

Để đọc mã nguồn, bạn cần Git và trình soạn thảo. Chạy suy luận Local cần môi trường Python đã chuẩn bị và bộ trọng số riêng. Để dựng lại container, cần thêm Docker hỗ trợ Linux ARM64 và các gói ngoại tuyến ở 5.5. Khi kiểm tra AWS, dùng hồ sơ truy cập được cấp. Kiến thức về HTTP, Python và IAM giúp bạn đọc nhật ký dễ hơn.

## 5.2.2 Cài đặt và kiểm tra công cụ {#part-5-2-2}

Trên macOS có Homebrew, cài các công cụ còn thiếu bằng `brew install git awscli python`. Cài Docker Desktop và khởi động Docker Engine. Chọn đúng bản Terraform dự án quy định. Trình khởi chạy Python phục vụ trực tiếp giao diện tĩnh. Chỉ cần Node.js nếu chạy một quy trình dựng riêng có yêu cầu.

```sh
git --version
python3 --version
docker version
terraform version
aws --version
```

## 5.2.3 Chuẩn bị mã nguồn {#part-5-2-3}

```sh
git clone https://github.com/LUONGDUCTHINH/marstriage-ai.git
cd marstriage-ai
git rev-parse --short HEAD
ls services/research_v1 frontend/e1-offline infra/aws-e1
```

Nếu đã có mã nguồn, dùng thư mục hiện tại. Đọc giao diện trong `frontend`, quy tắc tiếp nhận trong `ondemand`, worker trong `inference` và hạ tầng trong `infra`. Kiểm tra hai đường dẫn E1.73 bên dưới trước khi tiếp tục. Nếu chỉ có bản cũ, thực hiện các bài phù hợp với phiên bản đó.

## 5.2.4 Xác nhận tài khoản và khu vực {#part-5-2-4}

```sh
export AWS_REGION=ap-southeast-2
aws configure list
aws sts get-caller-identity --query Arn
```

Đối chiếu hồ sơ đang dùng với tài khoản phát triển được cấp, giữ thông tin này ở máy cá nhân. Tài nguyên E1 trong bài nằm ở Sydney. Nếu không thấy bảng dữ liệu, kiểm tra hồ sơ và khu vực trước khi yêu cầu thêm quyền. Dùng vai trò chỉ đọc khi quan sát.

**Chuẩn bị phiếu ghi nhận.** Dùng một dòng riêng cho từng môi trường. Giữ mã tài khoản trong ghi chú cá nhân và thay bằng bí danh khi chia sẻ. Kiểm tra phiên bản trước khi sao chép cấu hình giữa các máy.

| Trường | Máy cá nhân | AWS On-demand |
|---|---|---|
| Phiên bản | Commit Git và phiên bản bundle | Gói API và phiên bản ECS |
| Đầu vào | Dung lượng, kích thước và mã băm | Cùng mã băm và thêm phiên bản S3 |
| Đầu ra | Mặt nạ gốc và lịch sử sửa | Trạng thái, ZIP và bản kê |
| Hoàn tất | Đã xuất trước khi đóng | Đã kiểm tra kết quả và trạng thái dừng |

Nếu dòng lệnh hiển thị vai trò khác với Console, đối chiếu hồ sơ từng công cụ đang dùng. Đổi khu vực trên Console không tự đổi khu vực trong cửa sổ dòng lệnh đang chạy. Kiểm tra lại danh tính ngay tại Terminal sẽ dùng để thực hiện lệnh chỉ đọc.

## 5.2.5 Đọc kế hoạch Terraform {#part-5-2-5}

Terraform mô tả tài nguyên bằng các tệp có quản lý phiên bản. `init` chuẩn bị provider và backend, `validate` kiểm tra cấu hình, `plan` dự kiến thay đổi so với trạng thái đã lưu. Người vận hành dùng `apply` cho kế hoạch đã duyệt. Kiểm tra riêng cấu hình gốc, tích hợp và kích hoạt. API có thể tồn tại khi On-demand đang tắt. Sau triển khai, đối chiếu các route, hàng đợi và phiên bản tác vụ với kế hoạch.

1. Đối chiếu khu vực Sydney (`ap-southeast-2`), môi trường E1 và vai trò được cấp. Tách quyền chạy Lambda, quyền khởi động tác vụ ECS và quyền đọc dữ liệu của worker.
2. Đối chiếu Terraform 1.17.2, AWS provider 6.73.0 và tệp khóa. Kiểm tra gói API, Dispatcher và Observer theo `services/research_v1/ondemand/package.py`.
3. Chạy hai phép kiểm tra ngoại tuyến sau từ gốc dự án. Nếu thiếu gói hoặc provider, ghi lại thành phần thiếu và đọc cấu hình ở các mục tiếp theo.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

**Kết quả mong đợi:** các kiểm tra cấu hình và kế hoạch giả lập hoàn tất mà không truy cập trạng thái AWS thật. Chúng không cấp quyền chạy tác vụ.

## 5.2.6 Chạy Local {#part-5-2-6}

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

**E1.73 trên máy đã cấu hình.** Kiểm tra nhãn **AWS Cloud · On-demand** tại localhost:5173. Bộ khởi chạy dùng `app.serve(demand=True)` với cấu hình riêng đã xác minh. Nếu thấy HOLD, bạn đang ở chế độ cũ. Các lệnh kiểm tra ở mục 5.2.5 không bật AWS.

![Giao diện chọn ảnh trên máy cá nhân](../../../images/5-Workshop/local-dashboard.png)

## 5.2.7 Xử lý lỗi khởi động {#part-5-2-7}

| Hiện tượng | Kiểm tra đầu tiên |
|---|---|
| Lỗi import | Chạy `.venv/bin/python -m pip check` và đối chiếu môi trường với bản phát hành. |
| Thiếu mô hình | Kiểm tra đường dẫn bundle từ thư mục gốc. Dùng ví dụ có sẵn nếu thiếu trọng số. |
| Cổng đang bận | Dùng tab đã mở hoặc đóng tiến trình Local trước đó của bạn. |
| Chỉ thấy Docker client | Mở Docker Desktop và kiểm tra phần Server của `docker version`. |

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)

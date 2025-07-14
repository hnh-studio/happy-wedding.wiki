# MinIO Bucket Usage

## 🎯 Mục tiêu

Tài liệu này mô tả cách sử dụng dịch vụ **MinIO** trong hệ thống **Happy Wedding** để lưu trữ và truy xuất ảnh cưới, nhạc nền và template thiệp cưới.

---

## 📦 MinIO là gì?

MinIO là một hệ thống object storage tương thích với Amazon S3, có thể tự host và rất phù hợp để lưu trữ dữ liệu phi cấu trúc như hình ảnh, video, file nhạc.

* Giao tiếp qua HTTP/HTTPS
* Hỗ trợ S3 API chuẩn
* Có thể chạy bằng Docker hoặc trong MicroK8s
* Dễ tích hợp với frontend/backend qua URL hoặc signed URL

---

## 🗂️ Cấu trúc bucket đề xuất

| Bucket Name      | Mô tả                               |
| ---------------- | ----------------------------------- |
| `wedding-photos` | Lưu ảnh cưới upload từ người dùng   |
| `music`          | Nhạc nền thiệp cưới                 |
| `templates`      | Template HTML, ảnh demo thiệp cưới  |
| `guest-uploads`  | File Excel chứa danh sách khách mời |

> ✅ Mỗi bucket có thể đặt quyền public/private độc lập tùy nhu cầu

---

## ⚙️ Cấu hình kết nối

Backend sử dụng thư viện S3 client tương ứng với ngôn ngữ lập trình:

### Ví dụ với Spring Boot:

```yaml
s3:
  endpoint: http://minio:9000
  accessKey: minio
  secretKey: minio123
  bucket:
    photo: wedding-photos
    music: music
    template: templates
```

> Hoặc dùng `spring-cloud-starter-aws` (override endpoint)

---

## 🧪 Thao tác cơ bản

### Upload ảnh:

```http
PUT /wedding-photos/<user-id>/photo1.jpg
Authorization: Bearer <token>
Content-Type: image/jpeg
Body: ...
```

### Download qua URL:

```http
GET https://<minio-domain>/wedding-photos/123/photo1.jpg
```

> Có thể dùng presigned URL để giới hạn thời gian truy cập

---

## 🔒 Bảo mật và phân quyền

* Người dùng chỉ truy cập ảnh của chính mình (user-id prefix)
* Có thể sử dụng presigned URL trong 15 phút để hạn chế quyền
* Backend là trung gian xử lý quyền truy cập, không expose MinIO trực tiếp cho client

---

## 📂 Quản lý file từ MinIO Console

* Truy cập: [http://localhost:9001/](http://localhost:9001)
* Đăng nhập: `minio / minio123`
* Cho phép upload/xoá file trực tiếp
* Có thể bật versioning nếu muốn hỗ trợ rollback file

---

## 🛠 Gợi ý khi triển khai thực tế

* Sử dụng tên file dạng UUID + timestamp để tránh trùng
* Cấu hình policy theo bucket hoặc prefix
* Dọn rác định kỳ bằng cron job xóa ảnh không dùng nữa
* Gắn CDN (Cloudflare, BunnyCDN) nếu phục vụ nhiều lượt truy cập

---

## 🧭 Tổng kết

MinIO là thành phần quan trọng để lưu trữ nội dung tĩnh như ảnh cưới và nhạc nền trong Happy Wedding. Việc tổ chức bucket hợp lý, kết nối an toàn và bảo vệ truy cập giúp đảm bảo hiệu suất và bảo mật lâu dài.
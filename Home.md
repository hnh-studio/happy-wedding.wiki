## 🏠 Tổng quan dự án Happy Wedding

### 💍 Giới thiệu

**Happy Wedding** là nền tảng tạo thiệp cưới trực tuyến, cho phép người dùng dễ dàng:

* Upload bộ sưu tập ảnh cưới
* Chọn hiệu ứng và template có sẵn
* Tùy chọn nhạc nền
* Tạo và chia sẻ thiệp mời qua Email hoặc Zalo
* Quản lý danh sách khách mời từ file Excel

Mục tiêu: xây dựng một hệ thống hiện đại, dễ dùng, thân thiện với cả cặp đôi và người nhận thiệp, đồng thời có kiến trúc mở rộng dễ bảo trì và phát triển thêm tính năng mới.

---

### 🧱 Kiến trúc hệ thống

* **Frontend**: React + TypeScript
* **Backend**: Spring Boot / Rust Axum (tuỳ chọn)
* **Database**: MySQL
* **Storage**: MinIO (thay thế S3)
* **Deploy**: MicroK8s trên Ubuntu VPS
* **CI/CD**: GitHub Actions (triển khai từng môi trường: dev, staging, prod)

---

### 🔧 Tính năng chính

* Đăng ký/Đăng nhập
* Nạp tiền qua ví điện tử (Momo, ZaloPay...)
* Upload ảnh cưới
* Chọn hiệu ứng, template, nhạc nền
* Tạo thiệp và xuất bản qua URL + QR code
* Gửi Email/Zalo cho khách mời từ Excel
* Thống kê lượt mở, phản hồi

---

### ⚙️ Công nghệ sử dụng

| Thành phần       | Công nghệ đề xuất          |
| ---------------- | -------------------------- |
| Frontend         | React + Tailwind + Vite    |
| Backend          | Spring Boot hoặc Rust Axum |
| DB               | MySQL                      |
| Object Storage   | MinIO                      |
| Auth             | JWT, OAuth2 (Google, FB)   |
| Mail             | SMTP / SendGrid            |
| Zalo Integration | Zalo Official Account API  |
| CI/CD            | GitHub Actions             |
| Orchestration    | MicroK8s + Ingress         |

---

### 📚 Hướng dẫn sử dụng Wiki

- [System Architecture](https://github.com/hnh-studio/happy-wedding/wiki/System-Architecture)
- [Local Development Setup](https://github.com/hnh-studio/happy-wedding/wiki/Local-Development-Setup)
- [MinIO & Image Storage](https://github.com/hnh-studio/happy-wedding/wiki/MinIO-Storage)
- [Email and Zalo Integration](https://github.com/hnh-studio/happy-wedding/wiki/Email-Zalo-Sending)
- [Deployment with MicroK8s](https://github.com/hnh-studio/happy-wedding/wiki/Deployment-with-MicroK8s)

---

# Local Development Setup

## 🎯 Mục tiêu

Hướng dẫn chi tiết cách thiết lập môi trường phát triển **Happy Wedding** trên máy cá nhân sử dụng Docker và Docker Compose.

---

## ✅ Yêu cầu hệ thống

| Thành phần                             | Phiên bản khuyến nghị      |
| -------------------------------------- | -------------------------- |
| Hệ điều hành                           | Ubuntu 22.04 / macOS / WSL |
| Docker                                 | ≥ 24.0.0                   |
| Docker Compose                         | ≥ 2.20.0                   |
| Git                                    | ≥ 2.30                     |
| Node.js (nếu chạy frontend dev server) | ≥ 18.x                     |

---

## 📦 Cấu trúc thư mục repo

```
happy-wedding/
├── backend/
├── frontend/
├── docker-compose.yml
├── .env.example
└── k8s/ (dành cho deploy MicroK8s)
```

---

## ⚙️ Các dịch vụ chạy local

| Tên dịch vụ   | Cổng mặc định | Vai trò                         |
| ------------- | ------------- | ------------------------------- |
| frontend      | 3000          | React SPA (via Vite hoặc NGINX) |
| backend       | 8080          | REST API (Spring Boot / Axum)   |
| mysql         | 3306          | Cơ sở dữ liệu                   |
| minio         | 9000 (UI)     | Lưu ảnh, nhạc (S3 compatible)   |
| minio console | 9001          | Giao diện quản lý MinIO         |

---

## 🚀 Các bước khởi động

### 1. Clone repository

```bash
git clone https://github.com/your-username/happy-wedding.git
cd happy-wedding
```

### 2. Tạo file `.env`

```bash
cp .env.example .env
```

> Sửa các giá trị trong `.env` nếu cần, ví dụ DB password, MinIO credentials.

### 3. Khởi động toàn bộ hệ thống

```bash
docker-compose up --build -d
```

### 4. Truy cập giao diện

* Frontend: [http://localhost:3000/](http://localhost:3000)
* Backend API: [http://localhost:8080/api/health](http://localhost:8080/api/health)
* MinIO Console: [http://localhost:9001/](http://localhost:9001)

---

## 🔐 Tài khoản mặc định (dev)

| Dịch vụ | Tài khoản / Password |
| ------- | -------------------- |
| MySQL   | root / mysql         |
| MinIO   | minio / minio123     |

> Có thể thay đổi trong `.env`

---

## 🧪 Kiểm tra hoạt động

* Kiểm tra container:

```bash
docker ps
```

* Kiểm tra logs backend:

```bash
docker logs happy-wedding-backend
```

* Truy cập MinIO UI, thử upload file ảnh

---

## 🧹 Dọn dẹp khi cần

```bash
docker-compose down -v
```

> Lưu ý: `-v` sẽ xoá volume bao gồm data MySQL/MinIO

---

## ✅ Gợi ý phát triển song song

* Sử dụng `docker-compose.override.yml` để map `frontend/src` hoặc `backend/src` vào container → hot reload
* Cài `nodemon` hoặc Spring Dev Tools để tự reload khi thay đổi mã nguồn
* Mount thư mục local vào container để code linh hoạt hơn

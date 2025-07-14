# API Documentation

## 🎯 Mục tiêu

Tài liệu mô tả chi tiết các REST API chính trong hệ thống **Happy Wedding**, dùng cho frontend hoặc tích hợp bên ngoài.

---

## 🔐 Xác thực (Authentication)

* Sử dụng JWT (Bearer Token)
* Đăng ký và đăng nhập trả về token
* Gắn token ở header:

```
Authorization: Bearer <token>
```

---

## 📦 Nhóm API chính

### 1. 🧑‍💼 Auth

#### `POST /api/auth/register`

Đăng ký tài khoản

```json
{
  "email": "user@example.com",
  "password": "string",
  "full_name": "string"
}
```

#### `POST /api/auth/login`

Đăng nhập

```json
{
  "email": "user@example.com",
  "password": "string"
}
```

---

### 2. 📋 Invitation (Thiệp cưới)

#### `GET /api/invitations`

Lấy danh sách thiệp cưới của người dùng hiện tại

#### `POST /api/invitations`

Tạo thiệp cưới mới

```json
{
  "title": "Lễ cưới ABC",
  "template_id": 1,
  "music_url": "https://...",
  "cover_photo_url": "https://..."
}
```

#### `GET /api/invitations/{id}`

Chi tiết thiệp cưới

#### `PUT /api/invitations/{id}`

Cập nhật thiệp cưới

#### `DELETE /api/invitations/{id}`

Xoá thiệp cưới

---

### 3. 🖼 Ảnh & Nhạc

#### `POST /api/photos/upload`

Upload ảnh cưới (multipart/form-data)

* Trả về URL ảnh

#### `GET /api/photos/{invitationId}`

Lấy danh sách ảnh cho thiệp

#### `POST /api/music/upload`

Upload file nhạc nền (multipart/form-data)

---

### 4. 🧾 Guest (Khách mời)

#### `POST /api/guests/import`

Import file Excel chứa danh sách khách mời (multipart)

#### `GET /api/invitations/{id}/guests`

Lấy danh sách khách mời theo thiệp cưới

#### `POST /api/guests/{id}/send`

Gửi thiệp (qua email/Zalo)

```json
{
  "method": "email"
}
```

---

### 5. 🖼 Templates

#### `GET /api/templates`

Lấy danh sách mẫu thiệp (free & premium)

---

### 6. 💰 Nạp tiền / Giao dịch

#### `POST /api/transactions/deposit`

Nạp tiền

```json
{
  "amount": 100000,
  "description": "Nạp tiền tạo thiệp premium"
}
```

#### `GET /api/transactions`

Lịch sử giao dịch của người dùng

---

## ⚠️ Error Format

```json
{
  "error": "Invalid token",
  "status": 401,
  "timestamp": "2025-07-14T12:00:00Z"
}
```

---

## 📘 Gợi ý mở rộng

* OpenAPI Spec (Swagger): `/api/docs`
* Hỗ trợ gửi Zalo từ worker async
* Chia route theo prefix: `/api/public`, `/api/user`, `/api/admin`

---

## 📌 Tổng kết

API Happy Wedding được tổ chức rõ ràng, bảo mật bằng JWT, hỗ trợ các chức năng quan trọng như tạo thiệp, upload ảnh, gửi email/Zalo, và quản lý giao dịch. Các API dễ tích hợp frontend SPA hoặc mobile app.

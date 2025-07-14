# Database Design

## 🎯 Mục tiêu

Tài liệu này mô tả thiết kế cơ sở dữ liệu của hệ thống **Happy Wedding**, bao gồm các bảng chính, mối quan hệ giữa chúng và vai trò của từng bảng.

---

## 🧱 Kiến trúc tổng thể

* Hệ quản trị CSDL: **MySQL 8+**
* Quy ước: sử dụng `snake_case`, `id` kiểu `BIGINT`, ngày giờ dùng `DATETIME`
* Toàn bộ bảng dùng charset `utf8mb4` và collation `utf8mb4_unicode_ci`

---

## 📊 Các bảng chính

### 1. `users`

Lưu thông tin tài khoản người dùng hệ thống (cặp đôi).

```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(255),
  phone VARCHAR(20),
  avatar_url TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

### 2. `invitations`

Thông tin mỗi thiệp mời được tạo bởi người dùng.

```sql
CREATE TABLE invitations (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  title VARCHAR(255),
  slug VARCHAR(255) UNIQUE,
  template_id BIGINT,
  music_url TEXT,
  cover_photo_url TEXT,
  status ENUM('draft', 'published') DEFAULT 'draft',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

### 3. `photos`

Ảnh được upload để sử dụng trong thiệp cưới.

```sql
CREATE TABLE photos (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  invitation_id BIGINT,
  url TEXT NOT NULL,
  caption TEXT,
  sort_order INT DEFAULT 0,
  uploaded_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (invitation_id) REFERENCES invitations(id)
);
```

---

### 4. `guests`

Danh sách khách mời cho mỗi thiệp cưới.

```sql
CREATE TABLE guests (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  invitation_id BIGINT NOT NULL,
  full_name VARCHAR(255),
  email VARCHAR(255),
  phone VARCHAR(20),
  group_name VARCHAR(100),
  status ENUM('pending', 'accepted', 'declined') DEFAULT 'pending',
  sent_at DATETIME,
  responded_at DATETIME,
  FOREIGN KEY (invitation_id) REFERENCES invitations(id)
);
```

---

### 5. `templates`

Các mẫu thiệp cưới có sẵn để người dùng chọn.

```sql
CREATE TABLE templates (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(255),
  type ENUM('free', 'premium') DEFAULT 'free',
  preview_url TEXT,
  description TEXT,
  is_active BOOLEAN DEFAULT TRUE
);
```

---

### 6. `transactions`

Lưu lịch sử nạp tiền / thanh toán của người dùng.

```sql
CREATE TABLE transactions (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  type ENUM('deposit', 'payment') NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  description TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

### 7. `invitation_logs`

Ghi lại các hành động gửi email / Zalo thiệp mời.

```sql
CREATE TABLE invitation_logs (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  guest_id BIGINT NOT NULL,
  send_method ENUM('email', 'zalo'),
  status_code INT,
  message TEXT,
  sent_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (guest_id) REFERENCES guests(id)
);
```

---

## 🔗 Quan hệ giữa các bảng

* `users` (1) → (N) `invitations`
* `invitations` (1) → (N) `guests`, `photos`
* `users` (1) → (N) `transactions`
* `guests` (1) → (N) `invitation_logs`

---

## 🧠 Gợi ý mở rộng

* Thêm bảng `invitation_views` để thống kê số lượt xem theo IP hoặc user-agent
* Lưu `event timeline` cho từng thiệp bằng bảng `invitation_events`
* Hỗ trợ nhiều người đồng sở hữu thiệp bằng bảng `invitation_members`

---

## 📌 Tổng kết

Cơ sở dữ liệu của Happy Wedding được thiết kế đơn giản, dễ mở rộng, phù hợp để phục vụ cả user tạo thiệp và người nhận. Việc chuẩn hóa tên bảng, khóa ngoại và kiểu dữ liệu giúp hệ thống dễ bảo trì và scale sau này.

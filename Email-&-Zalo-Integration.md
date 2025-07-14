# Email & Zalo Integration

## 🎯 Mục tiêu

Tài liệu này mô tả chi tiết cách tích hợp gửi **thiệp mời đám cưới online** thông qua **Email** và **Zalo Official Account** trong hệ thống **Happy Wedding**.

---

## ✉️ Gửi Email mời

### 1. Giao thức

* Sử dụng SMTP hoặc các dịch vụ gửi email transactional:

  * Gmail SMTP (chỉ dùng cho demo)
  * Mailgun, SendGrid, Amazon SES (đề xuất cho production)

### 2. Nội dung email

* Subject: `[Tên thiệp] – Lời mời từ [Tên người dùng]`
* Body: HTML hoặc template từ hệ thống, có thể gồm:

  * Lời mời thân mật
  * Hình ảnh đại diện thiệp
  * Nút truy cập: `Xem Thiệp Mời` (link kèm `slug` hoặc mã hóa `guest_id`)

### 3. Mẫu cấu hình SMTP trong Spring Boot:

```properties
spring.mail.host=smtp.mailgun.org
spring.mail.port=587
spring.mail.username=postmaster@yourdomain.com
spring.mail.password=your_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

> Hoặc sử dụng JavaMailSender tùy biến để gửi template HTML với Thymeleaf hoặc Freemarker

---

## 📲 Gửi tin nhắn Zalo OA

### 1. Yêu cầu

* Đăng ký Zalo Official Account (OA)
* Lấy access token và App ID/Secret từ Zalo Developer
* Phân quyền gửi tin đến người dùng (user phải follow OA)

### 2. Giao tiếp

* Gửi tin qua REST API: `https://openapi.zalo.me/v3.0/oa/message`
* Cần:

  * `access_token`
  * `recipient_id` (Zalo user id – thường là số điện thoại đã được mapping)

### 3. Nội dung tin nhắn

* Kiểu tin: Text, Image + Link, Template Card
* Đề xuất dùng:

```json
{
  "recipient": {"user_id": "<zalo_id>"},
  "message": {
    "text": "Bạn nhận được lời mời đám cưới từ [Tên người gửi]! Xem thiệp tại: <link>"
  }
}
```

### 4. Hạn chế

* Zalo không cho phép gửi hàng loạt tới user chưa đăng ký OA
* Hạn mức gửi tin bị giới hạn theo loại OA (doanh nghiệp → nâng cấp để gửi không giới hạn)

---

## 📁 Upload danh sách khách mời

* Cho phép user upload file Excel (`.xlsx`) gồm:

  * Họ tên
  * Email
  * Số điện thoại
  * Nhóm (bạn bè, người thân...)
* Hệ thống sẽ:

  * Tự động parse và lưu vào bảng `guests`
  * Sinh `guest_id` và link xem riêng cho từng người

---

## 🔄 Luồng gửi tin mời

```mermaid
sequenceDiagram
    participant User
    participant System
    participant SMTP
    participant ZaloAPI

    User->>System: Upload danh sách khách
    System->>System: Parse và lưu DB
    loop mỗi khách
        System->>SMTP: Gửi email
        System->>ZaloAPI: Gửi tin nhắn OA
        System->>DB: Ghi log gửi (invitation_logs)
    end
```

---

## 📌 Tổng kết

Việc tích hợp Email và Zalo giúp thiệp mời đến đúng người, đúng lúc và tạo trải nghiệm hiện đại. Hệ thống cần kiểm soát chặt chẽ quyền gửi, xác thực OA và bảo vệ thông tin người nhận bằng cách mã hóa link và log toàn bộ lịch sử gửi.

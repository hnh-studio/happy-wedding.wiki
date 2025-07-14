<html><head></head><body><h1>System Architecture</h1>
<h2>🧭 Mục tiêu</h2>
<p>Tài liệu này mô tả kiến trúc tổng thể của hệ thống <strong>Happy Wedding</strong>, bao gồm các thành phần chính, cách giao tiếp giữa các thành phần, cơ sở hạ tầng triển khai, và định hướng mở rộng trong tương lai.</p>
<hr>
<h2>🧱 Kiến trúc tổng quan</h2>
<pre><code>[ Client ]
    ↓
[Frontend (React)]  ←→  [CDN]
    ↓ REST API / WebSocket
[Backend (Spring Boot / Rust)]
    ├── Auth Service
    ├── Invitation Service
    ├── Media Service (ảnh, nhạc)
    └── Notification Service (Email / Zalo)
    ↓
[MySQL]     [MinIO]     [Zalo API / SMTP]
</code></pre>
<hr>
<h2>🧩 Thành phần chính</h2>
<h3>1. <strong>Frontend</strong> (React + TypeScript)</h3>
<ul>
<li>
<p>Triển khai SPA (Single Page App)</p>
</li>
<li>
<p>Kết nối backend qua REST API / WebSocket</p>
</li>
<li>
<p>Chạy trên NGINX (Docker container)</p>
</li>
<li>
<p>Tích hợp Google Tag, Facebook Pixel nếu cần phân tích hành vi</p>
</li>
</ul>
<h3>2. <strong>Backend API</strong> (Spring Boot hoặc Rust Axum)</h3>
<ul>
<li>
<p>Cấu trúc microservice hoặc modular-monolith tùy theo giai đoạn</p>
</li>
<li>
<p>Gồm các module:</p>
<ul>
<li>
<p><code>auth-service</code>: đăng nhập, xác thực JWT</p>
</li>
<li>
<p><code>invitation-service</code>: tạo thiệp, xử lý template, sinh URL/QR</p>
</li>
<li>
<p><code>media-service</code>: upload ảnh, nhạc lên MinIO</p>
</li>
<li>
<p><code>notification-service</code>: gửi Email và Zalo</p>
</li>
</ul>
</li>
</ul>
<h3>3. <strong>Cơ sở dữ liệu</strong> – MySQL</h3>
<ul>
<li>
<p>Lưu trữ: user, thiệp mời, thông tin khách mời, template, transaction</p>
</li>
<li>
<p>Có thể sử dụng Flyway/Liquibase để quản lý migration</p>
</li>
</ul>
<h3>4. <strong>MinIO Object Storage</strong></h3>
<ul>
<li>
<p>Thay thế S3, dùng lưu ảnh cưới, nhạc nền, template tĩnh</p>
</li>
<li>
<p>Cấu hình bucket riêng: <code>wedding-photos</code>, <code>music</code>, <code>templates</code></p>
</li>
</ul>
<h3>5. <strong>Zalo API &amp; Email Gateway</strong></h3>
<ul>
<li>
<p>Gửi tin nhắn từ danh sách khách mời Excel</p>
</li>
<li>
<p>Gửi email qua SMTP (SendGrid / Mailgun / internal server)</p>
</li>
<li>
<p>Gửi Zalo Official Message qua Zalo OA API (requires token refresh)</p>
</li>
</ul>
<hr>
<h2>⚙️ Hạ tầng triển khai</h2>
<h3>✅ Local Development</h3>
<ul>
<li>
<p>Chạy bằng <code>docker-compose</code></p>
</li>
<li>
<p>MinIO, MySQL, backend, frontend đều chạy container</p>
</li>
</ul>
<h3>✅ Production (MicroK8s)</h3>
<ul>
<li>
<p>Triển khai trên VPS Ubuntu (MicroK8s)</p>
</li>
<li>
<p>Tổ chức theo namespace: <code>dev</code>, <code>staging</code>, <code>prod</code></p>
</li>
<li>
<p>Ingress controller để route domain:</p>
<ul>
<li>
<p><code>dev.happywedding.local</code></p>
</li>
<li>
<p><code>app.happywedding.vn</code></p>
</li>
</ul>
</li>
<li>
<p>PersistentVolume cho MySQL và MinIO</p>
</li>
<li>
<p>Registry nội bộ để push image</p>
</li>
</ul>
<hr>
<h2>🔐 Bảo mật và phân quyền</h2>
<ul>
<li>
<p>Mỗi user có namespace dữ liệu riêng (trong bảng DB)</p>
</li>
<li>
<p>Token JWT cho frontend</p>
</li>
<li>
<p>Xác minh email trước khi gửi thiệp</p>
</li>
<li>
<p>Bảo vệ upload file: whitelist đuôi <code>.jpg</code>, <code>.mp3</code>, kích thước giới hạn</p>
</li>
</ul>
<hr>
<h2>📡 Tích hợp bên ngoài</h2>

Dịch vụ | Tích hợp qua
-- | --
Email (SMTP) | JavaMail / lettre-rs
Zalo OA API | REST API + refresh job
Thanh toán | Momo, ZaloPay, VNPAY
Google Login | OAuth2


<hr>
<h2>🚀 Định hướng mở rộng</h2>
<ul>
<li>
<p>Dùng Redis cache ảnh template phổ biến</p>
</li>
<li>
<p>Thêm WebSocket hoặc SSE để cập nhật real-time trạng thái gửi thiệp</p>
</li>
<li>
<p>Module Admin riêng: thống kê tổng thiệp, người dùng, phản hồi</p>
</li>
<li>
<p>Hệ thống phân quyền: ADMIN / USER / GUEST</p>
</li>
<li>
<p>Hỗ trợ nhiều ngôn ngữ (i18n)</p>
</li>
</ul>
<hr>
<h2>📌 Tổng kết</h2>
<p>Hệ thống Happy Wedding được xây dựng với định hướng modular, dễ mở rộng, triển khai gọn nhẹ với MicroK8s và phù hợp với cả mục đích học tập, demo và sản phẩm thương mại. Tài liệu kiến trúc này sẽ tiếp tục được cập nhật theo tiến độ phát triển hệ thống.</p></body></html>
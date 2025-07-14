<html><head></head><body><h1>Security Policy</h1>
<h2>🛡️ Mục tiêu</h2>
<p>Tài liệu này mô tả chính sách bảo mật cho dự án <strong>Happy Wedding</strong>, nhằm đảm bảo an toàn dữ liệu người dùng, hệ thống và quy trình phát triển phần mềm.</p>
<hr>
<h2>📅 Supported Versions</h2>

Version | Supported | Notes
-- | -- | --
main | ✅ | Luôn cập nhật mới
dev | ⚠️ | Chỉ dùng nội bộ


<hr>
<h2>📢 Báo cáo lỗ hổng bảo mật</h2>
<p>Nếu bạn phát hiện ra vấn đề bảo mật trong hệ thống, vui lòng <strong>không công khai ngay</strong>. Thay vào đó, hãy liên hệ:</p>
<ul>
<li>
<p>📧 Email: <code>security@happywedding.dev</code></p>
</li>
<li>
<p>⏱️ Phản hồi trong vòng <strong>72 giờ</strong></p>
</li>
<li>
<p>Chúng tôi sẽ phối hợp xác minh và xử lý trong vòng <strong>7 ngày làm việc</strong></p>
</li>
</ul>
<hr>
<h2>🔐 Chính sách bảo vệ dữ liệu</h2>
<ol>
<li>
<p><strong>Thông tin cá nhân</strong>:</p>
<ul>
<li>
<p>Mã hóa mật khẩu bằng bcrypt</p>
</li>
<li>
<p>Token JWT lưu phiên đăng nhập, hết hạn sau 2 giờ</p>
</li>
</ul>
</li>
<li>
<p><strong>Ảnh và tệp tin</strong>:</p>
<ul>
<li>
<p>Lưu trong MinIO theo user-prefix</p>
</li>
<li>
<p>Public URL chỉ dùng presigned hoặc qua backend proxy</p>
</li>
</ul>
</li>
<li>
<p><strong>Khách mời</strong>:</p>
<ul>
<li>
<p>Thông tin được mã hóa khi tạo link thiệp mời</p>
</li>
<li>
<p>Không cho phép truy cập nếu không đúng <code>guest_id</code> và mã xác thực</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>🧱 Bảo mật hệ thống backend</h2>
<ul>
<li>
<p>Kiểm soát CORS và Origin whitelist</p>
</li>
<li>
<p>Tất cả API yêu cầu JWT (ngoại trừ public route <code>/view-invitation</code>)</p>
</li>
<li>
<p>Input validation: mọi request đều được kiểm tra để tránh injection (SQL, XSS)</p>
</li>
<li>
<p>Các file <code>.env</code>, key API không được push vào GitHub</p>
</li>
</ul>
<hr>
<h2>🔐 Bảo mật triển khai (Deployment)</h2>
<ul>
<li>
<p>Triển khai qua MicroK8s nội bộ hoặc VPN</p>
</li>
<li>
<p>Không mở public port cho MinIO, MySQL</p>
</li>
<li>
<p>Chỉ expose Ingress Gateway qua tên miền được cấu hình sẵn</p>
</li>
<li>
<p>HTTPS bắt buộc ở môi trường production (Let's Encrypt)</p>
</li>
</ul>
<hr>
<h2>🧪 Kiểm thử và đánh giá bảo mật</h2>
<ul>
<li>
<p>Kiểm thử xâm nhập (penetration testing) định kỳ mỗi quý</p>
</li>
<li>
<p>Sử dụng các công cụ:</p>
<ul>
<li>
<p>OWASP ZAP</p>
</li>
<li>
<p>Trivy (scan Docker image)</p>
</li>
<li>
<p>SonarQube Security plugin</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>📌 Tổng kết</h2>
<p>Bảo mật là ưu tiên hàng đầu của dự án Happy Wedding. Chúng tôi mong cộng đồng cùng tham gia đảm bảo an toàn cho toàn bộ người dùng. Mọi báo cáo và hỗ trợ về bảo mật đều được trân trọng và ghi nhận.</p></body></html>
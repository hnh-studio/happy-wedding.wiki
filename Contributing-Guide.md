# Contributing Guide

Cảm ơn bạn đã quan tâm đóng góp vào dự án **Happy Wedding**! Tài liệu này hướng dẫn cách bạn có thể đóng góp hiệu quả và tuân thủ quy chuẩn của dự án.

---

## 📌 Tổng quan

Happy Wedding là một hệ thống tạo thiệp cưới online, mã nguồn mở. Chúng tôi chào đón mọi đóng góp từ việc sửa lỗi, thêm tính năng đến cải thiện tài liệu.

---

## ✅ Điều kiện trước khi bắt đầu

1. **Fork repository** `happy-wedding`
2. **Clone** về máy cá nhân:

```bash
git clone https://github.com/hnh-studio/happy-wedding.git
```

3. Cài đặt môi trường:

   * MySQL 8+, Java 17 (backend), Node.js 18+ (frontend)
   * Docker & Docker Compose (ưu tiên)

---

## 📁 Cấu trúc repo

```
happy-wedding/
├── backend/         # Spring Boot
├── frontend/        # ReactJS
├── k8s/             # YAML triển khai MicroK8s
├── docs/            # Tài liệu Wiki
├── .github/         # Template PR/Issue
└── CONTRIBUTING.md  # File hướng dẫn này
```

---

## 💡 Cách gửi Pull Request (PR)

1. **Tạo nhánh riêng** cho tính năng/sửa lỗi

```bash
git checkout -b feat/new-template
```

2. Commit theo format:

```bash
git commit -m "feat(template): thêm mẫu thiệp Love Story"
```

3. Push và tạo PR về `main` branch:

```bash
git push origin feat/new-template
```

4. Trên GitHub: mô tả chi tiết thay đổi và lý do

---

## 🎨 Quy tắc code

* **Java (backend)**:

  * Tuân thủ chuẩn Spring Boot
  * Đặt tên rõ nghĩa (CamelCase)
  * Viết test cho controller/service nếu thêm mới

* **TypeScript/React (frontend)**:

  * Dùng functional components
  * Styling bằng TailwindCSS hoặc CSS Module
  * Code chia module: `/components`, `/pages`, `/services`

---

## 🧪 Test trước khi PR

* `backend`: chạy `./gradlew test`
* `frontend`: chạy `npm run test`
* Nếu có chỉnh Docker/K8s: chạy `docker-compose up` hoặc `kubectl apply -f k8s/dev`

---

## 💬 Cách liên hệ

* Mở Issue nếu cần hỏi hoặc đề xuất
* Gửi email đến: `maintainer@happywedding.dev`

---

## ❤️ Cảm ơn

Mọi đóng góp đều giúp dự án Happy Wedding trở nên tốt hơn. Chúng tôi đánh giá cao nỗ lực và thời gian của bạn!

# Deployment with MicroK8s

## 🎯 Mục tiêu

Hướng dẫn triển khai hệ thống **Happy Wedding** trên môi trường **MicroK8s** chạy trên VPS Ubuntu.

---

## ✅ Yêu cầu hệ thống

| Thành phần     | Phiên bản tối thiểu     |
| -------------- | ----------------------- |
| Hệ điều hành   | Ubuntu 22.04            |
| RAM tối thiểu  | 2 GB (4 GB khuyến nghị) |
| MicroK8s       | ≥ 1.29                  |
| Docker (local) | Để build image          |

---

## 🧱 Kiến trúc triển khai

```
[User Browser] → [Ingress Controller] → [Frontend Service]
                                       → [Backend Service]
                                       → [MinIO Console]
                                       → [MySQL (internal)]
```

---

## 🧩 Addon cần bật trong MicroK8s

```bash
microk8s enable dns ingress storage registry metallb
```

* `dns`: Cho phép Pod giao tiếp qua tên nội bộ
* `ingress`: Route domain tới các service
* `storage`: Hỗ trợ PVC (MySQL, MinIO)
* `registry`: Registry nội bộ tại `localhost:32000`
* `metallb`: LoadBalancer IP public (VD: `192.168.1.240-192.168.1.250`)

---

## 🚀 Các bước triển khai

### 1. Cài MicroK8s (nếu chưa)

```bash
sudo snap install microk8s --classic
sudo usermod -a -G microk8s $USER
newgrp microk8s
```

### 2. Cấu hình `kubectl`

```bash
echo 'alias kubectl="microk8s kubectl"' >> ~/.bashrc
source ~/.bashrc
```

### 3. Bật các addon cần thiết

```bash
microk8s enable dns ingress storage registry metallb:192.168.1.240-192.168.1.250
```

---

## 📁 Cấu trúc thư mục YAML

```
k8s/
├── dev/
│   ├── namespace.yaml
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── backend/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── mysql/
│   │   ├── pvc.yaml
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── minio/
│   │   ├── pvc.yaml
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── ingress.yaml
```

---

## 🔧 Triển khai từng bước

```bash
kubectl apply -f k8s/dev/namespace.yaml
kubectl apply -f k8s/dev/mysql/
kubectl apply -f k8s/dev/minio/
kubectl apply -f k8s/dev/backend/
kubectl apply -f k8s/dev/frontend/
kubectl apply -f k8s/dev/ingress.yaml
```

---

## 🧪 Kiểm tra trạng thái

```bash
kubectl get pods -n dev
kubectl get svc -n dev
kubectl get ingress -n dev
```

---

## 🌐 Truy cập dịch vụ

| Dịch vụ       | Địa chỉ truy cập                                                         |
| ------------- | ------------------------------------------------------------------------ |
| Frontend      | [http://dev.happywedding.local/](http://dev.happywedding.local)           |
| Backend API   | [http://dev.happywedding.local/api](http://dev.happywedding.local/api)   |
| MinIO Console | [http://dev.happywedding.local:9001/](http://dev.happywedding.local:9001) |

> ⚠️ Cập nhật file `/etc/hosts` nếu chưa dùng DNS:

```
<Your-VPS-IP>  dev.happywedding.local
```

---

## 📦 Build & Push image

```bash
docker build -t localhost:32000/frontend:latest ./frontend
docker push localhost:32000/frontend:latest

docker build -t localhost:32000/backend:latest ./backend
docker push localhost:32000/backend:latest
```

> ⚠️ MicroK8s registry mặc định ở `localhost:32000`

---

## 🛠️ Cấu hình volumes

* PVC cho MySQL:

  * Mount `/var/lib/mysql`
* PVC cho MinIO:

  * Mount `/data`

> Dữ liệu nằm ở `/var/snap/microk8s/common/default-storage/`

---

## ✅ Gợi ý nâng cao

* Dùng `kustomize` để quản lý YAML theo môi trường
* Dùng `kubectl rollout restart` để cập nhật app mà không downtime
* Kết hợp CI/CD (GitHub Actions) để build → push → deploy tự động

---

## 📌 Tổng kết

Hệ thống Happy Wedding có thể dễ dàng triển khai trên VPS bằng MicroK8s nhờ cấu trúc nhẹ, chia namespace theo môi trường, và tích hợp registry nội bộ. Việc tách deployment theo môi trường `dev`, `staging`, `prod` giúp bạn phát triển và triển khai chuyên nghiệp hơn.
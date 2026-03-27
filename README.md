# 🚀 Two-Tier To-Do Application (Docker + Kubernetes + Jenkins)

## 📌 Project Overview

This project is a **Two-Tier To-Do Application** built using:

* **Frontend:** HTML, CSS (served via Nginx)
* **Backend:** Python (Flask API)
* **Containerization:** Docker
* **Orchestration:** Kubernetes (Minikube)
* **CI/CD:** Jenkins
* **Deployment:** Ingress-based routing in Kubernetes

---

## 🧭 Architecture

```
User → Ingress → Frontend (Nginx) → Backend (Flask API)
```

* Frontend is exposed using **Ingress**
* Backend is internally exposed using **NP**
* All components run in a **single namespace**

---

## 📁 Project Structure

```
todo-app/
│
├── backend/
│   ├── app.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   └── style.css
│
├── k8s/
│   ├── namespace.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   └── ingress.yaml
│
├── Dockerfile.backend
├── Dockerfile.frontend
├── Jenkinsfile
```

---

## 🐳 Docker Setup

### Build Images

```bash
docker build -t kana619373/backend:latest -f Dockerfile.backend .
docker build -t kana619373/frontend:latest -f Dockerfile.frontend .
```

### Push to Docker Hub

```bash
docker push <your-dockerhub-username>/backend:latest
docker push <your-dockerhub-username>/frontend:latest
```

---

## ☸️ Kubernetes Deployment (Minikube)

### Start Minikube

```bash
minikube start
```

### Enable Ingress

```bash
minikube addons enable ingress
```

### Deploy Application

```bash
kubectl apply -f k8s/
```

### Get Minikube IP

```bash
minikube ip
```

### Update Hosts File

Add the following line to `/etc/hosts`:

```
<minikube-ip> todo.local
```

### Access Application

```
http://todo.local
```

---

## 🌐 Ingress Configuration

* `/` → Frontend Service
* `/api` → Backend Service

---

## 🤖 Jenkins CI/CD Pipeline

The Jenkins pipeline automates:

1. Clone code from GitHub
2. Build Docker images (frontend & backend)
3. Push images to Docker Hub
4. Deploy to Kubernetes

### Run Pipeline

* Configure Jenkins with GitHub repo
* Add Docker Hub credentials (`docker-creds`)
* Run pipeline job

---

## 🔐 Prerequisites

* Docker installed
* Minikube installed
* kubectl installed
* Jenkins setup
* Docker Hub account
* GitHub repository

---

## ⚠️ Important Notes

* Do NOT use NodePort when using Ingress
* Use proper image tags instead of `latest` in production
* Ensure backend API path is `/api`

---

## 🎯 Interview Explanation

> I built a two-tier application using Flask and Nginx, containerized with Docker, deployed on Kubernetes in a single namespace, exposed via Ingress, and automated CI/CD using Jenkins to build and push images to Docker Hub.

---

## 🚀 Future Enhancements

* Add MongoDB (3-tier architecture)
* Implement HTTPS using TLS
* Use Helm charts for deployment
* Add GitHub Actions CI/CD
* Implement monitoring (Prometheus + Grafana)

---

## 👨‍💻 Author

* Your Name

---

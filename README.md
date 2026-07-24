# Jenkins Kubernetes Deployment Pipeline 🚀

## 📌 Overview

This project demonstrates an automated CI/CD pipeline using Jenkins, Docker, Docker Hub, and Kubernetes.

The pipeline automates the complete deployment workflow by building a Docker image, pushing it to Docker Hub, and deploying a containerized application to a Kubernetes cluster using Kubernetes configuration files.

---

## 🛠️ Technologies Used

- Jenkins
- Docker
- Docker Hub
- Kubernetes
- Minikube
- Nginx
- Git & GitHub

---

## 📂 Project Structure

```text
jenkins-k8s-deployment/

│── index.html
│── Dockerfile
│── Jenkinsfile
│── deployment.yaml
│── service.yaml
│── README.md
```

---

## 🔄 CI/CD Workflow

```text
Developer
    |
    ↓
GitHub Repository
    |
    ↓
Jenkins Pipeline
    |
    ↓
Build Docker Image
    |
    ↓
Push Image to Docker Hub
    |
    ↓
Deploy Application to Kubernetes
    |
    ↓
Running Kubernetes Pods
```

---

## ⚙️ Jenkins Pipeline Stages

### 1. Build Docker Image

Jenkins builds the Docker image using the Dockerfile.

```bash
docker build -t shereenhasnain/jenkins-k8s-deployment:latest .
```

### 2. Push Docker Image

The generated Docker image is pushed to Docker Hub.

```bash
docker push shereenhasnain/jenkins-k8s-deployment:latest
```

### 3. Deploy Application to Kubernetes

Jenkins deploys the application using Kubernetes manifest files.

```bash
kubectl apply -f deployment.yaml

kubectl apply -f service.yaml
```

---

## ☸️ Kubernetes Components

### Deployment

- Creates and manages application Pods.
- Maintains the desired number of replicas.
- Provides self-healing by automatically recreating failed Pods.

### Service

- Exposes the application running inside Kubernetes.
- Provides network access to Pods.

---

## 🚀 Running the Project Locally

### Start Minikube

```bash
minikube start
```

### Deploy Application

```bash
kubectl apply -f deployment.yaml

kubectl apply -f service.yaml
```

### Check Running Pods

```bash
kubectl get pods
```

### Access Application

```bash
minikube service jenkins-k8s-service
```

---

## ✅ Features

- Automated CI/CD pipeline using Jenkins
- Docker image building and publishing
- Kubernetes deployment automation
- Container orchestration using Kubernetes
- Self-healing application deployment
- Infrastructure automation workflow

---

## 👩‍💻 Author

**Shereen Hasnain**

GitHub:
https://github.com/Shereen0128
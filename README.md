# Jenkins Kubernetes Deployment Pipeline 🚀

## 📌 Overview

This project demonstrates an automated CI/CD pipeline using **Jenkins, Docker, Docker Hub, Kubernetes, and Helm**.

The pipeline automates the complete deployment workflow by building a Docker image, pushing it to Docker Hub, and deploying a containerized application to a Kubernetes cluster using Kubernetes manifests and Helm charts.

---

## 🛠️ Technologies Used

- Jenkins
- Docker
- Docker Hub
- Kubernetes
- Helm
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
│
└── jenkins-k8s-chart/
    │── Chart.yaml
    │── values.yaml
    │
    └── templates/
        │── deployment.yaml
        │── service.yaml
        │── _helpers.tpl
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
Manage Deployment using Helm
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

---

### 2. Push Docker Image

The generated Docker image is pushed to Docker Hub.

```bash
docker push shereenhasnain/jenkins-k8s-deployment:latest
```

---

### 3. Deploy Application to Kubernetes

Jenkins deploys the application using Kubernetes configuration files.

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

## ⛵ Helm Deployment

This project uses **Helm charts** to package and manage Kubernetes resources.

### Install Helm Chart

```bash
helm install jenkins-release .
```

### Check Helm Release

```bash
helm list

helm status jenkins-release
```

### Upgrade Deployment

```bash
helm upgrade jenkins-release .
```

### View Release History

```bash
helm history jenkins-release
```

### Rollback Deployment

```bash
helm rollback jenkins-release 1
```

---

## 🚀 Running the Project Locally

### Start Minikube

```bash
minikube start
```

### Deploy Using Helm

Navigate to Helm chart directory:

```bash
cd jenkins-k8s-chart
```

Install the application:

```bash
helm install jenkins-release .
```

---

### Check Running Pods

```bash
kubectl get pods
```

### Check Services

```bash
kubectl get services
```

### Access Application

```bash
minikube service jenkins-release-jenkins-k8s-chart
```

---

## ✅ Features

- Automated CI/CD pipeline using Jenkins
- Docker image building and publishing
- Kubernetes container orchestration
- Helm-based Kubernetes deployment management
- Deployment upgrades and rollback support
- Self-healing application deployment
- Infrastructure automation workflow

---

## 👩‍💻 Author

**Shereen Hasnain**

GitHub: https://github.com/Shereen0128
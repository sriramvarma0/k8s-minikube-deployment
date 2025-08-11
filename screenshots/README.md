# 🚀 Kubernetes Minikube Deployment – Task 5 (DevOps Internship)

A comprehensive guide and implementation of deploying an application to a local Kubernetes cluster using **Minikube**, **kubectl**, and **Docker Desktop** on Windows. This repository contains manifests, execution commands, and screenshots documenting the process from setup to verification.

---

## 📌 Overview

**Objective:** Gain practical experience with Kubernetes fundamentals:

* Provision a local Kubernetes cluster with Minikube
* Create and deploy workloads
* Expose services externally
* Scale deployments
* Inspect and troubleshoot running pods

---

## 🛠 Environment

* **OS:** Windows 11 (WSL 2 enabled)
* **Container Runtime:** Docker Desktop
* **Cluster Tool:** Minikube
* **Kubernetes CLI:** kubectl
* **Editor:** Visual Studio Code

---

## 📂 Repository Layout

```
k8s-task/
├── deployment.yaml          # Nginx deployment manifest
├── service.yaml             # NodePort service manifest
├── README.md                # Documentation
└── screenshots/             # Process screenshots
    ├── deployment_service_creation.png
    ├── pods_list.png
    ├── services_list.png
    ├── app_browser.png
    ├── pods_scaled.png
    ├── pod_describe.png
    └── pod_logs.png
```

---

## 📋 Execution Steps

### 1️⃣ Start Minikube

```powershell
minikube start --driver=docker
```

### 2️⃣ Create & Apply Deployment

`deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app-container
        image: nginx:latest
        ports:
        - containerPort: 80
```

```powershell
kubectl apply -f deployment.yaml
```

📷 ![Deployment Creation](screenshots/deployment_service_creation.png)

### 3️⃣ Create & Apply Service

`service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30007
```

```powershell
kubectl apply -f service.yaml
```

### 4️⃣ Verify Pods

```powershell
kubectl get pods
```

📷 ![Pods List](screenshots/pods_list.png)

### 5️⃣ Verify Services

```powershell
kubectl get services
```

📷 ![Services List](screenshots/services_list.png)

### 6️⃣ Access Application

```powershell
minikube service my-app-service
```

📷 ![Nginx Browser View](screenshots/app_browser.png)

### 7️⃣ Scale Deployment

```powershell
kubectl scale deployment my-app --replicas=4
kubectl get pods
```

📷 ![Scaled Pods](screenshots/pods_scaled.png)

### 8️⃣ Describe a Pod

```powershell
kubectl describe pod <pod-name>
```

📷 ![Pod Describe](screenshots/pod_describe.png)

### 9️⃣ View Pod Logs

```powershell
kubectl logs <pod-name>
```

📷 ![Pod Logs](screenshots/pod_logs.png)

---

## 📈 Outcome

* **Deployed**: Application on Kubernetes using Minikube
* **Exposed**: Service via NodePort
* **Scaled**: Increased replicas to meet demand
* **Verified**: Application access through browser
* **Inspected**: Pod details and logs for operational insight

---

## 🔗 LinkedIn

[www.linkedin.com/in/sriram-varma](http://www.linkedin.com/in/sriram-varma)

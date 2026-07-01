## Internship Details
- Name: G K Jeeva
- Intern ID: CITS3332
- Domain: DevOps
- Duration: 3rdJune 2026 – 1stJuly 2026
  
# Kubernetes Local Cluster Using Minikube

## 📌 Project Overview

This project demonstrates how to set up a local Kubernetes cluster using **Minikube** and deploy a containerized **Nginx** web application. It covers the basic Kubernetes workflow, including creating deployments, exposing services, scaling applications, and managing cluster resources.

This project was completed as part of a **Cloud Computing & DevOps Internship** to gain practical experience with Kubernetes container orchestration.

---

## 🎯 Objective

- Install and configure Minikube on Windows.
- Create a local Kubernetes cluster.
- Deploy an Nginx web application.
- Expose the application using a NodePort Service.
- Scale the application using Kubernetes Deployments.
- Learn basic Kubernetes management using kubectl.

---

## 🛠️ Tools & Technologies

- Kubernetes
- Minikube
- Docker Desktop
- kubectl
- Nginx
- Windows 11
- YAML

---

## 📂 Project Structure

```
Kubernetes-Minikube-Project/
│
├── deployment.yaml
├── service.yaml
├── README.md
└── screenshots/
    ├── minikube-start.png
    ├── get-nodes.png
    ├── get-pods.png
    ├── get-deployments.png
    ├── get-services.png
    ├── nginx-output.png
    ├── scale-deployment.png
    └── get-all.png
```

---

## ⚙️ Installation

### Step 1: Install Docker Desktop

Verify installation:

```bash
docker --version
```

---

### Step 2: Install Minikube

Verify installation:

```bash
minikube version
```

---

### Step 3: Install kubectl

Verify installation:

```bash
kubectl version --client
```

---

## 🚀 Start the Kubernetes Cluster

```bash
minikube start
```

Check cluster status:

```bash
minikube status
```

Verify the node:

```bash
kubectl get nodes
```

---

## 📦 Create Deployment

```bash
kubectl create deployment nginx-app --image=nginx
```

Verify deployment:

```bash
kubectl get deployments
```

Verify pods:

```bash
kubectl get pods
```

---

## 🌐 Expose the Application

```bash
kubectl expose deployment nginx-app --type=NodePort --port=80
```

Check service:

```bash
kubectl get services
```

Access the application:

```bash
minikube service nginx-app
```

---

## 📈 Scale the Deployment

Scale to 3 replicas:

```bash
kubectl scale deployment nginx-app --replicas=3
```

Verify:

```bash
kubectl get pods
```

---

## 📋 View Logs

```bash
kubectl logs deployment/nginx-app
```

---

## 📊 Check Cluster Resources

```bash
kubectl get all
```

---

## 🧹 Delete Resources

Delete the service:

```bash
kubectl delete service nginx-app
```

Delete the deployment:

```bash
kubectl delete deployment nginx-app
```

Stop Minikube:

```bash
minikube stop
```

Delete the cluster:

```bash
minikube delete
```

---

## 🏗️ Project Architecture

```
                User
                  │
                  ▼
        Kubernetes Service
                  │
                  ▼
            Deployment
                  │
      ┌───────────┴───────────┐
      ▼           ▼           ▼
    Pod 1       Pod 2       Pod 3
                  │
                  ▼
               Nginx
                  │
                  ▼
          Minikube Cluster
                  │
                  ▼
          Docker Desktop
                  │
                  ▼
             Windows System
```

---



# 📸 Project Screenshots

## 1. Starting Minikube

![Minikube Start](screenshots/01-minikube-start.png)

---

## 2. Kubernetes Node

![Kubernetes Node](screenshots/02-get-nodes.png)

---

## 3. Running Pods

![Pods](screenshots/03-get-pods.png)

---

## 4. Services

![Services](screenshots/05-get-services.png)

---

## 5. Nginx Application

![Nginx Output](screenshots/06-nginx-browser.png)

---

## 6. Scaling Deployment

![Scaling](screenshots/07-scale-replicas.png)

---

## 7. All Kubernetes Resources

![Get All](screenshots/08-get-all.png)

---

## 🎓 Learning Outcomes

- Installed and configured Kubernetes locally.
- Learned Kubernetes architecture.
- Created Deployments and Pods.
- Exposed applications using Services.
- Scaled applications using replicas.
- Managed Kubernetes resources using kubectl.
- Understood container orchestration concepts.

---

## ✅ Conclusion

This project demonstrates the deployment and management of a containerized application using Kubernetes on a local Minikube cluster. It provides hands-on experience with Pods, Deployments, Services, and Scaling, making it an excellent foundation for learning Kubernetes and DevOps practices.

---

MCA Student

Cloud Computing & DevOps Intern

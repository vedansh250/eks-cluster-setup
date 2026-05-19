# AWS EKS Cluster Setup using Kubernetes YAML

This project demonstrates deployment of containerized applications on Amazon EKS using Kubernetes YAML manifests.  
The EKS cluster and worker nodes were created manually using AWS Console, and the application was deployed using kubectl.

---

# Technologies Used

- AWS EKS
- Kubernetes
- Docker
- kubectl
- NGINX Ingress Controller
- YAML Manifests

---

# AWS Services Used

- Amazon EKS
- EC2
- IAM
- VPC
- Security Groups
- Elastic Load Balancer (ELB)

---

# Project Features

- Kubernetes Namespace Isolation
- Application Deployment using YAML
- Kubernetes Services
- NGINX Ingress Routing
- ConfigMaps & Secrets
- Scalable Container Deployment
- Load Balancer Integration

---

# Prerequisites

Install the following tools before starting:

- AWS CLI
- kubectl
- eksctl (optional)

---

# Step 1 — Configure AWS CLI

```bash
aws configure
```

Enter:
```bash
AWS Access Key ID
AWS Secret Access Key
Default region name = ap-south-1
Default output format = json
```

---

# Step 2 — Verify AWS Connection

```bash
aws sts get-caller-identity
```

---

# Step 3 — Connect kubectl to EKS Cluster

```bash
aws eks update-kubeconfig --region ap-south-1 --name ved-eks-cluster
```

---

# Step 4 — Verify EKS Cluster Connection

```bash
kubectl get nodes
```

Expected Output:
```bash
NAME                                          STATUS   ROLES    AGE   VERSION
ip-10-0-1-25.ap-south-1.compute.internal      Ready    <none>   20m   v1.29
```

---

# Step 5 — Clone GitHub Repository

```bash
git clone https://github.com/vedansh250/eks-cluster-setup.git
```

Move into project directory:

```bash
cd eks-cluster-setup
```

---

# Step 6 — Create Kubernetes Namespace

```bash
kubectl apply -f namespace.yaml
```

Verify namespace:

```bash
kubectl get ns
```

---

# Step 7 — Deploy Application

```bash
kubectl apply -f deployment.yaml
```

Check deployment:

```bash
kubectl get deployment -n cloudblitz
```

---

# Step 8 — Verify Running Pods

```bash
kubectl get pods -n cloudblitz
```

Detailed pod information:

```bash
kubectl describe pod <pod-name> -n cloudblitz
```

View logs:

```bash
kubectl logs <pod-name> -n cloudblitz
```

---

# Step 9 — Create Kubernetes Service

```bash
kubectl apply -f service.yaml
```

Verify services:

```bash
kubectl get svc -n cloudblitz
```

---

# Step 10 — Deploy ConfigMap

```bash
kubectl apply -f configmap.yaml
```

Verify ConfigMap:

```bash
kubectl get configmap -n cloudblitz
```

---

# Step 11 — Deploy Secret

```bash
kubectl apply -f secret.yaml
```

Verify Secret:

```bash
kubectl get secret -n cloudblitz
```

---

# Step 12 — Deploy Ingress

```bash
kubectl apply -f ingress.yaml
```

Verify ingress:

```bash
kubectl get ingress -n cloudblitz
```

Detailed ingress information:

```bash
kubectl describe ingress cloudblitz-api-ingress -n cloudblitz
```

---

# Step 13 — Verify All Kubernetes Resources

```bash
kubectl get all -n cloudblitz
```

---

# Step 14 — Scale Deployment

Scale application to 3 replicas:

```bash
kubectl scale deployment auth-service --replicas=3 -n cloudblitz
```

Verify scaling:

```bash
kubectl get pods -n cloudblitz
```

---

# Step 15 — Delete Application Resources

Delete deployment:

```bash
kubectl delete -f deployment.yaml
```

Delete service:

```bash
kubectl delete -f service.yaml
```

Delete ingress:

```bash
kubectl delete -f ingress.yaml
```

Delete namespace:

```bash
kubectl delete -f namespace.yaml
```

---

# Useful Kubernetes Commands

Check cluster info:

```bash
kubectl cluster-info
```

Check namespaces:

```bash
kubectl get ns
```

Check nodes:

```bash
kubectl get nodes
```

Check pods:

```bash
kubectl get pods -A
```

Check services:

```bash
kubectl get svc -A
```

Check ingress:

```bash
kubectl get ingress -A
```

---

# Project Architecture

- Amazon EKS Cluster
- EC2 Worker Nodes
- Kubernetes Deployments
- Kubernetes Services
- NGINX Ingress Controller
- ConfigMaps & Secrets
- AWS Load Balancer

---

# Author

Vedansh Paunikar  
DevOps & Cloud Engineer
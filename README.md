# Kubernetes ReplicaSet & Deployment Lab

Hands-on Kubernetes lab demonstrating **ReplicaSets, Deployments, Self-Healing, Scaling, Rolling Updates, and Rollbacks** using Nginx.

This project explores how Kubernetes maintains application availability and manages application lifecycle in a production-like environment.

---

## Architecture Overview

```
Deployment
   ↓
ReplicaSet
   ↓
Pods
```

Kubernetes manages application workloads through a hierarchy:

- **Deployment** manages updates and rollout strategies
- **ReplicaSet** ensures the desired number of Pods are running
- **Pods** run the application containers

---

# Project Structure

```
kubernetes-replicaset-deployment-lab
│
├── replicaset
│   └── frontend-rs.yaml
│
├── deployment
│   └── webapp-deploy.yaml
│
├── screenshots
│
└── README.md
```

---

# Lab Objectives

This lab demonstrates key Kubernetes workload management concepts:

- Creating and managing **ReplicaSets**
- Demonstrating Kubernetes **self-healing**
- Deploying applications using **Deployments**
- Testing applications **without Services**
- Scaling applications **imperatively and declaratively**
- Performing **Rolling Updates**
- Performing **Rollbacks after failed deployments**

---

# 1. ReplicaSet

A ReplicaSet ensures that a specified number of Pod replicas are always running.

### Apply the ReplicaSet

```
kubectl apply -f replicaset/frontend-rs.yaml
```

### Verify ReplicaSet

```
kubectl get rs
kubectl get pods -l app=frontend
```

Expected result:

```
NAME          DESIRED   CURRENT   READY
frontend-rs   3         3         3
```

---

# 2. Self-Healing Demonstration

Kubernetes automatically recreates Pods if one fails or is deleted.

### Delete a Pod

```
kubectl delete pod <pod-name>
```

### Watch Pods

```
kubectl get pods -l app=frontend -w
```

A new Pod is automatically created by the ReplicaSet.

---

# 3. Deployment

Deployments provide declarative updates for Pods and ReplicaSets.

### Apply the Deployment

```
kubectl apply -f deployment/webapp-deploy.yaml
```

### Verify Deployment

```
kubectl get deployment
kubectl get all
```

Deployment automatically creates a **ReplicaSet**, which then creates the Pods.

---

# 4. Testing the Application (Without a Service)

### Method 1 — Exec into Pod

```
kubectl exec -it <pod-name> -- curl localhost
```

### Method 2 — Port Forward

```
kubectl port-forward deployment/webapp-deploy 9090:80
```

Then test locally:

```
curl http://localhost:9090
```

Expected response: **Nginx Welcome Page**

---

# 5. Scaling the Deployment

### Imperative Scaling

```
kubectl scale deployment/webapp-deploy --replicas=5
```

Verify:

```
kubectl get deployment
```

### Declarative Scaling

Edit the Deployment YAML:

```
replicas: 2
```

Apply again:

```
kubectl apply -f deployment/webapp-deploy.yaml
```

---

# 6. Rolling Update

Update the container image:

```
kubectl set image deployment/webapp-deploy nginx=nginx:1.25
```

Monitor the rollout:

```
kubectl rollout status deployment/webapp-deploy
```

Kubernetes gradually replaces old Pods with new ones without downtime.

---

# 7. Rollback

Simulate a failed deployment:

```
kubectl set image deployment/webapp-deploy nginx=nginx:DOES-NOT-EXIST
```

Pods will enter:

```
ErrImagePull
ImagePullBackOff
```

Rollback to the previous working version:

```
kubectl rollout undo deployment/webapp-deploy
```

---

# Key Kubernetes Concepts Demonstrated

- ReplicaSets
- Self-Healing
- Deployments
- Scaling
- Rolling Updates
- Rollbacks
- Imperative vs Declarative management

---

# Technologies Used

- Kubernetes
- kubectl
- Nginx
- YAML

---

# Learning Outcomes

After completing this lab, you should understand:

- How Kubernetes maintains application availability
- The relationship between Deployments, ReplicaSets, and Pods
- How Kubernetes performs safe application updates
- How to recover from failed deployments using rollback

---

# Author

**Mohannad Khairy**

DevOps Engineer 

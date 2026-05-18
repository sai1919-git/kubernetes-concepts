### What is Kubernetes?
    Kubernetes (also called K8s) is an open-source container orchestration platform used to deploy, manage, scale, and operate containerized applications automatically.
    Key Responsibilities:
    Auto healing – restarts failed containers
    Auto scaling – scales apps based on load
    Load balancing – distributes traffic
    Rolling updates – zero downtime deployments
    Self-managed infrastructure

### Kubernetes Architecture
    Kubernetes follows a Master–Worker architecture.
    Main Components:
    Control Plane (Master Node)
    Worker Nodes

### Control Plane Components
The control plane manages the entire cluster.
    Components
### 1. API Server
Entry point to Kubernetes
All requests go through it

### 2. Scheduler
Decides where pods should run

### 3. Controller Manager
Maintains desired state
Handles node failure, scaling

### 4. etcd
Key-value store
Stores cluster state and configuration

## Worker Node Components

Worker nodes run applications.

## Components

### 1. Kubelet
- Communicates with API server
- Manages pods on node

### 2. Container Runtime
- Runs containers (Docker, containerd, CRI-O)

### 3. Kube Proxy
- Handles network communication
- Load balances traffic between pods
# kubectl Basics

kubectl is the command-line tool used to interact with Kubernetes.

## Common Commands

### View cluster resources
```bash
kubectl get nodes
kubectl get pods
kubectl get services
```

### Create and delete resources
```bash
kubectl apply -f pod.yaml
kubectl delete pod pod-name
```

### Debugging and inspection
```bash
kubectl describe pod pod-name
kubectl logs pod-name
```




### Scheduling & Node Management (Kubernetes)

### kube-scheduler

The kube-scheduler is a core Kubernetes control-plane component responsible for deciding on which node a Pod should run.

#### How scheduling works

1. A Pod is created without a nodeName
2. kube-scheduler continuously watches the API server for such Pods
3. Filtering phase:
    Removes nodes without enough CPU/memory
    Applies nodeSelector, nodeAffinity rules
    Rejects nodes with taints that Pod doesn’t tolerate
4. Scoring phase:

    Ranks remaining nodes based on resource balance, affinity, spreading
5. Scheduler binds the Pod to the highest‑scored node

 kube-scheduler only decides placement. **kubelet actually runs the Pod**.

#### example.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scheduler-demo
spec:
  containers:
  - name: nginx
    image: nginx
```

---

### Node Selectors

 nodeSelector is the simplest mechanism to force Pods onto specific nodes using labels.

#### Key characteristics

 Exact key=value match
 No operators

#### example.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-selector-pod
spec:
  nodeSelector:
    disktype: ssd
  containers:
  - name: app
    image: nginx
```

---

### Node Affinity

Node affinity is an **advanced version of nodeSelector** with expressive rules.

#### Types

* requiredDuringSchedulingIgnoredDuringExecution
* preferredDuringSchedulingIgnoredDuringExecution

#### example.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-affinity-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd
  containers:
  - name: app
    image: nginx
```

---

### Pod Affinity

Pod affinity ensures Pods are scheduled close to other Pods based on labels.

#### example.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-affinity
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: backend
        topologyKey: kubernetes.io/hostname
  containers:
  - name: app
    image: nginx
```

---

### Pod Anti-Affinity

Pod anti-affinity ensures Pods do not run together, improving availability.

#### example.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: anti-affinity-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: web
            topologyKey: kubernetes.io/hostname
      containers:
      - name: nginx
        image: nginx
```

---

### Taints & Tolerations

Taints repel Pods from nodes unless Pods explicitly tolerate them.

#### Taint effects

NoSchedule
PreferNoSchedule
NoExecute

#### example.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: toleration-pod
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
  containers:
  - name: app
    image: nginx
```

---

### Resource Requests & Limits

Resources control **how much CPU and memory a Pod can use**.

#### Scheduler behavior

* Scheduler uses **requests** for placement
* Kubelet enforces **limits** at runtime

#### example.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resources-pod
spec:
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        cpu: "250m"
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
```

---

### QoS Classes

Kubernetes assigns Quality of Service (QoS) classes based on resource definitions.

#### QoS types

Guaranteed – requests == limits
Burstable – requests < limits
BestEffort – no requests/limits

#### example.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed-qos
spec:
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        cpu: "500m"
        memory: "256Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
```

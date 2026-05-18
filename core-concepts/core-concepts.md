### pod
A Pod is the smallest deployable unit in Kubernetes.
It can contain one or more containers that share network and storage.

Key points:
- One IP address per Pod
- Containers share localhost
- Pods are ephemeral

### pod.yaml
```bash
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80

```

### Replicaset
A ReplicaSet ensures a specified number of pod replicas are running at all times.

Key points:
- Maintains desired pod count
- Uses labels to select pods
- Recreates pods if they fail
### replicaset.yaml
```bash
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx

```
### Deployment.yaml
A Deployment manages ReplicaSets and provides declarative updates for Pods.

Key points:
- Rolling updates
- Rollback support
- Self-healing
- Scaling

### deployment.yaml
```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80

```


### Service
A Service exposes Pods and provides stable networking.
Pods have dynamic IPs so if they restarted or healed they will get new ip , so service gives them a dns name and IP.

Types:
- ClusterIP
- NodePort
- LoadBalancer
- ExternalName

### service.yaml
```bash
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30007

```
### Namespace
Namespaces logically isolate Kubernetes resources within a cluster.
```bash
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```
### ResourceQuota

ResourceQuota limits resource usage per namespace.

Can limit:
- CPU
- Memory
- Number of Pods
- Number of Services

### What is StatefulSet?

StatefulSet manages stateful applications.
It provides:
Stable pod names
Stable storage
Ordered startup & shutdown
 it requires headless service 
 #### stateful.yaml
 ```bash
 apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nginx-statefulset
spec:
  serviceName: nginx-headless
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: data

```
### What is DaemonSet?
DaemonSet ensures one pod runs on every node.
it is ensures background process 
#### demonset.yaml
```bash
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nginx-daemonset
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
```





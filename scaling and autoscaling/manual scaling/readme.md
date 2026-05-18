### scaling
scaling means incresing or adjusting the resources to hand the load.
that resources can be pods,cpu,memory or nodes.
 we can scale the resources by manually or automatically 

#### manual scaling 
You manually tell Kubernetes how many Pods you want.
No automation.
**example**
lets say we gave deployment replicas:3
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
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
      containers:
      - name: web
        image: nginx
```
but work load was incresed so we need in increse that pods so we willl do
 ```bash
 replicas: 5
```
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx
```
we can also scale by cli way
```bash
kubectl scale deployment web-app --replicas=5
```





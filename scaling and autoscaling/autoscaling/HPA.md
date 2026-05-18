### Autoscaling 
autoscaling means without manual intervetion the resource got increse or adjust or decrese depends on load.
we have
**HPA**
**VPA**
### HPA (horizontal pod autoscaler)
HPA automatically increases or decreases the number of Pods based on metrics (CPU, memory,..).
so we need to install mteric server first 
#### deployment.yaml
```bash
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
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
```
#### hpa.yaml for that deployment basedon cpu
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```
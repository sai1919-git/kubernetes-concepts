
#### What is ClusterIP?
ClusterIP exposes the service only inside the Kubernetes cluster.
It cannot be accessed from outside the cluster.
#### clusterip.yaml
```bash
apiVersion: v1
kind: Service
metadata:
  name: nginx-clusterip
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```
### What is NodePort
NodePort exposes the service on each node’s IP and a static port.

#### nodeport.yaml
```bash
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30007
```
access
```bash
http://<node-ip>:30007
```
### What is LoadBalancer?
LoadBalancer creates an external cloud load balancer and exposes the service to the internet.

#### loadbalancer.yaml
```bash
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```
access:
```bash
kubectl get svc nginx-loadbalancer
http://externalip..
```
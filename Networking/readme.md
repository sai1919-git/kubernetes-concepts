when we created pods we need establish an communication between pods , that communication can be done by **calico or flannel** 
if we use managed kubernetes cluster that calico and flannel will be preinstalled in cluster.
but if we use manual we have to install that plugins.
#### What is Calico?
Calico is a Kubernetes CNI plugin used for:
Pod networking
Network Policies (very important)
High-performance routing .

#### What is Flannel?
Flannel is a simple CNI plugin focused only on Pod-to-Pod connectivity.
  
**calico** can handle **network policies** and security but fannel cannot handle them. 

### Network policies
#### What is a NetworkPolicy?
A NetworkPolicy controls traffic between Pods.
 ingress: incomming traffic
 egress: outgoing traffic
 Simple real-world example
frontend Pods
backend Pods
database Pods
Rules:
frontend → backend (yes)
backend → database (yes)
frontend → database (no)

This is done using NetworkPolicy.
#### Allow frontend -> backend (Ingress on backend)
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
```
#### Allow backend → database (Ingress on database)
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-database
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
```

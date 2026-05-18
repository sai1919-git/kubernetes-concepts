containers are stateless .
if constainer crashes,pod restarts that data and files were lost,
so **volumes** came into action

### volumes 
a volume is a directory mounted inside a pod, shared by  conatiner , 
containers inside pod need to share the data so temporary storage is needed,
but if pod dies volume data also lost.

#### volume.yaml
```yaml
 apiVersion: v1
kind: Pod
metadata:
  name: volume-demo
spec:
  containers:
  - name: c1
    image: busybox
    command: ["sh", "-c", "echo Hello > /data/file.txt; sleep 3600"]
    volumeMounts:
    - mountPath: /data
      name: demo-vol
  volumes:
  - name: demo-vol
    emptyDir: {}
 ```  
 if pod crashes data willl also lost so  it is not suitable for realworld applications
 so they introduced pv and pvc.

### pv(persistant volume)
PV is actuall physical storage managed by kubernetes ,independent of pods.

#### pv.yaml
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  capacity:
    storage: 5Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /data
```

### PERSISTENT VOLUME CLAIM (PVC)
A PersistentVolumeClaim is a request for storage.
 
 #### pvc.yaml
 ```yaml
 apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```
##### Bindinng process
PVC is created
Kubernetes searches PV
Matching PV found
PVC bound to PV
**pod never used pv directly**
#### podpv.yaml
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "echo Data > /data/info.txt; sleep 3600"]
    volumeMounts:
    - mountPath: /data
      name: storage

  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: pvc-demo
```

### storage class
StorageClass automates PV creation.
no need create pv 
 
#### storageclass.yaml
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```
#### pvc with storage class
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: ebs-sc
  resources:
    requests:
      storage: 10Gi
```




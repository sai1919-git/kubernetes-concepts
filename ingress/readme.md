### ingress
ingress is an api object which manages the external access to services inside the clusters, usually via HTTP/HTTPS.
ingress provides centralised,path-based,host-based routings.
**HOST-BASED** -routing is decided by domain name.
```bash
frontend.example.com  -> frontend service
api.example.com       -> backend service
admin.example.com     -> admin service
```
**PATH-BASED** -routing is decided by path after /.
```bash
example.com/        -> frontend
example.com/api     -> backend
example.com/admin   -> admin
```

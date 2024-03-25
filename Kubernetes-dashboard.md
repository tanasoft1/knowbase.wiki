# Install kubernetes dashboard

Helm ашиглан суулгадаг doc уншиж суулгана.

## Access dashboard

 `kubectl port-forward`  command-ийг ашиглан хандаж болно.

```shell 
kubectl port-forward -n kubernetes-dashboard svc/kubernetes-dashboard-kong-proxy 8443:443 --address 192.168.2.81
```

Мөн NodePort ашиглан хандаж болно.

```shell
kubectl patch service kubernetes-dashboard-kong-proxy -n kubernetes-dashboard --type='json' -p '[{"op":"replace","path":"/spec/type","value":"NodePort"}]'
```

## Creating sample user

Kubernetes dashboard дээр шинэ хэрэглэгч үүсгэх, энэ хэрэглэгч дээр админ зөвшөөрлийг өгч  хэрэглэгчтэй холбогдсон токен ашиглан kubernetes dashboard-луу хандах болно.

### Creating a Service Account

 `admin-user` ийм нэртэй Service Account үүсгэнэ namespace нь `kubernetes-dashboard` байна.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
```

### Creating a ClusterRoleBinding

Эрх өгнө.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
```

### Getting a Bearer Token for ServiceAccount

Login хийхэд token хэрэгтэй.

```shell
kubectl -n kubernetes-dashboard create token admin-user
```

### Getting a long-lived Bearer Token for ServiceAccount 

Token-оо secret холбон үүсгэж хадгалах.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
  annotations:
    kubernetes.io/service-account.name: "admin-user"   
type: kubernetes.io/service-account-token  
```

Secret-ээс token авах

```shell
kubectl get secret admin-user -n kubernetes-dashboard -o jsonpath={".data.token"} | base64 -d
```


### Access dashboard
[https://192.168.2.81:8443](https://192.168.2.81:8443/)

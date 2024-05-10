# K8s yaml file болон commands
## Metrics
### Install k8s metric for horizontal scale
K8s metric [url](https://github.com/kubernetes-sigs/metrics-server#deployment) энэ нь `horizontalPodAutoscaler` хийхэд шаардлагтай metric-үүдыг авдаг. cpu, ram etc

## ConfigMap
Backend deploy хийхэд conf.yml-аар configmap үүсгэж pod-ийн container дээр оруулж өгнө.
``` yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: dumdadu
data:
  conf.yml: |
        # Database config
        database:
          driver: postgres
          url: postgresql://postgres:%s@192.168.2.80:30927/postgres?search_path=main
          password: "password"

        # Migrate database config
        migrate:
          dir: file://db/migrate

        # RSA keys for auth
        rsa:
          size: 2048
          public: ./utils/secure/rsa.pub
          private: ./utils/secure/rsa

        # aws s3 credit
        awss3:
          region: ap-southeast-1
          key: key
          secret: secret

        # minio cloud credit
        miniocloud:
          endpoint: s3.cloud.mn
          accessKeyID: id
          secretAccessKey: key
```

## Service, Deployment and HorizontalPodAutoscaler

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dumdadu-back
  namespace: dumdadu
  labels:
    app: dumdadu-back
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dumdadu-back
  template:
    metadata:
      labels:
        app: dumdadu-back
    spec:
      volumes:
      - name: config-volume
        configMap:
          name: backend-config
      containers:
      - name: dumdadu-back
        image: registry.tanasoft.mn/dumdadu/dumdadu-back:179d7c1
        volumeMounts:
        - name: config-volume
          mountPath: /root/conf
        ports:
        - containerPort: 3000
        imagePullPolicy: Always
        # pod-ийн resource-ийг зааж өгөх хэрэгтэй энэ нь pod-ийг хамаагүй их resource идэх бусад pod-той 
        # resource-ийн зөрчилдөөн үүсэхээс сэргийлэх ба pod scaling хийхэд хэрэгтэй байдаг. 
        resources:                           
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "256Mi"
        # backend-ийг ажиллаж буйг шалгах endpoint бөгөөд хэрвээ энэ fail өгвөл k8s нь pod-ийг restart хийх
        # гэх мэт хэрэгтэй managment явагдана. 
        livenessProbe:
          httpGet:
            path: /livez
            port: 3000
          # rqst явуулахаас хүлээх хугацаа seconds
          initialDelaySeconds: 5
          # давтамж
          periodSeconds: 10
          # rqst хүлээх хугацаа
          timeoutSeconds: 5
          # дарааллан 3 fail ирвэл backend ажиллахгүй байна гэж үзнэ.
          failureThreshold: 3
        # container rqst хүлээн авахад бэлэн эсэхийг шалгана. Удаан асдаг containert тохиромжтой.
        readinessProbe:
          httpGet:
            path: /readyz
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 15
          timeoutSeconds: 5
          failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: dumdadu-back
  namespace: dumdadu
spec:
  type: NodePort
  selector:
    app: dumdadu-back
  ports:
    - protocol: TCP
      port: 80
      nodePort: 30010
      targetPort: 3000
---
# pod scale хийх тохиргоо
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: dumdadu-back-hpa
  namespace: dumdadu
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: dumdadu-back
  minReplicas: 1
  maxReplicas: 5
  # cpu usage нь 70% аас хэтрэхэд scale хийгдэнэ.
  targetCPUUtilizationPercentage: 70
 ```

## Commands

ConfigMap өөрчлөгдөх update хийхэд хэрэгтэй.
```sh
kubectl rollout restart deployment vix-core-service -n vixcore
```

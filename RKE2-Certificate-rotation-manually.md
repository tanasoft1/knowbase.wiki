# Stop RKE2
```
systemctl stop rke2-server
``` 

# Rotate certificates
```
rke2 certificate rotate
```

# Apply new certificates
```
sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
```

# Start RKE2
```
systemctl start rke2-server
```


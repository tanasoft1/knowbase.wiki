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
```
openssl s_client -connect registry.tanasoft.mn:443 -showcerts </dev/null
```

```
sudo cp registry.tanasoft.mn-ca.crt /usr/local/share/ca-certificates/registry.tanasoft.mn-ca.crt
```

```
sudo update-ca-certificates
```

```
sudo systemctl restart rke2-server
```

```
sudo systemctl restart rke2-agent
```


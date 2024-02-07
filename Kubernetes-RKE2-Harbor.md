## Harbor-ийг kubernetes дээр тохируулах


```sh
sudo vim /etc/rancher/rke2/registries.yaml
```

```yaml
configs:
  "registry.tanasoft.mn":
    auth:
      username: admin # this is the registry username
      password: bQaKBfx7w5l3 # this is the registry password
    tls:
      insecure_skip_verify: true
```
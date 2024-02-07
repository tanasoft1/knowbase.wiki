## Harbor-ийг kubernetes дээр тохируулах


```sh
sudo vim /etc/rancher/rke2/registries.yaml
```

```yaml
configs:
  "registry.tanasoft.mn":
    auth:
      username: admin # this is the registry username
      password: password # this is the registry password
    tls:
      insecure_skip_verify: true
```

```bash
sudo systemctl restart rke2-agent.service -> worker node
sudo systemctl restart rke2-server.service -> master node
```
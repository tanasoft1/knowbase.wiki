RKE2 aжиллаж эхлэх үед RKE2 нь /etc/rancher/rke2/ дээр registries.yaml файл байгаа эсэхийг шалгаж, файлд тодорхойлсон config-ийг ашиглахыг контейнерт зааж өгнө. 

Default тохиргоогоороо master (server) node-үүд ажил авахаар байдаг.Тэгэхээр бүх master болон worker node дээр доорх тохиргоог хийнэ. 

`rke2 дээр server node гэсэн байвал master гэсэн үг.`

`rke2 дээр agent гэсэн байвал worker гэсэн үг.`

```sh
sudo su
```

```sh
vim /etc/hosts
```

```sh
192.168.2.50 registry.tanasoft.mn
```

```sh
mkdir /etc/rancher/rke2
```

```sh
cd /etc/rancher/rke2
```

```sh
vim registries.yaml
```

```sh
mirrors:
  docker.io:
    endpoint:
      - "https://registry.tanasoft.mn"
configs:
  "registry.tanasoft.mn":
    auth:
      username: user 
      password: pass
    tls:
      insecure_skip_verify: true
```

хэрвээ master бол

```sh
sudo systemctl restart rke2-server.service
```

хэрвээ worker бол

```sh
sudo systemctl restart rke2-agent.service
```

Docker server дээр суугаагүй бол суулгах

docker user тохиргоо хийх
```sh
sudo usermod -a -G docker <USER>
```

private registry тохируулах server дээр

```sh
sudo vim /etc/hosts
```

Доорх тохиргоог нэмэх

```sh
192.168.2.50 registry.tanasoft.mn
```

docker daemon дээр тохиргоо хийх

```sh
sudo vim /etc/docker/daemon.json
```

```sh
{
    "insecure-registries" : [ "registry.tanasoft.mn" ]
}
```

```sh
systemctl restart docker
```


Service-ээр github runner ажилуулах бол

Хэрвээ github runner ажиллаж байгаа бол зогсоо

```sh 
sudo ./svc.sh install 
```

Асаах

```sh
sudo ./svc.sh start
```

Шалгах

```sh
sudo ./svc.sh status
```

Устгах

```sh
sudo ./svc.sh stop
```

```sh
sudo ./svc.sh uninstall
```
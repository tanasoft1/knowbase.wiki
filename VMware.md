# VMWARE 
Virtual machine үүсгэх болон ubuntu 22.04 дээр `netplan` тохируулах заавар

## Kubernetes [rke2](https://docs.rke2.io/install/quickstart)
Master node үүсгэж байгаа бол доорх үзүүлэлт байхад болно.

|        | CPU | RAM | HARD  |
|--------|-----|-----|-------|
| Бага   | 2   | 4gb | 100gb |
| Хэвийн | 4   | 8gb | 100gb |

Worker node үүсгэж байгаа бол доорх үзүүлэлт байхад болно.

|        | CPU | RAM  | HARD  |
|--------|-----|------|-------|
| Бага   | 6   | 10gb | 250gb |
| Хэвийн | 8   | 16gb | 500gb |



## VMware Network

Network adapter дээрээ VM Network (WAN) сонгох.

## Ubuntu суулгах process

Install OpenSSH cонгох.

Мөн hard хэсэгт бүтэн hard байгаа эсэх `/` root dir дээр.

## Netplan тохируулах

```bash
vim /etc/netplan/00-installer-config.yaml
```

### ens160 үед

```network:
  ethernets:
    ens160:
      addresses:
      - 192.168.2.35/24 -> шинэ хаяг
      gateway4: 192.168.2.99
      nameservers:
        addresses:
        - 59.153.112.2
        - 8.8.8.8
        search: []
  version: 2
```
                        
### ens34 үед

```
network:
  ethernets:
    ens34:
      addresses:
        - 192.168.2.52/24 -> шинэ хаяг
      routes:
        - to: default
          via: 192.168.2.99
      nameservers:
        addresses: [59.153.112.2, 8.8.8.8, 8.8.4.4]
        search: []
      dhcp4: true
  version: 2
```

```bash
sudo netplan apply
```


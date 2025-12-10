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

---

100GB-с өндөр disk-тэй үүсгэж байгаа үед ubuntu default тохиргоогоор 100-г нь ашиглаад үлдсэнийг нь free space хэвээр үлдээдэг тул disk-ээ бүтнээр нь ашиглахын тулд LVG group-ийг check-лэхгүй явна

<img width="1261" height="609" alt="image" src="https://github.com/user-attachments/assets/c02215aa-cd82-4527-b099-0ebdb26f874d" />

Хэрэв дээрхийг хийгээгүй тохиолдолд

```sh
## шалгах
lsblk
df -h

## lvm-гүй
sudo growpart /dev/sda 1
# ext4 filesystem-тэй бол
sudo resize2fs /dev/sda1
# xfs filesystem-тэй бол
sudo xfs_growfs /

## lvm-тэй
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
# ext4 бол
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
# xfs бол
sudo xfs_growfs /mountpoint

## шалгах
lsblk
sudo df -Th
```

## Netplan тохируулах

- Ubuntu installation-ий үеэр тохируулах бол

<img width="774" height="492" alt="image" src="https://github.com/user-attachments/assets/057bdb05-7bc5-4c0a-9c90-b3f976feca71" />



- Ubuntu installation хийсний дараа тохируулах бол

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

### ens33

```yml
network:
  version: 2
  ethernets:
    ens33:
      addresses:
      - "192.168.2.15/24" -> шинэ хаяг
      nameservers:
        addresses:
        - 59.153.112.2
        - 8.8.8.8
        - 8.8.4.4
        search: []
      routes:
      - to: "default"
        via: "192.168.2.99"
```

```bash
sudo netplan apply
sudo netplan apply --debug
```


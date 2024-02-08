# Install

Keepalived суулгах. [keepalived doc](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/load_balancer_administration/ch-initial-setup-vsa)
[config doc](https://keepalived.readthedocs.io/en/latest/configuration_synopsis.html#vrrp-instance-definitions-synopsis)
```sh
sudo apt install keepalived
```

# Config

тохиргоо

```sh
sudo vim /etc/keepalived/keepalived.conf
```

```
vrrp_instance tmaster1 {
    state MASTER 
    interface ens160
    virtual_router_id 101
    priority 100

    virtual_ipaddress {
        192.168.2.80
    }
}
```

* tmaster1 бол vrrp_instance-ийн нэр зохиож өгнө.
* state MASTER  бол state ийн төрөл зэрэг 2 machine асахад шинэ leader сонгоогүй байхад master state тай нь leader болно.
* interface ens160 бол netplan дээрх ethernet netplan дээр ens40 бол адилхан солино.
* virtual_router_id 101 бол All instances should have the same virtual_router_id.
* priority 100 бол өндөр байх тусам их эрх. Их байх тусам leader болно.
* virtual_ipaddress ашиглах ip.

# Start

```sh
sudo service keepalived start
```

# Check

```sh
ip addr | grep 192.168.2.80
```

## 2 дахь machine

```
vrrp_instance tmaster2 {
    state BACKUP
    interface ens160
    virtual_router_id 101
    priority 90

    virtual_ipaddress {
        192.168.2.80
    }
}
```

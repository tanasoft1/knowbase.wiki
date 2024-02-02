# kubernetes 
* zoruilj vmware uusgehed cpu 2 ram 4 hard 100 bhad bolno (master)

network doorh songoh hergetei

Network adapter 1
[VM Network (WAN) (Connected)](https://192.168.2.20/ui/#/host/networking/portgroups/HaNetwork-VM%20Network%20(WAN))

# network tohrigoo buyu ip hayg zooh


vim /etc/netplan/00-installer-config.yaml

ens160 ued doorh

```network:
  ethernets:
    ens160:
      addresses:
      - 192.168.2.35/24
      gateway4: 192.168.2.99
      nameservers:
        addresses:
        - 59.153.112.2
        - 8.8.8.8
        search: []
  version: 2
```
                        
sudo netplan apply


ens34 ued doorh

```
network:
  ethernets:
    ens34:
      addresses:
        - 192.168.2.52/24
      routes:
        - to: default
          via: 192.168.2.99
      nameservers:
        addresses: [59.153.112.2, 8.8.8.8, 8.8.4.4]
        search: []
      dhcp4: true
  version: 2
```




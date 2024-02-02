# kubernetes 
* zoruilj vmware uusgehed cpu 2 ram 4 hard 100 bhad bolno (master)

# This is the network config written by 'subiquity'
network:
  ethernets:
    ens34:
      addresses:
        - 192.168.2.52/24 -> zooh ip address
      routes:
        - to: default
          via: 192.168.2.99 -> host vmware ip
      nameservers:
        addresses: [59.153.112.2, 8.8.8.8, 8.8.4.4]
        search: []
      dhcp4: true
  version: 2

vim /etc/netplan/00-installer-config.yaml

sudo netplan apply

sudo systemctl restart networkd



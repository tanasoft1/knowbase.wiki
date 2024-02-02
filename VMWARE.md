# kubernetes 
* zoruilj vmware uusgehed cpu 2 ram 4 hard 100 bhad bolno (master)

# network tohrigoo buyu ip hayg zooh


vim /etc/netplan/00-installer-config.yaml
ens160 ued doorh
`network:`
  `ethernets:`
    `ens160:`
      `addresses:`
      `- 192.168.2.35/24` -> zooh ip
      `gateway4: 192.168.2.99`
      `nameservers:`
        `addresses:`
        `- 59.153.112.2`
        `- 8.8.8.8`
        `search: []`
  `version: 2`
~                           
sudo netplan apply

ens34 ued doorh
`network:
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
  version: 2`



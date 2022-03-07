1. `sudo vim /etc/netplan/00-installer-config.yaml`
```
# This is the network config written by 'subquity'
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 172.16.50.4/29
      gateway4: 172.16.50.2
      nameservers:
        addresses: [8.8.8.8,1.1.1.1] 

```
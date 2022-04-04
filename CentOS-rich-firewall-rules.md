```
 sudo firewall-cmd [--zone=public] --add-rich-rule='rule family=ipv4 source address=172.16.200.11 service name=ssh accept' --permanent
```
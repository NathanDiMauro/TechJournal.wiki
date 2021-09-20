1. sudo yum install dhcp
2. vi etc/dchp/dchpd.config
3. after the comments add the following code snippet
```
 subnet 10.0.5.0 netmask 255.255.255.0 {
    option routers 10.0.5.2;
    option subnet-mask 255.255.255.0;
    option domain-name "nate.local";
    option domain-name-servers 10.0.5.5;
    range 10.0.5.100 10.0.5.150;
  }
```
4. systemctl start dhcpd
5. systemctl enable dhcpd
1. install isc dhcp server
```
sudo apt install -y isc-dhcp-server
```

2. Edit /etc/dhcp/dhcpd.conf
   * Under `max-lease-time 7200;` add the following
```
default-lease-time 600;
max-lease-time 7200;

subnet 172.16.150.2  netmask 255.255.255.0 {
 range 172.16.150.100 172.16.150.150;
 option routers 172.16.150.2
 option domain-name-servers 172.16.150.3
}
```
3. Restart isc-dhcp-server
```
sudo systemctl restart isc-dhcp-server.service
```
1. VPN-to-LAN firewall
```
set firewall name VPN-to-LAN default-action drop
set firewall name VPN-to-LAN rule 10 action accept
set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11
set firewall name VPN-to-LAN rule 10 destination port 3389
set firewall name VPN-to-LAN rule 10 protocol tcp
set firewall name VPN-to-LAN rule 10 source address 10.0.99.100
```
2. LAN-to-VPN firewall
```
set firewall name LAN-to-VPN default-action drop
set firewall name LAN-to-VPN rule 10 action accept
set firewall name LAN-to-VPN rule 10 state established enable
```
3. Create zone policy
```
set zone-policy zone VPN interface wg0
set zone-policy zone VPN from LAN firewall name LAN-to-VPN
set zone-policy zone LAN from VPN firewall name VPN-to-LAN
```
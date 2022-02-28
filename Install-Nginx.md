1. Make sure box can ping 8.8.8.8
* Change DMZ-to-WAN rule to allow any traffic to box 
2. Install Nginx 
```
sudo apt update
sudo apt install nginx
```
3. Allow traffic to navigate Nginx server hosted on new box on fw01
```
 set firewall name LAN-to-DMZ rule 30 action accept
 set firewall name LAN-to-DMZ rule 30 description "Allow mgmt01 to naviagte to jump nginx"
 set firewall name LAN-to-DMZ rule 30 destination port 80
 set firewall name LAN-to-DMZ rule 30 protocol tcp
 set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11
```
4. Navigate to `http://172.16.50.4:80`

1. `configure`
2. `set firewall name DMZ-TO-LAN default-action drop`
3. `set firewall name DMZ-TO-LAN enable-default-log`
4. `set zone-policy zone DMZ from LAN firewall name LAN-TO-DMZ`
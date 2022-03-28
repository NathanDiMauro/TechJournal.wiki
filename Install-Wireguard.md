### Install Wireguard on host machine
1. Navigate to: [https://www.wireguard.com/install/](https://www.wireguard.com/install/)
2. Click the add tunnel drop down on the left hand side
3. Click add empty tunnel
4. Copy the public key for later

### Configure wg0 on edge01
1. Run the following commands pasting the copied key into public-key-goes-here
```
config
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 peer traveler-nate allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer traveler-nate public-key public-key-goes-here (paste public key)
set interfaces wireguard wg0 port '51820'
run generate pki wireguard key-pair install interface wg0
```
2. copy the newly generated key
3. `commit save`

### Configure wireguard on host machine
1. Right click on tunnel 
2. Choose edit selected tunnel
3. Copy the following tunnel config
```
[Interface]
PrivateKey = (private key)
Address = 10.0.99.100/32

[Peer]
PublicKey = (wg0's public key)
AllowedIPs = 10.0.99.1/32, 172.16.200.0/28
Endpoint = 10.0.17.116:51820
``` 


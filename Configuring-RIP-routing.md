1. Enable rip on an interface

`set protocols rip interface eth2`

2. Advertise the network 

`set protocols rip network 172.16.50.0/29`

3. Enable rip on other router's connecting interface

`set protocols rip interface eth0`

4. Advertise the connecting network 


`set protocols rip network 172.16.200.0/28`
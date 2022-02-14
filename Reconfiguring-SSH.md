1. Change SSH listen address to only listen on MGMT interface
```
config
set service ssh listen-address 172.16.150.[2, 3]
loglevel verbose
commit
save
```
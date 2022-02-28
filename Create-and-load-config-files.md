## Create
1. Create save file
```
config 
save configFile
commit
save
```
2. copy into github
```
config
cat /config/configFile
```

## Load
1. Paste contents of backup github config file into config file on VyOS
```
config
vi /config/configFile
commit 
save
```
2. Load configFile
```
config
load /config/configFile
commit
save
```
``` 
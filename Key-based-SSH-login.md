1. enable ssh on vyos
```
configure 
set service ssh 
commit
save
```
2. generate ssh key on remote machine `ssh-keygen`
4. copy public key to clip board `cat id_rsa.pub`
3. ssh into vyos from remote host `ssh user@vyos.ip [nate@10.0.17.116]`
4. add public ssh keys to user
```
configure
set system login user [nate] authentication public-keys [rw01] key <key> 
set system login user [nate] authentication public-keys [rw01] type ssh-rsa 
commit 
save
```
5. disable  password based ssh login 
```
configure 
set service ssh disable-password-authentication 
commit 
save 
```
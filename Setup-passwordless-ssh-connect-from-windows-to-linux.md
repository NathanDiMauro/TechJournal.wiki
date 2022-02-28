1. Generate key
```
ssh-keygen
```
2. Take the defaults
3. Open C:\Users\[username]/.ssh/id_rsa.pub in notepad
4. Putty to the linux box using password login
5. switch to root
```
sudo -i
```
6. Navigate to password less users home directory
```
cd /home/[user]/.ssh
```
7. Copy key from step 3 into authorized keys 
```
vim authorized_keys
```
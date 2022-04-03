1. Install easy-rsa
```
sudo dnf install epel-release
sudo dnf install easy-rsa
```
2. Make public key infrastructure
```
mkdir ~/easy-rsa
ln -s /usr/share/easy-rsa/3/* ~/easy-rsa/
cd ~/easy-rsa
./easyrsa init-pki
```
3. Create CA
```
sudo dnf install nano
cd ~/easy-rsa
nano vars
```
* Copy following contents into file 
```
~/easy-rsa/vars
set_var EASYRSA_REQ_COUNTRY    "US"
set_var EASYRSA_REQ_PROVINCE   "Vermont"
set_var EASYRSA_REQ_CITY       "Burlington"
set_var EASYRSA_REQ_ORG        "Champlain College"
set_var EASYRSA_REQ_EMAIL      "admin@sec350.net"
set_var EASYRSA_REQ_OU         "SEC350"
set_var EASYRSA_ALGO           "ec"
set_var EASYRSA_DIGEST         "sha512"
```
* After run
```
./easyrsa build-ca
```
* Enter passphrase and hit enter on common name
4. Distibute CA public Cert
```
cat ~/easy-rsa/pki/ca.crt
```
* copy contents of file
* On second system
```
nano /tmp/ca.crt
```
* paste contents of file
```
sudo cp /tmp/ca.crt /usr/local/share/ca-certificates/
update-ca-certificates
```
1. install openssl
```
sudo apt update
sudo apt install openssl
```
2. create request
```
mkdir ~/practice-csr
cd ~/practice-csr
openssl genrsa -out nate-server.key
openssl req -new -key nate-server.key -out nate-server.req
openssl req -new -key nate-server.key -out server.req -subj \
/C=US/ST=Vermont/L=Burlington/O=Champlain\ College/OU=SEC350/CN=nate-server
```
3. copy request to CA
```
scp nate-server.req nate@172.16.200.12:/tmp/nate-server.req
```
4. Sign request on CA
```
cd ~/easy-rsa
./easyrsa import-req /tmp/nate-server.req nate-server
./easyrsa sign-req server nate-server
```
* fill out signing process
5. Send signed CA back to nginx
```
scp pki/issued/nate-server.crt champuser@172.16.50.5:/tmp
scp pki/ca.crt champuser@172.16.50.5:/tmp
```

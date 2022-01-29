## 1.  Install java
```
sudo yum install java-11-openjdk-headless.x86_64
```

## 2. Install mongoDB
* Create file `/etc/yum.repos.d/mongodb-org.repo with the followign contents`
```
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
```
* `sudo yum install mongodb-org`
* Start the service
``` 
sudo systemctl daemon-reload
sudo systemctl enable mongod.service
sudo systemctl start mongod.service
sudo systemctl --type=service --state=active | grep mongod
```
## 3. Install Elastic Search

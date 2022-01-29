## 1.  Install java
```
sudo yum install java-11-openjdk-headless.x86_64
```

## 2. Install mongoDB
* Create file `/etc/yum.repos.d/mongodb-org.repo` with the following contents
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
* `rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch`

* Create file `/etc/yum.repos.d/elasticsearch.repo` with the following contents
```
[elasticsearch-7.x]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```

* sudo yum install elasticsearch-oss

* Modify Elastic search config file
```
$ sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
> cluster.name: graylog
> action.auto_create_index: false
> EOT
```

* Start the service
```
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl restart elasticsearch.service
sudo systemctl --type=service --state=active | grep elasticsearch
```
## 4. Install graylog
* install the Graylog repository configuration and Graylog itself 
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
```

* Get sha2 password using `echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1`

* Edit `/etc/graylog/server/server.conf` to add:
    * `password_secret` random 64 character string
    * `root_password_sha2` from previous step
    * `http_bind_address 172.16.50.5:9000`

* Start the service 
```
sudo systemctl daemon-reload
sudo systemctl enable graylog-server.service
sudo systemctl start graylog-server.service
sudo systemctl --type=service --state=active | grep graylog
```

* `sudo setsebool -P httpd_can_network_connect 1`

* ``$ sudo firewall-cmd --zone=public --add-port=9000/tcp --permanent``
* ``$ sudo firewall-cmd --reload``

## 5. <a href="https://github.com/NathanDiMauro/TechJournal/wiki/Configure-Log-Source">Configure Log Source
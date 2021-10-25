1. run the following comands
```
yum install httpd
firewall-cmd --add-service=http --permanent
firewall-cmd --add-service=https --permanent
firewall-cmd --reload
systemctl start apache
systemctl enable apache
```
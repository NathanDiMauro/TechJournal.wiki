1. log into the graylog server webpage
2. navigate to `systems`/`input`
3. In the `select inputs` drop down menu choose `Syslog UDP`
4. Fill in log source info
5. Allow firewall access through log01
```
sudo firewall-cmd --zone=public --add-port=1514/tcp --permanent``
sudo firewall-cmd --reload
```
6. Add port to client configuration </etc/rsyslog.d/sec350.conf>
7. `systemctl restart rsyslog.service`

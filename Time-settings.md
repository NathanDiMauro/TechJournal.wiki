##  Linux
1. Edit the `/etc/rsyslog.conf` file to comment out the following line
2. ![tech1](https://user-images.githubusercontent.com/43254160/151827360-5b77e078-45d4-4e5e-b000-7ea765e98ade.PNG)
3. `sudo systemctl restart rsyslog.service`
4. Test with following
```
logger -t test whattimeisit
cat /var/log/messages | grep whattimeisit
```
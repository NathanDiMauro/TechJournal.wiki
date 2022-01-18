1. [Allow UDP and TCP 514 for syslog traffic](https://github.com/NathanDiMauro/TechJournal/wiki/Add-port-to-firewall-centOS)
2. In /etc/rsyslog.conf uncomment the two lines after `# Provides UDP syslog reception` & `# Provides TCP syslog reception`
3. `systemctl restart rsyslog`
4. Verify with: `netstat -tupan | grep 514`

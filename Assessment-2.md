1. Get the box set up
   * [Network](https://github.com/NathanDiMauro/TechJournal/wiki/Setting-up-a-network-connection-on-centOS-using-nmtui)
   * [Hostname](https://github.com/NathanDiMauro/TechJournal/wiki/Changing-hostname-on-centOS-using-nmtui)
   * [Named Admin](https://github.com/NathanDiMauro/TechJournal/wiki/Adding-a-new-admin-user-to-centOS)
   * [Join Domian](https://github.com/NathanDiMauro/TechJournal/wiki/Join-linux-machine-to-AD)
   * [DNS](https://github.com/NathanDiMauro/TechJournal/wiki/Add-a-DNS-record-to-Windows-ADD-server)
   * [Secure SSH](https://github.com/NathanDiMauro/TechJournal/wiki/Secure-SSH-on-CentOS)
2. Configure Apache Server
   * [Install Apache](https://github.com/NathanDiMauro/TechJournal/wiki/Install-an-Apache-Server)
   * [Add HTTP to firewall](https://github.com/NathanDiMauro/TechJournal/wiki/Add-http-and-https-to-firewall)
3. Configure blog server
   #### Wordpress
   ##### SQL set up
   * `mysql -u root -p`
   * `create DATABASE wordpress;`
   * `create user wordpressuser@localhost IDENTIFIED BY 'password';`
   * `GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@localhost IDENTIFIED BY 'password';`
   * `FLUSH PRIVILEGES;`
   * `exit`
   ##### Install WordPress
   * 

   #### To do
   * Install a blog and a HTTP server
   * Adjust firewall to allow blog traffic 
   * Demonstrate a working blog




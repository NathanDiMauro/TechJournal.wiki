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
   #### [Wordpress](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7)
   #### [LampStack](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
   #### [Upgrade PHP](https://unihost.com/help/how-to-update-php-centos-7/)
   ##### SQL set up
   * `yum install mariadb-server mariadb`
   * `systemctl start mariadb`
   * `systemctl enable mariadb`
   * `mysql_secure_installation`
   * `mysql -u root -p`
   * `create DATABASE wordpress;`
   * `create user wordpressuser@localhost IDENTIFIED BY 'password';`
   * `GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@localhost IDENTIFIED BY 'password';`
   * `FLUSH PRIVILEGES;`
   * `exit`
   ##### Install WordPress
   * `sudo yum install php-gd`
   * `sudo service httpd restart`
   * `cd ~`
   * `wget http://wordpress.org/latest.tar.gz`
   * `tar xzvf latest.tar.gz`
   * `sudo rsync -avP ~/wordpress/ /var/www/html/`
   * `mkdir /var/www/html/wp-content/uploads`
   * `sudo chown -R apache:apache /var/www/html/*`
   ##### Configure WordPress
   * `cd /var/www/html`
   * `cp wp-config-sample.php wp-config.php`
   * `nano wp-config.php`
   * Configure to the following:
```
    // ** MySQL settings - You can get this info from your web host ** //
    /** The name of the database for WordPress */
    define('DB_NAME', 'wordpress');

    /** MySQL database username */
    define('DB_USER', 'wordpressuser');

    /** MySQL database password */
    define('DB_PASSWORD', 'password');
```
   * on wks02 navigate to: http://blog01
   * configure through portal

   #### To do
   * Install a blog and a HTTP server
   * Adjust firewall to allow blog traffic 
   * Demonstrate a working blog




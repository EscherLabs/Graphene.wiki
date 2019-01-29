### Overview
These instructions are for the installation and initial setup of Graphene on a "vanilla" [RHEL 8](https://developers.redhat.com/rhel8/) (beta) Linux Server.

### Important! Please Read This Before You Begin:
Note that as of the writing of this document, RHEL 8 has not yet been released and RHEL 7/Centos 7 is the preferred production OS.  With that said, these instructions can be adapted to older Red Hat / CentOS releases provided that the PHP/mysql version numbers meet the [minimums specified](https://github.com/EscherLabs/Graphene/blob/master/readme.md).  Doing so will likely require the use of additional and unsupported repositories outside the scope of this document. Also note that for the sake of this tutorial, [SELinux has been disabled](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/security-enhanced_linux/sect-security-enhanced_linux-enabling_and_disabling_selinux-disabling_selinux).

### Install All Supporting Packages
These include PHP (and extensions), MySQL Server, PHP/MySQL, Apache<br>
```
sudo dnf install php.x86_64 php-json.x86_64 php-mbstring.x86_64 php-xml.x86_64 mysql-server.x86_64 php-mysqlnd.x86_64 httpd.x86_64
```

### Install Composer
[Follow the steps here to install composer](https://getcomposer.org/download/)<br>
Note: At the conclusion of this step, it is assumed that the "composer" command is available within your PATH and has been remapped from "composer.phar"

### Clone the Git Repository
```
cd /var/www
sudo git clone https://github.com/EscherLabs/Graphene.git
```

### Make Directories Writeable by the Apache User
```
sudo chown -R apache storage/
sudo chown -R apache bootstrap/cache/
```
### Install Dependencies with Composer
```
sudo composer install
```

### Create the Apache VHost for Graphene
Note: Feel free to do this with nano or vi or your favorite text editor of choice!
```
sudo cat > /etc/httpd/conf.d/graphene.conf
<VirtualHost *:80>
     DocumentRoot /var/www/Graphene/public
     UserDir disable
     CustomLog logs/graphene_access_log combined
     ErrorLog logs/graphene_error_log
     <Directory /var/www/Graphene/public>
         AllowOverride All
     </Directory>
</VirtualHost>
```
Note: If you have set up a DNS Record which points back to this server/server IP and/or this server will host multiple websites, now is a good time to add a `ServerName my.server.com` directive to the graphene.conf file.

### Start Relevant Services (mysqld/httpd)
```
sudo service mysqld start
sudo apachectl restart
```

### Open A Web Browser, and Perform Additional Setup
In a web browser, visit [http://localhost](http://localhost) or visit the correct domain name associated with this server.  Note: If you intend to set up a domain name for this server, you should do that now before moving on to the next steps, as trying to fix this later may be more difficult than expected.

### You're Finished!
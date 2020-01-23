These instructions are for the installation and initial setup of Graphene on a "vanilla" [RHEL 8](https://developers.redhat.com/rhel8/) (beta) Linux Server.

Note that as of the writing of this document, RHEL 8 has not yet been released and RHEL 7/Centos 7 is the preferred production OS.  With that said, these instructions can be adapted to older Red Hat / CentOS releases provided that the PHP/mysql version numbers meet the [minimums specified](https://github.com/EscherLabs/Graphene#dependencies).  Doing so will likely require the use of additional and unsupported repositories outside the scope of this document. Also note that for the sake of this tutorial, [SELinux has been disabled](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/security-enhanced_linux/sect-security-enhanced_linux-enabling_and_disabling_selinux-disabling_selinux).

| Table of Contents |
|-------------------|
| [Video Tutorial](#video) |
| [Install All Supporting Packages](#packages) |
| [Install Composer](#composer) |
| [Clone the Git Repository](#git) |
| [Make Directories Writeable by the Apache User](#permissions) |
| [Install Dependencies with Composer](#composer) |
| [Create the Apache VHost for Graphene](#apache) |
| [Start Relevant Services (mysqld/httpd)](#services) |
| [Open A Web Browser, and Perform Additional Setup](#browser) |

### <a name="video"></a>Video Tutorial<br>
<a href="https://www.youtube.com/watch?v=mnrIoTA7njI"><img width="600" src="https://img.youtube.com/vi/mnrIoTA7njI/maxresdefault.jpg"></a>

### <a name="packages"></a>Install All Supporting Packages
These include PHP (and extensions), MySQL Server, PHP/MySQL, Apache<br>
```shell
sudo dnf install php.x86_64 php-json.x86_64 php-mbstring.x86_64 php-xml.x86_64 mysql-server.x86_64 php-mysqlnd.x86_64 httpd.x86_64 git nodejs.x86_64
```

### <a name="composer"></a>Install Composer
[Follow the steps here to install composer](https://getcomposer.org/download/)<br>
Note: At the conclusion of this step, it is assumed that the "composer" command is available within your PATH and has been remapped from "composer.phar".  You can likely achieve this by executing the following command after a standard composer install:<br>
`sudo cp composer.phar /usr/local/bin/composer`

### <a name="git"></a>Clone the Git Repository
```shell
cd /var/www
sudo git clone https://github.com/EscherLabs/Graphene.git
```

### <a name="permissions"></a>Make Directories Writeable by the Apache User
```shell
cd /var/www/Graphene
sudo chown -R apache storage/
sudo chown -R apache bootstrap/cache/
```
### <a name="dependencies"></a>Install Dependencies with Composer
```shell
cd /var/www/Graphene
sudo composer install
```

### <a name="apache"></a>Create the Apache VHost for Graphene
Create the following file with your favorite text editor: `/etc/httpd/conf.d/graphene.conf`<br>
```apache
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

### <a name="services"></a>Start Relevant Services (mysqld/httpd)
```shell
sudo service mysqld start
sudo apachectl restart
```

### <a name="browser"></a>Open A Web Browser, and Perform Additional Setup
In a web browser, visit [http://localhost](http://localhost) or visit the correct domain name associated with this server.  Note: If you intend to set up a domain name for this server, you should do that now before moving on to the next steps, as trying to fix this later may be more difficult than expected.

### You're Finished!
You're all set.  If you wish to make changes to the apache server (enable HTTPS/etc) you can do so by modifying the `/etc/httpd/conf.d/graphene.conf` file.  All other configurations (`/etc/php.ini`,etc) follow standard linux systems administration processes and are not documented here.  

### Optional Additional Configurations
Configure mysql and httpd to start at boot:
```shell
sudo systemctl enable mysqld
sudo systemctl enable httpd
```
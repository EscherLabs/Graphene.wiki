### Overview
These instructions are for the installation and initial setup of Graphene on a "vanilla" [RHEL 8](https://developers.redhat.com/rhel8/) (beta) Linux Server.

### Important! Please Read This Before You Begin:
Note that as of the writing of this document, RHEL 8 has not yet been released and RHEL 7/Centos 7 is the preferred production OS.  With that said, these instructions can be adapted to older Red Hat / CentOS releases provided that the PHP/mysql version numbers meet the [minimums specified](https://github.com/EscherLabs/Graphene/blob/master/readme.md).  Doing so will likely require the use of additional and unsupported repositories outside the scope of this document. Also note that for the sake of this tutorial, [SELinux has been disabled](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/security-enhanced_linux/sect-security-enhanced_linux-enabling_and_disabling_selinux-disabling_selinux).

### Install All Supporting Packages
These include PHP, MySQL (Server), PHP/MySQL, Apache<br>
`sudo dnf install php.x86_64 mysql-server.x86_64 php-mysqlnd.x86_64 httpd.x86_64`

### Clone the Git Repository
`cd /var/www`<br>
`sudo git clone https://github.com/EscherLabs/Graphene.git`

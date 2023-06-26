  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Daloradius  
|[01 Synoptic](./101DaloRadius)|[02 Network](./102Network)|03 Daloradius|[04 Selinux](./104Selinux)|[05 Backup](./105Backup)|[06 GnomeShell](./106GnomeShell)| [7 Accounting](./107Accounting)|  
|:---|:---|:---|:---|:---|:---|:---|    
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  | 
# 3. Daloradius.  
## 3.1 Apache.  
`dnf install httpd`  
`systemctl enable --now httpd`  
##   3.2 MariaDB.  
Mariadb update in addition to deposits.  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash`  
`dnf update`  
`dnf install  MariaDB-server`  
`systemctl enable --now mariadb`  
```
It is the version MariaDB 11.0.2.  
The mysql command is replaced by mariadb.  
If you want to use the MySQL command, you must install MariaDB-client-compat.  
```    
 Secure mariadb.  
 `mariadb-secure-installation`  
 ```  
 For this example, the root password will be `X2m56AB50`.  
  
Enter current password for root (enter for none):  
OK, successfully used password, moving on...  
Switch to unix_socket authentication [Y/n] n  
 ... skipping.  
You already have your root account protected, so you can safely answer 'n'.  
Change the root password? [Y/n] y  
New password: X2m56AB50!  
 ... Success!  
Remove anonymous users? [Y/n] y  
 ... Success!  
Disallow root login remotely? [Y/n] y  
 ... Success!  
Remove test database and access to it? [Y/n] y  
 - Dropping test database...  
 ... Success!  
 - Removing privileges on test database...  
 ... Success!  
Reload privilege tables now? [Y/n] y  
 ... Success!  
Cleaning up...  
All done!  
```  
## 3.3 Php.  
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-9.1.rpm`  
Choose php version 8.  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.0.  
`dnf module enable php:remi-8.0`  
`dnf install -y php-fpm  php-mbstring php-mysqlnd php-gd php-opcache php-json php-curl php-zip php-xml php-bz2 php-intl php-gmp php-pgsql php-pear`    
`systemctl enable --now php-fpm`  
## 3.4 Pear.  
PEAR (for PHP Extension and Application Repository) is a  collection of PHP libraries.  
`https://github.com/lirantal/daloradius`.  
  
PEAR package DB in order to access the database.  
To install it, execute at the command line :  
`pear install DB  MDB2`  
  
PEAR packages Mail and Mail_Mime to send notifications by email.  
To install them, execute at the command line:  
`pear install -a Mail`  
`pear install -a Mail_Mime`  
  
  
## 3.5 Freeradius.  
We need to retrieve sql files from freeradius.  
`dnf install freeradius  freeradius-msql`  

Remarks.  
Almalinux for reasons i don't know, put the freeradius-mysql package in the Devel.  
`wget -P /tmp https://mirror.chpc.utah.edu/pub/almalinux/9/devel/x86_64/os/Packages/freeradius-mysql-xxx.x86_64.rpm`  
`rpm -ivh /tmp/freeradius-mysql-xxx.x86_64.rpm`  
  
## 3.6 Database.  
Create the sqlradius  database and its administrator sqlradius.  
Example, the sqlradius password is `D51mAB59!`.  
`mariadb -u root -p`  
```  
MariaDB [(none)]> create database sqlradius;  
MariaDB [(none)]> grant all privileges on sqlradius.* to 'sqlradius'@'localhost'  identified by 'D51mAB59!';  
MariaDB [(none)]> flush privileges;  
MariaDB [(none)]>  exit  
```  
Import the Radius mysql schema in the sqlradius database.  
`mariadb -u root -p sqlradius < /etc/raddb/mods-config/sql/main/mysql/schema.sql`  
  
Check.  
`mariadb -u root -p`  
```  
MariaDB [(none)]> use sqlradius;  
MariaDB [sqlradius]> show tables;  
  
+---------------------+  
| Tables_in_sqlradius |  
+---------------------+  
| nas                 |  
| radacct             |  
| radcheck            |  
| radgroupcheck       |  
| radgroupreply       |  
| radpostauth         |  
| radreply            |  
| radusergroup        |  
+---------------------+  
```  
## 3.7 Remove Freeradius.  
`dnf remove freeradius-mysql freeradius`  
  
## 3.8 Daloradius.  
`wget -P /opt https://github.com/lirantal/daloradius/archive/refs/tags/1.3.tar.gz`  
  
`tar -xvf  /opt/1.3.tar.gz -C /var/www/html --one-top-level=daloradius --strip-components 1`  
  
`chown -R apache:apache /var/www/html/daloradius`  
  
`cp /var/www/html/daloradius/library/daloradius.conf.php.sample /var/www/html/daloradius/library/daloradius.conf.php`  
  
`chown apache:apache /var/www/html/daloradius/library/daloradius.conf.php`  
  
`chmod 664 /var/www/html/daloradius/library/daloradius.conf.php`  
  
Import the daloradius mysql schema in the sqlradius database.  
`cd /var/www/html/daloradius`  
`mariadb -u root -p sqlradius < contrib/db/fr2-mysql-daloradius-and-freeradius.sql`  
`mariadb -u root -p sqlradius < contrib/db/mysql-daloradius.sql`  
  
`vi /var/www/html/daloradius/library/daloradius.conf.php`  
  
```  
$configValues['CONFIG_DB_HOST'] = 'localhost';  
$configValues['CONFIG_DB_PORT'] = '3306';  
$configValues['CONFIG_DB_USER'] = 'sqlradius';  
$configValues['CONFIG_DB_PASS'] = 'D51mAB59!';  
$configValues['CONFIG_DB_NAME'] = 'sqlradius';  
```  
  
## 3.9 First daloradius acces.  
`systemctl restart httpd`  
  
`http://daloradius.ol26modk.com/daloradius`  
Login : administrator  
Password : radius  
  
## 3.10 Apache(s).  
### 3.10.1 Create certificates.  
I need:  
/etc/ssl/certs/daloradius.crt (to be created).  
/etc/ssl/certs/CA.crt  (already exists).  
/etc/ssl/private/daloradius.key (to be created).  
Repeat the [TemplateVM/certificate chapter 6.3.1](../../TemplateVM/wiki/06Certificates) procedure to create daloradius.key and daloradius.crt.  
```  
openssl genrsa  -out /etc/ssl/private/daloradius.key 4096  
openssl req -new  -days 365 -key /etc/ssl/private/daloradius.key -out /etc/ssl/certs/daloradius.csr  
openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/daloradius.crt -in /etc/ssl/certs/daloradius.csr  
```  
`chmod 400 /etc/ssl/certs/*`  
`chmod 400 /etc/ssl/private/*`  
  
### 3.10.2 SSL module for apache.  
`dnf install mod_ssl`  
### 3.10.3 Configure apache(s).  
Apache custom reconfiguration.  
  
- Site configuration folder.  
`mkdir /etc/httpd/sites-available`  
- Folder of sites taken into account by apache.  
`mkdir /etc/httpd/sites-enabled`  
- Moved the default ssl.conf file.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available/ssl_ori.conf`  
```  
Be careful after update httpd.  
Update httpd restore `/etc/httpd/conf.d/ssl.conf`.  
mv /etc/httpd/conf.d/ssl.conf  /etc/httpd/sites_available/ssl_ori.conf_new  
```  
- Configure httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
```  
#Add the line "Listen 443  after "Listen 80".  
Listen 80  
Listen 443  
# Add at the end of the file.  
Include /etc/httpd/sites-enabled  
```  
## 3.10.4 daloradius(s).  
`vi /etc/httpd/sites-available/daloradius.conf`  
```  
                 ##  Virtualhost listening to port 80  
       <VirtualHost *:80>  
                 ## Server name to which the VHOST must answer  
       ServerName daloradius.ol26modk.com  
                 ## redirection to https  
       redirect permanent  /  https://daloradius.ol26modk.com/  
       </VirtualHost>  
  
       <VirtualHost *:443>  
                 ## Server name to which the VHOST must answer  
       ServerName daloradius.ol26modk.com  
                 ## mail du webmaster  
       ServerAdmin support@ol26modk.com  
                 ## Site file root  
       DocumentRoot /var/www/html/  
                 ## Site launch files  
       DirectoryIndex index.php index.htm index.html  
  
                  # Logs files for Apache  
       CustomLog "/var/log/httpd/daloradius-access_log" combined  
       ErrorLog  "/var/log/httpd/daloradius-error_log"  
  
                  # strongest security  
       SSLProtocol all -SSLv2 -SSLv3  
       SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
       SSLHonorCipherOrder on  
  
                  # files where the certificates are  
                  # /etc/ssl link to /etc/pki/tls/  
       SSLCertificateFile   /etc/ssl/certs/daloradius.crt  
       SSLCertificateKeyFile  /etc/ssl/private/daloradius.key  
                  #SSLCertificateChainFile  
       SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
                 ## Definition of rights on the file  
       <Directory /var/www/html/daloradius>  
                 ## Options chosen  
       Options +FollowSymLinks -Indexes  -ExecCGI  
                 ## The none option does not allow htaccess in a site  
       AllowOverride   all  
                  ## we allow everyone  
                  # Require all granted  
                  ## order for prohibitions, authorizations  
       Order deny,allow  
                 ## total prohibition  
       Deny from all  
                 ## authorizes everything  
       Allow from all  
                 ## Authorizes the Group Apache  
                 #Allow  from group teacher  
                 ## authorizes subnets  
       Require ip  192.168.20.0/29 192.168.80.0/24 192.168.90.0/24 192.168.70.0/24  
                 ## Ensure the upper file safety settings  
       Satisfy all  
                 ## Find of rights definitions  
       </Directory>  
                 ##End of the definition of VHOST  
    </VirtualHost>  
  
```  
Create the link of the daloradius.conf file in the sites-enabled folder.  
`ln -s /etc/httpd/sites-available/daloradius.conf /etc/httpd/sites-enabled/daloradius.conf`  
  
`systemctl restart  httpd`  
`systemctl status   httpd`  
  
`https://daloradius.ol26modk.com/daloradius`  
Login : administrator  
Password : radius  
  
## 3.11 Mysql(s).  
### 3.11.1 Principle.  
Mysql exchanges between freeradius and daloradius are not encrypted.  
The user and password accounts are in clear text.  
I didn't quite understand the procedures to encrypt mysql from my colleagues on the internet.  
Unless I'm mistaken, it works fine with the following.  
IMPORTANT : The Authority Certificate (CA) is the same for freeradius and daloradius.  
## 3.11.2 Create the remote user.  
User admsql is the account used by freeradius (Ip 192.168.50.41) to connect to the sqlradius database hosted on the daloradius server (192.168.70.41).  
  
`mariadb -u root -p`  
```  
USE sqlradius;  
MariaDB [sqlradius]> GRANT ALL PRIVILEGES on sqlradius.* to 'admsql'@'192.168.50.41'  identified by '641fqAB4d';  
MariaDB [sqlradius]> FLUSH PRIVILEGES;  
MariaDB [sqlradius]> select user,host from mysql.user;  
+-------------+---------------+  
| User        | Host          |  
+-------------+---------------+  
| PUBLIC      |               |  
| admsql      | 192.168.50.41 |  
| mariadb.sys | localhost     |  
| mysql       | localhost     |  
| root        | localhost     |  
| sqlradius   | localhost     |  
+-------------+---------------+  
MariaDB [sqlradius]>exit  
```  
## 3.11.3 MySQL SSL.  
Take over the certificates already created.  
`/etc/pki/tls/certs/daloradius.crt`.  
`/etc/pki/tls/certs/CA.crt`.  
`/etc/pki/tls/private/daloradius.key`.  
  
`vi /etc/mysql/my.cnf`  
Add or modify.  
```  
[mysqld]  
ssl-ca=/etc/pki/tls/certs/CA.crt  
ssl-cert=/etc/pki/tls/certs/daloradius.crt  
ssl-key=/etc/pki/tls/private/daloradius.key  
```  
Give permissions for mysql.  
`chmod 400 /etc/pki/tls/private/*`  
`chmod 400 /etc/pki/tls/certs/*`  
  
`setfacl -R -m u:mysql:r /etc/pki/tls/private/*`  
`setfacl -R -m u:mysql:r /etc/pki/tls/certs/*`  
  
`systemctl  restart mariadb `  
  
Check.  
`mariadb -u root -p`  
```  
MariaDB [mysql]> show variables LIKE "%ssl%";  
+---------------------+-------------------------------------+  
| Variable_name       | Value                               |  
+---------------------+-------------------------------------+  
| have_openssl        | YES                                 |  
| have_ssl            | YES                                 |  
| ssl_ca              | /etc/pki/tls/certs/CA.crt           |  
| ssl_capath          |                                     |  
| ssl_cert            | /etc/pki/tls/certs/daloradius.crt   |  
| ssl_cipher          |                                     |  
| ssl_crl             |                                     |  
| ssl_crlpath         |                                     |  
| ssl_key             | /etc/pki/tls/private/daloradius.key |  
| version_ssl_library | OpenSSL 3.0.1 14 Dec 2021           |  
+---------------------+-------------------------------------+  
```  
Require ssl connection for `admsql@192.168.50.41`.  
`mariadb -u root -p`  
```  
ALTER USER "admsql"@"192.168.50.41" REQUIRE SSL;  
FLUSH PRIVILEGES;  
```  
Check.  
`mariadb -u root -p`  
```  
SELECT USER,host,ssl_type FROM mysql.user;  
+-------------+---------------+----------+  
| User        | Host          | ssl_type |  
+-------------+---------------+----------+  
| mariadb.sys | localhost     |          |  
| root        | localhost     |          |  
| mysql       | localhost     |          |  
| PUBLIC      |               |          |  
| sqlradius   | localhost     |          |  
| admsql      | 192.168.50.41 | ANY      |  
+-------------+---------------+----------+  
```  
  
## 3.12 Test connection from freeradius server.  
[<username>@freeradius]$`mariadb -u admsql  -p -h daloradius.ol26modk.com`  
```  
MariaDB [(none)]> \s  
Current user:           admsql@freeradius.ol26modk.com  
SSL:                    Cipher in use is TLS_AES_256_GCM_SHA384  
```  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  

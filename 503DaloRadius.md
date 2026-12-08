[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/Daloradius  
|[01- Synoptic](./501DaloRadius)|[02 Network](./502Network)|03 Daloradius|[04 Selinux](./504Selinux)|  
|:---|:---|:---|:---|  
|[05 Backup](./505Backup)|[06 GnomeShell](./506GnomeShell)|[07 Accounting](./507Accounting)|  
  
  
|[FreeRadius](./401FreeRadius)|[OpenLdap](./601OpenLdap)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
# 3. Daloradius.  
##   3.1 MariaDB.  
It is the version MariaDB 12.3.4  
Preferably choose the LTS versions of MariaDB.  
Mariadb update added to the repositories.  
  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash -s  -- --mariadb-server-version=12.3.4`  
 `dnf update`  
`dnf install MariaDB-server`  
`systemctl enable --now mariadb`  
  
Secure MariaDB.  
Example for root password: `X2m56AB50!`  
  
 Secure mariadb.  
 `mariadb-secure-installation`  
 ```  
 For this example, the root password will be `X2m56AB50!`.  
  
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
  
Root password required.  
`mariadb -u root -p mysql`  
Enter.  
`alter user 'root'@'localhost' identified by 'X2m56AB50!';`  
`exit`  
  
  
## 3.2 Php.  
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-10.2.rpm`  
`dnf update`  
Choose php version 8.6.  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.6.  
`dnf module enable php:remi-8.6`  
`dnf install -y php-fpm  php-mbstring php-mysqlnd php-gd php-pdo php-opcache php-json php-curl php-zip php-xml php-bz2 php-intl php-gmp php-pgsql php-pear php-cli`  
`systemctl enable --now php-fpm`  
## 3.3 Pear.  
  
PEAR packages Mail and Mail_Mime to send notifications by email.  
To install them, execute at the command line:  
`pear channel-update pear.php.net`  
`pear install --alldeps Mail Mail_Mime`  
  
  
## 3.4 Freeradius.  
We need to retrieve sql files from freeradius.  
We need to temporarily install the freeradius packages.  
`subscription-manager repos --enable codeready-builder-for-rhel-10-$(arch)-rpms`  
`dnf install freeradius  freeradius-mysql`  
  
## 3.5 Database.  
Create the sqlradius  database and its administrator sqlradius.  
Example, the sqlradius password is `D51mAB59!`.  
`mariadb -u root -p`  
```  
create database sqlradius;  
grant all privileges on sqlradius.* to 'sqlradius'@'localhost'  identified by 'D51mAB59!';  
flush privileges;  
exit  
```  
Import the Radius mysql schema in the sqlradius database.  
`mariadb -u root -p sqlradius < /etc/raddb/mods-config/sql/main/mysql/schema.sql`  
  
Check.  
`mariadb -u root -p`  
```  
use sqlradius;  
show tables;  
  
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
## 3.6 Remove Freeradius.  
`dnf remove freeradius-mysql freeradius`  
  
## 3.7 Nginx (SSL).  
  
`dnf install nginx`  
Delete IPv6 and change root.  
`vi /etc/nginx/nginx.conf`  
```  
  listen 80;  
  # listen       [::]:80;  
  root         /var/www/html;  
 ```  
`systemctl enable --now   nginx`  
`systemctl status nginx`  
  
Change apache group by nginx.  
`cd /var/lib/php`  
`chgrp -R nginx opcache`  
`chgrp -R nginx  session`  
`chgrp -R nginx wsdlcache`  
  
  
Change user and group by nginx.  
`vi /etc/php-fpm.d/www.conf`  
```  
user : nginx  
group : nginx  
```  
Restart php-fpm and nginx services.  
`systemctl restart php-fpm`  
`systemctl restart nginx`  
  
Nginx custom reconfiguration.  
 - Site configuration files.  
`mkdir /etc/nginx/sites-available`  
 - Directory of sites handled by Nginx.  
`mkdir /etc/nginx/sites-enabled`  
  
- Configure nginx.conf.  
Edit nginx.conf  
Before making a backup of your nginx.conf.  
` cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf_http`  
Erase nginx.conf.  
` > /etc/nginx/nginx.conf`  
Edit nginx.conf.  
`vi /etc/nginx/nginx.conf`  
```  
# For more information on configuration, see:  
#   * Official English Documentation: http://nginx.org/en/docs/  
#   * Official Russian Documentation: http://nginx.org/ru/docs/  
  
user nginx;  
worker_processes auto;  
error_log /var/log/nginx/error.log;  
pid /run/nginx.pid;  
  
# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.  
include /usr/share/nginx/modules/*.conf;  
  
events {  
    worker_connections 1024;  
}  
  
http {  
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '  
                      '$status $body_bytes_sent "$http_referer" '  
                      '"$http_user_agent" "$http_x_forwarded_for"';  
  
    access_log  /var/log/nginx/access.log  main;  
  
# -- nginx paranoia--  
    #The values below may generate 403 errors  
    client_body_buffer_size 1m;  
    client_max_body_size    1m;  
    large_client_header_buffers 4 8k;  
  
    # Prevent clickjacking attacks  
    add_header X-Frame-Options "SAMEORIGIN" always;  
  
    # Add an HSTS header to your nginx server  
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains; always";  
  
    # Cross-site scripting protection  
    add_header X-XSS-Protection "1; mode=block";  
  
    # Prevention of MIME confusion-based attacks  
    add_header X-Content-Type-Options "nosniff" always;  
  
    #  Hide X-Powered-By header  
    proxy_hide_header X-Powered-By;  
  
    # Referrer policy  
    add_header Referrer-Policy "origin-when-cross-origin" always;  
  
    #--End  nginx paranoia --  
  
    server_tokens      off;  
    sendfile            on;  
    tcp_nopush          on;  
    tcp_nodelay         on;  
    keepalive_timeout   65;  
    types_hash_max_size 4096;  
  
    include             /etc/nginx/mime.types;  
    default_type        application/octet-stream;  
  
    # Load modular configuration files from the /etc/nginx/conf.d directory.  
    # See http://nginx.org/en/docs/ngx_core_module.html#include  
    # for more information.  
    include /etc/nginx/conf.d/*.conf;  
    include /etc/nginx/sites-enabled/*;  
}  
```  
`systemctl restart nginx`  
  
- Certificat.  
I need:  
/etc/ssl/certs/daloradius-ecc.crt (to generate).  
/etc/ssl/certs/CA-radius-ecc.crt (to import from freeradius).  
/etc/ssl/private/CA-radius-ecc.key (to import from freeradius).  
/etc/ssl/private/daloradius-ecc.key (to generate).  
  
__IMPORTANT__ The CA-radius-ecc.crt and CA-radius-ecc.key of the Daloradius server must be the __same__ as the CA-radius-ecc.crt and CA-radius-ecc.key of the freeradius server.  
  
 Repeat the [TemplateVM/certificate chapter 6.3.1](../../TemplateVM/wiki/106Certificates) procedure to create daloradius.key and daloradius.crt.  
  
Modify the private key and the certificate authority (CA) certificate in the openssl.cnf file.  
`cp  /etc/pki/tls/openssl.cnf_ecc  /etc/pki/tls/openssl.cnf_radius-ecc`  
`vi /etc/pki/tls/openssl.cnf_radius-ecc`  
```  
certificate     = $dir/certs/CA-radius-ecc.crt  # The CA certificate  
private_key     = $dir/private/CA-radius-ecc.key  # The private key  
```  
copy "openssl.cnf_radius-ecc" and overwrite "openssl.cnf".  
` cp /etc/pki/tls/openssl.cnf_radius-ecc   /etc/pki/tls/openssl.cnf`  
  
  
`openssl ecparam -genkey -name prime256v1 -noout -out /etc/ssl/private/daloradius-ecc.key`  
`openssl req -new  -days 365 -key /etc/ssl/private/daloradius-ecc.key -out /etc/ssl/certs/daloradius-ecc.csr`  
```  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:ol26modk  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:daloradius.ol26modk.com  
Email Address []:support@ol26modk.com  
```  
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/daloradius-ecc.crt -in /etc/ssl/certs/daloradius-ecc.csr`  
  
```  
chmod 400 /etc/ssl/private/daloradius-ecc.key  
chmod 400 /etc/ssl/certs/daloradius-ecc.crt  
chmod 400 /etc/ssl/certs/CA-radius-ecc.crt  
```  
Add permission nginx.  
```  
setfacl  -m u:nginx:r  /etc/pki/tls/private/daloradius-ecc.key  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/daloradius-ecc.crt  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/CA-radius-ecc.crt  
```  
- daloradius.conf  
  
Edit daloradius-users.conf.  
` vi /etc/nginx/sites-available/daloradius-users.conf`  
 Be careful,only the subnets `127.0.0.1  , 192.168.20.0/24 and 192.168.80.0/24` are allowed.  
```  
server {  
        listen       80;  
#        listen       [::]:80;  
        server_name  daloradius.ol26modk.com;  
  
         # redirect to https  
         return 301 https://$host$request_uri;  
        }  
## Settings for a TLS enabled server.  
#  
server {  
         listen       443 ssl;  
         http2 on;  
         server_name  daloradius.ol26modk.com;  
         root         /var/www/html/daloradius/app/users;  
  
         access_log /var/log/nginx/daloradius/users/access.log;  
         error_log  /var/log/nginx/daloradius/users/error.log;  
  
         index  index.php index.html;  
#  
         ssl_certificate "/etc/ssl/certs/daloradius-ecc.crt";  
         ssl_certificate_key "/etc/ssl/private/daloradius-ecc.key";  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_ciphers PROFILE=SYSTEM;  
         ssl_prefer_server_ciphers on;  
#        # Load configuration files for the default server block.  
         include /etc/nginx/default.d/*.conf;  
#  
# Be careful,only the subnets below are allowed.  
# restrictions access  daloradius  
        location / {  
        try_files $uri $uri/ /index.php;  
        allow 127.0.0.1;  
        allow 192.168.70.41;  
        allow 192.168.20.0/24;  
        allow 192.168.80.0/24;  
        deny all;  
        }  
  
### Connecting NGINX to PHP FPM  
               location ~ ^/(.+\.php)$ {  
               try_files $uri =404;  
               fastcgi_pass unix:/run/php-fpm/www.sock;    
               fastcgi_index index.php;     
               fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;     
               include /etc/nginx/fastcgi_params;  
                }  
  
# Block wget user agent  
              if ($http_user_agent ~* (wget|curl) ) {  
              return 403;  
              }  
  
# block access to files starting with.  
  
              if ($request_uri ~* "\.\.") {  
              return 403;  
              }  
  
              location ~ /\. {  
              deny all; access_log off;  
              log_not_found off;  
              }  
  
              error_page 404 /404.html;  
              location = /40x.html {  
              }  
#  
               error_page 500 502 503 504 /50x.html;  
              location = /50x.html {  
              }  
  
       charset utf8;  
 }  
```  
  
Edit daloradius-operators.conf.  
` vi /etc/nginx/sites-available/daloradius-operators.conf`  
 Be careful,only the subnets `127.0.0.1  , 192.168.20.0/24 and 192.168.80.0/24` are allowed.  
```  
server {  
        listen       8000;  
#        listen       [::]:80;  
        server_name  daloradius.ol26modk.com;  
  
         # redirect to https  
         return 301 https://$host:8443$request_uri;  
        }  
## Settings for a TLS enabled server.  
#  
server {  
         listen      8443  ssl;  
         http2 on;  
         server_name  daloradius.ol26modk.com;  
  
         root         /var/www/html/daloradius/app/operators;  
  
          access_log /var/log/nginx/daloradius/operators/access.log;  
          error_log  /var/log/nginx/daloradius/operators/error.log;  
  
         index  index.php index.html;  
#  
         ssl_certificate "/etc/ssl/certs/daloradius-ecc.crt";  
         ssl_certificate_key "/etc/ssl/private/daloradius-ecc.key";  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_ciphers PROFILE=SYSTEM;  
         ssl_prefer_server_ciphers on;  
#        # Load configuration files for the default server block.  
         include /etc/nginx/default.d/*.conf;  
#  
# Be careful,only the subnets below are allowed.  
# restrictions access  daloradius  
        location / {  
        try_files $uri $uri/ /index.php;  
        allow 127.0.0.1;  
        allow 192.168.70.41;  
        allow 192.168.20.0/24;  
        allow 192.168.80.0/24;  
        deny all;  
        }  
  
### Connecting NGINX to PHP FPM  
               location ~ ^/(.+\.php)$ {  
               try_files $uri =404;  
               fastcgi_pass unix:/run/php-fpm/www.sock;  
               fastcgi_index index.php;  
               fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;  
               include /etc/nginx/fastcgi_params;  
                }  
  
# Block wget user agent  
              if ($http_user_agent ~* (wget|curl) ) {  
              return 403;  
              }  
  
# block access to files starting with.  
  
             if ($request_uri ~* "\.\.") {  
             return 403;  
             }  
  
             location ~ /\. {  
             deny all; access_log off;  
             log_not_found off;  
             }  
  
              error_page 404 /404.html;  
              location = /40x.html {  
              }  
#  
              error_page 500 502 503 504 /50x.html;  
             location = /50x.html {  
              }  
              charset utf8;  
}  
  
```  
  
Create the link of the postfixadmin-users.conf file in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/daloradius-users.conf /etc/nginx/sites-enabled/daloradius-users.conf`  
Create the link of the postfixadmin-operators.conf file in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/daloradius-operators.conf /etc/nginx/sites-enabled/daloradius-operators.conf`  
  
Create the log directories.  
`mkdir -p /var/log/nginx/daloradius/{users,operators}`  
  
`systemctl restart nginx`  
  
  
### 3.8 Daloradius.  
  
`wget -P /opt https://github.com/lirantal/daloradius/archive/refs/tags/2.4.tar.gz`  
  
`tar -xvf  /opt/2.4.tar.gz -C /var/www/html --one-top-level=daloradius --strip-components 1`  
  
`chown -R nginx:nginx /var/www/html/daloradius`  
  
`cd /var/www/html/daloradius/app/common/includes`  
  
`cp daloradius.conf.php.sample daloradius.conf.php`  
  
`chown nginx:nginx daloradius.conf.php`  
  
`chmod 664  daloradius.conf.php`  
  
Import the daloradius mysql schema in the sqlradius database.  
`cd /var/www/html/daloradius/contrib/db`  
`mariadb -u sqlradius -p sqlradius < fr3-mariadb-freeradius.sql`  
`mariadb -u sqlradius -p sqlradius < mariadb-daloradius.sql`  
`mariadb -u sqlradius -p sqlradius < mariadb-daloradius-dictionaries.sql`  
`mariadb -u sqlradius -p sqlradius < update-performance-indexes.sql`  
  
`vi /var/www/html/daloradius/app/common/includes/daloradius.conf.php`  
  
```  
$configValues['CONFIG_DB_HOST'] = 'localhost';  
$configValues['CONFIG_DB_PORT'] = '3306';  
$configValues['CONFIG_DB_USER'] = 'sqlradius';  
$configValues['CONFIG_DB_PASS'] = 'D51mAB59!';  
$configValues['CONFIG_DB_NAME'] = 'sqlradius';  
```  
  
## 3.9 First daloradius acces.  
`systemctl restart nginx`  
`systemctl restart php-fpm`  
`systemctl restart mariadb`  
  
Operators:  
`http://daloradius.ol26modk.com:8000`  
Login : administrator  
Password : radius  
  
Change administrator password.  
```  
Config  
Operators  
List Operators  
Edit user  
```  
  
Users:  
`http://daloradius.ol26modk.com`  
The operator has created a user account and is authorized to use the user web interface.  
```  
1- Manager  
   2- New user  
      3- Account info  
         4- Username  "First name"_"Last name"  and Password.  
         5- Apply  
   6- List Users.  
   7- Edit your user.  
      8- User info  
         9-  Contact info with the same First name and Last name  
        10 - Other  
            11-  User Portal Login Password with the same password.  
            12- Enable User Portal Login yes  
    13- Apply  
```  
  
## 3.1O Freeradius mysql connection.  
### 3.1O.1 Principle.  
Mysql exchanges between freeradius and daloradius are not encrypted.  
The user and password accounts are in clear text.  
IMPORTANT : The Authority Certificate (CA) is the same for freeradius and daloradius.  
  
## 3.10.2 Create the remote user.  
User admsql is the account used by freeradius (Ip 192.168.50.41) to connect to the sqlradius database hosted on the daloradius server (192.168.70.41).  
  
`mariadb -u root -p`  
```  
USE sqlradius;  
GRANT ALL PRIVILEGES on sqlradius.* to 'admsql'@'192.168.50.41'  identified by '641fqAB4d';  
FLUSH PRIVILEGES;  
select user,host from mysql.user;  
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
exit  
```  
## 3.10.3 MySQL SSL.  
Take over the certificates already created.  
`/etc/pki/tls/certs/daloradius-ecc.crt`.  
`/etc/pki/tls/certs/CA-radius-ecc.crt`.  
`/etc/pki/tls/private/daloradius-ecc.key`.  
  
`vi /etc/my.cnf.d/my.cnf`  
Add these lines.  
```  
[mysqld]  
ssl-ca=/etc/pki/tls/certs/CA-radius-ecc.crt  
ssl-cert=/etc/pki/tls/certs/daloradius-ecc.crt  
ssl-key=/etc/pki/tls/private/daloradius-ecc.key  
```  
Give permissions for mysql.  
  
`setfacl  -m g:mysql:r /etc/pki/tls/private/daloradius-ecc.key`  
`setfacl  -m g:mysql:r /etc/pki/tls/certs/daloradius-ecc.crt`  
`setfacl  -m g:mysql:r /etc/pki/tls/certs/CA-radius-ecc.crt`  
`systemctl  restart mariadb `  
  
Check.  
`mariadb -u root -p`  
```  
show variables LIKE "%ssl%";  
+---------------------+-----------------------------------------+  
| Variable_name       | Value                                   |  
+---------------------+-----------------------------------------+  
| have_openssl        | YES                                     |  
| have_ssl            | YES                                     |  
| ssl_ca              | /etc/pki/tls/certs/CA-radius-ecc.crt    |  
| ssl_capath          |                                         |  
| ssl_cert            | /etc/pki/tls/certs/daloradius-ecc.crt   |  
| ssl_cipher          |                                         |  
| ssl_crl             |                                         |  
| ssl_crlpath         |                                         |  
| ssl_key             | /etc/pki/tls/private/daloradius-ecc.key |  
| ssl_passphrase      |                                         |  
| version_ssl_library | OpenSSL 3.2.2 4 Jun 2024                |  
+---------------------+-----------------------------------------+  
11 rows in set (0,001 sec)  
  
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
  
## 3.11 Test connection from freeradius server.  
The MariaDB-client package must be installed on the freeradius server.  
  
`<username>@freeradius:$`  
`mariadb -u admsql  -p -h daloradius.ol26modk.com`  
```  
MariaDB [(none)]> \s  
Current user:           admsql@freeradius.ol26modk.com  
SSL:                    Cipher in use is TLS_AES_256_GCM_SHA384  
```  

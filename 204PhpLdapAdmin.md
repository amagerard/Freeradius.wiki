  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/OpenLdap  
|[01 Synoptic](./201OpenLdap)|[02 Network](./202Network)|[03 Openldap](./203OpenLdap)|04 PhpLdapAdmin|  
|:---|:---|:---|:---|  
|[05 Selinux](./205Selinux)|[06 GnomeShell](./206GnomeShell)|[07 Troubleshoots](./207Troubleshoots)|[08 Backup](./208Backup)|  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)||  
# 4 Phpldapadmin.  
## 4.1 Prerequisite.  
Necessary deposits.  
`dnf repolist`  
```  
crb      AlmaLinux 9 - CRB  
epel      Extra Packages for Enterprise Linux 9 - x86_64  
epel-next Extra Packages for Enterprise Linux 9 - Next - x86_64  
```  
If the depot is not installed follow below.  
`dnf config-manager --set-enabled crb`  
`dnf install epel-release epel-next-release`  
  
Noticed:  
Phpldapadmin only uses TLS to connect to OpenLDAD.  
It will be Localhost Port 389 with certificates.  
## 4.2 Php.  
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-9.4.rpm`  
Choose php version 8.1.  
Do not use a PHP version superior to 8.1.  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.1.  
`dnf module enable php:remi-8.1`  
  
## 4.3 phpldapadmin.  
`dnf install phpldapadmin`  
`cp /etc/phpldapadmin/config.php  /etc/phpldapadmin/config.php_ori`  
  
Edit the file /etc/phpldapadmin/config.php.  
`vi  /etc/phpldapadmin/config.php`  
  
Go to `$config->custom->appearance['timezone'] = 'Australia/Melbourne';`.  
Replace by this.  
```  
$config->custom->appearance['timezone'] = 'Europe/Paris';  
```  
Go to `// $config->custom->appearance['hide_template_warning'] = false; `.  
Replace by this.  
```  
$config->custom->appearance['hide_template_warning'] = true;  
```  
Go to `$servers->setValue('server','name','Local LDAP Server');`.  
Replace by this.  
```  
$servers->setValue('server','name','LDAP OL26MODK');  
```  
Go to `// $servers->setValue('server','host','127.0.0.1');`  
Replace by this.  
```  
$servers->setValue('server','host','openldap.ol26modk.com');  
```  
Go to `// $servers->setValue('server','port',389);`.  
Replace by this.  
```  
$servers->setValue('server','port',389);  
```  
Go to `// $servers->setValue('server','base',array('')); `.  
Replace by this.  
```  
$servers->setValue('server','base',array('dc=ol26modk,dc=com'));  
```  
Go to `// $servers->setValue('login','auth_type','session');`.  
Replace by this.  
```  
$servers->setValue('login','auth_type','session');  
```  
Go to `#  $servers->setValue('login','bind_id','cn=Manager,dc=example,dc=com');`  
Replace by this.  
```  
servers->setValue('login','bind_id','cn=Manager,dc=ol26modk,dc=com');  
```  
Go to `// $servers->setValue('server','tls',false);`.  
Replace by this.  
```  
$servers->setValue('server','tls',true);  
```  
Go to `#  $servers->setValue('server','tls_cacert','/etc/pki/tls/certs/ca.crt');`.  
Replace by this.  
```  
$servers->setValue('server','tls_cacert','/etc/pki/tls/certs/CA.crt');  
```  
Go to `#  $servers->setValue('server','tls_cacertdir','/etc/openldap/certs');`.  
Replace by this.  
```  
$servers->setValue('server','tls_cacertdir','/etc/openldap/certs');  
```  
Go to `#  $servers->setValue('server','tls_cert','/etc/pki/tls/certs/ldap_user.crt');`.  
Replace by this.  
```  
$servers->setValue('server','tls_cert','/etc/pki/tls/certs/openldap.crt');  
```  
Go to `#  $servers->setValue('server','tls_key','/etc/pki/tls/private/ldap_user.key');`  
Replace by this.  
```  
$servers->setValue('server','tls_key','/etc/pki/tls/private/openldap.key');  
```  
Go to `$servers->setValue('appearance','pla_password_hash','');`.  
Replace by this.  
```  
### $servers->setValue('appearance','pla_password_hash','');  
```  
Go to `$servers->setValue('login','attr','uid');`.  
Replace by this.  
```  
### $servers->setValue('login','attr','uid');  
```  

## 4.4. NGINX.  
### 4.4.1 Installation nginx.  
`dnf install nginx `  
### 4.4.2 Certificats.  
Certificates are already created.  
See [Dovecot - Create certificates](./03Dovecot) chapter 3.2   
```  
/etc/ssl/certs/openldap.crt  
/etc/ssl/private/openldap.key  
/etc/ssl/certs/CA.crt  
```  
Add permission nginx.  
```  
chmod 400 /etc/pki/tls/private/*
chmod 400 /etc/pki/tls/certs/*
setfacl  -m u:nginx:r  /etc/pki/tls/private/hermes.key  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/hermes.crt  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/CA.crt 
```   
### 4.4.3 Configure nginx.  
  
Apache custom reconfiguration.  
  - Site configuration folder.  
`mkdir /etc/nginx/sites-available`  
- Folder of sites taken into account by nginx.  
`mkdir /etc/nginx/sites-enabled`  

- Configure nginx.conf.  
Edit nginx.conf  
Before making a backup of your nginx.conf.  
` cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf_backup`  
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
  
    client_body_buffer_size 1k;  
    client_max_body_size    1k;  
    large_client_header_buffers 2 1k;  
  
  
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
Edit postfixadmin.conf.  
` vi /etc/nginx/sites-available/postfixadmin.conf`  
 Be careful,only the subnets `127.0.0.1  , 192.168.20.0/24 and 192.168.80.0/24` are allowed.   
```  
server {  
        listen       80;  
#        listen       [::]:80;  
        server_name  _;  
  
         # redirect to https  
         return 301 https://$host$request_uri;  
        }  
## Settings for a TLS enabled server.  
#  
server {  
         listen       443 ssl http2;  
#        listen       [::]:443 ssl http2;  
         server_name  _;  
         root         /var/www/postfixadmin/public;  
         index  index.php index.html;  
#  
         ssl_certificate "/etc/ssl/certs/hermes.crt";  
         ssl_certificate_key "/etc/ssl/private/hermes.key";  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_ciphers PROFILE=SYSTEM;  
         ssl_prefer_server_ciphers on;  
#        # Load configuration files for the default server block.  
         include /etc/nginx/default.d/*.conf;  
#
# Be careful,only the subnets below are allowed.  
# restrictions access  postfixadmin  
        location / {  
        try_files $uri $uri/ /index.php;  
        allow 127.0.0.1;  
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

   # block access to files starting with.  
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
Create the link of the postfixadmin.conf file in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/postfixadmin.conf /etc/nginx/sites-enabled/postfixadmin.conf`  
  
`systemctl enable --now nginx`  
  
###  4.4.4 Url postfixadmin.  
Reminder:  
Server name : `mail.ol26modk.com`  
IP : `192.168.60.41`  

## 4.4 Nginx(s).  
### 4.4.1 Installation apache(s).  
`dnf install httpd`  
`dnf install httpd mod_ssl`  
### 4.4.2 Certificats.  
Certificates are already created.  
See [openldap - Create certificates](./203OpenLdap) chapter 3.4.1.  
```  
/etc/ssl/certs/openldap.crt  
/etc/ssl/private/openldap.key  
/etc/ssl/certs/CA.crt  
```  
Give permissions for Apache.  
`setfacl  -m u:nginx:r /etc/pki/tls/certs/CA.crt`  
`setfacl -m u:nginx:r /etc/pki/tls/certs/openldap.crt`  
`setfacl -R -m u:nginx:r /etc/pki/tls/private/openldap.key`  
  
### 4.4.3 nginx(s).  
  
Apache custom reconfiguration.  
  - Site configuration folder.  
`mkdir /etc/httpd/sites-available`  
- Folder of sites taken into account by apache.  
`mkdir /etc/httpd/sites-enabled`  
- Moved the default ssl.conf  and phpldapadmin.conf files.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available/ssl_ori.conf`  
`mv  /etc/httpd/conf.d/phpldapadmin.conf /etc/httpd/sites-available/phpldapadmin_ori.conf`  
```  
Be careful after update httpd or phpldapadmin.  
Update httpd restore `/etc/httpd/conf.d/ssl.conf`.  
mv  /etc/httpd/conf.d/ssl.conf  /etc/httpd/sites-available/ssl_ori.conf  
Update phpldapadmin restore `/etc/httpd/conf.d/phpldapadmin.conf`  
mv  /etc/httpd/conf.d/phpldapadmin.conf /etc/httpd/sites-available/phpldapadmin_ori.conf  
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
### 4.4.4 Phpldapadmin.  
`vi /etc/httpd/sites-available/phpldapadmin.conf`  
```  
   Virtualhost écoutant sur le port 80  
    <VirtualHost *:80>  
                     ## Name of the server to which the VHOST must answer  
        ServerName openldap.ol26modk.com  
                     ## Redirection to https  
        redirect permanent  /  https://openldap.ol26modk.com/  
    </VirtualHost>  
  
    <VirtualHost *:443>  
                         # Name of the server to which the VHOST must answer  
        ServerName openldap.ol26modk.com  
                         ## Webmaster's email  
        ServerAdmin support@ol26modk.com  
                        ## Site file root  
        DocumentRoot /usr/share/phpldapadmin/htdocs  
                         ## Site launch files  
        DirectoryIndex index.php index.htm index.html  
  
                         # Logs files for Apache  
        CustomLog "/var/log/httpd/phpldapadmin-access_log" combined  
        ErrorLog  "/var/log/httpd/phpldapadmin-error_log"  
  
                         # strongest security  
        SSLProtocol all -SSLv2 -SSLv3  
        SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
        SSLHonorCipherOrder on  
  
                         # files or are your certificates  
                          # /etc/ssl link to  vers /etc/pki/tls/  
        SSLCertificateFile   /etc/ssl/certs/openldap.crt  
        SSLCertificateKeyFile  /etc/ssl/private/openldap.key  
                           # SSLCertificateChainFile  
        SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  ## add from phpldapadmin origin  
              Alias /phpldapadmin /usr/share/phpldapadmin/htdocs  
              Alias /ldapadmin /usr/share/phpldapadmin/htdocs  
  
                         ## Definition of rights on the file  
         <Directory /usr/share/phpldapadmin/htdocs/>  
                         ##  Options chosen  
         Options +FollowSymLinks -Indexes  -ExecCGI  
                         ## The none option does not allow htaccess in a site  
         AllowOverride   all  
                        ## We allow everyone  
                        # Require all granted  
                       ##  Order for prohibitions, authorizations  
        Order deny,allow  
                       ## total prohibition  
         Deny from all  
                      ## authorizes everything  
         Allow from all  
                     ## Authorizes Group Apache  
                     #Allow  from group teacher  
                      ## Authorizes subnets  
         Require ip  192.168.20.0/29 192.168.80.0/24 192.168.90.0/24 192.168.60.0/24  
                     ## Ensure the higher security parameter of the files  
         Satisfy all  
                     ## Find of rights definitions  
         </Directory>  
                     ## End of the definition of VHOST  
</VirtualHost>  
```  
Create the link of the phpldapadmin.conf file in the sites-enabled folder.  
`ln -s /etc/httpd/sites-available/phpldapadmin.conf /etc/httpd/sites-enabled/phpldapadmin.conf`  
Edit file /etc/php.ini.  
Change memory_limit to 512M.  
`vi /etc/php.ini`  
```  
; Maximum amount of memory a script may consume  
; http://php.net/memory-limit  
memory_limit = 512M  
```  
  
`systemctl enable --now httpd`  
`systemectl enable --now php-fpm`  
`systemctl restart slapd`  
  
First access to phpldapadmin.  
`http ://openldap.ol26modk.com/phpldapadmin`  
```  
login : cn=Manager,dc=ol26modk.com,dc=com  
password : X2m56AB50!  
```  
  
  
  
  

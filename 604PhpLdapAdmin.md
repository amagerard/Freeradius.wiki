[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
  
### RedHat10/OpenLdap  
  
|[01 Synoptic](./601OpenLdap)|[02 Network](./602Network)|[03 Openldap](./603OpenLdap)|04 PhpLdapAdmin|  
|:---|:---|:---|:---|  
|[05 Selinux](./605Selinux)|[06 GnomeShell](./606GnomeShell)|[07 Troubleshoots](./607Troubleshoots)|[08 Backup](./608Backup)|  
  
  
|[FreeRadius](./401FreeRadius)|[DaloRadius](./501DaloRadius)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
  
  
# 4 Phpldapadmin.  
## 4.1 Prerequisite.  
PhpLdapAdmin v2 require LS encryption (via StartTLS on port 389 or LDAPS on port 636).  
  
## 4.2 Php and Nginx.  
PHP installation from the remi repository.  
`dnf install http://fr2.rpmfind.net/linux/remi/enterprise/remi-release-10.2.rpm`  
`dnf update`  
  
Choose php version 8.4.  
PHP module flow reset.  
`dnf module reset php`  
Enable PHP module stream: REMI-8.4.  
`dnf module enable php:remi-8.4`  
  
`dnf install php-common php-ldap php-pdo php-mbstring php-fpm php-gd php-cli composer nodejs26 nodejs26-npm  nginx`  
  
cd `/usr/bin`  
  
`ln -s node-26 node`  
`ln -s npm-26 npm`  
  
## 4.3 phpldapadmin.  
  
Download phpldapadmin during a session that does not have root privileges.  
  
__Be careful__ when using `composer`, `npm install`, and `npm run prod`.  
You will encounter many warnings.  
In this example,I only handle warnings with a "high" severity level.  
Perhaps in future versions of phpldapadmin, npm will no longer be present.  
  
  
Example: teacher user.  
Home directory : `/home/teacher/phpldapadmin/`  
Log in as teacher user.  
`mkdir -p /home/teacher/phpldapadmin/`  
`cd /home/teacher/phpldapadmin`  
`wget https://github.com/leenooks/phpLDAPadmin/archive/refs/tags/2.3.13.tar.gz`  
`tar -xvzf 2.3.13.tar.gz`  
`cd phpLDAPadmin-2.3.13`  
`composer install --no-dev --optimize-autoloader`  
`npm install`  
```  
npm warn install-scripts   @parcel/watcher@2.6.0 (install: node-gyp rebuild)  
16 vulnerabilities (6 low, 5 moderate, 3 high, 2 critical)  
```  
  
`npm install-scripts approve @parcel/watcher@2.6.0`  
`npm audit`  
```  
webpack-dev-middleware  <7.4.6  
Severity: high  
```  
`npm view webpack-dev-middleware version`  
```  
8.6.3  
```  
  
`npm ls webpack-dev-middleware`  
```  
laravel-mix@6.0.49  
  └─┬ webpack-dev-server@4.15.2  
    └── webpack-dev-middleware@5.3.4  
```  
`vi package.json`  
Add theses lines.  
```  
     },  
        "overrides": {  
            "webpack-dev-server": "^6.1.0"  
     }  
```  
`npm install`  
```  
11 vulnerabilities (5 low, 5 moderate, 1 critical)  
```  
  
`npm ls webpack-dev-middleware`  
```  
laravel-mix@6.0.49  
  └─┬ webpack-dev-server@6.1.0  
    └── webpack-dev-middleware@8.6.3  
```  
`npm audit fix`  
```  
9 vulnerabilities (5 low, 4 moderate)  
```  
  
`npm run prod`  
  
`npx-26  webpack --stats-children`  
```  
Field 'browser' doesn't contain a valid alias configuration  
```  
`vi .env`  
```  
APP_NAME=Laravel  
APP_ENV=production  
APP_KEY=  
APP_URL=http://openldap.ol26modk.com  
APP_DEBUG=false  
  
LOG_CHANNEL=daily  
  
CACHE_DRIVER=file  
QUEUE_CONNECTION=sync  
SESSION_DRIVER=file  
SESSION_LIFETIME=120  
  
  
LDAP_CONNECTION=ldap  
LDAP_HOST=openldap.ol26modk.com  
LDAP_PORT=389  
LDAP_USERNAME="cn=Manager,dc=ol26modk,dc=com"  
LDAP_PASSWORD="X2m56AB50!"  
  
LDAP_BASE_DN="dc=ol26modk,dc=com"  
LDAP_LOGIN_ATTR=uid  
LDAP_LOGIN_OBJECTCLASS=posixAccount  
```  
`php artisan key:generate`  
  
`grep  APP_KEY .env`  
```  
APP_KEY=base64:ypcZcCuyrXqIg8bkslexDP9wJ0J/y+tuOpbVmdJfQyc=  
```  
Exit teacher user.  
  
Log in as root user.  
`cd /home/teacher/phpldapadmin`  
`cp -R phpLDAPadmin-2.3.13  /var/www/html/phpldapadmin`  
`chown -R nginx:nginx /var/www/html/phpldapadmin`  
  
  
Create an LDAP user with admin rights.  
  
The account and password  are :`ldapadmin` and  `641fqAB4d`.  
  
Generate a password.  
  
`slappasswd`  
  
```  
{CRYPT}$6$nWSdoTCqXxtdibN5$3nbyAMYNpYHvDX7FoPslYe0tzv3UcEmukhXQH9QNG1PQvtOqknS1pDXUNdeNkBfUNmu9zevrCJc9siYU0wtcx/  
```  
  
vi /root/ldif/ldapadmin.ldif  
```  
dn: uid=ldapadmin,ou=People,dc=ol26modk,dc=com  
objectClass: top  
objectClass: inetOrgPerson  
objectClass: posixAccount  
objectClass: shadowAccount  
uid: ldapadmin  
cn: LDAP Admin  
sn: Admin  
givenName: LDAP  
uidNumber: 10000  
gidNumber: 10000  
homeDirectory: /home/ldapadmin  
loginShell: /bin/bash  
userPassword: {CRYPT}$6$0PPSIjNOELYmrCJY$L6JF9J8iVeaDbSHtwm0Sp/WUnizEewZct96ftFMParyaVI8nJ54mwy2GKyRek1UYSJOOQZ5DsY4fxGFitgoqB1  
```  
`ldapadd -x -D "cn=Manager,dc=ol26modk,dc=com" -W -f /root/ldif/ldapadmin.ldif`  
  
 Give manager permission only for People.  
  
 Find  the name of your database.  
 `ldapsearch -Y EXTERNAL -H ldapi:/// -b cn=config "(olcDatabase=*)" dn olcSuffix`  
```  
 # {2}mdb, config  
dn: olcDatabase={2}mdb,cn=config  
olcSuffix: dc=ol26modk,dc=com  
```  
 `vi /root/ldif/acl-ldapadmin.ldif`  
```  
dn: olcDatabase={2}mdb,cn=config  
changetype: modify  
replace: olcAccess  
olcAccess: {1}to dn.subtree="ou=People,dc=ol26modk,dc=com"  
  by dn="uid=ldapadmin,ou=People,dc=ol26modk,dc=com" write  
  by self write  
  by * read  
olcAccess: {2}to dn.subtree="dc=ol26modk,dc=com"  
  by * read  
```  
`ldapmodify -Y EXTERNAL -H ldapi:/// -f /root/ldif/acl-ldapadmin.ldif`  
  
Check access rules.  
`ldapsearch -Y EXTERNAL -H ldapi:/// -b cn=config "(olcDatabase=*)" olcAccess`  
  
  
### 4.4.2 Certificats.  
Certificates are already created.  
See [openldap - Create certificates](./203OpenLdap) chapter 3.4.1.  
  
__IMPORTANT__ The CA-radius.crt and CA-radius.key of the openldap server must be the __same__ as the CA-radius.crt and CA-radius.key of the freeradius server.  
  
```  
/etc/pki/tls/certs/openldap-ecc.crt  
/etc/pki/tls/private/openldap-ecc.key  
/etc/pki/tls/certs/CA-radius-ecc.crt  
```  
Give permissions for nginx.  
```  
setfacl  -m u:nginx:r  /etc/pki/tls/private/openldap-ecc.key  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/openldap-ecc.crt  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/CA-radius-ecc.crt  
```  
  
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
### 4.4.3 Configure nginx.  
  
Nginx custom reconfiguration.  
  - Site configuration folder.  
`mkdir /etc/nginx/sites-available`  
- Folder of sites taken into account by nginx.  
`mkdir /etc/nginx/sites-enabled`  
- logs folder.  
`mkdir -p /var/log/nginx/phpldapadmin`  
  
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
  
    client_body_buffer_size 1m;  
    # if you have 413 -Request Entity Too Large  
    # change the client_max_body_size value to larger  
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
Edit phpldapadmin.conf.  
` vi /etc/nginx/sites-available/phpldapadmin.conf`  
 Be careful,only the subnets `127.0.0.1  , 192.168.20.0/24 and 192.168.80.0/24` are allowed.  
```  
 server {  
        listen       80;  
#        listen       [::]:80;  
        server_name  openldap.ol26modk.com;  
  
         # redirect to https  
         return 301 https://$host$request_uri;  
        }  
## Settings for a TLS enabled server.  
#  
server {  
         listen       443 ssl;  
         http2 on;  
  
         server_name  openldap.ol26modk.com;  
         root /var/www/html/phpldapadmin/public;  
  
        access_log /var/log/nginx/phpldapadmin/access.log;  
        error_log  /var/log/nginx/phpldapadmin/error.log;  
  
  index  index.php index.html;  
#  
         ssl_certificate "/etc/pki/tls/certs/openldap-ecc.crt";  
         ssl_certificate_key "/etc/pki/tls/private/openldap-ecc.key";  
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
        allow 192.168.60.70;  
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
Create the link of the phpldapadmin.conf file in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/phpldapadmin.conf /etc/nginx/sites-enabled/phpldapadmin.conf`  
  
`systemctl enable --now nginx`  
`systemctl enable --now php-fpm`  
`systemctl restart slapd`  
  
### 4.4.5 First access to phpldapadmin.  
`http://openldap.ol26modk.com/`  
```  
login : ldapadmin  
password : 641fqAB4d  
```  
Create user.  
Example: `uid=jean_emare,ou=People,dc=ol26modk,dc=com`  
Password: `Animal26!`  
```  
ou= People  
[Create Entry]  
Select a Structural ObjectClass...  
account  
Next  
dn  
userid = jean_emare  
Add Objectclass  
Select from ...  
simpleSecurityObject  
Next  
userPassword  
CRYPT Animal26!  
Next  
RDN is required  
userid  
Next  
```  
`ldapwhoami -x -H ldaps://openldap.ol26modk.com -D "uid=jean_emare,ou=People,dc=ol26modk,dc=com" -W`  
```  
dn:uid=jean_emare,ou=People,dc=ol26modk,dc=com  
```  

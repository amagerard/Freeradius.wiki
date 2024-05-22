  
  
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
## 4.4 Apache(s).  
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
`setfacl -R -m u:apache:r /etc/pki/tls/certs/*`  
`setfacl -R -m u:apache:r /etc/pki/tls/private/*`  
  
### 4.4.3 Apache(s).  
  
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
  
  
  
  

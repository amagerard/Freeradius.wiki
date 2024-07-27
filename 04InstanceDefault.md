  
  
[Almalinux](../../TemplateVM/wiki/home)    
### Almalinux/FreeRadius    
|[01 Sypnoptic](./01FreeRadius)|[02 Network](./02Network)|[03 FreeRadius](./03FreeRadius)|04 InstanceDefault|  |    
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./05InstanceFreeRadiusSql)|[06 InstanceLdap](./06InstanceFreeRadiusLdap)|[07 InstanceAD](./07InstanceDreeRadiusAD)|[08 Selinux](./08Selinux)|[09 GnomeShell](./09GnomeShell)|  
|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|[SambaAD](./301ADserver)|  |  |  
# 4 Instance Default.  
## 4.1 Default installation. 
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash`   
`dnf update`  
`dnf install gcc libtalloc-devel  openssl-devel mysql-devel mysql openldap-devel krb5-devel`  
  
You will find the latest version `https://github.com/FreeRADIUS/freeradius-server/`.  
  
`wget -P /opt https://github.com/FreeRADIUS/freeradius-server/archive/release_3_2_5.tar.gz`  
`tar -xvf  /opt/release_3_2_5.tar.gz  -C /opt --one-top-level=freeradius --strip-components 1`  
  
`cd /opt/freeradius`  
`./configure --prefix=/usr  --sysconfdir=/etc`  
`make`  
`make install`   
  
Remarks:  
Installing freeradius from source only requires mysql-devel.  
The mysql-devel package contains `libmysqlclient.so`.    
As of March 9, 2023, mariadb-devel or MariaDB-devel does not contain `libmysqlclient.so`.  
  
## 4.2 Disable IPv6.  
`Radiusd -X` gives ipv6 error because I disabled it.  
```  
Failed opening auth address :: port 1812 bound to server default: Address family not supported by protocol /etc/raddb/sites-enabled/default[246]: Error binding to port for :: port 1812  
```  
`vi /etc/raddb/sites-enabled/default`   
Comment lines "Listen ipv6" with "#".  
```  
# IPv6 versions of the above - read their full config to understand options  
#listen {  
#       type = auth  
#       ipv6addr = ::   # any.  ::1 == localhost  
#       port = 0  
#       interface = eth0  
#       clients = per_socket_clients  
#       limit {  
#             max_connections = 16  
#             lifetime = 0  
#             idle_timeout = 30  
#       }  
#}  
  
#listen {  
#       ipv6addr = ::  
#       port = 0  
#       type = acct  
#       interface = eth0  
#       clients = per_socket_clients  
  
#       limit {  
#               max_pps = 0  
#               idle_timeout = 0  
#               lifetime = 0  
#               max_connections = 0  
#       }  
#}  
```   
Check radiusd.  
`radiusd -X`   
That does not generate any errors.  
`Ctrl`+ `C` to exit.  
## 4.3 Create a self-signed certificate.  
I need.  
- /etc/ssl/private/freeradius.key. (create)  
- /etc/ssl/certs/freeradius.crt. (create)  
- /etc/ssl/certs/CA.crt. (already created)  
  
Repeat the [TemplateVM/certificate chapter 6.3.1](../../TemplateVM/wiki/06Certificates) procedure to create freeradius.key and freeradius.crt.  
```  
openssl genrsa  -out /etc/ssl/private/freeradius.key 4096  
openssl req -new  -days 365 -key /etc/ssl/private/freeradius.key -out /etc/ssl/certs/freeradius.csr  
openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/freeradius.crt -in /etc/ssl/certs/freeradius.csr  
```  
`chmod 450 /etc/ssl/certs/*`  
`chmod 450 /etc/ssl/private/*`  
  
## 4.4 Eap.  
Edit the  eap file.  
`vi /etc/raddb/mods-available/eap`   
```  
eap {  
    tls-config tls-common {  
    private_key_file = /etc/pki/tls/private/freeradius.key  
    certificate_file = /etc/pki/tls/certs/freeradius.crt  
    ca_file = /etc/pki/tls/certs/CA.crt  
    ca_path = /etc/pki/tls/certs  

    #disable_tlsv1_2 = yes
    #disable_tlsv1_1 = yes
    #disable_tlsv1 = yes

    
    tls_min_version = "1.2"  
    tls_max_version = "1.2"  
```  
## 4.5 Check freeradius service.  
`radiusd -X`   
The test ends with:  
Ready to process requests.  
`crtl`+` c` to exit.  
## 4.6 Precaution.  
The freeradius-sql instance uses the same ports 1812, 1813 as the default instance.  
  
  
  
  
  
  

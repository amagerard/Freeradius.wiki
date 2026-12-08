[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
  
### RedHat10/OpenLdap  
  
|[01 Synoptic](./601OpenLdap)|[02 Network](./602Network)|[03 Openldap](./603OpenLdap)|[04 PhpLdapAdmin](./604PhpLdapAdmin)|  
|:---|:---|:---|:---|  
|[05 Selinux](./605Selinux)|[06 GnomeShell](./606GnomeShell)|[07 Troubleshoots](./607Troubleshoots)|08 Backup|  
  
  
|[FreeRadius](./401FreeRadius)|[DaloRadius](./501DaloRadius)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
  
  
# 8. Backup  
It is advisable to perform an OpenLDAP update starting from its clone.  
  
The `tar --acls` command does not preserve ACLs when moving data to another server.  
You must boot the OpenLDAP server from a Linux live ISO.  
Manually mount the partitions.  
The `tar --acls` command will then preserve the ACLs.  
  
## 8.1 Block the update.  
OpenLDAP updates prevent the start of slapd.  
I advise to clone your virtual machine before updating.  
It is possible to block the PHPLDAPADMIN and OPENLDAP update.  
`vi /etc/dnf/dnf.conf`  
Add the line.  
```  
exclude=phpldapadmin openldap*  
```  
  
## 8.2 Keep the directory.  
The 2 directories to keep are:  
- /etc/openldap  
- LDAP folder to find.  
  
Add a directory for backup.  
`mkdir /root/backup`  
  
Find the LDAP folder.  
`find / -name "ldap" 2>/dev/null`  
```  
/var/lib/ldap  
```  
Stop the slapd service.  
`systemctl stop slapd`  
  
`cd /etc`  
`tar --acls -cvzf /root/backup/openldap.tar  openldap`  
  
`cd /var/lib`  
`tar --acls -cvzf /root/backup/ldap.tar ldap`  
  
The packages to be preserved.  
`dnf  install yum-utils`  
  
Temporarily allow updates to openldap and phpldapadmin to download packages.  
`vi /etc/dnf/dnf.conf`  
Add # before exclude.  
```  
#exclude=phpldapadmin openldap*  
```  
`yumdownloader  openldap openldap-compat openldap-servers openldap-clients  --destdir /root/backup`  
Download phpldapadmin 2.3.13.  
` wget -P  /root/backup  https://github.com/leenooks/phpLDAPadmin/archive/refs/tags/2.3.13.tar.gz`  
  
## 8.3 slapcat  
I sincerely I have not tested a restoration.  
I was only able to restore the users by modifying the users.ldif file.  
  
### 8.3.1  Backup.  
CRYPT is enabled.  
You will get an error with slapcat.  
  
`vi /root/ldif/slacat.ldif`  
```  
dn: cn=config  
changetype: modify  
delete: olcPasswordHash  
  
dn: olcDatabase={-1}frontend,cn=config  
changetype: modify  
add: olcPasswordHash  
olcPasswordHash: {CRYPT}  
```  
`ldapmodify -Y EXTERNAL -H ldapi:/// -f slapcat.ldif`  
  
```  
slapcat -n 0 -l  /root/backup/config.ldif  
slapcat -n 2 -l  /root/backup/users.ldif  
```  
  
  
#### 8.3.2 Restore.  
`systemctl stop slapd`  
```  
slapadd -n 0 -l /root/backup/config.ldif  
slapadd -n 2 -l /root/backup/users.ldif  
```  
`systemctl start slapd`  
  
The first use of the slapadd utility allows the server structure to be restored.  
Then users are restored.  
  
 ### 8.4 Check config ldap.  
  
 `slapcat -b "dc=ol26modk,dc=com" > /dev/null`  
 `slaptest -u `  

[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
  
### RedHat10/OpenLdap  
  
|[01 Synoptic](./601OpenLdap)|[02 Network](./602Network)|[03 Openldap](./603OpenLdap)|[04 PhpLdapAdmin](./604PhpLdapAdmin)|  
|:---|:---|:---|:---|  
|[05 Selinux](./605Selinux)|[06 GnomeShell](./606GnomeShell)|07 Troubleshoots|[08 Backup](./608Backup)|  
  
  
  
|[FreeRadius](./401FreeRadius)|[DaloRadius](./501DaloRadius)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
  
# 7. Troubleshootings.  
  
## New installation with Redhat 10.3 on December 3, 2026  
Phpldapapdmin 2.3.13.  
  
## Commandes list.  
  
### Modify  Root  password.  
`vi /root/ldif/change-passwd-Manager.ldif`  
```  
dn: olcDatabase={2}mdb,cn=config  
changetype: modify  
replace: olcRootPW  
olcRootPW: {CRYPT}$6$SnUqR3g5WGWTkxmn$3c0DjNZwohhl4oQ4bDNipTkvCdzriuHD7rc3pnXzNjNkH1tZnB4.JGPNyj5sRcForoFFoDscgym8E3EmVS1RI/  
```  
### Modify acl-ldapadmin.  
`vi /root/ldif/acl-ldapadmin.ldif`  
```  
dn: olcDatabase={2}mdb,cn=config  
changetype: modify  
replace: olcAccess  
olcAccess: {0}to attrs=userPassword  
  by dn="uid=ldapadmin,ou=People,dc=ol26modk,dc=com" write  
  by self write  
  by anonymous auth  
  by * none  
olcAccess: {1}to dn.subtree="ou=People,dc=ol26modk,dc=com"  
  by dn="uid=ldapadmin,ou=People,dc=ol26modk,dc=com" write  
  by self write  
  by * read  
olcAccess: {2}to dn.subtree="dc=ol26modk,dc=com"  
  by * read  
```  
### Delete acl.  
Find your olcAccess.  
`ldapsearch -Y EXTERNAL -H ldapi:/// -b cn=config "(olcDatabase=*)" olcAccess`  
```  
# {2}mdb, config  
dn: olcDatabase={2}mdb,cn=config  
olcAccess: {0}to attrs=userPassword by dn="uid=ldapadmin,ou=People,dc=ol26modk  
 ,dc=com" write by self write by anonymous auth by * none  
olcAccess: {1}to dn.subtree="dc=ol26modk,dc=com" by * read  
```  
`vi /root/ldif/delete-acl.ldif`  
  
```  
dn: olcDatabase={2}mdb,cn=config  
changetype: modify  
delete: olcAccess  
olcAccess: {0}to attrs=userPassword by dn="uid=ldapadmin,ou=People,dc=ol26modk  
 ,dc=com" write by self write by anonymous auth by * none  
```  
### Delete user.  
`ldapdelete -x -H ldap://localhost -D "cn=Manager,dc=ol26modk,dc=com" -W "cn=jean.labevu,dc=ol26modk,dc=com"`  
  
### Check ldapadmin password.  
`ldapwhoami -x -H ldaps://openldap.ol26modk.com -D "uid=ldapadmin,ou=People,dc=ol26modk,dc=com" -W`  
### Apply ldif file.  
`ldapmodify -Y EXTERNAL -H ldapi:/// -f  <ldif file> `  
  
### Enable Crypt password.  
```  
dn: cn=config  
changetype: modify  
add: olcPasswordHash  
olcPasswordHash: {CRYPT}  
-  
add: olcPasswordCryptSaltFormat  
olcPasswordCryptSaltFormat: $6$%.16s  
```  

  

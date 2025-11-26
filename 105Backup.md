[HOME](../../TemplateVM/wiki/home)  
### RedHat9/Daloradius  
|[01- Synoptic](./101DaloRadius)|[02 Network](./102Network)|[03 Daloradius](./103DaloRadius)|[04 Selinux](./104Selinux)|  
|:---|:---|:---|:---|  
|05 Backup|[06 GnomeShell](./106GnomeShell)|[07 Accounting](./107Accounting)||  
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)||  
 # 5. Backup.  
## 5.1 Save and restore the sqlradius database.  

 Save the sqlradius  database.  
`mariadb-dump -u root  -p sqlradius   > backup_sqlradius.sql`  

Save only data.  
`mariadb-dump -u root -p  --no-create-db --no-create-info sqlradius  > backup_sqlradius_data.sql`  

Restore the postfixadmin database.  
`mariadb -u root -p sqlradius < backup_sqlradius.sql`  

Restore only date.  
`mariadb -u root -p sqlradius < backup_sqlradius_data.sql`  
  
Change password.   
`mariadb -u root -p mysql`  
`MariaDB [mysql]> select user,host,password from mysql.user;`  
`alter user 'username'@'localhost' identified by 'NewPassword';`  
  
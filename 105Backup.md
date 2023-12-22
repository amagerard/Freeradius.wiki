  
  
[Almalinux](../../TemplateVM/wiki/home)   
### Almalinux/Daloradius  
|[01 Synoptic](./101DaloRadius)|[02 Network](./102Network)|[03 Daloradius](./103DaloRadius)|[04 Selinux](./104Selinux)|05 Backup|[06 GnomeShell](./106GnomeShell)|[7 Accounting](./107Accounting)|   
|:---|:---|:---|:---|:---|:---|:---|  
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  |  
 # 5. Backup.  
## 5.1 Save the sqlradius database.  
`mariadb-dump -u root -p sqlradius > backup_sqlradius.sql`  
## 5.2 Restore the sqlradius base.  
`mariadb -u root sqlradius < backup_sqlradius.sql`  
test
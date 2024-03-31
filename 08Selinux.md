  
  
[Almalinux](../../TemplateVM/wiki/home)   
### Almalinux/FreeRadius   
|[01 Sypnoptic](./01FreeRadius)|[02 Network](./02Network)|[03 FreeRadius](./03FreeRadius)|[04 InstanceDefault](./04InstanceDefault)|  |   
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./05InstanceFreeRadiusSql)|[06 InstanceLdap](./06InstanceFreeRadiusLdap)|[07 InstanceAD](./07InstanceDreeRadiusAD)|08 Selinux|[09 GnomeShell](./09GnomeShell)|  
|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|[SambaAD](./301ADserver)|  |  |  
# 8. Selinux.  
  
See [Template-selinux](../../TemplateVM/wiki/04Selinux). Chapitre 4.2.  
# 8. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux).  
  
## 8.1 Selinux Enforcing.  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  

Enable selinux enforcing.  
`setenforce 1`  

Stop services.  
`systemctl stopfreeradius-sql`  
`systemctl stopfreeradius-ldap`  
`systemctl stopfreeradius-ad`  
`systemctl stopsmb`  
`systemctl stopnmb`  
`systemctl stop  winbind`  

 ## 6.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 8.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl start  <service>`  
`systemctl status <service>`  

Example:  
``` 
When you should report this as a bug.
   You can generate a local policy module to allow this access.
   Do
   allow this access for now by executing:
   # ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm
   # semodule -X 300 -i my-phpfpm.pp
```  
You must do.  
```  
ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm 
```  
The answer will be.   
``` 
******************** IMPORTANT ***********************
To make this policy package active, execute:

semodule -i my-phpfpm.pp
```  
Type the answer.  
`semodule -i my-phpfpm.pp`  

Restart the service as many times until you no longer have selinux alert messages.  
  
After fixing all selinux alerts.  
Check services.  
  
`systemctl start smb`  
`systemctl status smb`  
`systemctl start nmb`  
`systemctl status nmb`  
`systemctl start winbind`  
`systemctl status winbind`  
`systemctl start freeradius-sql`  
`systemctl status freeradius-sql`  
`systemctl start freeradius-ldap`  
`systemctl status freeradius-ldap`  
`systemctl start freeradius-ad`  
`systemctl status freeradius-ad`  
  
#### 8.2.2 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".   
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```
restart your server.  
`reboot` ou `init 6`  

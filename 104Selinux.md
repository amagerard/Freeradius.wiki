  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Daloradius  
|[01 Synoptic](./101DaloRadius)|[02 Network](./102Network)|[03 Daloradius](./103DaloRadius)|04 Selinux|[05 Backup](./105Backup)|[06 GnomeShell](./106GnomeShell)|[7 Accounting](./107Accounting)|   
|:---|:---|:---|:---|:---|:---|:---|  
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  |  
# 4. Selinux  
Noticed (2024/04/31).  
Permissive (permissive) mode can be considered a mode of debugging.  
The Selinux rules are questioned, access errors are recorded in the logs,  
but access will not be blocked.  
When Selinux is disabled (Disabled), access is not limited,  
and nothing is saved in the logs. 
  
## 4.1 Selinux enforcing.  
Verify that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  

Put selinux enforcing.  
`setenforce 1`  
  
Stop services.  
`systemctl stop httpd`  
`systemctl stop mariadb`  
`systemctl stop php-fpm`   
  
  
 ## 4.2 Troubleshooting alerts.  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 4.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl start <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  

View the log which will show selinux errors and offer you a solution.  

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

After fixing all selinux alerts.  
Check services.  
`systemctl start mariadb`  
`systemctl status mariadb`  
`systemctl start httpd`  
`systemctl status httpd`  
`systemctl start php-fpm`  
`systemctl status php-fpm`  

#### 4.2.2 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".   
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```
restart your server.  
`reboot` ou `init 6`  

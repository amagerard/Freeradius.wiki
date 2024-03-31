  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/OpenLdap  
|[01 Synoptic](./201OpenLdap)|[02 Network](./202Network)|[03 Openldap](./203OpenLdap)|[04 PhpLdapAdmin](./204PhpLdapAdmin)|  
|:---|:---|:---|:---|  
|05 Selinux|[06 GnomeShell](./206GnomeShell)|[07 Troubleshoots](./207Troubleshoots)|[08 Backup](./208Backup)|  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)||  
# 5. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux).  
  
## 5.1 Selinux Enforcing.  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  

Enable selinux enforcing.  
`setenforce 1`  

Stop services.  
`systemctl stop slapd`  
`systemctl stop httpd`  
`systemctl stop php-fpm`  

 ## 5.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 5.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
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
  
`systemctl start slapd`  
`systemctl status slapd`  
`systemctl start  httpd`  
`systemctl status httpd`  
`systemctl start php-fpm`  
`systemctl status php-fpm`  
  
#### 5.2.2 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".   
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```
restart your server.  
`reboot` ou `init 6`  
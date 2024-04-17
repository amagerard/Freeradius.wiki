[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/SambaAd  
  
|[01-  Synoptic](./301ADserver)|[02-  ActiveDirectory](./302ActiveDirectory)|[02- Samba-AD](./302SambaAD)|[4-  PdnsRecursor](./304PdnsRecursor)|  
|:---|:---|:---|:---|  
|[5- Maintenance](./305Maintenance)|6- Selinux| | |  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)|  |  
  
  
  
  
  
# 6. SELINUX.  
  
## 6.1 Disable selinux.  
  
  
“Permissive” temporary deactivation  `setenforce 0`.  
Temporary "enforcing” activation`setenforce 1` .  
View status : `getenforce` ou   `sestatus`  
  
  
I advise against permanently disabling selinux.  
`more  /etc/selinux/config`  
`SELINUX=disabled`  
Always `SELINUX=enforcing` (**IMPORTANT**).  
```  
The passage in Selinux = Enforcing after a long period with the status Selinux = Disabled "could crash"   
at start -up the session openings of your machine.  
```  
I offer you this solution.  
Selinux stay  "enforcing" but "permissive" on startup.  
  
`vi /etc/crontab`  
```  
# add to the end  
# passage selinux permissive  
reboot root setenforce 0  
```  
  
## 6.2 Selinux permissive.  
I remind you that selinux status permissive displays errors without stopping services.  
  
I have completed and validated all my installations.  
All services are active and no error detected.  
Before checking the errors of selinux, I stop all services and also on startup.  
`systemctl stop <service>`  
`systemctl disable <service>`  
  
Check the presence of setroubleshoot which will warn you of selinux errors and will offer you one or more solutions.  
`rpm -qa | grep setroubleshoot`  
`dnf install setroubleshoot`  
Restart the server.  
`reboot`  
  
After startup, open 2 linux terminals as root.  
1 linux terminal with the visualization of the logs : `journalctl -f`  
1 linux terminal to restart the services.  
Restart a service.  
`systemctl enable --now <service>`  
`systemctl status <service>`  
View messages from `journalctl -f` and apply solutions to correct errors.  
Repeat with the next service.  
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
  
## 6.3 Selinux enforcing.  
  
Exceptionally Selinux will remain `permissive`  with Samba AD.  
  
Switching to selinux "permissive"  
`vi /etc/crontab`  
  
```  
# passage selinux permissive  
@reboot root setenforce 0  
```  
`reboot`  
  
  
## 6.4 Crash session  "enforcing".  
If this happens to you, from an almalinux live cd, modify the file.  
`vi /ect/selinux/config`  
`SELINUX=disable`, without the "d" at the end.  
Add .autorelabel.  
`touch /.autorelabel`  
The error on startup will force selinux to repair.  
and you will have access to the administration of your machine.  

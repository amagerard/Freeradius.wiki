  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Daloradius  
|[01 Synoptic](./101DaloRadius)|[02 Network](./102Network)|[03 Daloradius](./103DaloRadius)|04 Selinux|[05 Backup](./105Backup)|[06 GnomeShell](./106GnomeShell)|[7 Accounting](./107Accounting)|   
|:---|:---|:---|:---|:---|:---|:---|  
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  |  
# 4. Selinux.  
  
## 4.1 Enable selinux.  
`vi /etc/crontab`  
```  
#put # for enforcing  
#@reboot root setenforce 0  
```  
Stop services on startup.  
`systemctl disable httpd`  
`systemctl disable mariadb`  
`systemctl disable php-fpm`  
  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
Restart the machine.  
` reboot or init 6`  
See [Selinux](../../TemplateVM/wiki/04Selinux) for more information.  
  
## 4.2 Troubleshooting alerts.  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
- 1-Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl enable --now <service>`  
`systemctl status <service>`   
Restart the service as many times until you no longer have selinux alert messages.  
  
- 2-Go to the daloradius web interface to open a session.  
View the log which will show selinux errors and offer you a solution.  
After fixing all selinux alerts, check services.  
`systemctl enable --now mariadb`  
`systemctl status mariadb`  
`systemctl enable --now httpd`  
`systemctl status httpd`  
`systemctl enable --now php-fpm`  
`systemctl status php-fpm`  
Finally, restart the server.  
`reboot` ou `init 6`  
  

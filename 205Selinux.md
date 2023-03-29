  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/OpenLdap  
|[01 Synoptic](./201OpenLdap)|[02 Network](./202Network)|[03 Openldap](./203OpenLdap)|[04 PhpLdapAdmin](./204PhpLdapAdmin)|  
|:---|:---|:---|:---|  
|05 Selinux|[06 GnomeShell](./206GnomeShell)|[07 Troubleshoots](./207Troubleshoots)|[08 Backup](./208Backup)|  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)||  
# 5. Selinux.  
See [Template-selinux](../../TemplateVM/wiki/04Selinux). Chapitre 4.2.  
## 5.1 Selinux Enforcing.  
`vi /etc/crontab`  
```  
#put # for enforcing  
#@reboot root setenforce 0  
```  
Stop services on startup.  
`systemctl disable slapd`  
`systemctl disable httpd`  
`systemctl disable php-fpm`  
  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
  
Restart the machine.  
`reboot` or `init 6`  
  
## 5.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
1-Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  
  
2- Go to the phpldapadmin web interface to open a session.  
View the log which will show selinux errors and offer you a solution.  
  
  
After fixing all selinux alerts.  
Check services.  
  
`systemctl enable --now slapd`  
`systemctl status slapd`  
`systemctl enable --now  httpd`  
`systemctl status httpd`  
`systemctl enable --now php-fpm`  
`systemctl status php-fpm`  
  
Finally, restart the server.  
`reboot` ou `init 6`  
  

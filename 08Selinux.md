  
  
[Almalinux](../../TemplateVM/wiki/home)   
### Almalinux/FreeRadius   
|[01 Sypnoptic](./01FreeRadius)|[02 Network](./02Network)|[03 FreeRadius](./03FreeRadius)|[04 InstanceDefault](./04InstanceDefault)|  |   
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./05InstanceFreeRadiusSql)|[06 InstanceLdap](./06InstanceFreeRadiusLdap)|[07 InstanceAD](./07InstanceDreeRadiusAD)|08 Selinux|[09 GnomeShell](./09GnomeShell)|  
|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  
# 8. Selinux.  
  
See [Template-selinux](../../TemplateVM/wiki/04Selinux). Chapitre 4.2.  
## 8.1 Selinux Enforcing.  
`vi /etc/crontab`  
```  
#put # for enforcing  
#@reboot root setenforce 0  
```  
Stop services on startup.  
`systemctl disable freeradius-sql`  
`systemctl disable freeradius-ldap`  
`systemctl disable freeradius-ad`  
`systemctl disable smb`  
`systemctl disable nmb`  
`systemctl disbale winbind`  
  
  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
  
Restart the machine.  
`reboot` or `init 6`  
  
## 8.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
1-Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  
  
2- Go to the wifi client  to open a session.  
View the log which will show selinux errors and offer you a solution.  
  
  
After fixing all selinux alerts.  
Check services.  
  
`systemctl enable --now smb`  
`systemctl status smb`  
`systemctl enable --now  nmb`  
`systemctl status nmb`  
`systemctl enable --now winbind`  
`systemctl status winbind`  
`systemctl enable --now freeradius-sql`  
`systemctl status freeradius-sql`  
`systemctl enable --now freeradius-ldap`  
`systemctl status freeradius-ldap`  
`systemctl enable --now freeradius-ad`  
`systemctl status freeradius-ad`  
  
The services are running  if there are presences  
de Daloradius, Openldap  and Dc1.  
   
Finally, restart the server.  
`reboot` ou `init 6`  

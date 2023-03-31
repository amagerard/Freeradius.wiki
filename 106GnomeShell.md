  
  
[Almalinux](../../TemplateVM/wiki/home)   
### Almalinux/Daloradius  
  

|[01 Synoptic](./101DaloRadius)|[02 Network](./102Network)|[03 Daloradius](./103DaloRadius)|[04 Selinux](./104Selinux)|[05 Backup](./105Backup)|06 GnomeShell|[7 Accounting](./107Accounting)|   
|:---|:---|:---|:---|:---|:---|:---|    
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  |  
# 6. GnomeShell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/10GnomeShell).  
  
- Uninstalling GnomeShell.  
Restart without the graphical interface.  
`systemctl set-default multi-user.target`  
`reboot`  
  
`dnf groupremove  "Server with GUI"`  
-  Reinstall the missing packages.  
`dnf install setroubleshoot wget`  

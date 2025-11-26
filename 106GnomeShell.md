[HOME](../../TemplateVM/wiki/home)  
### RedHat9/Daloradius  
 |[01- Synoptic](./101DaloRadius)|[02 Network](./102Network)|[03 Daloradius](./103DaloRadius)|[04 Selinux](./104Selinux)|  
|:---|:---|:---|:---|  
|[05 Backup](./105Backup)|06 GnomeShell|[07 Accounting](./107Accounting)||  
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)||  
# 6. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/10GnomeShell).  
  
Uninstalling GnomeShell.  
Restart without the graphical interface.  
`systemctl set-default multi-user.target`  
`reboot`  
  
 Before removing GnomeShell  you must install.  
`dnf groupinstall  'Minimal Install'`  
`dnf groupinstall  'Server'`  
  
Disable web console.  
`systemctl stop cockpit`  
`systemctl disable --now  cockpit.socket`  
`dnf remove  cockpit  cockpit-system cockpit-ws cockpit-storaged cockpit-podman `  
  
Remove GnomeShell.  
`dnf groupremove  "Server with GUI"`  
  
Remove Firewalld.  
`dnf remove firewalld`  
[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/FreeRadius  
|[01 Sypnoptic](./401FreeRadius)|[02 Network](./402Network)|[03 FreeRadius](./403FreeRadius)|[04 InstanceDefault](./404InstanceDefault)|  |  
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./405InstanceFreeRadiusSql)|[06 InstanceLdap](./406InstanceFreeRadiusLdap)|[07 InstanceAD](./407InstanceFreeRadiusAD)|[08 Selinux](./408Selinux)|09 GnomeShell|  
|[DaloRadius](./501DaloRadius)|[OpenLdap](./6O1penLdap)|[SambaAD](./701ADserver)|  |  |  
  
  
# 9. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/109GnomeShell).  
  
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

[HOME](../../TemplateVM/wiki/home)  
### RedHat10/FreeRadius  
|[01 Sypnoptic](./401FreeRadius)|[02 Network](./402Network)|[03 FreeRadius](./403FreeRadius)|[04 InstanceDefault](./404InstanceDefault)|  |  
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./405InstanceFreeRadiusSql)|[06 InstanceLdap](./406InstanceFreeRadiusLdap)|[07 InstanceAD](./407InstanceFreeRadiusAD)|[08 Selinux](./408Selinux)|09 GnomeShell|  
  
  
|[DaloRadius](./501DaloRadius)|[OpenLdap](./601OpenLdap)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
  
  
# 9. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/10GnomeShell).  
  
  
Instead of uninstalling Gnome Shell you can only stop the GUI from launching.  
  
`systemctl set-default multi-user.target`  
`reboot`  
  
  
Disable web console.  
`systemctl stop cockpit`  
`systemctl disable --now  cockpit.socket`  
`dnf remove  cockpit  cockpit-system cockpit-ws cockpit-storaged cockpit-podman `  
  
  
If you want to remove Gnome Shell.  
 `dnf groupremove  'Server with GUI'`  
  
Before rebooting, check if the Minimal Install  and Server  groups are installed.  
  
`dnf group list --installed`  
If the groups are not installed, you must reinstall them.  
`dnf groupinstall  "Minimal Install"`  
`dnf groupinstall "Server"`  
  
Remove Firewalld.  
`dnf remove firewalld`  

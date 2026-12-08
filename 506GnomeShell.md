[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/Daloradius  
 |[01- Synoptic](./501DaloRadius)|[02 Network](./502Network)|[03 Daloradius](./503DaloRadius)|[04 Selinux](./504Selinux)|  
|:---|:---|:---|:---|  
|[05 Backup](./505Backup)|06 GnomeShell|[07 Accounting](./507Accounting)|  
  
  
|[FreeRadius](./401FreeRadius)|[OpenLdap](./601OpenLdap)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
  
  
# 6. Gnome-Shell.  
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

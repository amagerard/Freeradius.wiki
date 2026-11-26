[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/Daloradius  
 |[01- Synoptic](./501DaloRadius)|[02 Network](./502Network)|[03 Daloradius](./503DaloRadius)|[04 Selinux](./504Selinux)|  
|:---|:---|:---|:---|  
|[05 Backup](./505Backup)|06 GnomeShell|[07 Accounting](./507Accounting)||  

|[FreeRadius](./401FreeRadius)|[OpenLdap](./601OpenLdap)|[SambaAD](./701ADserver)|   
|:---|:---|:---| 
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

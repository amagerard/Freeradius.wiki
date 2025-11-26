[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
  
### RedHat10/OpenLdap  
  
|[01 Synoptic](./601OpenLdap)|[02 Network](./602Network)|[03 Openldap](./603OpenLdap)|[04 PhpLdapAdmin](./604PhpLdapAdmin)|  
|:---|:---|:---|:---|  
|[05 Selinux](./605Selinux)|06 GnomeShell|[07 Troubleshoots](./607Troubleshoots)|[08 Backup](./608Backup)|  
|[FreeRadius](./401FreeRadius)|[DaloRadius](./501DaloRadius)|[SambaAD](./701ADserver)|  |  
  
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

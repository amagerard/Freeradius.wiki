[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/SambaAd  
  
|[01-  Synoptic](./701ADserver)|[02- SambaAD](./702SambaAD)|[03- PdnsRecursor](./703PdnsRecursor)|[04- Settings](./704Settings)|  
|:---|:---|:---|:---|  
|[05- Maintenance](./705Maintenance)|[06- Selinux](./706Selinux)|07- GnomeShell|[08- SecondaryAD](./708SecondaryAD)|  
|[FreeRadius](./401FreeRadius)|[DaloRadius](.501DaloRadius)|[OpenLdap](./601OpenLdap)|  |  
  
# 7. Gnome-Shell.  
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
  

[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/Daloradius  
|[01- Synoptic](./501DaloRadius)|02 Network|[03 Daloradius](./503DaloRadius)|[04 Selinux](./504Selinux)|  
|:---|:---|:---|:---|  
|[05 Backup](./505Backup)|[06 GnomeShell](./506GnomeShell)|[07 Accounting](./507Accounting)|  
  
  
|[FreeRadius](./401FreeRadius)|[OpenLdap](./601OpenLdap)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
# 2. Network.  
## 2.1 Prerequisites.  
- VM Daloradius is a clone of TemplateVM. See  [TemplateVM-Installation ](../../TemplateVM/wiki/101Installation).  
- A freeradius server is required. See [Freeradius-Installation](./405InstanceFreeRadiusSql).  
- A dns server is required. See  [Powerdns-Installation](../../PowerDNS/wiki/101Network).  
  
The status of selinux is permissive.  
`getenforce`  
```  
Permissive  
```  
```  
December 5  ,2026.  
- Redhat 10.3  
- Mariadb 12.3.4  
- PHP 8.6  
- Daloradius 2.4  
- Freeradius 3.2.11  
```  
  
  
  
## 2.2 Network configuration.  
See [Daloradius synoptic](./501DaloRadius).  
  
This procedure is based on this example.  
Ip daloradius:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`192.168.70.41`  
Gateway daloradius :&nbsp;&nbsp;`192.168.70.254`  
IP freeradius:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`192.168.50.41`  
Ip dns1 :&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `192.168.90.41`  
  
Domain :&nbsp;&nbsp;&nbsp;&nbsp; `ol26modk.com`  
Servers name:  
`daloradius.ol26modk.com`  
`freeradius.ol26modk.com`  
`dns1.ol26modk.com`  
  
`vi /etc/hostname`  
```  
daloradius  
```  
Au prompt vous aurez : `<username>@daloradius`.  
  
`vi /etc/hosts`  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.70.41  daloradius.ol26modk.com  daloradius  
```  
`vi /etc/sysconfig/network`  
```  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=daloradius.ol26modk.com  
```  
Change Network.  
Example:  
IP: `192.168.70.41/24`  
Gateway: `192.168.70.254`  
Name Server: `192.168.90.41`  
Search domain: `ol26modk.com`  
`nmcli con mod eth0 ipv4.method "manual"  ipv4.addresses 192.168.70.41/24`  
`nmcli con mod eth0 ipv4.gateway 192.168.70.254`  
`nmcli con mod eth0 ipv4.dns  192.168.90.41`  
`nmcli con mod eth0 ipv4.dns-search  ol26modk.com`  
  
Read the new network configuration.  
`more /etc/NetworkManager/system-connections/eth0.nmconnection`  
  
Apply the new network configuration.  
  
 `ifconfig eth0 0.0.0.0`  
 `systemctl restart NetworkManager`  
 `ifconfig eth0`  
  
  
Update :  
  
RedHat may ask you to make a new subscription.  
`subscription-manager register --username <username> --password <password>   --force`  
  
`dnf  update`  
  
  
## 2.3 Firewall.  
  Take over the rules of the TemplateVM firewall.  
  See [Firewall Configuration](../../TemplateVM/wiki/103Firewall).  
### 2.3.1 Add the ports.  
` vi /etc/ufw/applications.d/ufw-custom`  
  
```  
[MYSQL]  
title=Mysql  
description=Mysql 3306  
ports=3306/tcp  
  
[DALORADIUS]  
title=Daloradius  
description=port 8000 et 8443  
ports=8000,8443/tcp  
```  
`ufw reload`  
### 2.3.2 Add the rules.  
```  
# access permitted  to freeradius only  
ufw allow in from 192.168.50.41 to any app MYSQL  
ufw allow 'WWW Full'  
# access permitted  to 192.168.80.0/29 only.  
ufw allow in from 192.168.80.0/29 to any app DALORADIUS  
```  
`ufw status verbose`  
```  
Status: active  
Logging: on (medium)  
Default: deny (incoming), deny (outgoing), disabled (routed)  
New profiles: skip  
To                         Action      From  
--                         ------      ----  
22                         ALLOW IN    192.168.20.0/29  
3306/tcp (MYSQL)           ALLOW IN    192.168.50.41  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
8000,8443/tcp (DALORADIUS) ALLOW IN    192.168.80.0/24  
  
80,443/tcp (WWW Full)      ALLOW OUT   Anywhere  
53 (DNS)                   ALLOW OUT   Anywhere  
123                        ALLOW OUT   Anywhere  
465/tcp (SMTP SSL)         ALLOW OUT   Anywhere  
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
993/tcp (IMAP SSL)         ALLOW OUT   Anywhere  
143/tcp (IMAP TLS)         ALLOW OUT   Anywhere  
```  
Restart the server.  
`reboot`  
  
  

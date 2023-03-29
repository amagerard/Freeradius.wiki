  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/OpenLdap  
|[01 Synoptic](./201OpenLdap)|02 Network|[03 Openldap](./203OpenLdap)|[04 PhpLdapAdmin](./204PhpLdapAdmin)|  
|:---|:---|:---|:---|  
|[05 Selinux](./205Selinux)|[06 GnomeShell](./206GnomeShell)|[07 Troubleshoots](./207Troubleshoots)|[08 Backup](./208Backup)|  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)||  
# 2. Network.  
## 2.1 Prerequisites.  
- VM Openldap is a clone of TemplateVM. See  [TemplateVM-Installation ](../../TemplateVM/wiki/01Installation).  
- A freeradius server is required. See [Freeradius-Installation](.01Network).  
- A dns server is required. See  [Powerdns-Installation](../../PowerDNS/wiki/01Network).  
- A mail server is recommended. See [Mail-Installation](../../Mail/wiki/01Network).  
  
The status of selinux is 'permissive'.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
The 5 subnets were created by pfsense.  
AD:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  `192.168.40.0/24`  
RADIUS:&nbsp;&nbsp;  `192.168.50.0/24`  
SERVER:&nbsp;&nbsp;  `192.168.60.0/24`  
MYSQL:&nbsp;&nbsp;  `192.168.70.0/24`  
DNS:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`192.168.90.0/24`  
  
 See [Openldap sypnotic](./201OpenLdap).  
  
  
If you are an apprentice, you can put all the servers in the same subnet.  
  
Uninstall msmtp if you are using a mail server.  
`dnf remove msmtp`  
  
## 2.2 Network configuration.  
This procedure is based on this example.  
Ip Openldap:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`192.168.60.70`  
Gateway Openldap :&nbsp;&nbsp;`192.168.60.254`  
IP Freeradius:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`192.168.50.41`  
Ip dns1 :&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `192.168.90.41`  
Ip mail :&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.41`  
Domain :&nbsp;&nbsp;&nbsp;&nbsp; `ol26modk.com`  
Servers name:  
`openldap.ol26modk.com`  
`freeradius.ol26modk.com`  
`dns1.ol26modk.com`  
`mail.ol26modk.com`  
  
`vi /etc/hostname`  
```  
openldap  
```  
Au prompt vous aurez : `<username>@openldap`.  
  
This file is consulted before access to the Internet.  
`vi /etc/hosts`  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.60.70  openldap.ol26modk.com  openldap  
```  
`vi /etc/sysconfig/network`  
```  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=openldap.ol26modk.com  
```  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
Put a “#” in front of the line to deactivate the dhcp and  
remove the “#” for the static IP.  
```  
# config ethernet card -------  
NAME=eth0  
DEVICE=eth0  
HWADDR="00:0C:29:F7:26:15"  
ONBOOT="yes  
#  
### mode dhcp ------  
#BOOTPROTO="dhcp"  
#  
### mode static -------  
BOOTPROTO="none"  
IPADDR=192.168.60.70  
# prefix CIDR as netmask  
PREFIX=24  
GATEWAY=192.168.60.254  
#  
###  DNS  
DNS1=192.168.90.41  
#DNS2=  
DOMAIN="ol26modk.com"  
```  
Do not forget to change the mac address of the network card.  
  
Reset the network card.  
`ifconfig eth0 0.0.0.0`  
`systemctl restart NetworkManager`  
`ifconfig`  
  
Update :  
`dnf  update`  
## 2.3 Firewall.  
  Take over the rules of the TemplateVM firewall.  
  See [Firewall Configuration](../../TemplateVM/wiki/03Firewall).  
### 2.3.1 Add the rules.  
```  
ufw allow LDAP  
ufw allow LDAPS  
ufw allow 'WWW Full'  
```  
`ufw status verbose`  
```  
Default: deny (incoming), deny (outgoing), disabled (routed)  
New profiles: skip  
  
To                         Action      From  
--                         ------      ----  
22                         ALLOW IN    192.168.1.0/29  
389/tcp (LDAP)             ALLOW IN    Anywhere  
636/tcp (LDAPS)            ALLOW IN    Anywhere  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
  
80,443/tcp (WWW Full)      ALLOW OUT   Anywhere  
25/tcp (SMTP)              ALLOW OUT   Anywhere  
53 (DNS)                   ALLOW OUT   Anywhere  
67,68/udp (DHCP)           ALLOW OUT   Anywhere  
123/udp (NTP2)             ALLOW OUT   Anywhere  
465/tcp (SMTP SSL)         ALLOW OUT   Anywhere  
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
993/tcp (IMAP SSL)         ALLOW OUT   Anywhere  
143/tcp (IMAP TLS)         ALLOW OUT   Anywhere  
```  
  

[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/SambaAd  
  
|[01-  Synoptic](./301ADserver)|[02-  ActiveDirectory](./302ActiveDirectory)|02- Samba-AD|[4-  PdnsRecursor](./304PdnsRecursor)|  
|:---|:---|:---|:---|  
|[5- Maintenance](./305Maintenance)|[6- Selinux](./306Selinux)| | |  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)|  |  
  
  
  
  
# 2. Samba-AD Network.  
## 2.1 Prerequisites.  
  
The SambaAD server  is a TemplateVM clone. See [installation TemplateVM](../../TemplateVM/wiki/01Installation).  
  
Selinux must be and will always be  "permissive".  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
For this example.  
Name AD server: `thot.dw.learn.lan`  
Ip AD server: `192.168.40.47/24`  
gateway: `192.168.40.254`  
Domain name: `dw.learn.lan`  
  
## 2.2 Hostname.  
  
`vi /etc/hosts`  
```  
192.168.40.47 thot.dw.learn.lan thot  
```  
`vi /etc/hostname`  
```  
thot.dw.learn.lan  
```  
  
`vi /etc/sysconfig/network`  
```  
# Created by anaconda  
networking=yes  
HOSTNAME=thot.dw.learn.lan  
```  
  
## 2.3 Ethernet Card.  
  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
```  
## config ethernet card  
NAME=eth0  
DEVICE=eth0  
HWADDR="00:50:56:39:11:E0"  # Mettre votre Addr Mac  
ONBOOT="yes"  
#  
### mode dhcp ###  
#BOOTPROTO="dhcp"  
#  
### mode static ###  
BOOTPROTO="none"  
IPADDR=192.168.40.47  
#Prefix = cidr as netmask  
PREFIX=24  
GATEWAY=192.168.40.254  
#  
###  DNS ###  
DNS1=1.1.1.1  
#DNS2=8.8.8.8  
DOMAIN="dw.learn.lan"  
```  
  
Restart.  
`reboot`  
  
## 2.4 Firewall.  
Add rules for firewall.  
`vi /etc/ufw/applications.d/ufw-custom`  
```  
[SRVADS]  
title=SRVADS  
description=Firewall access srvads  
ports=88,135,389,445,464,636,3268,3269,50000:51000,49152:65535/tcp|88,389,464/udp  
```  
`ufw reload`  
  
`ufw allow IN SRVADS`  
`ufw allow OUT SRVADS`  
  
## 2.5 Others.  
Disable Avahi-Daemon (mDNS / Hello protocol).  
`systemctl stop avahi-daemon.service avahi-daemon.socket`  
`systemctl disable avahi-daemon.service avahi-daemon.socket`  
  
After restarting, configuring the language of the system in English to facilitate   the search for problems in the logs.  
`dnf install glibc-langpack-en`  
`localectl set-locale LANG=en_US.utf8`  
`localectl status`  
  
Check the useful packages to install.  
` dnf install   epel-release  wget sudo screen nmap telnet tcpdump rsync net-tools bind-utils htop `  
  
# 3. Samba-AD  Install.  
Updating from 4.19 to 4.20 does not work with tis-sysvolsync (may 26, 2024).  
You will not be able to synchronize Sysvol between the 2 controllers. 
I think it is possible with modifications but I will not give you the procedure.  
That will be for later.  

## 3.1 Repository.  
The installation made by `samba.tranquil.it`.  
It's version 4.20 July 27, 2024.  
`https://samba.tranquil.it/doc/en/samba_config_server/redhat8/server_install_samba_redhat.html`  
  
`wget -O /etc/pki/rpm-gpg/RPM-GPG-KEY-TISSAMBA-9 https://samba.tranquil.it/RPM-GPG-KEY-TISSAMBA-9`  
` rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-TISSAMBA-9`  
  
Edit tissamba.repo.  
`vi /etc/yum.repos.d/tissamba.repo`  
Add these lines.  
```  
[tis-samba]  
name=tis-samba  
baseurl=https://samba.tranquil.it/redhat9/samba-4.20/  
gpgcheck=1  
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-TISSAMBA-9  
```  
`dnf update`  
  
## 3.2 Installation of Samba Ad.  
The samba-gpupdate package disappeared with version 4.20.  
It is only at samba.tranquil.it.  
  
`dnf install samba samba-dc samba-winbind samba-winbind-clients krb5-workstation ldb-tools bind chrony bind-utils samba-client `  
  
  
### 3.1.1 Krb5.  
  
Samba Active Directory Domaine Adjustment.  
Settings  kerberos.  
Domain Name: `dw.learn.lan`.  
Make a backup of krb5.conf.  
`cp /etc/krb5.conf /etc/krb5.conf_ori`  
Erase krb5.conf.  
`> /etc/krb5.conf`  
Edit krb5.conf.  
`vi /etc/krb5.conf`  
```  
[libdefaults]  
  default_realm = DW.LEARN.LAN  
  dns_lookup_kdc = false  
  dns_lookup_realm = false  
  
[realms]  
  DW.LEARN.LAN = {  
  kdc = 127.0.0.1  
  }  
  ```  
### 3.1.2 Settings nsswicht.  
 `vi /etc/nsswitch.conf`  
Change "files windind" for theses lines.  
 ```  
 passwd:     files  winbind  
 shadow:     files  winbind  
 group:      files  winbind  
 ``` 


### 3.1.3 Settings Samba.  
  
Make a backup of samba  
  `cp /etc/samba/smb.conf  /etc/samba/smb.conf_ori`  
Erase smb.conf.  
`> /etc/samba/smb.conf`  
  
Configure Samba with the role of domain controller. In the line that follows,  
you will think of changing both the name of the Kerberos kingdom, and the short  
name of the domain (Netbios name).  
Samba-tools needs python3-markdown.  
`dnf install python3-markdown`  
`samba-tool domain provision --realm=DW.LEARN.LAN --domain DW.LEARN --server-role=dc`  
Reset the Administrator password.  
`samba-tool user setpassword administrator`  
  
`vi /etc/samba/smb.conf`  
Check the DNS forwarder line = `xxx.xxx.xxx.xxx` in your `/etc/samba/smb.conf`  file.  
It must point to a valid DNS server.  
Example `dns forwarder = 1.1.1.1 `  
  
Change DNS resolution for the local machine.  
`cd /etc/sysconfig/network-scripts`  
Edit Network interface.  
`vi ifcfg-eth0`  
```  
###  DNS ###  
DNS1=127.0.0.1  
DOMAIN="dw.learn.lan"  
```  
Restart Network service.  
`systemctl restart NetworkManager`  
  
The Samba Domain Creation Script creates a `/var/lib/samba/private/krb5.conf` useless file.  
It must be deleted and replaced by a symbolic link to the /etc/krb5.conf file.  
`rm -f /var/lib/samba/private/krb5.conf`  
`ln -s /etc/krb5.conf /var/lib/samba/private/krb5.conf`  
 
Enable Samba so that it starts automatically at the next reboot.  
`systemctl enable --now samba`  
  
Restart the machine.  
`reboot`  
  
Check samba AD.  
`kinit Administrator`  
```  
Password for Administrator@DW.LEARN.LAN:  
Warning: Your password will expire in 41 days on Tue 19 Mar 2024 03:15:07 PM CET  
```  
  
`klist`  
```  
Ticket cache: FILE:/tmp/krb5cc_1000  
Default principal: Administrator@DW.LEARN.LAN  
  
Valid starting       Expires              Service principal  
02/06/2024 15:32:39  02/07/2024 01:32:39  krbtgt/DW.LEARN.LAN@DW.LEARN.LAN  
        renew until 02/07/2024 15:32:34  
```  
`nslookup thot.dw.learn.lan`  
```  
Server:         127.0.0.1  
Address:        127.0.0.1#53  
  
Name:   thot.dw.learn.lan  
Address: 192.168.40.47  
```  
`nslookup google.fr`  
```  
Server:         127.0.0.1  
Address:        127.0.0.1#53  
  
Non-authoritative answer:  
Name:   google.fr  
Address: 142.250.179.99  
Name:   google.fr  
Address: 2a00:1450:4007:808::2003  
```  
`wbinfo -u`  
```  
DW.LEARN\administrator  
DW.LEARN\guest  
DW.LEARN\krbtgt  
```  
`kdestroy`  to empty klist.  
`klist`  
  
Be careful the account is administrator and not admininistrateur.  
  
## 3.2  Chrony.  
`vi /etc/chrony.conf`  
Add these settings.  
```  
# Windows computer synchronization  
ntpsigndsocket  /var/lib/samba/ntp_signd  
```  
The chrony time daemon listens on the localhost interface on UDP port 323.  
`vi /etc/chrony.conf`  
Add these line  
```  
#Not daemon listens on the localhost interface on UDP port 323  
cmdport 0  
```  
Add subnet authorization.  
`vi /etc/chrony.conf`  
```  
#authorization  
allow <your subnet>/24  
```  
`chown root:chrony /var/lib/samba/ntp_signd/`  
`chmod 750 /var/lib/samba/ntp_signd/`  
`systemctl restart  chronyd`  
Add rule ntp and dns on firewall.  
`ufw allow IN ntp`  
`ufw allow IN dns`  
  
  
From a computer attached to the domain dw.learn.lan.  
On the Windows Administrator computer.  
Open administrator console.  
```  
w32tm /config /syncfromflags:domhier  
w32tm /config /update  
w32tm /resync /nowait  
```  
All is OK.  
  
Find the bug about  NTP  on Windows .  
From a computer attached to the domain dw.learn.lan.  
On the Windows Administrator computer.  
Open regedit .  
```  
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\W32Time\Config]  
"FileLogSize"=dword:10000000  (REG_DWORD --> dword)  
"FileLogName"="C:\Windows\Temp\w32time.log" (REG_SZ --> string)  
"FileLogEntries"="0-300"  (REG_SZ --> string)  
```  
Operation in NTP mode named.  
From a computer attached to the domain dw.learn.lan.  
On the Windows Administrator computer.  
Open regedit.  
```  
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\W32Time\Parameters]  
...  
"Type"="NTP"  
"ntpserver"="thot.dw.learn.lan"  
```  
  
Stop and start time service.  
From a computer attached to the domain dw.learn.lan.  
On the Windows Administrator computer.  
Open administrator console.  
`net stop w32time`  
`net start w32time`  
  
Check synchronization.  
`w32tm /monitor`  
  
## 3.3 Install RSAT  
From a computer attached to the domain dw.learn.lan.  
Open session with administrator.  
Go to settings.  
```   
Apps  or System  
    optional feature  
       View Features.  
         RSAT: Active Directory Domain Services and Lightweight Directory Services Tools.  
         RSAT: Group Policy Management Tools.  
         RSAT: DNS Server tools.  
```  
After install go to "All apps" and "Windows Tools" (Windows 11).  

## 3.4 Samba-tool.  
  
### 3.4.1  Users and groups.  
  
`https://sleeplessbeastie.eu/2022/05/16/how-to-manage-unix-groups-and-users-in-samba-active-directory/`  
  
Create groups.  
`samba-tool group add cats --gid-number 8000 --nis-domain OCTOCAT --description "Cats group"`  
  
Edit group.  
`samba-tool group edit cats`  
  
Create users.  
```  
samba-tool user create \  
                octo 0ctOpass \  
                  --given-name Octo --surname Cat --home-directory /home/octocat \  
                  --uid octo --uid-number 10000 --gid-number 10000 \  
                  --unix-home /home/octocat  \  
                  --gecos 'Octo Cat' \  
                  --nis-domain OCTOCAT \  
                  --login-shell=/bin/bash  
```  
`samba-tool user create bigcatop  vmDev8Pass!`  
  
Display user information.  
`samba-tool user show bigcatop`  
  
Get user groups.  
`samba-tool user getgroups bigcatop`  
  
List users.  
`samba-tool user list`  
  
Define password expiration.  
`samba-tool user setexpiry --days 120 bigcatop`  
`samba-tool user setexpiry --noexpiry bigcatop`  
  
Add user to group.  
`samba-tool group addmembers cats bigcatop,toto`  
  
List groups.  
`samba-tool group list`  
  
List group members.  
`samba-tool group listmembers cats`  
  
Remove user from a group.  
`samba-tool group removemembers cats bidcatop`  
  
Delete group.  
`samba-tool group delete cats`  
  
Delete user.  
`samba-tool user delete  bigcatop`  
  
  
Change user password.  
`samba-tool user password -U bigcatop`  
  
  
### 3.4.2 DCs.  
  
View FSMO role owners.  
`samba-tool fsmo show`  
  
Verifying synchronization in multiple DCs.  
`samba-tool drs showrepl`  
  
Transfer of FSMO roles.  
Execution must be done on the domain controller that takes over the role(s).  
`samba-tool fsmo transfer --role=all -U administrator`  
  
Removing a domain controller.  
The execution must be done on the domain controller that is removed from the domain  
with a local account (not from the domain).  
`samba-tool domain demote -U administrator`  
  

  
  
  
  
  
  
  
  
  

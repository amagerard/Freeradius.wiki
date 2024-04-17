  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/SambaAd  
  
|[01-  Synoptic](./301ADserver)|[02-  ActiveDirectory](./302ActiveDirectory)|[02- Samba-AD](./302SambaAD)|[4-  PdnsRecursor](./304PdnsRecursor)|  
|:---|:---|:---|:---|  
|5- Maintenance|[6- Selinux](./306Selinux)| | |  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)|  |  
  
  
  
# 5. Maintenance  
  
## 5.1 Update.  
`https://samba.tranquil.it/doc/en/samba_config_server/redhat8/server_upgrade_samba_redhat.html`  
Download last version.  
Example Redhat 9  
`wget -O /etc/pki/rpm-gpg/RPM-GPG-KEY-TISSAMBA-9 https://samba.tranquil.it/RPM-GPG-KEY-TISSAMBA-9`  
`rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-TISSAMBA-9`  
Make a backup before update.  
```  
samba -V  
samba-tool ntacl sysvolcheck  
samba-tool ntacl sysvolreset  (if there are errors)  
samba-tool ntacl sysvolcheck  
samba-tool dbcheck --cross-ncs  
samba-tool dbcheck --cross-ncs --fix --yes  (if there are errors)  
systemctl stop samba  
rsync  -avAX  /var/lib/samba/ /root/backup_samba_20240417/  
systemctl start samba  
```  
Check again  Samba-AD.  
```  
samba -V  
systemctl restart samba  
samba-tool ntacl sysvolcheck  
samba-tool ntacl sysvolreset  (if there are errors)  
samba-tool ntacl sysvolcheck  
samba-tool dbcheck --cross-ncs  
samba-tool dbcheck --cross-ncs --fix --yes  (if there are errors)  
```  
`dnf update`  
Updating 4.19 to 4.19.5 has no problem.  
Check again  Samba-AD.  
```  
samba -V  
systemctl restart samba  
samba-tool ntacl sysvolcheck  
samba-tool ntacl sysvolreset  (if there are errors)  
samba-tool ntacl sysvolcheck  
samba-tool dbcheck --cross-ncs  
samba-tool dbcheck --cross-ncs --fix --yes  (if there are errors)  
```  
## 5.2 Security.  
`https://samba.tranquil.it/doc/en/samba_advanced_methods/samba_active_directory_higher_security_tips.html`  
### 5.2.1 Disable null session connections.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Restrict null session  
  restrict anonymous = 2  
```  
### 5.2.2 Disable netbios.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
       # Disable Netbios  
        disable netbios = yes  
        smb ports = 445  
```  
### 5.2.3 Disable printer support.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Disable printer support  
printcap name = /dev/null  
load printers = no  
disable spoolss = yes  
printing = bsd  
```  
### 5.2.4  Disable NTLMv1.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Disable NTLMv1  
ntlm auth = mschapv2-and-ntlmv2-only  
```  
### 5.2.5 Replace the certificate with a certificate validated by your Organization.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Certificat  
tls enabled = yes  
tls keyfile = /etc/pki/tls/private/thot.key  
tls certfile = /etc/pki/tls/certs/thot.crt  
tls cafile = /etc/pki/tls/certs/CA.crt  
```  
`chmod 600 /etc/ssl/private/thot.key`  
### 5.2.6 Generate additional password hashes.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Generate additional password hashes  
password hash userPassword schemes = CryptSHA256 CryptSHA512  
```  
### 5.2.7 Protect wpad and isatap DNS fields.  
```  
samba-tool dns add `hostname -s` `hostname -d` wpad A 127.0.0.1 -P  
samba-tool dns add `hostname -s` `hostname -d` isatap A 127.0.0.1 -P  
```  
### 5.2.8 Limit dynamic port range.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
#limit dynamic plage  
rpc server dynamic port range = 50000-50500  
```  
Reconfigure the firewall  
`vi /etc/ufw/applications.d/ufw-custom`  
```  
[SRVADS]  
title=SRVADS  
description=Firewall access Educpedia  
ports=88,135,389,445,464,636,3268,3269,5000:50500/tcp|88,389,464/udp  
```  
Delete SRVADS and add again.  
`ufw reload`  
`ufw status numbered`  
`ufw delete [n]`  
`ufw allow IN SRVADS`  
`ufw allow OUT SRVADS`  
`ufw status verbose`  
### 5.2.9 Limit subnets that can do DNS recursion.  
Only if you have installed Bind-DLZ.  
  
In the named configuration, replace the line:  
`vi /etc/named.conf`  
```  
allow-query { any; };  
```  
…with the list of authorized subnets:  
```  
allow-query { 192.168.80.0/24;  
              192.168.40.0/24;  
               };  
```  
`systemctl restart named`  
  
### 5.2.10 Limiting kerberos cipher suites.  
Edit krb5.conf.  
`vi /etc/krb5.conf`  
Add these lines in  
```  
[libdefaults]  
allow_weak_crypto = false  
permitted_enctypes = aes256-cts-hmac-sha1-96 aes128-cts-hmac-sha1-96 camellia256-cts-cmac camellia128-cts-cmac  
```  
`systemctl restart samba`  
Check administrator password.  
`kinit administrator`  
  
### 5.2.11 Change password administrator expiration duration.  
By default the duration is 41 days.  
Go to windows administrator.  
Start button  
Windows Administravive Tools  
Active Directory Users And Computers  
```  
Users  
       Administrator  
               Properties  
                   Account  
                   Password never Expire  
                   Apply  
```  
### 5.2.12 Declare as time server The domain controller.  
Declare as time server The domain controller for all computers in the domain.  
  
Create a new GPO.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
  
```  
    Group Policy Objects.  
       New.  
           Name : force ntp server to domain controller  
  ```  
  Edit  
  ```  
  Computer configuration  
        Policies  
            Administrative templates  
                 System  
                        Windows Time Service  
                            Time Providers  
                                Configure Windows NTP Client  enabled  
                                       NtpServer: thot.lean.dw.lan,0x9  
                                       Type: NTP  
                                Enable Windows NTP Client   enabled  
                                Enable Windows NTP Server   enabled  
 ```  
  
Position the GPO with Default Domain Policy.  
Add "enforced".  
  
Information.  
  
Manually change provider.  
```  
Change provider.  
  net stop w32time  
      w32tm /query /peers /verbose  
      w32tm /config /syncfromflags:manual /manualpeerlist:"thot.dw.learn.lan"  
 net start  w32time  
```  
Check  windows time service.  
```  
w32tm /stripchart /computer:thot.dw.learn.lan  
w32tm /query /configuration  
w32tm /query /status  
w32tm /resync /force  
```  
### 5.2.13 change krbtgt password.  
`https://samba.tranquil.it/doc/en/samba_advanced_methods/samba_reset_krbtgt.html`  
It is recommended to change it regularly (e.g. every month or every two months).  
The ANSSI recommendation is currently every 40 days.  
It is preferable to do the password change on the machine that has the PDC role.  
In my case, I don't have any secondary controllers.  
If you have other  secondary controllers .  
Before changing the password, check that the replication works with all DCs:  
`samba-tool drs replicate thot-secondary  thot  dc=dw,dc=learn,dc=lan`  
  
Getting the KRBTGT password change script:  
`cd /root`  
```  
# Samba 4.19  
wget https://gitlab.com/samba-team/samba/raw/v4-19-stable/source4/scripting/devel/chgkrbtgtpass  
```  
Then run the script that was previously retrieved:  
`python3 chgkrbtgtpass`  
  
Ensure that the password has been updated by checking the last modification date:  
`pdbedit -Lv krbtgt`  
  
### 5.2.14 Enable ACLs and extended attributes (user_xattr) on affected partitions.  
During a power outage or any other system crash,this is highly recommended on a DC.  
`vi /etc/fstab`  
Replace defaults by "defaults,acl,user_xattr,barrier=1"  
```  
/dev/mapper/vgl0-root   /        ext4     defaults,acl,user_xattr,barrier=1      1 1  
/dev/mapper/vgl0-var    /var     ext4    defaults,acl,user_xattr,barrier=1       1 2  
/dev/mapper/vgl0-varlog /var/log                ext4     defaults,acl,user_xattr,barrier=1      1 2  
UID=79ac5fb9-656b-4311-a001-4f4f3da8e6b6    /home/share             ext4    defaults,acl,user_xattr,barrier=1  1 2  
UUID=9de982e5-596f-40f0-b87a-7824e664f8b4    /home/software          ext4    defaults,acl,user_xattr,barrier=1  1 2  
```  
  
## 5.3 Rsyslog Samba AD.  
`https://samba.tranquil.it/doc/en/samba_advanced_methods/samba_configure_rsyslog.html`  
There is a samba file for log rotation.  
`/etc/logrotate.d/samba`  
I changed the name audi_samba.log to log.audit_samba.  
log.audi_samba will be processed by `/etc/logrotate.d/samba`  
Add to the file `/etc/samba/smb.conf`:  
`vi /etc/samba/smb.conf`  
```  
[global]  
# rsyslog samba ad  
log level = 1 auth_json_audit:3@/var/log/samba/log.audit_samba\  
             kerberos:3@/var/log/samba/log.audit_kerberos   
```  
`systemctl restart samba`  
`systemctl restart rsyslog`  
 create  log rotation for log.audit_samba.  
 Before, sign out session and sign in session for generate logs.  
 `logrotate /etc/logrotate.d/samba  --verbose --force`  
 `ls -l /var/log/samba/old/log.audit_samba*`  
  
 ## 5.4 Configuring Fail2ban for Samba-AD.  
  
 ### 5.4.1 Install fail2ban.  
 `https://samba.tranquil.it/doc/en/samba_advanced_methods/samba_ad_fail2ban.html`  
 By default the AD environment allows to define password strategies that protect the domain  
 by blocking accounts that have attempted multiple unauthorized accesses.  
 If it is not done yet, validate that log redirection is activated in the file smb.conf.  
 `vi /etc/samba/smb.conf`  
 ```  
 [global]  
 # rsyslog samba ad  
 log level = 1 auth_json_audit:3@/var/log/samba/log.audit_samba  
 ```  
 Install the utility fail2ban:  
```  
# RedHat9 and derived distributions  
dnf install fail2ban  
```  
Disable the firewalld  because it is ufw for me.  
`systemctl stop firewalld`  
`systemctl disable firewalld`  
  
Edit the file 00-firewalld.conf.  
` cp /etc/fail2ban/jail.d/00-firewalld.conf  /etc/fail2ban/jail.d/00-firewalld.conf_ori`  
`vi  /etc/fail2ban/jail.d/00-firewalld.conf`  
```  
[DEFAULT]  
banaction = iptables-multiport  
banaction_allports = iptables-allports  
```  
Create the configuration file `/etc/fail2ban/filter.d/samba.conf`:  
`vi /etc/fail2ban/filter.d/samba.conf`  
```  
[Definition]  
failregex = NT_STATUS_WRONG_PASSWORD.*remoteAddress": "ipv4:<HOST>:  
```  
Create the configuration file `/etc/fail2ban/jail.d/samba.conf`:  
`vi /etc/fail2ban/jail.d/samba.conf`  
```  
[samba]  
filter = samba  
enabled = true  
action = iptables-multiport[name=samba, port="88,135,389,445,464,636,3328,3329", protocol=tcp]  
#   mail[name=samba, dest=technique@mondomaine.fr]  
logpath = /var/log/samba/log.audit_samba  
maxretry = 5  
findtime = 600  
bantime = 600  
```  
To exclude some IP addresses from fail2ban,  
create the file `/etc/fail2ban/jail.d/customisation.local`:  
`vi /etc/fail2ban/jail.d/customisation.local`  
```  
[DEFAULT]  
#administrator computer  
ignoreip = 192.168.80.50  
```  
Enable fail2ban:  
`systemctl enable --now  fail2ban`  
  
### 5.4.2 How do I unlock a machine after cleaning?.  
  
To unlock an IP address:  
`fail2ban-client set samba unbanip <COMPUTER_IP>`  
  
Display blocked IP addresses:  
`fail2ban-client status samba`  
  
  
## 5.5 Backup and restore Samba AD.  
  
### 5.5.1 Backing up and restoring a Samba domain.  
`https://samba.tranquil.it/doc/en/samba_advanced_methods/samba_backup_restore_rename.html`  
To date, I have not tested the restoration.  
  
First we launch a samba-tool domain backup rename which will perform an online backup  
while modifying the domain name on each of the objects:  
```  
samba-tool ntacl sysvolcheck  
samba-tool dbcheck --cross-ncs  
samba-tool domain backup rename thot2 dw.test.lan --server=thot.dw.learn.lan  --targetdir=/root/backup_rename_20240317/ -Uadministrator  
```  
If there are errors with `samba-tool ntacl sysvolcheck` then make `samba-tool ntacl sysvolreset`  
and redo again `samba-tool ntacl sysvolcheck`  
  
Then the domain is restored with a samba-tool domain backup restore on a machine that has been  
configured with the new DNS suffix:  
```  
samba-tool domain backup restore --backup-file=/root/backup_rename_20240317/samba-backup-dw.test.lan-2024-03-17T16-52-11.437506.tar.bz2   --targetdir=/var/lib/samba --newservername=thot2.dw.test.lan  --site="Default-First-Site-Name" --host-ip=192.168.40.48`  -Uadministrator  
```  
### 5.5.2 Backing up and restoring a Samba domain (Github).  
`https://github.com/hobby-labs/samba-ad-container/issues/1`  
To date, I have not tested the restoration.  
  
First we launch a samba-tool domain backup rename which will perform an online backup  
while modifying the domain name on each of the objects:  
```  
samba-tool ntacl sysvolcheck  
samba-tool dbcheck --cross-ncs  
samba-tool domain backup online --targetdir=/root/backup_rename_20240310_github  --server=thot.dw.learn.lan  -UAdministrator  
```  
If there are errors with `samba-tool ntacl sysvolcheck` then make `samba-tool ntacl sysvolreset`  
and redo again `samba-tool ntacl sysvolcheck`  
  
Known limitation of the restore.  
  
There are some limitations of the restore.  
  
* Having to use a different directory to the default installation location.  
* Having to specify a different DC server-name to what was previously in your network.  
  
To minimize these annoyances, these method we can use.  
  
* Restore the backup-file onto the temporary DC and start Samba.  
* Rejoin the original DCs to the temporary DC one at a time. You can re-use the same server-name and default installation location during the join.  
* Once all the original DCs have joined the restored domain, you can remove the temporary DC (i.e. using 'samba-tool domain demote').  
  Your network of DCs should now be exactly the same as it was previously (except hopefully now in a valid working state!).  
  
Restore.  
`thot2.dw.test.lan` is your temporary DC.  
```  
samba-tool domain backup restore --backup-file=/root/backup_rename_20240310_github/samba-backup-dw.learn.lan-2024-03-17T16-56-18.148653.tar.bz2  --newservername=thot2.dw.test.lan  --targetdir=  
/var/lib/samba --newservername=thot2.dw.test.lan  --site="Default-First-Site-Name" --host-ip=192.168.40.48`  -Uadministrator  
```  
  
## 5.6 Auditing access to SYSVOL and NetLogon directories.  
Already done if you have installed bind-dlz.  
  
Add in `/etc/samba/smb.conf`:  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Auditing to Sysvol and NetLogon  
full_audit:failure = none  
full_audit:success = pwrite write renameat  
full_audit:prefix = IP=%I|USER=%u|MACHINE=%m|VOLUME=%S  
full_audit:facility = local7  
full_audit:priority = NOTICE  
```  
Then in the sections `[sysvol]` and `[netlogon]`, add:  
```  
[sysvol]  
vfs objects = dfs_samba4, acl_xattr, full_audit  
  
[netlogon]  
vfs objects = dfs_samba4, acl_xattr, full_audit  
```  
`systemctl restart samba`  
  
## 5.7 Default GPO for Domain users.  
```  
Computer configuration  
Policies  
Windows settings  
  Security Settings  
  Account Policies/Password Policy  
      Enforce password history 24 passwords remembered  
       Maximum password age 31 days  
       Minimum password age 1 days  
       Minimum password length 8 characters  
       Password must meet complexity requirements Enabled  
 Local Policies/security Options  
   Accounts  
   Accounts: Guest account status  disable  
   Network Access  
   Network access: Do not allow anonymous enumeration of SAM accounts and shares   enabled  
  
   Network Security  
          Network security: Do not store LAN Manager hash value on next password change  enabled  
  
  
 ```  
## 5.8 Samba-tool.  
List command samba-tool.  
`samba-tool --help`  
after to see the other options.  
`samba-tool <options>   --help`  
Example.  
`samba-tool group add --help`  
`samba-tool group add freeradius`  
  
  
  
  
  
  
  
  
  

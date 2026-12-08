[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/FreeRadius  
|01 Sypnoptic|[02 Network](./402Network)|[03 FreeRadius](./403FreeRadius)|[04 InstanceDefault](./404InstanceDefault)|  |  
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./405InstanceFreeRadiusSql)|[06 InstanceLdap](./406InstanceFreeRadiusLdap)|[07 InstanceAD](./407InstanceFreeRadiusAD)|[08 Selinux](./408Selinux)|[09 GnomeShell](./409GnomeShell)|  
  
  
|[DaloRadius](./501DaloRadius)|[OpenLdap](./601OpenLdap)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
  
# 1 Sypnotic.  
```  
|  
                                       | ---- SRVAD  --- Thot --------- 192.168.40.47/24  ---- thot.dw.learn.lan  
         |------|          |-------|   | ---- MYSQL  --- Daloradius- -- 192.168.70.41/24  ---- daloradius.ol26modk.com  
 --Wan-- |Router| ---LAN---|Pfsense|---| ---- RADIUS --- [Freeradius]-- 192.168.50.41/24  ---- freeradius.ol26modk.com  
         |------|          |-------|   | ---- USERS|---- Station1  ---- 192.168.80.1/24   ---- station1.ol26modk.com  
                                       |           |---- Station2  ---- 192.168.80.2/24   ---- station2.dw.learn.lan  
                                       | ---- WIFI ------Router Wifi -- 192.168.100.1/24  
                                       |                       |  
                                       |             |------ WAN -------|  
                                       |             |  R9000   DD-WRT  |                 Wifi WPA2 Enterprise  
                                       |             |      SSID        |       |---------- |------------|-----------|  
                                       |             | [sqlradius ]1812 | -LAN- |[sqlradius]|[ldapradius]|[adradius] |  
                                       |             | [ldapradius]2812 |       |10.0.5.0/28|10.0.6.0/28 |10.0.7.0/28|  
                                       |             | [ adradius ]3812 |       |-----------|------------|-----------|  
                                       |             |------------------|  
                                       |  
                                       | ---- SRV--|----- Mail -------  192.168.60.41/24  ---- mail.ol26modk.com  
                                       |           |                                      ---- smtp.ol26modk.com  
                                       |           |                                      ---- imap.ol26modk.com  
                                       |           |                                      ---- MX ol26modk.com  
                                       |           |                                      ---- hermes.ol26modk.com  
                                       |           |                                      ---- relaysmtp to any  
                                       |           |----- Wikijs ----- 192.168.60.50/24   ---- wikijs.ol26modk.com  
                                       |           |----- Openldap --- 192.168.60.70/24   ---- openldap.ol26modk.com  
                                       |  
                                       | ----  DNS  ----- Dns1 ------- 192.168.90.41/24- ----- dns1.ol26modk.com  
                                                                                      Redirect to ol26modk.com port 8669 to localhost  
                                                                                      Redirect to dw.learn.lan  port 53 to  Thot  
                                                                                      Redirect default port 5345  to AdGuardHome  
  
|---------------------------------------------- Hypervisor Proxmox ---9.2.26--------------------------------------------------------|  
Updated december 08, 2026.  
```  
  

  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/DaloRadius  
  
|01 Synoptic|[02 Network](./102Network)|[03 Daloradius](./103DaloRadius)|[04 Selinux](./104Selinux)|[05 Backup](./105Backup)|[06 GnomeShell](./106GnomeShell)| [7 Accounting](./107Accounting)|  
|:---|:---|:---|:---|:---|:---|:---|   
|[FreeRadius](./01FreeRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  |   
  
# 1 Sypnotic.  
```  
|  
                                       | ---- SRVAD  ---- Dc1 ----------192.168.40.41/24  ---- dc1.ol26modk.local  
         |------|          |-------|   | ---- MYSQL  ----[Daloradius]-- 192.168.70.41/24  ---- daloradius.ol26modk.com  
 --Wan-- |Router| ---LAN---|Pfsense|---| ---- RADIUS ---- Freeradius -- 192.168.50.41/24  ---- freeradius.ol26modk.com  
         |------|     |    |-------|   | ---- USERS|----- Station1  --  192.168.80.1/24   ---- station1.ol26modk.com  
                      |                |           |----- Station2  --  192.168.80.2/24   ---- station2.ol26modk.local  
                      |                |  
                      |                | ---- SRV  |----- Mail -------  192.168.60.41/24  ---- mail.ol26modk.com  
               |-----------------|     |           |                                      ---- smtp.ol26modk.com  
               |  Router Wifi    |     |           |                                      ---- imap.ol26modk.com  
               |      AP         |     |           |                                      ---- MX ol26modk.com  
               | sqlradius 1812  |     |           |                                      ---- hermes.ol26modk.com  
               | ldapradius 2812 |     |           |                                      ---- relaysmtp to any  
               | adradius  3812  |     |           | ----- Wikijs ----- 192.168.60.50/24  ---- wikijs.ol26modk.com  
               |---------------- |     |           | ----- Openldap --- 192.168.60.70/24  ---- openldap.ol26modk.com  
                 Linksys DD-WRT        |       
                                       | ----  DNS  ----- Dns1 -------- 192.168.90.41/24  ---- dns1.ol26modk.com  
                                                                                      Redirect to ol26modk.com port 8669  
                                                                                      Redirect to ol26modk.local DC1  
                                                                                      Redirect default  to 1.1.1.1  
                             |----------------------------- Hypervisor ----------------------------------------------------|  
                                                                              
```  

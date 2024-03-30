  
  
  
[Almalinux](../../TemplateVM/wiki/home)    
### Almalinux/FreeRadius    
|01 Sypnoptic|[02 Network](./02Network)|[03 FreeRadius](./03FreeRadius)|[04 InstanceDefault](./04InstanceDefault)|  |    
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./05InstanceFreeRadiusSql)|[06 InstanceLdap](./06InstanceFreeRadiusLdap)|[07 InstanceAD](./07InstanceDreeRadiusAD)|[08 Selinux](./08Selinux)|[09 GnomeShell](./09GnomeShell)|  
|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|[SambaAD]](./301ADserver)|  |  |  
# 1 Sypnotic.  
```  
|  
                                       | ---- SRVAD  ---- Dc1 ----------192.168.40.41/24  ---- dc1.ol26modk.local  
         |------|          |-------|   | ---- MYSQL  ---- Daloradius -- 192.168.70.41/24  ---- daloradius.ol26modk.com       
 --Wan-- |Router| ---LAN---|Pfsense|---| ---- RADIUS ----[Freeradius]-- 192.168.50.41/24  ---- freeradius.ol26modk.com  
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
                                                                                      Redirect to ol26modk.com port 8669 to localhost  
                                                                                      Redirect to ol26modk.local port 53 to  dc1   
                                                                                      Redirect default port 53  to 1.1.1.1  
                             |----------------------------- Hypervisor ----------------------------------------------------|  
                                                                                      
```  
  

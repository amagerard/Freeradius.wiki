
[Almalinux](../../TemplateVM/wiki/home)    
### Almalinux/FreeRadius    
|[01 Sypnoptic](./01FreeRadius)|[02 Network](./02Network)|[03 FreeRadius](./03FreeRadius)|[04 InstanceDefault](./04InstanceDefault)|  |    
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./05InstanceFreeRadiusSql)|[06 InstanceLdap](./06InstanceFreeRadiusLdap)|[07 InstanceAD](./07InstanceDreeRadiusAD)|[08 Selinux](./08Selinux)|[09 GnomeShell](./09GnomeShell)|  
|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|[SambaAD](./301ADserver)|10 Troubleshoot|  |  

# 10. Troubleshoot.  
## 10.1 Critical freeradius service (november 28, 2024).  

https://forums.rockylinux.org/t/rocky-linux-and-openssl-3-2-2/16622  

You have updated almalinux to 9.5.  
The freeradius service does not start anymore.  
You have this message:  
`libssl version mismatch. built: 30000070 linked: 30200020`  
the solution is to recompile freeradius.  
```  
cd /opt/freeradius
./configure --prefix=/usr --sysconfdir=/etc
make
make install  
```  
Restart your freeradius service.  

  
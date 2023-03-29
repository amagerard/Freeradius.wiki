  
  
[Almalinux](../../TemplateVM/wiki/home)    
### Almalinux/FreeRadius    
|[01 Sypnoptic](./01FreeRadius)|[02 Network](./02Network)|03 FreeRadius|[04 InstanceDefault](./04InstanceDefault)|  |    
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./05InstanceFreeRadiusSql)|[06 InstanceLdap](./06InstanceFreeRadiusLdap)|[07 InstanceAD](./07InstanceDreeRadiusAD)|[08 Selinux](./08Selinux)|[09 GnomeShell](./09GnomeShell)|  
|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|[ADserver](./301ADserver)|  |  |  
# FreeRadius.  
The freeradius version is 3.2.2 (2023/03/10).  
This version does not exist in the Almalinux repositories.  
Installation will be from source.  
`https://freeradius.org/releases/`  
   
We will install several freeradius instances.  
- 1st instance by default.  
    This instance will be used for updates.  
- 2nd instance "freeradius-sql".  
   Requires daloradius server installation.  
- 3rd instance "freeradius-ldap".  
   Requires the Openldap server installation.    
- 4th instance "freeradius-ad".  
   Requires the installation of a domain controller.  
   
If you dont want to install the Freeradius version from sources,  
Almalinux has in its depots the freeradius 3.0 version.  
You will miss you freeradius-mysql.  
`freeradius-mysql` is in Almalinux Dev.  
https://repo.almalinux.org/almalinux/9.1/apstream/x86_64/os/packages/  
You will only use MySQL Server if you install Daloradius on the Freeradius server.  
  

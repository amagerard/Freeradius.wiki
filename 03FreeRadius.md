[HOME](../../TemplateVM/wiki/home)  
### RedHat9/FreeRadius  
|[01 Sypnoptic](./01FreeRadius)|[02 Network](./02Network)|03 FreeRadius|[04 InstanceDefault](./04InstanceDefault)|  |  
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./05InstanceFreeRadiusSql)|[06 InstanceLdap](./06InstanceFreeRadiusLdap)|[07 InstanceAD](./07InstanceFreeRadiusAD)|[08 Selinux](./08Selinux)|[09 GnomeShell](./09GnomeShell)|  
|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|[SambaAD](./301ADserver)|  |  |  
# FreeRadius.  
The freeradius version is 3.2.7 (2025/01/31).  
This version does not exist in the RedHat repositories.  
Installation will be from source.  
`https://freeradius.org/releases/`  
  
We will install several freeradius instances.  
- `4`. instance by default.  
    This instance will be used for updates.  
   [04InstanceDefault](./04InstanceDefault)  
- `5`. instance "freeradius-sql".  
   Requires daloradius server installation.  
   [05InstanceSql](./05InstanceFreeRadiusSql)   
- `6`. instance "freeradius-ldap".  
   Requires the Openldap server installation.  
   [06InstanceLdap](./06InstanceFreeRadiusLdap)    
- `7`. instance "freeradius-ad".  
   Requires the installation of a domain controller.  
   [07InstanceAD](./07InstanceFreeRadiusAD) 
  
  
  
  
  

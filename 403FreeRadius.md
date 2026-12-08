[RedHat/FreeRadius](../../FreeRadius/wiki/home)  
### RedHat10/FreeRadius  
|[01 Sypnoptic](./401FreeRadius)|[02 Network](./402Network)|03 FreeRadius|[04 InstanceDefault](./404InstanceDefault)|  |  
|:---|:---|:---|:---|:---|  
|[05 InstanceSql](./405InstanceFreeRadiusSql)|[06 InstanceLdap](./406InstanceFreeRadiusLdap)|[07 InstanceAD](./407InstanceFreeRadiusAD)|[08 Selinux](./408Selinux)|[09 GnomeShell](./409GnomeShell)|  
  
  
|[DaloRadius](./501DaloRadius)|[OpenLdap](./601OpenLdap)|[Samba-AD](../../Samba-AD/wiki/01Network)|  
|:---|:---|:---|  
  
  
# FreeRadius.  
The freeradius version is 3.2.11 (2026/11/26).  
This version does not exist in the RedHat repositories.  
Installation will be from source.  
`https://freeradius.org/releases/`  
  
We will install several freeradius instances.  
- `4`. instance by default.  
    This instance will be used for updates.  
    [04InstanceDefault](./404InstanceDefault)  
- `5`. instance "freeradius-sql".  
   Requires daloradius server installation.  
   [05InstanceSql](./405InstanceFreeRadiusSql)  
- `6`. instance "freeradius-ldap".  
   Requires the Openldap server installation.  
   [06InstanceLdap](./406InstanceFreeRadiusLdap)  
- `7`. instance "freeradius-ad".  
   Requires the installation of a domain controller.  
  [07InstanceAD](./407InstanceFreeRadiusAD)  

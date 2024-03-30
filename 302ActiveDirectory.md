  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/ADserver  
|[01 Synoptic](./301ADserver)|02 ActiveDirectory| |  
|:---|:---|:---|  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|  
## 2. Active Directory. (Soon installation of samba-ad).  
I don't give you an Active Directory server tutorial.  
See `https://www.ittsystems.com/active-directory-setup-guide/`.  
Domain controller must have the same time as freeradius.  
Time server pool:`systemctl status chronyd | grep source`  
Time zone: `timedatectl`  
The dns of Active Directory will be redirected to dns1.  
Your domain controller server should be ready to continue.  

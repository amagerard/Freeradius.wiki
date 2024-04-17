[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/SambaAd  
  
|[01-  Synoptic](./301ADserver)|02-  ActiveDirectory|[02- Samba-AD](./302SambaAD)|[4-  PdnsRecursor](./304PdnsRecursor)|  
|:---|:---|:---|:---|  
|[5- Maintenance](./305Maintenance)|[6- Selinux](./306Selinuxl)| | |  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)|  |  
## 2. Active Directory Microsoft.  
I don't give you an Active Directory server tutorial.  
See `https://www.ittsystems.com/active-directory-setup-guide/`.  
Domain controller must have the same time as freeradius.  
Time server pool:`systemctl status chronyd | grep source`  
Time zone: `timedatectl`  
The dns of Active Directory will be redirected to dns1.  
  
  

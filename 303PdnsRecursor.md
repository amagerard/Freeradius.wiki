  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/SambaAd  
  
|[01-  Synoptic](./301ADserver)|[02-  ActiveDirectory](./302ActiveDirectory)|[02- Samba-AD](./302SambaAD)|4-  PdnsRecursor|  
|:---|:---|:---|:---|  
|[5- Maintenance](./305Maintenance)|[6- Selinux](./306Selinux)| | |  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[ADserver](./301ADserver)|  |  
  
  
# 4. Pdns-Recursor.  
  
PowerDNS Recursor is a highly efficient,  
low-latency DNS caching server that guarantees the right web site  
or other online resource is returned in response  
to your subscribers' DNS requests as quickly as possible.  
  
  
## 4.1  Principle.  
I am using pdns-recursor to do the redirect.  
Operation:  
Pdns-recursor responds to all dns requests on port 4343.  
These requests are redirect to another dns server.  
  
## 4.2 Installation.  
`dnf install pdns-recursor`  
`systemctl enable  pdns-recursor`  
  
## 4.3  Pdns-recursor.  
  
`vi /etc/pdns-recursor/recursor.conf`  
  
Put the redirection dns server (here 1.1.1.1).  
```  
# forward-zones-recurse Zones for which we forward queries with recursion bit, comma  
forward-zones-recurse=.=1.1.1.1  
```  
Put the IP of the DNS server.  
```  
# local-address IP addresses to listen on, separated by spaces or commas.#  
local-address=127.0.0.1  
```  
Pdns-recursor listening port 4343.  
```  
# local-port   port to listen on  
local-port=4343  
```  
`systemctl start pdns-recursor`  
  
  ## 4.4  Modify samba.  
  
  Edit smb.conf to change the DNS redirector.  
  `vi /etc/samba/smb.conf`  
  ```  
        dns forwarder = 127.0.0.1:4343  
       # server services = -dns  
```  
`systemctl  restart samba`  
  
  
  
  
  
  
  

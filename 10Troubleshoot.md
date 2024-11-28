# 10. Troubleshoot.  
## 10.1 Critical freeradius service (november 28, 2024).  
You have updated almalinux 9.5.  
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

  
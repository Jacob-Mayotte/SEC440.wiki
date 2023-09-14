Below is my plan to complete the lab:

1. OPT Network
* Get 10.0.6 configured
* Configure NAT + DNS for the new subnet
* Configure VRRP 
2. Web02 Configuration 
* HTTPD
* All other configurations + Web01 & 2 web pages
3. HAProxy 
* Load balance web01 & 02
* Curl for testing! 
* ss -hpa
4. Keep alived on HA01 + HA02
5. Update destination NAT etc to point to HAProxy, VRRP IP 

***

Since I configured the VRRP interface last week, and have the 10.0.6 network configured already, I could jump right into NAT source rule: 

### Configure NAT Source Rule on both FW's: 
- `set nat source rule 20 description "OPT-->WAN"`
- `set nat source rule 20 outbound-interface eth0`
- `set nat source rule 20 source address 10.0.6.0/24`
- `set nat source rule 20 translation address masquerade`

### Configure DNS on both FW's: 
- ``
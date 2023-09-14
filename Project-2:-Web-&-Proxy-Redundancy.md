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
- `set service dns forwarding allow-from 10.0.6.0/24` 

This is the only command need since we set our listen address last week! 

### Configure Web02: 

- Set the network adapter under settings to LAN. 
- I changed the password for the root account by running: `passwd`
- I changed the hostname by running: `hostnamectl set-hostname web02-jacob`
- Added my own sudo account by running: `adduser jacob` - 'passwd jacob` - 'usermod -aG wheel jacob`
- Then I logged into my new sudo account
- I opened nmtui, and set the ip address to the assigned address: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/5e48f2b1-adc4-423a-80c9-d2612ac7bb9a)

Now I ran the following to shut down the native firewall to web02: 

- `systemctl stop firewalld.service` // stops the internal to allow traffic to port 80 

Next I had to configure httpd on the box: 

- `sudo yum install httpd`
- `cd /var/www/html` 
- `sudo vim index.html` // Add a line of text for the web page 

To ensure that these changes applied I connected to the web page from xubuntu lan, then I tried from WAN, which failed because the class router was not aware of the web02's address. 

### Configure HA1 &2: 

- Set network adapters to OPT-adapter
- `sudo hostnamectl set-hostname ha1-jacob`
- `hostname` // double check change applied
- `sudo adduser jacob`
- `sudo usermod -aG sudo jacob`

Next I had to edit the netplan configuration: - `` 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/77961780-89b6-4ed9-90cd-db1b0fb8ca51)



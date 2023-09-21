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
- `set service dns forwarding listen-address 10.0.6.1`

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

Next I had to edit the netplan configuration: 

- `cd /etc/`
- `cd netplan/`
- `sudo vim 00-installer-config.yaml` // edit netplan default file and make it look like this:  

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/77961780-89b6-4ed9-90cd-db1b0fb8ca51)

- `sudo netplan apply` 

Ping both 8.8.8.8 & google.com, both should work. Now repeat above on ha2-jacob: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/06dc58a1-329a-4ce3-8f2d-9d2ea81fbb35)

!SEE THE CHANGES IN ADDRESS FOR THE DIFFERENT HAPROXY BOX - USE `SUDO NETPLAN APPLY`!

Ping both 8.8.8.8 & google.com, both should work

### Configure HAProxy: 

- [Source](https://www.howtoforge.com/how-to-install-and-configure-haproxy-on-ubuntu-22-04/)

- `sudo apt-get install haproxy -y`

- `sudo vim /etc/haproxy/haproxy.cfg` and edit the file at the bottom by adding the highlighted portion the screenshot: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/402a7581-889e-4f6a-974e-a4cf238ef0c4)

Once installed we should restart HAProxy: 

- `sudo systemctl start haproxy`

- `sudo systemctl enable haproxy`

- `sudo systemctl status haproxy`

Both should return that the haproxy service is enabled! 

### Configure KeepAliveD on HA1 & 2: 

- [Source](https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/)

- `sudo -i` // elevated to root for this
- `sudo apt update`
- `sudo apt install keepalived -y`
- While still in root navigate to: `cd /etc/keepalived`
- `vim keepalived.conf`

I had to create the configuration file on both machines with slight adjustments to implement redundancy, note the priority value between the configs: 

- HA1: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/ff2a9c09-cb21-4b3b-9d6a-67fd32fbf13a)

- HA2:

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/7380418d-056d-451c-ab08-ab762927c8b1)

After saving these config files, I restarted the keepalived service on both machines then ran status. 

- `systemctl restart keepalived`
- `systemctl status keepalived`

### Update NAT rules on both firewalls to reflect recent changes: 

Pre-existing Rule: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/952bc2a3-1ef9-4220-a051-b2487e7e151b)

I ran the following, just changing the translation address to point at the new keepalived addres (10.0.6.10)
```
del nat destination rule 15 translation address
set net destination rule 15 translation address 10.0.6.10
commit
save
```

Final Rule: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/27abf096-056a-45b4-b3cd-97269d414257)


Lastly, I just ensured the new services were functioning as expected: 

```
sudo systemctl enable haproxy.service
sudo systemctl enable keepalived.service
```

#### Reflection: 

This lab was quite fun! I really enjoyed the beginning of the class, where we all spoke out what steps should be taken, having this structure really assisted in doing the lab. I didn't have any hiccups with this lab due to the collaborative environment that was fostered in the classroom. Oliver, Cole and I stayed until the end of the period discussing the lab, and exchanging ideas. Ultimately, a really fun lab that improved the network a bit more in an infatuating way!

### Sources: 
- https://www.howtoforge.com/how-to-install-and-configure-haproxy-on-ubuntu-22-04/ 
- https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/

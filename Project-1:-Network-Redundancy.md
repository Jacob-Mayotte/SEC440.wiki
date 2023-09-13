### Vyos1 & 2 Configuration: 

- Network Adapters:
![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/58f6628b-95f0-45fd-8968-807caa7c75b6)

- Entered, `Configure` to make changes to the system

- `set system host-name vyos01-jacob`

- I then set descriptions for each interface before assigning IP's: `configure set interfaces ethernet eth0/eth1 description [description to be set]`

- I addressed the interfaces with: `set interfaces ethernet eth[] address _._._._`

- I added another interface to match our adapters: `set interfaces ethernet eth2`  

- Final interface configuration for vyos01: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/756c9adf-62e9-4ffb-81ab-ff094caf4ccd)

- Final interface configuration for vyos01: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/cf08a98f-85b9-4aab-8e76-b166863c540b)



- I then set the default gateway/dns server to the Gateway Firewall on the machine by running: 'set protocols static route 0.0.0.0/0 next-hop 10.0.17.2' followed by the cmd: 'set system name-server 10.0.17.2' followed by commit and save.

- I was then able to ping out to the internet - moving into networking vyos2. 

***
### Web-01 Configuration: 

Step 3: Configuring web01
- Set the network adapter under settings to LAN. 
- I changed the password for the root account by running: `passwd`
- I changed the hostname by running: `hostnamectl set-hostname web01-jacob`
- Added my own sudo account by running: `adduser jacob' - 'passwd jacob' - 'usermod -aG wheel jacob`
- Then I logged into my new sudo account
- I opened nmtui, and set the ip address to the assigned address: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/052820ab-671f-4057-83aa-542a09482bbd)


### Xubuntu (LAN + WAN) configuration: 

To change the hostname: `sudo hostnamectl set-hostname xubuntu-lan-jacob` - `hostname` to ensure change was applied

Change default password: `sudo passwd`

Add user: `sudo adduser jacob`

Usermod for sudo priv's: `sudo usermod -aG sudo jacob` - `groups jacob` to ensure change applied

Did the steps again for xubuntu-wan

- For xubuntu - LAN Networking: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/333bb0d7-e0d9-4d8d-a0e6-abd6a98b8e2d)

- xbunutu - WAN Networking: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/0505243a-8f6c-4d22-999d-23bd72d762e9)
*** 
### Create NAT Source rule on vyos01: 

- `set nat source rule 10`
- `set nat source rule 10 outbound-interface eth0` 
- `set nat source rule 10 source address 10.0.5.0/24`
- `set nat source rule translation address masquerade`  
- Final Look: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/b904083c-8628-4d9d-8f18-34ef1a5c1f83)


After looking at the network diagram and thinking about how the dns server/gateway will be changed due to vrrp, I realized that I will just be changing these addresses after altering VRRP. I recognized this after viewing this [Source](https://docs.vyos.io/en/latest/configuration/highavailability/index.html)and like I said the network diagram in the lab (Thank you for the hints on addressing). So I then went back into Lan ubuntu box, web01, and changed the following: 

- For xubuntu - LAN Networking: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a9c0742c-8a3a-41c5-af56-f9c3fee43302)


- For web01 networking: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/e7b8147a-ad67-414b-a828-9134dd180f17)


After reading: "Port forwarding should work from WAN to a virtual IP that fronts a team of vyos firewalls ->Web01, http (2 points), ssh (2 points)" from the lab. I knew I had to allow the ssh and http ports through the firewall: 

Allow http: `sudo firewall-cmd --permanent --zone=public --add-port=80/tcp`

Allow ssh: `sudo firewall-cmd --permanent --zone=public --add-port=22/tcp`

I then reloaded the firewall with: `sudo firewall-cmd --reload`


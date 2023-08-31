### Vyos1 & 2 Configuration: 

- Network Adapters:
![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/58f6628b-95f0-45fd-8968-807caa7c75b6)

- Entered, `Configure` to make changes to the system

- `set system host-name vyos01-jacob`

- I then set descriptions for each interface before assigning IP's: `configure set interfaces ethernet eth0/eth1 description [description to be set]`

- I addressed the interfaces with: `set interfaces ethernet eth[] address _._._._`

- I added another interface to match our adapters: `set interfaces ethernet eth2`  

- Final interface configuration: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/756c9adf-62e9-4ffb-81ab-ff094caf4ccd)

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

- For xubuntu - LAN: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/333bb0d7-e0d9-4d8d-a0e6-abd6a98b8e2d)

- xbunutu - WAN: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/d93ae5f0-984e-48fc-ba2c-bc6ef3da8959) 

*** 
### Create NAT Source rule on vyos01: 

- `set nat source rule 10`
- `set nat source rule 10 outbound-interface eth0` 
- `set nat source rule 10 source address 10.0.5.0/24`
- `set nat source rule translation address masquerade`  
- Final Look: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/b904083c-8628-4d9d-8f18-34ef1a5c1f83)

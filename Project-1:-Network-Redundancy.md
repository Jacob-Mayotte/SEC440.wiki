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

- Final interface configuration for vyos02: 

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

After looking at the network diagram and thinking about how the dns server/gateway will be changed due to vrrp, I realized that I will just be changing these addresses after altering VRRP. I recognized this after viewing this [Source](https://docs.vyos.io/en/latest/configuration/highavailability/index.html)and like I said the network diagram in the lab (Thank you for the hints on addressing). So I then went back into Lan ubuntu box, web01, and changed the following: 

- For xubuntu - LAN Networking: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a9c0742c-8a3a-41c5-af56-f9c3fee43302)


- For web01 networking: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/e7b8147a-ad67-414b-a828-9134dd180f17)


After reading: "Port forwarding should work from WAN to a virtual IP that fronts a team of vyos firewalls ->Web01, http (2 points), ssh (2 points)" from the lab. I knew I had to allow the ssh and http ports through the firewall: 

Allow http: `sudo firewall-cmd --permanent --zone=public --add-port=80/tcp`

Allow ssh: `sudo firewall-cmd --permanent --zone=public --add-port=22/tcp`

I then reloaded the firewall with: `sudo firewall-cmd --reload`

### Configure DNS on both Vyos FW's: 

- `set service dns forwarding allow-from 10.0.5.0/24`
- `set service dns forwarding listen-address 10.0.5.1`
- `set service dns forwarding system`

Final Look on both machines: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/efe0e80f-3ff2-4af2-ad20-e2e88d236612)

### Create NAT Source rule on vyos01 & 02: 

- `set nat source rule 10`
- `set nat source rule 10 description "nat from LAN-->WAN"`
- `set nat source rule 10 outbound-interface eth0` 
- `set nat source rule 10 source address 10.0.5.0/24`
- `set nat source rule 10 translation address masquerade`  

Final Look on Vyos1 & 2: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/e1820e36-c29e-4caf-8527-625646ff07a6)

Next I set up vrrp by following this [guide](https://docs.vyos.io/en/latest/configuration/highavailability/index.html):

- For vyos1:

For the LAN eth interface configuration:
- `set high-availability vrrp group LANGroup vrid 10`
- `set high-availability vrrp group LANGroup interface eth1`
- `set high-availability vrrp group LANGroup address 10.0.5.1/24`
- `set high-availability vrrp group LANGroup priority 200`

Final look:

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/7bec9cec-f9c4-44f3-8ec1-f18287736584)

For the WAN eth interface config: 

- `set high-availability vrrp group WANGroup12 vrid 162`
- `set high- availability vrrp group WANGroup12 interface eth0`
- `set high-availability vrrp group WANGroup12 address 10.0.17.112/24`
- `set high-availability vrrp group WANGroup12 priority 200`

Final look: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a932a4dc-6d84-4f01-ab96-05ed0f88333e)

For the OPT eth interface config: 

- `set high-availability vrrp group OPTGroup vrid 30`
- `set high-availability vrrp group OPTGroup interface eth2`
- `set high-availability vrrp group OPTGroup address 10.0.6.1/24`
- `set high-availability vrrp group OPTGroup priority 200`

Final look: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/5706664c-0132-4d0e-ab1c-ad4a4b3020cb)

And jsut a reminder: `commit` & `push` to apply vyos config changes. 

- For vyos2:

For the LAN eth interface configuration:
- `set high-availability vrrp group LANGroup vrid 10`
- `set high-availability vrrp group LANGroup interface eth1`
- `set high-availability vrrp group LANGroup address 10.0.5.1/24`
- `set high-availability vrrp group LANGroup priority 100`

For the WAN eth interface config: 

- `set high-availability vrrp group WANGroup12 vrid 162`
- `set high-availability vrrp group WANGroup12 interface eth0`
- `set high-availability vrrp group WANGroup12 address 10.0.17.112/24`
- `set high-availability vrrp group WANGroup12 priority 100`

For the OPT eth interface config: 

- `set high-availability vrrp group OPTGroup vrid 30`
- `set high-availability vrrp group OPTGroup interface eth2`
- `set high-availability vrrp group OPTGroup address 10.0.6.1/24`
- `set high-availability vrrp group OPTGroup priority 100`

Final Look: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/85f67d3c-8d38-4b9f-8b95-2c60e88c14da)

Next I knew I had to configure port forwarding on the vyos machines to permit http & ssh traffic: 

Http port forwarding rule: 
- `set nat destination rule 15 description "HTTP-->Web01`
- `set nat destination rule 15 destination address 10.0.17.112`
- `set nat destination rule 15 destination port 80`
- `set nat destination rule 15 inbound-interface eth0`
- `set nat destination rule 15 protocol tcp`
- `set nat destination rule 15 translation address 10.0.5.100`
- `set nat destination rule 15 translation port 80`

Final rule:

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/08ae8690-6310-477e-8189-36a779707575)


SSH port forwarding rule: 
- `set nat destination rule 20 description "SSH-->Web01"
- `set nat destination rule 20 destination address 10.0.17.112`
- `set nat destination rule 20 destination port 22`
- `set nat destination rule 20 inbound-interface eth0`
- `set nat destination rule 20 protocol tcp`
- `set nat destination rule 20 translation address 10.0.5.100`
- `set nat destination rule 20 translation port 22`

Final Rules: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/519c4316-c4ac-40cc-ae58-ba784c3ddda8)

- **DO THIS FOR BOTH VYOS FW'S!!!**

### Configure MFA on web01: 

One of the last few requirements I know that need to be configured is 2fa on web01. To do this I followed this [guide](https://azdigi.com/blog/en/linux-server-en/configure-google-authenticator-ssh-on-centos-7/). 

Below are the commands that were run to install this: 

`sudo yum install epel-release -y`

`yum install -y google-authenticator`

`google-authenticator` // runs installer providing user input commands. I answered y,n,n,n,n

This will also provide the key needed to configure mfa on the google authenticator application. I used the phone app and pressed the + button, and added my secret key. 

`sudo vim /etc/pam.d/sshd` Made the following changes in the file: add a line at the bottom: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a7e38b53-cea0-4b23-8253-ea5e41b0bffc)

- Add: `auth required pam_google_authenticator.so nullok` 

Then I ran: `sudo vim /etc/ssh/sshd_config` and did the following: 

- Change: `ChallenegeResponseAuthentication` to `yes`

- Add: `AuthenticationMethods keyboard-interactive`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/5b1063cb-3a03-4866-8b7b-588070840d31)

`systemctl restart sshd` // restarts the service

Verify: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/f8e0d577-1e69-4bf3-a5f2-167428e25e1b)

### Configure web page on web01

Last but not least is the configuration of the webserver on web01. To do this I followed: [Guide](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7)

`sudo yum update httpd` 

`sudo yum install httpd`

`sudo firewall-cmd --permanent --add-service=http` // enable the port 80 (http) service on web01

`sudo firewall-cmd --reload`

`sudo vi index.html` while in the var directory

Filled this out with basic plain text for my web page. 

`sudo systemctl enable httpd.service`

`sudo systemctl start httpd.service`

`sudo systemctl status httpd.service` // should say active

Testing connectivity from xubuntu-lan: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/20307571-8086-4cb6-9ab4-43e62f1b2633)

### Testing: 

* From WAN, using arp, determine the real firewall host behind your virtual IP: 

With both FW's on: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/8ae5105c-de60-4b8f-9f10-04d6373ca13d)

With only Vyos02 on: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/202b688a-1256-4614-ac93-54fee5cec13e)



* From xubuntu-lan, determine active firewall using tracepath 10.0.17.2

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/d30c5338-a674-4153-850c-d8753b7158af)

* Active WAN and LAN firewalls should be either vyos 1 or 2. 

Check last screenshot

* After shutting vyos01, Port forwarding should work from WAN to a virtual IP that fronts a team of vyos firewalls ->Web01

For SSH: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/0849ea90-755b-45ce-a2e4-0e41f02d6405)

For http: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a07c98ba-b0ae-4551-889c-0cf4fefd003e)

* xubuntu-lan should still be able to route to the internet

Just reload lan

* After Vyos01 is off run the following: `tracepath 10.0.17.2`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a8e86eea-0be6-4657-87f3-cbd5f5915f2c)

See 10.0.5.3 as the first hops

### Sources:
- https://azdigi.com/blog/en/linux-server-en/configure-google-authenticator-ssh-on-centos-7/ 
- https://docs.vyos.io/en/latest/configuration/highavailability/index.html
- https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7

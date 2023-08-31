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

- I was then able to ping out to the internet - moving me onto networking vyos2. 

***

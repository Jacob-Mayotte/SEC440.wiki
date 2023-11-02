### Pre-Lab Config's: 

##### AD01: 
* Set to LAN network adapter via vsphere GUI
* Using PowerShell I ran `sconfig`
* `9` to set date&time
* `2` // set system hostname to: `AD01-jacob` // restart machine
* Set IP manually via: `Settings --> Change Adapter Options --> Right click on Eth0 Properties --> IPv4 TCP/IP Properties:`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/3a4d093e-c601-4dde-9bb6-7457f2569479)

* Please note that the DNS server was set to 10.0.5.1 at this point, forgot to screenshot. 
* Using a admin PS session, I ran the following to install active Directory: 
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "jacob.local" // will ask for safemode admin pw
```
* Once the machine restarts, I installed DNs:
```
Install-WindowsFeature DNS -IncludeManagementTools // Install DNS and make records
Add-DnsServerPrimaryZone -NetworkID 10.0.5.0/24 -ReplicationScope "Domain" // set DNS zone
Add-DnsServerResourceRecordA -CreatePtr -Name "FS01-jacob" -ZoneName "jacob.local" -AllowUpdateAny -IPv4Address "10.0.5.7"
Add-DnsServerResourceRecordPtr -Name "5" -ZoneName "5.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "AD01-jacob.jacob.local" // used this to route to AD01-jacob
```

Once DNS was configured and the domain was made, I had to create a domain named user & domain administrator. To do this I used the GUI: 
* Windows search bar: `Active Directory Users & Computers`
* Create new user: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/83d5d2dc-f78d-4250-82d1-95d861be77d7)

* Once user is made I right-clicked on the user and pressed properties, I edited what groups the newly made members were: 

jacob.mayotte-adm: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/33ff1b1d-7b81-41bf-9784-e421f17d9428)

jacob.mayotte:

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/3dc313d1-795d-4f75-9d94-b030f931af8f)

* Then I logged out of `Administrator` and tried to login to the newly made domain admin account: `jacob.mayotte-adm`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a5861f1f-115e-4abe-9aed-8b311f04956a)

* Now I knew that I had to add wks01 to the domain, so I figured why not configure DHCP, to do I ran the following: 
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name "wac-scope" -StartRange 10.0.5.50 -EndRange 10.0.5.75 -SubnetMask 255.255.255.0 -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.5.0 -DnsDomain jacob.local -DnsServer 10.0.5.5 -Router 10.0.5.1
Add-DhcpServerInDC -DnsName "AD01-jacob.jacob.local" -IpAddress 10.0.5.5
```

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/04bbb574-124f-4ee8-96ec-342ccf64f445)

To check if this worked, I powered on workstation01 and ran `ipconfig /renew`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/7b9432b5-666a-45fa-bab7-4c25f7cdc943)

##### FS01: 
* Set to LAN network adapter via vsphere GUI
* Using PowerShell I ran `sconfig`
* `9` to set date&time
* `2` // set system hostname to: `FS01-jacob` // restart machine
* Set IP manually via: `Settings --> Change Adapter Options --> Right click on Eth0 Properties --> IPv4 TCP/IP Properties:`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/50f6a711-73ba-4fe1-8bac-99961318aedb)

* Run a ping test on google.com/8.8.8.8 it should work
* Entered back into `sconfig` and ran `1` to join `jacob.local`: Press `D` for domain, specify name of domain to join, type in the newly made domain admin account, a password prompt will appear then you should see the option to change the computer name, then restart the machine. To see if it joined the domain, I tried to sign in with my domain based admin user: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/3d9c3397-441a-4d96-9594-ad836aa082d6)




##### WKS01: 
* Set to LAN network adapter via vsphere GUI

* Ran the following to set the system hostname and join domain: `Add-Computer -DomainName jacob.local -NewName WKS01-jacob -Credential jacob.mayotte-adm -Restart`

Open up PS and ran ipconfig /renew - should reset: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/aee6d46e-b8e3-431f-9ab0-04460b506b8a)

***

### The actual lab: 

##### Deliverable 1: 

On FS01 I opened Server Manager and clicked the link (Finallllly!!!): 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/df509ad5-d663-49db-adbb-32758ccdd609)

Download Windows Admin Center by clicking the hyperlink: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/5a4d563a-1131-4017-b675-d6d75f834a74)

* Went through the installer and kept default options. 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/f75c1f9f-e1f1-442c-9a06-e4e8b4839d0e)

* I opened the URL provided and then pressed finish. I did get a sign-in prompt and just used my domain admin: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/d9ed6baf-9251-42a3-a2e4-e21b070500ef)

Note! When I tried to connect to the URL it said the browser was not supported, I tried to install edge but was told there is a group policy in place preventing installation so I tried to connect to the link: `https://fs01-jacob.jacob.local/` using Google and was able to: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/2980ce76-9ff3-466f-be13-9c97bb962960)

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/f44c43cd-c088-46b3-a539-8e6159e8cf28)

* Now I added AD01: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/9c54b2e5-d882-403a-9bd1-572ac8e299c7)

* Then I added the remaining WKS01-jacob: 

Repeated the process above, but instead of choosing server I chose Windows PC's, and then searched Active Directory for: `WKS01-Jacob`

All VMS:

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/e1fd17f5-14e7-46c6-9444-78af80193c0f)
*** 
##### Deliverable 2: 

* Selected AD01 and then used domain admin to connect: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/c3ad7f2a-3ab4-49f5-840a-97a59dcbd2d5)

* Entered settings (Top right web-page gear) and entered 'extensions' then serached for Active Directory: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/ae98ec90-2370-4033-9d17-f850561a7425)

and installed it! Then repeated the process for DNS: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/c9e7d941-8644-4ba2-8775-17f334a90b2b)

Once these steps were completed I could access AD01 and active directory on the machine and browse: 

* AD: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/00306f44-9f1c-4b59-9afa-b643ecff2f9b)

* DNS: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/f578b9b0-7a0d-4f82-85a6-f74b852c90a6)

* Records: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/627a9d70-fa18-4fa0-a7f3-3e2f038cf255)

***
##### Deliverable 3: Access WAC from browser on WKS 01, use remote PS tool to access PS terminal on AD01: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/d70d15ac-3642-4113-ab8b-249759777632)

##### Deliverable 4: WAC to remote into wks01: 

Using the following sources: 

[Source 1](https://4sysops.com/wiki/enable-powershell-remoting/) & [Source 2](https://www.techrepublic.com/article/how-to-enable-powershell-remoting-via-group-policy/)

I was able to achieve: 

https://www.techrepublic.com/article/how-to-enable-powershell-remoting-via-group-policy/

Note: 

Login with `JACOB\jacob.mayotte-adm` for wks01


##### Reflection: 

Just wanted to note for deliverable 4 I tried to follow these two sources: 
1. https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation#
2. https://server-essentials.com/support/wmi-filter-for-a-group-policy-that-queries-for-a-specific-version-of-windows-with-producttype

And when I did this word for word I was able to atleast have this changed: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/d9caa0cc-dbba-4a2e-9d07-3044bc9a86db)


However, my credentials would not work even though I knew they were correct, so I tried another soultion. 
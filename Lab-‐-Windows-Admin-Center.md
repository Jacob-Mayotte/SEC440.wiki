### Pre-Lab Config's: 

##### AD01: 
* Set to LAN network adapter via vsphere GUI
* Using PowerShell I ran `sconfig`
* `9` to set date&time
* `2` // set system hostname to: `AD01-jacob` // restart machine
* Set IP manually via: `Settings --> Change Adapter Options --> Right click on Eth0 Properties --> IPv4 TCP/IP Properties:`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/3a4d093e-c601-4dde-9bb6-7457f2569479)

* Please note that the DNS server was set to 10.0.5.1 at this point, forgot to screenshot. 
* 

##### FS01: 
* Set to LAN network adapter via vsphere GUI
* Using PowerShell I ran `sconfig`
* `9` to set date&time
* `2` // set system hostname to: `FS01-jacob` // restart machine
* Set IP manually via: `Settings --> Change Adapter Options --> Right click on Eth0 Properties --> IPv4 TCP/IP Properties:`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/50f6a711-73ba-4fe1-8bac-99961318aedb)

* Run a ping test on google.com/8.8.8.8 it should work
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
# Needed for routing to ad01 - did delete once while setting up fs01 and redid but I dont believe that did anything!
Add-DnsServerResourceRecordPtr -Name "5" -ZoneName "5.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "ad01-oliver.oliver.local"
```
##### WKS01: 
* Set to LAN network adapter via vsphere GUI
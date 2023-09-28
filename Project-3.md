Step 1: Configure New Boxes: 

Set the network adapter for U1, U2, & U3 to LAN: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/eff2cbba-3847-4ee6-8fab-37fcd3d8cbe5)

On each new VM: 

```
sudo hostnamectl set-hostname u[#]-jacob
hostname // double check change applied
sudo adduser jacob
sudo usermod -aG sudo jacob
```

Next I had to edit the netplan configuration:

cd /etc/
cd netplan/
sudo vim 00-installer-config.yaml // edit netplan default file and make it look like this:

* u1: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/506ad927-8158-4313-a2cf-55c09f215b60)

* u2: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/dc70a3d2-af98-4315-be75-7ce8c5d4dc51)

* u3: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/f8a93e4d-8af0-4c14-abec-74a7df2bc7bd)

Following making the edits to the netplan config's, I ran: `sudo netplan apply` to make changes take effect

***

Now I had to install MariaDB to fulfill step2: "Configure u1, u2, u3 as database servers - my recommendation is MariaDB (community version of MySQL)"

* [Source](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-22-04)

On all three machines: 
```
sudo apt update
sudo apt install mariadb-server
```

Only on u1: AFTER INSTALLING/CONFIGURING THE CLUSTER: `sudo mysql_secure_installation`

***

- You install mariaDB on all tree machines, but only run `sudo mysql_secure_installation` after configuring the cluster. The cluster is configured on ???
Sources Used: 
* https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-22-04
* https://www.linuxbabe.com/mariadb/galera-cluster-ubuntu
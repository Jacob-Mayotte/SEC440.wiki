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
***
Now starting on U1, following this [Source](https://computingforgeeks.com/install-mariadb-galera-cluster-on-ubuntu-with-proxysql/) I edited the /etc/mysql/mariadb.conf.d/50-server.cnf

First thing to do in this file is comment out the following line: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/c3e80b51-aaec-4662-b12f-c9c9032710fe)


Next add the following configuration to the bottom of the file: 

```
$ sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf
[galera]
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_node_name = "u1"
wsrep_node_address = "10.0.5.201"
wsrep_cluster_name = "JM Galera Cluster"
wsrep_cluster_address = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format = row
log_error = /var/log/mysql/error.log
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2

# Allow server to accept all connections on all interfaces: 
bind-address = 0.0.0.0

# Optional Settings: 
wsrep_provider_options = "gcache.size=300M;gcache.page_size=300M"
wsrep_slave_threads = 4
wsrep_sst_method = rsync
```

Final look at file post edits: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/50ca8284-b53b-41e7-8241-7cccdc592a25)

After completing the config file on this machine, I had to test the service: 

* `sudo galera_new_cluster` 
* `sudo systemctl status mariadb.service` // should be active now due to the last command initializing the serviceasdf

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/464a15a7-abcc-4b60-acaf-b595f7c08907)

Then I used: `sudo mysql -u root -p -e "Show status like 'wsrep_cluster_size'"`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/4092de7b-7058-448e-96e5-045aefee2e27)

Notice how the value is 1, this is because we have only added one machine to the cluster so far. 
***
Now on u2 & u3 we must install mariadb: 

```
sudo apt update -y
sudo apt install mariadb-server -y
```

Jump into the same file as before: `sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf`

* Comment out the bind address like we did before

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/bd2c76c5-2c44-4bab-8d79-978f4d806ef4)

* Add the following to the file: 

```
$ sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf
[galera]
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_node_name = "u2"
wsrep_node_address = "10.0.5.202"
wsrep_cluster_name = "JM Galera Cluster"
wsrep_cluster_address = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format = row
log_error = /var/log/mysql/error.log
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2

# Allow server to accept all connections on all interfaces: 
bind-address = 0.0.0.0

# Optional Settings: 
wsrep_provider_options = "gcache.size=300M;gcache.page_size=300M"
wsrep_slave_threads = 4
wsrep_sst_method = rsync
```
* NOTE THE NODE ADDRESS AND NAME CHANGE, They must be unique to each box. 
* Only on u1: AFTER INSTALLING/CONFIGURING THE CLUSTER: `sudo mysql_secure_installation`

***
Now we must edit the haproxy configuration files to work as load balances for the databases, edit the haproxy config file on both: ha1 & ha2: `sudo vim /etc/haproxy/haproxy.cfg`

Final look: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/8bdee485-ca2a-4d03-83c3-2164abc64366)

### Trials and Tribulations: 
While adding the configurations to the 50-server-cnf on eac box, I absolutely killed myself while trying to troubleshoot an error when trying to turn on mariadb. I kept getting an exit code, so I had to run the following on u3: 

* `sudo cat /var/log/mysql/error.log`

When I ran this I knew I would receive clarification on where the config file wasn't working/failing, which gave me: `wsrep_ON=ON` the error was that in the variable wsrep_ON, I capitalized ON, it should have just been: `wsrep_on = ON`. TAKE YOUR TIME WHILE DOING THIS!

- You install mariaDB on all three machines, but only run `sudo mysql_secure_installation` after configuring the cluster 


Sources Used: 
* https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-22-04
* https://www.linuxbabe.com/mariadb/galera-cluster-ubuntu
* https://www.howtoforge.com/how-to-setup-mariadb-galera-cluster-on-ubuntu-20-04/
* https://computingforgeeks.com/install-mariadb-galera-cluster-on-ubuntu-with-proxysql/
* https://www.server-world.info/en/note?os=Ubuntu_22.04&p=mariadb&f=5
* https://www.cyberciti.biz/faq/how-to-show-list-users-in-a-mysql-mariadb-database/
* https://itslinuxfoss.com/change-mysql-root-password-ubuntu-22-04/#google_vignette // change mysql password
* https://www.w3schools.com/tags/tryit.asp?filename=tryhtml_input_test
* https://www.freecodecamp.org/news/creating-html-forms/ // used to find issue in html files
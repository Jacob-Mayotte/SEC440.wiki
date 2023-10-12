***
#### Configure AWS Ubuntu Instance

Navigate to AWS, more specifically ES2 server: 
* Navigate to Elastic IP's: Create a new Elastic IP so we wont have to change the IP later for the instance, this is the same as a static IP, AWS edition
* Go to instances, create a new ubuntu 22.04 t2 micro instance: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/ad6a0ba6-875e-41d5-a45c-185da4ba456a)

* Used the same key pair from last week: Jacob_AWS.pem

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/f39cfd16-7ec5-4bb2-86da-5880e0d742b1)

* Created a new security group as I created the new instance, allowed for all traffic in: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/909e46b0-765e-4556-84ea-999fb3e9a1cb)

* From xubuntu-lan: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/03042960-f490-474f-ba96-952a1ee982c8)

Step 1 Done. 

***

#### Step 2: 

Wireguard VPN Install / Config: 

* From AWS Ubuntu: 

```
sudo apt-get update
sudo apt install wireguard
```

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/636808b0-d958-45f9-b22c-8a07984ad77f)

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/c92c21b9-aef8-4ae5-8c93-b6a29bb3cfa0)


* From Native Ubuntu box: 

```
sudo apt-get update
sudo apt install wireguard
```

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/6632cbeb-284a-42bf-90bb-0072857c500e)

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/a45054c6-e161-4f32-af2b-a8f82bfe7f68)

#### Configure xubuntu-lan as a peer on aws-ubuntu-peer 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/7974288e-a429-483f-bd09-dbdc094556a8)

#### Configure aws-ubuntu-peer as a peer on xubuntu-lan 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/ffcecfd8-3c5d-4813-85c1-0ab262c006c4)

*** 

#### Inbound Rules on AWS: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/4a1af5c5-8c9f-4655-bc52-6b2831e1a6d8)


#### Complete SSH: 



#### Sources: 
* https://ubuntu.com/server/docs/how-to-install-apache2
*https://www.wireguard.com/quickstart/ 


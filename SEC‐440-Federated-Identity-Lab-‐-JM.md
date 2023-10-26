Goals: 

"SEC-440 Federated Identity Lab
💡In this lab we are going to do a deep dive into how OAuth 2 actually works and we will implement some simple but effective github tradecraft procedures to keep sensitive data out of our source code repository."

##### OAuth App:

Navigate to Github and enter Settings -> Dev Settings -> OAuth Apps -> Register a new app

Fill in fields: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/3fc4622e-d12c-481b-a985-caa98a995952)

Press: Register App

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/b8dd5238-a851-4cde-915f-42fbab1ae172)

Since the app is now registered I generated a new client secret: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/32ed2ce4-f7d6-4754-92fb-f076c0d66722)

I then navigated to xubuntuwan and created a new file: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/010d8d9b-0129-4ba1-b64c-0f403da0198e)

The contents of file are the client secret key we just created under the oauth app.

I ran: `sudo chmod 664 [file_name]` to add permissions

##### Configure Flask Application on xubunutuwan:

First I installed necessary packages: 

```
sudo apt update -y
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev -y
sudo apt install python3.10-venv -y
pip3 install virtualenvwrapper
```

Then I create a new directory: `mkdir ~/oauthlab` & a new file under new directory named: `creds.json`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/69152209-5d2c-42ab-9d68-11e8976ca400)

Inside of the creds.json file: 

```
{
    "client_id":"[CLIENT_ID]",
    "client_secret":"[CLIENT_SECRET]",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```

I then created my webapp.py file and sourced the code from here: [Source](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) which was provided in the lab.

I added the customizations that were discussed in the lab as well. 

Then I created the virtual environment: 
```
python3 -m venv ~/oauthlab/venv
source ~/oauthlab/venv/bin/activate
```
And installed the listed requirements in the lab: 
```
pip3 install wheel
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oauthlib
```
Then I finally could run the webapp: `python3 ~/oauthlab/webapp.py`

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/1ef92574-799a-458c-9f72-5aed0537c743)


Navigate to: `https://127.0.0.1:5000`

You should be greeted with a: "This site is insecure message" continue to the site, then login with your github creds. I was able to then complete the relevant deliverables to these steps in lab.

##### Create OAuth Production App for AWS EC2 Instance:

Configure new instance with new key, security group and elastic IP associated.  

I followed our previous AWS lab to do these steps.

1. Create New Key Pair

Go to Key Pairs, create a new key pair: .rsa & .pem. Upload .pem file to google drive and access from there

2. Create a new Elastic IP:

For the Elastic IP I did the following: 

Press: `Allocate Elastic IP Address` where I then could just associate the newly created address to the instance we created. This way in the future I can reconnect using the same address preventing having to do future config changes. 
3. Create Security Group (make sure to edit inbound rules!)

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/e7684f0a-188c-4aac-8863-f4c294a2f67e)

4. Create Ubuntu Instance associated w the new security group

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/5bd5e668-64ec-4266-83c7-5fdb7a17fa7b)

And make sure the elastic IP is associated to the correct instance (Should see): 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/14d0226b-929d-4205-b18b-98f3ba69ce53)

New OAuth Key on GitHub: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/7abf68af-4009-477b-b6dd-f58205711e1c)

Generate a client secret key. Save key to file on newinstance after launching it. 

***

On XubuntuWan I SSH'd into the new AWS instance that I just created and transferred over my keypair.

SSH: `ssh -i [private key pair] ubuntu@ec2-54-162-81-86.compute-1.amazonaws.com`

Changed file permissions with: `sudo chmod 400 OAuth-JM-Prod-SEC440.pem`

Then I created a `creds.json` file on this machine, populating fields with the new github key client id and secret key: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/9f743b0a-4fcd-4de6-be2d-74ebcd22fc50)

Then I created `sudo vim webapp2.py` This was basically the same file with some alterations described in the lab. 

Once this file was finished I ran the following commands to configure the python virtual environment: 
```
sudo apt update -y
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev -y
sudo apt install python3.10-venv -y
pip3 install virtualenvwrapper
python3 -m venv ~/oauthlab/venv
source ~/oauthlab/venv/bin/activate
pip3 install wheel Flask pyOpenSSL requests_oauthlib
```

Then I tried to run the newly created webapp: `python3 ~/oauthlab/webapp2.py`

Then I navigated to: `https://ec2-54-162-81-86.compute-1.amazonaws.com:5000` and had to authorize GitHub. After authorizing GitHub I was able to connect to the application: 

![image](https://github.com/Jacob-Mayotte/SEC440/assets/71035380/1322b381-255c-49da-873f-dbd7dc4ab327)


##### Reflection: 

This lab was extremeeeeely interesting and I learned a lot. The step by step guide as well was a really nice reset after some of the last few weeks labs. The GitHub integration was really interesting. I had explored this area of GitHub and was quite curious what it could actually be used for. Now I see that this one account can be used for many different programs! I am curious about what else can be done with OAuth!
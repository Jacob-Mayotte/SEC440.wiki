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



##### Deliverable 1:


CLIENT SECRET RN:

68c0ab8069d2b1e2ab43f8f37cc681b12f7e4282

Client ID
da52a4d78cf901302e16
## Project 4 - Ransomware and Mitigation
This tech journal entry specifies the configurations needed to properly install SolarWinds Security Event Manager and deploy and agent to monitor. This was all done specifically to create a mitigation technique for the ransomware that I built as a step in this project.  
  
The ransomware used in this project can be found here: [github.com/cdbizzle/Tech-Journal/blob/master/SEC440/DeezCrypt/deezcrypt.py](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC440/DeezCrypt/deezcrypt.py)  
  
Cole Davis-Brand & Jacob Mayotte
***
### Installing SolarWinds SEM on a Management Box
This step outlines the process I took to install our solution on a management box. I followed this official documentation: [documentation.solarwinds.com/en/success_center/sem/content/sem_administrator_guide.htm](https://documentation.solarwinds.com/en/success_center/sem/content/sem_administrator_guide.htm)  
  
Using a HyperV environment, I installed the SolarWinds SEM management console. This provides a Web GUI that we can access from a browser.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9c8aace3-1737-49fe-9f30-dd0917c95b42)  
  
This process was very quick and the documentation was clear. The Web GUI looks like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c8381815-eb5d-4dea-afa7-305e87ce9e39)  
### Deploying the Agent
This step was also very straight forward. Using the "Add Agent Node" feature of SolarWinds SEM I was able to get the downloads necessary to quickly install the agent on the Windows 10 VM.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/deb5b1f0-f41e-4578-9d09-0761aa3b647e)
  
The last step was to run the agent. This process was simply a click through. The only prompt was for the IP of the management box. This is shown in the following screenshot:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/08091a3f-4832-481c-8956-3b0a39f933c5)  
### Adding File Integrity Monitoring Feature
1. Navigate to "Configure" > "Nodes"  
2. Check the box next to the node you wish to add a feature (connector)  
3. Click "Manage node connectors"  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4f0c2f9e-5c96-4ec1-b94c-af815b30802a)
4. Search for "FIM File and Directory" and check the box  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e7a78297-cbb8-40c8-bc52-9269b1bc2050)  
5. Click "Add Connector" at the top  
### Configuring Custom Rules & Responses
The custom rule implemented here was a rule that would trigger any time a file with the ".deez" extension was detected. The ".deez" extension is used in the DeezCrypt ransomware that was used to module this mitigation.   
1. Navigate to "Rules" > "Create New Rule"  
2. Choose a "Rule Value", this is the field that SolarWinds SEM is going to look for in logs to decide if a rule hits or not. In this example case "FileCreate.FileName" was used   
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5bb9f41e-b970-4557-87b2-6544452b59c5)   
  
3. As shown in the screenshot above, the use of an "*" (wildcard) is possible within SolarWinds SEM to specify "any value"  
4. Give the rule a name and description  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b53fa84f-f305-454f-86f3-61d832212d94)
  
5. Add actions, in this case, a popup message is sent, and the device is shutdown to stop the chance of further damage  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/1fa1a7cf-627d-4953-a27e-f179ab811d98)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a7d52c2a-5d88-4ad7-b297-1974afaefdbd)  
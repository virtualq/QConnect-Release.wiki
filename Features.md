Following are the new features developed:

### - Call Offered:  

This feature informs virtualQ about every new call via QConnect. Call this feature at the start of VCC IVR script. This features uses lineid to inform QConnect. So, please make sure it must be called after VQcommand "getlineidbyphonenumber". if VQcommand "getlineidbyphonenumber" return a valid result only then call the above feature.This feature must be call at the very start of call script, so Qconnect knows that call is in the system.

Following are the VCC IVR scripts steps:  

1. VQcommand "calloffered" format:  
![VQCommand](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/VQcommand.jpg)  

2. VQcommand data format:  
![VQcommand Data Format](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/dataformat.jpg)  

3. It can be seen on virtualQ dashboard in Idle Column of reporting as following:  
![call offered dashborad](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/Call_offered_dashborad.jpg)  


### - Idle Agents Count:  

This feature enable Qconnect to send idle agents count from VCC to VirtualQ. Only free agents are counted as idle agents. It can be seen on virtualQ dashboard in Idle Column of reporting as following:  
![idle agent count column](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/idleAgentsCount_dashborad.jpg)  
  
  
### - AHT:
  
1. AHT is shown in seconds on dashborad
2. AHT call calculation will be done after 10 sec intervals.
3. Once AHT calculated for a queue, it will remain the same until its updated again.
![AHT](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/AHTcol.png)
4. There is a configuration "RemoveCallersInterval" in database that is used as sampling interval of calls for AHT calculation. By default its set to 60 min. So QConnect will have 1 hour of calls to calculate AHT.
![reIN](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/RemoveCallerInterval.png)  
  
  

**Note:** we calculate AHT,    
1. record every caller's connection time and disconnection time on an agent. So HandlingTimeForASingleCaller = DisconnectionTime - ConnectionTime  
2. combine and take average of all these individual HTs. so, AHTofLinegorup =  Sum of individual HTs of last one hour / count of individual HTs of last one hour  
3. we take one hour interval as a limit to take average from callers. All callers older than one hour are not included in AHT calculation.   
  
    
### - EWT:

- Service Ewt is show on dashborad as following:  
![EWT](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/ewtCol.png)  
- Service Ewt has a min value in case of no calls or when ewt is negative. This min value can be set in db from configuration table before QConnect service start. See following image for db reference:  
![minewt](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/MinEWT.png) 

### - Hash Phone Number:  
  
This feature allows QConnect to sends virtualQ hashes of phone numbers instead of actual phone numbers. This is done due for the data protection of call center customers. It will work under following conditions:
- It will only work for normal calls with source = "Phone" or "Mobile"
- Its using SHA256 encryption algorithm.  
- Its configurable, means it can be enable or disabled as per need. Configuration "EnablePhoneNumberHashing" can be changed from database as show in following:  
  
![phonehashconfig](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/phonenumberhashingconfig.png) 
- Phone numbers and their hashes are stored in database table "PhoneNumberHashes" as show below:
  
![hashphonedbstore](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/phonenumberhashingdbstore.png)  
- On virtualQ dashboard hashes will be show as following:  
  
![phonehashvqashborad](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/phonenumberhashingVQdasborad.png)

  
  
### - Call Defered:  

This feature informs virtualQ via QConnect when VCC is unable to contact a customer. Call this feature when caller is unavailable to connect during callback in IVR script. This command takes same data as other notification commands like "notifycallerconnected". The value to be set is **`notifycallerdeferred`**

Following are the VCC IVR scripts steps:  

1. VQcommand "notifycallerdeferred" format:  
![VQCommand](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/notifydefferedcommand.png)  

2. VQcommand data format:  
![VQcommand Data Format](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/notifydeffereddata.png)  
   

  
### - CallInExt Feature:  
  
  
This feature will send notify customer via sms via voxtron.   
  
Following are the steps to use this feature:  
1. In the data setting step of LineUpCaller command, set channel=CallInExt in IVR script. When call is coming in from mobile, IVR script should line up that caller, using channel 'CallInExt'
  
![callinscript](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/callinFeaturescript.PNG)   
  
2. Caller will lineup on virtualQ side  as following:    
  
![ccallinlineup](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/callinFeature.png)  
  
3. When virtualQ will decide to contact the customer, it will write an entry in callback database table via QConnect with Type = "CallInExt" which will indicate that we want to notify customer via sms and voxtron will send sms to this customer.  
  
![callbackDbtable](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/callbackTpeColmn.png)     
  
  
  
### - CallBack Table Update:  
    
  
Follwing new columns are added in CallBack table:  
  
  
**Type:** This column will tell the way of contacting customer.     
Type = "CallBackExt" is for making callback to the customers.  
Type = "CallInExt" is for sending sms notification to the customer.  
  
**ContactId:** This column will show the contact id of customer.   
  
  
![callback table](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/callbackColumsUpdate.png)  
  

     
  
  
  
### - Stop ServiceAgentList transmission to VirtualQ:  
     
  
This feature is designed to stop sending the ServieAgentList parameter to virtualQ on UpdateLineGroup and UpdateLineGroupCollection functions.
By default this configuration will be off, which means QConnect will transmit the ServieAgentList to virtualQ
If the configuration is on then QConnect wont send agentList to VQ.  
  
This configuration can be enabled/disabled from virtualQ database as shown below:  
  
![stopAT](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/stopaentlistTtoVQ.png)  
  
  
  
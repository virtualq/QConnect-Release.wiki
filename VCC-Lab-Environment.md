
To run VQconnector with vcc, following environment settings must be configured on default vcc lab setup:  
     1. Db settings  
     2. IVR portal for dial outs  
     3. Update IVR Script  
     4. VQConnector Installation  

**DB settings:**  
We have a separate database, in VCC DB store for virtualQ, called Voxtron.virtualQ. It contains mainly 2 table:  

   ![DBTableSettings](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/db_settings.jpg)


- Configuration:  
      * Contains all the basic settings required for VQConnector service to run.  
 //need to ask chris/wolfgang: do we add these configurations or these are filled by default //when VQ service runs

![db config](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/db_configs.jpg)

- Callbacks:  
      * Contains all the callbacks info that is used to make callbacks to the client from VCC on behalf of virtualQ.  

//add complete description of how this table works with code and ivr scripts  

![db callback settings](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/db_configs_1.jpg)

If everything is added correctly in db as show above then you will be able to see virtualQ configuration in vmt as following:  
 
![vmt portal settings](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/db_configs_vmt.jpg)


**IVR portal for dial outs:**  

For caller dialout following settings are configured in ivr portal:  
                                                      
![](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/ivr_settings_1.jpg)

![](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/ivr_settings_2.jpg)

![](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/ivr_settings_3.jpg)

![](https://github.com/virtualq/QConnect-Release/blob/master/Docs/Images/ivr_settings_4.jpg) 

 

SetCallResult Query:  
UPDATE Callbacks SET Status='{CallResult}' WHERE CallbackId='{CallId}';

GetNextCall Query:  
SELECT CallbackId{CallId},[SourcePhoneNumber] + '|' +[TargetPhoneNumber]{PhoneNumber},[LineId]{CustomVariable} FROM Callbacks WHERE Status='PENDING';UPDATE Callbacks SET Status='DIALING' WHERE CallbackId='{CallId}';


**Update IVR Script:**

1. **LineUpCaller:**  
   **a.**    Using called number ask VQconnector “getlineidbyphonenumber” to get line id.  
   **b.**    Ask VQconnector if the caller is linedup already or not by using “verifycaller”  
   **c.**    If caller is not lined up, line it up with virtualQ using “lineupcaller” and disconnect the call after a thankyou   prompt.


2. **Lined up caller calls back:** If Caller is already linedup and it’s a caller calling back then do following steps:  

   **a.**    Tell VQconnector via “Notifycallerconnected” about the callback  
   **b.**    Play greeting to caller until agent is not connected.  
   **c.**    VQconnector now will assign a free agent with this call  
   **d.**    Check it the agent is assigned by virtualQ or not via “isagentassigned”  
   **e.**    If yes transfer call to agent  
   **i.**    If transfer fails for any reason, keep repating from step 3.  
   **f.**    Else keep repating from step c.  
   **g.**    Scripts ends when caller drops or agent is connected and call is marked finished using “NotifyCallerFinished”  


3. **Linedup caller Dialout:** If call is linedup using Callbackext option then vcc will dial out call on behalf of virtualQ when its signaled by VQconnector:  

   **a.**    Connect to “Voxtron.virtualQ” db and look for table Callbacks. Db connector will pick up the caller number with status “Dialing”  
   **b.**    And then dial call the call to customer.   
   **c.**    If customer is connected script is navigated to “Lined up caller calls back” flow.  


**VQConnector Installation:**  

After able all configuration what left is to install Voxtron VQconnector service.  Service is installed on following path:
"C:\Program Files (x86)\Voxtron\Voxtron.virtualQ.Connector.Service"  
Please all the binaries here in the above folder and run the install file as “Administrator”. This will install VQconnector in windows services.

Change configurations in “Voxtron.VirtualQ.Connector.Service.exe.config” according to the above vcc settings.  

   **a.**	set config for DataContext and VMTContext like data source, userID and password  
   **b.**	set logger info if needed.  

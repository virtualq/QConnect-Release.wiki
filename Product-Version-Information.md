Product version can be verified as follows:
  
### - From VirtualQ Dashborad:  
In the CallCenter tab from left and then goto Admin tab. Theree connector version can be seen as following:  
![cont](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/version_number_dashborad.png)  
###  - From Voxtron.VirtualQ.Connector.Service.dll:  
In the properties of Voxtron.VirtualQ.Connector.Service.dll, under details tab "Product version" show version info.
![productinfo](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/propertice_dll_version.png)
###  - From service logs:  
In the service log file as show below, at the very start, look for log line "INFO  WorkerThread - Title: Voxtron.VirtualQ.Connector.Service, Version: 1.4.0" which will tell product version.
![serviceloginfo](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/logger_version.png)  
### - From Service Description:  
See the description of installed "Voxtron virtualQ Connector Service" service, it will show the version number as well.  
![service_version_description](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/service_version.png)  
  
  
  
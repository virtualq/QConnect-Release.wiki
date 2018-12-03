Product version can be verified as follows:

###  - From AvayaVirtualQueueConnector.exe:  
In the properties of AvayaVirtualQueueConnector.exe, under details tab "Product version" show version info.
![productinfo](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/productinfo.png)
###  - From service logs:  
In the service log file as show below, at the very start, look for log line "INFO AvayaVirtualQueueConnector.Starter - ProductVersion:3.8.0.0" which will tell product version.
![serviceloginfo](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/productinfologs.png)  
###  - From Control Panel:  
See for the version of "AvayaVQService" in control panel as show below:  
![controlpanelversion](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/productinfoservice.png)
### - From Service Description:  
See the description of installed "VirtualQAvayaService" service, it will show the version number as well.  
![service_version_description](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/versionservicedescription.png)  
  
  
[Next>>](https://github.com/virtualq/Avaya-Elite-Release/wiki/2.-Prerequisites)
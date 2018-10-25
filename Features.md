Following are the new features developed:

**Call Offered:**  

This feature informs virtualQ about every new call via QConnect. Call this feature at the start of VCC IVR script. This features uses lineid to inform QConnect. So, please make sure it must be called after VQcommand "getlineidbyphonenumber". if VQcommand "getlineidbyphonenumber" return a valid result only then call the above feature.

Following are the VCC IVR scripts steps:  

1. VQcommand "calloffered" format:  
![VQCommand](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/VQcommand.jpg)  

2. VQcommand data format:  
![VQcommand Data Format](https://github.com/virtualq/QConnect-Release/blob/master/Docs/feature_imgs/dataformat.jpg)  

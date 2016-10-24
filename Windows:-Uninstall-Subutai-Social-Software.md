# 1. Uninstall methods
* You can start uninstall process from:  
* Control Panel ->Programs and Features
* Start Menu->Subutai Folder->Uninstall
* Run uninstall-clean.exe (can be found in <installation dir>\bin or in <SysDrive>\temp\Subutai_Log) as Administrator
* If run installer when Subutai already installed:
![Uninstall from setup](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/71_Uninstall_from_Setup.PNG)  
  
#2. Uninstall Process
Unistall starts with Message Box asking if You really want to uninstall, click Yes. Uninstall process bar form appears: 
![Uninstall form](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/75_Uninstall_Form.PNG). You will see some more message boxes during uninstall process.

This form shows steps of uninstall process.
After TAP interfaces removed, It will show message box asking if it should remove TAP-Windows software. If You do not use VPN and will not install Subutai software again, click Yes. 

![Uninstall TAP](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/76_Uninstall_Remove_TAP.PNG)  
 
When You will be asked if to remove subutai-xxxxxxxxxxxxxx virtual machine, click yes. Always remove subutai VM with uninstaller or using Oracle Virtual Box GUI.

After subutai virtual machine removing You will be asked if Oracle Virtual Box software need to be removed.  
![Remove Oracle VB](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/77_Uninstall_Remove_VBox.PNG)  
  
Do not remove if You planning to install Subutai again or using other virtual machines. Native uninstaller for Oracle VirtualBox will start.  
  

NOTE: Do NOT remove Oracle VirtualBox software if uninstalling from Control Panel!  
  
Finally You will be asked if delete installation folder. Do not delete if planning to install Subutai again. Folder can not be completely removed during uninstall process (bin/ directory), so please check and remove it manually after uninstall finishes.  
 
How to check if everything was removed: https://github.com/subutai-io/installers/wiki/Windows:-Check-if-Subutai-uninstalled-properly 


 






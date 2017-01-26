# 1. Uninstall methods
* You can start uninstall process from:  
* Control Panel ->Programs and Features (do not uninstall Oracle Virtual Box software)
* Start Menu->Subutai Folder->Uninstall
        On Windows 10: 
![Run win 10](https://github.com/subutai-io/installers/blob/win/windows/screenshots/70_1_Uninstall_Statr_win10.PNG) 
 
        On other: 
![run win 7](https://github.com/subutai-io/installers/blob/win/windows/screenshots/70_2_Uninstall_Statr_win07.PNG)

* Run uninstall-clean.exe (can be found in <installation dir>\bin or in <SysDrive>\temp\Subutai_Log) as Administrator
* If run installer when Subutai already installed:
![Uninstall from setup](https://github.com/subutai-io/installers/blob/win/windows/screenshots/71_Uninstall_from_Setup.PNG)  
  
#2. Uninstall Process
Unistall starts with uninstall form where You can check what need to be uninstalled: 
 ![form](https://github.com/subutai-io/installers/blob/win/windows/screenshots/74_Uninstall_Form.PNG)
 
Uninstalling TAP driver software and removing installation folder are checked by default, but You can uncheck it if using TAP drivers for OpenVPN for example. Uncheck folder removing if You are planning to install Subutai again. Folder can not be completely removed during uninstall process (bin/ directory), so please check and remove it manually after uninstall finishes.  
 
Do not remove VirtualBox software if You planning to install Subutai again or using other virtual machines. Native MSI uninstaller for Oracle VirtualBox will start, so please do not uninstall VirtualBox if uninstalling from Control Panel - it uses MSI uninstaller for Subutai, so second MSI can not run.

After You pressed Uninstall button, form shows steps of uninstall process.
  
How to check if everything was removed: https://github.com/subutai-io/installers/wiki/Windows:-Check-if-Subutai-uninstalled-properly 


 






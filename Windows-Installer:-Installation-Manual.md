## Subutai Social Software Installation Manual for Windows Systems 
  
Subutai Social software can be installed on x64 windows systems starting from Windows 7. Hardware requirements include:  
  
   1. 2 or more processors/cores  

   2. 4 or more GB RAM  

   3. At least 10 GB of free disk space (for virtual machine)  
  
   4. Hardware virtualization support allowed in BIOS, even if You are installing on virtual machine  
  
   5. DHCP server should present on local area network  
  
   6. Reliable Internet connection needed to install and work with Subutai Social software.
 
  
Installer will install Subutai Social and other software needed:  
  
   1. Microsoft Visual Studio .Net Framework v.4.5 (on windows 7)  

   2. SubutaiTray  

   3. P2P Network Service  
  
   4. Google chrome browser with E2E plugin  
  
   5. Oracle Virtual Box  
  
   6. Vcredist64  
  
   7. TAP driver  

   8. MinGW64 ssh and ssh-keygen  

## 1.  Known Problems  
  
## 2.  Download  

Subutai Social Installer for Windows can be downloaded from Subutai Social site: https://subutai.io/installation.html or with direct link:  
  
 http://cdn.subut.ai:8080/kurjun/rest/raw/download?name=subutai-network-installer.exe

Developers can install -dev or -master versions:  

  dev:    http://cdn.subut.ai:8080/kurjun/rest/raw/download?name=subutai-network-installer-dev.exe    

  master: http://cdn.subut.ai:8080/kurjun/rest/raw/download?name=subutai-network-installer-master.exe  

If You are using Jiangmin antivirus/antimalware software, disable it for download and installation time as it can show fault positive (see Known Problems section).  
 
## 3.  Installation  
  
### 3.1 Preinstallation Check  

Double click downloaded file to start installation. You will see installer window and after some time Preinstall Form appears. There You can see if Subutai Social can be installed on Your system, some tips and link to this manual. If You run on Windows 8 and newer, You can see definite answer - "Subutay can be installed on Your system" or "Sorry, Subutai can not be installed", and You see resources that do not allow to install colored in red.   
  
But for Windows 7 we can not define if Hardware Virtualization support enabled or not. In this case You can:  

  1. Press Next button and cancel installation (close Installer window). In this case You nay need to perform uninstall as some changes were done in Your system. You can do it from Start->All Applications->Subutai folder->Uninstall or from Control Panel.
  2. Press Next button and proceed with installation. But installation can be unsuccessful (or can be successful). In this case You will see that step "Waiting for SSH" is running more that 10-15 minutes. Close Installer window and uninstall properly.
  
To avoid that Windows 7 users should check HW virtualization themselves before install. You can do it in BIOS processor settings (enable VT-x), or You can download and run as Administrator Microsoft Hardware-assisted virtualization (HAV) detection tool from Official web site https://www.microsoft.com/en-us/download/details.aspx?id=592. 

Note: Hardware Virtualization support must be enabled even You are installing on virtual machine.  

###Downloading and Installation of software needed, second stage of Install  

After Preinstall Check form finished, Installer will work several seconds, then it will be closed, do some clean, and second part of installation begins - You will see Initialization of Subutai Social window, showing installation step. This Stage can run for 30 minutes and more depending on Internet connection. If You see that step is running for a long time (more that 30 minutes for each step) - You can interrupt installation simply closing window.

Note: After unsuccessful installation run Uninstall: Start->All Applications->Subutai folder->Uninstall or uninstall from Control Panel
 
<picture>

###Finished Installation 
When all the installation steps performed You will see Installation Finished form and within 10-20 seconds SubutaiTray Login form appears.  
 
<picture>  

It means that installation finished, but we still need to check if everything was installed successfully and works properly.  
  
  
##Post-installation actions  
  
  1. Log in to SubutaiTray with Your Hub credentials.  

  2. SubutaiTray You can find in the left lower corner, in tray. Right click on tray icon to see menu. First we should try to connect to Subutai console with browser - click on Launch->Launch SS Console. If everything going well You will see Subutai Social Login page. Log in as user admin with password secret. You should see Monitor Page.  

  3. Check System->About page.

  

  







  
  






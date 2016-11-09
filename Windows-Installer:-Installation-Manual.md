## Subutai Social Software Installation Manual for Windows Systems 
  
1.  Subutai Social software can be installed on x64 windows systems: Win7(Eng),Win8, Win 8.1, Win 10. Hardware requirements include:  
  
   1. 2 or more processors/cores  

   2. 4 or more GB RAM  

   3. At least 3 GB of free disk space (for virtual machine, can grow)  
  
   4. Windows 7-Eng, Windows 8, 8.1, 10  
  
   5. Hardware virtualization support allowed in BIOS, even if You are installing it on virtual machine  
  
   6. DHCP server should present on local area network  
  
   7. Subutai Social needs Oracle Virtual Box software version starting from 5.1.0. If You have older version, please uninstall it or upgrade yourself before start to install Subutai 
  
   8. Reliable Internet connection needed to install and work with Subutai Social software.
 
  
Installer will install Subutai Social and required software:  
  
   1. Microsoft Visual Studio .Net Framework v.4.5 (on windows 7)  

   2. SubutaiTray  

   3. Subutai Social P2P Network Service  
  
   4. Google chrome browser with E2E plugin  
  
   5. Oracle Virtual Box  
  
   6. Vcredist64  
  
   7. TAP driver  

   8. MinGW64 ssh and ssh-keygen  

##2. Installation modes

You can choose one of 3 options to install:  
1. Full: Resource host + management + client  
2. RH only - will install virtual machine only  
3. Client only: P2Pservice, SubutaiTray, Google chrome and E2E plugin  
  
Trial installation provide all software needed to start with Subutai Social, recommended.
Client only installation is recommended if You are going to work with environments running on other hosts, and not going to create resource host or management host.
"RH only" can be used to install few resourse hosts (and may be one management host) on your computer, recommended for advanced users.  
  
If You have installed Management host and need to install one or many resource hosts, actions should be:  
  
1. Run Subutai uninstall (from Control Panel or from Start->Subutai(folder)-> Uninstall.  
2. Do not remove virtual machines if You are going to use them!  
3. Do not remove Subutai installation directory if You are not going to upgrade client!  
4. Run installation ("Full" or "RH only") 

If You have installed Management Host(MH) or one or many Resource Hosts(RH) and want to install or upgrade client: 
  
1. Run Subutai uninstall (from Control Panel or from Start->Subutai(folder)-> Uninstall. 
2. Do not remove virtual machines if You are going to use them!  
3. Remove bin folder in Subutai installation directory (or all directory)  
4. Run installation "Client only"  
 
Note: if You are upgrading, do not change installation directory.
 
After installation You need to start SubutaiTray (Subutai icon on desktop or in Start menu) and login into hub.  

##3.  Known Issues  
  
###3.1.  Fault positives from Jiangmin and Qihoo-360 Antivirus/Antimalware Software
  
There are some antivirus engines which can show false positive on virus/malware checks: 

  1. Jiangmin (www.jiangmin.com) can show positive for Hoax.ArchSMS.brit for installer (subutai-network-installer*.exe). 


  2. Qihoo-360 (360 Total Security, https://www.360totalsecurity.com/en/) shows positive (HEUR/QVM03.0.0000.Malware.Gen) for all Visual Studio compiled .exe without digital signature. 

  3. Zillya (Ukraine) can show positive for Dropper.Dinwod.Win32.2970 (supposed risk) for installer (subutai-network-installer*.exe).   

So turn off these antivirus software for time of download/installation of Subutai Social software. 

Some antivirus software (Comodo for example) can prevent copying of files during installation, that's why we recommend You to turn off antivirus software for installation time. 

360 Total Security software should be turned off before uninstall too (~ 10 minutes).

###3.2.  Virtual Machines  
  
On all virtual machines Hardware virtualization support should be configured on creation time. If configured later - will not work.  

On Linux host virtual machines running on Oracle Virtual Box works as Hardware Virtualization support is not allowed in any case.

### 2.3  Other issues
Some issues are described here: https://github.com/subutai-io/installers/wiki/Windows-Installer:-Trobleshooting and on this page too 
  
## 4. Installer Download  

Subutai Social Installer for Windows can be downloaded from Subutai Social site: https://subutai.io/installation.html or with direct link:  
  
 http://cdn.subut.ai:8080/kurjun/rest/raw/download?name=subutai-network-installer.exe

Developers can install -dev or -master versions:  

  dev:    http://cdn.subut.ai:8080/kurjun/rest/raw/download?name=subutai-network-installer-dev.exe    

  master: http://cdn.subut.ai:8080/kurjun/rest/raw/download?name=subutai-network-installer-master.exe  

If You are using Jiangmin antivirus/antimalware software, disable it for download and installation time as it can show fault positive (see Known Problems section).  
 
## 5.  Installation  
  
### 5.1 Preinstallation Check, First Stage 
  
Note: If You have installed Subutai before, uninstall it with Start->All applications->Subutai folder->Uninstall, check if no virtual machines containing "subutai" in name are running! Also remove bin/ subfolder from the installation directory (usually it is "C:\Subutai" folder) or remove installation folder completely (but we recommend to keep all files and subfolders except bin/ - it saves download time for big files - snappy.ova, virtualbox.exe, chrome.msi). Files will be downloaded only if were changed since last download.

Right click downloaded file and Run as Administrator. You will see start window, asking if You really want to install. Click Yes.  
 
![Before install 1](https://github.com/subutai-io/installers/blob/master/windows/screenshots/00_Before.PNG) 
 
![Before install 2](https://github.com/subutai-io/installers/blob/master/windows/screenshots/00_RunBox.PNG) 

![Start_Inno](https://github.com/subutai-io/installers/blob/master/windows/screenshots/02_Inno_Installer.PNG) 

![Inno_Select folder](https://github.com/subutai-io/installers/blob/master/windows/screenshots/03_Inno_Installer.PNG)

First phase of installation starts. Installer copies files needed for installation, allows to define installation directory, adds Subutai keys to Windows Registry, registers Subutai(so You can see it in Control Panel-Programs and features) and starts second stage of installation.
  
![Close form for 1st stage](https://github.com/subutai-io/installers/blob/master/windows/screenshots/05_Inno_Installer.PNG) 
 
Close first phase installer when Close button becomes active.  
  
After it first stage finished, second - main - part of installation begins.  
  
![Preinstall form](https://github.com/subutai-io/installers/blob/master/windows/screenshots/06_Confirm_Form.PNG)
 
There You can see if Subutai Social can be installed on Your system, some tips and link to this manual. If You run on Windows 8 and newer, You can see definite answer - "Subutai can be installed on Your system" or "Sorry, Subutai can not be installed", and You see resources that do not allow to install Subutai colored in red:   
   
![Cannot install win 10](https://github.com/subutai-io/installers/blob/master/windows/screenshots/07_Confirm_Form_bad.PNG) 
  
But for Windows 7 we can not define if Hardware Virtualization support enabled or not:   
  
![Preinstall Form Win 7](https://github.com/subutai-io/installers/blob/master/windows/screenshots/08_Confirm_Form_Win7.PNG) 
  
In this case You can:  

  1. Close form and cancel installation (close Installer window). In this case You may see that uninstall starts as some changes were done in Your system. See Uninstall section.
  2. Press Next button and proceed with installation. But installation can be unsuccessful (or can be successful). If You see the step "Waiting for SSH" is running more that 10-15 minutes, close Installer window and uninstall.
  
To avoid that Windows 7 users should check HW virtualization themselves before installing Subutai. You can do it in BIOS processor settings (enable VT-x), or You can download and run (as Administrator) Microsoft Hardware-assisted virtualization (HAV) detection tool from Official web site https://www.microsoft.com/en-us/download/details.aspx?id=592. 

Note: Hardware Virtualization support must be enabled even if You are installing Subutai on virtual machine.  
  
Note: If after double-click on installer you see error window like this:  
  
![nonworking installer](https://cloud.githubusercontent.com/assets/16958983/15652164/069ad08e-26a6-11e6-82cb-33cb62fa73a0.PNG)

it means that something prevents installer from running. Check if all antivirus/SmartScreen software is disabled for time of installation, check if no Subutai or  installer processes are running in Task Manager (sometimes it's better to reload system), run uninstall-clean.exe (You can find it in <SysDrive>\temp\Subutai_Log) (If already installed) or download here:  https://cdn.subut.ai:8338/kurjun/  

Choose installation type (Full, RH only, Client only). Do not change installation directory!  

Push Install button to start components download and  installation.

###5.2  Download and Installation of needed software, second stage of Installation  

When the Preinstall form is closed in a few seconds after, the second stage of Installation will actually start - You will see Initialization of Subutai Social window, showing installation step.  
![Installation Form](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/09_Install_Form.PNG) 

During installation process You can be asked two times, so be carefull:

You can be asked if TAP drivers should be installed or should be rules added for VirtualBox - answer "Yes".
 
![TAP install](https://github.com/subutai-io/installers/blob/master/windows/screenshots/84_InstallTAP_1.PNG) 
 
And second time - on Windows 7 during Oracle VirtualBox installation: 
 
![Cannot rename connection](https://github.com/subutai-io/installers/blob/master/windows/screenshots/83_CannotCreateConnection.PNG) 
 
Answer "Yes" in both cases. 

This Stage can run for 40 minutes depending on Internet connection, but normally not longer than 15-20 minutes (usually less). If You see that step is running for a long time (more that 20-30 minutes for each step) - You can interrupt installation by simply closing window.  
  
"Waiting for SSH" step running for more than 5 minutes means that virtual machine can not start or is inaccessible. See https://github.com/subutai-io/installers/wiki/Windows-Installer:-Trobleshooting in this case.  

###5.3 Finishing Installation 
When all the installation steps completed You will see Installation Finished form and SubutaiTray Login form appearing   within 10-20 seconds. 
![Installation completed](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/10_Installation_Complete.PNG) 

It means that installation successfully finished, but we still need to check if everything was installed successfully and works properly (See Post-install actions below) and find Tutorials here: https://subutai.io/first-launch.html 

If installation cancelled by user, You will see  
  
![Installation Cancelled](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/10_Installation_Cancelled.PNG) 

If installation failed by another reason, You will see "Installation failed" banner.

Click on it and uninstall procedure will start (some files could be installed before cancelling or faulted).
  
##6  Post-install actions  
  
1. Log in to SubutaiTray with Your Hub credentials.  

2. You can find SubutaiTray in the right lower corner. Right click on tray icon to see menu. First we should connect to Subutai console with browser - click on Launch->Launch SS Console. If everything is going well You will see Subutai Social Login page. Log in as username - "admin" with password - "secret" credentials. You should see Monitor Page.  
   
3. If You see some colored graphics on page, it means that probably everything was installed and is working properly.   
   
![Monitor good](https://cloud.githubusercontent.com/assets/16958983/15532157/1f29a29e-2280-11e6-8770-c4c6078c1e6b.JPG)  
  
If You see page without monitoring data - try to receive it.  
    
![Monitor bad](https://cloud.githubusercontent.com/assets/16958983/15532197/429d36aa-2280-11e6-8db4-eabf9657bdda.JPG)  
   
Wait for 1-2 minutes and check again. Try it 3-5 times. 
Also try the next: Go to Resourse Host menu, "Remove" RH: 

![no monitoring data to do](https://github.com/subutai-io/installers/blob/win-2bs/windows/screenshots/82_no_monitorig_to_do.png)  

Update page (press F5) 3-5 times. Monitoring data should appear on Monitoring page. 
 
If it did not help - try to reload subutai virtual machine, wait ~ 5 minutes and launch Subutai Social console again.  
  
If Monitor page is still empty - probably installation was unsuccessful, uninstall Subutai and try to install it again. 
 

4.  Check if E2E plugin installed and active. If You see pop-up menu asking to enable E2E plugin, please enable it. If not - check if plugin was installed and enable it in Chrome Control->Settings->Extentions. If You did not find E2E plugin on Extentions Page,  check messages in upper right corner and if You find a message informing that E2E plugin was not installed, install it (press Install button) and create key.  
   
![No Plugin](https://cloud.githubusercontent.com/assets/16958983/15532158/23cc7d44-2280-11e6-91c2-ba3952e4c524.JPG)
   
Key creation:  

![Key creation](https://cloud.githubusercontent.com/assets/16958983/15532196/41d3e1e2-2280-11e6-8873-4379ae93467d.JPG)

7. Check System->About page. It should show  RH and  p2p versions. If something is missing (No RH connected for example), wait 1-2 minutes and refresh page. Repeat it 3-5 times with 2 minutes interval. If after 15-20 minutes it not changes -  uninstall Subutai and try to install it again. 

![About_Good](https://cloud.githubusercontent.com/assets/16958983/15568877/ff8c9e16-234f-11e6-8c39-56c560402141.JPG)
  
  
##7. Uninstall
Uninstall process described here: https://github.com/subutai-io/installers/wiki/Windows:-Uninstall-Subutai-Social-Software  
  


  

  







  
  




In some cases special actions may be needed, we will try to describe it here.

## Uninstall hangs
During uninstallation process You can see that Uninstall window or progress form is stacked. If nothing happens for period more than 5 minutes, iut means that product was not removed and it need to be removed manualy.

First check if there are running Subutai processes: press Alt+Ctrl+Delete -> Task Manager and look for subutai-network-installer and uninstall-clean processes. Terminate processes if present.

Check if Subutai Social P2P service is running, stop it.

Run <Subutai installation directory>\bin\uninstall-clean.exe with Administrator privileges (Run As Administrator>. Wait, it takes time (usually not more than 2 minutes). 
  
In some cases this will be enough - try to run installer again. If You received massage "Already installed" or installer runs, but shows message "Can not find Deployment.exe", previous version was not fully uninstalled and we need manually edit Windows Registry.

Open regedit. Find and delete keys: 
HKEY_CLASSES_ROOT\Installer\Products\CF66AAA126027D4479D5BB7808A6CDA7
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Installer\UserData\S-1-5-18\Products\CF66AAA126027D4479D5BB7808A6CDA7

Or download and run file: https://cdn.subut.ai:8338/kurjun/rest/file/get?id=6cfde7be3eed1346ab8452b60457d392
  
If You already installed and deleted Subutai, You can find subutai-clean-registry.reg file in C:\temp directory.

Start new installation.

## Installation requires Internet connection
Installer shows message about Internet connection needed but not available. If You sure You connected to Internet and Your connection is stable, try to open Internet Explorer and load or reload any page.
  
## Installation process hangs on "Waiting for SSH" stage
This stage can run for 2 minutes. If more - probably we have problems with virtual machine starting. Open VirtualBox manager and check machine state. If it is Powered Off for period longer than 2-3 minutes, start machine manually. Machine should start or You receive error message. If You received error message  - close installation window (it stops installation) and uninstall. 
 
In very rare cases virtual machine can not start because of wrong network adapters settings, which make adapter not configurable. In this case You can uninstall adapter - remove it in Device Manager and install again. Reboot Windows.

On Windows 7 this situation can arise if Hardware Virtualization support is not allowed in BIOS.


## Installation process hangs on "Running Installation Scripts" stage
Check if other Subutai machines are running. Stop installation and uninstall. Turn off (or remove) all Subutai machines (machines with names like "subutai-yyymmddhhmm").
 
##File Deployment.exe was not found
Run register cleaner, You can find it in C:\temp or download:  https://cdn.subut.ai:8338/kurjun/rest/file/get?id=6cfde7be3eed1346ab8452b60457d392.  
Check if any of Subutai process is running (subutai-network-installer, preinsatall-check, Deployment.exe, uninstall-check), or Windows Installer process is running - and kill it - or just restart Windows machine.

##Installer does not run
Sometimes installer starts, but nothing happen. Check if any Subutai process is running: installer, uninstall-clean-exe, preinstall-check.exe, Deployment.exe and kill it. Check if any anitivirus/antimalware software is running and stop it (for example, Commodo Internet Security prevents installer to run, it's necessary to kill 3 Commodo Internet Security processes before installation).

##Import Master or Import Management running for a long time  
Normally these stages run 6-10 minutes, but sometimes they can run much longer. To check if they are running and not stuck You can log in to virtual machine (user ubuntu, password ubuntu) and look in master_log or management_log files in user's ubuntu home directory. You should see download percentage in these files or error messages. You can check files again after few seconds to see if download percentage increased.


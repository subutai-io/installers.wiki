In some cases special actions may be needed, we will try to describe it here.

1. Uninstaller hangs. During uninstallation process You can see that Uninstall window or progress form stacked. If nothing happens for period more than 5 minutes, iut means that product was not removed and it need to be removed manualy.

First check if there are running Subutai processes: press Alt+Ctrl+Delete -> Task Manager and look for subutai-network-installer and uninstall-clean processes. Terminate processes if present.

Check if Subutai Social P2P service is running, stop it.

Run <Subutai installation directory>\bin\uninstall-clean.exe with Administrator privileges (Run As Administrator>. Wait, it takes time (usually not more than 2 minutes). 
  
In some cases this will be enough - try to run installer again. If You received massage "Already installed" or installer runs, but shows message "Can not find Deployment.exe", previous version was not fully uninstalled and we need manually edit Windows Registry.

Open regedit. Find and delete keys: 
HKEY_CLASSES_ROOT\Installer\Products\CF66AAA126027D4479D5BB7808A6CDA7
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Installer\UserData\S-1-5-18\Products\CF66AAA126027D4479D5BB7808A6CDA7

Start new installation.

2. Installer shows mwssage about Internet connection needed but not available. If You sure You connected to Internet and Your connection is stable, try to open Internet Explorer and lower security level.



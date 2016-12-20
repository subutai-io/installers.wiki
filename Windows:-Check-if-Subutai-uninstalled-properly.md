1. Environment variables:
   %Path%: check if `<install dir>Subutai\bin` and `<install dir>Subutai\bin\tray` were removed  
   %Subutai%: removed

2. Control Panel - Programs and Features 
   Subutai is not listed

3. Directories: 
  

   `<installdir>\home` removed 
   `<installdir>\bin` removed 
   `<systemdrive>\Users\<username>\.ssh\known_hosts` removed 
   `<systemdrive>\temp\Subutai_Log\uninstall-clean.exe` removed, only last logs exist 
 
   all files in `<systemdrive>` removed 


 
   If requested:
   `<install dir>\` removed. Note: uninstall after failed installation will not remove `<install dir>Subutai\bin`  directory (some files can not be removed during uninstall). Remove it manually after uninstall finished. Remember: You can leave Subutai directory if are going to install again, in this case installer will download file only if it was changed. But `<install dir>Subutai\bin` should be deleted manually if You downloaded new installer.

4. Services:
"Subutai Social P2P service" should not be listed in services (refresh)

5. Software:
If You requested to delete software - TAP-Windows or Oracle VirtualBox - check if it was deleted (`<system drive>\Program Files\TAP-Windows`, `<system drive>\Program Files\Oracle\VirtualBox`)  

6. Shortcuts:
Check if Subutai Shortcuts removed from Desktop, "Start Menu:, Startup, Programs. Folder "Start Menu"\Subutai should be deleted.

7. Firewall rules
Check if firewall rules for p2p and are deleted:
Open `Control Panel->Windows Firewall->Advanced Settings->Inbound rules`  
Check that rules are not listed:  

   p2p_in  

   p2p_s_in  

   SubutaiTray_in  

   virtualbox_in   


The same for outbound rules (in names "_in" will be replaced by  "_out")

   

# Installation steps
Each step can be esecuted successfully, stuck or fail. 
In case of success we can proceed(thanx, Cap), in case of fail we need to know then we failed and we need to inform user about failure.
In case of stuck we need a tool to define it and do something (repeat step or cancel installation, i try ro repeate and if stuck second time 0 installation fails)
## 1. Preinstall step
### 1.1. Check if we can install 
1.1.1 Check if System is  x64 
 
1.1.2. Check OS version  

1.1.3. Check CPUs (>=2)  

1.1.4. Check RAM  

1.1.5. Check VTx  
  
And we could allow user to set amount of recourses (CPU/RAM) he/she can give to VM

### 1.2. Check prerequisites 
1.2.1. For windows for current installer   

Framework 4.5. If not - Install it. If installation of prerequisites fails - installation fails with warning   

1.2.2. Virtualbox >=5.0.16 or not installed. If not - cancel with warning


## 2. Form download list (example for Windows) according to SW installed, branch(prod, -dev, -master) and installation type (RH, MH, SubutaiTray only) 
2.1. Check if TAP drivers installed, if not - add to list  

2.2. Check if VCredistx64 is  installed, if not - add to list 
  
2.3. Check if Chrome is installed, if not - add to list   

2.4. Check if VirtualBox is installed, if not - add to list  
  
2.5. Depending on branch add .snap to list   

2.6. Depending on installation type define need to include snappy.ova, chrome, TAP, VCredist, Virtualbox to list  
 

## 3. Download files according to list  
Download can fail or stuck, need to handle this 
If file exists - check it's md5sum and download only in case if sums for  local file and file on kurjun not match

## 4. Installing from files downloaded  
4.1. Unzip *.zip files into <installdir>\bin  
4.2. Install programs from files (*.exe, *.msi)  
4.3. Create Shortcuts for Subutai  
4.4. Add TAP\bin, VirtualBox, Subutai\bin ans Subutai\bin\tray to $Path(%Path%)

For TAP, VCRedist(maybe other) and VirtualBox we need to put is_installed_with_Subutai flag (or installation date or something - need to think) - we need it for uninstall procedure - application will be uninstalled if we installed it (app was not installed on user's machine before)
  
## 5. Creating VM  
5.1. Import Snappy  
5.2. Create RH, configure network to make ssh to RH possible  
 
## 6. Setting up VM  
Here we need possibility to send commands to RH and receive execution code, output and error message  
6.1. Upload installation scripts  
6.2. Adopt and run installation script   
6.3. Run installation scripts   

## 7. Import master and management templates if needed (for MH)
Here we need feedback from RH (additional "watcher tread" to know import process) 

## 8. Install P2P, configure service
8.1 Create service  
8.2. Run service  
8.3. Configure failure behavior for service  
 
## 9. Finish installation
Installation should be finished with clear statement if it was successful or failed  
 



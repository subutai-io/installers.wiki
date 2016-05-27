### The Mac OS X Net Installer 

The net installer is composed of a set of scripts that installs Subutai Social and it's required software dependencies.

[[https://github.com/subutai-io/installers/blob/master/mac/screenshots/installation-type.png|alt=installation-type]]

**The package includes:**
 * Resource Host - Underlying operating system used by Subutai Social.
  Mandatory Installation
 * Management Host - Subutai Social Management console.
  Optional Installation

**Additional Dependencies:** <br />
The following components are installed onto your system if not already present:

* VirtualBox*
* Google Chrome*
* tun/tap driver for osx*
* libssh2*
* Subutai Tray App
* Subutai Social E2E Plugin for Google Chrome
* p2p Daemon
* snappy.ova

All the additional dependencies downloaded and installed automatically.

The components are downloaded from a remote repository during the installation.<br />
Log settings can be viewed in : _/var/log/install.log_

### Installation Process:
The Installation process will create a virtual machine that is ready to use Subutai Social. If you select MH then the Console will be installed - Console is an interface for managing containers which allows to create containers on the basis of publicly available templates, communicate with the hub and other functions. Also for managing your Subutai Social environment a Tray app program will be installed. 
 

### Post-install
Post-install:
When installation is complete you will see a new virtual machine named Subutai in your VirtualBox. The Tray app will also be launced which you can find in your menu-bar.  
[You can visit out site to learn more about the Subutai Social and Hub.](https://subutai.io/first-launch.html)

### Uninstall:

```bash
#!/bin/bash
# Turn off p2p daemon
sudo launchctl unload /Library/LaunchDaemons/io.subutai.p2p.daemon.plist
# Delete Subutai Directory
rm -rf /Applications/Subutai
# Delete Subutai VMs
rm -rf "~/VirtualBox VMs/snappy"
rm -rf "~/VirtualBox VMs/subutai"
```

### Possible issues:

 - Missing VM Subutai in VirtualBox after installation.
Log file view: 
> VBoxManage: error: VD: error VERR_NO_MEMORY opening image file 'snappy-disk1.vmdk' (VERR_NO_MEMORY)

**Solution**:  Reboot the computer and run the installation again.

 - Sudo commands executed incorrectly after installing OS X system update.
Log file view : 
> ./postinstall: sudo: <your_user_name>: command not found

**Solution**:  Reboot the computer and run the installation again.
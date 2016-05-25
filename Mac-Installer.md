### The Os X net installer is a set of scripts that installs Subutai Social and required to it software.

**The package includes:**

 * Resource Host -
  Mandatory Installation
 * Management Host -
  Optional Installation

**Additional Dependencies:**

* VirtualBox*
* Google Chrome*
* tun/tap driver for osx*
* libssh2*
* Subutai Tray App
* Subutai Social E2E Plugin for Google Chrome
* p2p Daemon
* snappy.ova

All the additional dependencies downloaded and installed automatically.

The components are downloaded from a remote repository during the installation.
Log settings can be viewed in : _/var/log/install.log_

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
### How-to increase size of /mnt partition.

1) Stop your `subutai` VM.  
2) Create new additional disk for you `subutai` VM, and start VM.  
![](https://cloud.githubusercontent.com/assets/1177402/21977706/7f5271a6-dc01-11e6-953b-afcc01547daf.png)  
3) Add additional disk to existing `/mnt` partition:
```
/apps/subutai/current/bin/btrfs device add /dev/sdd /mnt/
```  
as default, your new disk will have name `/dev/sdd`  
4) Change partitions mount configuration:  
```
sudo sed -ie "s/\/dev\/sdc/\/dev\/disk\/by-uuid\/$(blkid -o value -s UUID /dev/sdc)/g" /writable/system-data/etc/systemd/system/mnt.mount; sudo systemctl daemon-reload
```  
that command will change mount config from direct dev name (like, `/dev/sdc`) to uuid-based name (like, `/dev/disk/by-uuid/dd23e3cb-8554-48d9-83e4-8aea6c07bccb`).

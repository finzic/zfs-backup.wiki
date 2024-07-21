## Remote Server Samba Configuration
On the remote server we want these features
1) Normal Samba folders of our backed up data; 
2) The Samba backup folders shall be READ ONLY: we do not want to modify our backups, otherwise... they would not be backups anymore :) 
3) We want to be able to see all our snapshots through Windows'  Previous versions, as this screenshot: 


![Remote Samba Previous Versions](https://github.com/finzic/zfs-backup/blob/main/images/remote-samba-previous-versions.png)

Here is the configuration file `/etc/samba/smb.conf` : 
```
[global]
workgroup = <THESAME>
netbios name = <BackupServerName>
wins support = 1
log level = 1
max log size = 1000
read only = no
server string = %h, the sm4rtest raspberry ever
security = USER
smb passwd file = /etc/samba/smbpasswd
encrypt passwords = YES
max protocol = SMB3
min protocol = SMB3

[Documents-backup]
comment = ZFS single disk vdev Documents folder backup
path=/mnt/storage/Documents
valid users = finzic
read only = yes
vfs objects = shadow_copy2
shadow:localtime = yes
shadow:format = %Y.%m.%d-%H.%M.%S
shadow:sort = desc
shadow:basedir = /mnt/storage/Documents
shadow:snapdir = /mnt/storage/Documents/.zfs/snapshot
```

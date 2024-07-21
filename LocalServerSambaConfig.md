## Samba Configuration on the Local Server
You will want to access your local server easily via Samba from your home Windows PCs or whatever. Here is how to configure it as an example. 
## Local Server Samba Configuration 
```
[global]
workgroup = WGNAME
# workgroup
local master = yes
preferred master = yes
domain master = yes
# /workgroup
netbios name = _<YOURSERVERNAME>_
wins support = 1
log level = 1
max log size = 1000
read only = no
server string = %h, the best server ever
security = USER
smb passwd file = /etc/samba/smbpasswd
encrypt passwords = YES
max protocol = SMB3
min protocol = SMB2

min receivefile size = 16384
getwd cache = true

use sendfile = yes

[Documents]
comment = General Purpose Documents folder
path = /mnt/raid/Documents
valid users = user
public = yes
writable = yes
```
Restart Samba services to make it available: 
```
sudo systemctl restart smbd
sudo systemctl restart nmbd
```
Here we will use the simplest way to access Samba, which is creating a user with `smbpasswd` and assigning a password to it; more compex security configuration is outside the purpose of this document. 
Let's create the `user` user also within samba with a password of your choice: 
```
user@nas:/etc/samba$ sudo smbpasswd -a user
New SMB password:
Retype new SMB password:
Added user user.
```
Let's check that we are able to access it on Windows: 
- open your Windows Explorer and point to `\\nas`
- A popup shall open to ask you for username and password; enter the username and password just supplied to `smbpasswd`
- you will then be presented with the new Samba share `Documents`: 

![NAS new share 'Documents'](https://github.com/finzic/zfs-backup/blob/main/images/nas-samba-share.png)

- Copy some documents on your brand new share drive from your PC: 

![NAS new share with some files](https://github.com/finzic/zfs-backup/blob/main/images/nas-samba-share-with-files.png)

- Now you are ready to backup these precious files to the BACKUP server. 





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

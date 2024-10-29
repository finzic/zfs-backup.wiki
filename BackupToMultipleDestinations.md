## Backup to Multiple Destinations 
The `zfs-backup.sh` script lets you easily manage more than one backup server destination.

It is as easy as to write multiple backup descriptors! As you already saw in the case of different snapshots backed up at a later time, it is basically the same with multiple backup destinations: 

Suppose you have your `backup` server that is used for normal backup, and a second backup server, in this case `remotebackup`, that simulates a remotely located backup server.
This is actually a clone of the `backup` server I made after the first backup from `nas`. 

In order for us to execute another backup to `remotebackup`, all we need to do is write a new backup descriptor, which is almost identical to the original one in this case: 
```
SRC_POOL=zfspool
SRC_DATASET=Documents

DST_POOL=backuppool
DST_DATASET=DocumentsBackup

DST_USERNAME=buser
DST_ADDR=remotebackup
```



Now let's head to some very important maintenance topics: let's start with [[How to change disks in a ZFS Pool|ZFSPoolDiskChange]]

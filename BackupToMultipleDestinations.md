# Backup to Multiple Destinations 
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

Please note that in this case the only difference is that the `DST_ADDR` key has the value `remotebackup` instead of `backup`. This is because `remotebackup`
is a clone of `backup` server, which differs only for the hostname. This is why all other values are the same. In any case, it would be only a matter of using the right values for 
your other backup destination. 

## Initial Situation

This is the situation before starting the backup on `remotebackup`: we have `nas` and `backup` perfectly aligned, and `remotebackup` which has not been used in a while,
as the _Previous Versions_ tab shows us

![Multiple Destinations - before remote backup](https://github.com/finzic/zfs-backup/blob/main/images/multiple-destinations-before.png)




Now let's head to some very important maintenance topics: let's start with [[How to change disks in a ZFS Pool|ZFSPoolDiskChange]]

## Backup to Multiple Destinations 
The `zfs-backup.sh` script lets you easily manage more than one backup server destination.

It is as easy as to write multiple backup descriptors! As you already saw in the case of different snapshots backed up at a later time, it is basically the same with multiple backup destinations: 

Suppose you have your `backup` server that is used for normal backup, and a second backup server, in this case `bibackup`, that is used occasionally for data replication. 



Now let's head to some very important maintenance topics: let's start with [[How to change disks in a ZFS Pool|ZFSPoolDiskChange]]

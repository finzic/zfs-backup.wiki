# My backup disk is almost full!

There is basically nothing new with changing disks on the backup server. The procedure will be just identical to the steps we saw in the previous page, [[ZFS Disk Change|ZFSPoolDiskChange]].

## What to do when the Backup disk gets full

When the Backup disk or pool gets almost full with data, you need to plan for substitution with bigger disks. 



## How to Change ZFS Disk on the `mirror` pool on the `backup` server

In this case, as for the `backuppool` disk pool, you can follow these steps: 

- Substitute the 1st disk; 
- Perform the replacement; 
- Set the property `autoexpand` to `on` 
- Substitute the 2nd disk; 
- Perform the replacement
- Wait for the resilvering to complete
- Check for the new disk space availability
- Set the property `autoexpand` to `off` 

## How to Change ZFS Disk on the simple 1-disk pool on the `backup` server

This can be tricky because you cannot remove the only disk in the pool. You need to add it to the system in an available SATA port or whatever port you can,

set the `autoexpand` property and then perform the replace operation. 





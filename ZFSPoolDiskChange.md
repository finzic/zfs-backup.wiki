# ZFS Pool Disk Change 
This is the most serious topic in this whole wiki actually :) 

And this is the area where in my opinion ZFS really shines. 

Let's enumerate some scenarios: 
- One of the disks in my `raidz` vdev shows signs of malfunction and needs to be replaced
  
  This is a bad situation that could compromise all of your data if you do not act reasonably fast. Fortunately, `raidz` vdev allows one disk to fail and will preserve all your data anyway. The pool would become `DEGRADED`, your data would be accessible, and you should get a new disk as soon as possible. Of course, you need to get a disk that is at least of the same size of the broken one. 
- I just want to add more disk space 
  
  This seems to be easy, but it is a bit tricky with ZFS. 
  
  Long story short: in a `raidz` vdev, you need to upgrade ALL of your disks before you see any increase in disk space availability. 

## How to Change ZFS Disks on the `raidz` Local Server
You might want to change one or all your `raidz` disks for various reasons, for example in case of a single disk failure to replace the faulty drive, or to upgrade to bigger storage.

### Simple Single Disk Change on `raidz`

Two basic scenarios: we leave the 'bad' disk connected, or not. 

#### Adding a new disk and maintaining the previous one

The first command involved is

```
sudo zpool offline <pool_name> <disk_id_to_be_removed>
``` 

which takes the disk with id `disk_id` offline so it will be not part of the pool's operations. 

This command shall then be followed by this one:

```
sudo zpool replace <pool_name> <disk_id_to_be_removed> <disk_id_to_be_added>
```



### Swapping a drive with a new one. 

## Complete Disk Change on `raidz` pool to augment capacity
To augment your vdev capacity, you need to perform the Single Change operation N-1 times where N is the number of disks in the pool, and before performing the Nth substitution, you need to modify a property of the filesystem: `autoexpand`

## How to Change ZFS Disk on the `mirror` pool on the `backup` server

## How to Change ZFS Disk on the simple 1-disk pool on the `backup` server

Now let's check another topic: [[My Backup Disk is almost full!|MyBackupDiskIsAlmostFull]]

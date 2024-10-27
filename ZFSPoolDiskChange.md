# ZFS Pool Disk Change 

## Basic maintenance ZFS commands 
Let's first get familiar with some useful ZFS commands
### `zpool`
This command enables to create and maintain `zpool`s as a whole, assigning and substituting (whole) disks and managing change.
The `zpool status` comand shows the present state of a pool : 
```
user@nas:~$ zpool status
  pool: zfspool
 state: ONLINE
config:

        NAME                                       STATE     READ WRITE CKSUM
        zfspool                                    ONLINE       0     0     0
          raidz1-0                                 ONLINE       0     0     0
            ata-VBOX_HARDDISK_VB33e4cb68-e66806e3  ONLINE       0     0     0
            ata-VBOX_HARDDISK_VB736b0a1e-d314dba7  ONLINE       0     0     0
            ata-VBOX_HARDDISK_VB3dfd818f-9b413e39  ONLINE       0     0     0

errors: No known data errors
```
### `zfs` 
This command performs lots of different functions at the `filesystem` level. One very common example is to get a list of all filesystems: 
```
user@backup:~$ zfs list
NAME                         USED  AVAIL  REFER  MOUNTPOINT
backuppool                   475M  18.4G    96K  /mnt/storage
backuppool/DocumentsBackup   474M  18.4G   474M  /mnt/storage/DocumentsBackup
testpool                     208K  18.9G    24K  /mnt/test
buser@backup:~$ 
```

Another very common usage is to display the list of all snapshots of some filesystem: 
```
buser@backup:~$ zfs list -t snapshot backuppool/DocumentsBackup 
NAME                                             USED  AVAIL  REFER  MOUNTPOINT
backuppool/DocumentsBackup@2024.07.26-00.48.47    88K      -   474M  -
buser@backup:~$
```
Here we understand that the `backuppool/DocumentsBackup` filesystem has only one snapshot, dated 2024.07.26-00.48.47. 

### Scrub
The `scrub` operation is used to fix potential problems that have been found on a ZFS pool. 
Let's launch one . 
```

user@nas:~$ sudo zpool scrub zfspool 
user@nas:~$ zpool status
  pool: zfspool
 state: ONLINE
  scan: scrub repaired 0B in 00:00:02 with 0 errors on Sun Jul 28 21:20:27 2024
config:

        NAME                                       STATE     READ WRITE CKSUM
        zfspool                                    ONLINE       0     0     0
          raidz1-0                                 ONLINE       0     0     0
            ata-VBOX_HARDDISK_VB33e4cb68-e66806e3  ONLINE       0     0     0
            ata-VBOX_HARDDISK_VB736b0a1e-d314dba7  ONLINE       0     0     0
            ata-VBOX_HARDDISK_VB3dfd818f-9b413e39  ONLINE       0     0     0

errors: No known data errors
```
## How to Change ZFS Disks on the `raidz` Local Server
You might want to change one or all your `raidz` disks for various reasons, for example in case of a single disk failure to replace the faulty drive, or to upgrade to bigger storage.

## Simple Single Disk Change on `raidz`
Two basic scenarios: we leave the 'bad' disk connected, or not. 
### Adding a new disk and maintaining the previous one

### Swapping a drive with a new one. 

## Complete Disk Change on `raidz` pool to augment capacity
To augment your vdev capacity, you need to perform the Single Change operation N-1 times where N is the number of disks in the pool, and before performing the Nth substitution, you need to modify a property of the filesystem: `autoexpand`
```


## How to Change ZFS Disk on the `mirror` pool on the `backup` server

## How to Change ZFS Disk on the simple 1-disk pool on the `backup` server

Now let's check another topic: [[My Backup Disk is almost full!|MyBackupDiskIsAlmostFull]]

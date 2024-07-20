### Create ZFS pool on NAS server 
- Suppose that NAS has /dev/sda as root, and that 3 disks will be used to create a `raidz` ZFS vdev, equivalent to a RAID-5 configuration.  
- Install 3 unformatted disks. You do not even need to create a GPT partition table; ZFS tools will handle that too. 

```
zpool create \    # command to create a pool 
-o ashift=12 \    # alignment of data, read somewhere (!)
-f \              # forces use of vdevs
zfspool \         # name of the pool
raidz \           # use raidz1 strategy, similar to RAID 5 of mdadm: you can loose 1 disk.
/dev/disk/by-id/ata-VBOX_HARDDISK_VB33e4cb68-e66806e3 \ serial # of /dev/sdb 
/dev/disk/by-id/ata-VBOX_HARDDISK_VB736b0a1e-d314dba7 \ serial # of /dev/sdc
/dev/disk/by-id/ata-VBOX_HARDDISK_VB3dfd818f-9b413e39 \ serial # of /dev/sdd
```

Now we have a pool. Test it with ``zpool status``:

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


ZFS Backup, (c) 2024 Luca Finzi Contini - Use it at your own risk but enjoy doing so :) 

# zfs-backup
A script and a method for my home personal backup system based on ZFS

## System Summary

- Server system: Ubuntu 22.04, 3 x 2TB WD RED HDDs used as ZFS raidz1 vdev pool (pool name: ``zfspool``). Around 4TB total available storage capacity.
- Backup system: Raspberry Pi 4, 4GB RAM, 1 x 4TB WD BLUE used as ZFS simple vdev (just a vdev with a single device) 
- Several dataset defined on this pool such as 
	- zfspool/Documents, 
	- zfspool/Music, 
	- zfspool/Foto
- Datasets are available to my default Windows PC as Samba shares, protected by simple username and password on my LAN.
- Subsequent snapshots on the server are transferred _at file system level_ to the backup system, taking advantage of full bandwidth on your LAN
- The Backup System presents the snapshots as _Windows "Previous Versions"_, as read-only folders, which is extremely useful if I deleted some file during the life of my system and wanted to get back at that file later on. 
- Snapshots on server are created via ``zfs-backup.sh`` script, which transfers the snapshot to the Backup System, along with a list of checksums of the modified files, so that the Backup System could verify all of them at the and of the snapshot transfer. 

## System Initial Configuration
- Install packages on server: 
	- zfstools-linux
	- pv 
	- rsync
	- parallel

- Install packages on backup system: 
	- zfstools-linux
	- rsync

### Create ZFS pool on server 
- Install 3 unformatted disks. They only need a GPT partition table to be created but no partitions. ZFS will handle them all. 

```
zpool create \    # command to create a pool 
-o ashift=12 \    # alignment of data, read somewhere (!)
-f \              # forces use of vdevs
zfspool \         # name of the pool
raidz \           # use raidz1 strategy, similar to RAID 5 of mdadm: you can loose 1 disk.
/dev/disk/by-id/ata-WDC_WD20EFRX-68EUZN0_WD-WCC4M1EDJV8E(1234) \ serial # of 1st disk 
/dev/disk/by-id/ata-WDC_WD20EFRX-68EUZN0_WD-WCC4M6YRK3EE(3456) \ serial # of 2nd disk
/dev/disk/by-id/ata-WDC_WD20EFRX-68EUZN0_WD-WCC4M1EDJVN4(5678) \ serial # of 3rd disk
```

Now we have a pool. Test it with ``zpool status``: 



## References 
- parallel usage: https://www.youtube.com/watch?v=OpaiGYxkSuQ&list=PL284C9FF2488BC6D1&index=2


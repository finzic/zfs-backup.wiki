# System Summary

## Test system

- Two VirtualBox VMs with 4GB RAM each, one 8 GB system disk VDI.
- Ubuntu 24.04 server installed on both of them
- `nas`    VM: 3 x 20GB VDI disks that will be used as ZFS raidz vdev pool
- `backup` VM: 
	- 2 x 40GB VDI disks that will be used as ZFS mirror vdev pool  
    - 1 x 40GB VDI disk  that will be used as ZFS single-disk vdev pool        

## Original system

- `nas` Server system: 
	- Ubuntu 22.04 
	- 16 GB RAM 
	- 3 x 2TB WD RED HDDs used as ZFS raidz1 vdev pool (pool name: ``zfspool``). Around 4TB total available storage capacity.
- `backup` Backup system: 
	- Raspberry Pi 4 
	- 4GB RAM 
	- 1 x 4TB WD BLUE used as ZFS simple vdev (just a vdev with a single device) 

When my 4TB WD BLUE died (!) after years and years of service, I seriously considered upgrading all disks doubling the capacity. 

And so I did. 

Now the man raidz1 pool is made of 3 x 4TB WD RED Plus disks, and the backup is made of 1 x 8TB Seagate IronWolf disk. 

On to the [[Linux packages installation|LinuxPackageInstallation]].

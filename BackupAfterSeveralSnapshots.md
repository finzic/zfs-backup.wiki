## Backup After Several Snapshots 

So let's say that we have accumulated quite a bit of work on our local `nas` and we want to perform a backup on our beloved `backup` box. 

The script is able to get all different snapshots over to the `backup` box in one single shot. 

This is the starting point: 

![Starting point](https://github.com/finzic/zfs-backup/blob/main/images/backing-up-multiple-snapshots.png)

Let's invoke a backup operation using our remote `backup` server. The descriptor is the same we used for the first backup and the first snapshot, so we do not need to change anything. 

```

```

Next topic is: [[Backup to Multiple Destinations|BackupToMultipleDestinations]]
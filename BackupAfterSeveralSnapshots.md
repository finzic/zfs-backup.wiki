## Backup After Several Snapshots 

So let's say that we have accumulated quite a bit of work on our local `nas` and we want to perform a backup on our beloved `backup` box. 

The script is able to get all different snapshots over to the `backup` box in one single shot. 

This is the starting point: 

![Starting point](https://github.com/finzic/zfs-backup/blob/main/images/backing-up-multiple-snapshots.png)

Let's invoke a backup operation using our remote `backup` server. The descriptor is the same we used for the first backup and the first snapshot, so we do not need to change anything. 

```
user@nas:~/src/zfs-backup$ ./zfs-backup.sh -b ExampleDocuments

####################################################################################################
                 ZFS Backup Script - server name = nas
####################################################################################################

Starting Zfs Backup - Backup operation requested.
Backing up zfspool/Documents to remote server backup as remote user buser on backuppool/DocumentsBackup
Latest Snapshot is zfspool/Documents@2024.10.27-22.18.59
Finding differences between zfspool/Documents@2024.10.27-22.18.59 and current status of zfspool/Documents - this could take some time...
There are no local differences -> the latest local snapshot will be considered as current snapshot.

Current local snapshot = zfspool/Documents@2024.10.27-22.18.59

The dataset "DocumentsBackup" is already present in the REMOTE backup system.
Retrieving mountpoint for remote backup system dataset...
Remote backup system dataset mountpoint is: /mnt/storage
source pool             = zfspool
source dataset          = Documents
---
destination address     = backup
destination username    = buser
destination pool        = backuppool
destination dataset     = DocumentsBackup
####################################################################################################
=== Checking snapshot alignment between REMOTE and LOCAL systems
Last snapshot date on REMOTE system is : 2024.10.27-21.59.11
Last snapshot date on LOCAL  system is : 2024.10.27-22.18.59
There is a snapshot with the same date on LOCAL system.
Finding all modifications from zfspool/Documents@2024.10.27-21.59.11 to zfspool/Documents@2024.10.27-22.18.59...
Determining changed files...
Determining moved files...
Determining deleted files...
There are 3 changed files, 5 deleted files and 1 moved files.
Remote is aligned with local? false
Calculating md5sums parallelizing 4x...

Computers / CPU cores / Max jobs to run
1:local / 2 / 2

Computer:jobs running/jobs completed/%of started jobs/Average seconds to complete
ETA: 0s Left: 0 AVG: 0.00s  local:0/3/100%/0.0s
Fixing paths in md5sums file...
Substituting Documents with DocumentsBackup in md5sums file...
Calculating data transfer size approximation...
Approximate transfer size is 81M
Sending snapshot...
receiving incremental stream of zfspool/Documents@2024.10.27-22.13.33 into backuppool/DocumentsBackup@2024.10.27-22.13.33
80.9MiB 0:00:03 [25.6MiB/s] [25.6MiB/s] [=======================================> ]  99%
received 80.8M stream in 4.06 seconds (19.9M/sec)
receiving incremental stream of zfspool/Documents@2024.10.27-22.15.19 into backuppool/DocumentsBackup@2024.10.27-22.15.19
received 85.1K stream in 0.11 seconds (770K/sec)
receiving incremental stream of zfspool/Documents@2024.10.27-22.18.59 into backuppool/DocumentsBackup@2024.10.27-22.18.59
received 101K stream in 0.10 seconds (1006K/sec)
Sending md5sums file to remote system...
md5-DocumentsBackup.txt                                           100%  208   193.5KB/s   00:00
Checking remote md5sums, please wait...
DocumentsBackup/file-4.txt: OK
DocumentsBackup/file-5.txt: OK
DocumentsBackup/WNA1100_Setup-V2.2.0.1-1_signed.zip: OK
remote md5sum are correct.
Backup operations completed successfully.
user@nas:~/src/zfs-backup$
```
As you can see, all 3 snapshots are sent. At the end, all the 3 modified / added files are checked for checksum correctness. 

Here is the final situation: 

![Final Situation](https://github.com/finzic/zfs-backup/blob/main/images/backing-up-multiple-snapshots-2.png)

Next topic is: [[Backup to Multiple Destinations|BackupToMultipleDestinations]]
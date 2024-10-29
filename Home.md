## Welcome to the zfs-backup wiki!
This project is the result of a lot of sleepless nights and simply lost sleep hours, but also a lot of fun in seeing it work.
It originated from my obsession with my personal data and the fear of losing it. 

Enjoy!

## Quick Summary 
-    Use your Linux box as a NAS Server with powerful features
-    Use your leftover Raspberry Pi or similar as a NAS Backup server
 -   Harness the power of ZFS Snapshots and Samba to have all history of both your NAS _AND_ your backup server at your fingertips, available in Windows as "Previous Versions" - just like Windows Restore Points!
-    Easily configure different backup destinations for multiple backup copies
-    ZFS enables to have a secure upgrade path when more disk capacity is needed
-    Monitor backup progress with a simple progress bar


## Table of Contents 

1. [[System Summary|SystemSummary]]
2. [[Linux Packages Installation|LinuxPackageInstallation]]
3. [[User Configuration on the Local Server|LocalServerUser]]
4. [[User Configuration on the Remote Server|RemoteServerUser]]
5. [[ZFS Pool Creation on Local Server|ZFSLocalPoolCreation]]
6. [[ZFS Pool Creation on Remote Server|ZFSRemotePoolCreation]]
7. [[Local Server Samba Configuration|LocalServerSambaConfig]]
8. [[First Backup|FirstBackup]]
9. [[Remote Server Samba Configuration|RemoteServerSambaConfig]]
10. [[Normal Backup Operations|NormalBackupOperations]]
11. [[Making Snapshots on the NAS only|LocalSnapshotsOnly]]
12. [[Backup after several snapshots|BackupAfterSeveralSnapshots]]
13. [[Backup to Multiple Destinations|BackupToMultipleDestinations]]
14. [[Basic Disk Management|ZFSBasicDiskManagement]]
15. [[How to change disks in a ZFS Pool|ZFSPoolDiskChange]]
16. [[My Backup Disk is almost full!|MyBackupDiskIsAlmostFull]]
17. [[References|References]]
18. [[History|MyZfsHistory]]

So let's start with the [[summary|SystemSummary]]. 


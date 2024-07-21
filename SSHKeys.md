# SSH Keys
We need to create SSH keys to seamlessly execute to the `backup` server from our `nas` server during `zfs-backup.sh` operations. 

Here we will create shiny new `ed25519` keys on our `nas` machine and send them to the `backup` machine and test them: 
```
user@nas:~$ ssh-keygen -t ed25519
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/user/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/user/.ssh/id_ed25519
Your public key has been saved in /home/user/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:HC2esqvdgCt4Rh0e45Ulv9/V4KIsznukZOUj5qtbkuU user@nas
The key's randomart image is:
+--[ED25519 256]--+
|                 |
|      . ..       |
|       =o .      |
|    + oo.+.   .  |
|   + =. S+   . o |
|  . +. ** + . o .|
| o  . ==E* + o   |
|. +  o B+ = .    |
| o .o.=+*=       |
+----[SHA256]-----+
user@nas:~$ ls -la ~/.ssh
total 24
drwx------ 2 user user 4096 Jul 21 01:11 .
drwxr-x--- 5 user user 4096 Jul 21 01:10 ..
-rw------- 1 user user    0 Jul 19 17:41 authorized_keys
-rw------- 1 user user  399 Jul 21 01:11 id_ed25519
-rw-r--r-- 1 user user   90 Jul 21 01:11 id_ed25519.pub
-rw------- 1 user user 1784 Jul 21 01:09 known_hosts
-rw------- 1 user user  948 Jul 21 01:09 known_hosts.old
user@nas:~$

user@nas:~$ ssh-copy-id buser@backup
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/user/.ssh/id_ed25519.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
buser@backup's password:

Number of key(s) added: 1
user@nas:~$ 
```

Now try logging into the machine, with:   "ssh 'buser@backup'"
and check to make sure that only the key(s) you wanted were added.

```
user@nas:~$ ssh buser@backup
Welcome to Ubuntu 24.04 LTS (GNU/Linux 6.8.0-38-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Jul 21 01:13:35 AM UTC 2024

  System load:             0.01
  Usage of /:              38.9% of 6.06GB
  Memory usage:            6%
  Swap usage:              0%
  Processes:               211
  Users logged in:         1
  IPv4 address for enp0s3: 10.20.1.191
  IPv6 address for enp0s3: fd00::a00:27ff:fe63:7d6e

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
   just raised the bar for easy, resilient and secure K8s cluster deployment.

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


Last login: Sun Jul 21 01:09:55 2024 from 10.20.1.190
buser@backup:~$ exit
logout
Connection to backup closed.  
```
OK, so far we are able to SSH to the backup server using the `buser` user 

## SUDO configuration of the `buser` user on `backup`
This is not sufficient, though, because the script contains some `ssh` with `sudo` commands, so we must setup `buser` on `backup` server so that it would not require to type its password: 
- execute the command `sudo visudo` to modify `sudo` user configuration
- Add the following line at the very end of the file: 
```
# my user 'buser'
buser   ALL=(ALL) NOPASSWD: ALL
```
- Save and exit

Let's check that this works: 
```
user@nas:~$ echo "This is a nice test" | ssh buser@backup sudo tee /root/message.txt
This is a nice test
user@nas:~$ echo "This is a nice test" | ssh buser@backup sudo ls -la /root
total 32
drwx------  4 root root 4096 Jul 21 02:06 .
drwxr-xr-x 23 root root 4096 Jul 21 00:34 ..
-rw-r--r--  1 root root 3106 Apr 22 13:04 .bashrc
-rw-r--r--  1 root root  774 Jul 21 02:00 file.sh
drwxr-xr-x  3 root root 4096 Jul 21 01:48 .local
-rw-r--r--  1 root root   20 Jul 21 02:06 message.txt
-rw-r--r--  1 root root  161 Apr 22 13:04 .profile
drwx------  2 root root 4096 Jul 20 21:38 .ssh
user@nas:~$ echo "This is a nice test" | ssh buser@backup sudo cat /root/message.txt
This is a nice test
user@nas:~$
```
Now we should be OK with the SSH configuration. 

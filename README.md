# NSECIT401P -- Practical 02: Linux File Permissions and Process Management
## Objective
To understand Linux file permissions, user information, and process management commands.
Environment Details
User: heisenberg
Host: ubuntu
Kernel: Linux
Working Directory: ~/NSECIT401P/Practical02
## Commands Summary
Command      Purpose
mkdir -p   Create directories touch      Create an empty file echo       Write text into a file cat        Display file contents ls -l      View file permissions chmod      Change file permissions whoami     Display current username id         Display user and group IDs groups     Display group information ps         Display running processes ps -ef     Display all running processes top        Monitor system processes sleep      Pause a process kill       Terminate a process
Practical Explanation
1. File Permissions
Created a sample file named sample.txt and performed file permission operations using chmod.
chmod u+x sample.txt -- Add execute permission.
chmod 640 sample.txt -- Change file permissions.
ls -l sample.txt -- Verify file permissions.
2. User Information
Used the following commands to check user details:
whoami
id
groups
3. Process Management
Used process management commands to monitor and control running processes.
ps
ps -ef
top
sleep 300 &
kill $PID

## LINUX SHELL SCRIPTING
root@ubuntu:~$ pwd
/root
root@ubuntu:~$ whoami
root
root@ubuntu:~$ uname -a
Linux ubuntu 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC
Wed Dec 2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
root@ubuntu:~$ ls
filesystem
root@ubuntu:~$ ls -la
total 32
drwx---- 4 root root 4096 Dec 5 13:19
drwxr-xr-x 22 root root 4096 Dec 5 13:19 
-rw-r--r-- 1 root root 3234 Dec 5 13:19.bashrc
-rw-r--r-- 1 root root 161 Apr 22 2024 .profile
drwx--2 root root 4096 Dec 5 13:17 .ssh
drwxr-xr-x 7 root root 4096 Dec 17 06:41. theia
-rw-r--r-- 1 root root 109 Dec 5 13:19.vimrc
-r--r--r-- 1 root root 165 Dec 5 13:19 .wget-hsts
lrwxrwxrwx 1 root root 1 Dec 5 13:19 filesystem -> /
root@ubuntu:~$ cd ~
root@ubuntu:~$ mkdir -p ~/NSECIT401P/Practical01
root@ubuntu:~$ cd ~/NSECIT401P/Practical01
root@ubuntu:~$ touch introduction.txt
root@ubuntu:~$ echo "Linux Shell Scripting"> introduction.txt
root@ubuntu:~$ cat introduction.txt
Linux Shell Scripting
root@ubuntu:~$ cp introduction.txt introduction_backup.txt
root@ubuntu:~$ mv introduction_backup.txt copy_of_introduction.txt
root@ubuntu:~$ ls -l
total 8
-rw-r--r-- 1 root root 22 Dec 17 07:05 copy_of_introduction.txt
-rw-r--r-- 1 root root 22 Dec 17 07:05 introduction.txt
root@ubuntu:~$ rm copy_of_introduction.txt
root@ubuntu:~$ ls
introduction.txt
root@ubuntu:~$ cd
root@ubuntu:~$

## Result
Successfully performed Linux file permission operations, checked user and group information, and managed system processes using basic Linux commands.

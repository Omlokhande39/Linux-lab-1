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
====================

1. CHECK CURRENT DIRECTORY
--------------------------
root@ubuntu:~$ pwd
/root

2. CHECK CURRENT USER
---------------------
root@ubuntu:~$ whoami
root

3. CHECK LINUX SYSTEM INFORMATION
---------------------------------
root@ubuntu:~$ uname -a
Linux ubuntu 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC
Wed Dec 2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux

4. LIST FILES AND DIRECTORIES
-----------------------------
root@ubuntu:~$ ls
filesystem

5. LIST ALL FILES, INCLUDING HIDDEN FILES
-----------------------------------------
root@ubuntu:~$ ls -la
total 32
drwx------  4 root root 4096 Dec  5 13:19 .
drwxr-xr-x 22 root root 4096 Dec  5 13:19 ..
-rw-r--r--  1 root root 3234 Dec  5 13:19 .bashrc
-rw-r--r--  1 root root  161 Apr 22 2024 .profile
drwx------  2 root root 4096 Dec  5 13:17 .ssh
drwxr-xr-x  7 root root 4096 Dec 17 06:41 .theia
-rw-r--r--  1 root root  109 Dec  5 13:19 .vimrc
-rw-r--r--  1 root root  165 Dec  5 13:19 .wget-hsts
lrwxrwxrwx  1 root root    1 Dec  5 13:19 filesystem -> /

6. CREATE AND ENTER THE PRACTICAL DIRECTORY
-------------------------------------------
root@ubuntu:~$ cd ~
root@ubuntu:~$ mkdir -p ~/NSECIT401P/Practical01
root@ubuntu:~$ cd ~/NSECIT401P/Practical01

7. CREATE A TEXT FILE
---------------------
root@ubuntu:~$ touch introduction.txt

8. WRITE TEXT INTO THE FILE
---------------------------
root@ubuntu:~$ echo "Linux Shell Scripting" > introduction.txt

9. DISPLAY THE FILE CONTENT
---------------------------
root@ubuntu:~$ cat introduction.txt
Linux Shell Scripting

10. COPY THE FILE
-----------------
root@ubuntu:~$ cp introduction.txt introduction_backup.txt

11. RENAME THE COPIED FILE
--------------------------
root@ubuntu:~$ mv introduction_backup.txt copy_of_introduction.txt

12. DISPLAY FILE DETAILS
------------------------
root@ubuntu:~$ ls -l
total 8
-rw-r--r-- 1 root root 22 Dec 17 07:05 copy_of_introduction.txt
-rw-r--r-- 1 root root 22 Dec 17 07:05 introduction.txt

13. REMOVE THE COPIED FILE
--------------------------
root@ubuntu:~$ rm copy_of_introduction.txt

14. VERIFY THE REMAINING FILE
-----------------------------
root@ubuntu:~$ ls
introduction.txt

15. MOVE TO THE PARENT DIRECTORY
--------------------------------
root@ubuntu:~$ cd ..
root@ubuntu:~$



## Result
Successfully performed Linux file permission operations, checked user and group information, and managed system processes using basic Linux commands.

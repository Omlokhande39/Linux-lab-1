# NSECIT401P – Practical 01: Linux File Permissions and Process Management

**Course:** `NSECIT401P`  
**Environment:** Ubuntu Linux (`x86_64`)

## Overview
This practical demonstrates basic Linux commands for checking system information, navigating directories, and managing files (create, write, read, copy, rename, list, and delete).

## Terminal Session

```bash
root@ubuntu:~$ pwd
/root
root@ubuntu:~$ whoami
root
root@ubuntu:~$ uname -a
Linux ubuntu 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
root@ubuntu:~$ ls
filesystem
root@ubuntu:~$ ls -la
total 32
drwx------  4 root root 4096 Dec  5 13:19 .
drwxr-xr-x 22 root root 4096 Dec  5 13:19 ..
-rw-r--r--  1 root root 3234 Dec  5 13:19 .bashrc
-rw-r--r--  1 root root  161 Apr 22  2024 .profile
drwx------  2 root root 4096 Dec  5 13:17 .ssh
drwxr-xr-x  7 root root 4096 Dec 17 06:41 .theia
-rw-r--r--  1 root root  109 Dec  5 13:19 .vimrc
-rw-r--r--  1 root root  165 Dec  5 13:19 .wget-hsts
lrwxrwxrwx  1 root root    1 Dec  5 13:19 filesystem -> /
root@ubuntu:~$ cd ~
root@ubuntu:~$ mkdir -p ~/NSECIT401P/Practical01
root@ubuntu:~$ cd ~/NSECIT401P/Practical01
root@ubuntu:~$ touch introduction.txt
root@ubuntu:~$ echo "Linux Shell Scripting" > introduction.txt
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
root@ubuntu:~$ cd ..
```

## Commands Used

| Command | Description |
| :--- | :--- |
| `pwd` | Print the current working directory |
| `whoami` | Display the current logged-in username |
| `uname -a` | Show detailed system and kernel information |
| `ls` / `ls -la` / `ls -l` | List directory contents (including hidden files and detailed info) |
| `cd` | Change directory (`~` for home, `..` for parent directory) |
| `mkdir -p` | Create directories including parent directories if needed |
| `touch` | Create an empty file |
| `echo "..." > file` | Write text to a file (overwrites existing content) |
| `cat` | Display the contents of a file |
| `cp` | Copy a file |
| `mv` | Rename or move a file |
| `rm` | Delete a file |


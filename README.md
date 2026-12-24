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

## Conclusion
Successfully explored the Linux terminal, checked system and user information, navigated the filesystem, and performed core file and directory operations (mkdir, cd, touch, echo, cat, cp, mv, rm) inside a dedicated practice directory.

CO Mapping Justification:

CO1: Addressed by explaining and using the Linux shell environment and basic command-line utilities to interact with a Unix-based operating system.
## Pre-Lab / Observation Questions
Q1. What is a shell? How is it different from the Linux kernel?
A shell (e.g., Bash) is a command-line interpreter that takes commands from the user, interprets them, and sends requests to the operating system.
The kernel is the core of the OS that directly manages hardware resources (CPU, memory, storage), processes, and filesystems.
The shell provides the user interface layer, while the kernel runs underneath and actually performs the system operations.
Q2. What is the purpose of the pwd command?
pwd (Print Working Directory) displays the full absolute path of the directory you are currently working in (e.g., /home/muntazir).

Q3. Differentiate between an absolute path and a relative path.
Absolute path: Starts from the root directory (/) and identifies the exact location regardless of your current directory (e.g., /home/muntazir/NSECIT401P/Practical01/introduction.txt).
Relative path: Starts from the current working directory and depends on where you are located (e.g., Practical01/introduction.txt or ..).
Q4. What is the use of the ls -l command?
ls -l displays directory contents in long (detailed) format, including file type and permissions, link count, owner, group, file size in bytes, last modified timestamp, and filename.

## Post-Lab Questions
Q1. Which command displays hidden files?
ls -a displays all files including hidden files (dotfiles beginning with ., such as .bashrc and .profile). Use ls -la to view hidden files with full details.

Q2. What is the difference between cp and mv?
cp (copy): Creates a duplicate copy of a file or directory while keeping the original intact.
mv (move/rename): Moves a file or directory to a new location or renames it, so the original path no longer exists.
Q3. Why should students practise file deletion only inside a dedicated directory?
Because rm deletes files permanently without moving them to a Recycle Bin or Trash. Practising inside a dedicated directory prevents accidental loss of important personal or system files.

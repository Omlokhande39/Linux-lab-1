# Practical 02: Linux File Permissions, User Identity, and Process Management

**Course:** `NSECIT401P`  
**Directory:** `~/NSECIT401P/Practical02`

---

## Aim
To practice managing file permissions (`chmod`), checking user and group identity (`whoami`, `id`, `groups`), and monitoring or terminating system processes (`ps`, `top`, `sleep`, `kill`) in a Linux terminal.

---

## Commands and Terminal Output

```bash
user@webterm:~$ mkdir -p ~/NSECIT401P/Practical02
user@webterm:~$ cd ~/NSECIT401P/Practical02
user@webterm:~/NSECIT401P/Practical02$ echo "Permission practice file" > sample.txt
user@webterm:~/NSECIT401P/Practical02$ ls -l sample.txt
-rw-rw-r-- 1 user user 25 Dec 22 09:59 sample.txt
user@webterm:~/NSECIT401P/Practical02$ chmod u+x sample.txt
user@webterm:~/NSECIT401P/Practical02$ ls -l sample.txt
-rwxrw-r-- 1 user user 25 Dec 22 09:59 sample.txt
user@webterm:~/NSECIT401P/Practical02$ chmod 640 sample.txt
user@webterm:~/NSECIT401P/Practical02$ ls -l sample.txt
-rw-r----- 1 user user 25 Dec 22 09:59 sample.txt
user@webterm:~/NSECIT401P/Practical02$ whoami
user
user@webterm:~/NSECIT401P/Practical02$ id
uid=1000(user) gid=1000(user) groups=1000(user),4(adm),24(cdrom),27(sudo),30(dip),105(lxd)
user@webterm:~/NSECIT401P/Practical02$ groups
user adm cdrom sudo dip lxd
user@webterm:~/NSECIT401P/Practical02$ ps
  PID TTY          TIME CMD
 1234 pts/0    00:00:00 bash
 2847 pts/0    00:01:23 node
 3456 pts/

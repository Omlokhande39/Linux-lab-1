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
 3456 pts/0    00:16:17 python3
30009 pts/0    00:00:00 ps
user@webterm:~/NSECIT401P/Practical02$ ps -ef | head
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 23:14 ?        00:00:02 /sbin/init
root         2     0  0 23:14 ?        00:00:00 [kthreadd]
root       123     1  0 23:14 ?        00:00:01 /usr/lib/systemd/systemd-journald
systemd+   201     1  0 23:14 ?        00:00:01 /usr/lib/systemd/systemd-resolved
systemd+   301     1  0 23:14 ?        00:00:00 /usr/lib/systemd/systemd-networkd
root       456     1  0 09:44 ?        00:00:00 sshd: /usr/lib/systemd/sshd -D [listener] 0 of 10-100 startups
root       788   456  0 09:44 ?        00:00:00 sshd: user [priv]
user       789   788  0 09:44 ?        00:00:00 sshd: user@pts/0
user      1234   789  0 09:44 pts/0    00:00:00 -bash
user@webterm:~/NSECIT401P/Practical02$ top
user@webterm:~/NSECIT401P/Practical02$ sleep 300 &
[1] 30014
user@webterm:~/NSECIT401P/Practical02$ PID=$!
user@webterm:~/NSECIT401P/Practical02$ cho "Started practice process with PID: $PID"
cho: command not found
user@webterm:~/NSECIT401P/Practical02$ ps -p "$PID"
  PID TTY          TIME CMD
30014 pts/0    00:00:00 sleep
user@webterm:~/NSECIT401P/Practical02$ kill "$PID"
user@webterm:~/NSECIT401P/Practical02$ ps -p "$PID"
  PID TTY          TIME CMD
[1]+  Terminated              sleep 300
```

> **Note:** In the output above, `cho` was a typo for `echo` (`echo "Started practice process with PID: $PID"`).

---

## Discussion Questions

### 24. Explain the meaning of read, write, and execute permissions.
In Linux, file and directory access is controlled by three basic permissions:
- **Read (`r`, value `4`):**
  - On a **file**, allows viewing or reading its contents.
  - On a **directory**, allows listing the files inside it (e.g., using `ls`).
- **Write (`w`, value `2`):**
  - On a **file**, allows modifying or overwriting its contents.
  - On a **directory**, allows creating, renaming, or deleting files within it.
- **Execute (`x`, value `1`):**
  - On a **file**, allows running it as a program or script.
  - On a **directory**, allows entering/traversing into it (e.g., using `cd`).

---

### 25. What is the difference between `chmod 755` and `chmod 644`?
Both set permissions for **Owner**, **Group**, and **Others** using numeric (octal) notation:
- **`chmod 755` (`rwxr-xr-x`):**
  - **Owner:** read, write, execute (`7`)
  - **Group:** read, execute (`5`)
  - **Others:** read, execute (`5`)
  - Commonly used for **directories** and **executable scripts/programs**.
- **`chmod 644` (`rw-r--r--`):**
  - **Owner:** read, write (`6`)
  - **Group:** read only (`4`)
  - **Others:** read only (`4`)
  - Commonly used for **regular files** (like text files, configs, and HTML pages) that should not be executed.

---

### 26. What information is displayed by `ps -ef`?
`ps -ef` displays a full-format listing of **all** running processes on the system (`-e` selects every process, `-f` shows full-format output). The columns shown are:
- **`UID`:** User ID / username of the process owner.
- **`PID`:** Process ID (unique identifier for the process).
- **`PPID`:** Parent Process ID (the PID of the process that started it).
- **`C`:** CPU utilization factor.
- **`STIME`:** Start time (or date) when the process began.
- **`TTY`:** Controlling terminal associated with the process (`?` means no terminal).
- **`TIME`:** Cumulative CPU time used by the process.
- **`CMD`:** The command and arguments used to launch the process.

---

### 27. Why should `kill` be used carefully?
`kill` sends termination or control signals directly to running processes. It should be used carefully because:
- Terminating the **wrong PID** can crash critical system services, close your active shell/session, or make the system unstable.
- Forceful signals like **`kill -9` (`SIGKILL`)** stop a process immediately without allowing it to clean up, save data, or close files properly—which can lead to **data loss or file corruption**.
- Always verify the exact PID (using `ps` or `top`) before running `kill`.

---

### 28. What is a container, and how does it differ from a virtual machine?
A **container** is a lightweight, standalone package that bundles an application along with its dependencies, libraries, and configuration files so it runs consistently across different environments.

| Feature | Container | Virtual Machine (VM) |
| :--- | :--- | :--- |
| **OS Kernel** | Shares the host system's OS kernel | Includes its own full guest OS and kernel |
| **Isolation** | Process-level isolation | Hardware-level isolation via a hypervisor |
| **Size & Resources** | Lightweight (megabytes), low overhead | Heavy (gigabytes), higher CPU/RAM usage |
| **Startup Time** | Starts in seconds (or milliseconds) | Takes longer to boot (seconds to minutes) |

---

## Conclusion
In this practical, we practiced managing file access rights using both symbolic (`chmod u+x`) and numeric (`chmod 640`) modes, and verified them with `ls -l`. We also checked user and group details (`whoami`, `id`, `groups`), inspected running processes with `ps`, `ps -ef`, and `top`, and learned how to run, track, and safely terminate a background process (`sleep 300 &` and `kill`).

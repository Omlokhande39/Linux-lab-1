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

## Result
Successfully performed Linux file permission operations, checked user and group information, and managed system processes using basic Linux commands.

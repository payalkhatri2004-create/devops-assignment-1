NAME: Payal Alias Nandani
Roll no: 15506

## PART 1, Task 1
Problem 1: Siloed teams and blame culture. Developers and operations work separately with conflicting goals (speed vs. stability), leading to finger-pointing when releases fail. 
DevOps Fix: Shared ownership and blameless postmortems where both teams collaborate across the full lifecycle.

Problem 2: Large, infrequent batch deployments (every 3 months). Accumulating 3 months of code makes releases risky and debugging painful. 
DevOps Fix: CI/CD pipelines and automated testing to deploy small, frequent changes safely.


## PART 1, Task 2
Plan: GitHub Issues / Jira (free tier)
Code: Git / VS Code
Build: Maven / Docker / npm
Test: JUnit / Selenium / pytest
Release: GitHub Actions / Jenkins
Deploy: Docker / Ansible / Kubernetes
Operate: Linux (systemd) / Kubernetes
Monitor: Prometheus / Grafana / journalctl


## PART 1, Task 3

Culture: Hold a blameless 10-minute review after a broken push to fix the process instead of blaming a teammate.

Automation: Set up a GitHub Actions workflow to run unit tests automatically on every push.

Lean: Break the semester project into small, weekly Pull Requests instead of merging everything the night before the deadline.

Measurement: Track how many PRs fail automated tests and how long it takes to fix them.

Sharing: Document setup steps and troubleshooting tips in a shared README.md or tips/ folder in the repo.


## PART 1, Task 4

(a) DORA Metrics:
Speed (Throughput): Deployment Frequency and Lead Time for Changes.
Stability: Change Failure Rate and Mean Time to Restore (MTTR).

(b) Matching to the Three Ways:
Automated test failing a push within minutes → Feedback (The Second Way).
Blameless review after an outage → Continual Learning (The Third Way).
Releasing small changes every day instead of quarterly → Flow (The First Way).


## PART 2, Task 1
COMMANDS:
mkdir -p ~/assignment/linux/data/reports ~/assignment/linux/data/archive
ls -R ~/assignment/linux

OUTPUTS:
home/payalkhatri/assignment/linux:
data

/home/payalkhatri/assignment/linux/data:
archive  reports

/home/payalkhatri/assignment/linux/data/archive:

/home/payalkhatri/assignment/linux/data/reports:


EXPLANATION:
The mkdir -p command creates the entire nested directory path in one step, automatically creating any missing parent directories without returning an error if they already exist. Running ls -R ~/assignment/linux recursively lists all subdirectories to verify that both reports and archive were created inside data.


## PART 2, Task 2
COMMANDS:
cd ~/assignment/linux
touch report.txt run.sh
chmod 640 report.txt
chmod 754 run.sh
ls -l

OUTPUTS:
total 4
drwxrwxr-x 4 payalkhatri payalkhatri 4096 نومبر  28 17:23 data
-rw-r----- 1 payalkhatri payalkhatri    0 نومبر  28 17:29 report.txt
-rwxr-xr-- 1 payalkhatri payalkhatri    0 نومبر  28 17:29 run.sh

EXPLANATION:
eport.txt (640 / rw-r-----): Owner can read and write (6); Group can only read (4); Others have no permissions (0).

run.sh (754 / rwxr-xr--): Owner can read, write, and execute (7); Group can read and execute (5); Others can only read (4).
![Part 2 Task 2](screenshots/p2t2.png)


## PART 2, Task 3
COMMANDS:
grep "ERROR" server.log | wc -l
grep "WARN" server.log | wc -l
grep "ERROR" server.log | grep "disk"

OUTPUTS:
5
2
ERROR disk full
ERROR disk full
ERROR disk full

EXPLANATION:
printf creates server.log with the sample log entries. Piping grep "ERROR" server.log into wc -l counts the number of lines containing ERROR (5), and doing the same for WARN counts 2 lines. Chaining two grep commands with a pipe (grep "ERROR" server.log | grep "disk") filters the log to display only the 3 lines that contain both words.


## PART 2, Task 4
COMMANDS:
sleep 600 &
ps
kill 6996

sleep 600 &
ps
kill -9 7005

OUTPUTS:
[1] 6996
PID TTY          TIME CMD
   2077 pts/0    00:00:00 bash
   6996 pts/0    00:00:00 sleep
   6997 pts/0    00:00:00 ps

2] 7005
[1]   Terminated              sleep 600
<pre> PID TTY          TIME CMD
   2077 pts/0    00:00:00 bash
   7005 pts/0    00:00:00 sleep
   7006 pts/0    00:00:00 ps
</pre>
[2]+  Killed                  sleep 600


EXPLANATION:
Plain kill sends SIGTERM (15), which politely asks a process to clean up resources and exit gracefully; use it first for normal shutdowns. kill -9 sends SIGKILL (9), which immediately forces the kernel to terminate the process without cleanup; use it only when a process is frozen and ignores SIGTERM.


## PART 2, Task 5
COMMANDS:
whoami
groups
sudo apt update

OUTPUTS:
payalkhatri
payalkhatri sudo
[sudo] password for payalkhatri: 
Hit:1 http://security.ubuntu.com/ubuntu jammy-security InRelease               
Hit:2 http://us.archive.ubuntu.com/ubuntu jammy InRelease                      
Hit:3 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:4 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
659 packages can be upgraded. Run 'apt list --upgradable' to see them.


EXPLANATION:
Using sudo grants elevated privileges only for a single command, limiting the blast radius of accidental typos (like rm -rf) and keeping an audit trail, whereas staying logged in as root leaves the entire system vulnerable to mistakes or malicious scripts.


## PART 3, Task 1

COMMANDS:
git config user.name
git config user.email

OUTPUTS:
Payal Khatri
payalkhatri2004@gmail.com

EXPLANATION:
printf creates server.log with the sample log entries. Piping grep "ERROR" server.log into wc -l counts the number of lines containing ERROR (5), and doing the same for WARN counts 2 lines. Chaining two grep commands with a pipe (grep "ERROR" server.log | grep "disk") filters the log to display only the 3 lines that contain both words.


## PART 3, Task 2

COMMANDS:
git status


OUTPUTS:
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore
	README.md
	answers.md

nothing added to commit but untracked files present (use "git add" to track)


EXPLANATION:
printf creates server.log with the sample log entries. Piping grep "ERROR" server.log into wc -l counts the number of lines containing ERROR (5), and doing the same for WARN counts 2 lines. Chaining two grep commands with a pipe (grep "ERROR" server.log | grep "disk") filters the log to display only the 3 lines that contain both words.


## PART 3, Task 3
COMMANDS:
echo "# DevOps Assignment 1" >> README.md
git status
git add README.md
git status
git commit -m "Update README.md with title"
git status

OUTPUTS:
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   README.md

[main b09305c] Update README.md with title
 1 file changed, 1 insertion(+)

On branch main
nothing to commit, working tree clean

EXPLANATION:
After editing README.md (first git status): The change is in the working directory (modified, unstaged).

After git add README.md (second git status): The change is in the staging area (staged and ready to commit).

After git commit (third git status): The change is permanently saved in the repository (commit history), and the working tree is clean.



## PART 3, Task 4
COMMANDS:
git remote set-url origin git@github.com:payalkhatri2004-create/devops-assignment-1.git
git push -u origin main

git remote -v
git log --oneline

OUTPUTS:
Enumerating objects: 16, done.
Counting objects: 100% (16/16), done.
Delta compression using up to 4 threads
Compressing objects: 100% (13/13), done.
Writing objects: 100% (16/16), 136.37 KiB | 569.00 KiB/s, done.
Total 16 (delta 4), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (4/4), done.
To github.com:payalkhatri2004-create/devops-assignment-1.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.

origin	git@github.com:payalkhatri2004-create/devops-assignment-1.git (fetch)
origin	git@github.com:payalkhatri2004-create/devops-assignment-1.git (push)

b09305c (HEAD -> main, origin/main) Update README.md with title
9edbe7f Complete Part 2: Linux command line tasks and screenshots
31f0341 Complete Part 1: DevOps concepts
03f6389 Initial commit: add README, answers.md, and .gitignore


EXPLANATION:
git remote add origin connects the local repository to the empty GitHub repository over SSH. git push -u origin main uploads the main branch and sets it as the default upstream branch, while git remote -v and git log --oneline confirm the remote URL and commit history.


## PART 4, Task 1
COMMANDS:
git checkout -b add-notes
echo "First note" > notes.md
git add notes.md
git commit -m "Add notes.md"

echo "Second note" >> notes.md
git add notes.md
git commit -m "Update notes.md with second line"

git checkout main
git merge add-notes
git branch -d add-notes
git log --oneline --graph

OUTPUTS:
Switched to a new branch 'add-notes'
[add-notes f41685d] Add notes.md
 1 file changed, 1 insertion(+)
 create mode 100644 notes.md

 second line"
[add-notes d4a56a9] Update notes.md with second line
 1 file changed, 1 insertion(+)

Switched to branch 'main'
Your branch is up to date with 'origin/main'.

Updating fce6d49..d4a56a9
Fast-forward
 notes.md | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 notes.md
Deleted branch add-notes (was d4a56a9).

* d4a56a9 (HEAD -> main) Update notes.md with second line
* f41685d Add notes.md
* fce6d49 (origin/main) Complete Part 3: Git and GitHub setup
* b09305c Update README.md with title
* 9edbe7f Complete Part 2: Linux command line tasks and screenshots
* 31f0341 Complete Part 1: DevOps concepts
* 03f6389 Initial commit: add README, answers.md, and .gitignore

EXPLANATION:
Yes, it was a fast-forward merge because no new commits were made on main after add-notes was created, so Git simply moved the main pointer forward to match add-notes.


## PART 4, Task 2
COMMANDS:
echo "Hello from main" > greeting.txt
git add greeting.txt
git commit -m "Add greeting.txt"

git checkout -b branch-a
echo "Hello from A" > greeting.txt
git add greeting.txt
git commit -m "Change greeting to A"

git checkout main
git checkout -b branch-b
echo "Hello from B" > greeting.txt
git add greeting.txt
git commit -m "Change greeting to B"

git checkout main
git merge branch-a
git merge branch-b

cat greeting.txt

cat << 'EOF' > greeting.txt
Hello from A
Hello from B
EOF

git add greeting.txt
git commit -m "Resolve merge conflict in greeting.txt by keeping both greetings"

OUTPUTS:
<<<<<<< HEAD
Hello from A
=======
Hello from B
>>>>>>> branch-b


EXPLANATION:
<<<<<<< HEAD marks the start of the current branch's (main/A) version; ======= separates the two conflicting versions; >>>>>>> branch-b marks the end of the incoming branch's version. Git could not auto-resolve it because both branches modified the exact same line differently

## PART 4, Task 3
COMMANDS:
cd ~
git clone git@github.com:payalkhatri2004-create/<fork-name>.git partner-repo
cd ~/partner-repo
git checkout -b add-payal-tip
mkdir -p tips
cat << 'EOF' > tips/payal.md
1. Always run git pull before starting new work to avoid merge conflicts.
2. Automate repetitive server checks using Bash scripts and cron jobs.
3. Keep commits small and focused on one task at a time.
EOF
git add tips/payal.md
git commit -m "Add DevOps tips from Payal"
git push -u origin add-payal-tip
cd ~/devops-assignment-1
git pull

OUTPUTS:
Cloning into 'partner-repo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

Switched to a new branch 'add-payal-tip'

Committer: Payal khatri <payalkhatri@Payalkhatri.myguest.virtualbox.org>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 3 insertions(+)
 create mode 100644 tips/payal.md


#LINKS https://github.com/Anand1khatri/devops-assignment-1/pull/1, https://github.com/payalkhatri2004-create/devops-assignment-1/pull/2

EXPLANATION:
I forked my partner's repository, added tips/payal.md on a new branch add-payal-tip, and opened a Pull Request. I also reviewed my partner's Pull Request on my repository by leaving line-specific feedback comments, approving it, and merging it into main.


## PART 4, Task 4
COMMANDS:
cd ~/devops-assignment-1
git add answers.md
git commit -m "Complete Part 4 and add Part 6 notes placeholder. Closes #1"
git push

OUTPUTS:
main 57a2746] Complete Part 4 and add Part 6 notes placeholder. Closes #1
 1 file changed, 105 insertions(+), 1 deletion(-)

Enumerating objects: 23, done.
Counting objects: 100% (23/23), done.
Delta compression using up to 4 threads
Compressing objects: 100% (15/15), done.
Writing objects: 100% (21/21), 2.70 KiB | 120.00 KiB/s, done.
Total 21 (delta 8), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (8/8), completed with 1 local object.
To github.com:payalkhatri2004-create/devops-assignment-1.git
   fce6d49..57a2746  main -> main

Issue link:https://github.com/payalkhatri2004-create/devops-assignment-1/issues/1
EXPLANATION:
I created Issue #1 titled "Add Part 6 notes" with the documentation label on GitHub, then pushed a commit to main containing Closes #1 in the commit message, which automatically closed the issue and linked it to the commit.


## PART 5, Task 1
COMMANDS:
sudo apt install -y apache2
sudo systemctl status apache2 --no-pager
sudo systemctl stop apache2
sudo systemctl status apache2 --no-pager
sudo systemctl start apache2
sudo systemctl enable apache2
systemctl is-enabled apache2
sudo journalctl -u apache2 --since today --no-pager


OUTPUTS:
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
apache2 is already the newest version (2.4.52-1ubuntu4.28).
The following package was automatically installed and is no longer required:
  systemd-hwe-hwdb
Use 'sudo apt autoremove' to remove it.
0 upgraded, 0 newly installed, 0 to remove and 659 not upgraded.

 apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2026-11-29 14:56:03 PKT; 2min 22s ago
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 10619 (apache2)
      Tasks: 55 (limit: 9442)
     Memory: 5.3M
        CPU: 230ms
     CGroup: /system.slice/apache2.service
             ├─10619 /usr/sbin/apache2 -k start
             ├─10620 /usr/sbin/apache2 -k start
             └─10621 /usr/sbin/apache2 -k start

نومبر 29 14:56:03 Payalkhatri systemd[1]: Starting The Apache HTTP Server...
نومبر 29 14:56:03 Payalkhatri systemd[1]: Started The Apache HTTP Server.
Hint: Some lines were ellipsized, use -l to show in full.


○ apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
     Active: inactive (dead) since Sun 2026-11-29 14:58:43 PKT; 8s ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 11321 ExecStop=/usr/sbin/apachectl graceful-stop (code=exited, status=0/SUCCESS)
   Main PID: 10619 (code=exited, status=0/SUCCESS)
        CPU: 342ms

نومبر 29 14:56:03 Payalkhatri systemd[1]: Starting The Apache HTTP Server...
نومبر 29 14:56:03 Payalkhatri systemd[1]: Started The Apache HTTP Server.
نومبر 29 14:58:43 Payalkhatri systemd[1]: Stopping The Apache HTTP Server...
نومبر 29 14:58:43 Payalkhatri systemd[1]: apache2.service: Deactivated su…ly.
نومبر 29 14:58:43 Payalkhatri systemd[1]: Stopped The Apache HTTP Server.
Hint: Some lines were ellipsized, use -l to show in full.


EXPLANATION:
systemctl start launches a service immediately for the current session only. systemctl enable configures the service to start automatically every time the system boots, without necessarily starting it right now.


## PART 5, Task 2
COMMANDS:
export APP_ENV=staging
echo $APP_ENV
printenv APP_ENV

OUTPUTS:
staging
staging


EXPLANATION:
The variable is empty in the new terminal because export only makes it available to the current shell session and its child processes. To make it permanent across all new terminals, add export APP_ENV=staging to ~/.bashrc.

## PART 5, Task 3
COMMANDS:
hostname -I
ls -l ~/.ssh/
ssh-copy-id $USER@localhost
ssh $USER@localhost
exit
echo "Hello from Anand" > ~/hello-from-anand.txt
scp ~/hello-from-anand.txt $USER@localhost:~/copied-hello-from-anand.txt
cat ~/.ssh/authorized_keys

OUTPUTS:
10.0.2.15 

total 16
-rw------- 1 payalkhatri payalkhatri 419 نومبر  28 16:20 id_ed25519
-rw-r--r-- 1 payalkhatri payalkhatri 107 نومبر  28 16:20 id_ed25519.pub
-rw------- 1 payalkhatri payalkhatri 978 نومبر  28 16:27 known_hosts
-rw-r--r-- 1 payalkhatri payalkhatri 142 نومبر  28 16:24 known_hosts.old

he authenticity of host 'localhost (127.0.0.1)' can't be established.
ED25519 key fingerprint is SHA256:Rl1wnFF9bLNe5dPhv+dJ8tUTFSFk+P6u9LcJQY59yyE.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
payalkhatri@localhost's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'payalkhatri@localhost'"
and check to make sure that only the key(s) you wanted were added.

Welcome to Ubuntu 22.04.1 LTS (GNU/Linux 6.8.0-149-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

670 updates can be applied immediately.
527 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

New release '24.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

Last login: Sat Nov 28 02:25:52 2026

logout
Connection to localhost closed.

hello-from-payal.txt                            100%   17     2.7KB/s   00:00    
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDXwluFLT00LQKWEfoPSKFZHUIlUZ3UycItO8R/NCAQK payalkhatri2004@gmail.com

EXPLANATION:
The private key (~/.ssh/id_ed25519) must always stay secret. If it is shared or leaked, anyone possessing it can log into any server where your corresponding public key is authorized without needing a password.


## PART 6, Task 1
COMMANDS:
cat << 'EOF' > ~/devops-assignment-1/scripts/sys_report.sh
#!/bin/bash
HOST=$(hostname)
TODAY=$(date +%Y-%m-%d)

echo "Hostname: $HOST"
echo "Date: $TODAY"
echo "Current User: $USER"
echo "Disk Usage of /:"
df -h /
EOF

chmod +x ~/devops-assignment-1/scripts/sys_report.sh
~/devops-assignment-1/scripts/sys_report.sh

OUTPUTS:
Hostname: Payalkhatri
Date: 2026-11-29
Current User: payalkhatri
Disk Usage of /:
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda3       102G   12G   85G  13% /


EXPLANATION:
The script uses command substitution $(...) to store the system hostname and current date (YYYY-MM-DD) in variables, prints them alongside $USER, and displays root filesystem disk usage in human-readable form using df -h /.


## PART 6, Task 2
COMMANDS:
cat << 'EOF' > ~/devops-assignment-1/scripts/backup_linux.sh
#!/bin/bash
SRC="$HOME/assignment/linux"
BACKUP_DIR="$HOME/assignment/backups"
TIMESTAMP=$(date +%Y-%m-%d-%H%M)

if [ ! -d "$SRC" ]; then
    echo "Error: Source folder $SRC does not exist." >&2
    exit 1
fi

mkdir -p "$BACKUP_DIR"
ARCHIVE="$BACKUP_DIR/linux-$TIMESTAMP.tar.gz"
tar -czf "$ARCHIVE" -C "$HOME/assignment" linux
echo "Backup created: $ARCHIVE"
EOF

chmod +x ~/devops-assignment-1/scripts/backup_linux.sh

# Case 1: Normal run
~/devops-assignment-1/scripts/backup_linux.sh
echo $?
tar -tzf ~/assignment/backups/linux-*.tar.gz

# Case 2: Missing source folder
mv ~/assignment/linux ~/assignment/linux_temp
~/devops-assignment-1/scripts/backup_linux.sh
echo $?

# Restore the folder
mv ~/assignment/linux_temp ~/assignment/linux

OUTPUTS:
Backup created: /home/payalkhatri/assignment/backups/linux-2026-11-29-1531.tar.gz
0

linux/
linux/run.sh
linux/report.txt
linux/data/
linux/data/reports/
linux/data/archive/
linux/server.log

Error: Source folder /home/payalkhatri/assignment/linux does not exist.
1


EXPLANATION:
When ~/assignment/linux exists, the script creates ~/assignment/backups if missing, compresses the folder into a timestamped .tar.gz archive, and exits with code 0. When the source folder is missing, it prints an error message to standard error and exits with code 1, as confirmed by echo $?.


## PART 6, Task 3
COMMANDS:
cat << 'EOF' > ~/devops-assignment-1/scripts/site_check.sh
#!/bin/bash
CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost)

if [ "$CODE" -eq 200 ]; then
    echo "OK"
    exit 0
else
    echo "FAIL ($CODE)"
    exit 1
fi
EOF

chmod +x ~/devops-assignment-1/scripts/site_check.sh

sudo systemctl start apache2
~/devops-assignment-1/scripts/site_check.sh
echo $?

sudo systemctl stop apache2
~/devops-assignment-1/scripts/site_check.sh
echo $?

OUTPUTS:
OK
0
FAIL (000)
1
EXPLANATION:
curl -s -o /dev/null -w "%{http_code}" silently discards the webpage body and returns only the HTTP status code. With apache2 running, it receives 200, prints OK, and exits with 0; with apache2 stopped, it receives 000, prints FAIL (000), and exits with 1.


## PART 6, Task 4
COMMANDS:
systemctl status cron          
crontab -e
crontab -l
tail ~/assignment/cron.log

OUTPUTS:
# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').
# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command

*/2 * * * * /home/payalkhatri/devops-assignment-1/scripts/site_check.sh >> /home/payalkhatri/assignment/cron.log 2>&1

OK

EXPLANATION:
The cron entry */2 * * * * /home/payalkhatri/devops-assignment-1/scripts/site_check.sh >> /home/payalkhatri/assignment/cron.log 2>&1 runs site_check.sh every 2 minutes using absolute paths and appends both standard output and errors to cron.log.

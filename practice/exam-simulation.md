# LFCS Mock Exam Simulations

## How to Use These Mock Exams

1. **Set a timer for 2 hours** before starting
2. **Read every task fully** before attempting it — details matter
3. **Work on a real Linux VM** — this is a hands-on exam
4. **Do not look at notes or curriculum files** during simulation
5. After 2 hours: stop, even if incomplete
6. **Debrief** using the scoring rubric below

**Scoring**: Each task is worth equal points. Target: complete 60%+ successfully to be on track for passing.

---

## Mock Exam 1

**Estimated time**: 2 hours | **Tasks**: 18

---

### Task 1 — File Search
Find all regular files under `/usr/share/doc` that are larger than 100KB. Save a list of their full paths (one per line) to `/root/large-docs.txt`. The list should be sorted alphabetically.

**Success criteria**: File exists, contains absolute paths, sorted, all are >100KB.

---

### Task 2 — Text Processing
The file `/etc/passwd` contains all user accounts. Create a report at `/root/bash-users.txt` containing only the usernames of users whose login shell is `/bin/bash`, one per line, sorted alphabetically.

**Success criteria**: Only usernames, only /bin/bash users, sorted.

---

### Task 3 — File Permissions
A directory `/opt/shared` must be configured so that:
- The group `staff` owns the directory
- All users in the `staff` group can read, write, and execute in the directory
- Files created in the directory automatically inherit the `staff` group
- Users cannot delete each other's files (only their own)
- Others have no access

Create the group `staff` if it doesn't exist. Create the directory and configure it appropriately.

**Success criteria**: `ls -la /opt/` shows correct permissions and setgid+sticky bits on `/opt/shared`.

---

### Task 4 — User Management
Create a user account with the following specifications:
- Username: `sysop`
- UID: `1888`
- Primary group: `sysop` (create the group with GID `1888` if needed)
- Secondary groups: `wheel`
- Home directory: `/home/sysop` (must be created)
- Shell: `/bin/bash`
- Password expires in 90 days
- User must change password on first login

**Success criteria**: `id sysop`, `chage -l sysop` shows correct configuration.

---

### Task 5 — sudo Access
Configure sudo so that user `sysop` can run the following commands as root WITHOUT a password prompt:
- `systemctl restart sshd`
- `systemctl status sshd`
- `journalctl -u sshd`

No other commands should be allowed.

**Success criteria**: `sudo -l -U sysop` shows the allowed commands. Test by running each as sysop.

---

### Task 6 — Archive and Transfer
Create a compressed tar archive of the directory `/etc/ssh` (including all its contents). Save the archive to `/root/ssh-backup.tar.gz`. Then verify the archive is valid by listing its contents.

**Success criteria**: Archive exists, gzip compressed, contains the SSH config files.

---

### Task 7 — systemd Service
Create a systemd service called `heartbeat` that:
- Runs the command `/bin/bash -c 'echo "$(date): alive" >> /var/log/heartbeat.log'`
- Runs as root
- Is a oneshot service

Then create a systemd timer `heartbeat.timer` that:
- Triggers `heartbeat.service` every 2 minutes
- Persists missed runs (`Persistent=true`)

Enable and start the timer. Verify the log file is being created.

**Success criteria**: `systemctl list-timers | grep heartbeat`, log file exists and updates.

---

### Task 8 — Boot Configuration
Configure the system so that:
- The GRUB menu displays for 8 seconds on boot
- The kernel boot parameter `systemd.log_level=notice` is added to all boot entries
- These changes are persistent

**Success criteria**: After reboot, `cat /proc/cmdline` contains the parameter.

---

### Task 9 — Process Management
1. Start the command `yes > /dev/null` in the background
2. Find its PID using `pgrep`
3. Change its scheduling priority to nice value `12`
4. Verify the new priority
5. Send it a SIGTERM to stop it cleanly

**Success criteria**: Process exists with correct nice value, is cleanly terminated.

---

### Task 10 — Disk Partitioning and Filesystem
On the secondary disk (find it with `lsblk`):
1. Create a GPT partition table
2. Create one partition using all available space
3. Format it as XFS with the label `EXAMDATA`
4. Mount it at `/examdata`
5. Make the mount persistent using the partition's UUID in `/etc/fstab`

**Success criteria**: Filesystem is XFS with correct label, mounted, persists after reboot.

---

### Task 11 — LVM
Using the third disk (check with `lsblk`):
1. Create a physical volume
2. Create a volume group named `vg_exam`
3. Create a logical volume named `lv_data` using 4GB
4. Create a logical volume named `lv_swap` using 1GB
5. Format `lv_data` as ext4 and mount at `/examlvm`
6. Format `lv_swap` as swap and activate it
7. Make both persistent

**Success criteria**: `lvs`, `swapon --show`, `df -h /examlvm` all show correct state.

---

### Task 12 — NFS Server
Configure an NFS server:
1. Create directory `/exports/reports`
2. Create a test file `/exports/reports/readme.txt` with content "NFS share working"
3. Export the directory to the network `127.0.0.0/8` with read-write access
4. Start and enable the NFS server
5. Mount the export on `/mnt/reports` on the same machine

**Success criteria**: `cat /mnt/reports/readme.txt` shows the content. `showmount -e localhost` lists the export.

---

### Task 13 — SSH Hardening
Configure the SSH server:
1. Disable root login via SSH
2. Disable password authentication (keep pubkey authentication)
3. Change the SSH port to `2222`
4. Set `MaxAuthTries` to `3`
5. Restart SSH and verify it's listening on the new port

**Important**: Generate an SSH key for your current user and add it to `authorized_keys` BEFORE disabling password auth, or you'll lock yourself out.

**Success criteria**: `ss -tulpn | grep 2222`, `ssh -p 2222 user@localhost` works with key.

---

### Task 14 — Apache Web Server
1. Install and start Apache
2. Create a virtual host for `exam.local` serving content from `/var/www/exam`
3. Create an `index.html` in that directory containing "LFCS Exam Site"
4. Add `exam.local` to `/etc/hosts` pointing to `127.0.0.1`
5. Open port 80 in the firewall
6. Verify the site is accessible

**Success criteria**: `curl http://exam.local` returns "LFCS Exam Site".

---

### Task 15 — Custom systemd Service
Create a custom systemd service:
1. Create script `/opt/netcheck.sh` that pings `8.8.8.8` once and writes "OK: $(date)" or "FAIL: $(date)" to `/var/log/netcheck.log`
2. Create a service `netcheck` that runs this script as user `nobody`
3. The service should restart on failure with a 10-second delay
4. Enable and start the service

**Success criteria**: `systemctl status netcheck`, log file exists with content.

---

### Task 16 — Firewall Rules
Configure firewalld:
1. Allow HTTP and HTTPS traffic permanently
2. Allow traffic from the subnet `192.168.100.0/24` to all services (add to trusted zone)
3. Block traffic from IP `10.10.10.99` permanently (add to drop zone as source)
4. Open port `8080/tcp` permanently in the default zone
5. Reload the firewall and verify all rules are present

**Success criteria**: `firewall-cmd --list-all` and `firewall-cmd --zone=trusted --list-all` show expected rules.

---

### Task 17 — Scheduled Tasks
1. Create a cron job for root that runs `/opt/backup.sh` every Sunday at 11:30pm
2. Create a system cron file `/etc/cron.d/sysaudit` that runs `/opt/sysaudit.sh` as user `alice` every 6 hours
3. Schedule a one-time job using `at` to run `logger "exam test"` in 3 minutes

**Success criteria**: `crontab -l` for root, `cat /etc/cron.d/sysaudit`, `atq`.

---

### Task 18 — Disk Quotas
1. Ensure `/home` has quota support enabled (with `usrquota,grpquota` in fstab, remounted)
2. Run the quota initialization commands
3. Set quotas for user `alice`:
   - Block soft limit: 200MB
   - Block hard limit: 250MB
4. Set a grace period of 5 days for user quotas on `/home`
5. Verify alice's quota is set correctly

**Success criteria**: `repquota /home` shows alice's limits. `quota -u alice` shows limits.

---

## Mock Exam 1 — Scoring Rubric

After completing (or when time runs out), verify each task:

| Task | Topic | Points | Done? | Notes |
|---|---|---|---|---|
| 1 | File search | 1 | | |
| 2 | Text processing | 1 | | |
| 3 | Permissions | 1 | | |
| 4 | User management | 1 | | |
| 5 | sudo | 1 | | |
| 6 | Archive | 1 | | |
| 7 | systemd timer | 1 | | |
| 8 | Boot/GRUB | 1 | | |
| 9 | Process management | 1 | | |
| 10 | Partitioning + XFS | 1 | | |
| 11 | LVM | 1 | | |
| 12 | NFS server | 1 | | |
| 13 | SSH hardening | 1 | | |
| 14 | Apache vhost | 1 | | |
| 15 | Custom service | 1 | | |
| 16 | Firewall | 1 | | |
| 17 | Scheduling | 1 | | |
| 18 | Quotas | 1 | | |
| **Total** | | **18** | | |

**Score needed to pass**: 12/18 (66%)

---

## Mock Exam 1 Debrief Checklist

After scoring, for each failed task:
- [ ] Can you explain why it failed?
- [ ] Was it a knowledge gap or a time issue?
- [ ] Did you forget the "persistence" step (reboot verification)?
- [ ] Was it a syntax error you should have caught?
- [ ] What domain does this fall under? Update `teaching/learning-path.md` with your weak areas.

---

## Mock Exam 2

**Estimated time**: 2 hours | **Tasks**: 16

(Attempt after completing Mock Exam 1 and doing targeted review)

---

### Task 1 — Script Writing
Write a script `/usr/local/bin/disk-report.sh` that:
- Prints a report of all mounted filesystems with >80% disk usage
- Format: `ALERT: /mountpoint is XX% full`
- Returns exit code 1 if any filesystem is over 80%, 0 otherwise

---

### Task 2 — Log Analysis
Using `journalctl` and text processing tools:
1. Find all kernel (k-level) messages from the current boot that contain "error" (case-insensitive)
2. Save them to `/root/kernel-errors.txt`
3. Count the total number of such messages and save just the count to `/root/kernel-error-count.txt`

---

### Task 3 — Advanced Permissions
1. Create directory `/collab` with the following ACL setup:
   - Owner: `root`, readable by others
   - User `alice`: read + write
   - User `bob`: read only
   - Group `devs`: read + write
2. Configure default ACLs so new files inherit these permissions

---

### Task 4 — Service Recovery
The `sshd` service is masked. Unmask it, start it, enable it to start at boot, and verify it's running and will start after reboot.

*Setup*: Run `systemctl mask sshd` before starting this task.

---

### Task 5 — GRUB Recovery
(Take a snapshot first!)
1. Boot into emergency target by editing the GRUB entry at boot time (one-time, don't persist this)
2. In emergency mode, change the root password to `R3c0v3red!`
3. Reboot normally and verify the new password works

---

### Task 6 — LVM Expansion
An existing LV at `/dev/vg_exam/lv_data` is almost full. A new disk has been added:
1. Create a PV on the new disk
2. Extend `vg_exam` with the new PV
3. Extend `lv_data` by 3GB
4. Expand the filesystem online (no unmounting)

---

### Task 7 — LUKS Encryption
1. Create an encrypted partition using LUKS with passphrase `Exam2024!`
2. Open it and create an ext4 filesystem inside
3. Mount it at `/secure`
4. Add a keyfile for automatic unlock at `/root/securedisk.key`
5. Configure for automatic mount at boot via `/etc/crypttab` and `/etc/fstab`

---

### Task 8 — DNS Configuration
Configure a caching-only DNS server using BIND:
1. Configure named to listen on localhost only
2. Allow recursive queries from localhost
3. Forward all unresolved queries to `1.1.1.1` and `8.8.8.8`
4. Start and enable named
5. Test: `dig @127.0.0.1 google.com` should return results

---

### Task 9 — NFS Client Automount
An NFS server at `192.168.56.20` is exporting `/data/shared`. Configure the client:
1. Mount it at `/mnt/remote` with options: read-write, wait for network (`_netdev`)
2. Make it persistent in `/etc/fstab`
3. Verify it's accessible

*(Use localhost NFS from Lab 5.2 if the remote server isn't available)*

---

### Task 10 — Apache with SSL
1. Install Apache and the SSL module
2. Generate a self-signed SSL certificate for `secure.local`
3. Configure a virtual host for `secure.local` that serves HTTPS on port 443
4. Redirect HTTP on port 80 to HTTPS
5. Open ports 80 and 443 in firewall

---

### Task 11 — MariaDB
1. Install and start MariaDB
2. Create a database `appdb`
3. Create a user `appuser` with password `AppPass123!` who can connect from localhost
4. Grant `appuser` full access to `appdb` only
5. Verify: connect as appuser and create a table

---

### Task 12 — User Automation Script
Write a script `/usr/local/bin/user-setup.sh` that takes a username as argument and:
1. Creates the user with a home directory
2. Creates a group with the same name
3. Adds the user to the `wheel` group
4. Sets the password to `TempPass123!` (via `chpasswd`)
5. Requires password change on first login

---

### Task 13 — Network Bonding (or Alias)
Create a network interface alias (secondary IP) on your primary interface:
- Add IP `192.168.56.200/24` as a secondary address
- Make it persistent
- Verify both IPs are active simultaneously

---

### Task 14 — Process Scheduling
1. Write a systemd timer that runs the command `sync && echo 3 > /proc/sys/vm/drop_caches` (clear page cache) every hour
2. Create it as a proper service + timer pair
3. Verify with `systemctl list-timers`

---

### Task 15 — Security: SELinux (or AppArmor)
1. Check the current SELinux/AppArmor mode
2. A file `/var/www/html/upload` needs to be writable by the web server
3. Set the correct SELinux context to allow this
4. Verify the web server can write to the directory
5. Make the context change persistent

---

### Task 16 — Disk Quota with Groups
1. Enable group quotas on `/home` (add `grpquota` option)
2. Set a group quota for group `developers`:
   - Block soft limit: 500MB
   - Block hard limit: 600MB
3. Grace period: 7 days
4. Verify with `repquota -g /home`

---

## Mock Exam 3 — Rapid Fire

**Time**: 90 minutes | **Tasks**: 20 shorter tasks
(All tasks are scoped to be completable in ~4-5 minutes each)

1. Find all SUID files in `/usr/bin` and save paths to `/root/suid-files.txt`
2. Create user `exam1` with shell `/sbin/nologin` and no home directory
3. Write a one-liner that shows the 5 largest files under `/var`, sorted by size
4. Enable the `firewalld` service and open port `9000/tcp` permanently
5. Create a cron job for root: run `/opt/sync.sh` every 15 minutes
6. Create an ext4 filesystem on `/dev/sdb1` and mount it at `/mnt/disk1`
7. Create a swap partition on `/dev/sdb2` and activate it persistently
8. Write a systemd unit file that runs `nginx` and restarts on failure (do not install nginx)
9. Set the default runlevel/target to `multi-user.target`
10. Create a group `ops` and add users `alice` and `bob` to it (create users if needed)
11. Configure sudo so the `ops` group can run `/sbin/reboot` with no password
12. Create a compressed tar archive of `/var/log` (only `.log` files) to `/root/logs.tar.gz`
13. Add a static route: route `10.20.0.0/16` via gateway `192.168.1.254` persistently
14. Create a hard link of `/etc/hosts` at `/root/hosts.hardlink`; verify same inode
15. Use `find` and `xargs` to change permissions of all `.sh` files under `/opt` to `755`
16. Configure logrotate to rotate `/var/log/myapp.log` weekly, keeping 4 rotations, and compress
17. Create a 2GB LVM logical volume called `lv_temp` in volume group `vg_exam`
18. Use `at` to run `wall "Server rebooting in 5 minutes"` 1 minute from now
19. Set the system hostname to `lfcs-exam.local` persistently
20. Configure NTP/Chrony: add `pool.ntp.org` as a time source and verify synchronization

---

## General Debrief Template

After each mock exam, answer:

**Time management**:
- How many tasks did you complete?
- Which tasks took longest? Why?
- What would you skip and come back to?

**Knowledge gaps** (tasks you couldn't complete):
- List the topics
- Which curriculum file covers each one?
- Schedule targeted practice this week

**Persistence failures** (tasks that worked but didn't survive reboot):
- This is the most common failure mode
- Review the temporary vs persistent table in `teaching/methodology.md`

**Speed improvements needed**:
- Vim navigation slowdowns?
- Forgetting command syntax?
- Unsure which config file to edit?

**Score trend** (track across all 3 mocks):
- Mock 1: ___/18 = ___%
- Mock 2: ___/16 = ___%
- Mock 3: ___/20 = ___%
- Target: 66%+ on each

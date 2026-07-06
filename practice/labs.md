# LFCS Lab Exercises

All labs are written in exam-style: a task description, success criteria, and verification commands. Work through them on a real Linux VM.

**Setup recommendation**: VirtualBox or VMware with:
- 1 VM with 2 extra blank disks (for storage labs)
- CentOS/RHEL 8/9 or Ubuntu 22.04
- Take a snapshot before destructive labs
- NAT + Host-Only network adapters

---

## Domain 1: Essential Commands Labs

### Lab 1.1 — File Operations and Find

**Task**: Without using a GUI:
1. Find all files under `/etc` that are larger than 5KB and were modified in the last 30 days
2. Copy the results list (just filenames, one per line) to `/tmp/recent-configs.txt`
3. Count how many files matched

**Verification**:
```bash
wc -l /tmp/recent-configs.txt    # confirms count
cat /tmp/recent-configs.txt | head -5   # spot check
```

**Hint path**: `find /etc -type f -size +5k -mtime -30`

---

### Lab 1.2 — Text Processing Pipeline

**Task**:
1. Extract all unique usernames (field 1, `:` delimiter) from `/etc/passwd` that have `/bin/bash` or `/bin/sh` as their shell (field 7)
2. Sort them alphabetically
3. Save to `/tmp/shell-users.txt`

**Verification**:
```bash
cat /tmp/shell-users.txt
grep -c "" /tmp/shell-users.txt   # count lines
```

---

### Lab 1.3 — Permissions

**Task**:
1. Create a directory `/shared/team`
2. Create a group `teamgroup`
3. Set the directory so: the `teamgroup` group owns it, new files created inside automatically get the group ownership of `teamgroup`, and only the file owner (or root) can delete files — other group members can't delete each other's files

**Verification**:
```bash
ls -la /shared/
stat /shared/team
# Should show: group=teamgroup, setgid bit set (s in group execute), sticky bit set
```

---

### Lab 1.4 — ACLs

**Task**:
1. Create `/project/data` directory owned by root
2. Create user `alice` and user `bob`
3. Give `alice` read+write access to `/project/data` using ACLs (not by changing standard permissions)
4. Give `bob` read-only access using ACLs
5. All others should have no access

**Verification**:
```bash
getfacl /project/data
su -s /bin/bash - alice -c "touch /project/data/test"  # should succeed
su -s /bin/bash - bob -c "cat /project/data/test"       # should succeed
su -s /bin/bash - bob -c "touch /project/data/bobfile"  # should fail
```

---

### Lab 1.5 — Shell Scripting

**Task**: Write a script `/usr/local/bin/check-services.sh` that:
1. Takes a list of service names as arguments
2. For each service: checks if it's running, prints "[running]" or "[stopped]"
3. If a service is stopped, starts it and prints "[started]"
4. Returns exit code 1 if any service was stopped (0 if all were already running)

**Verification**:
```bash
chmod +x /usr/local/bin/check-services.sh
/usr/local/bin/check-services.sh sshd cron
echo $?
```

---

## Domain 2: Operation of Running Systems Labs

### Lab 2.1 — systemd Service Creation

**Task**:
1. Create a script `/opt/monitor.sh` that appends the current date and load average to `/var/log/sysmonitor.log`
2. Create a systemd service `sysmonitor` that runs this script
3. Create a systemd timer that runs the service every 5 minutes
4. Enable and start the timer
5. Verify it runs

**Verification**:
```bash
systemctl status sysmonitor.timer
systemctl list-timers | grep sysmonitor
sleep 30 && cat /var/log/sysmonitor.log    # wait and check
journalctl -u sysmonitor -n 10
```

---

### Lab 2.2 — Boot Recovery

**Task**: (Take a VM snapshot first!)
1. Find the GRUB configuration file
2. Set the GRUB timeout to 10 seconds (persistently)
3. Add kernel parameter `net.ifnames=0` to all boot entries (persistently)
4. Reboot and verify the parameter was applied

**Verification**:
```bash
cat /proc/cmdline    # after reboot: should contain net.ifnames=0
grep GRUB_TIMEOUT /etc/default/grub
```

---

### Lab 2.3 — Process and Log Analysis

**Task**:
1. Start a process in the background with low priority (nice value 15): `dd if=/dev/zero of=/dev/null`
2. Find its PID using only `pgrep`
3. Change its nice value to 5 without stopping it
4. Use journalctl to find all SSH authentication events from the last hour
5. Save the SSH auth events to `/tmp/ssh-auth.log`

**Verification**:
```bash
ps -o pid,ni,comm $(pgrep dd)    # check nice value is 5
wc -l /tmp/ssh-auth.log
```

---

### Lab 2.4 — Scheduling

**Task**:
1. Create a cron job for user `alice` that runs `/opt/cleanup.sh` every day at 2:30am
2. Create a system-wide cron job (in `/etc/cron.d/`) that runs `/opt/report.sh` every Monday at 8am
3. Schedule a one-time `at` job to run `echo "test" >> /tmp/at-test.log` 2 minutes from now
4. Verify the at job is queued

**Verification**:
```bash
crontab -l -u alice      # verify alice's cron
cat /etc/cron.d/report   # verify system cron
atq                      # verify at job is queued
sleep 150 && cat /tmp/at-test.log  # verify at job ran
```

---

## Domain 3: User and Group Management Labs

### Lab 3.1 — User and Group Setup

**Task**:
1. Create a group `developers` with GID 2000
2. Create users `alice` (UID 1500, shell `/bin/bash`) and `bob` (UID 1501, shell `/bin/bash`)
3. Add both to the `developers` group as supplementary group (don't change primary group)
4. Set alice's password to expire in 60 days with 7-day warning
5. Lock bob's account
6. Verify alice can log in but bob cannot

**Verification**:
```bash
id alice                    # should show developers group
id bob                      # should show developers group
chage -l alice              # check password policy
passwd -S bob               # should show locked status
su - bob                    # should fail: account locked
```

---

### Lab 3.2 — sudo Configuration

**Task**:
1. Create user `webadmin`
2. Allow `webadmin` to run `systemctl restart httpd` and `systemctl status httpd` as root WITHOUT a password
3. Allow `webadmin` to run `tail` on any file under `/var/log/` as root
4. Test each permission

**Verification**:
```bash
sudo -l -U webadmin         # list webadmin's permissions
su - webadmin -c "sudo systemctl status httpd"   # should work without password
su - webadmin -c "sudo systemctl restart sshd"   # should be denied
su - webadmin -c "sudo tail /var/log/messages"   # should work
```

---

## Domain 4: Networking Labs

### Lab 4.1 — Static IP Configuration

**Task**:
1. Configure a static IP on your secondary network interface: `192.168.56.10/24` with gateway `192.168.56.1`
2. The configuration must persist across reboots
3. Set DNS servers to `1.1.1.1` and `8.8.8.8`
4. Verify the IP is set before AND after a reboot

**Verification**:
```bash
ip addr show                 # check IP is assigned
ip route show                # check routing table
ping -c 2 192.168.56.1      # ping gateway (should work)
reboot
# After reboot:
ip addr show                 # verify IP persisted
```

---

### Lab 4.2 — Firewall Configuration

**Task**:
1. Install and start a web server (nginx or apache)
2. Open ports 80 and 443 in the firewall permanently
3. Block all traffic from `10.0.0.5` permanently
4. Verify web server is accessible from another host
5. Verify access from `10.0.0.5` is blocked
6. Verify configuration persists after `firewall-cmd --reload`

**Verification**:
```bash
firewall-cmd --list-all        # confirm rules
firewall-cmd --reload          # reload
firewall-cmd --list-all        # confirm still there after reload
curl http://localhost           # local test
```

---

### Lab 4.3 — SSH Key Authentication

**Task**:
1. Generate an ED25519 SSH key pair for your current user
2. Configure SSH key authentication for user `alice` on localhost
3. Verify you can SSH to `alice@localhost` without a password
4. Disable password authentication in sshd_config
5. Verify password login is rejected

**Verification**:
```bash
ssh alice@localhost           # should succeed without password prompt
ssh -o PreferredAuthentications=password alice@localhost  # should be rejected
```

---

## Domain 5: Service Configuration Labs

### Lab 5.1 — Apache Virtual Host

**Task**:
1. Install Apache
2. Create directory `/var/www/site1` with an `index.html` containing "Site 1"
3. Create directory `/var/www/site2` with an `index.html` containing "Site 2"
4. Configure Apache to serve `site1.local` from `/var/www/site1`
5. Configure Apache to serve `site2.local` from `/var/www/site2`
6. Add both hostnames to `/etc/hosts` pointing to `127.0.0.1`
7. Verify both sites serve the correct content

**Verification**:
```bash
apachectl configtest
curl http://site1.local    # should return "Site 1"
curl http://site2.local    # should return "Site 2"
```

---

### Lab 5.2 — NFS Server and Client

**Task**:
1. Create directory `/exports/data` with a test file inside
2. Configure NFS to export it to `127.0.0.0/8` with read-write access
3. Mount it on `/mnt/nfs` on the same machine (localhost NFS)
4. Verify you can create files in the mount
5. Make the mount persistent in `/etc/fstab`

**Verification**:
```bash
showmount -e localhost
mount | grep nfs
touch /mnt/nfs/testfile        # should succeed
ls /exports/data/              # testfile should appear here too (same data)
# Reboot and verify mount persists
```

---

### Lab 5.3 — Custom systemd Service

**Task**:
1. Create a Python HTTP server script at `/opt/webapi/server.py` (or use `python3 -m http.server 8080`)
2. Create user `webapi` for the service to run as
3. Create systemd unit file `/etc/systemd/system/webapi.service`
4. The service must:
   - Run as user `webapi`
   - Start after network.target
   - Restart automatically if it crashes
   - Log to journald
5. Enable and start the service
6. Verify it restarts after `kill -9 <PID>`

**Verification**:
```bash
systemctl status webapi
curl http://localhost:8080
PID=$(pgrep -f "http.server"); kill -9 $PID
sleep 5
systemctl status webapi      # should be active (restarted)
curl http://localhost:8080   # should still work
```

---

## Domain 6: Storage Management Labs

### Lab 6.1 — Partition and Mount

**Task**: Using your secondary disk (`/dev/sdb` or similar — check with `lsblk`):
1. Create two partitions: 5GB and 3GB
2. Format the 5GB partition as ext4 with label "DATA"
3. Format the 3GB partition as XFS with label "BACKUP"
4. Mount DATA at `/data` and BACKUP at `/backup`
5. Make both mounts persistent in `/etc/fstab` using UUID
6. Verify mounts survive a reboot

**Verification**:
```bash
lsblk -f
df -h | grep -E "data|backup"
reboot
# After reboot:
df -h | grep -E "data|backup"     # both should be mounted
```

---

### Lab 6.2 — LVM

**Task**: Using your third disk (`/dev/sdc`):
1. Create a physical volume from the entire disk
2. Create a volume group `vg_lab`
3. Create a 3GB logical volume `lv_app`
4. Format with ext4 and mount at `/app`
5. Make it persistent
6. Extend the logical volume by 2GB
7. Extend the filesystem to use the new space (without unmounting)

**Verification**:
```bash
pvs && vgs && lvs
df -h /app                      # should show 3GB
lvextend -L +2G -r /dev/vg_lab/lv_app
df -h /app                      # should now show ~5GB
```

---

### Lab 6.3 — LUKS Encryption

**Task**: Using a partition on your secondary disk:
1. Create a LUKS-encrypted partition
2. Create a keyfile for automatic unlock
3. Add the keyfile to the LUKS key slots
4. Create a filesystem inside the encrypted volume
5. Configure `/etc/crypttab` and `/etc/fstab` for automatic mount at boot
6. Reboot and verify the partition is mounted automatically (using keyfile — no manual passphrase)

**Verification**:
```bash
cryptsetup luksDump /dev/sdb3    # check LUKS header
lsblk                            # after reboot: mounted?
df -h | grep /encrypted          # filesystem visible?
```

---

### Lab 6.4 — Disk Quotas

**Task**:
1. Enable user quotas on `/home` (add `usrquota` to fstab options, remount)
2. Initialize the quota database
3. Set a soft limit of 100MB and hard limit of 150MB for user `alice` on `/home`
4. Set grace period to 3 days
5. Test: fill alice's home directory beyond the soft limit and verify the warning
6. Test: attempt to exceed the hard limit and verify rejection

**Verification**:
```bash
repquota /home
quota -u alice
su - alice -c "dd if=/dev/zero of=~/bigfile bs=1M count=120"  # test soft limit
```

---

## Quick Reference: Verification Commands

After completing any task, verify it works AND verify it persists:

```bash
# Service tasks
systemctl is-active servicename
systemctl is-enabled servicename
reboot; systemctl is-active servicename   # after reboot

# Network tasks
ip addr show
ip route show
reboot; ip addr show                      # after reboot

# Mount/Storage tasks
df -h
mount | grep mountpoint
reboot; mount | grep mountpoint           # after reboot

# Firewall tasks
firewall-cmd --list-all
firewall-cmd --reload; firewall-cmd --list-all
```

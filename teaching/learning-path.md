# LFCS Structured Learning Path — 8 Weeks

## Overview

This is a structured 8-week curriculum for LFCS exam preparation. Each week targets specific exam domains, builds on prior weeks, and includes a mix of concept learning, hands-on labs, and review.

**Recommended session structure per week**:
- 3 × concept/Socratic sessions (45–60 min each)
- 2 × hands-on lab sessions (60–90 min each, on a real Linux VM)
- 1 × quiz/review session (30–45 min)

**Total study time**: ~10–12 hours/week

**Before starting**: Set up a practice environment (see `practice/labs.md`). You need at least one Linux VM where you can break things safely.

---

## Week 1: Foundations — Essential Commands (Part 1)

**Goal**: Build fluency with file system navigation, file operations, and basic text processing. These are used in every other domain.

**Exam weight**: Contributing to 25% Essential Commands domain.

### Topics
- File system navigation: `ls`, `cd`, `pwd`, `find`, `locate`
- File operations: `cp`, `mv`, `rm`, `mkdir`, `touch`, `ln`
- File viewing: `cat`, `less`, `head`, `tail`, `file`
- Basic text processing: `grep`, `wc`, `sort`, `uniq`
- I/O redirection: `>`, `>>`, `<`, `2>`, `2>&1`, pipes `|`

### Week 1 Lab Exercises
1. Find all `.conf` files under `/etc` modified in the last 7 days
2. Extract all lines containing "error" (case-insensitive) from `/var/log/syslog` into a new file
3. Create a directory tree 3 levels deep using a single command
4. Use `find` to locate all files larger than 10MB under `/var`
5. Redirect both stdout and stderr of a command into the same file

### Milestones
- [ ] Can navigate the filesystem without using `ls` to orient
- [ ] Can construct a pipeline to filter, sort, and count text output
- [ ] Understands difference between `>` (overwrite) and `>>` (append)

---

## Week 2: Essential Commands (Part 2) — Permissions, vim, Scripting

**Goal**: Master permissions (the #1 misconfigured thing in Linux) and achieve vim proficiency. Add basic shell scripting.

**Exam weight**: Still within 25% Essential Commands domain.

### Topics
- File permissions: `chmod` (octal and symbolic), `chown`, `chgrp`, `umask`
- Special bits: setuid, setgid, sticky bit
- Access Control Lists: `setfacl`, `getfacl`
- Archiving: `tar`, `gzip`, `bzip2`, `zip`, `unzip`
- vim: insert mode, normal mode, search, replace, save, quit — fluency required
- Shell scripting: variables, conditionals (`if/then/else`), loops (`for`, `while`), functions

### Week 2 Lab Exercises
1. Set permissions so a directory is writable by a specific group but not others
2. Set a sticky bit on `/tmp`-style shared directory
3. Use ACLs to give a specific user read access to a file without changing group ownership
4. Create a tar archive, compress it, transfer it, and extract it
5. Write a script that checks if a service is running and starts it if not

### Milestones
- [ ] Can set any permission in octal notation in under 10 seconds
- [ ] Can open a file in vim, make specific changes, and save without looking up commands
- [ ] Can write a basic shell script with an if-statement and a loop

---

## Week 3: Operation of Running Systems

**Goal**: Understand the full system lifecycle — from boot to shutdown — and how to manage services, processes, and logs.

**Exam weight**: 20% of the exam.

### Topics
- Boot process: BIOS/UEFI → GRUB2 → kernel → initramfs → systemd
- GRUB2: editing config, adding kernel parameters, recovery
- systemd targets (equivalent of runlevels)
- systemctl: start, stop, restart, enable, disable, mask, status, is-active, is-enabled
- Creating custom systemd service unit files
- journalctl: -u (unit), -n (lines), -f (follow), --since, --until, -p (priority), -b (boot)
- Process management: `ps aux`, `pgrep`, `kill`, `killall`, `pkill`, `nice`, `renice`
- Background jobs: `&`, `jobs`, `fg`, `bg`, `nohup`
- Scheduling: `cron`, `crontab -e`, `at`, systemd timers
- System performance: `top`, `vmstat`, `iostat`, `free`, `uptime`, `sar`
- Kernel modules: `lsmod`, `modprobe`, `modinfo`, `rmmod`

### Week 3 Lab Exercises
1. Create a custom systemd service that runs a script at boot
2. Boot into rescue/emergency target and modify a system file
3. Use journalctl to find all authentication failures in the last 24 hours
4. Change the priority of a running process to 10 (lower priority)
5. Create a cron job that runs a cleanup script every day at 3am
6. Break GRUB and recover (take a VM snapshot first!)

### Milestones
- [ ] Can create a valid systemd unit file from memory
- [ ] Can filter journalctl to find specific events without help
- [ ] Can diagnose why a service failed to start using journalctl + systemctl status

---

## Week 4: User/Group Management + Storage Foundations

**Goal**: Complete the user/group domain and establish storage fundamentals (partitions, filesystems, fstab). These are heavily connected in real-world tasks.

**Exam weight**: 10% user/group + beginning of 13% storage domain.

### Topics — User/Group
- `useradd`, `usermod`, `userdel`, `passwd`, `chage`
- `groupadd`, `groupmod`, `groupdel`, `gpasswd`
- Key files: `/etc/passwd`, `/etc/shadow`, `/etc/group`
- sudo: `visudo`, `/etc/sudoers` syntax, `/etc/sudoers.d/`
- Password policies: `chage -l`, expiry, `pam_pwquality`
- User environment: `/etc/skel`, `.bashrc`, `.bash_profile`

### Topics — Storage Foundations
- Block device concepts: `lsblk`, `blkid`, `fdisk -l`
- Partitioning: `fdisk` (MBR), `gdisk` (GPT), `parted`
- Filesystems: `mkfs.ext4`, `mkfs.xfs`, `mkfs.vfat` — options, labels, UUIDs
- Mounting: `mount`, `umount`, `/etc/fstab` entry format
- `fstab` fields: device (UUID preferred), mountpoint, fstype, options, dump, pass
- Disk monitoring: `df -h`, `du -sh`, `lsblk`

### Week 4 Lab Exercises
1. Create a user with a specific UID, home directory, and shell
2. Add a user to a supplementary group (without removing from existing groups — `-a` flag!)
3. Configure sudo so a user can run only `systemctl restart nginx` without a password
4. Partition a disk, create an ext4 filesystem, and mount it permanently via fstab using UUID
5. Lock a user account and verify they cannot log in
6. Set a password to expire in 30 days

### Milestones
- [ ] Can create users and groups and assign permissions confidently
- [ ] Can write a correct `/etc/fstab` entry using UUID (not device name)
- [ ] Knows difference between primary group and supplementary groups

---

## Week 5: LVM, RAID, Encryption + Networking

**Goal**: Complete the storage domain (LVM, RAID, encryption, quotas) and begin networking configuration.

**Exam weight**: Completing 13% storage + beginning 12% networking domain.

### Topics — Storage Advanced
- LVM pipeline: `pvcreate` → `vgcreate` → `lvcreate` → `mkfs` → `mount`
- Extending: `lvextend` + `resize2fs` (ext4) or `xfs_growfs` (xfs)
- `pvdisplay`, `vgdisplay`, `lvdisplay`
- RAID: `mdadm --create`, levels (0/1/5/6), `/proc/mdstat`, monitoring
- LUKS encryption: `cryptsetup luksFormat`, `luksOpen`, `/etc/crypttab`
- Disk quotas: `quotacheck`, `quotaon`, `edquota`, `repquota`

### Topics — Networking
- Network concepts: IP addressing, CIDR, gateway, DNS
- `ip` command: `ip addr`, `ip route`, `ip link`
- `nmcli` and `nmtui` (NetworkManager)
- Persistent config: `/etc/netplan/` (Ubuntu), `/etc/sysconfig/network-scripts/` (RHEL)
- DNS resolution: `/etc/resolv.conf`, `/etc/hosts`, `dig`, `nslookup`, `host`
- Troubleshooting: `ping`, `traceroute`, `ss -tulpn`, `netstat -tulpn`, `ip route show`

### Week 5 Lab Exercises
1. Create an LVM: PV → VG → LV → format ext4 → mount persistently
2. Extend an existing LV by 5GB and resize the filesystem
3. Create a RAID 1 array from two disks, format it, mount it
4. Set up LUKS encryption on a partition with automatic unlock via `/etc/crypttab`
5. Configure a static IP on a VM that persists after reboot
6. Diagnose a "no route to host" error (broken routing table — simulated)

### Milestones
- [ ] Can create and extend LVM without looking at notes
- [ ] Can explain the difference between `lvextend` and `resize2fs` and why both are needed
- [ ] Can configure a static IP that survives reboot on both RHEL and Ubuntu style systems

---

## Week 6: Service Configuration (Part 1)

**Goal**: Configure core network services. This is 20% of the exam and often the most complex domain.

**Exam weight**: 20% of the exam.

### Topics
- Apache (httpd) or Nginx: install, configure, start/enable, virtual hosts
- SSH server: `/etc/ssh/sshd_config`, key-based authentication, `ssh-keygen`, `ssh-copy-id`
- NFS server: `/etc/exports`, `exportfs -a`, NFS client mount
- Samba: `smb.conf`, create shares, `smbpasswd`, CIFS client mount
- MariaDB/MySQL: install, start, `mysql_secure_installation`, create DB + user + grant
- Custom systemd service files: `[Unit]`, `[Service]`, `[Install]` — `ExecStart`, `Restart`, `WantedBy`

### Week 6 Lab Exercises
1. Configure Apache with a virtual host for `example.local` serving files from `/var/www/example`
2. Set up key-based SSH authentication (disable password auth)
3. Configure NFS to share `/data/shared` to a specific network, mount it on a client
4. Create a custom systemd service that runs a Python HTTP server on port 8080
5. Install MariaDB, create a database, create a user with privileges to that database only

### Milestones
- [ ] Can write an Apache virtual host config from memory
- [ ] Can write a functional systemd unit file from memory
- [ ] Knows how to verify each service is working (curl, mount, mysql -u user -p, etc.)

---

## Week 7: DNS, Firewall, SELinux/AppArmor

**Goal**: Complete the networking and service domains. Add security layer knowledge.

**Exam weight**: Completing networking + service domains; security often appears throughout.

### Topics
- DNS with BIND: zone files, forward/reverse lookup, `named.conf`, `named-checkconf`, `named-checkzone`
- Firewall with firewalld: zones, `--add-service`, `--add-port`, `--permanent`, `--reload`
- iptables basics: `-A`, `-p`, `--dport`, `-j ACCEPT/DROP/REJECT`, listing rules
- SELinux: `getenforce`, `setenforce`, modes, `ls -Z`, `chcon`, `restorecon`, `semanage`, `getsebool`, `setsebool`, `ausearch`, `audit2allow`
- AppArmor (Ubuntu): `aa-status`, `aa-enforce`, `aa-complain`, profiles
- SSH hardening: disable root login, change port, AllowUsers, fail2ban basics

### Week 7 Lab Exercises
1. Configure BIND for a forward lookup zone for `lab.local`
2. Open HTTP and HTTPS in firewalld permanently; verify after reboot
3. Fix a service that's failing because of an SELinux context issue (simulated break)
4. Set a boolean in SELinux to allow httpd to connect to the network
5. Create an iptables rule to block all traffic from a specific IP

### Milestones
- [ ] Can diagnose an SELinux block by reading audit.log and apply the fix
- [ ] Can configure firewalld for both services and ports, permanently
- [ ] Understands difference between `setenforce` (temporary) and `/etc/selinux/config` (persistent)

---

## Week 8: Integration — Timed Simulations and Weak Area Review

**Goal**: Build exam speed and confidence. Identify and eliminate remaining gaps.

### Structure
- Days 1–2: Full timed mock exam (Mock Exam 1 from `practice/exam-simulation.md`)
  - 2-hour time box, no hints
  - Immediate debrief: what was slow, what was wrong, what was skipped
- Days 3–4: Targeted review of weak areas identified in Mock Exam 1
  - Focus only on domains/tasks where performance was poor
  - Practice specific task types until fluent and fast
- Day 5: Full timed mock exam (Mock Exam 2)
  - Compare performance to Mock Exam 1
- Day 6: Final review of flagged items + exam day strategy
- Day 7: Rest

### Exam Day Strategy
1. **Read every task fully** before starting it — small details matter ("persistent", specific usernames, specific filesystems)
2. **Start with what you know** — build confidence and score early points
3. **Mark and skip** tasks that are unclear; return after completing others
4. **Verify every task** before moving on — test it works, and test it survives a reboot where relevant
5. **Watch the clock** — if a task has taken >8 minutes, skip it and return
6. **Don't panic on errors** — read the error message, use `journalctl`, check `man` pages

### Final Checklist (can you do these in under 5 minutes each?)
- [ ] Create a user with specific UID, home dir, shell, add to groups
- [ ] Partition a disk and create a persistent fstab mount
- [ ] Create an LVM logical volume, format, and mount
- [ ] Write a systemd unit file for a simple service
- [ ] Configure SSH key authentication
- [ ] Open a port in firewalld permanently
- [ ] Fix a service blocked by SELinux

---

## Progress Tracking

Use this section (updated in each session) to track domain readiness:

| Domain | Status | Last Reviewed | Weak Areas |
|---|---|---|---|
| Essential Commands | Not started | — | — |
| Operation of Running Systems | Not started | — | — |
| User & Group Management | Not started | — | — |
| Networking | Not started | — | — |
| Service Configuration | Not started | — | — |
| Storage Management | Not started | — | — |

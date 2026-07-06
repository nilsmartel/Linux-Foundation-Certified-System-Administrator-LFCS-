# Domain 2: Operation of Running Systems
**Exam Weight: 20%**

---

## 2.1 The Boot Process

Understanding the boot sequence helps diagnose boot failures — a common exam task.

### Boot Sequence
```
1. Power On
2. BIOS/UEFI
   - Hardware initialization (POST)
   - Locates bootloader on disk
3. GRUB2 (Grand Unified Bootloader)
   - Loads kernel image into memory
   - Loads initial RAM disk (initramfs)
4. Kernel
   - Detects hardware, loads modules
   - Mounts root filesystem
   - Starts first process (systemd, PID 1)
5. systemd (PID 1)
   - Reads unit files
   - Starts services in dependency order
   - Reaches default target (multi-user.target or graphical.target)
6. Login prompt
```

---

## 2.2 GRUB2

### Config Files
```bash
/boot/grub2/grub.cfg       # RHEL/CentOS — generated, DO NOT edit directly
/boot/grub/grub.cfg        # Ubuntu — generated, DO NOT edit directly
/etc/default/grub          # User-editable settings
/etc/grub.d/               # Scripts that generate grub.cfg
```

### Making Changes
```bash
# Edit settings
vim /etc/default/grub

# Regenerate grub.cfg (must run after editing)
grub2-mkconfig -o /boot/grub2/grub.cfg   # RHEL/CentOS
update-grub                               # Ubuntu (wrapper for grub-mkconfig)
```

### Common /etc/default/grub Settings
```bash
GRUB_TIMEOUT=5              # Seconds to show menu before booting
GRUB_DEFAULT=0              # Default menu entry (0 = first)
GRUB_CMDLINE_LINUX="..."    # Kernel parameters (persistent)
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"  # Additional params for normal boot
```

### Adding Kernel Parameters
```bash
# Edit /etc/default/grub:
GRUB_CMDLINE_LINUX="rhgb quiet net.ifnames=0"

# Then regenerate:
grub2-mkconfig -o /boot/grub2/grub.cfg
```

### Rescue Boot (One-Time, Not Persistent)
1. Reboot and press `e` at GRUB menu to edit
2. Find the `linux` line
3. Append `rd.break` (RHEL) or `single` or `emergency` to the end
4. Press `Ctrl+X` to boot with those params

### Boot Recovery — Forgotten Root Password
```bash
# At GRUB: edit boot entry, append 'rd.break' to kernel line, boot
# System drops to initramfs shell
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
# If SELinux enabled:
touch /.autorelabel
exit
exit   # system reboots and relabels
```

---

## 2.3 systemd

systemd is the init system and service manager. Everything in modern Linux runs through it.

### Key Concepts
- **Unit**: A configuration file describing a resource (service, mount, timer, etc.)
- **Target**: A group of units (replaces SysV runlevels)
- **Dependency**: Units can require or want other units

### Unit Types
| Extension | Purpose |
|---|---|
| `.service` | A daemon/process |
| `.timer` | A scheduled trigger |
| `.mount` | A filesystem mount |
| `.socket` | A network socket (for socket activation) |
| `.target` | A group of units (like a milestone) |
| `.path` | Watch a filesystem path |

### Unit File Locations
```bash
/etc/systemd/system/         # Custom/override units (highest priority)
/usr/lib/systemd/system/     # Package-installed units (don't edit)
/run/systemd/system/         # Runtime units (temporary)
```

### systemctl — Service Management
```bash
systemctl start nginx          # start now
systemctl stop nginx           # stop now
systemctl restart nginx        # stop then start
systemctl reload nginx         # reload config without restarting (if supported)
systemctl enable nginx         # start at boot
systemctl disable nginx        # don't start at boot
systemctl enable --now nginx   # enable AND start immediately
systemctl disable --now nginx  # disable AND stop immediately
systemctl mask nginx           # prevent starting (even manually)
systemctl unmask nginx         # reverse mask
systemctl status nginx         # show status, recent log lines
systemctl is-active nginx      # active or inactive (exit code 0 = active)
systemctl is-enabled nginx     # enabled or disabled
systemctl is-failed nginx      # check if unit is in failed state
systemctl daemon-reload        # reload unit files after editing them
```

**Critical**: `enable` ≠ `start`. Enable means "start at boot." Start means "start right now." You often need BOTH.

### Listing Units
```bash
systemctl list-units           # all active units
systemctl list-units --all     # all units (including inactive)
systemctl list-units --type=service   # services only
systemctl list-unit-files      # all unit files and their state
systemctl list-dependencies nginx    # show dependency tree
```

### Targets (Replacing Runlevels)
```bash
systemctl get-default           # show current default target
systemctl set-default multi-user.target  # set default (persistent)
systemctl isolate rescue.target  # switch to target now (temporary)

# Common targets:
# poweroff.target  — shutdown
# rescue.target    — single-user, minimal services
# multi-user.target — normal, no GUI (like runlevel 3)
# graphical.target  — normal with GUI (like runlevel 5)
# reboot.target    — reboot
```

### Creating a Custom systemd Service

Template — create at `/etc/systemd/system/myapp.service`:
```ini
[Unit]
Description=My Application
After=network.target
Wants=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/myapp --config /etc/myapp/config.yaml
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Then:
```bash
systemctl daemon-reload          # REQUIRED after creating/editing unit files
systemctl enable --now myapp     # enable and start
systemctl status myapp           # verify
```

### Service Types
| Type | Meaning |
|---|---|
| `simple` | ExecStart is the main process |
| `forking` | Service forks; parent exits; use PIDFile= |
| `oneshot` | Runs and exits (for scripts) |
| `notify` | Service notifies systemd when ready |
| `idle` | Like simple but waits until all other jobs finish |

### Key [Service] Options
```ini
ExecStart=/path/to/binary args    # main command
ExecStop=/path/to/stop            # command to stop
ExecReload=/bin/kill -HUP $MAINPID  # reload signal
Restart=on-failure                # restart policy: no, always, on-failure, on-abnormal
RestartSec=5                      # seconds before restart
User=appuser                      # run as this user
Group=appgroup                    # run as this group
EnvironmentFile=/etc/myapp/env    # load env vars from file
LimitNOFILE=65536                 # resource limits
```

---

## 2.4 journalctl — Log Viewing

```bash
journalctl                         # all logs (oldest first)
journalctl -u nginx                # logs for nginx unit
journalctl -u nginx -f             # follow nginx logs live
journalctl -n 50                   # last 50 lines
journalctl -n 50 -u nginx          # last 50 lines for nginx
journalctl -b                      # logs from current boot
journalctl -b -1                   # logs from previous boot
journalctl --since "2024-01-15 10:00:00"   # since specific time
journalctl --since "1 hour ago"            # relative time
journalctl --until "2024-01-15 11:00:00"   # before specific time
journalctl --since "1 hour ago" --until "30 minutes ago"
journalctl -p err                  # priority: emerg, alert, crit, err, warning, notice, info, debug
journalctl -p err -u nginx         # errors from nginx only
journalctl --no-pager              # don't paginate (for scripting)
journalctl -o json-pretty          # JSON format
journalctl --disk-usage            # show log disk usage
journalctl --vacuum-time=2weeks    # delete old logs
```

---

## 2.5 Process Management

### Viewing Processes
```bash
ps aux                 # all processes (a=all, u=user format, x=without terminal)
ps aux | grep nginx    # find nginx processes
ps -ef                 # BSD style, full format
pgrep nginx            # get PID of nginx processes
pgrep -la nginx        # PID and command name
pidof nginx            # same as pgrep but older tool
top                    # interactive real-time view
htop                   # nicer interactive view (if installed)
```

### Signals and Killing Processes
```bash
kill PID               # send SIGTERM (graceful shutdown request)
kill -9 PID            # send SIGKILL (force kill, cannot be caught)
kill -HUP PID          # send SIGHUP (reload config for many daemons)
kill -TERM PID         # same as kill PID (default)
killall nginx          # kill all processes named nginx (by name)
pkill nginx            # same as killall (but uses regex)
pkill -9 -u alice      # force kill all processes by user alice

# Common signals:
# 1  SIGHUP  — reload config
# 2  SIGINT  — Ctrl+C interrupt
# 9  SIGKILL — force kill (cannot be ignored)
# 15 SIGTERM — graceful termination (default)
```

### Process Priority (nice values: -20 to 19, lower = higher priority)
```bash
nice -n 10 command     # start command with lower priority (nicer)
nice -n -10 command    # start command with higher priority (requires root)
renice 10 -p PID       # change priority of running process
renice 10 -u alice     # change priority of all alice's processes
```

### Background Jobs
```bash
command &              # start in background
jobs                   # list background jobs for current shell
fg %1                  # bring job 1 to foreground
bg %1                  # send job 1 to background
Ctrl+Z                 # suspend foreground job (then bg to background)
nohup command &        # run in background, survive terminal close
```

---

## 2.6 Scheduling

### cron
```bash
crontab -e             # edit current user's crontab
crontab -l             # list current user's crontab
crontab -r             # delete current user's crontab (CAREFUL!)
crontab -u alice -e    # edit alice's crontab (as root)
```

**Cron format**: `minute hour day-of-month month day-of-week command`
```
# ┌─────────── minute (0-59)
# │ ┌───────── hour (0-23)
# │ │ ┌─────── day of month (1-31)
# │ │ │ ┌───── month (1-12)
# │ │ │ │ ┌─── day of week (0-7, 0 and 7 = Sunday)
# │ │ │ │ │
  * * * * * command

# Examples:
0 3 * * *      /opt/backup.sh           # every day at 3am
*/15 * * * *   /usr/bin/check.sh        # every 15 minutes
0 9 * * 1      /opt/weekly-report.sh    # every Monday at 9am
0 0 1 * *      /opt/monthly.sh          # first day of month at midnight
```

System-wide cron files:
```bash
/etc/crontab           # system crontab (has user field)
/etc/cron.d/           # drop-in cron files
/etc/cron.daily/       # scripts run daily
/etc/cron.weekly/      # scripts run weekly
/etc/cron.monthly/     # scripts run monthly
```

### at — One-Time Scheduling
```bash
at 3pm                 # opens prompt; enter commands; Ctrl+D to submit
at 3pm tomorrow
at now + 2 hours
at 14:30 2024-01-20
atq                    # list pending jobs
atrm 3                 # remove job 3
```

### systemd Timers (Alternative to Cron)
Create two files: the service (what to run) and the timer (when to run it).

`/etc/systemd/system/backup.service`:
```ini
[Unit]
Description=Backup job

[Service]
Type=oneshot
ExecStart=/opt/backup.sh
```

`/etc/systemd/system/backup.timer`:
```ini
[Unit]
Description=Run backup daily

[Timer]
OnCalendar=*-*-* 03:00:00   # every day at 3am
Persistent=true              # run if last scheduled time was missed

[Install]
WantedBy=timers.target
```

```bash
systemctl enable --now backup.timer
systemctl list-timers          # list all timers with next trigger time
```

---

## 2.7 System Performance Monitoring

```bash
top                    # interactive: CPU/memory per process, load average
uptime                 # load average (1, 5, 15 minute averages)
free -h                # memory usage (RAM + swap)
vmstat 1 5             # virtual memory stats, 1-second intervals, 5 times
iostat 1               # I/O stats per device
sar -u 1 5             # CPU usage (from sysstat package)
sar -r 1 5             # memory usage
sar -d 1 5             # disk I/O
lscpu                  # CPU information
lsmem                  # memory information
df -h                  # disk space usage
du -sh /var/log/       # size of a directory
```

**Load average interpretation**: If load average > number of CPU cores, the system is overloaded.

---

## 2.8 Kernel Modules

```bash
lsmod                  # list loaded modules
modinfo module_name    # show module info
modprobe module_name   # load a module
modprobe -r module_name  # unload a module
rmmod module_name      # unload (harder — no dependency handling)
lspci                  # list PCI devices
lsusb                  # list USB devices
```

Persistent module loading:
```bash
echo "module_name" > /etc/modules-load.d/mymodule.conf
# Or for module options:
echo "options module_name param=value" > /etc/modprobe.d/mymodule.conf
```

---

## 2.9 Logging

```bash
# Traditional syslog
/var/log/syslog        # general system log (Ubuntu)
/var/log/messages      # general system log (RHEL)
/var/log/auth.log      # authentication log (Ubuntu)
/var/log/secure        # authentication log (RHEL)
/var/log/kern.log      # kernel log
/var/log/dmesg         # kernel ring buffer (boot hardware messages)
dmesg                  # view kernel ring buffer directly
dmesg -T               # with timestamps
dmesg | grep -i error  # filter errors

# logrotate
/etc/logrotate.conf         # main config
/etc/logrotate.d/           # per-app configs
logrotate -f /etc/logrotate.conf  # force rotation now
```

---

## Common Traps and Exam Tips

1. **enable ≠ start**: Always use `enable --now` or do both separately. A service "enabled" but not started is still stopped.
2. **daemon-reload is required**: After creating or editing a unit file, you MUST run `systemctl daemon-reload` or the old version is used.
3. **Rescue vs Emergency target**: `rescue.target` mounts filesystems; `emergency.target` doesn't (useful when filesystem is corrupted).
4. **Boot persistence**: Changes to GRUB require running `grub2-mkconfig`. A one-time change at the GRUB menu does NOT persist.
5. **Kill -9 is last resort**: SIGKILL doesn't allow cleanup — prefer SIGTERM (15) first.
6. **nice vs renice**: `nice` sets priority at start, `renice` changes a running process.
7. **crontab -r**: Deletes the entire crontab with no confirmation. Use `crontab -l` first to see what you'd lose.
8. **Timer Persistent=true**: Without this, if the system was off when a timer was due, it won't run when the system comes back up.

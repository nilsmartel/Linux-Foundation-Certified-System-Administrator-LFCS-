# Domain 3: User and Group Management
**Exam Weight: 10%**

---

## 3.1 Key Files

### /etc/passwd — User Database
```
username:password:UID:GID:GECOS:home:shell
alice:x:1001:1001:Alice Smith:/home/alice:/bin/bash
```
- `x` in password field means password is in `/etc/shadow`
- UID 0 = root; UIDs 1–999 typically system accounts; 1000+ regular users
- GECOS = comment field (full name, etc.)

### /etc/shadow — Password Hashes
```
username:hashed_password:last_change:min_days:max_days:warn_days:inactive:expire
alice:$6$salt$hash...:19000:0:99999:7:::
```
- Field 3: Days since epoch of last password change
- Field 4: Minimum days before password can be changed
- Field 5: Maximum days before password must be changed
- Field 6: Warning days before expiry
- `!` or `!!` at start of hash = account locked

### /etc/group — Group Database
```
groupname:password:GID:members
developers:x:1002:alice,bob,carol
```

### /etc/gshadow — Group Password Hashes
```
developers:!::alice,bob
```

---

## 3.2 User Management

### useradd
```bash
useradd alice                           # create user (minimal)
useradd -m alice                        # create with home directory
useradd -m -s /bin/bash alice           # with specific shell
useradd -u 1500 alice                   # with specific UID
useradd -u 1500 -g 1500 alice           # with specific UID and GID
useradd -G wheel,developers alice       # add to supplementary groups
useradd -d /data/alice alice            # custom home directory
useradd -c "Alice Smith" alice          # with comment/GECOS field
useradd -e 2024-12-31 alice             # account expiry date
useradd -r serviceaccount               # system account (no home, low UID)
useradd -M alice                        # do NOT create home directory

# After creating: set password
passwd alice                            # set password interactively
echo "alice:password123" | chpasswd    # set password non-interactively
```

**Note**: On RHEL, `useradd alice` does NOT create a home directory by default. On some distributions it does. Use `-m` to be explicit.

### usermod — Modify Existing Users
```bash
usermod -s /bin/zsh alice           # change shell
usermod -d /new/home alice          # change home directory (doesn't move files)
usermod -d /new/home -m alice       # change home and move files
usermod -l newname alice            # rename username
usermod -u 2000 alice               # change UID
usermod -g newgroup alice           # change primary group
usermod -G wheel,devs alice         # SET supplementary groups (REPLACES existing!)
usermod -aG wheel alice             # APPEND to supplementary groups (use -a!)
usermod -aG docker alice            # add to docker group (common task)
usermod -L alice                    # lock account (! prepended to password)
usermod -U alice                    # unlock account
usermod -e 2024-12-31 alice         # set expiry date
usermod -e "" alice                 # remove expiry date
usermod -c "Updated Name" alice     # change comment
```

**Critical trap**: `usermod -G group alice` REPLACES all supplementary groups with just "group". Always use `-aG` to ADD a group.

### userdel
```bash
userdel alice                       # delete user (keep home directory)
userdel -r alice                    # delete user AND home directory AND mail spool
```

### passwd — Password Management
```bash
passwd                              # change your own password
passwd alice                        # change alice's password (as root)
passwd -l alice                     # lock account
passwd -u alice                     # unlock account
passwd -e alice                     # expire password (force change at next login)
passwd -n 7 alice                   # minimum 7 days between changes
passwd -x 90 alice                  # maximum 90 days before must change
passwd -w 14 alice                  # warn 14 days before expiry
passwd -S alice                     # show password status
```

### chage — Password Aging
```bash
chage -l alice                      # list password aging info
chage -E 2024-12-31 alice           # set account expiry date
chage -E -1 alice                   # remove account expiry
chage -M 90 alice                   # max days before password change
chage -m 7 alice                    # min days between password changes
chage -W 14 alice                   # warn 14 days before expiry
chage -I 30 alice                   # inactive: lock after 30 days of no login after expiry
chage -d 0 alice                    # force password change at next login
```

### id — View User Info
```bash
id                                  # current user's UID, GID, groups
id alice                            # alice's UID, GID, groups
groups alice                        # list alice's groups
whoami                              # current username
who                                 # logged in users
w                                   # logged in users with activity
last                                # recent logins
lastlog                             # last login for all users
```

---

## 3.3 Group Management

### groupadd
```bash
groupadd developers                 # create group
groupadd -g 2000 developers         # with specific GID
groupadd -r sysgroup                # system group (low GID)
```

### groupmod
```bash
groupmod -n newname developers      # rename group
groupmod -g 2001 developers         # change GID
```

### groupdel
```bash
groupdel developers                 # delete group
# Cannot delete if it's a user's primary group
```

### gpasswd — Group Password and Membership
```bash
gpasswd -a alice developers         # add alice to developers
gpasswd -d alice developers         # remove alice from developers
gpasswd -A alice developers         # make alice admin of developers group
gpasswd developers                  # set group password (rarely used)
```

### newgrp — Switch Active Group
```bash
newgrp developers                   # switch primary group for current session
```

---

## 3.4 sudo Configuration

### visudo — Safe sudoers Editing
```bash
visudo                              # edit /etc/sudoers safely (checks syntax)
visudo -f /etc/sudoers.d/alice      # edit a drop-in file
```

**Never edit `/etc/sudoers` directly** — syntax errors lock you out. Always use `visudo`.

### /etc/sudoers Syntax
```
# Format: user  host=(run_as_user:group)  commands
alice   ALL=(ALL:ALL)   ALL             # alice can run any command as any user
%wheel  ALL=(ALL)       ALL             # wheel group: any command as any user
alice   ALL=(ALL)       NOPASSWD: ALL   # no password required
bob     ALL=(root)      /usr/bin/systemctl restart nginx  # specific command only
carol   ALL=(root)      NOPASSWD: /sbin/reboot             # specific command, no password
%devs   ALL=(ALL)       /bin/systemctl, /bin/journalctl    # group, multiple commands
```

### Drop-in Files (Preferred Method)
```bash
# Create /etc/sudoers.d/alice:
alice ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart httpd

# Must have correct permissions:
chmod 440 /etc/sudoers.d/alice
```

### Common sudo Tasks
```bash
sudo command                        # run as root
sudo -u alice command               # run as specific user
sudo -l                             # list sudo privileges for current user
sudo -l -U alice                    # list alice's sudo privileges
sudo -i                             # interactive root shell (login shell)
sudo -s                             # root shell (non-login)
su - alice                          # switch to alice (login shell)
su alice                            # switch to alice (non-login shell)
su -                                # switch to root (login shell)
```

---

## 3.5 User Environment

### /etc/skel — Template for New Home Directories
Files here are copied to new user home directories when created with `useradd -m`:
```bash
ls -la /etc/skel/       # typically contains .bashrc, .bash_profile, .bash_logout
# Add files here to give all new users a default config
```

### Shell Startup Files
| File | When Loaded |
|---|---|
| `/etc/profile` | All users, login shells |
| `/etc/profile.d/*.sh` | All users, login shells (drop-in) |
| `~/.bash_profile` | User, login shells |
| `~/.bashrc` | User, non-login interactive shells |
| `~/.bash_logout` | User, when login shell exits |

```bash
# Login shell (ssh login, su -, console): /etc/profile → ~/.bash_profile
# Non-login shell (new terminal in GUI, su alice): ~/.bashrc only
# ~/.bash_profile typically sources ~/.bashrc for consistency
```

---

## 3.6 PAM — Pluggable Authentication Modules

PAM controls authentication, account management, session setup, and password changes.

### Key Files
```bash
/etc/pam.d/              # per-service PAM configs
/etc/pam.d/sshd          # PAM config for SSH
/etc/pam.d/sudo          # PAM config for sudo
/etc/pam.d/system-auth   # RHEL shared auth config
/etc/pam.d/common-auth   # Ubuntu shared auth config
/etc/security/           # PAM module config files
/etc/security/pwquality.conf  # password quality requirements (pam_pwquality)
/etc/security/limits.conf     # resource limits (pam_limits)
```

### Password Quality (pam_pwquality)
```bash
# /etc/security/pwquality.conf
minlen = 12            # minimum password length
minclass = 3           # minimum character classes (upper, lower, digit, special)
dcredit = -1           # require at least 1 digit (-N = require N)
ucredit = -1           # require at least 1 uppercase
lcredit = -1           # require at least 1 lowercase
ocredit = -1           # require at least 1 special character
```

### Resource Limits (pam_limits)
```bash
# /etc/security/limits.conf
# domain  type    item        value
alice     hard    nproc       100      # alice: max 100 processes
@devs     soft    nofile      4096     # devs group: soft limit 4096 open files
*         hard    core        0        # all users: no core dumps
```

---

## Common Traps and Exam Tips

1. **`-aG` not `-G`**: The most common mistake. `usermod -G group user` replaces ALL supplementary groups. Use `usermod -aG group user` to append.

2. **visudo always**: Never edit `/etc/sudoers` directly. A syntax error will lock out all sudo access.

3. **System accounts**: Created with `useradd -r`. They typically have no login shell (`/sbin/nologin`) and no home directory.

4. **Shadow file security**: `/etc/shadow` should be owned by root with mode 000 or 640. Only root (or shadow group) should read it.

5. **Groups don't take effect until re-login**: If you add a user to a group, they must log out and back in (or use `newgrp`) for it to take effect in their current session.

6. **Checking group membership**: `id username` shows current groups. `groups username` is simpler.

7. **Account lock vs password lock**: `usermod -L` locks the password field (prepends `!`). The account can still be used by SSH key. `passwd -l` does the same. To truly disable: also set shell to `/sbin/nologin`.

8. **userdel -r is destructive**: Deletes home directory. Verify you want this before running.

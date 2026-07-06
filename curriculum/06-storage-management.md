# Domain 6: Storage Management
**Exam Weight: 13%**

---

## 6.1 Block Device Concepts

### Viewing Disk Layout
```bash
lsblk                          # tree view of block devices and their mountpoints
lsblk -f                       # include filesystem type and UUID
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT  # custom columns
blkid                          # show UUIDs and filesystem types for all devices
blkid /dev/sda1               # specific device
fdisk -l                       # list all disks and partitions with details
fdisk -l /dev/sda              # specific disk
```

### Device Naming Conventions
```
/dev/sda          — first SCSI/SATA/SAS disk
/dev/sda1         — first partition on sda
/dev/sdb          — second disk
/dev/vda          — virtual disk (KVM/QEMU)
/dev/nvme0n1      — first NVMe drive
/dev/nvme0n1p1    — first partition on NVMe
/dev/md0          — software RAID device
/dev/mapper/vg-lv — LVM logical volume
```

---

## 6.2 Partitioning

### fdisk — MBR Partitioning
```bash
fdisk /dev/sdb         # interactive partitioning

# Common fdisk commands:
# p — print partition table
# n — new partition (then: p=primary, e=extended, l=logical)
# d — delete partition
# t — change partition type (82=swap, 83=Linux, 8e=LVM, fd=RAID)
# w — write and exit (NOTHING is changed until you write!)
# q — quit without writing
```

### gdisk — GPT Partitioning
```bash
gdisk /dev/sdb         # interactive GPT partitioning (similar commands to fdisk)
# Use GPT for disks > 2TB or UEFI systems
```

### parted — Interactive or Scriptable
```bash
parted /dev/sdb print                        # show partition table
parted /dev/sdb mklabel gpt                  # create GPT label
parted /dev/sdb mklabel msdos               # create MBR label
parted /dev/sdb mkpart primary ext4 1MiB 10GiB  # create 10GB partition
parted /dev/sdb mkpart primary linux-swap 10GiB 12GiB  # swap partition
parted -l                                    # list all partitions on all disks
```

```bash
# After partitioning, inform kernel of changes:
partprobe /dev/sdb     # or reboot
```

---

## 6.3 Filesystems

### Creating Filesystems
```bash
mkfs.ext4 /dev/sdb1              # create ext4 filesystem
mkfs.ext4 -L "mydisk" /dev/sdb1  # with label
mkfs.xfs /dev/sdb1               # create XFS filesystem
mkfs.xfs -L "mydisk" /dev/sdb1   # XFS with label
mkfs.vfat /dev/sdb1              # FAT32 (for USB, EFI)
mkswap /dev/sdb2                  # create swap
swapon /dev/sdb2                  # activate swap
swapoff /dev/sdb2                 # deactivate swap
swapon --show                     # show active swap
```

### Filesystem Information
```bash
dumpe2fs /dev/sdb1               # ext4/ext3 filesystem info
tune2fs -l /dev/sdb1             # ext filesystem attributes
tune2fs -L "newlabel" /dev/sdb1  # change label
xfs_info /dev/sdb1               # XFS filesystem info
xfs_repair /dev/sdb1             # repair XFS (must be unmounted)
e2fsck -f /dev/sdb1              # check ext filesystem (must be unmounted)
fsck /dev/sdb1                   # generic filesystem check
```

---

## 6.4 Mounting

### Temporary Mounting
```bash
mount /dev/sdb1 /mnt             # mount to /mnt
mount -t ext4 /dev/sdb1 /mnt    # specify filesystem type
mount -o ro /dev/sdb1 /mnt      # read-only mount
mount -o remount,rw /mnt        # remount with different options
mount                            # show all mounts
mount | grep sdb                 # grep for specific device
umount /mnt                      # unmount by mountpoint
umount /dev/sdb1                 # unmount by device
umount -l /mnt                   # lazy unmount (detach when no longer in use)
```

### /etc/fstab — Persistent Mounting
```bash
# Format: device  mountpoint  fstype  options  dump  pass
UUID=abc123-...  /data  ext4  defaults  0  2
UUID=def456-...  swap   swap  defaults  0  0
192.168.1.10:/nfs/share  /mnt/nfs  nfs  defaults,_netdev  0  0
//server/share  /mnt/smb  cifs  username=user,password=pass  0  0

# Always use UUID, not device name (device names can change after reboot)
blkid /dev/sdb1   # get UUID

# Options:
# defaults    — rw, suid, dev, exec, auto, nouser, async
# noexec      — don't execute binaries
# nosuid      — ignore setuid bits
# nodev       — don't interpret devices
# _netdev     — wait for network before mounting
# nofail      — don't fail boot if device is absent
# ro          — read-only
# user        — allow non-root users to mount
```

```bash
# After editing fstab:
mount -a                         # mount all entries in fstab (test it!)
systemctl daemon-reload          # reload systemd's view of fstab
```

**fstab `pass` field**: 0 = no fsck, 1 = root filesystem, 2 = other filesystems. Root should be 1, others 2 or 0.

---

## 6.5 LVM — Logical Volume Manager

LVM provides flexible disk management: resize volumes without unmounting, combine disks, take snapshots.

### LVM Hierarchy
```
Physical Disks/Partitions → Physical Volumes (PV)
Physical Volumes → Volume Group (VG)
Volume Group → Logical Volumes (LV)
Logical Volumes → Formatted with filesystem, mounted
```

### Creating LVM from Scratch
```bash
# Step 1: Prepare physical volumes
pvcreate /dev/sdb1 /dev/sdc1    # initialize partitions as PVs
pvdisplay                        # show PV details
pvs                              # short summary of PVs

# Step 2: Create volume group
vgcreate vg_data /dev/sdb1 /dev/sdc1  # create VG from PVs
vgdisplay                        # show VG details
vgs                              # short summary of VGs

# Step 3: Create logical volumes
lvcreate -L 10G -n lv_data vg_data     # create 10GB LV
lvcreate -l 100%FREE -n lv_data vg_data # use all free space
lvcreate -l 50%VG -n lv_data vg_data   # use 50% of VG
lvdisplay                        # show LV details
lvs                              # short summary of LVs

# Step 4: Create filesystem
mkfs.ext4 /dev/vg_data/lv_data   # or: /dev/mapper/vg_data-lv_data

# Step 5: Mount
mkdir /data
mount /dev/vg_data/lv_data /data

# Step 6: Persist in fstab
blkid /dev/vg_data/lv_data       # get UUID
echo "UUID=... /data ext4 defaults 0 2" >> /etc/fstab
```

### Extending Logical Volumes
```bash
# Extend the LV (add space to it)
lvextend -L +5G /dev/vg_data/lv_data        # extend by 5GB
lvextend -l +100%FREE /dev/vg_data/lv_data  # use all remaining free space
lvextend -L 20G /dev/vg_data/lv_data        # resize TO 20GB total

# Extend the filesystem to fill the LV (REQUIRED — lvextend doesn't do this)
resize2fs /dev/vg_data/lv_data              # ext4: extend to fill LV (can be online)
xfs_growfs /data                             # XFS: must use mountpoint, not device

# Single command (extend LV and filesystem together):
lvextend -L +5G -r /dev/vg_data/lv_data     # -r = resize filesystem automatically
```

### Shrinking Volumes (ext4 only — XFS cannot shrink)
```bash
umount /data                                 # must be unmounted
e2fsck -f /dev/vg_data/lv_data             # check filesystem first
resize2fs /dev/vg_data/lv_data 8G          # shrink filesystem to 8GB
lvreduce -L 8G /dev/vg_data/lv_data        # then shrink LV
mount /data                                  # remount
```

### Adding Disk to Existing VG
```bash
pvcreate /dev/sdd1                          # prepare new disk/partition
vgextend vg_data /dev/sdd1                  # add to existing VG
vgdisplay vg_data                           # verify more space available
# Now lvextend has more space to use
```

### LVM Snapshots
```bash
lvcreate -L 2G -s -n lv_data_snap /dev/vg_data/lv_data  # create snapshot
mount /dev/vg_data/lv_data_snap /mnt/snap  # mount snapshot for backup
lvremove /dev/vg_data/lv_data_snap         # remove snapshot when done
```

---

## 6.6 RAID — Software RAID with mdadm

RAID provides redundancy and/or performance across multiple disks.

| Level | Disks Needed | Redundancy | Notes |
|---|---|---|---|
| RAID 0 | 2+ | None | Striping — performance, no redundancy |
| RAID 1 | 2 | 1 disk | Mirroring — full redundancy |
| RAID 5 | 3+ | 1 disk | Striping + parity |
| RAID 6 | 4+ | 2 disks | Striping + double parity |
| RAID 10 | 4 | 50% | Mirror of stripes |

### Creating RAID
```bash
# RAID 1 (mirror)
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1

# RAID 5
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb1 /dev/sdc1 /dev/sdd1

# RAID 5 with spare
mdadm --create /dev/md0 --level=5 --raid-devices=3 --spare-devices=1 /dev/sdb1 /dev/sdc1 /dev/sdd1 /dev/sde1
```

### Monitoring RAID
```bash
cat /proc/mdstat                   # current RAID status
mdadm --detail /dev/md0            # detailed info
mdadm --query /dev/md0             # quick status
watch cat /proc/mdstat             # monitor rebuilding progress
```

### Persistence
```bash
# Save RAID config (required for array to be assembled at boot)
mdadm --detail --scan >> /etc/mdadm/mdadm.conf   # Ubuntu
mdadm --detail --scan >> /etc/mdadm.conf          # RHEL

# Update initramfs to include RAID config
update-initramfs -u    # Ubuntu
dracut -f              # RHEL
```

### RAID Maintenance
```bash
mdadm /dev/md0 --fail /dev/sdc1    # mark disk as failed
mdadm /dev/md0 --remove /dev/sdc1  # remove failed disk
mdadm /dev/md0 --add /dev/sde1     # add replacement disk (rebuild starts automatically)
mdadm --stop /dev/md0              # stop RAID array
mdadm --assemble /dev/md0 /dev/sdb1 /dev/sdc1  # manually assemble
```

---

## 6.7 LUKS Disk Encryption

```bash
# Install cryptsetup
dnf install cryptsetup

# Initialize LUKS encryption (DESTROYS all data on partition!)
cryptsetup luksFormat /dev/sdb1

# Open (decrypt) and create device mapper entry
cryptsetup luksOpen /dev/sdb1 mydisk
# Creates /dev/mapper/mydisk

# Create filesystem on encrypted device
mkfs.ext4 /dev/mapper/mydisk

# Mount
mount /dev/mapper/mydisk /data

# Close (unmount first, then close)
umount /data
cryptsetup luksClose mydisk

# Info
cryptsetup luksDump /dev/sdb1      # show LUKS header info
```

### Persistent LUKS via /etc/crypttab + /etc/fstab
```bash
# /etc/crypttab  (automount at boot)
# name          device              keyfile    options
mydisk          /dev/sdb1           none        luks    # prompts for password at boot
mydisk          UUID=abc-123        /root/keyfile  luks  # use keyfile (auto-unlock)

# Create keyfile for auto-unlock:
dd if=/dev/urandom of=/root/mydisk.key bs=1 count=4096
chmod 400 /root/mydisk.key
cryptsetup luksAddKey /dev/sdb1 /root/mydisk.key

# /etc/fstab entry (uses name from crypttab):
/dev/mapper/mydisk  /data  ext4  defaults  0  2
```

---

## 6.8 Disk Quotas

```bash
# Enable quotas in /etc/fstab:
UUID=...  /home  ext4  defaults,usrquota,grpquota  0  2

# Remount with quota options
mount -o remount /home

# Initialize quota database
quotacheck -cugm /home    # c=create, u=user, g=group, m=no remount
quotaon /home              # enable quotas
quotaoff /home             # disable quotas

# Set quotas for a user
edquota -u alice           # opens editor with quota for alice
edquota -t                 # set grace periods

# Quota file format (in edquota):
# Filesystem  blocks  soft  hard  inodes  soft  hard
# /dev/sda3:  500000  0     0     0       0     0
# soft = warning threshold, hard = absolute limit (0 = unlimited)

# Non-interactive quota setting
setquota -u alice 500000 600000 0 0 /home  # blocks soft/hard, inodes soft/hard

# View quotas
quota -u alice             # show alice's quota usage
repquota /home             # report for all users on /home
repquota -a                # all filesystems with quotas
```

---

## 6.9 Disk Monitoring

```bash
df -h                          # disk space usage (human readable)
df -i                          # inode usage
du -sh /var/log/               # size of directory
du -sh /* 2>/dev/null | sort -hr | head -10  # find largest directories
lsblk                          # block device tree
lsblk -f                       # with filesystem info
blkid                          # UUIDs and filesystem types
smartctl -a /dev/sda           # SMART disk health (requires smartmontools)
smartctl -t short /dev/sda     # run short SMART test
hdparm -tT /dev/sda            # disk read speed test
```

---

## Common Traps and Exam Tips

1. **UUID in fstab, not device name**: `/dev/sdb1` can change to `/dev/sdc1` after adding a disk. UUID is stable. Always use `blkid` to get UUIDs.

2. **lvextend alone is not enough**: `lvextend` adds space to the logical volume but the filesystem doesn't know about it. Always run `resize2fs` (ext4) or `xfs_growfs` (XFS) after. Or use `lvextend -r` to do both at once.

3. **XFS cannot shrink**: XFS volumes can only grow. Plan your sizes carefully, or use ext4 if shrinking might be needed.

4. **vgextend before lvextend**: To extend an LV beyond the current VG size, you must first add a new PV with `vgextend`.

5. **LUKS on a partition, not a raw disk**: You can run `luksFormat` on a raw disk (`/dev/sdb`), but typically do it on a partition (`/dev/sdb1`).

6. **RAID config must be saved**: Without updating `/etc/mdadm.conf`, the array won't auto-assemble at boot.

7. **Quota filesystem must be remounted**: After adding quota options to fstab, the filesystem must be remounted for options to take effect.

8. **partprobe after partitioning**: After creating partitions with fdisk/gdisk, run `partprobe /dev/sdX` to inform the kernel of the new layout without rebooting.

9. **fstab errors = boot failure**: A wrong UUID, wrong filesystem type, or wrong option in fstab can prevent the system from booting. Test with `mount -a` before rebooting.

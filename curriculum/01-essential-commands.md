# Domain 1: Essential Commands
**Exam Weight: 25%** — The highest-weight domain. Mastery here affects every other domain.

---

## 1.1 File and Directory Operations

### Navigation
```bash
pwd                    # print working directory
ls -la                 # list all files with details (permissions, size, owner, timestamps)
ls -lh                 # human-readable sizes
ls -lt                 # sort by modification time (newest first)
cd -                   # go to previous directory
```

### File Operations
```bash
cp source dest         # copy file
cp -r source/ dest/    # copy directory recursively
cp -p source dest      # preserve timestamps and permissions
mv source dest         # move or rename
rm file                # delete file
rm -r dir/             # delete directory recursively
rm -ri dir/            # interactive (ask before each deletion)
mkdir -p a/b/c         # create nested directories in one command
touch file             # create empty file or update timestamp
```

### Finding Files
```bash
find /path -name "*.log"              # find by name
find /path -type f -name "*.conf"     # find files (not dirs) by name
find /path -type d                    # find directories only
find /path -mtime -7                  # modified in last 7 days
find /path -mtime +30                 # modified more than 30 days ago
find /path -size +10M                 # larger than 10MB
find /path -user username             # owned by user
find /path -perm 644                  # with specific permissions
find /path -name "*.log" -exec rm {} \;   # find and delete
find /path -name "*.log" -exec ls -l {} \;  # find and run command on each

locate filename        # fast search using database (run updatedb first)
updatedb               # update locate database
which command          # show full path of a command
whereis command        # show binary, source, and man locations
type command           # show how command would be interpreted
```

### Links
```bash
ln source hardlink     # create hard link (same inode, same filesystem)
ln -s source symlink   # create symbolic link (can cross filesystems)
ls -li                 # show inode numbers (hard links share inode)
readlink symlink       # show where symlink points
```

**Key distinction**: Hard links share the inode — deleting the source doesn't destroy data. Symbolic links are pointers — if the source is deleted, the symlink breaks.

---

## 1.2 Text Processing

### Viewing Files
```bash
cat file               # print entire file
less file              # paginated viewer (q to quit, /search, n for next)
head -n 20 file        # first 20 lines
tail -n 20 file        # last 20 lines
tail -f file           # follow file as it grows (live log monitoring)
```

### grep — Search Text
```bash
grep "pattern" file           # search for pattern
grep -i "pattern" file        # case-insensitive
grep -r "pattern" /dir/       # recursive search
grep -n "pattern" file        # show line numbers
grep -v "pattern" file        # invert match (lines NOT matching)
grep -c "pattern" file        # count matching lines
grep -l "pattern" /dir/*.log  # list files containing pattern
grep -E "pat1|pat2" file      # extended regex (OR)
grep -A 3 "pattern" file      # 3 lines after match
grep -B 3 "pattern" file      # 3 lines before match
grep -w "word" file           # match whole word only
```

### sed — Stream Editor
```bash
sed 's/old/new/' file          # replace first occurrence per line (stdout)
sed 's/old/new/g' file         # replace all occurrences
sed -i 's/old/new/g' file      # edit file in-place
sed -i.bak 's/old/new/g' file  # edit in-place with backup
sed -n '5,10p' file            # print lines 5-10
sed '/pattern/d' file          # delete lines matching pattern
sed 's/^/  /' file             # add 2 spaces to start of each line
```

### awk — Field Processing
```bash
awk '{print $1}' file          # print first field (space-delimited)
awk '{print $1,$3}' file       # print fields 1 and 3
awk -F: '{print $1}' /etc/passwd  # use : as delimiter (prints usernames)
awk '{sum += $1} END {print sum}' file  # sum a column
awk 'NR==5' file               # print line 5
awk '$3 > 100' file            # print lines where field 3 > 100
awk '/pattern/ {print $2}' file   # print field 2 of lines matching pattern
```

### Other Text Tools
```bash
cut -d: -f1 /etc/passwd        # cut field 1 using : delimiter
cut -d: -f1,3 /etc/passwd      # cut fields 1 and 3
sort file                      # sort alphabetically
sort -n file                   # sort numerically
sort -r file                   # reverse sort
sort -k2 file                  # sort by second field
sort -u file                   # sort and remove duplicates
uniq file                      # remove adjacent duplicates (sort first!)
uniq -c file                   # count occurrences
wc file                        # count lines, words, characters
wc -l file                     # count lines only
wc -w file                     # count words only
tr 'a-z' 'A-Z'                 # translate lowercase to uppercase
tr -d '\r'                     # delete carriage returns (fix Windows files)
```

### Combining Tools (Pipelines)
```bash
# Count unique IP addresses in Apache access log
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10

# Find users with /bin/bash shell
grep '/bin/bash' /etc/passwd | cut -d: -f1

# Count ERROR occurrences by day in a log file
grep ERROR /var/log/app.log | cut -d' ' -f1 | sort | uniq -c
```

---

## 1.3 I/O Redirection

```bash
command > file         # redirect stdout to file (overwrite)
command >> file        # redirect stdout to file (append)
command < file         # redirect file to stdin
command 2> error.log   # redirect stderr only
command 2>&1           # redirect stderr to stdout (same destination)
command > file 2>&1    # redirect both stdout and stderr to file
command &> file        # shorthand for above (bash)
command 2>/dev/null    # discard stderr
command | tee file     # send to both stdout and file
command1 | command2    # pipe stdout of cmd1 to stdin of cmd2
```

**Order matters**: `> file 2>&1` works. `2>&1 > file` does NOT do what you think.

---

## 1.4 File Permissions

### Reading Permissions
```
-rwxr-xr-- 1 alice admins 4096 Jan 1 12:00 script.sh
│└──┘└──┘└──┘
│ owner  group  others
│
└─ type: - (file), d (directory), l (symlink), c (char device), b (block device)
```

Permission values: `r=4`, `w=2`, `x=1`

| Octal | Symbolic | Meaning |
|---|---|---|
| 7 | rwx | read, write, execute |
| 6 | rw- | read, write |
| 5 | r-x | read, execute |
| 4 | r-- | read only |
| 0 | --- | no permissions |

### chmod
```bash
chmod 755 file         # rwxr-xr-x (owner full, others read+exec)
chmod 644 file         # rw-r--r-- (owner rw, others read)
chmod 600 file         # rw------- (owner only, private files)
chmod u+x file         # add execute for owner
chmod g-w file         # remove write for group
chmod o=r file         # set others to read only
chmod a+x file         # add execute for all (a = all)
chmod -R 755 dir/      # recursive
```

### chown and chgrp
```bash
chown user file        # change owner
chown user:group file  # change owner and group
chown :group file      # change group only
chgrp group file       # change group (alternative)
chown -R user:group dir/  # recursive
```

### umask
```bash
umask                  # show current umask
umask 022              # set umask (new files: 644, new dirs: 755)
umask 027              # new files: 640, new dirs: 750
```
umask is subtracted from default permissions (666 for files, 777 for dirs).

### Special Permission Bits
```bash
chmod u+s file         # setuid: runs as file owner, not caller
chmod g+s dir          # setgid on dir: new files inherit group
chmod +t dir           # sticky bit: only owner can delete files in dir
chmod 4755 file        # setuid + 755 (u+s)
chmod 2755 dir         # setgid + 755 (g+s)
chmod 1777 dir         # sticky + rwxrwxrwx (like /tmp)
```

### Access Control Lists (ACLs)
```bash
getfacl file           # view ACL
setfacl -m u:alice:rw file    # give alice rw access
setfacl -m g:devs:r file      # give group devs read access
setfacl -m o::--- file        # remove others access
setfacl -x u:alice file       # remove alice's ACL entry
setfacl -b file               # remove all ACLs
setfacl -R -m u:alice:rw dir/ # recursive ACL
setfacl -m d:u:alice:rw dir/  # default ACL (applied to new files in dir)
```

A `+` at the end of `ls -la` permissions indicates an ACL is set.

---

## 1.5 Archiving and Compression

```bash
# tar — archive (does NOT compress by itself)
tar -cvf archive.tar files/     # create archive
tar -xvf archive.tar            # extract archive
tar -tvf archive.tar            # list contents without extracting

# tar + compression
tar -czvf archive.tar.gz files/   # create with gzip compression
tar -cjvf archive.tar.bz2 files/  # create with bzip2 compression
tar -cJvf archive.tar.xz files/   # create with xz compression
tar -xzvf archive.tar.gz          # extract gzip
tar -xjvf archive.tar.bz2         # extract bzip2
tar -xzf archive.tar.gz -C /dest/ # extract to specific directory

# gzip / gunzip
gzip file              # compress (replaces file with file.gz)
gunzip file.gz         # decompress
gzip -d file.gz        # same as gunzip
gzip -k file           # keep original file

# zip / unzip
zip archive.zip files/ # create zip
zip -r archive.zip dir/ # zip directory
unzip archive.zip      # extract
unzip -l archive.zip   # list contents
```

**Flags mnemonic for tar**: `c`reate, e`x`tract, `v`erbose, `f`ile, `z`gzip, `j`bzip2, `J`xz.

---

## 1.6 vim Essentials (Exam Critical)

You will edit config files on the exam. vim proficiency is not optional.

### Mode Switching
```
i          — insert mode (before cursor)
a          — insert mode (after cursor)
o          — new line below, insert mode
O          — new line above, insert mode
ESC        — back to normal mode
```

### Navigation (Normal Mode)
```
h j k l    — left, down, up, right
w          — forward one word
b          — back one word
0          — start of line
$          — end of line
gg         — top of file
G          — bottom of file
:42        — go to line 42
Ctrl+f     — page forward
Ctrl+b     — page backward
```

### Editing (Normal Mode)
```
dd         — delete line
yy         — yank (copy) line
p          — paste after cursor
u          — undo
Ctrl+r     — redo
x          — delete character under cursor
r<char>    — replace character under cursor
```

### Search and Replace
```
/pattern   — search forward
?pattern   — search backward
n          — next match
N          — previous match
:%s/old/new/g     — replace all in file
:%s/old/new/gc    — replace all, confirm each
:5,10s/old/new/g  — replace in lines 5-10
```

### Saving and Quitting
```
:w         — save
:q         — quit (fails if unsaved changes)
:wq        — save and quit
:q!        — quit without saving
:x         — save and quit (only writes if changed)
ZZ         — save and quit (shorthand for :wq)
```

---

## 1.7 Shell Scripting

```bash
#!/bin/bash            # shebang — required for scripts

# Variables
NAME="alice"
echo "Hello $NAME"
echo "Home: ${HOME}"
AGE=$(cat /etc/passwd | wc -l)  # command substitution

# Conditionals
if [ $AGE -gt 10 ]; then
    echo "many users"
elif [ $AGE -eq 10 ]; then
    echo "exactly 10"
else
    echo "few users"
fi

# String comparisons (use == and != with [ ])
if [ "$NAME" == "alice" ]; then echo "it's alice"; fi
if [ -z "$VAR" ]; then echo "VAR is empty"; fi
if [ -n "$VAR" ]; then echo "VAR is not empty"; fi

# File tests
if [ -f /etc/passwd ]; then echo "file exists"; fi
if [ -d /etc/ ]; then echo "directory exists"; fi
if [ -r /etc/passwd ]; then echo "file is readable"; fi
if [ -x /usr/bin/vim ]; then echo "file is executable"; fi

# For loop
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

for file in /etc/*.conf; do
    echo "Config: $file"
done

# While loop
count=1
while [ $count -le 5 ]; do
    echo $count
    count=$((count + 1))
done

# Functions
check_service() {
    if systemctl is-active --quiet "$1"; then
        echo "$1 is running"
    else
        echo "$1 is NOT running"
        systemctl start "$1"
    fi
}
check_service nginx

# Exit codes
command_that_might_fail
if [ $? -ne 0 ]; then
    echo "command failed"
    exit 1
fi

# Script arguments
echo "Script name: $0"
echo "First arg: $1"
echo "All args: $@"
echo "Arg count: $#"
```

---

## Common Traps and Exam Tips

1. **chmod octal vs symbolic**: Know both. Octal is faster for exam tasks.
2. **ACLs vs standard permissions**: `ls -l` shows a `+` when ACLs are set. Use `getfacl` to see them.
3. **find vs locate**: `find` searches in real-time (slow but current). `locate` uses a database (fast but may be stale — run `updatedb`).
4. **Quoting variables**: Always use `"$VAR"` not `$VAR` in scripts (prevents word splitting).
5. **Hard links can't span filesystems**: Use symlinks for cross-filesystem links.
6. **umask**: It subtracts from defaults. umask 022 gives files 644 (666-022) and dirs 755 (777-022).
7. **tar extracts relative paths**: Use `-C /dest` to control where files land.
8. **grep -r on large directories**: Can be slow — use find to narrow scope first.

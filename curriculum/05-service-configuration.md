# Domain 5: Service Configuration
**Exam Weight: 20%** — Second highest domain. Heavy on practical setup.

---

## 5.1 Apache HTTP Server

### Installation and Basic Setup
```bash
# RHEL/CentOS
dnf install httpd
systemctl enable --now httpd
firewall-cmd --permanent --add-service=http --add-service=https
firewall-cmd --reload

# Ubuntu
apt install apache2
systemctl enable --now apache2
```

### Key Files and Directories
```bash
/etc/httpd/conf/httpd.conf        # RHEL: main config
/etc/httpd/conf.d/                # RHEL: drop-in configs
/etc/apache2/apache2.conf         # Ubuntu: main config
/etc/apache2/sites-available/     # Ubuntu: virtual host configs
/etc/apache2/sites-enabled/       # Ubuntu: symlinks to enabled sites
/var/www/html/                    # default document root
/var/log/httpd/                   # RHEL logs
/var/log/apache2/                 # Ubuntu logs
```

### Virtual Host Configuration
```apache
# /etc/httpd/conf.d/example.conf  (RHEL)
# /etc/apache2/sites-available/example.conf  (Ubuntu)
<VirtualHost *:80>
    ServerName example.local
    ServerAlias www.example.local
    DocumentRoot /var/www/example
    ErrorLog /var/log/httpd/example-error.log
    CustomLog /var/log/httpd/example-access.log combined

    <Directory /var/www/example>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>
</VirtualHost>
```

```bash
# Ubuntu: enable the site
a2ensite example.conf
a2dissite 000-default.conf
systemctl reload apache2

# Test config before reloading
apachectl configtest        # RHEL
apache2ctl configtest       # Ubuntu
```

```bash
# Create document root with correct permissions
mkdir -p /var/www/example
echo "<h1>Hello</h1>" > /var/www/example/index.html
chown -R apache:apache /var/www/example    # RHEL
chown -R www-data:www-data /var/www/example  # Ubuntu
chmod -R 755 /var/www/example
```

### SELinux Context for Apache (RHEL)
```bash
# If files in non-standard location, set correct context:
semanage fcontext -a -t httpd_sys_content_t "/var/www/example(/.*)?"
restorecon -Rv /var/www/example

# Or for writable content:
semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/uploads(/.*)?"

# Allow Apache to connect to network (e.g., reverse proxy):
setsebool -P httpd_can_network_connect on
```

---

## 5.2 Nginx

### Installation
```bash
dnf install nginx    # RHEL
apt install nginx    # Ubuntu
systemctl enable --now nginx
```

### Key Files
```bash
/etc/nginx/nginx.conf           # main config
/etc/nginx/conf.d/              # RHEL: drop-in server blocks
/etc/nginx/sites-available/     # Ubuntu: server blocks
/etc/nginx/sites-enabled/       # Ubuntu: symlinks to enabled
/var/log/nginx/                 # logs
```

### Server Block (Virtual Host)
```nginx
# /etc/nginx/conf.d/example.conf
server {
    listen 80;
    server_name example.local www.example.local;
    root /var/www/example;
    index index.html;

    access_log /var/log/nginx/example-access.log;
    error_log /var/log/nginx/example-error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
nginx -t                        # test config syntax
systemctl reload nginx          # apply config change
```

---

## 5.3 DNS — BIND (named)

### Installation
```bash
dnf install bind bind-utils     # RHEL
apt install bind9 bind9-utils   # Ubuntu
```

### Key Files
```bash
/etc/named.conf                 # RHEL: main config
/etc/bind/named.conf            # Ubuntu: main config
/etc/named/                     # RHEL: zone files directory
/var/cache/bind/                # Ubuntu: zone files
/var/log/named/                 # logs
```

### /etc/named.conf Structure
```bash
options {
    listen-on port 53 { 127.0.0.1; 192.168.1.10; };
    allow-query { localhost; 192.168.1.0/24; };
    recursion yes;
    forwarders { 8.8.8.8; 8.8.4.4; };
};

zone "example.local" IN {
    type master;
    file "/etc/named/example.local.zone";
};

zone "1.168.192.in-addr.arpa" IN {
    type master;
    file "/etc/named/192.168.1.rev";
};
```

### Forward Zone File
```bash
# /etc/named/example.local.zone
$TTL 86400
@   IN  SOA  ns1.example.local. admin.example.local. (
                2024010101  ; Serial (increment on each change)
                3600        ; Refresh
                1800        ; Retry
                604800      ; Expire
                86400 )     ; Minimum TTL
@   IN  NS   ns1.example.local.
ns1 IN  A    192.168.1.10
server1 IN A 192.168.1.20
server2 IN A 192.168.1.30
www IN CNAME server1
```

### Reverse Zone File
```bash
# /etc/named/192.168.1.rev
$TTL 86400
@   IN  SOA  ns1.example.local. admin.example.local. (
                2024010101 3600 1800 604800 86400 )
@   IN  NS   ns1.example.local.
10  IN  PTR  ns1.example.local.
20  IN  PTR  server1.example.local.
```

```bash
# Test and start
named-checkconf                            # check named.conf syntax
named-checkzone example.local /etc/named/example.local.zone  # check zone file
systemctl enable --now named
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload

# Verify
dig @192.168.1.10 server1.example.local
dig @192.168.1.10 -x 192.168.1.20
```

---

## 5.4 NFS — Network File System

### NFS Server
```bash
dnf install nfs-utils     # RHEL
apt install nfs-kernel-server  # Ubuntu

systemctl enable --now nfs-server   # RHEL
systemctl enable --now nfs-server   # Ubuntu (might be nfs-kernel-server)
```

### /etc/exports — Share Configuration
```bash
# Format: /path  client(options)
/data/shared  192.168.1.0/24(rw,sync,no_root_squash)
/data/readonly  *(ro,sync)
/data/home  192.168.1.100(rw,sync,no_subtree_check)
```

Export options:
- `rw` / `ro` — read-write or read-only
- `sync` — write to disk before responding (safe, slower)
- `async` — acknowledge before writing (faster, risky)
- `no_root_squash` — root on client = root on server (dangerous!)
- `root_squash` — root on client = nobody on server (default, safe)
- `no_subtree_check` — improves reliability for large shares
- `all_squash` — map all users to anonymous

```bash
exportfs -a               # activate all exports in /etc/exports
exportfs -r               # re-read exports file
exportfs -v               # show current exports
exportfs -u /data/shared  # unexport a share

firewall-cmd --permanent --add-service=nfs
firewall-cmd --permanent --add-service=rpc-bind
firewall-cmd --permanent --add-service=mountd
firewall-cmd --reload
```

### NFS Client
```bash
showmount -e 192.168.1.10             # show available exports on server
mount -t nfs 192.168.1.10:/data/shared /mnt  # temporary mount

# Persistent mount in /etc/fstab:
# 192.168.1.10:/data/shared  /mnt/nfs  nfs  defaults,_netdev  0  0
# _netdev is important — tells system to wait for network before mounting
```

---

## 5.5 Samba — Windows File Sharing

```bash
dnf install samba samba-client    # RHEL
apt install samba                 # Ubuntu

systemctl enable --now smb nmb    # RHEL
systemctl enable --now smbd nmbd  # Ubuntu
```

### /etc/samba/smb.conf
```ini
[global]
    workgroup = WORKGROUP
    server string = Samba Server
    security = user
    map to guest = bad user

[shared]
    path = /data/samba
    browsable = yes
    writable = yes
    valid users = alice, @smbusers
    create mask = 0664
    directory mask = 0775

[public]
    path = /data/public
    browsable = yes
    writable = no
    guest ok = yes
```

```bash
testparm                           # test smb.conf syntax
smbpasswd -a alice                 # create Samba password for alice
smbpasswd -e alice                 # enable alice's Samba account

mkdir -p /data/samba
chown alice:smbusers /data/samba
chmod 2775 /data/samba

# SELinux context
semanage fcontext -a -t samba_share_t "/data/samba(/.*)?"
restorecon -Rv /data/samba
setsebool -P samba_enable_home_dirs on  # if sharing home dirs

firewall-cmd --permanent --add-service=samba
firewall-cmd --reload

# Test from client
smbclient -L //192.168.1.10 -U alice
smbclient //192.168.1.10/shared -U alice
mount -t cifs //192.168.1.10/shared /mnt/samba -o username=alice,password=pass
```

---

## 5.6 MariaDB / MySQL

```bash
dnf install mariadb-server    # RHEL
apt install mariadb-server    # Ubuntu

systemctl enable --now mariadb
mysql_secure_installation     # run this! Sets root password, removes test DB
```

### Basic Database Administration
```sql
-- Connect
mysql -u root -p
mysql -u alice -p mydb

-- Database management
SHOW DATABASES;
CREATE DATABASE mydb;
DROP DATABASE mydb;
USE mydb;

-- User management
CREATE USER 'alice'@'localhost' IDENTIFIED BY 'password';
CREATE USER 'alice'@'%' IDENTIFIED BY 'password';  -- allow from any host
DROP USER 'alice'@'localhost';

-- Privileges
GRANT ALL PRIVILEGES ON mydb.* TO 'alice'@'localhost';
GRANT SELECT, INSERT ON mydb.* TO 'bob'@'%';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
REVOKE INSERT ON mydb.* FROM 'bob'@'%';
FLUSH PRIVILEGES;
SHOW GRANTS FOR 'alice'@'localhost';

-- Table operations
SHOW TABLES;
DESCRIBE tablename;
```

### Config File
```bash
/etc/my.cnf              # RHEL main config
/etc/mysql/mariadb.conf.d/50-server.cnf  # Ubuntu

# Allow remote connections (comment out or change bind-address):
# bind-address = 0.0.0.0
```

```bash
firewall-cmd --permanent --add-service=mysql
firewall-cmd --reload
```

---

## 5.7 SSH Server (sshd)

Covered extensively in networking domain (`curriculum/04-networking.md`). Key additional points for service configuration:

```bash
# Test config before reloading (critical!)
sshd -t

# Config file
/etc/ssh/sshd_config

# Key hardening settings:
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
AllowUsers alice bob
Protocol 2

systemctl reload sshd     # reload without dropping connections
```

---

## 5.8 Custom systemd Service Files

Writing unit files is a core exam skill. Know the structure cold.

### Full Template
```ini
[Unit]
Description=My Custom Application
Documentation=https://example.com/docs
After=network.target database.service
Wants=network.target
Requires=database.service

[Service]
Type=simple
User=appuser
Group=appgroup
WorkingDirectory=/opt/myapp
Environment=NODE_ENV=production
EnvironmentFile=-/etc/myapp/env    # - means "don't fail if file missing"
ExecStart=/opt/myapp/bin/myapp
ExecStop=/bin/kill -s QUIT $MAINPID
ExecReload=/bin/kill -s HUP $MAINPID
Restart=on-failure
RestartSec=10
TimeoutStartSec=30
TimeoutStopSec=30
StandardOutput=journal
StandardError=journal
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

### After Editing Any Unit File
```bash
systemctl daemon-reload            # REQUIRED
systemctl enable --now myapp       # enable and start
systemctl status myapp             # verify
journalctl -u myapp -n 30         # check for errors
```

### Unit File Debugging
```bash
systemctl status myapp             # first check — shows last few log lines
journalctl -u myapp -n 50         # more log lines
journalctl -u myapp --since "5 min ago"  # recent logs
systemd-analyze verify /etc/systemd/system/myapp.service  # validate unit file
```

---

## 5.9 FTP — vsftpd

```bash
dnf install vsftpd
systemctl enable --now vsftpd
```

### /etc/vsftpd/vsftpd.conf Key Settings
```bash
anonymous_enable=NO         # disable anonymous access
local_enable=YES            # allow local users
write_enable=YES            # allow uploads
local_umask=022
chroot_local_user=YES       # jail users to home dir
allow_writeable_chroot=YES  # allow writable home dir
pasv_enable=YES             # passive mode (needed for NAT)
pasv_min_port=30000
pasv_max_port=31000
```

```bash
firewall-cmd --permanent --add-service=ftp
firewall-cmd --reload
# If SELinux:
setsebool -P ftp_home_dir on
```

---

## 5.10 DHCP Server

```bash
dnf install dhcp-server
```

### /etc/dhcp/dhcpd.conf
```bash
default-lease-time 600;
max-lease-time 7200;
subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.100 192.168.1.200;
    option routers 192.168.1.1;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    option domain-name "example.local";
}

# Static assignment
host server2 {
    hardware ethernet aa:bb:cc:dd:ee:ff;
    fixed-address 192.168.1.50;
}
```

```bash
dhcpd -t -cf /etc/dhcp/dhcpd.conf   # test config
systemctl enable --now dhcpd
```

---

## Common Traps and Exam Tips

1. **SELinux blocks services silently**: If a correctly configured service fails, check SELinux first. `ausearch -m avc -ts recent` shows recent denials. `setsebool -P` for persistent boolean changes.

2. **Firewall not opened**: Configure a service perfectly, then forget to open the port. Always verify with `firewall-cmd --list-all` after.

3. **Enable AND start**: `systemctl enable service` doesn't start it now. `systemctl start service` doesn't start it at boot. Use `enable --now` for both.

4. **daemon-reload is mandatory**: After creating or editing a unit file. Without it, systemd uses the old version in memory.

5. **Apache configtest before reload**: `apachectl configtest` catches syntax errors. A broken config + reload = service outage.

6. **NFS _netdev in fstab**: Without `_netdev` option, the system tries to mount NFS before networking is up — fails at boot.

7. **Samba vs Linux passwords**: Samba has its own password database. `smbpasswd -a user` creates it — separate from `/etc/shadow`.

8. **MariaDB bind-address**: Default `127.0.0.1` prevents remote connections. Change to `0.0.0.0` for remote access, and open firewall.

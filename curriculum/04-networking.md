# Domain 4: Networking
**Exam Weight: 12%**

---

## 4.1 Network Concepts

### IP Addressing
```
IP address: 192.168.1.100
Subnet mask: 255.255.255.0  (/24 in CIDR notation)
Network: 192.168.1.0/24
Gateway: 192.168.1.1
Broadcast: 192.168.1.255
Usable hosts: 192.168.1.1 - 192.168.1.254
```

### Common CIDR Subnets
| CIDR | Subnet Mask | Hosts |
|---|---|---|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /24 | 255.255.255.0 | 254 |
| /28 | 255.255.255.240 | 14 |
| /30 | 255.255.255.252 | 2 |

### Loopback
- `127.0.0.1` (IPv4) / `::1` (IPv6) — local loopback, always up, never leaves host

---

## 4.2 The ip Command (Modern Standard)

### Viewing Interfaces
```bash
ip addr                      # show all interfaces with IP addresses
ip addr show eth0            # show specific interface
ip link show                 # show link-layer info (no IPs)
ip link show eth0            # specific interface link info
ip route show                # show routing table
ip route                     # same as above
ip neighbor show             # show ARP table
```

### Configuring Interfaces (Temporary — not persistent!)
```bash
ip addr add 192.168.1.100/24 dev eth0    # add IP address
ip addr del 192.168.1.100/24 dev eth0   # remove IP address
ip link set eth0 up                      # bring interface up
ip link set eth0 down                    # bring interface down
ip addr flush dev eth0                   # remove all addresses from interface
```

### Routing (Temporary)
```bash
ip route add default via 192.168.1.1              # add default gateway
ip route add 10.0.0.0/8 via 192.168.1.254        # add static route
ip route del default                              # remove default gateway
ip route del 10.0.0.0/8                          # remove specific route
ip route replace default via 192.168.1.2         # replace default gateway
```

---

## 4.3 Persistent Network Configuration

### Ubuntu / Debian — Netplan
```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```
```bash
netplan apply          # apply changes immediately
netplan try            # try changes for 120 seconds (auto-reverts if no confirmation)
netplan generate       # generate backend config files only
```

### RHEL / CentOS — NetworkManager with nmcli
```bash
# View connections
nmcli connection show
nmcli device show
nmcli device status

# Create/modify connection
nmcli connection add type ethernet ifname eth0 con-name "my-eth0"
nmcli connection modify "my-eth0" ipv4.addresses 192.168.1.100/24
nmcli connection modify "my-eth0" ipv4.gateway 192.168.1.1
nmcli connection modify "my-eth0" ipv4.dns "8.8.8.8 8.8.4.4"
nmcli connection modify "my-eth0" ipv4.method manual   # static IP
nmcli connection modify "my-eth0" ipv4.method auto     # DHCP
nmcli connection up "my-eth0"       # activate connection
nmcli connection down "my-eth0"     # deactivate connection
nmcli connection reload             # reload all connection files

# Shorthand for common tasks
nmcli con mod eth0 ipv4.dns "1.1.1.1"
nmcli con up eth0
```

### RHEL — Interface Config Files (legacy, still used)
```bash
# /etc/sysconfig/network-scripts/ifcfg-eth0
TYPE=Ethernet
BOOTPROTO=none        # none=static, dhcp=DHCP
NAME=eth0
DEVICE=eth0
ONBOOT=yes
IPADDR=192.168.1.100
PREFIX=24
GATEWAY=192.168.1.1
DNS1=8.8.8.8
DNS2=8.8.4.4
```
```bash
systemctl restart NetworkManager    # apply changes
nmcli connection reload && nmcli connection up eth0  # alternative
```

### nmtui — Text UI for NetworkManager
```bash
nmtui                  # interactive TUI — easier than nmcli for exam
```

---

## 4.4 DNS Resolution

### /etc/resolv.conf — DNS Configuration
```bash
# /etc/resolv.conf
nameserver 8.8.8.8
nameserver 8.8.4.4
search example.com    # appended to short hostnames
domain example.com    # primary domain
```

**Note**: On systems with NetworkManager, `/etc/resolv.conf` may be auto-generated. Modify via nmcli instead.

### /etc/hosts — Static Name Resolution
```bash
# /etc/hosts
127.0.0.1   localhost
::1         localhost ip6-localhost
192.168.1.10  server1 server1.example.com
```

### /etc/nsswitch.conf — Resolution Order
```bash
# hosts: files dns   ← checks /etc/hosts before DNS
# hosts: dns files   ← checks DNS before /etc/hosts
```

### DNS Query Tools
```bash
# dig — most powerful, exam favorite
dig example.com                    # A record
dig example.com MX                 # mail records
dig example.com @8.8.8.8           # query specific DNS server
dig -x 8.8.8.8                     # reverse lookup
dig +short example.com             # short output (just the IP)
dig example.com ANY                # all records

# nslookup
nslookup example.com
nslookup example.com 8.8.8.8      # use specific server

# host
host example.com
host -t MX example.com             # MX records
host 8.8.8.8                       # reverse lookup
```

---

## 4.5 Network Troubleshooting

### Connectivity Testing
```bash
ping -c 4 8.8.8.8              # test basic connectivity (ICMP)
ping -c 4 example.com          # test DNS + connectivity
ping6 ::1                      # IPv6 ping
traceroute 8.8.8.8             # trace path to host
traceroute -n 8.8.8.8         # no DNS lookups (faster)
mtr 8.8.8.8                   # combined ping + traceroute (interactive)
```

### Port and Socket Inspection
```bash
ss -tulpn                      # show TCP+UDP listening ports with process names
ss -an                         # all sockets
ss -tp                         # TCP with process info
ss -s                          # summary statistics
netstat -tulpn                 # older equivalent (deprecated but still on exams)
netstat -an | grep :80         # check who's listening on port 80
```

### tcpdump — Packet Capture
```bash
tcpdump -i eth0                # capture on interface
tcpdump -i eth0 port 80        # filter by port
tcpdump -i eth0 host 192.168.1.1  # filter by host
tcpdump -n -i eth0             # no DNS lookups
tcpdump -c 100 -i eth0         # capture 100 packets then stop
tcpdump -w capture.pcap -i eth0    # save to file
tcpdump -r capture.pcap        # read from file
```

### Network Diagnostics Quick Reference
```bash
# "Why can't I ping 8.8.8.8?"
ip addr                   # Do I have an IP?
ip route                  # Do I have a default gateway?
ping 192.168.1.1          # Can I reach the gateway?
ping 8.8.8.8              # Can I reach the internet?
dig example.com           # Is DNS working?

# "Why can't I connect to a service?"
ss -tulpn | grep :80      # Is it listening?
curl -v http://localhost  # Does it respond?
# If no: check if service is running (systemctl status)
# If blocked: check firewall (firewall-cmd --list-all)
# If SELinux: check audit.log
```

---

## 4.6 SSH

### SSH Client
```bash
ssh user@host               # connect to host
ssh -p 2222 user@host       # use non-standard port
ssh -i ~/.ssh/mykey user@host  # use specific key
ssh -X user@host            # X11 forwarding
ssh -L 8080:localhost:80 user@host  # local port forwarding
ssh -R 9090:localhost:90 user@host  # remote port forwarding
ssh -J jumphost user@targethost     # jump through bastion host
```

### Key-Based Authentication Setup
```bash
# On client:
ssh-keygen -t ed25519 -C "alice@laptop"    # generate key pair
ssh-keygen -t rsa -b 4096                  # RSA alternative

# Copy public key to server:
ssh-copy-id user@server                    # automated
# Or manually:
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys  # on server

# Key files:
~/.ssh/id_ed25519        # private key (permissions must be 600)
~/.ssh/id_ed25519.pub    # public key
~/.ssh/authorized_keys   # server-side: accepted public keys
~/.ssh/known_hosts       # client-side: known server fingerprints
```

### SSH Server Configuration — /etc/ssh/sshd_config
```bash
Port 22                          # port to listen on
PermitRootLogin no               # disable root login (security best practice)
PasswordAuthentication no        # disable password auth (use keys only)
PubkeyAuthentication yes         # enable key auth
AuthorizedKeysFile .ssh/authorized_keys  # location of authorized keys
AllowUsers alice bob             # whitelist specific users
DenyUsers baduser                # blacklist specific users
AllowGroups sshusers             # whitelist by group
MaxAuthTries 3                   # max failed attempts
LoginGraceTime 30                # timeout for login
X11Forwarding no                 # disable X11 forwarding
UsePAM yes                       # use PAM for authentication
```

```bash
# After editing sshd_config:
sshd -t                          # test config for syntax errors (ALWAYS do this)
systemctl restart sshd           # apply changes
systemctl reload sshd            # reload without dropping connections (if supported)
```

---

## 4.7 Firewall — firewalld

firewalld is the default firewall management tool on RHEL/CentOS and Fedora.

### Concepts
- **Zone**: A named policy applied to network interfaces or source IPs
- **Service**: A named group of ports (e.g., "http" = port 80/tcp)
- **Runtime**: Current state — lost on reboot
- **Permanent**: Saved to config — survives reboot
- Always use `--permanent` and then `firewall-cmd --reload`

### Basic Commands
```bash
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --state               # check if firewalld is running

# View current rules
firewall-cmd --list-all            # show active zone config
firewall-cmd --get-active-zones    # show active zones and their interfaces
firewall-cmd --get-default-zone    # show default zone
firewall-cmd --list-services       # list allowed services in default zone
firewall-cmd --list-ports          # list allowed ports in default zone
```

### Adding Rules (Always use --permanent then --reload)
```bash
# By service name
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --add-service=ssh

# By port number
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --permanent --add-port=53/udp
firewall-cmd --permanent --add-port=8000-9000/tcp   # port range

# Remove rules
firewall-cmd --permanent --remove-service=http
firewall-cmd --permanent --remove-port=8080/tcp

# Apply permanent rules to runtime
firewall-cmd --reload

# Or: add to runtime AND permanent at once
firewall-cmd --add-service=http --permanent  # adds to permanent config only
firewall-cmd --reload                         # activates it
```

### Zones
```bash
# Available zones: drop, block, public, external, dmz, work, home, internal, trusted
firewall-cmd --get-zones
firewall-cmd --zone=home --list-all
firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --set-default-zone=home
firewall-cmd --permanent --zone=trusted --add-source=192.168.1.0/24
```

---

## 4.8 iptables (Legacy — Still Tested)

```bash
# View rules
iptables -L                        # list rules
iptables -L -n -v                  # verbose with numbers, no DNS
iptables -L INPUT -n -v            # INPUT chain only
iptables -t nat -L -n -v           # NAT table

# Allow traffic
iptables -A INPUT -p tcp --dport 80 -j ACCEPT    # allow HTTP
iptables -A INPUT -p tcp --dport 22 -j ACCEPT    # allow SSH
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT  # allow established
iptables -A INPUT -i lo -j ACCEPT  # allow loopback

# Block traffic
iptables -A INPUT -s 192.168.1.5 -j DROP         # drop from IP
iptables -A INPUT -p tcp --dport 23 -j REJECT    # reject telnet (sends RST)

# Delete rules
iptables -D INPUT -p tcp --dport 80 -j ACCEPT    # delete specific rule
iptables -F INPUT                                  # flush INPUT chain

# Set default policy
iptables -P INPUT DROP             # drop all incoming by default
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT          # allow all outgoing

# Persistence (does not survive reboot by default!)
iptables-save > /etc/iptables/rules.v4    # save rules (Ubuntu)
iptables-restore < /etc/iptables/rules.v4  # restore
# RHEL: service iptables save
```

---

## Common Traps and Exam Tips

1. **Temporary vs persistent**: `ip addr add` and `ip route add` are NOT persistent. Edit the appropriate config file for persistence. Test with `ip` commands first, then persist.

2. **firewalld --reload is required**: `--permanent` saves to file but doesn't activate. `--reload` is needed to apply. Missing this is a very common mistake.

3. **firewall-cmd zones**: Rules go to the default zone unless you specify `--zone=`. Check which zone your interface is in with `--get-active-zones`.

4. **sshd -t before restarting**: Always test sshd config before restarting. A syntax error will prevent SSH restart and lock you out (if it's your only access).

5. **NetworkManager manages resolv.conf**: On modern systems, editing `/etc/resolv.conf` directly may be overwritten. Use nmcli or netplan to set DNS.

6. **ss vs netstat**: `ss` is the modern replacement for `netstat`. Both appear on exams — know both.

7. **ping vs curl**: `ping` tests ICMP/routing. `curl` tests application layer. A service can be running and reachable by ping but blocked by firewall on its port.

8. **SSH key permissions**: `~/.ssh/` must be 700, `authorized_keys` must be 600, private keys must be 600. Wrong permissions = silent key auth failure.

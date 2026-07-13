# Deep-in-system

## Table of Contents

1. [Project Overview](#project-overview)
2. [System Specifications](#system-specifications)
3. [Initial Setup](#initial-setup)
4. [Network Configuration](#network-configuration)
5. [Security Configuration](#security-configuration)
6. [User Management](#user-management)
7. [Services Configuration](#services-configuration)
8. [Backup System](#backup-system)

---

## Project Overview

This project demonstrates the complete setup and configuration of an Ubuntu Server environment, covering:

- System installation with custom partitioning
- Network configuration with static IP (Bridged networking)
- Security hardening (SSH, firewall, user permissions)
- Service deployment (FTP, MySQL, WordPress)
- Automated backup system

---

## System Specifications

### Virtual Machine Configuration

``` bash
OS: Ubuntu Server 22.04 LTS
RAM: 2048 MB
CPU: 1 cores
Disk: 30 GB
Network: Bridged Adapter
Hostname: username-host
```

### Disk Partitioning

| Partition | Size | Type | Mount Point | Purpose |
| ----------- | ------ | ------ | ------------- | --------- |
| swap | 4 GB | swap | - | Virtual memory for system performance |
| / | 15 GB | ext4 | / | Root filesystem (OS and applications) |
| /home | 5 GB | ext4 | /home | User home directories |
| /backup | 6 GB | ext4 | /backup | Dedicated backup storage |

**Command to verify partitions:**

``` bash
df -h
```

---

## Initial Setup

### Step 1: Ubuntu Server Installation

1. **Download Ubuntu Server:**
2. **Create Virtual Machine in VirtualBox:**
3. **Configure Network to Bridged Adapter:**
4. **Boot from ISO and Install**
   - **Custom Partitioning**
   - **User Setup**
      - **Displays current system hostname:**

         ``` bash
         hostname
         ```

---

## Network Configuration

### Understanding Bridged Networking

**Bridged Adapter vs NAT:**

``` bash
NAT (Not using):
┌──────────────────────────────────────┐
│  Physical Network (192.168.1.0/24)   │
│                                      │
│  Router: 192.168.1.1                 │
│  Your PC: 192.168.1.50               │
└──────────────────────────────────────┘
              │
              │ (VirtualBox NAT translation)
              │
        ┌─────▼─────┐
        │    VM     │
        │ 10.0.2.15 │ (Different network)
        └───────────┘

Bridged (What we use):
┌──────────────────────────────────────┐
│  Physical Network (192.168.1.0/24)   │
│                                      │
│  Router: 192.168.1.1                 │
│  Your PC: 192.168.1.50               │
│  VM: {server_ip} ◄─────────────────┤ (Same network!)
└──────────────────────────────────────┘
```

### Step 1: Identify Your Network Information

**On your host machine first:**

```bash
Windows: ipconfig
Mac/Linux: ifconfig / ip a
```

**Choose an available IP for your VM:**

- **How to check if IP is available:**

   ```bash
   ping 192.168.11.100
   ```

### Step 2: Identify Network Interface on VM

```bash
ip a
```

### Step 3: Configure Static IP

**Servers must have static IPs because:**

- Services need consistent address (WordPress, FTP, SSH)
- Firewall rules reference specific IPs
- DNS records point to specific IPs
- Monitoring tools expect fixed address

```bash
# List netplan configuration files
ls /etc/netplan/
# Netplan is Ubuntu's network configuration tool
# YAML-based configuration (human-readable)
```

**Common filenames:**

- `00-installer-config.yaml`
- `01-netcfg.yaml`
- `50-cloud-init.yaml`

**Edit the configuration file:**

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
# sudo: Run command as root
# nano: Text editor
# Path: /etc/netplan/ stores network configs
```

**Configuration for Bridged Adapter:**

```yaml
network:                              # Top-level key
  version: 2                          # Netplan version (always 2)
  ethernets:                          # Ethernet devices section
    enp0s3:                           # Network interface name, Your interface name (check with 'ip a')
      dhcp4: no                       # Disable IPv4 DHCP
      addresses:                      # Static IP addresses
        - {server_ip}/24            # IP/CIDR notation
                                      # /24 = 255.255.255.0 subnet
                                      # Gives 254 usable IPs (.1-.254)
      routes:                         # Routing configuration
        - to: default                 # Route all traffic (0.0.0.0/0)
          via: 192.168.11.1           # Through this gateway
      nameservers:                    # DNS configuration
        addresses:
          - 8.8.8.8                   # Primary DNS (google public dns servers)
          - 8.8.4.4                   # Secondary DNS
```

### Step 4: Apply Network Configuration

**Test configuration before applying:**

```bash
sudo netplan try
# Applies configuration for 120 seconds
# If successful, press ENTER to accept
# If problematic, automatically reverts after 120 seconds
# Safe way to test network changes
# Prevents locking yourself out
```

**Apply configuration permanently:**

```bash
sudo netplan apply
# Applies configuration immediately
# No automatic rollback
# Use after testing with 'netplan try'
# Faster but riskier
```

### Step 5: Verify Configuration

**Check IP address:**

```bash
ip a
# or
ip addr show enp0s3
# Should show your static IP: {server_ip}/24
```

**Check routing:**

```bash
ip route
# Shows routing table
# Verifies gateway is configured
```

**Test connectivity:**

```bash
ping -c 3 {server_ip}
ping -c 3 {gateway_ip}
ping -c 5 8.8.8.8
ping -c 5 google.com
nslookup google.com -or- dig google.com
# Should always succeed
```

**Test from host machine:**

```bash
# Ping server
ping {server_ip}
ping -c 3 {server_ip}
```

## Security Configuration

### SSH Security

### Step 1: Configure SSH

```bash
# Backup original configuration
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
# Allows rollback if something breaks

# Edit SSH configuration
sudo nano /etc/ssh/sshd_config
# sshd_config: SSH daemon (server) configuration
# Different from ssh_config (client configuration)
# Located in /etc/ssh/
```

**Key settings modifications:**

```bash
Port 2222
# Default: Port 22
# Change to: Port 2222
# Why: Reduces automated attack noise

PermitRootLogin no
# Default: PermitRootLogin prohibit-password
# Change to: PermitRootLogin no
# WHY CRITICAL:
# - root has unlimited system privileges
# - Common target for attackers (well-known username)
# - No accountability (can't track which admin did what)
# - Use sudo instead (logged and controlled)
# - Best practice: Never allow root login remotely

PubkeyAuthentication yes
# Enable SSH key-based authentication
# More secure than passwords (2048-4096 bit keys)
# Keys can't be brute-forced like passwords
# Private key stays on your machine (never transmitted)
# Required for luffy user

PasswordAuthentication yes
# Allow password authentication
# Needed for zoro user (project requirement)
# In production, often set to 'no' (keys only)
# Trade-off: Convenience vs Security

DenyUser nami
# Deny nami from SSH (can still use FTP)

Match User luffy
   PasswordAuthentication no
   PubkeyAuthentication yes
# Force luffy to use keys only

```

**Restart SSH service:**

```bash
sudo systemctl restart ssh
# systemctl: System control (manages services)
# restart: Stop then start service
# ssh: Service name (Ubuntu/Debian use 'ssh', not 'sshd')
```

**Service management commands:**

```bash
# Check status
sudo systemctl status ssh
# Shows: active/inactive, PID, recent logs

# Stop service
sudo systemctl stop ssh
# Disconnects all SSH sessions!

# Start service
sudo systemctl start ssh

# Restart (stop + start)
sudo systemctl restart ssh

# Reload config without disconnecting sessions
sudo systemctl reload ssh

# Enable on boot
sudo systemctl enable ssh
# Auto-start when system boots

# Disable on boot
sudo systemctl disable ssh
```

**Verify SSH is running on new port:**

```bash
sudo ss -tulpn | grep ssh
# ss: Socket statistics (replaced older 'netstat')
# -t: TCP sockets
# -u: UDP sockets
# -l: Listening sockets (servers)
# -p: Show process
# -n: Numeric (don't resolve hostnames/ports)
# grep ssh: Filter for SSH
```

**Test SSH configuration:**

```bash
# Test config syntax without restarting
sudo sshd -t
# -t: Test mode
# If errors, shows them
# If OK, silent (exit code 0)

# Verbose test
sudo sshd -t -f /etc/ssh/sshd_config
# -f: Specify config file
# Useful for testing alternate configs
```

### Step 2: Firewall Configuration (UFW)

**How firewall protects our server:**

```bash
Internet
   │
   │ (All traffic)
   ▼
┌─────────────────────────────────┐
│    FIREWALL (UFW/iptables)      │
│                                 │
│  Default: DENY all incoming     │
│                                 │
│  Allow Rules:                   │
│  ✓ Port 2222/tcp (SSH)          │
│  ✓ Port 80/tcp (HTTP)           │
│  ✓ Port 21/tcp (FTP)            │
│                                 │
│  Blocked:                       │
│  ✗ Port 3306/tcp (MySQL)        │
│  ✗ Port 22/tcp (old SSH)        │
│  ✗ All other ports              │
└──────────┬──────────────────────┘
           │
           ▼
    Ubuntu Server
    (Services: SSH, Apache, MySQL, FTP)
```

**UFW (Uncomplicated Firewall):**

- Frontend for iptables (Linux firewall)
- User-friendly interface
- Default on Ubuntu
- Stateful firewall capabilities
- Simpler syntax than iptables

**UFW setup:**

```bash
# 1. Check current status (should be inactive initially)
sudo ufw status

# 2. Set default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 3. Allow SSH (CRITICAL - do this first!)
sudo ufw allow 2222/tcp
# Or allow from specific IP only (more secure):
# sudo ufw allow from 192.168.1.50 to any port 2222

# 4. Allow web traffic
sudo ufw allow 80/tcp

# 5. Allow FTP
sudo ufw allow 21/tcp
sudo ufw allow 20/tcp  # Optional: for active FTP

# 6. Enable firewall
sudo ufw enable
# Prompts: "Command may disrupt existing ssh connections. Proceed with operation (y|n)?"
# Answer: y

# 7. Verify rules
sudo ufw status verbose
```

**Manage UFW Commands:**

```bash
# Disable firewall
sudo ufw disable
# ⚠️ All protection removed!

# Reset firewall (delete all rules)
sudo ufw reset
# Start fresh

# Reload firewall
sudo ufw reload
# Applies rule changes

# Check rule exists
sudo ufw status | grep 2222
```

**Testing firewall:**

**From another machine on network:**

```bash
# Test open port (should connect)
nc -zv {server_ip} 2222
# -z: Zero-I/O mode (scan only)
# -v: Verbose

# Expected output:
# Connection to {server_ip} 2222 port [tcp/*] succeeded!

# Test closed port (should fail)
nc -zv {server_ip} 3306

# Expected output:
# nc: connect to {server_ip} port 3306 (tcp) failed: Connection refused
```

**Test from VM itself:**

```bash
# Check what's listening
sudo ss -tulpn
```

---

## User Management

**View user information:**

```bash
# See your own info
id
# Output: uid=1000(miourjdi) gid=1000(miourjdi) groups=1000(miourjdi),27(sudo)

# See another user
id luffy

# View all users
cat /etc/passwd
```

**Types of users:**

**1. Root (UID 0):**

```bash
username: root
UID: 0
Privileges: UNLIMITED
Purpose: System administration
Risk: Unrestricted access, major security risk
```

**Why not use root directly?**

- No accountability (can't track who did what)
- No safety net (one wrong command = destroyed system)
- Common attack target (everyone knows the username)
- Best practice: Use sudo instead

**2. System users (UID 1-999):**

```bash
www-data (UID 33): Runs Apache web server
mysql (UID 111): Runs MySQL database
ftp (UID 115): Runs FTP server
nobody (UID 65534): Unprivileged tasks
```

**Purpose:**

- Run services with minimal privileges
- If service is compromised, damage is limited
- Can't login interactively (no shell)
- Principle of least privilege

**3. Regular users (UID 1000+):**

```bash
miourjdi (UID 1000): Main admin user
luffy (UID 1001): Admin user with SSH key
zoro (UID 1002): Regular user
nami (UID 1003): Service user for FTP
```

**View user database:**

```bash
cat /etc/passwd
# Format: username:x:UID:GID:comment:home:shell
```

**Password file:**

```bash
sudo cat /etc/shadow
# Encrypted passwords (only root can read)
```

**Groups:**

```bash
# View groups
cat /etc/group

# Check user's groups
groups luffy
```

**Important groups:**

- `sudo`: Can run commands as root
- `www-data`: Web server files
- `adm`: View logs
- `dialout`: Serial port access
- `plugdev`: USB devices

### Creating Users

**1. Create luffy (Admin with SSH Key):**

```bash
# Create user
sudo adduser luffy
# adduser: High-level user creation
# Prompts for: password, full name, room number, etc.
```

**Files created:**

```bash
/home/luffy/              ← Home directory
/home/luffy/.bashrc       ← Bash configuration
/home/luffy/.profile      ← Login profile
/etc/passwd               ← User entry added
/etc/shadow               ← Password hash added
/etc/group                ← Group entry added
```

```bash
# Add to sudo group
sudo usermod -aG sudo luffy
# usermod: Modify user account
# -a: Append (don't remove from other groups)
# -G: Supplementary groups (additional groups)
# sudo: Group name (members can use sudo)
```

**Understanding groups:**

```bash
Primary group (GID):
- luffy (GID 1001)
- Files created by luffy are owned by group luffy

Supplementary groups:
- sudo (GID 27)
- luffy can use sudo to run commands as root
```

**Verify groups:**

```bash
groups luffy
# Output: luffy : luffy sudo
#         user   primary  supplementary

id luffy
# Output: uid=1001(luffy) gid=1001(luffy) groups=1001(luffy),27(sudo)
```

**Setup SSH key for luffy:**

```bash
# Switch to luffy user
sudo su - luffy
# su: Switch user
# -: Login shell (load user's environment)
# Alternative: sudo -u luffy -i

# Create .ssh directory
mkdir -p ~/.ssh
# -p: Create parent directories if needed
# ~: Shortcut for home directory (/home/luffy)
# Creates: /home/luffy/.ssh

chmod 700 ~/.ssh
# 700: rwx------
# Owner (luffy): read, write, execute
# Group: no permissions
# Others: no permissions

# Create authorized_keys file
nano ~/.ssh/authorized_keys
# This file stores public keys
# Each line = one public key
# Format: ssh-rsa AAAAB3Nza... comment


'Paste PUBLIC key here (generated)'


chmod 600 ~/.ssh/authorized_keys
# 600: rw-------
# Owner (luffy): read, write
# Group: no permissions
# Others: no permissions
# SSH requirement: authorized_keys must not be world-readable

exit
```

**Generate SSH key:**

```bash
# Generate key pair
ssh-keygen -t rsa -b 4096 -C "luffy@server"
# -t rsa: Use RSA algorithm
# -b 4096: Key size (bits) - 4096 is very secure
# -C "comment": Comment (identifies key)
```

**Test SSH connection:**
**From Host:**

```bash
ssh -i luffy_key -p 2222 luffy@{server_ip}
# -i: Identity file (private key)
# -p: Port number
```

**2. Create zoro (Regular User, Password Auth):**

```bash
sudo adduser zoro
# Prompts for password
# Enter a strong password
```

**Do NOT add to sudo group:**

```bash
# Verify zoro is NOT in sudo group
groups zoro
# Output: zoro : zoro (only member of own group)

# Test: zoro cannot sudo
sudo -u zoro sudo whoami
# Output: zoro is not in the sudoers file.  This incident will be reported.
```

**Test SSH as zoro:**

```bash
# From host
ssh -p 2222 zoro@{server_ip}
# Should prompt for password
# Enter zoro's password
```

**3. Create nami (FTP Service Account):**

```bash
sudo adduser nami
# Enter password
# This user is for FTP only
```

**User test:**

```bash
# List users
cat /etc/passwd | grep -E 'miourjdi|luffy|zoro|nami'

# Check groups
groups mioutjdi
groups luffy
groups zoro
groups nami

# Check sudo access
sudo -l -U miourjdi  # Has sudo
sudo -l -U luffy  # Has sudo
sudo -l -U zoro   # No sudo
sudo -l -U nami   # No sudo

# Test user logins
# As miourjdi (should work)
ssh -p 2222 miourjdi@{server_ip}

# As luffy (should work with key)
ssh -i luffy_key -p 2222 luffy@{server_ip}

# As zoro (should work with password)
ssh -p 2222 zoro@{server_ip}

# As nami (should work with password)
ssh -p 2222 nami@{server_ip}
```

## Services Configuration

### FTP Server (vsftpd)

**What is FTP?**

FTP (File Transfer Protocol) is a network protocol used to transfer files between client and server.

**FTP characteristics:**

```bash
Protocol: FTP
Port: 21 (control), 20 (data)
Security: Unencrypted (credentials sent in plaintext)
Speed: Fast for file transfers
Use case: File sharing, backups
Modern alternative: SFTP (SSH File Transfer Protocol)
```

**FTP modes:**

**1. Active FTP:**

```bash
Client connects to server port 21 (control)
Server connects back to client on port 20 (data)

Problem: Client firewall often blocks incoming connection
```

**2. Passive FTP:**

```bash
Client connects to server port 21 (control)
Client connects to server on high port (data)

Better: Works through firewalls
```

**Why vsftpd?**

- "Very Secure FTP Daemon"
- Lightweight and fast
- Good security features (chroot, user restrictions)
- Default FTP server for Ubuntu
- Well-documented

### Step 1: Install vsftpd

```bash
sudo apt update
# Updates package index
# Connects to Ubuntu repositories
# Downloads latest package information
# Always run before installing packages

sudo apt install vsftpd -y
# apt: Advanced Package Tool (package manager)
# install: Install package
# vsftpd: Package name
# -y: Automatically answer "yes" to prompts (non-interactive)
```

**What gets installed:**

```bash
/usr/sbin/vsftpd           ← FTP server binary
/etc/vsftpd.conf           ← Configuration file
/etc/pam.d/vsftpd          ← Authentication config
/lib/systemd/system/vsftpd.service  ← Systemd service file
```

**Verify installation:**

```bash
vsftpd -v
# Shows version: vsftpd: version 3.0.5

systemctl status vsftpd
# Shows service status (should be running)
```

### Step 2: Configure vsftpd

```bash
# Backup original config
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.backup

# Edit configuration
sudo nano /etc/vsftpd.conf
```

**Configuration for bridged network:**

```conf
# Basic settings
listen=NO
listen_ipv6=YES
# IMPORTANT: Only ONE can be YES!
# listen_ipv6=YES creates dual-stack socket (handles IPv4 and IPv6)
# If both YES → conflict, service fails to start

anonymous_enable=NO
# Disable anonymous FTP
# Anonymous FTP allows login without password
# SECURITY RISK: Anyone can access
# Should always be NO in production

local_enable=YES
# Allow local users (luffy, zoro, nami) to login
# Local users = system accounts (/etc/passwd)
# Required for user-based FTP access

write_enable=NO
# Disable write operations globally
# Users can only download (read-only)
# WHY? Backup directory should be read-only for nami
# Prevents accidental deletion or modification

local_umask=022
# Default permissions for created files
# 022 = rw-r--r-- (644)
# Owner: read/write, Others: read-only

dirmessage_enable=YES
# Display directory messages
# If .message file exists, show contents

use_localtime=YES
# Use local time (not UTC)
# Better for logs and timestamps

xferlog_enable=YES
# Enable transfer logging
# Logs uploads/downloads to /var/log/vsftpd.log

connect_from_port_20=YES
# Use port 20 for data connections (active mode)
# Standard FTP behavior

# Chroot (jail) configuration
chroot_local_user=YES
# Restrict users to their home directory
# "Jail" users - can't access /etc, /var, other users' homes
# Security: Limits damage if account compromised

allow_writeable_chroot=YES
# Allow chroot even if directory is writable
# vsftpd requirement (without this, service fails)
# Normally vsftpd refuses writable chroot (security)
# We override because we trust our users

# Security
secure_chroot_dir=/var/run/vsftpd/empty
# Empty directory for security
# vsftpd uses for privilege separation
# Should exist and be empty

pam_service_name=vsftpd
# Use PAM for authentication
# PAM: Pluggable Authentication Modules
# Handles password verification

# User restrictions
userlist_enable=YES
# Enable user list
# Controls who can login

userlist_file=/etc/vsftpd.userlist
# Path to user list file
# List of allowed users

userlist_deny=NO
# NO = whitelist (only listed users allowed)
# YES = blacklist (listed users denied)
# Whitelist is more secure (explicit allow)

# Local root (where users start)
local_root=/backup
# All FTP users start in /backup directory
# Restricts nami to backup directory
# Combined with chroot, users can't escape /backup
```

**Restart vsftpd:**

```bash
sudo systemctl restart vsftpd
# Applies configuration changes

# Check status
sudo systemctl status vsftpd
# Should show: active (running)

# Enable on boot
sudo systemctl enable vsftpd
# Ensures FTP starts automatically after reboot
```

**Create FTP user list:**

```bash
echo "nami" | sudo tee /etc/vsftpd.userlist
# Creates user list file
# Only nami is allowed to FTP
# tee: Writes to file with sudo privileges
```

**Verify user list:**

```bash
cat /etc/vsftpd.userlist
# Should show: nami
```

**Set backup directory permissions:**

```bash
# Ensure /backup exists
sudo mkdir -p /backup

# Set ownership
sudo chown root:root /backup
# Owner: root (can't be modified by nami)

# Set permissions
sudo chmod 755 /backup
# 755: rwxr-xr-x
# Owner (root): read, write, execute
# Others: read, execute (can't write)
```

**Allow FTP through firewall:**

```bash
sudo ufw allow 21/tcp
# Allow FTP control connection

# If using passive mode:
sudo ufw allow 40000:40100/tcp
# Allow passive port range
```

### Step 3: Test FTP Access

**Test locally on server:**

```bash
# Install FTP client if not present
sudo apt install ftp -y

# Test FTP connection
ftp localhost
```

**Verify FTP logs:**

```bash
sudo tail -f /var/log/vsftpd.log
# Real-time FTP activity log
# Shows: connections, uploads, downloads
```

---

### MySQL Database

**What is MySQL?**

MySQL is a relational database management system (RDBMS) that uses SQL (Structured Query Language).

**Key concepts:**

**Database:**

- Collection of related data
- Organized in tables

**Table:**

- Structured data with rows and columns
- Example: wp_posts, wp_users

**SQL:**

- Language to interact with database
- Commands: SELECT, INSERT, UPDATE, DELETE

### Step 1: Install MySQL

```bash
sudo apt install mysql-server -y
# Installs MySQL server and client tools
# Default port: 3306
# Default config: /etc/mysql/
```

**What gets installed:**

```bash
/usr/bin/mysql              ← Client command
/usr/sbin/mysqld            ← Server daemon
/etc/mysql/my.cnf           ← Main config
/etc/mysql/mysql.conf.d/    ← Additional configs
/var/lib/mysql/             ← Database files
/var/log/mysql/             ← Log files
```

**Verify installation:**

```bash
mysql --version
# mysql  Ver 8.0.35 for Linux on x86_64 (Ubuntu)

sudo systemctl status mysql
# Should show: active (running)
```

### Step 2: Secure MySQL Installation

```bash
sudo mysql_secure_installation
# Security script that hardens MySQL
# Should be run on all MySQL installations
```

**Secure installation prompts:**

```bash
1. VALIDATE PASSWORD component
Would you like to setup VALIDATE PASSWORD component? (Press y|Y for Yes): y

2. Password validation policy
Please set the password validation strength:
0 = LOW    Length >= 8
1 = MEDIUM Length >= 8, numeric, mixed case, special characters
2 = STRONG Length >= 8, numeric, mixed case, special characters, dictionary file

Enter 0, 1 or 2: 1

3. Set root password
New password: [enter strong password]
Re-enter new password: [confirm password]

4. Remove anonymous users
Remove anonymous users? (Press y|Y for Yes): y
# Anonymous users can login without password
# SECURITY RISK - always remove

5. Disallow root login remotely
Disallow root login remotely? (Press y|Y for Yes): y
# Root should only be accessible from localhost
# Critical security measure

6. Remove test database
Remove test database and access to it? (Press y|Y for Yes): y
# Test database accessible to anyone
# Not needed in production

7. Reload privilege tables
Reload privilege tables now? (Press y|Y for Yes): y
# Makes changes take effect immediately
```

### Step 3: Configure MySQL to Listen Locally Only

**Why limit MySQL to localhost?**

```bash
Scenario: MySQL accessible from network

Attacker:
1. Scans network for MySQL (port 3306)
2. Finds server: {server_ip}:3306
3. Attempts brute force on 'root' user
4. Exploits MySQL vulnerability
5. Accesses database

Prevention:
Bind MySQL to 127.0.0.1 (localhost only)
```

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
# Main MySQL server configuration
# Located in /etc/mysql/mysql.conf.d/
```

**Find and verify this line:**

```conf
bind-address = 127.0.0.1
# MySQL only accepts connections from localhost
# Not accessible from 192.168.1.50 or internet
# Web server and MySQL on same machine (both can use localhost)
```

**Understanding bind-address:**

```bash
bind-address = 0.0.0.0
# Listen on ALL network interfaces
# Accessible from: localhost, {server_ip}, internet
# SECURITY RISK for database

bind-address = 127.0.0.1
# Listen ONLY on loopback interface
# Accessible from: localhost ONLY
# ✓ SECURE: Database not accessible from network

bind-address = {server_ip}
# Listen ONLY on specific IP
# Accessible from network but not internet
# Moderate security
```

**Restart MySQL:**

```bash
sudo systemctl restart mysql

# Check status
sudo systemctl status mysql
```

**Verify MySQL is listening on localhost only:**

```bash
sudo ss -tulpn | grep :3306
```

### Step 4: Create WordPress Database and User

**Why not use root for WordPress?**

```bash
Using root:
- Has ALL privileges on ALL databases
- If WordPress compromised, attacker gets full database access
- Can drop databases, create users, modify mysql system tables
- Violates principle of least privilege

Using wp_user:
- Has privileges ONLY on wordpress_db
- If WordPress compromised, attacker limited to one database
- Cannot affect other databases or create users
- ✓ Proper security practice
```

```bash
# Login to MySQL as root
sudo mysql
# On Ubuntu, root can use sudo without password
# Alternative: mysql -u root -p
```

**MySQL prompt:**

```bash
mysql>
```

**Create database:**

```sql
CREATE DATABASE wordpress_db;
```

**Create MySQL user:**

```sql
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
```

**Explanation:**

- `CREATE USER`: Create new MySQL user
- `'wp_user'`: Username (single quotes)
- `@'localhost'`: Can ONLY connect from localhost (security)
- `IDENTIFIED BY 'password'`: Sets password
- **Why @'localhost'?**: Prevents remote access to this user

```sql
'wp_user'@'localhost'
# Can connect from: localhost only
# mysql -h localhost -u wp_user -p ✓
# mysql -h {server_ip} -u wp_user -p ✗

'wp_user'@'%'
# Can connect from: ANYWHERE
# ⚠️ SECURITY RISK - avoid in production
```

**Grant privileges:**

```sql
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
```

**Explanation:**

- `GRANT`: Give permissions
- `ALL PRIVILEGES`: Full access (SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, etc.)
- `ON wordpress_db.*`: On all tables in wordpress_db
- `TO 'wp_user'@'localhost'`: To this specific user

**Reload privileges:**

```sql
FLUSH PRIVILEGES; (reload pivileges tables from grant tables, so they take effect immediately)
```

**Exit MySQL:**

```sql
EXIT;
```

### Step 5: Verify Database and User

**Check database was created:**

```bash
sudo mysql -e "SHOW DATABASES;"
# -e: Execute SQL and exit
```

**Expected output:**

```bash
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| wordpress_db       | ← Our database
+--------------------+
```

**Check user was created:**

```bash
sudo mysql -e "SELECT User, Host FROM mysql.user WHERE User='wp_user';"
```

**Expected output:**

```bash
+---------+-----------+
| User    | Host      |
+---------+-----------+
| wp_user | localhost |
+---------+-----------+
```

**Test user login:**

```bash
mysql -u wp_user -p
```

**Test user privileges:**

```sql
USE wordpress_db;
# Should succeed

SHOW TABLES;
# Empty set (no tables yet - WordPress will create them)

CREATE TABLE test (id INT);
# Should succeed (has CREATE privilege)

DROP TABLE test;
# Should succeed (has DROP privilege)

USE mysql;
# ERROR: Access denied
# ✓ Correct: wp_user can't access mysql database

EXIT;
```

**View user privileges:**

```bash
sudo mysql -e "SHOW GRANTS FOR 'wp_user'@'localhost';"
```

**Verify bind-address (MySQL not accessible remotely):**

```bash
# From another machine, this should FAIL:
mysql -h {server_ip} -u wp_user -p
# ERROR: Can't connect to MySQL server on '{server_ip}' (110)
```

**Check MySQL configuration:**

```bash
# Show all MySQL settings
sudo mysql -e "SHOW VARIABLES LIKE 'bind%';"

# Expected:
# bind_address | 127.0.0.1
```

---

## Apache Web Server

### Step 1: Install Apache and PHP

```bash
sudo apt update
# Update package index again (we might have missed some dependencies)

# Install Apache web server
sudo apt install apache2 -y

# Install PHP and required modules
sudo apt install php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip wget unzip -y
```

**Package breakdown explained:**

- `apache2`: The web server software (handles HTTP requests).
- `php`: The PHP programming language (used by WordPress).
- `libapache2-mod-php`: Module that allows Apache to process PHP files.
- `php-mysql`: Extension allowing PHP to connect to MySQL databases.
- `php-curl`: Allows PHP to make web requests (API calls, updates).
- `php-gd`: Image manipulation library (themes, uploads).
- `wget` & `unzip`: Tools to download and extract WordPress files.

**Verify PHP version:**

```bash
php -v
# Should show something like: PHP 8.1.x or 8.2.x
```

**Restart Apache to load PHP module:**

```bash
sudo systemctl restart apache2
sudo systemctl enable apache2
# Enable: Auto-start Apache on boot
```

**Test Apache:**

```bash
curl http://localhost/
# Should return default Apache HTML page
```

### Step 2: Configure Firewall for HTTP

```bash
sudo ufw allow 80/tcp
# Allow incoming TCP traffic on port 80 (HTTP)
# This is standard for websites

# Verify firewall status
sudo ufw status
# Should show:
# 2222/tcp ALLOW
# 80/tcp ALLOW
# 21/tcp ALLOW
```

---

## WordPress Installation

### Step 1: Download WordPress Files

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
# Extracts folder named 'wordpress'
```

### Step 2: Move Files to Web Root

```bash
# Copy WordPress files to Apache's directory
sudo cp -r wordpress/* /var/www/html/
sudo rm -rf wordpress
# Clean up temporary extraction folder

# Remove default Apache index
sudo rm /var/www/html/index.html

# Set correct ownership
sudo chown -R www-data:www-data /var/www/html/
# www-data is the Apache user
# Recursive (-R): change all files inside
# Permission check: ls -la /var/www/html/
```

### Step 3: Configure Database Connection

```bash
cd /var/www/html/
sudo cp wp-config-sample.php wp-config.php
# Create working config file from sample
```

**Edit wp-config.php:**

```bash
sudo nano wp-config.php
```

**Locate database settings (around line 19):**

```php
define( 'DB_NAME',     'database_name_here' );
define( 'DB_USER',     'username_here' );
define( 'DB_PASSWORD', 'password_here' );
define( 'DB_HOST',     'localhost' );
define( 'DB_CHARSET',  'utf8mb4' );
define( 'DB_COLLATE',  '' );
```

### Step 4: Add Security Keys

Visit [https://api.wordpress.org/secret-key/1.1/salt/] in your browser.
Copy the entire block of code provided.

In `nano`, locate the `AUTH_KEY` section and paste the copied code over it:

```php
/** Authentication Unique Keys and Salts. */
define('AUTH_KEY',         'random_string_1...');
define('SECURE_AUTH_KEY',  'random_string_2...');
// ... etc
```

**Why is this important?**
These strings encrypt your session cookies. Without unique keys, attackers could potentially hijack logged-in sessions across different WordPress installations using the same keys.

### Step 5: Protect wp-config.php

This is critical for security. You never want visitors to see your database password.

```bash
# File level protection
sudo chmod 640 wp-config.php

640 = rw-r-----
      │  │  │
      │  │  └─ Others: no access
      │  └──── Group (www-data): read
      └─────── Owner (www-data): read, write
      
# edit Apache vhost config
sudo nano /etc/apache2/sites-available/000-default.conf
```

**Add to `<VirtualHost *:80>` section:**

```bash
<VirtualHost *:80>
    # ... other settings ...

    # PROTECT WP-CONFIG.PHP
    <Files wp-config.php>
        Require all denied
    </Files>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

**Restart Apache to apply:**

```bash
sudo systemctl reload apache2
```

### Step 6: Access WordPress Website

```bash
http://{server_ip}/
```

**WordPress Installation Wizard:**

1. Select Language → English → Continue
2. Enter database info (usually auto-detected)
3. Site Title → Choose Admin Username/Password
4. Click "Install WordPress"
5. Log in at `http://{server_ip}/wp-admin/`

**Test Security:**
Try accessing the config file in browser:

```bash
http://{server_ip}/wp-config.php
```

**Expected Result:** 403 Forbidden (Access Denied).
If you see code instead of error → Your firewall/protection failed!

---

## Backup System

### Step 1: Create Backup Script

```bash
sudo nano /usr/local/bin/wordpress-backup.sh
```

**Paste this script:**

```bash
#!/bin/bash

# Variables
DATE=$(date +%Y-%m-%d_%H-%M-%S)
BACKUP_DIR="/backup"
DB_NAME="wordpress_db"
DB_USER="wp_user"
DB_PASS="Wordpress_db@123"
SQL_FILE="/tmp/wordpress_db_$DATE.sql"
BACKUP_FILE="$BACKUP_DIR/wordpress_db_$DATE.tar.gz"
LOG_FILE="/var/log/backup.log"

# Create MySQL dump
mysqldump -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" > "$SQL_FILE" 2>/dev/null

# Create tar archive
tar -czf "$BACKUP_FILE" -C /tmp "wordpress_db_$DATE.sql"

# Remove temporary SQL file
rm -f "$SQL_FILE"

# Log the backup
echo "$(date '+%Y-%m-%d\ %H:%M:%S') - Backup successful: $BACKUP_FILE" >> "$LOG_FILE"

# Set permissions so nami can read
chmod 644 "$BACKUP_FILE"
```

**Make executable:**

```bash
sudo chmod +x /usr/local/bin/wordpress-backup.sh
```

### Step 2: Test Manual Run

```bash
sudo /usr/local/bin/wordpress-backup.sh
ls -lh /backup/
cat /var/log/backup.log
```

### Step 3: Schedule with Cron

```bash
sudo crontab -e
```

**Add this line at the bottom:**

```cron
0 0 * * * /usr/local/bin/wordpress-backup.sh
```

**Explanation:**

- `0`: Minute (0)
- `0`: Hour (Midnight)
- `*`: Every day
- `*`: Every month
- `*`: Every day of week

---

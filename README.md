*This project has been created as part of the 42 curriculum by ncanchel.*

# Born2beRoot

## Description

**Born2beRoot** is a system administration project from the 42 curriculum. The goal is to create and configure, from scratch, a secure virtual machine running a minimal Linux server (no graphical interface), and to understand what each configuration choice implies: partitioning, encryption, users and groups, password policy, firewall, SSH, mandatory access control and services.

The final machine (hostname `ncanchel42`) features:

- An encrypted LVM setup with a dedicated partition layout
- A strict password policy and a hardened `sudo` configuration
- SSH restricted to a custom port, with root login disabled
- A firewall (UFW) that only opens the required ports
- A `monitoring.sh` script broadcast with `wall`, run by `cron` at boot and every 10 minutes
- **Bonus services**: a WordPress website served by Lighttpd with a MariaDB database, and a Netdata real-time monitoring dashboard

## Instructions

### 1. Create the virtual machine

1. Download the Debian stable `netinst` ISO.
2. In VirtualBox, create a new Linux / Debian (64-bit) VM with **2 vCPU**, **2 GB of RAM** and a **20 GB** virtual disk.
3. Install Debian without any graphical environment (only "SSH server" and "standard system utilities").
4. During the partitioning step, create the layout described below.

### 2. Network (VirtualBox port forwarding, NAT mode)

| Service  | Host port | Guest port |
|----------|-----------|------------|
| SSH      | 2424      | 4242       |
| WordPress (Lighttpd) | 8888 | 80 |
| Netdata  | 1999      | 19999      |

### 3. Connect and use

```bash
# SSH connection from the host
ssh <login>@127.0.0.1 -p 2424

# WordPress  -> http://127.0.0.1:8888
# Netdata    -> http://127.0.0.1:1999
```

Useful checks inside the VM:

```bash
lsblk                       # partitions and encrypted LVM volumes
sudo ufw status numbered    # firewall rules
sudo systemctl status ssh lighttpd mariadb netdata
sudo aa-status              # AppArmor profiles
sudo crontab -l             # monitoring job (root)
```

### 4. Signature

To submit the project, compute the signature of the virtual disk (with the VM powered off) and commit it in `signature.txt`:

```bash
sha1sum <VM_name>.vdi
```

## Project description

### Design choices

#### Operating system: Debian

I chose **Debian** because it is close to the operating system I already use for my studies, and it is easier to get started with than Rocky Linux: a large community, abundant documentation, the simple `apt` package manager and AppArmor enabled by default. Rocky Linux is more oriented toward enterprise environments and requires more experience with SELinux and `dnf`.

#### Virtual machine resources

- **2 vCPU**: enough comfort for the installation, the web stack and Netdata.
- **2 GB of RAM**: no graphical interface, so no need for more.
- **20 GB of disk**: comfortable room for the system, logs and the WordPress site.

#### Partitioning

The disk is split into two parts: a small unencrypted `/boot` partition (ext2) required to boot, and a second partition fully **encrypted (LUKS)** containing an LVM volume group named `LVMGroup`.

| Logical volume | Size | Reason |
|----------------|------|--------|
| `/boot` (ext2, outside LVM) | ~500 MB | Needed to boot before decryption |
| `root` (`/`) | 5 GB | Generous system space |
| `swap` | 2 GB | Same size as the RAM |
| `home` | remaining space | Personal space, the most important one for the user |
| `var` | 3 GB | Ensures programs, packages and databases run without issues |
| `srv` | 1 GB | Data served by the web server |
| `tmp` | 1 GB | Temporary files |
| `var-log` | 1 GB | Logs kept separate so they cannot fill the system |

Splitting `/var`, `/var/log` and `/tmp` isolates the volumes that grow quickly, so an overflow in one of them does not freeze the whole system.

#### Security policies

- **Passwords** (`libpam-pwquality` + `/etc/login.defs`): expiration after 30 days, minimum 2 days between changes, warning 7 days before expiry; minimum length of 10 characters with uppercase, lowercase and a digit; no more than 3 identical consecutive characters; must not contain the username; at least 7 characters different from the previous password (not applied to root); the policy also applies to root.
- **sudo**: limited to 3 attempts, custom error message, every command logged (input and output) in `/var/log/sudo/`, TTY mode required, restricted `secure_path`.
- **SSH**: listens on port `4242`, root login disabled.
- **Firewall (UFW)**: active at startup, default deny incoming, only the required ports are allowed (see Services).
- **Mandatory access control**: AppArmor enabled at startup.

#### User management

- A non-root user with my login, member of the `sudo` and `user42` groups.
- The hostname follows the format `<login>42` (`ncanchel42`).
- The password policy above applies to all users.

#### Services installed

| Package / service | Role |
|-------------------|------|
| `sudo`, `apt` | Privilege management and package management |
| `vim` | Comfortable text editor |
| `ufw` | Firewall (SSH on 4242, HTTP on 80, Netdata on 19999) |
| `libpam-pwquality` | Password quality enforcement |
| `openssh-server` | Remote access on port 4242 |
| `lighttpd` | Lightweight web server hosting the WordPress site (port 80) |
| `mariadb-server` | Database for WordPress |
| `php` + extensions | Needed by WordPress |
| `netdata` | Real-time monitoring dashboard (port 19999) |
| `cron` | Runs the monitoring script |

#### Monitoring script

`monitoring.sh` is run by root's `crontab` **at boot and every 10 minutes**, and broadcasts its output to all terminals with `wall`. It displays: the architecture and kernel, the number of physical CPUs and vCPUs, RAM and disk usage, CPU load, the date of the last boot, whether LVM is active, the number of established TCP connections, the number of logged users, the IPv4 and MAC address, and the number of commands executed with `sudo`.

### Comparisons

#### Debian vs Rocky Linux

| | Debian | Rocky Linux |
|---|---|---|
| Origin | Independent community distribution | RHEL-compatible, community rebuild |
| Package manager | `apt` / `.deb` | `dnf` / `.rpm` |
| Release cycle | Stable release roughly every 2 years | Follows RHEL, ~10 years of support |
| Default MAC | AppArmor | SELinux |
| Default firewall | None (UFW or nftables to install) | firewalld |
| Advantages | Easy to learn, huge package repository, great documentation, stable | Enterprise-grade, very long support, strong security by default |
| Disadvantages | Older package versions, shorter support per release | Steeper learning curve (SELinux), fewer packages in base repos |

#### AppArmor vs SELinux

| | AppArmor | SELinux |
|---|---|---|
| Model | Path-based profiles | Label-based (security contexts) |
| Complexity | Simple, readable profiles | Very granular but complex |
| Default on | Debian, Ubuntu | Rocky, RHEL, Fedora |
| Advantage | Quick to set up and maintain | Finer and more powerful isolation |
| Drawback | Less granular | Steep learning curve, harder to debug |

#### UFW vs firewalld

| | UFW | firewalld |
|---|---|---|
| Philosophy | "Uncomplicated Firewall": simple front-end for iptables/nftables | Zone-based dynamic firewall |
| Configuration | Simple rules (`ufw allow 4242`) | Zones, services and rich rules (`firewall-cmd`) |
| Changes | Reload needed for some changes | Runtime changes without dropping connections |
| Default on | Debian / Ubuntu (optional) | Rocky / RHEL |
| Best for | Single servers, quick and readable setups | Complex networks, multiple interfaces |

#### VirtualBox vs UTM

| | VirtualBox | UTM |
|---|---|---|
| Platforms | Windows, Linux, macOS (Intel) | macOS only (Intel and Apple Silicon) |
| Technology | Own hypervisor (x86 virtualization) | QEMU / Apple Virtualization framework |
| Apple Silicon | Limited support | Native support (ARM) and x86 emulation |
| Licence | Open source (GPLv3) | Open source, free outside the App Store |
| Advantage | Mature, snapshots, advanced networking, easy port forwarding | Lightweight, native on Mac M-series |
| Drawback | Heavier, less suited to ARM Macs | Fewer features, x86 emulation is slow |

## Resources

### References

- [Debian Administrator's Handbook](https://debian-handbook.info/)
- [Debian Wiki](https://wiki.debian.org/)
- [Rocky Linux Documentation](https://docs.rockylinux.org/)
- [AppArmor on the Debian Wiki](https://wiki.debian.org/AppArmor)
- [SELinux User's and Administrator's Guide (Red Hat)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index)
- [UFW on the Ubuntu documentation](https://help.ubuntu.com/community/UFW)
- [firewalld documentation](https://firewalld.org/documentation/)
- [LVM and LUKS on the ArchWiki](https://wiki.archlinux.org/title/LVM)
- [`sudoers` manual](https://www.sudo.ws/docs/man/sudoers.man/)
- [`pam_pwquality` manual](https://manpages.debian.org/stable/libpam-pwquality/pam_pwquality.8.en.html)
- [OpenSSH `sshd_config` manual](https://man.openbsd.org/sshd_config)
- [Lighttpd documentation](https://redmine.lighttpd.net/projects/lighttpd/wiki)
- [WordPress Documentation](https://wordpress.org/documentation/)
- [MariaDB Knowledge Base](https://mariadb.com/kb/en/)
- [Netdata Learn](https://learn.netdata.cloud/)
- [VirtualBox Manual](https://www.virtualbox.org/manual/)
- [UTM Documentation](https://docs.getutm.app/)
- `man cron`, `man wall`, `man crontab`

### Use of AI

AI (Claude) was used as a support tool, never as a replacement for understanding the project:

- **Understanding concepts**: explanations of LVM, LUKS, AppArmor vs SELinux, UFW vs firewalld.
- **Troubleshooting**: help to diagnose configuration issues (for example the `403` error on the local WordPress access with Lighttpd).
- **Monitoring script**: help on the `crontab` / `wall` setup and the retrieval of the VM signature.
- **Documentation**: structuring and writing this README from my own technical choices.

All configurations were done, tested and understood by me.

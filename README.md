*This project has been created as part of the 42 curriculum by ncanchel.*

<div align="center">

# 🛡️ Born2beRoot

**A hardened Debian server, built from scratch inside a virtual machine.**

![Debian](https://img.shields.io/badge/OS-Debian-A81D33?logo=debian&logoColor=white)
![LVM](https://img.shields.io/badge/Storage-LVM%20%2B%20LUKS-blue)
![Firewall](https://img.shields.io/badge/Firewall-UFW-orange)
![MAC](https://img.shields.io/badge/MAC-AppArmor-green)
![Bonus](https://img.shields.io/badge/Bonus-WordPress%20%2B%20Netdata-purple)

[Description](#-description) •
[Instructions](#-instructions) •
[Project description](#-project-description) •
[Monitoring](#-monitoring-script) •
[Comparisons](#-quick-comparisons) •
[Resources](#-resources)

</div>

---

## 📖 Description

**Born2beRoot** is a system administration project from the 42 curriculum. The goal: create and configure a secure virtual machine running a minimal Linux server (no graphical interface), and understand the *why* behind every choice: partitioning, encryption, users, password policy, firewall, SSH, access control and services.

The final machine (`ncanchel42`) features:

- 🔐 An **encrypted LVM** setup with a dedicated partition layout
- 👤 A **strict password policy** and a hardened `sudo`
- 🚪 **SSH** on a custom port, root login disabled
- 🧱 A **UFW firewall** opening only the required ports
- 📡 A **`monitoring.sh`** script broadcast with `wall` at boot and every 10 minutes
- ⭐ **Bonus**: a **WordPress** site (Lighttpd + MariaDB) and a **Netdata** dashboard

---

## 🚀 Instructions

### 1. Create the VM

1. Download the Debian stable `netinst` ISO.
2. In VirtualBox, create a Linux / Debian (64-bit) VM: **2 vCPU · 2 GB RAM · 20 GB disk**.
3. Install Debian without any desktop environment (only *SSH server* and *standard system utilities*).
4. Create the partition layout described [below](#-partitioning).

### 2. Network (VirtualBox NAT port forwarding)

| Service | Host port | Guest port |
|---------|:---------:|:----------:|
| 🔑 SSH | `2424` | `4242` |
| 🌐 WordPress (Lighttpd) | `8888` | `80` |
| 📊 Netdata | `1999` | `19999` |

### 3. Connect

```bash
ssh <login>@127.0.0.1 -p 2424     # SSH from the host
# WordPress  → http://127.0.0.1:8888
# Netdata    → http://127.0.0.1:1999
```

### 4. Handy checks inside the VM

```bash
lsblk                                         # partitions & encrypted LVM
sudo ufw status numbered                      # firewall rules
sudo systemctl status ssh lighttpd mariadb netdata
sudo aa-status                                # AppArmor profiles
sudo crontab -l                               # monitoring job
```

### 5. Signature

With the VM powered off, compute the disk signature and commit it in `signature.txt`:

```bash
sha1sum <VM_name>.vdi
```

---

## 🧩 Project description

### 🖥️ Why Debian?

I chose **Debian** because it is close to the OS I already use for my studies, and it is much easier to pick up than Rocky Linux: huge community, great documentation, simple `apt`, and AppArmor enabled by default. Rocky is more enterprise-oriented and demands more experience with SELinux and `dnf`.

### ⚙️ VM resources

| Resource | Choice | Why |
|----------|--------|-----|
| 🧠 vCPU | **2** | Comfort for the web stack and Netdata |
| 💾 RAM | **2 GB** | No graphical interface, no need for more |
| 💽 Disk | **20 GB** | Comfortable room for system, logs and the website |

### 💽 Partitioning

A small unencrypted `/boot` (ext2) is needed to boot; everything else lives in a **LUKS-encrypted** LVM group named `LVMGroup`.

```text
sda
├─ sda1            /boot   (ext2, ~500 MB)
└─ sda5  🔒 LUKS
   └─ LVMGroup
      ├─ root      /          5 GB
      ├─ swap      [SWAP]     2 GB
      ├─ home      /home      remaining space
      ├─ var       /var       3 GB
      ├─ srv       /srv       1 GB
      ├─ tmp       /tmp       1 GB
      └─ var-log   /var/log   1 GB
```

- **`home` and `root`** get the most room: personal space matters, and the system needs air.
- **`var`** is generous so programs, packages and the database run without issues.
- **`/tmp` and `/var/log`** are isolated so a runaway process or log flood can't freeze the whole system.

### 🔒 Security policies

<details>
<summary><b>🔑 Password policy</b> (<code>libpam-pwquality</code> + <code>/etc/login.defs</code>)</summary>

- Expires after **30 days**, minimum **2 days** between changes, warning **7 days** before expiry
- At least **10 characters**, with an uppercase, a lowercase and a digit
- No more than **3 identical consecutive** characters
- Must **not contain the username**
- At least **7 characters different** from the old password (not enforced for root)
- The policy also applies to **root**

</details>

<details>
<summary><b>🛠️ sudo hardening</b></summary>

- Maximum **3 attempts**, custom error message
- Every command logged (input and output) in `/var/log/sudo/`
- **TTY** required, restricted `secure_path`

</details>

<details>
<summary><b>🚪 SSH, firewall & access control</b></summary>

- **SSH** listens on port `4242`, root login disabled
- **UFW** active at startup, default deny incoming, only needed ports allowed
- **AppArmor** enabled at startup

</details>

### 👥 User management

- A non-root user (my login), member of the `sudo` and `user42` groups
- Hostname following the `<login>42` format → `ncanchel42`
- Password policy applied to every user

### 📦 Services & packages

| Package | Role |
|---------|------|
| `sudo` · `apt` | Privileges and package management |
| `vim` | Comfortable editor |
| `ufw` | Firewall (4242 · 80 · 19999) |
| `libpam-pwquality` | Password quality enforcement |
| `openssh-server` | Remote access on port 4242 |
| `lighttpd` | Lightweight web server hosting WordPress |
| `mariadb-server` | WordPress database |
| `php` + extensions | Required by WordPress |
| `netdata` | Real-time monitoring dashboard |
| `cron` | Runs the monitoring script |

---

## 📡 Monitoring script

`monitoring.sh` is run by **root's crontab at boot and every 10 minutes**, and broadcast to every terminal with `wall`.

```text
Broadcast message from root@ncanchel42 (tty1) (Fri Nov 27 14:30:01 2026):

#Architecture: Linux ncanchel42 6.1.0-28-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.119-1 (2024-11-22) x86_64 GNU/Linux
#CPU physical : 1
#vCPU : 2
#Memory Usage: 112/1963MB (5.71%)
#Disk Usage: 1347/17Gb (7%)
#CPU load: 0.8%
#Last boot: 2026-11-27 14:20
#LVM use: yes
#Connections TCP : 1 ESTABLISHED
#User log: 1
#Network: IP 10.0.2.15 (08:00:27:4b:9c:e1)
#Sudo : 23 cmd
```

> ℹ️ Values are illustrative; the real output depends on the machine state.

| Line | Meaning |
|------|---------|
| `Architecture` | Kernel and OS version |
| `CPU physical` / `vCPU` | Physical processors and virtual cores |
| `Memory Usage` / `Disk Usage` | Used / total, with percentage |
| `CPU load` | Current CPU usage |
| `Last boot` | Date and time of the last reboot |
| `LVM use` | Whether LVM is active |
| `Connections TCP` | Established TCP connections |
| `User log` | Users currently logged in |
| `Network` | IPv4 address and MAC address |
| `Sudo` | Number of commands run with `sudo` |

---

## ⚖️ Quick comparisons

### 🌿 Debian vs Rocky Linux
- **Debian** → community-driven, `apt`, huge repos, easy to learn, AppArmor by default. Packages can be a bit older.
- **Rocky** → RHEL-compatible, `dnf`, ~10 years of support, SELinux and firewalld by default. Steeper learning curve.
- ✅ **My pick: Debian**, friendlier and closer to what I already use.

### 🛡️ AppArmor vs SELinux
- **AppArmor** → rules based on **file paths**, simple readable profiles, quick to maintain.
- **SELinux** → rules based on **labels**, extremely granular, but complex to configure and debug.
- ✅ **My pick: AppArmor**, the Debian default and a good balance of security and simplicity.

### 🧱 UFW vs firewalld
- **UFW** → "Uncomplicated Firewall": one-line rules (`ufw allow 4242`), ideal for a single server.
- **firewalld** → **zones** and live changes without dropping connections, built for complex networks.
- ✅ **My pick: UFW**, simple and perfectly suited to this setup.

### 📦 VirtualBox vs UTM
- **VirtualBox** → Windows, Linux and Intel Mac, mature, snapshots and easy port forwarding.
- **UTM** → macOS only, native on Apple Silicon (ARM), based on QEMU, lighter but with fewer features.
- ✅ **My pick: VirtualBox**, the standard on the school machines.

| | 🌿 Debian | 🏔️ Rocky | 🛡️ AppArmor | 🔬 SELinux | 🧱 UFW | 🔥 firewalld | 📦 VirtualBox | 🍎 UTM |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Easy to learn | ✅ | ➖ | ✅ | ❌ | ✅ | ➖ | ✅ | ✅ |
| Fine-grained control | ➖ | ✅ | ➖ | ✅ | ➖ | ✅ | ✅ | ➖ |
| Default on my setup | ✅ | | ✅ | | ✅ | | ✅ | |

---

## 📚 Resources

### 🔗 References

- [Debian Administrator's Handbook](https://debian-handbook.info/)
- [Debian Wiki](https://wiki.debian.org/) · [AppArmor](https://wiki.debian.org/AppArmor)
- [Rocky Linux Documentation](https://docs.rockylinux.org/)
- [SELinux Guide (Red Hat)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index)
- [UFW (Ubuntu community)](https://help.ubuntu.com/community/UFW) · [firewalld](https://firewalld.org/documentation/)
- [LVM on the ArchWiki](https://wiki.archlinux.org/title/LVM)
- [`sudoers` manual](https://www.sudo.ws/docs/man/sudoers.man/) · [`pam_pwquality`](https://manpages.debian.org/stable/libpam-pwquality/pam_pwquality.8.en.html) · [`sshd_config`](https://man.openbsd.org/sshd_config)
- [Lighttpd](https://redmine.lighttpd.net/projects/lighttpd/wiki) · [WordPress](https://wordpress.org/documentation/) · [MariaDB](https://mariadb.com/kb/en/) · [Netdata](https://learn.netdata.cloud/)
- [VirtualBox Manual](https://www.virtualbox.org/manual/) · [UTM Docs](https://docs.getutm.app/)
- `man cron` · `man crontab` · `man wall`

### 🤖 Use of AI

AI (Claude) was used as a support tool, never as a replacement for understanding the project:

| Task | Usage |
|------|-------|
| 🧠 Concepts | Explanations of LVM, LUKS, AppArmor vs SELinux, UFW vs firewalld |
| 🐛 Troubleshooting | Diagnosing configuration issues (e.g. the `403` on local WordPress access with Lighttpd) |
| 📡 Monitoring | `crontab` / `wall` setup and retrieving the VM signature |
| 📝 Documentation | Structuring and writing this README from my own technical choices |

All configurations were done, tested and understood by me.

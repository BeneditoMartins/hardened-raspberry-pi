# Hardened Raspberry Pi Server

A Raspberry Pi 4 turned into a hardened Linux server that I manage only through SSH from my laptop.
The server accepts logins only with my key, blocks every port it does not need, bans repeated failed logins and installs security updates by itself.

This is the final project of Module 1 (Linux) of my cloud security learning path, and the first project of my portfolio.

| | |
| --- | --- |
| **Hardware** | Raspberry Pi 4 Model B, 32 GB microSD card |
| **OS** | Raspberry Pi OS Lite (64-bit), based on Debian 13 "Trixie" |
| **Admin laptop** | Ubuntu |
| **Network** | Home network only (no port forwarding, not exposed to the internet) |
| **Hostname** | `raspberrypiserver` |

## Summary of the controls

| Area | Control |
| --- | --- |
| Accounts | Only one human admin (`benedito`, through the `sudo` group). Root password locked. |
| SSH | Keys only (Ed25519). Password login and root login disabled. Only `benedito` allowed. Max 3 tries. |
| Firewall | `ufw`: deny all incoming, allow outgoing, SSH allowed with rate limiting (`LIMIT`). |
| Brute force | `fail2ban` watches the SSH logs and bans an IP after 5 failures in 10 minutes, for 1 hour. |
| Updates | `unattended-upgrades` installs Debian security updates every day. |
| Attack surface | Only 2 programs listen on the network (`sshd`, `avahi-daemon`). Bluetooth disabled. |

---

## Phase 1 · Flash and first boot

**Goal:** Install Raspberry Pi OS Lite with the basic settings (hostname, username, password, SSH and Wi-Fi) already configured, boot the Pi, and connect to it remotely through SSH.

**Why it matters:** My microSD card had an old system from a previous project. I didn't know what was installed on it, which accounts existed or when it was last updated. A system with an unknown history can't be trusted, so I decided to erase it and start from a clean install.

**What I did:**
1. Prepared the hardware: a Raspberry Pi 4 Model B and a 32 GB microSD card.
2. Downloaded **Raspberry Pi Imager 2.x** from the official website. Imager is free software that writes Raspberry Pi OS to a storage device.
3. Chose **Raspberry Pi OS Lite (64-bit)**, which has no graphical interface, and configured it before writing: a hostname (`raspberrypiserver`), my user and password, SSH, my Wi-Fi network (SSID and password), and the time zone.
4. Inserted the microSD card into the Pi and turned it on.
5. Connected from my laptop's terminal with `ssh benedito@raspberrypiserver.local`. The prompt changed, showing I was logged in to the Pi.
6. Updated the whole system with `sudo apt update && sudo apt full-upgrade -y`.

> ⚠️ **Attention:** use **Imager 2.x** and the **Lite** version. My first attempts failed because the old Imager (1.x) wrote the settings in a format that the current Raspberry Pi OS ignores. It took me two days to find this out. See [Problems I faced](#problems-i-faced).

**Proof:**

![First SSH login](phase1-01-first-ssh-login.png)
![System fully updated](phase1-02-system-fully-updated.png)

---

## Phase 2 · Accounts and least privilege

**Goal:** Know exactly who can log in to the server and who can use `sudo`.

**Why it matters:** Least privilege. Every account that can log in, and every admin, is a possible way in. On a server, I must be able to explain each one.

**What I found:**

| Account | Can log in? | Admin (`sudo`)? | How I checked |
| --- | --- | --- | --- |
| `root` | Has a shell, but the password is **locked** (`L`) | Yes | `sudo passwd -S root` |
| `benedito` | Yes | Yes, through the `sudo` group: `(ALL : ALL) ALL` | `getent group sudo`, `sudo -l` |

- Only these two accounts have a real login shell (`grep -vE '(/nologin\|/false\|/sync)$' /etc/passwd`).
- `/etc/sudoers.d/` has 4 files, all with `Defaults` lines only: **no user rules and no `NOPASSWD`**.
- One of them, `timestamp_type=global`, means that after I type my password for `sudo` once, it is not asked again for a few minutes **in all my terminals**.
- `sudo` asks for my password.

**Proof:**

![sudo rights](phase2-01-sudo-rights.png)
![Accounts with a login shell](phase2-02-accounts-with-login-shell.png)
![sudo group members](phase2-03-sudo-group-members.png)
![sudoers.d rules](phase2-04-sudoers-d-rules.png)
![Root password locked](phase2-05-root-password-locked.png)

---

## Phase 3 · SSH keys only

**Goal:** Log in only with my key, and make the server refuse passwords and root.

**Why it matters:** Bots on the internet try thousands of passwords per minute. A key can't be guessed, and the private key never leaves my laptop.

**What I did:**
1. Created an **Ed25519 key pair on my laptop** (with a passphrase): `ssh-keygen -t ed25519 -C "laptop-to-elite-pi"`.
2. Installed the public key on the Pi: `ssh-copy-id benedito@raspberrypiserver.local`.
3. Created [`configs/01-hardening.conf`](configs/01-hardening.conf) in `/etc/ssh/sshd_config.d/`:

| Setting | What it does |
| --- | --- |
| `PasswordAuthentication no` | refuses password login |
| `KbdInteractiveAuthentication no` | closes another way to type a password |
| `PermitRootLogin no` | nobody can log in as root over SSH |
| `PubkeyAuthentication yes` | allows key login |
| `AllowUsers benedito` | only my user can log in over SSH |
| `MaxAuthTries 3` | at most 3 failed attempts per connection |

4. Checked the syntax (`sudo sshd -t`), restarted the service (`sudo systemctl restart ssh`) and verified the **active** configuration with `sudo sshd -T`.
5. Tested from a **second terminal**, keeping the first session open in case something went wrong.

**Why the file name starts with `01`:** OpenSSH uses the **first** value it reads for each setting, and the files in `sshd_config.d` are read in alphabetical order. A low number makes my hardening win.

**Proof:** the server now offers only `publickey`, accepts my key (same fingerprint as the one `ssh-keygen` created), and refuses a login without a key with `Permission denied (publickey)`.

![ssh-keygen](phase3-01-ssh-keygen.png)
![ssh-copy-id](phase3-02-ssh-copy-id.png)
![Server accepts public key only](phase3-03-server-accepts-publickey-only.png)
![Password login denied](phase3-04-password-login-denied.png)

---

## Phase 4 · Firewall

**Goal:** Block every incoming connection except SSH.

**Why it matters:** Defense in depth. If I install something later that opens a port by mistake, the firewall keeps it closed to the network until I decide to open it.

**What I did:**

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit OpenSSH
sudo ufw enable
sudo ufw status verbose
```

The SSH rule was added **before** `ufw enable`. A default-deny firewall without an SSH rule would cut my own connection.

**ALLOW vs LIMIT:** `ALLOW` always lets the connection in. `LIMIT` also lets it in, but blocks an address that opens too many connections in a short time (6 in 30 seconds), which slows down brute-force attacks.

**Proof:** the firewall is active with `deny (incoming)`, `allow (outgoing)` and `22/tcp LIMIT IN` for IPv4 and IPv6, and a new SSH login still works.

![ufw policies and enable](phase4-01-ufw-policies-and-enable.png)
![ufw status](phase4-02-ufw-status-verbose.png)
![SSH login with the firewall on](phase4-03-ssh-login-with-firewall-on.png)

---

## Phase 5 · Brute-force protection (fail2ban)

**Goal:** Ban addresses that fail to log in many times.

**Why it matters:** Even with passwords disabled, bots keep trying. fail2ban stops them from hammering the server and protects any service I add later.

**What I did:**
- Installed `fail2ban` and `python3-systemd` (so it can read the system journal).
- Created [`configs/jail.local`](configs/jail.local) with the `sshd` jail: `backend = systemd`, `maxretry = 5`, `findtime = 10m`, `bantime = 1h`.
- I wrote my settings in `jail.local` and not in `jail.conf`, because `jail.conf` belongs to the package and can be replaced by an update. Settings in `jail.local` win and survive updates.

**Test:** I tried to log in with users that don't exist (`john` and `net`). fail2ban counted the failure, and the journal shows the attempts (`Invalid user john from 192.168.15.7`).

![fail2ban jail active](phase5-01-fail2ban-jail-active.png)
![fail2ban counts a failure](phase5-02-fail2ban-counts-failure.png)
![Failed logins in the journal](phase5-03-failed-logins-in-journal.png)

---

## Phase 6 · Automatic security updates

**Goal:** The server installs security updates by itself.

**What I did:** installed `unattended-upgrades`, enabled it with `sudo dpkg-reconfigure -plow unattended-upgrades`, and checked:
- `/etc/apt/apt.conf.d/20auto-upgrades` has `Update-Package-Lists "1"` and `Unattended-Upgrade "1"`.
- The dry run (`sudo unattended-upgrade --dry-run --debug`) finished without errors.

**Important note:** the allowed origins are only the **Debian** repositories (including Debian-Security). Raspberry Pi-specific packages (kernel and firmware, from `archive.raspberrypi.com`) are **not** updated automatically. I update them by hand with `sudo apt full-upgrade`, because a bad kernel update could stop the server from booting.

![Install unattended-upgrades](phase6-01-install-unattended-upgrades.png)
![Auto-upgrades config](phase6-02-auto-upgrades-config.png)
![Dry run result](phase6-03-dry-run-result.png)

---

## Phase 7 · Attack surface review

**Goal:** Know every open port and every running service, and remove what is not needed.

**Listening ports** (`sudo ss -tulpn`):

| Port | Program | What it does | Why it's here |
| --- | --- | --- | --- |
| 22/tcp | `sshd` | Listens for incoming SSH connections and lets me log in | It's how I administer the Pi remotely |
| 5353/udp | `avahi-daemon` | mDNS: lets devices on the local network find the Pi by name, without a DNS server | It lets me connect with `raspberrypiserver.local` instead of an IP address, which can change |

**Running services** (`systemctl list-units --type=service --state=running`):

| Service | Needed? | Why |
| --- | --- | --- |
| `avahi-daemon` | Yes | I connect to the Pi by its hostname (`.local`) |
| `bluetooth` | **No → disabled** | Nothing on this server uses Bluetooth, and it's a wireless door open to anyone nearby |
| `cron` | Yes | Runs scheduled tasks automatically |
| `dbus` | Yes | The message bus that system services use to talk to each other. NetworkManager, logind and avahi depend on it |
| `fail2ban` | Yes | Brute-force protection (Phase 5) |
| `getty@tty1` | Yes | The login prompt on the monitor: my emergency access with keyboard and monitor |
| `NetworkManager` | Yes | Manages the Wi-Fi connection |
| `ssh` | Yes | Remote administration |
| `systemd-journald` | Yes | Collects the logs, essential for troubleshooting and for fail2ban |
| `systemd-logind` | Yes | Manages login sessions, reboot and shutdown |
| `systemd-timesyncd` | Yes | Keeps the clock accurate, which matters for the logs and for fail2ban's time window |
| `systemd-udevd` | Yes | Detects and sets up hardware, including the Wi-Fi adapter at boot |
| `unattended-upgrades` | Yes | Automatic security updates (Phase 6) |
| `user@1000` | Yes | The service manager of my user (`benedito` is UID 1000) |
| `wpa_supplicant` | Yes | Handles the Wi-Fi security so the Pi can join my network |

**What I changed:** disabled Bluetooth with `sudo systemctl disable --now bluetooth.service`.

**What I didn't change, and why:** I first thought about disabling D-Bus, but other services depend on it, including NetworkManager. Disabling it could have cut the network and locked me out. Lesson: *"no clear reason to keep it"* is not the same as *"not needed"*. Check the dependencies first (`systemctl list-dependencies --reverse`).

![Listening ports](phase7-01-listening-ports.png)
![Services before](phase7-02-running-services-before.png)
![Disable Bluetooth](phase7-03-disable-bluetooth.png)
![Services after](phase7-04-running-services-after.png)

---

## Verification matrix

| ID | Requirement | Command | Result |
| --- | --- | --- | --- |
| FR-01 | Headless, managed through SSH | `ssh benedito@raspberrypiserver.local` | ✅ Logs in with the key |
| FR-02 | One human admin | `getent group sudo`, `/etc/passwd` | ✅ Only `benedito` |
| FR-03 | Keys only, no root | `sudo sshd -T`, `ssh -o PubkeyAuthentication=no ...` | ✅ `passwordauthentication no`, `permitrootlogin no`, Permission denied |
| FR-04 | Only allowed users | `sudo sshd -T \| grep -i allowusers` | ✅ `allowusers benedito` |
| FR-05 | Default-deny firewall | `sudo ufw status verbose` | ✅ Active, deny incoming, SSH `LIMIT` |
| FR-06 | Brute-force protection | `sudo fail2ban-client status sshd` | ✅ Jail active, counts failures |
| FR-07 | Automatic security updates | dry run | ✅ No errors |
| FR-08 | Updated system, hostname set | `apt full-upgrade` | ✅ 0 to upgrade, `raspberrypiserver` |
| FR-09 | Only needed services | `ss -tulpn`, `systemctl` | ✅ 2 listening programs, Bluetooth disabled |
| FR-10 | Failed logins visible | `journalctl -u ssh` | ✅ `Invalid user john` / `net` |

---

## Problems I faced

**1. The Pi never appeared on the network (two days)**
- **Symptoms:** `nmap` showed only my router, my laptop and my phone. The green LED stopped after a few seconds.
- **What I tried:** reseating the card, flashing again, updating the bootloader (Imager → Misc utility images → Bootloader), connecting a monitor.
- **Root causes:** first I had chosen Raspberry Pi OS **with desktop** instead of **Lite**. Then, even with Lite, my settings were ignored: my **old Imager (1.x)** wrote them in the old format (`firstrun.sh`), but the current Raspberry Pi OS (Debian Trixie) uses **cloud-init**. Imager 2.x fixed it.
- **Lesson:** find the **first** thing that fails, and check my own inputs before blaming the hardware.

**2. I tried to SSH into my router**
- `nmap` showed `192.168.15.1`, and I tried to log in to it. It was my router (`menuvivofibra`), not the Pi.
- **Lesson:** read the scan carefully: the names and MAC addresses say what each host is.

**3. `ssh-keygen` almost ran on the Pi**
- The prompt said `/home/benedito/`: I was inside the Pi, not on my laptop. The private key must stay on the machine I connect **from**.
- **Lesson:** always read the prompt before running a command.

**4. My SSH settings were ignored**
- `sudo sshd -T` still showed `passwordauthentication yes`. The file name didn't end in `.conf`, so SSH never read it.
- **Lesson:** verify the active configuration, don't trust the file.

**5. `AllowUsers <benedito>` almost locked me out**
- I copied the placeholder with the brackets. SSH would only have allowed a user literally named `<benedito>`. My open session (rule: never lock yourself out) let me fix it.
- **Lesson:** `< >` in documentation means "replace this, brackets included".

![Old Imager customization](problem-01-imager-old-customization.png)
![SSH to the router by mistake](problem-02-nmap-ssh-to-router-by-mistake.png)
![Desktop image asks for a user](problem-03-desktop-image-asks-for-user.jpg)
![Lite asks for a user](problem-04-lite-asks-for-user-settings-ignored.jpg)

---

## Lessons learned

- **Prove it, don't believe it:** every control was checked with a command (`sshd -T`, `ufw status`, `fail2ban-client status`).
- **Never lock yourself out:** keep one session open and test from a second terminal.
- **Defense in depth:** keys, firewall, fail2ban and updates each cover a different risk.
- **Least privilege:** only the accounts, ports and services that have a reason to exist.
- **When in doubt, rebuild, don't repair:** an unknown system can't be trusted.

## Next steps

- Allow SSH only from my local network (`192.168.15.0/24`) instead of from anywhere.
- Bonus phase: a health-check script with cron, and a status page only for my local network.
- Apply the same baseline to a server on AWS.


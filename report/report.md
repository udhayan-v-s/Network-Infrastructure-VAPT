# Network & Infrastructure VAPT Report

---

## 1. Cover / Assessment Information

| Item | Details |
| :--- | :--- |
| **Project** | Network & Infrastructure VAPT |
| **Assessment Type** | Internal Network VAPT (Lab Simulation) |
| **Target System** | Metasploitable 2 (`metasploitable.localdomain`) |
| **Target IP** | `192.168.138.131` |
| **Attacker Machine** | Kali Linux |
| **Attacker IP** | `192.168.138.129` |
| **Network** | VMware Isolated Host-Only Network |
---

## 2. Table of Contents

1. [Cover / Assessment Information](#1-cover--assessment-information)
2. [Table of Contents](#2-table-of-contents)
3. [Executive Summary](#3-executive-summary)
4. [Assessment Scope and Objectives](#4-assessment-scope-and-objectives)
5. [Lab Environment and Architecture](#5-lab-environment-and-architecture)
6. [Methodology](#6-methodology)
7. [Host Discovery](#7-host-discovery)
8. [Port Scanning and Results](#8-port-scanning-and-results)
9. [Service Enumeration](#9-service-enumeration)
10. [Exploitation Results](#10-exploitation-results)
11. [Vulnerability Findings and Risk Ratings](#11-vulnerability-findings-and-risk-ratings)
12. [Remediation Recommendations](#12-remediation-recommendations)
13. [Conclusion](#13-conclusion)
14. [Evidence Reference](#14-evidence-reference)

---

## 3. Executive Summary

This report covers an internal Network & Infrastructure Vulnerability Assessment and Penetration Test (VAPT) performed on a Metasploitable 2 lab machine (`192.168.138.131`) from a Kali Linux machine (`192.168.138.129`). Both machines ran inside an isolated VMware Host-Only network.

### Key Results

- **Open Ports:** A full TCP scan of all 65,535 ports found **30 open ports** and **65,505 closed ports**.
- **Focused Scope:** Detailed testing focused on five services: **FTP (21)**, **SSH (22)**, **Telnet (23)**, **SMB (139/445)**, and **MySQL (3306)**. Other open services were not deeply tested, and `r`-services (`512`, `513`, `514`) were intentionally excluded.
- **Full System Compromise (Root Access):**
  - **FTP (`vsftpd 2.3.4`):** Exploited CVE-2011-2523 using Metasploit and gained a `root` Meterpreter session.
  - **SMB (`Samba 3.0.20`):** Exploited CVE-2007-2447 using Metasploit and gained a `root` command shell.
- **Database & Login Weaknesses:**
  - **MySQL (`5.0.51a-3ubuntu5`):** Allowed remote `root@%` login with an empty password, exposing all databases.
  - **Telnet & SSH:** Accepted the default credentials `msfadmin:msfadmin` and gave non-root (`msfadmin`) shell access.
  - **Insecure Protocols:** FTP and Telnet send data in plain text, SMBv1 and anonymous SMB access are enabled with signing disabled, and SSH supports old cryptographic algorithms.

### Risk Summary

| Severity | Count | Findings |
| :--- | :---: | :--- |
| **Critical** | 3 | `VAPT-001` (vsFTPd Backdoor), `VAPT-002` (Samba `usermap_script`), `VAPT-003` (MySQL Empty Root Password) |
| **High** | 2 | `VAPT-004` (Telnet Default Login & Cleartext), `VAPT-005` (SSH Default Login) |
| **Medium** | 3 | `VAPT-006` (Anonymous SMB Access), `VAPT-007` (SMBv1 Enabled), `VAPT-008` (SMB Signing Disabled) |
| **Low** | 2 | `VAPT-009` (Anonymous FTP Login), `VAPT-010` (SSH Legacy Algorithms) |
| **Informational** | 0 | — |
| **Total** | **10** | — |

---

## 4. Assessment Scope and Objectives

### Scope

- **Target:** `192.168.138.131` (Metasploitable 2 VM)
- **Services Tested in Detail:** FTP (`21`), SSH (`22`), Telnet (`23`), SMB (`139`, `445`), and MySQL (`3306`).
- **Excluded / Not Tested:**
  - Ports `512` (`exec`), `513` (`login`), and `514` (`shell`) were intentionally skipped.
  - Other open ports (such as HTTP, SMTP, DNS, PostgreSQL, VNC, IRC, Tomcat, etc.) were only recorded during port scanning and not deeply tested.
  - No brute-force attacks, denial-of-service (DoS), data editing, persistence, or destructive actions were performed.

### Objectives

1. Confirm the target host is online.
2. Scan all 65,535 TCP ports to see what services are exposed.
3. Check the five selected services for weak settings, old versions, and default logins.
4. Safely confirm exploitable issues with proof-of-concept tests.
5. Rate each finding by risk and provide clear fixes.

---

## 5. Lab Environment and Architecture

Testing was done in an isolated **VMware Host-Only** network (`192.168.138.0/24`) with no internet access.

```text
[Kali Linux: 192.168.138.129]  <== VMware Host-Only ==>  [Metasploitable 2: 192.168.138.131]
```

- **Attacker:** Kali Linux (`192.168.138.129`)
- **Target:** Metasploitable 2 — Ubuntu 8.04, Linux `2.6.24-16-server` `i686` (`192.168.138.131`)
- **Tools Used:** Nmap `7.991`, Metasploit Framework, `ftp`, `telnet`, `ssh`, `smbclient`, `enum4linux v0.9.1`, and `mysql`

Lab setup screenshots:
- ![Kali Linux Host-Only adapter](../screenshots/01-lab-setup/01-kali-network-adapter.png)
- ![Metasploitable 2 Host-Only adapter](../screenshots/01-lab-setup/02-metasploitable-network-adapter.png)

---

## 6. Methodology

1. **Lab Setup:** Connected Kali Linux and Metasploitable 2 on a VMware Host-Only network.
2. **Host Discovery:** Used Nmap ARP ping (`-sn -PR`) to check if the target was live.
3. **Port Scanning:** Scanned all 65,535 TCP ports (`-sS -p-`) to find open ports.
4. **Service Enumeration:** Ran Nmap version/script scans (`-sV -sC`) and manual client checks (`ftp`, `telnet`, `ssh`, `smbclient`, `enum4linux`, `mysql`) on the five target services.
5. **Exploitation & Login Checks:** Used Metasploit to exploit `vsftpd` and `Samba`, and to test the single known credential pair (`msfadmin:msfadmin`) on Telnet and SSH.
6. **Session Verification:** Ran basic read-only commands (`getuid`, `sysinfo`, `whoami`, `hostname`, `id`, `pwd`, `ls /home`) inside active sessions to confirm access level. No separate post-exploitation phase was run.
7. **Report Writing:** Documented all verified findings, evidence, and fixes in this report.

---

## 7. Host Discovery

Ran an Nmap ARP discovery scan:

```bash
nmap -sn -PR -n -oA evidence/02-host-discovery/target-discovery 192.168.138.131
```

- **Result:** `192.168.138.131` is up (`0.0010s` latency)
- **MAC Address:** `00:0C:29:E7:0E:CF` (VMware)

![Nmap host discovery](../screenshots/02-host-discovery/01-nmap-host-discovery.png)

---

## 8. Port Scanning and Results

Ran a full TCP SYN scan across all 65,535 ports, followed by version detection (`-sV -sC`) on the open ports:

```bash
nmap -sS -p- -T3 -Pn -oA evidence/03-port-scanning/tcp-full-scan 192.168.138.131
```

- **Open TCP Ports:** 30
- **Closed TCP Ports:** 65,505

### Open Ports Table

| Port | Service | Version / Info | Deeply Tested? |
| :---: | :--- | :--- | :---: |
| `21/tcp` | `ftp` | `vsftpd 2.3.4` (Anonymous login allowed) | **Yes** |
| `22/tcp` | `ssh` | `OpenSSH 4.7p1 Debian 8ubuntu1` | **Yes** |
| `23/tcp` | `telnet` | Linux `telnetd` | **Yes** |
| `25/tcp` | `smtp` | `metasploitable.localdomain` | No |
| `53/tcp` | `domain` | `ISC BIND 9.4.2` | No |
| `80/tcp` | `http` | `Apache httpd 2.2.8` | No |
| `111/tcp` | `rpcbind` | `2 (RPC #100000)` | No |
| `139/tcp` | `netbios-ssn` | `Samba smbd 3.X - 4.X` | **Yes** |
| `445/tcp` | `netbios-ssn` | `Samba smbd 3.0.20-Debian` | **Yes** |
| `512/tcp` | `exec` | R-service | Excluded |
| `513/tcp` | `login` | R-service | Excluded |
| `514/tcp` | `shell` | R-service | Excluded |
| `1099/tcp` | `java-rmi` | `GNU Classpath grmiregistry` | No |
| `1524/tcp` | `bindshell` | `Metasploitable root shell` | No |
| `2049/tcp` | `nfs` | `2-4 (RPC #100003)` | No |
| `2121/tcp` | `ccproxy-ftp?` | Unconfirmed FTP | No |
| `3306/tcp` | `mysql` | `MySQL 5.0.51a-3ubuntu5` | **Yes** |
| `3632/tcp` | `distccd` | `distccd v1` | No |
| `5432/tcp` | `postgresql` | `PostgreSQL DB 8.3.0 - 8.3.7` | No |
| `5900/tcp` | `vnc` | `VNC (protocol 3.3)` | No |
| `6000/tcp` | `X11` | `(access denied)` | No |
| `6667/tcp` | `irc` | `UnrealIRCd` (`Unreal3.2.8.1`) | No |
| `6697/tcp` | `irc` | `UnrealIRCd` (`Unreal3.2.8.1`) | No |
| `8009/tcp` | `ajp13` | `Apache Jserv (Protocol v1.3)` | No |
| `8180/tcp` | `http` | `Apache Tomcat/5.5` | No |
| `8787/tcp` | `drb` | `Ruby DRb RMI (Ruby 1.8)` | No |
| `33268/tcp` | `nlockmgr` | `1-4 (RPC #100021)` | No |
| `41457/tcp` | `java-rmi` | `GNU Classpath grmiregistry` | No |
| `47385/tcp` | `mountd` | `1-3 (RPC #100005)` | No |
| `52876/tcp` | `status` | `1 (RPC #100024)` | No |

![Nmap full TCP scan](../screenshots/03-port-scanning/01-nmap-full-tcp-scan.png)

![Nmap service version detection](../screenshots/04-enumeration/01-nmap-service-version-detection.png)

---

## 9. Service Enumeration

### 9.1 FTP (`21/tcp`)

- Nmap (`ftp-anon`, `ftp-syst`) detected `vsftpd 2.3.4`, plain-text control/data connections, and anonymous login allowed (`FTP code 230`).
- Manual login with `ftp 192.168.138.131` as `anonymous` (blank password) succeeded. The root folder `/` was empty (`.` and `..`). Write access was not tested.

![FTP anonymous access](../screenshots/04-enumeration/ftp/01-ftp-anonymous-access.png)

### 9.2 Telnet (`23/tcp`)

- Connecting with `telnet 192.168.138.131 23` showed a banner that says: `Login with msfadmin/msfadmin to get started`.
- Logging in with `msfadmin:msfadmin` opened a shell in `/home/msfadmin` over an unencrypted connection.

![Telnet connection](../screenshots/04-enumeration/telnet/01-telnet-connection.png)

### 9.3 SSH (`22/tcp`)

- Nmap (`ssh2-enum-algos`, `ssh-hostkey`) detected `OpenSSH 4.7p1 Debian 8ubuntu1`, a `1024-bit DSA` key, a `2048-bit RSA` key, and old algorithms (`diffie-hellman-group1-sha1`, `ssh-rsa`, `ssh-dss`, `3des-cbc`, `arcfour`, `hmac-md5`, `hmac-sha1-96`).
- Connecting manually required `ssh -o HostKeyAlgorithms=+ssh-rsa msfadmin@192.168.138.131` because modern SSH clients disable `ssh-rsa` by default. Login succeeded as `msfadmin`.

![SSH authentication](../screenshots/04-enumeration/ssh/01-ssh-authentication.png)

### 9.4 SMB (`139/tcp`, `445/tcp`)

- Nmap (`smb-protocols`, `smb-security-mode`, `smb-os-discovery`) identified `Samba smbd 3.0.20-Debian`, `SMBv1` only (`SMB2` failed), and `message_signing: disabled`.
- `enum4linux` and `smbclient -L //192.168.138.131 -N` confirmed anonymous (null-session) access:
  - Listed 35 user accounts (including `root`, `msfadmin`, `user`, `postgres`, `mysql`).
  - Read password policy (`Minimum password length: 5`, `Password Complexity: Disabled`).
  - Listed 5 shares (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`) and confirmed `tmp` allows anonymous mapping and listing (`Mapping: OK`, `Listing: OK`).

![SMB enumeration](../screenshots/04-enumeration/smb/01-smb-enumeration.png)

### 9.5 MySQL (`3306/tcp`)

- Connecting with `mysql -u root -p -h 192.168.138.131 --skip-ssl` and pressing Enter (empty password) logged straight in.
- Queries confirmed:
  - `select version();` → `5.0.51a-3ubuntu5`
  - `select current_user();` → `root@%`
  - `show databases;` → `information_schema`, `dvwa`, `metasploit`, `mysql`
- No database data was changed or dumped.

![MySQL root access](../screenshots/04-enumeration/mysql/01-mysql-root-access.png)

---

## 10. Exploitation Results

| Service | Port | Metasploit Module | Result | Access Level |
| :--- | :---: | :--- | :--- | :--- |
| **FTP** | `21` | `exploit/unix/ftp/vsftpd_234_backdoor` | **Exploited** (CVE-2011-2523, Meterpreter) | `root` |
| **SMB** | `139` / `445` | `exploit/multi/samba/usermap_script` | **Exploited** (CVE-2007-2447, Reverse shell) | `root` |
| **Telnet** | `23` | `auxiliary/scanner/telnet/telnet_login` | **Login Validated** (`msfadmin:msfadmin`) | `msfadmin` (non-root) |
| **SSH** | `22` | `auxiliary/scanner/ssh/ssh_login` | **Login Validated** (`msfadmin:msfadmin`) | `msfadmin` (non-root) |
| **MySQL** | `3306` | *(Confirmed via `mysql` CLI)* | **Confirmed in Enumeration** | `root@%` (DB root) |

- **FTP (`vsftpd 2.3.4`):** Triggered the backdoor and opened Meterpreter session 1. `getuid` confirmed `root`, and `sysinfo` confirmed `metasploitable.localdomain` (`Ubuntu 8.04`, `i686`).
  ![vsFTPd 2.3.4 root access](../screenshots/05-exploitation/ftp/01-vsftpd-234-root-access.png)
- **SMB (`Samba 3.0.20`):** Opened a reverse command shell. `whoami` confirmed `root`, and `hostname` confirmed `metasploitable`.
  ![Samba root access](../screenshots/05-exploitation/smb/01-samba-root-access.png)
- **Telnet:** Tested only `msfadmin:msfadmin` (no brute-force). Opened a shell as `msfadmin` (`uid=1000`). Root was not obtained.
  ![Telnet default credentials](../screenshots/05-exploitation/telnet/01-telnet-default-credentials.png)
- **SSH:** Tested only `msfadmin:msfadmin` (no brute-force). Opened a shell as `msfadmin`. Root was not obtained.
  ![SSH default credentials](../screenshots/05-exploitation/ssh/01-ssh-default-credentials.png)

---

## 11. Vulnerability Findings and Risk Ratings

### VAPT-001: vsFTPd 2.3.4 Backdoor Command Execution (CVE-2011-2523)

- **Service & Port:** FTP (`vsftpd 2.3.4`) — `21/tcp`
- **Severity:** **Critical** | **CVSS v3.1:** **9.8** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` — Unauthenticated remote `root` code execution)
- **Description:** `vsftpd 2.3.4` contains a backdoor that opens a root shell when triggered.
- **Evidence:** `exploit/unix/ftp/vsftpd_234_backdoor` opened a Meterpreter session as `root`.
- **Impact:** Complete system takeover as `root`.
- **Reproduction:** Run `exploit/unix/ftp/vsftpd_234_backdoor` against `192.168.138.131:21` and run `getuid`.
- **Remediation:** Upgrade `vsftpd` to a clean, patched version or disable FTP and use SFTP.
- **References:** `../evidence/03-enumeration/ftp/ftp-enumeration.nmap`, `../evidence/04-exploitation/ftp/exploitation-notes.txt`, `../screenshots/05-exploitation/ftp/01-vsftpd-234-root-access.png`

---

### VAPT-002: Samba "username map script" Remote Command Execution (CVE-2007-2447)

- **Service & Port:** SMB (`Samba 3.0.20-Debian`) — `139/tcp`, `445/tcp`
- **Severity:** **Critical** | **CVSS v3.1:** **9.8** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` — Unauthenticated remote `root` code execution)
- **Description:** Samba `3.0.20` does not sanitize shell characters in the username field during MS-RPC calls, allowing remote command execution.
- **Evidence:** `exploit/multi/samba/usermap_script` opened a reverse shell where `whoami` returned `root`.
- **Impact:** Complete system takeover as `root`.
- **Reproduction:** Run `exploit/multi/samba/usermap_script` against `192.168.138.131:139` and run `whoami`.
- **Remediation:** Upgrade Samba to a patched version (3.0.25+) and block SMB ports from untrusted networks.
- **References:** `../evidence/03-enumeration/smb/smb-enumeration.nmap`, `../evidence/04-exploitation/smb/exploitation-notes.txt`, `../screenshots/05-exploitation/smb/01-samba-root-access.png`

---

### VAPT-003: MySQL Remote Root Access with Empty Password

- **Service & Port:** MySQL (`5.0.51a-3ubuntu5`) — `3306/tcp`
- **Severity:** **Critical** | **CVSS v3.1:** **9.8** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` — Remote unauthenticated `root@%` database control; no data was modified during testing)
- **Description:** MySQL allows remote login as `root@%` with no password.
- **Evidence:** `mysql -u root -p -h 192.168.138.131 --skip-ssl` logged in with an empty password and listed all databases (`information_schema`, `dvwa`, `metasploit`, `mysql`).
- **Impact:** Anyone on the network can read, change, or delete all databases.
- **Reproduction:** Connect with `mysql -u root -p -h 192.168.138.131 --skip-ssl` and press Enter for the password.
- **Remediation:** Set a strong `root` password, remove `root@%` remote access, and bind MySQL to `127.0.0.1` if remote access is not needed.
- **References:** `../evidence/03-enumeration/mysql/mysql-enumeration.nmap`, `../screenshots/04-enumeration/mysql/01-mysql-root-access.png`

---

### VAPT-004: Telnet Enabled with Default Credentials and Cleartext Transmission

- **Service & Port:** Telnet — `23/tcp`
- **Severity:** **High** | **CVSS v3.1:** **7.3** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` — Default login `msfadmin:msfadmin` is shown in the banner and gives non-root shell access)
- **Description:** Telnet sends all data and passwords in plain text and accepts default credentials (`msfadmin:msfadmin`) advertised in the login banner.
- **Evidence:** Manual `telnet` login and `auxiliary/scanner/telnet/telnet_login` both succeeded as `msfadmin`.
- **Impact:** Unauthorized shell access as `msfadmin` and exposure of passwords to network sniffing.
- **Reproduction:** Connect to port `23` and log in with `msfadmin:msfadmin`.
- **Remediation:** Disable Telnet completely, use SSH instead, and change default passwords.
- **References:** `../evidence/03-enumeration/telnet/telnet-enumeration.nmap`, `../evidence/04-exploitation/telnet/exploitation-notes.txt`, `../screenshots/04-enumeration/telnet/01-telnet-connection.png`, `../screenshots/05-exploitation/telnet/01-telnet-default-credentials.png`

---

### VAPT-005: SSH Enabled with Default Credentials

- **Service & Port:** SSH (`OpenSSH 4.7p1`) — `22/tcp`
- **Severity:** **High** | **CVSS v3.1:** **7.3** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` — Known default login `msfadmin:msfadmin` gives non-root shell access)
- **Description:** The SSH server still uses the default `msfadmin:msfadmin` account credentials.
- **Evidence:** Both manual `ssh` login and `auxiliary/scanner/ssh/ssh_login` succeeded as `msfadmin`.
- **Impact:** Unauthorized remote shell access as `msfadmin`.
- **Reproduction:** Run `auxiliary/scanner/ssh/ssh_login` with `msfadmin:msfadmin` against `192.168.138.131:22`.
- **Remediation:** Change default passwords, require SSH key authentication (`PasswordAuthentication no`), and restrict SSH with firewall rules.
- **References:** `../evidence/03-enumeration/ssh/ssh-enumeration.nmap`, `../evidence/04-exploitation/ssh/exploitation-notes.txt`, `../screenshots/04-enumeration/ssh/01-ssh-authentication.png`, `../screenshots/05-exploitation/ssh/01-ssh-default-credentials.png`

---

### VAPT-006: Anonymous SMB Enumeration and Unauthenticated Share Access

- **Service & Port:** SMB (`Samba 3.0.20-Debian`) — `139/tcp`, `445/tcp`
- **Severity:** **Medium** | **CVSS v3.1:** **5.3** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` — Unauthenticated info disclosure and `tmp` share listing)
- **Description:** Samba allows null-session (anonymous) connections to list users, password policy, and shares, and to browse the `tmp` share.
- **Evidence:** `enum4linux` listed 35 users, password policy, and 5 shares (`tmp` had `Mapping: OK`, `Listing: OK`). `smbclient -L //192.168.138.131 -N` also succeeded.
- **Impact:** Exposes valid usernames, weak password settings, and `tmp` share contents to unauthenticated users.
- **Reproduction:** Run `smbclient -L //192.168.138.131 -N` or `enum4linux 192.168.138.131`.
- **Remediation:** Disable null sessions (`restrict anonymous = 2` in `smb.conf`) and restrict access to the `tmp` share.
- **References:** `../evidence/03-enumeration/smb/enum4linux.txt`, `../screenshots/04-enumeration/smb/01-smb-enumeration.png`

---

### VAPT-007: SMBv1 Protocol Enabled

- **Service & Port:** SMB (`Samba 3.0.20-Debian`) — `139/tcp`, `445/tcp`
- **Severity:** **Medium** (Qualitative — protocol detected via Nmap; no separate SMBv1 protocol exploit other than `VAPT-002` was tested)
- **Description:** The server only supports `SMBv1` (`NT LM 0.12`) and failed `SMB2` negotiation. SMBv1 is an outdated, insecure protocol.
- **Evidence:** `smb-protocols` Nmap output showed `NT LM 0.12 (SMBv1) [dangerous, but default]`.
- **Impact:** Leaves the service exposed to legacy SMBv1 weaknesses.
- **Reproduction:** Run `nmap -p139,445 --script smb-protocols 192.168.138.131`.
- **Remediation:** Upgrade Samba and set `server min protocol = SMB2` (or `SMB3`).
- **References:** `../evidence/03-enumeration/smb/smb-enumeration.nmap`, `../evidence/03-enumeration/service-detection.nmap`

---

### VAPT-008: SMB Message Signing Disabled

- **Service & Port:** SMB (`Samba 3.0.20-Debian`) — `139/tcp`, `445/tcp`
- **Severity:** **Medium** (Qualitative — setting confirmed via Nmap; no relay/MitM attack was performed)
- **Description:** SMB packet signing is disabled, so SMB messages are not verified against tampering.
- **Evidence:** `smb-security-mode` Nmap output showed `message_signing: disabled (dangerous, but default)`.
- **Impact:** Increases risk of SMB relay and man-in-the-middle attacks on untrusted networks.
- **Reproduction:** Run `nmap -p139,445 --script smb-security-mode 192.168.138.131`.
- **Remediation:** Enable required SMB signing in `smb.conf` (`server signing = mandatory`).
- **References:** `../evidence/03-enumeration/smb/smb-enumeration.nmap`, `../evidence/03-enumeration/service-detection.nmap`

---

### VAPT-009: Anonymous FTP Authentication Enabled (Cleartext)

- **Service & Port:** FTP (`vsftpd 2.3.4`) — `21/tcp`
- **Severity:** **Low** (Qualitative — anonymous login worked, `/` was empty, and write access was not tested)
- **Description:** FTP allows anyone to log in as `anonymous` without a password and sends all traffic in plain text.
- **Evidence:** `ftp-anon` returned `FTP code 230`, `ftp-syst` showed plain-text connections, and manual `ftp` login showed an empty `/` folder.
- **Impact:** Unauthenticated users can connect to FTP, and any traffic can be sniffed on the network.
- **Reproduction:** Connect with `ftp 192.168.138.131` using username `anonymous` and an empty password.
- **Remediation:** Set `anonymous_enable=NO` in `vsftpd.conf` or disable FTP and use SFTP.
- **References:** `../evidence/03-enumeration/ftp/ftp-enumeration.nmap`, `../screenshots/04-enumeration/ftp/01-ftp-anonymous-access.png`

---

### VAPT-010: SSH Legacy Cryptographic Algorithms Enabled

- **Service & Port:** SSH (`OpenSSH 4.7p1`) — `22/tcp`
- **Severity:** **Low** (Qualitative — weak algorithms observed via Nmap; no crypto attack was performed)
- **Description:** `OpenSSH 4.7p1` supports deprecated algorithms (`diffie-hellman-group1-sha1`, `3des-cbc`, `arcfour`, `hmac-md5`, `1024-bit DSA`, `ssh-rsa`).
- **Evidence:** `ssh2-enum-algos` listed the weak algorithms, and modern `ssh` required `-o HostKeyAlgorithms=+ssh-rsa` to connect.
- **Impact:** Weakens SSH transport encryption and causes compatibility warnings with modern clients.
- **Reproduction:** Run `nmap -p22 --script ssh2-enum-algos,ssh-hostkey 192.168.138.131`.
- **Remediation:** Upgrade OpenSSH and configure `sshd_config` to use only modern algorithms (e.g., `curve25519-sha256`, `aes256-gcm@openssh.com`, `ed25519`).
- **References:** `../evidence/03-enumeration/ssh/ssh-enumeration.nmap`, `../screenshots/04-enumeration/ssh/01-ssh-authentication.png`

---

## 12. Remediation Recommendations

| Priority | Action | Fixes |
| :---: | :--- | :--- |
| **Immediate** | Upgrade or disable `vsftpd 2.3.4` (use SFTP instead). | `VAPT-001`, `VAPT-009` |
| **Immediate** | Upgrade Samba beyond `3.0.20` and restrict ports `139`/`445`. | `VAPT-002` |
| **Immediate** | Set a strong MySQL `root` password, remove `root@%`, and bind MySQL to `127.0.0.1`. | `VAPT-003` |
| **Short-Term** | Disable Telnet (`23/tcp`) and use SSH instead. | `VAPT-004` |
| **Short-Term** | Change default `msfadmin:msfadmin` credentials and enforce SSH keys. | `VAPT-004`, `VAPT-005` |
| **Medium-Term** | Disable anonymous SMB access, restrict `tmp`, disable SMBv1, and require SMB signing. | `VAPT-006`, `VAPT-007`, `VAPT-008` |
| **Long-Term** | Upgrade OpenSSH, disable weak algorithms, and close unnecessary open ports (including `1524` bindshell and `512`–`514` r-services). | `VAPT-010`, General |

---

## 13. Conclusion

The assessment showed that outdated services, empty/default passwords, and weak configurations on `192.168.138.131` led to full `root` system compromise via both `vsftpd 2.3.4` (`VAPT-001`) and `Samba 3.0.20` (`VAPT-002`), as well as unauthenticated `root@%` database access in MySQL (`VAPT-003`). Fixing the critical vulnerabilities first—patching or removing vulnerable services, securing database and shell logins, and disabling legacy protocols—will greatly improve the host's security.

---

## 14. Evidence Reference

### Scan & Enumeration Files

- **Host Discovery:** [target-discovery.nmap](../evidence/01-host-discovery/target-discovery.nmap), [target-discovery.gnmap](../evidence/01-host-discovery/target-discovery.gnmap), [target-discovery.xml](../evidence/01-host-discovery/target-discovery.xml)
- **Port Scanning:** [tcp-full-scan.nmap](../evidence/02-port-scanning/tcp-full-scan.nmap), [tcp-full-scan.gnmap](../evidence/02-port-scanning/tcp-full-scan.gnmap), [tcp-full-scan.xml](../evidence/02-port-scanning/tcp-full-scan.xml)
- **Service Detection & Enumeration:**
  - [service-detection.nmap](../evidence/03-enumeration/service-detection.nmap), [service-detection.gnmap](../evidence/03-enumeration/service-detection.gnmap), [service-detection.xml](../evidence/03-enumeration/service-detection.xml)
  - [ftp-enumeration.nmap](../evidence/03-enumeration/ftp/ftp-enumeration.nmap)
  - [telnet-enumeration.nmap](../evidence/03-enumeration/telnet/telnet-enumeration.nmap)
  - [ssh-enumeration.nmap](../evidence/03-enumeration/ssh/ssh-enumeration.nmap)
  - [smb-enumeration.nmap](../evidence/03-enumeration/smb/smb-enumeration.nmap), [enum4linux.txt](../evidence/03-enumeration/smb/enum4linux.txt)
  - [mysql-enumeration.nmap](../evidence/03-enumeration/mysql/mysql-enumeration.nmap)

### Exploitation Notes

- [FTP exploitation-notes.txt](../evidence/04-exploitation/ftp/exploitation-notes.txt)
- [SMB exploitation-notes.txt](../evidence/04-exploitation/smb/exploitation-notes.txt)
- [SSH exploitation-notes.txt](../evidence/04-exploitation/ssh/exploitation-notes.txt)
- [Telnet exploitation-notes.txt](../evidence/04-exploitation/telnet/exploitation-notes.txt)

### Screenshots

- **Lab Setup:** [01-kali-network-adapter.png](../screenshots/01-lab-setup/01-kali-network-adapter.png), [02-metasploitable-network-adapter.png](../screenshots/01-lab-setup/02-metasploitable-network-adapter.png)
- **Host Discovery:** [01-nmap-host-discovery.png](../screenshots/02-host-discovery/01-nmap-host-discovery.png)
- **Port Scanning:** [01-nmap-full-tcp-scan.png](../screenshots/03-port-scanning/01-nmap-full-tcp-scan.png)
- **Enumeration:** [01-nmap-service-version-detection.png](../screenshots/04-enumeration/01-nmap-service-version-detection.png), [01-ftp-anonymous-access.png](../screenshots/04-enumeration/ftp/01-ftp-anonymous-access.png), [01-telnet-connection.png](../screenshots/04-enumeration/telnet/01-telnet-connection.png), [01-ssh-authentication.png](../screenshots/04-enumeration/ssh/01-ssh-authentication.png), [01-smb-enumeration.png](../screenshots/04-enumeration/smb/01-smb-enumeration.png), [01-mysql-root-access.png](../screenshots/04-enumeration/mysql/01-mysql-root-access.png)
- **Exploitation:** [01-vsftpd-234-root-access.png](../screenshots/05-exploitation/ftp/01-vsftpd-234-root-access.png), [01-samba-root-access.png](../screenshots/05-exploitation/smb/01-samba-root-access.png), [01-telnet-default-credentials.png](../screenshots/05-exploitation/telnet/01-telnet-default-credentials.png), [01-ssh-default-credentials.png](../screenshots/05-exploitation/ssh/01-ssh-default-credentials.png)

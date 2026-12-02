# Network & Infrastructure Vulnerability Assessment and Penetration Testing (VAPT)

A structured, evidence-based internal Network & Infrastructure VAPT engagement conducted in an isolated VMware Host-Only lab environment using **Kali Linux** against **Metasploitable 2**.

---

## Project Overview

This project demonstrates a practical internal network vulnerability assessment and penetration test from initial host discovery through service enumeration, controlled exploitation, risk rating, and remediation reporting. All findings are backed by saved Nmap scan outputs, Metasploit session logs, and terminal screenshots, and are documented in a formal VAPT report.

---

## Objectives

- Identify live hosts and map the full TCP attack surface across all 65,535 ports.
- Enumerate service versions, authentication mechanisms, and security configurations on core network services.
- Validate exploitable vulnerabilities and default credentials through controlled, non-destructive testing.
- Collect verifiable evidence (scan logs, exploitation notes, and screenshots) at each stage.
- Produce a clear, structured VAPT report with accurate severity ratings and actionable remediation guidance.

---

## Lab Environment

| Component | Details |
| :--- | :--- |
| **Target System** | Metasploitable 2 (`metasploitable.localdomain`) |
| **Target IP** | `192.168.138.131` |
| **Attacker Machine** | Kali Linux |
| **Attacker IP** | `192.168.138.129` |
| **Virtualization** | VMware |
| **Network Mode** | Isolated Host-Only Network (`192.168.138.0/24`) |

---

## Network Architecture

Both virtual machines were connected exclusively to an isolated VMware Host-Only network with no external routing:

```mermaid
flowchart LR
    A["Kali Linux (192.168.138.129)"] --> B["VMware Host-Only Network"] --> C["Metasploitable 2 (192.168.138.131)"]
```

---

## Assessment Scope

- **In-Scope Target:** `192.168.138.131` (Metasploitable 2)
- **Deeply Assessed Services:**
  - **FTP** (`21/tcp`)
  - **SSH** (`22/tcp`)
  - **Telnet** (`23/tcp`)
  - **SMB** (`139/tcp`, `445/tcp`)
  - **MySQL** (`3306/tcp`)
- **Exclusions & Boundaries:**
  - Remote `r`-services on ports `512`, `513`, and `514` (`exec`, `login`, `shell`) were intentionally excluded.
  - Other open ports discovered during the full TCP scan were recorded but not deeply assessed.
  - No brute-force attacks, denial-of-service (DoS) testing, data modification, persistence, or destructive actions were performed.

---

## Tools and Technologies

| Tool | Purpose |
| :--- | :--- |
| **Nmap (`7.991`)** | Host discovery, full 65,535-port TCP SYN scan, service/version detection, and NSE script enumeration |
| **Metasploit Framework** | Controlled exploitation (`vsftpd_234_backdoor`, `usermap_script`) and single-pair credential validation (`telnet_login`, `ssh_login`) |
| **enum4linux (`v0.9.1`)** | Anonymous SMB enumeration (users, password policy, shares, RID cycling) |
| **smbclient** | Anonymous SMB share listing verification |
| **FTP Client** | Manual verification of anonymous FTP login and directory listing |
| **Telnet Client** | Manual banner inspection and default credential verification |
| **SSH Client** | Manual SSH connection and legacy host-key algorithm verification |
| **MySQL Client (MariaDB)** | Manual verification of remote `root` login with an empty password |

---

## Methodology

The engagement followed a seven-stage VAPT workflow:

1. **Lab Setup:** Configured Kali Linux and Metasploitable 2 on an isolated VMware Host-Only network and verified connectivity.
2. **Host Discovery:** Confirmed the target was live via Nmap ARP discovery (`-sn -PR`) and recorded its VMware MAC address.
3. **Port Scanning:** Executed a full TCP SYN scan (`-sS -p-`) across all 65,535 ports, identifying 30 open ports and 65,505 closed ports.
4. **Service Enumeration:** Ran Nmap version/script scans (`-sV -sC`) and targeted service checks (`ftp`, `telnet`, `ssh`, `smbclient`, `enum4linux`, `mysql`) on the five in-scope services.
5. **Exploitation:** Exploited confirmed vulnerabilities in `vsftpd 2.3.4` and `Samba 3.0.20`, and validated the known `msfadmin:msfadmin` credential pair on Telnet and SSH.
6. **Post-Exploitation Verification:** Performed limited, read-only checks (`getuid`, `sysinfo`, `whoami`, `hostname`, `id`, `pwd`, `ls /home`) inside established sessions to confirm privilege level and host identity. No separate comprehensive post-exploitation phase was conducted.
7. **VAPT Reporting:** Consolidated all findings, evidence, risk ratings, and remediation steps into [report/report.md](report/report.md).

---

## Key Findings and Results

Ten distinct findings were documented across the five assessed services:

| ID | Finding | Service / Port | Severity | Verification Summary |
| :--- | :--- | :--- | :--- | :--- |
| `VAPT-001` | vsFTPd 2.3.4 Backdoor Command Execution (CVE-2011-2523) | FTP (`21/tcp`) | **Critical** | Exploited via Metasploit; obtained **root** Meterpreter session |
| `VAPT-002` | Samba `username map script` RCE (CVE-2007-2447) | SMB (`139/445`) | **Critical** | Exploited via Metasploit; obtained **root** reverse shell |
| `VAPT-003` | MySQL Remote Root Access with Empty Password | MySQL (`3306/tcp`) | **Critical** | Confirmed during enumeration via `mysql` CLI (`root@%`) |
| `VAPT-004` | Telnet Default Credentials & Cleartext Transmission | Telnet (`23/tcp`) | **High** | Validated `msfadmin:msfadmin`; non-root shell (`msfadmin`) |
| `VAPT-005` | SSH Default Credentials | SSH (`22/tcp`) | **High** | Validated `msfadmin:msfadmin`; non-root shell (`msfadmin`) |
| `VAPT-006` | Anonymous SMB Enumeration & `tmp` Share Access | SMB (`139/445`) | **Medium** | Null session enumerated 35 users, policy, and `tmp` share |
| `VAPT-007` | SMBv1 Protocol Enabled | SMB (`139/445`) | **Medium** | Only `NT LM 0.12 (SMBv1)` supported; SMB2 failed |
| `VAPT-008` | SMB Message Signing Disabled | SMB (`139/445`) | **Medium** | `message_signing: disabled` confirmed via Nmap |
| `VAPT-009` | Anonymous FTP Authentication Enabled (Cleartext) | FTP (`21/tcp`) | **Low** | Anonymous login succeeded (`/` empty; plaintext transport) |
| `VAPT-010` | SSH Legacy Cryptographic Algorithms Enabled | SSH (`22/tcp`) | **Low** | Weak SHA-1/CBC/RC4/MD5/DSA/RSA algorithms supported |

---

## Exploitation Highlights

- **FTP (`vsftpd 2.3.4` — Root Access):** `exploit/unix/ftp/vsftpd_234_backdoor` triggered the CVE-2011-2523 backdoor and opened a Meterpreter session. `getuid` confirmed `root`.
- **SMB (`Samba 3.0.20` — Root Access):** `exploit/multi/samba/usermap_script` exploited CVE-2007-2447 and opened a reverse command shell. `whoami` confirmed `root`.
- **Telnet & SSH (`msfadmin` Non-Root Access):** `auxiliary/scanner/telnet/telnet_login` and `auxiliary/scanner/ssh/ssh_login` validated the single known credential pair (`msfadmin:msfadmin`), granting non-root `msfadmin` shell access. Root access was not obtained via Telnet or SSH.
- **MySQL (`root@%` Empty Password):** Confirmed during enumeration using `mysql -u root -p -h 192.168.138.131 --skip-ssl` with an empty password, listing `information_schema`, `dvwa`, `metasploit`, and `mysql` without modifying any data.

---

## Screenshots

### Lab Setup & Reconnaissance

| Kali Host-Only Adapter | Metasploitable Host-Only Adapter |
| :---: | :---: |
| ![Kali Linux Host-Only adapter](screenshots/01-lab-setup/01-kali-network-adapter.png) | ![Metasploitable 2 Host-Only adapter](screenshots/01-lab-setup/02-metasploitable-network-adapter.png) |

| Host Discovery | Full TCP Port Scan |
| :---: | :---: |
| ![Nmap host discovery](screenshots/02-host-discovery/01-nmap-host-discovery.png) | ![Nmap full TCP scan](screenshots/03-port-scanning/01-nmap-full-tcp-scan.png) |

### Service Enumeration

![Nmap service version detection](screenshots/04-enumeration/01-nmap-service-version-detection.png)

| Telnet Authentication | SSH Authentication |
| :---: | :---: |
| ![Telnet connection](screenshots/04-enumeration/telnet/01-telnet-connection.png) | ![SSH authentication](screenshots/04-enumeration/ssh/01-ssh-authentication.png) |

| SMB Enumeration | MySQL Root Access |
| :---: | :---: |
| ![SMB enumeration](screenshots/04-enumeration/smb/01-smb-enumeration.png) | ![MySQL root access](screenshots/04-enumeration/mysql/01-mysql-root-access.png) |

### Exploitation Verification

| FTP Root Access (`vsftpd 2.3.4`) | SMB Root Access (`Samba 3.0.20`) |
| :---: | :---: |
| ![vsFTPd 2.3.4 root access](screenshots/05-exploitation/ftp/01-vsftpd-234-root-access.png) | ![Samba root access](screenshots/05-exploitation/smb/01-samba-root-access.png) |

---

## Project Structure

```text
Network-Infrastructure-VAPT/
├── README.md
├── report/
│   └── report.md
├── evidence/
│   ├── 01-host-discovery/
│   ├── 02-port-scanning/
│   ├── 03-enumeration/
│   │   ├── ftp/
│   │   ├── mysql/
│   │   ├── smb/
│   │   ├── ssh/
│   │   └── telnet/
│   └── 04-exploitation/
│       ├── ftp/
│       ├── smb/
│       ├── ssh/
│       └── telnet/
└── screenshots/
    ├── 01-lab-setup/
    ├── 02-host-discovery/
    ├── 03-port-scanning/
    ├── 04-enumeration/
    │   ├── ftp/
    │   ├── mysql/
    │   ├── smb/
    │   ├── ssh/
    │   └── telnet/
    └── 05-exploitation/
        ├── ftp/
        ├── smb/
        ├── ssh/
        └── telnet/
```

---

## Detailed VAPT Report

The full technical report—including all 30 open TCP ports, detailed enumeration outputs, finding-by-finding risk ratings, reproduction steps, and evidence references—is available at:

- [Detailed Network & Infrastructure VAPT Report](report/report.md)

---

## Remediation Summary

- **Eliminate Critical RCE Services:** Remove or upgrade `vsftpd 2.3.4` (migrate to SFTP) and upgrade Samba beyond `3.0.20`.
- **Secure Database Access:** Set a strong password for MySQL `root`, remove wildcard `root@%` remote grants, and bind MySQL to `127.0.0.1` when remote access is not required.
- **Disable Insecure Legacy Protocols:** Disable Telnet (`23/tcp`) and SMBv1; enforce SSH key-based authentication (`PasswordAuthentication no`) and mandatory SMB signing.
- **Remove Default & Anonymous Access:** Change all default `msfadmin:msfadmin` credentials, disable anonymous FTP login (`anonymous_enable=NO`), and disable SMB null sessions (`restrict anonymous = 2`).
- **Harden Cryptography & Attack Surface:** Upgrade OpenSSH to remove legacy SHA-1/CBC/RC4/MD5/DSA algorithms and close unnecessary open ports.

---

## Learning Outcomes

- Conducting ARP-based host discovery and full 65,535-port TCP scanning with Nmap.
- Performing targeted service enumeration using Nmap NSE scripts and native CLI clients (`ftp`, `telnet`, `ssh`, `smbclient`, `enum4linux`, `mysql`).
- Validating vulnerabilities and default credentials safely using Metasploit Framework modules.
- Distinguishing between service observation, credential validation, and full `root` exploitation in technical documentation.
- Organizing reproducible penetration testing evidence and writing an actionable, portfolio-ready VAPT report.

---

## Disclaimer

This assessment was performed strictly for educational and portfolio purposes inside an authorized, isolated VMware Host-Only lab environment against an intentionally vulnerable **Metasploitable 2** virtual machine. No external or unauthorized systems were tested.

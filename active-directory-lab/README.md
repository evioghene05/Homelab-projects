# Active Directory Attack & Defend Home Lab

*Author:* Adherioma Evioghene  
*Platform:* VirtualBox on Windows 11 (HP Victus)  
*Domain:* lab.local  
*Goal:* Build a realistic Active Directory environment, simulate common attacks against it, and detect those attacks using Windows Event Logs — demonstrating the full attacker/defender cycle relevant to a SOC Analyst role.

---

## Lab Architecture

| Machine | OS | IP Address | Role |
|---|---|---|---|
| DC01 | Windows Server 2022 | 192.168.56.10 | Domain Controller |
| Client01 | Windows 11 Pro | 192.168.56.20 | Domain-joined workstation |
| Kali | Kali Linux | 192.168.56.102 | Attacker machine |

All three VMs share a VirtualBox host-only network (192.168.56.0/24) for lab traffic, with a separate NAT adapter for internet access.

---

## Phase 1: Build

### Step 1: Download ISOs
Downloaded evaluation ISOs from Microsoft:
- Windows Server 2022 (SERVER_EVAL_x64FRE_en-us.iso)
- Windows 11 (Windows11_Client_x64_en-us_26300_9457.iso)

![ISOs downloaded](screenshots/01-isos-downloaded.png)

---

### Step 2: Create the DC01 Virtual Machine
Created a VM in VirtualBox named DC01:
- *RAM:* 3072 MB
- *CPUs:* 2
- *Disk:* 50 GB
- *Adapters:* Host-only (192.168.56.10) + NAT

![DC01 VM created](screenshots/02-dc01-vm-created.png)

---

### Step 3: Install Windows Server 2022
Selected *Windows Server 2022 Standard Evaluation (Desktop Experience)* during setup to get the full graphical interface.

![Server edition selection](screenshots/03-server-edition-selection.png)

---

### Step 4: Set Administrator Password
Set a strong Administrator password on first boot.

![Admin password screen](screenshots/05-admin-password-screen.png)

---

### Step 5: First Login and Server Manager
Logged in as LAB\Administrator. Server Manager opened automatically.

![Server desktop first login](screenshots/06-server-desktop-first-login.png)

---

### Step 6: Rename the Server
Renamed the computer to DC01 via Server Manager → Local Server → Computer Name.

![DC01 renamed](screenshots/07-dc01-renamed.png)

---

### Step 7: Set Static IP
Configured a static IP on the host-only adapter:
- *IP:* 192.168.56.10
- *Subnet:* 255.255.255.0
- *DNS:* 127.0.0.1 (points to itself — required for AD DS)

---

### Step 8: Install Active Directory Domain Services
Used Server Manager → Add Roles and Features to install the *Active Directory Domain Services* role.

![AD DS role installed](screenshots/09-adds-role-installed.png)

---

### Step 9: Promote DC01 to Domain Controller
Used the post-deployment wizard to promote DC01 as the first domain controller in a new forest named lab.local.

![Forest configuration](screenshots/10-forest-config.png)

![Prerequisites check passed](screenshots/11-prerequisites-check.png)

---

### Step 10: Domain Controller Login Confirmed
After restart, the login screen showed LAB\Administrator, confirming the domain was created successfully.

![DC login showing LAB domain](screenshots/12-dc-login-lab-local.png)

---

### Step 11: Verify Domain with PowerShell
Ran Get-ADDomain in PowerShell to confirm DNSRoot: lab.local and NetBIOSName: LAB.

![Get-ADDomain output](screenshots/13-get-addomain-output.png)

---

### Step 12: Open Active Directory Users and Computers
Opened ADUC via Server Manager → Tools to manage the domain.

![ADUC opened](screenshots/14-aduc-opened.png)

---

### Step 13: Create an Organisational Unit
Created an OU named Corp under lab.local to hold lab users, simulating a company department structure.

![Corp OU created](screenshots/15-corp-ou-created.png)

---

### Step 14: Create Domain Users
Created three users inside the Corp OU with intentionally weak passwords to simulate realistic attack targets:

| Username | Full Name | Password | Notes |
|---|---|---|---|
| jsmith | John Smith | Password1 | Standard user |
| jdoe | Jane Doe | Welcome1 | Standard user |
| svc_sql | SQL Service | Summer2026 | Service account |

![Lab users created](screenshots/16-lab-users-created.png)

---

### Step 15: Register an SPN on svc_sql (Kerberoasting Setup)
Registered a Service Principal Name on svc_sql to make it a realistic Kerberoasting target:


setspn -A MSSQLSvc/dc01.lab.local:1433 lab\svc_sql
setspn -L svc_sql


This simulates a real SQL Server service account — the kind attackers actively target.

![SPN registered](screenshots/17-spn-registered.png)

---

### Step 16: Create the Client01 Virtual Machine
Created a Windows 11 VM:
- *RAM:* 4096 MB
- *CPUs:* 2
- *Disk:* 60 GB
- *Adapters:* Host-only + NAT

![Client01 VM created](screenshots/18-client01-vm-created.png)

---

### Step 17: Install Windows 11 Pro
Installed Windows 11 Pro (required for domain join — Home edition cannot join a domain). Set up a local account during OOBE.

---

### Step 18: Set Static IP on Client01
Configured Client01's host-only adapter:
- *IP:* 192.168.56.20
- *Subnet:* 255.255.255.0
- *DNS:* 192.168.56.10 (points at DC01)

---

### Step 19: Join Client01 to the Domain
Joined Client01 to lab.local via Settings → System → About → Advanced system settings → Change → Domain.

Authenticated with LAB\Administrator credentials.

![Welcome to lab.local domain](screenshots/22-client-joined-domain.png)

---

### Step 20: Verify Domain Login on Client01
After restart, logged in as LAB\jsmith with password Password1. Login succeeded, confirming Client01 is a full domain member.

![Client domain login success](screenshots/23-client-domain-login-success.png)

---

## Phase 2: Attack

All attacks were run from the Kali VM (192.168.56.102), simulating an attacker who has landed on the same network segment.

---

### Attack 1: Unauthenticated Enumeration (nmap + enum4linux-ng)

*Tool:* nmap, enum4linux-ng  
*Goal:* Discover what information DC01 exposes without any credentials.


nmap -p 88,389,445,464,636,3268,3269 192.168.56.10
enum4linux-ng -A 192.168.56.10


*Result:*
- All key AD ports confirmed open (Kerberos, LDAP, SMB, Global Catalog)
- Domain name LAB, FQDN DC01.lab.local, and Domain SID retrieved via unauthenticated SMB session
- User and group enumeration *blocked* — STATUS_ACCESS_DENIED
- Anonymous LDAP bind *blocked* — modern default configuration

![nmap DC01 scan](screenshots/24-nmap-dc01-scan.png)

*Lesson:* A well-configured domain controller blocks most unauthenticated enumeration. Attackers need at least one valid credential to go further.

---

### Attack 2: Authenticated LDAP Enumeration

*Tool:* ldapsearch  
*Goal:* Demonstrate how much more is exposed once an attacker has even one low-privilege domain account.


ldapsearch -x -H ldap://192.168.56.10 -D "jdoe@lab.local" -w 'Welcome1' \
  -b "dc=lab,dc=local" "(objectClass=user)" sAMAccountName


*Result:* Full user list returned, including:
- Administrator, Guest, krbtgt
- jsmith, jdoe, svc_sql
- Machine accounts DC01$, PC01$

![Authenticated LDAP enumeration](screenshots/25-ldap-authenticated-enum.png)

*Lesson:* A single low-privilege account with a weak password gives an attacker a complete map of every account in the domain. This is why credential hygiene matters for every account, not just admins.

---

### Attack 3: Kerberoasting Attempt (svc_sql)

*Tool:* Impacket GetUserSPNs  
*Goal:* Request a Kerberos service ticket for svc_sql and crack its password offline.


impacket-GetUserSPNs lab.local/jdoe -dc-ip 192.168.56.10 -request


*Result:* LDAP query confirmed svc_sql's SPN (MSSQLvc/dc01.lab.local:1443). Ticket request failed with:


KRB_AP_ERR_SKEW (Clock skew too great)


*Root cause:* DC01 (Pacific Standard Time) and Kali (Eastern Standard Time) had a 3-hour UTC offset, exceeding Kerberos' strict 5-minute timestamp tolerance — a security control designed to prevent ticket replay attacks.

![Kerberoasting attempt and clock skew error](screenshots/26-kerberoasting-attempt-clockskew.png)

*Lesson:* Kerberoasting requires both machines to have synchronised clocks. This is a real operational constraint that attackers and defenders both navigate. The clock-skew protection exists specifically to prevent replayed Kerberos tickets — a fundamental part of why Kerberos is considered secure.

---

### Attack 4: Password Spraying

*Tool:* NetExec (successor to CrackMapExec)  
*Goal:* Try a small list of common passwords against all discovered usernames without triggering account lockouts.


netexec smb 192.168.56.10 -u users.txt -p passwords.txt


*Users tested:* administrator, jsmith, jdoe, svc_sql  
*Passwords tested:* Password1, Welcome1, Summer2026

*Result:*

[+] lab.local\administrator (Pwn3d!)


The Administrator account's password was in the list. Full domain admin access confirmed.

![Password spray success](screenshots/27-password-spray-success.png)

*Lesson:* Password spraying tries one password at a time across many accounts, staying below lockout thresholds. A single weak password on a privileged account undoes every other security control in the environment. This is one of the most common real-world initial access techniques.

---

### Attack 5: Remote Code Execution via PsExec

*Tool:* Impacket psexec  
*Goal:* Use the cracked Administrator credentials to obtain a remote shell on DC01.


impacket-psexec administrator:<password>@192.168.56.10


*What happened behind the scenes:*
1. Connected to the ADMIN$ share using Administrator credentials
2. Uploaded a randomly named service binary (ZhgdLbqz.exe)
3. Registered it as a Windows service (kCIq)
4. Started the service, spawning a shell

*Result:*

C:\Windows\system32> whoami
nt authority\system


Full SYSTEM-level access on the domain controller — the highest privilege level on Windows.

![SYSTEM shell on DC01 via psexec](screenshots/28-psexec-system-shell.png)

*Full attack chain:*
1. Unauthenticated scan → blocked (good hardening)
2. Authenticated LDAP → full user list exposed
3. Kerberoasting → blocked by clock skew (documented)
4. Password spray → Administrator compromised
5. PsExec → SYSTEM shell on DC

---

## Phase 3: Detection

After completing the attacks, switched to the *defender's perspective* using Windows Event Viewer on DC01 to find forensic evidence of the intrusion.

---

### Detection 1: Failed Logon Events (Event ID 4625)

*Where:* Event Viewer → Windows Logs → Security → Filter by Event ID 4625

*Result:* 4 failed logon events on 11/22/2026 — the exact timestamps matching the password spray attempts before the correct password was found.

![Failed logon events 4625](screenshots/29-event4625-failed-logons.png)

*SOC significance:* Multiple 4625 events across different accounts in a short time window is the signature pattern of a password spray. A SIEM rule alerting on "5+ failed logons across 3+ accounts within 5 minutes from the same source IP" would have caught this.

---

### Detection 2: Successful Logon Event (Event ID 4624)

*Where:* Event Viewer → Windows Logs → Security → Filter by Event ID 4624

*Result:* 2,759 successful logon events, with the attacker's successful Administrator logon visible immediately after the failed attempts.

![Successful logon event 4624](screenshots/30-event4624-successful-logon.png)

*SOC significance:* A 4624 event immediately following a cluster of 4625 events from the same source is a strong indicator of a successful spray-and-access sequence. Correlating both event IDs is a core SOC detection workflow.

---

### Detection 3: New Service Installation (Event ID 7045)

*Where:* Event Viewer → Windows Logs → System → Filter by Event ID 7045

*Result:* Service named kCIa installed by LAB\Administrator on 12/6/2026 — the exact service name that appeared in the psexec terminal output during the attack.

![psexec service installation event 7045](screenshots/31-event7045-psexec-service.png)

*SOC significance:* PsExec always creates a randomly named service on the target. Event ID 7045 showing a randomly named service installed by a user account (not SYSTEM or a known service manager) is a high-confidence indicator of psexec or similar lateral movement tools. This is a Tier 1 escalation event in any mature SOC.

---

## Key Takeaways

| Attack | Technique | MITRE ATT&CK |
|---|---|---|
| LDAP enumeration | Discovery | T1087.002 |
| Kerberoasting (attempted) | Credential Access | T1558.003 |
| Password spraying | Credential Access | T1110.003 |
| PsExec remote shell | Lateral Movement | T1569.002 |

| Detection | Event ID | Log |
|---|---|---|
| Failed logons (spray) | 4625 | Security |
| Successful logon | 4624 | Security |
| New service (psexec) | 7045 | System |

---

## Tools Used

- *VirtualBox* — virtualisation platform
- *Impacket* — Python AD attack toolkit (GetUserSPNs, psexec)
- *NetExec* — SMB/AD enumeration and attack tool
- *enum4linux-ng* — SMB/LDAP enumeration
- *nmap* — network and port scanning
- *ldapsearch* — LDAP directory queries
- *Windows Event Viewer* — log analysis and detection

---

## Skills Demonstrated

- Active Directory deployment and configuration
- Domain user and OU management
- Service Principal Name (SPN) registration
- Network segmentation with VirtualBox
- Unauthenticated and authenticated AD enumeration
- Password spraying against SMB
- Remote code execution via psexec
- Windows Security Event Log analysis
- Mapping attacks to MITRE ATT&CK framework
- Identifying detection opportunities for SOC workflows

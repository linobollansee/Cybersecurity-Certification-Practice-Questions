# Cybersecurity Certification Practice Questions

## Beginner Certifications

### 1. CompTIA Security+

* **Q1:** An organization wants to implement a cryptographic solution that ensures forward secrecy during TLS handshakes while minimizing CPU overhead on mobile devices. Which key exchange algorithm should be configured?
  * **Answer:** **ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)**. The "Ephemeral" aspect generates unique session keys for every session (ensuring forward secrecy), and Elliptic Curve cryptography achieves high security with smaller key sizes, reducing mobile CPU load.
* **Q2:** A security analyst discovers that an attacker bypassed MFA by tricking a user into authenticating against a reverse-proxy phishing server, capturing the resulting session cookie. Which security control is most effective at mitigating this specific post-authentication risk?
  * **Answer:** **Token binding** (or Continuous Access Evaluation / FIDO2 with device-bound passkeys). Cryptographically binding the session token to the TLS connection or hardware device prevents the stolen cookie from being replayed from an attacker's machine.
* **Q3:** During a disaster recovery test, a company restores a database from Sunday's full backup and Wednesday's differential backup, losing Thursday's transactions. What metric was exceeded if the company's policy allows a maximum of 4 hours of data loss?
  * **Answer:** **RPO (Recovery Point Objective)**. RPO defines the maximum acceptable amount of data loss measured in time. Losing an entire day's worth of data violates a 4-hour RPO.

---

### 2. CompTIA Network+

* **Q1:** A network administrator configures an OSPF multi-area network. Area 1 and Area 2 are both connected to Area 0, while Area 3 is only connected to Area 2. Why are routers in Area 3 failing to receive inter-area routes from Area 0?
  * **Answer:** All non-backbone areas in OSPF must directly connect to Area 0 (the backbone). Because Area 3 is separated from Area 0 by Area 2, an **OSPF Virtual Link** must be configured across Area 2 to logically connect Area 3 to the backbone.
* **Q2:** A host on VLAN 10 (`192.168.10.50/24`) is unable to communicate with a server on VLAN 20 (`192.168.20.100/24`). Packet captures show the host's ARP request for its default gateway (`192.168.10.1`) receives no reply, though the router subinterface `Gi0/0.10` is up/up. What is the most likely misconfiguration on the switch port connected to the router?
  * **Answer:** **802.1Q trunking encapsulation or native VLAN mismatch**. If the switch port is configured as an access port instead of a trunk, or if VLAN 10 is set as the untagged native VLAN on one side and tagged on the other, the router will drop the frames.
* **Q3:** You are troubleshooting intermittent packet drops across an MPLS VPN tunnel where large file transfers fail, but ICMP pings succeed. What specific mechanism and setting should you adjust on the router interfaces?
  * **Answer:** Adjust the **IP MTU and TCP MSS (Maximum Segment Size)**. MPLS adds extra labels (4 bytes per label) to the frame header; if the total packet exceeds the interface MTU and the "Don't Fragment" (DF) bit is set, packets are silently dropped (PMTUD black hole).

---

### 3. CompTIA A+

* **Q1:** A Windows workstation fails to boot after a firmware update, displaying an "Inaccessible Boot Device" BSOD. Entering the UEFI settings reveals that the update reset the storage controller mode. Which two settings should you toggle between to restore booting without reinstalling Windows?
  * **Answer:** **AHCI and RAID** (or Intel RST/VMD). Windows installs specific storage drivers based on the mode active during installation; switching from RAID to AHCI (or vice versa) causes the OS to lose access to the boot drive.
* **Q2:** A laser printer produces pages with a repeating ghost image of the text spaced exactly 75.4 mm apart down the page. What specific component needs replacement?
  * **Answer:** **The imaging drum (OPC drum)**. Repeating defects are diagnosed by measuring the distance between marks and comparing it to the circumference ($C = \pi d$) of the printer's rollers; 75.4 mm corresponds to a standard 24 mm diameter drum.
* **Q3:** A technician installs an NVMe M.2 SSD into the primary M.2 slot of a motherboard, and subsequently, two SATA ports on the motherboard stop detecting connected drives. Why did this happen?
  * **Answer:** **PCIe lane / SATA controller bandwidth sharing**. Many consumer motherboards share physical PCIe lanes or chipset HSIO lanes between specific M.2 slots and SATA ports; populating the M.2 slot automatically disables the corresponding SATA ports.

---

### 4. CompTIA Linux+

* **Q1:** A systemd service fails to start with a `Permission Denied` error when attempting to bind to port 80, even though `ls -l` shows the binary has standard permissions and the service unit runs as a non-root user. How do you allow this specific binary to bind to privileged ports without granting it full sudo or SUID root privileges?
  * **Answer:** Use **Linux Capabilities** via `setcap 'cap_net_bind_service=+ep' /path/to/binary` (or add `AmbientCapabilities=CAP_NET_BIND_SERVICE` in the systemd unit file).
* **Q2:** A server runs out of disk space (`No space left on device`), yet `df -h` shows `/var` is only 60% full. What command reveals the exact cause, and what is the most likely issue?
  * **Answer:** Run `df -i`. The filesystem has **run out of inodes** (100% `IUse%`), typically caused by millions of tiny, zero-byte files (e.g., uncleaned session files or mail queue files) exhausting the inode table before disk blocks are filled.
* **Q3:** You modify `/etc/fstab` to mount a new NFS share, and upon reboot, the server drops into emergency mode because the network isn't initialized when fstab is processed. Which mount option prevents boot failure for network filesystems?
  * **Answer:** `_netdev` (and optionally `nofail`). The `_netdev` option tells systemd to delay mounting the filesystem until the network stack is online.

---

### 5. ISC2 CC (Certified in Cybersecurity)

* **Q1:** A bank implements a biometric fingerprint scanner that consistently rejects authorized employees when their hands are cold, forcing them to use a fallback PIN. In biometric terminology, which error rate is high, and how does adjusting the sensitivity threshold affect the system?
  * **Answer:** The **False Rejection Rate (FRR)** is high. Lowering the sensitivity threshold will decrease FRR (fewer valid users rejected) but will simultaneously increase the **False Acceptance Rate (FAR)** (higher risk of unauthorized users being accepted).
* **Q2:** Under the ISC2 Code of Ethics, a security analyst discovers a critical vulnerability in their company's flagship product right before launch, and management orders them to hide it until the next patch cycle. Which two canons are in direct tension, and which takes precedence?
  * **Answer:** *"Protect society, the common good, necessary public trust and confidence, and the infrastructure"* (**Canon 1**) conflicts with *"Provide diligent and competent service to principals"* (**Canon 3**). **Canon 1** always takes precedence over service to an employer.
* **Q3:** During a fire in a server room housing high-voltage electrical equipment, an automated suppression system discharges an agent that removes heat and interrupts the chemical chain reaction without leaving conductive residue or displacing oxygen to lethal levels. Which fire class and suppression agent are involved?
  * **Answer:** **Class C fire** (energized electrical equipment) and a **clean agent** (such as FM-200 or Novec 1230).

---

### 6. CCNA (Cisco Certified Network Associate)

* **Q1:** Examine the following routing table entries:
  * `O 10.10.0.0/16 [110/20] via 192.168.1.1`
  * `D 10.10.1.0/24 [90/28160] via 192.168.1.2`
  * `S 10.10.1.0/25 [1/0] via 192.168.1.3`
  
  If a packet arrives destined for `10.10.1.130`, which next-hop IP address will the router forward it to, and why?
  * **Answer:** **`192.168.1.2`**. Although the static route (`/25`) has the lowest Administrative Distance (`1`), `10.10.1.130` falls outside the `10.10.1.0 - 10.10.1.127` range. Between the remaining matching routes (`/16` and `/24`), the router uses **Longest Prefix Match**, selecting `/24` (`192.168.1.2`) over `/16`.
* **Q2:** Two Cisco switches are connected via an EtherChannel bundle using LACP. Switch A is configured with `channel-group 1 mode passive`, and Switch B is configured with `channel-group 1 mode auto`. Why does the Port-Channel fail to form?
  * **Answer:** **Protocol mismatch and passive negotiation failure**. `mode passive` is an LACP setting, while `mode auto` is a PAgP (Cisco proprietary) setting. Even if both used LACP, two passive sides will never initiate negotiation; at least one side must be `active`.
* **Q3:** On a switch running Rapid PVST+, a host plugged into `Fa0/1` experiences a 30-second network delay every time its NIC wakes from sleep, causing DHCP timeouts. PortFast is enabled globally (`spanning-tree portfast default`), so why is the port still going through Listening and Learning states?
  * **Answer:** `Fa0/1` is configured as a **trunk port** (or dynamically negotiated a trunk via DTP). Global `portfast default` only applies to non-trunking access ports; if the port is in `dynamic desirable/auto` mode and forms a trunk, PortFast will not engage unless explicitly forced.

---

### 7. eJPT (INE Junior Penetration Tester)

* **Q1:** During an internal engagement, you compromise a dual-homed Linux web server (`10.10.1.5` and `172.16.50.5`). You establish a Meterpreter session and want to run `nmap` from your Kali machine against the internal `172.16.50.0/24` subnet, which is unreachable directly. What two steps are required to route native Nmap traffic through Meterpreter?
  * **Answer:** First, add a route inside Metasploit (`run autoroute -s 172.16.50.0/24`), and second, start a SOCKS proxy module (`auxiliary/server/socks_proxy`) in Metasploit combined with `proxychains` on Kali (`proxychains nmap -sT -Pn 172.16.50.x`).
* **Q2:** You find an SMB share accessible via null session (`smbclient -N -L //target`). You download a `SAM` and `SYSTEM` registry hive backup from an IT admin's folder. Which tool and syntax extracts the local NTLM password hashes offline?
  * **Answer:** `impacket-secretsdump` using `impacket-secretsdump -sam SAM -system SYSTEM LOCAL`.
* **Q3:** While testing a PHP web application, you discover a Local File Inclusion (LFI) vulnerability at `index.php?page=about.php`, and you confirm you can read `/etc/passwd`. How can you escalate this LFI to Remote Code Execution (RCE) if you also have anonymous FTP write access or SSH access to the server's auth logs?
  * **Answer:** **Log Poisoning**. Inject a PHP webshell payload (`<?php system($_GET['cmd']); ?>`) into the SSH username field during a failed login attempt (writing it to `/var/log/auth.log`) or upload it via FTP, then include that file path through the LFI parameter (`?page=../../../../var/log/auth.log&cmd=id`).

---

### 8. SC-900 (Microsoft Security, Compliance, and Identity Fundamentals)

* **Q1:** A company uses Microsoft Entra ID and wants to ensure that users accessing sensitive financial apps from unmanaged personal laptops can view documents in the browser, but are blocked from downloading, printing, or syncing them locally. Which combination of Entra ID and Defender features enforces this?
  * **Answer:** **Microsoft Entra Conditional Access** (configured with *Use app enforced restrictions*) integrated with **Microsoft Defender for Cloud Apps** (Conditional Access App Control / session policies).
* **Q2:** How does Microsoft Sentinel differ fundamentally from Microsoft Defender XDR in an enterprise SOC architecture?
  * **Answer:** **Microsoft Defender XDR** is an Extended Detection and Response suite that natively protects and correlates alerts across Microsoft endpoints, identities, email, and cloud apps, whereas **Microsoft Sentinel** is a cloud-native SIEM and SOAR platform capable of ingesting, correlating, and automating responses across both Microsoft and third-party multi-cloud/on-premises data sources.
* **Q3:** A compliance officer needs to ensure that emails containing European credit card numbers cannot be sent outside the organization, and if a user attempts to attach a file containing them in Teams, the file is automatically blocked. Which Microsoft Purview solution handles this?
  * **Answer:** **Microsoft Purview Data Loss Prevention (DLP)** utilizing Sensitive Information Types (SITs).

---

### 9. AZ-900 (Microsoft Azure Fundamentals)

* **Q1:** An enterprise deploys an application across three Virtual Machines inside a single Availability Set, configured with 2 Fault Domains and 5 Update Domains. If Azure performs planned hardware maintenance on the underlying racks, what is the maximum number of VMs guaranteed to remain online simultaneously?
  * **Answer:** **2 VMs**. During planned maintenance, Azure reboots one Update Domain at a time. With 3 VMs distributed across 5 Update Domains, each VM sits in its own Update Domain, meaning at most 1 VM is rebooted at once.
* **Q2:** A company applies a `CanNotDelete` resource lock at the Resource Group level, and a `ReadOnly` lock on a specific Storage Account inside that Resource Group. An administrator with the Owner role attempts to upload a blob to that Storage Account. What happens and why?
  * **Answer:** **The upload fails**. Resource locks inherit downward and apply to all users regardless of RBAC role (even Owner). Furthermore, a `ReadOnly` lock prevents data-plane write operations on storage accounts because listing keys (required to write data) is treated as a POST/write action.
* **Q3:** What is the architectural difference between an Azure Region Pair and Availability Zones regarding disaster recovery?
  * **Answer:** **Availability Zones** are physically separate datacenters within a single region (low latency, protects against local datacenter failure), whereas an **Azure Region Pair** consists of two geographically separated regions at least 300 miles apart within the same geography (protects against broad regional disasters and staggers platform updates).

---

### 10. SSCP (ISC2 Systems Security Certified Practitioner)

* **Q1:** A database administrator implements Polyinstantiation in a multi-level security (MLS) relational database. What specific covert channel attack is this technique designed to prevent?
  * **Answer:** **Inference attacks**. By allowing multiple rows with the same primary key to exist with different security classification labels, low-clearance users cannot deduce the existence of top-secret records by receiving a "Primary Key Violation" error when attempting to insert a matching key.
* **Q2:** An organization transitions from synchronous stream ciphers to AES-GCM (Galois/Counter Mode) for disk and network encryption. Aside from confidentiality, what critical security property does GCM natively provide that CBC mode lacks without an additional HMAC?
  * **Answer:** **Authenticated Encryption with Associated Data (AEAD)**—specifically, built-in integrity and authenticity verification alongside confidentiality.
* **Q3:** During a post-incident review, a practitioner discovers that an attacker maintained persistence by modifying the Master Boot Record (MBR) before the operating system kernel loaded. Which hardware-backed security control would have detected and blocked this modification during boot?
  * **Answer:** **UEFI Secure Boot** working in conjunction with a **Trusted Platform Module (TPM)** (Measured Boot).

---

## Red Team Certifications

### 11. OSCP (OffSec Certified Professional)

* **Q1:** You gain a low-privilege shell on a Windows machine and find a service running as `NT AUTHORITY\SYSTEM` whose binary path is `C:\Program Files\Custom App\Service Monitor\svc.exe` without quotes. However, you only have write permissions to `C:\Program Files\Custom App\` and not `C:\`. Why will dropping `Program.exe` in `C:\` fail, and what exact filename and path will successfully hijack the service?
  * **Answer:** Dropping `C:\Program.exe` fails because you lack write permissions to `C:\`. Windows parses unquoted paths sequentially at each space; therefore, placing your malicious binary at **`C:\Program Files\Custom App\Service.exe`** will be executed by SYSTEM before it reaches `Service Monitor\svc.exe`.
* **Q2:** During an Active Directory exam set, you compromise a user who has `GenericWrite` permissions over a domain user account `svc_sql` that has an SPN configured. Walk through the exact attack chain to escalate to `svc_sql` without knowing their current password.
  * **Answer:** Perform a **Targeted Kerberoasting** attack: use `GenericWrite` to add a fake SPN (`servicePrincipalName`) to `svc_sql` (or use the existing one), request a TGS ticket for that SPN (`GetUserSPNs.py`), crack the TGS hash offline with `hashcat -m 13100`, and remove the fake SPN afterward.
* **Q3:** You have a reverse shell on a Linux target where `find / -perm -4000 2>/dev/null` reveals a custom SUID binary owned by root that calls `tar -czf /tmp/backup.tar.gz *` using a relative path without specifying `/usr/bin/tar`. How do you exploit this for root?
  * **Answer:** **PATH Hijacking**. Create a malicious script named `tar` in `/tmp` containing `/bin/bash -p`, make it executable (`chmod +x /tmp/tar`), prepend `/tmp` to your environment variable (`export PATH=/tmp:$PATH`), and run the SUID binary.

---

### 12. CEH (EC-Council Certified Ethical Hacker)

* **Q1:** An attacker sends a TCP packet with the `URG`, `PSH`, and `FIN` flags set to a target port, receiving no response, whereas sending the same packet to another port returns an `RST` packet. What scan type is being performed, and what does "no response" indicate on a RFC-compliant TCP/IP stack (such as Linux)?
  * **Answer:** An **Xmas Tree Scan** (`nmap -sX`). On RFC 793-compliant systems, no response indicates the port is **Open|Filtered**, whereas an `RST` indicates the port is **Closed** (note: Windows ignores RFC 793 and sends `RST` for both).
* **Q2:** An attacker intercepts traffic between a client and a server using ARP spoofing and uses a tool to downgrade HTTPS connections to HTTP by rewriting `https://` links to `http://` in the server's response while maintaining an HTTPS session with the real server. What attack is this, and which HTTP response header completely defeats it on modern browsers (assuming prior visits)?
  * **Answer:** **SSL Stripping** (`sslstrip`), which is mitigated by **HSTS (HTTP Strict Transport Security)** (`Strict-Transport-Security` header), forcing the browser to refuse plain HTTP connections.
* **Q3:** During an IoT assessment, an attacker captures rolling-code RF signals from a garage door opener while simultaneously jamming the receiver so the legitimate door never opens, then replays the first captured code after capturing a second one. What is the specific name of this attack?
  * **Answer:** **RollJam attack** (exploiting rolling code synchronization windows via simultaneous jamming and sniffing).

---

### 13. PNPT (TCM Security Practical Network Penetration Tester)

* **Q1:** During an external OSINT phase before touching any client IP addresses, how can an operator uncover valid employee email formats and leaked plaintext passwords that could be used for password spraying against an exposed OWA/VPN portal?
  * **Answer:** Query **breach databases** (such as DeHashed, Have I Been Pwned, or Intelligence X) using the target's domain name, cross-reference employee naming conventions via LinkedIn/Hunter.io, and identify seasonal/company-specific password patterns for targeted spraying.
* **Q2:** Inside an Active Directory environment, LLMNR and NBT-NS have been disabled via Group Policy, yet Responder is still able to capture NTLMv2 hashes on the local broadcast segment during morning login hours. Which third poisoning protocol in Responder is responsible?
  * **Answer:** **MDNS (Multicast DNS)** (or WPAD over DHCPv6/IPv6 DNS takeover via `mitm6`).
* **Q3:** You obtain a Domain Admin hash during a PNPT exam, and now you need to prove full domain compromise in your report. Which specific command using Impacket's `secretsdump.py` extracts the `krbtgt` hash, and why is capturing `krbtgt` considered complete domain persistence?
  * **Answer:** `impacket-secretsdump -just-dc-user krbtgt domain/admin@dc-ip`. Compromising the `krbtgt` account allows an attacker to forge **Golden Tickets** (arbitrary TGTs for any user with any group membership), persisting even after Domain Admin passwords are reset (until `krbtgt` is reset twice).

---

### 14. CRTP (Altered Security Certified Red Team Professional)

* **Q1:** You are on a domain-joined workstation with an unconstrained delegation server (`SQL01`) compromised as local admin. How can you coerce a Domain Controller (`DC01`) to authenticate to `SQL01` so you can extract the DC's TGT from LSASS memory using Rubeus?
  * **Answer:** Execute the **Printer Bug (SpoolSample)** or **PetitPotam** from `SQL01` targeting `DC01` (`SpoolSample.exe DC01 SQL01`) while running `Rubeus.exe monitor /interval:5 /nowrap` on `SQL01` to capture the incoming `DC01$` TGT, then inject it with `ptt` and perform a DCSync attack.
* **Q2:** In a multi-domain forest (`child.corp.local` -> `corp.local`), you have compromised Domain Admin on the child domain. How do you escalate to Enterprise Admin in the root domain using the trust relationship?
  * **Answer:** Forge a **Golden Ticket** (or Inter-Realm Trust Ticket) on the child domain using the child's `krbtgt` hash, and inject the Enterprise Admins SID (`S-1-5-21-<RootDomainSID>-519`) into the ticket's `ExtraSids` (`SIDHistory`) field using Mimikatz or Rubeus, bypassing SID filtering within the same forest.
* **Q3:** Why does running `Invoke-Mimikatz` directly in PowerShell fail on a modern Windows 10/11 target even when Windows Defender real-time protection is bypassed, and what mechanism blocks it before execution?
  * **Answer:** **AMSI (Antimalware Scan Interface)** intercepts the script buffer inside `System.Management.Automation.dll` prior to execution and passes it to the AV engine for signature inspection, requiring an in-memory AMSI bypass (e.g., patching `AmsiScanBuffer` or forcing `amsiInitFailed`).

---

### 15. CRTO (Zero-Point Security Certified Red Team Operator)

* **Q1:** When operating a Cobalt Strike Beacon in a mature EDR environment, why is using the default spawn and inject behavior (`execute-assembly`, `powerpick`) considered high-risk OPSEC, and how do you configure Malleable C2 to mitigate this?
  * **Answer:** Default post-exploitation commands spawn a sacrificial process (`rundll32.exe`) and inject into it using `CreateRemoteThread`, which triggers heavy EDR behavioral telemetry (unbacked memory execution + cross-process injection). Instead, configure `post-ex { set spawnto_x64 ... }` to a legitimate binary, use syscall/indirect syscall sleep masks and allocation methods (`VirtualAllocEx` via syscalls), or use inline-execute **BOFs (Beacon Object Files)** to run directly inside the Beacon process without spawning child processes.
* **Q2:** You have an SMB Beacon linked to an HTTP Beacon on a pivot host. When attempting to laterally move to a target workstation via `jump psexec64`, the command succeeds, but the SMB Beacon never links. What are the two most common causes?
  * **Answer:** Either **Windows Defender Firewall** on the target workstation is blocking inbound TCP port `445` (named pipes over SMB), or the **named pipe name** specified in the SMB listener conflicts with an existing pipe / is flagged by EDR pipe monitoring.
* **Q3:** An operator discovers an Active Directory Certificate Services (ADCS) template vulnerable to ESC1 (enrollee supplies subject + Client Authentication EKU + low-privilege enrollment rights). Using Certify in Cobalt Strike, what exact flag allows requesting a certificate on behalf of a Domain Administrator?
  * **Answer:** `/altname:<DomainAdminUsername>` (e.g., `Certify.exe request /ca:CA-SERVER\CA-NAME /template:VulnTemplate /altname:Administrator`), populating the Subject Alternative Name (SAN) to authenticate as the administrator via PKINIT.

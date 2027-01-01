# TryHackMe Walkthroughs

A collection of detailed walkthroughs for TryHackMe rooms I have completed, organized by the primary skill and attack vector each room focuses on. Every writeup documents the full process from start to finish: enumeration, the foothold and how the exploit works, privilege escalation, flag capture, and the tools used.

## Topics

- [Web Exploitation](#web-exploitation)
- [CVE and Remote Code Execution](#cve-and-remote-code-execution)
- [Steganography](#steganography)
- [OSINT](#osint)
- [Network and Traffic Analysis](#network-and-traffic-analysis)
- [Enumeration and Linux Fundamentals](#enumeration-and-linux-fundamentals)
- [Password and Hash Cracking](#password-and-hash-cracking)
- [Phishing Analysis](#phishing-analysis)

---

## Web Exploitation
Rooms where the foothold comes through a web application: file-upload bypasses, broken access control, CMS flaws, and enumeration-driven entry points.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [grep](Web-Exploitation/grep/walkthrough.md) | Easy | Source-code review, commit-history secrets, magic-byte upload bypass, breach lookup |
| [Root Me](Web-Exploitation/Root%20Me/walkthrough.md) | Easy | Arbitrary file upload, reverse shell, sudo privilege escalation |
| [Pickle Rick](Web-Exploitation/Pickle%20Rick/walkthrough.md) | Easy | Source-code recon, restricted command panel, sudo misconfiguration |
| [Startup](Web-Exploitation/Startup/walkthrough.md) | Easy | Anonymous FTP write to web root, pcap credential harvest, writable root-cron script |
| [ToolsRus](Web-Exploitation/ToolsRus/walkthrough.md) | Easy | Directory enumeration, Nikto, Tomcat Manager exploitation |
| [Gaming Server](Web-Exploitation/Gaming%20Server/walkthrough.md) | Easy | Web enumeration, SSH key cracking, LXD group privilege escalation |
| [Lazy Admin](Web-Exploitation/Lazy%20Admin/walkthrough.md) | Easy | CMS exploitation, reverse shell, sudo misconfiguration |
| [Easy Peasy](Web-Exploitation/Easy%20Peasy/walkthrough.md) | Easy | Web enumeration, encoding, steganography, cron-based privilege escalation |
| [Neighbor](Web-Exploitation/Neighbor/walkthrough.md) | Easy | Broken access control via parameter manipulation |
| [TakeOver](Web-Exploitation/TakeOver/walkthrough.md) | Easy | Subdomain enumeration and discovery |
| [Wgel CTF](Web-Exploitation/Wgel%20CTF/walkthrough.md) | Easy | Exposed SSH key via recursive web enum, sudo wget file read/write, /etc/passwd overwrite to root |
| [Mustacchio](Web-Exploitation/Mustacchio/walkthrough.md) | Easy | Backup-file hash crack, XXE file disclosure of SSH key, SUID binary PATH hijacking to root |
| [Chill Hack](Web-Exploitation/Chill%20Hack/walkthrough.md) | Easy | Command-injection filter bypass, sudo script abuse, steganography credential recovery, docker group to root |
| [Overpass](Web-Exploitation/Overpass/walkthrough.md) | Easy | Client-side auth bypass via forged cookie, SSH key cracking, writable /etc/hosts + root cron to root |
| [Thompson](Web-Exploitation/Thompson/walkthrough.md) | Easy | Tomcat Manager default credentials, WAR reverse shell, writable root-cron script privilege escalation |
| [Plotted TMS](Web-Exploitation/Plotted%20TMS/walkthrough.md) | Easy | SQLi auth bypass + unrestricted file upload RCE (Exploit-DB 50221), writable-directory cron hijack, doas openssl file-read to root |
| [mKingdom](Web-Exploitation/mKingdom/walkthrough.md) | Easy | Concrete5 default-creds + file-upload RCE (CVE-2020-24986 class), credential reuse user pivots, writable /etc/hosts + root curl\|bash cron to SUID bash |
| [Gallery](Web-Exploitation/Gallery/walkthrough.md) | Easy | SQLi auth bypass + avatar `.php` upload RCE (Simple Image Gallery, CVE-2023-27040 / Exploit-DB 50214), readable home backup leaks password via .bash_history, sudo script + nano GTFOBins to root |
| [ColddBox](Web-Exploitation/ColddBox/walkthrough.md) | Easy | WordPress user enum + wpscan password brute force, theme-editor `404.php` reverse shell, wp-config credential reuse to user, sudo vim GTFOBins to root |
| [IDE](Web-Exploitation/IDE/walkthrough.md) | Easy | Anonymous FTP username leak, Codiad 2.8.4 authenticated RCE (CVE-2018-14009, Exploit-DB 49705), `.bash_history` credential reuse to user, writable systemd service file + sudo restart to root |
| [Year of the Rabbit](Web-Exploitation/Year%20of%20the%20Rabbit/walkthrough.md) | Easy | CSS-comment breadcrumb, Burp-revealed hidden directory, data hidden in a PNG (binwalk/strings), Hydra FTP brute force, Brainfuck-decoded SSH creds, hidden-file credential leak, sudo vi CVE-2019-14287 to root |
| [Lookup](Web-Exploitation/Lookup/walkthrough.md) | Easy | Login username-enumeration oracle (ffuf) + Hydra brute, elFinder 2.1.47 RCE (CVE-2019-9194), `pwm` SUID PATH-hijack leaks a password list, SSH brute to user, sudo `look` arbitrary file read to root |
| [Dav](Web-Exploitation/Dav/walkthrough.md) | Easy | WebDAV default credentials (`wampp:xampp`), authenticated PHP upload to reverse shell, sudo NOPASSWD `/bin/cat` arbitrary file read to root |
| [Archangel](Web-Exploitation/Archangel/walkthrough.md) | Easy | Vhost discovery, LFI on `test.php` with `..//` filter bypass, `php://filter` source read, Apache log poisoning to RCE, world-writable cron script (www-data to archangel), SUID `backup` PATH hijack to root |
| [Blog](Web-Exploitation/Blog/walkthrough.md) | Medium | WordPress 5.0, XML-RPC credential brute force, image-crop metadata RCE (CVE-2019-8942/8943) via Metasploit, custom SUID `checker` binary reversed in Ghidra (env-var gate) to root |
| [Vulnversity](Web-Exploitation/Vulnversity/walkthrough.md) | Easy | File-upload extension-filter bypass (`.phtml`) via Burp Intruder to reverse shell, SUID `systemctl` GTFOBins service abuse to root |
| [The Cod Caper](Web-Exploitation/The%20Cod%20Caper/walkthrough.md) | Easy | SQLi on admin login (sqlmap), command-execution page to reverse shell, SSH key pivot, ret2text buffer overflow on a SUID binary (pwndbg/pwntools) leaks root hash to root |

## CVE and Remote Code Execution
Rooms built around a specific named vulnerability leading to remote code execution.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [Source](CVE-and-RCE/Source/walkthrough.md) | Easy | Webmin 1.890 backdoor, CVE-2019-15107, unauthenticated RCE as root |
| [Ignite](CVE-and-RCE/Ignite/walkthrough.md) | Easy | Fuel CMS, CVE-2018-16763, remote code execution |
| [Vulnerability Capstone](CVE-and-RCE/Vulnerability%20Capstone/walkthrough.md) | Easy | CVE research, Fuel CMS exploitation |
| [Agent T](CVE-and-RCE/Agent%20T/walkthrough.md) | Easy | PHP 8.1.0-dev User-Agentt backdoor, remote code execution |
| [Simple CTF](CVE-and-RCE/Simple%20CTF/walkthrough.md) | Easy | CMS Made Simple SQL injection, CVE-2019-9053, sudo vim privilege escalation |
| [Tomghost](CVE-and-RCE/Tomghost/walkthrough.md) | Easy | Apache Tomcat AJP "Ghostcat", CVE-2020-1938, file read to SSH creds, sudo zip privilege escalation |
| [Billing](CVE-and-RCE/Billing/walkthrough.md) | Easy | MagnusBilling unauthenticated command injection, CVE-2023-30258, sudo fail2ban-client privilege escalation |
| [Publisher](CVE-and-RCE/Publisher/walkthrough.md) | Easy | SPIP 4.2.0 unauthenticated RCE, CVE-2023-27372, SSH key pivot, AppArmor ash breakout via dynamic linker, SUID run_container privilege escalation |

## Steganography
Rooms where data hidden inside files is a core step in the attack chain.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [UA High School](Steganography/UA%20High%20School/walkthrough.md) | Easy | Recursive enumeration, command-injection web shell, file-signature repair, steghide, eval sudo-script privilege escalation |
| [Madness](Steganography/Madness/walkthrough.md) | Easy | File-signature repair, steghide, GNU Screen 4.5.0 SUID privilege escalation |
| [Lian_Yu](Steganography/Lian_Yu/walkthrough.md) | Easy | Recursive web enumeration, Base58-decoded FTP password, StegSeek on a JPG to recover an SSH password, sudo `pkexec` privilege escalation |
| [Agent Sudo](Steganography/Agent%20Sudo/walkthrough.md) | Easy | FTP enumeration, steghide, sudo bypass CVE-2019-14287 |
| [Brooklyn Nine Nine](Steganography/Brooklyn%20Nine%20Nine/walkthrough.md) | Easy | Anonymous FTP, steghide, Hydra SSH brute force, sudo privilege escalation |

## OSINT
Rooms solved by gathering and correlating open-source intelligence.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [OhSINT](OSINT/OhSINT/walkthrough.md) | Easy | EXIF metadata, cross-platform pivoting, WiGLE BSSID lookup |
| [Fowsniff CTF](OSINT/Fowsniff%20CTF/walkthrough.md) | Easy | OSINT credential discovery, POP3 mail, MOTD privilege escalation |
| [Sakura Dojo](OSINT/Sakura%20Dojo/walkthrough.md) | Easy | Metadata and PGP pivoting, username correlation, blockchain tracing, photo geolocation |

## Network and Traffic Analysis
Rooms centered on packet capture analysis and network scanning.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [Smag Grotto](Network-and-Traffic-Analysis/Smag%20Grotto/walkthrough.md) | Easy | Packet-capture credential harvest, writable cron-script privilege escalation |
| [Intermediate Nmap](Network-and-Traffic-Analysis/Intermediate%20Nmap/walkthrough.md) | Easy | Nmap methodology and service enumeration |

## Enumeration and Linux Fundamentals
Enumeration-heavy rooms and drills in core Linux skills.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [Basic Pentesting](Enumeration-and-Linux-Fundamentals/Basic%20Pentesting/walkthrough.md) | Easy | Service enumeration, SMB, SSH private-key cracking with ssh2john |
| [Bounty Hunter](Enumeration-and-Linux-Fundamentals/Bounty%20Hunter/walkthrough.md) | Easy | FTP enumeration, login bypass, sudo python privilege escalation |
| [Ninja Skills](Enumeration-and-Linux-Fundamentals/Ninja%20Skills/walkthrough.md) | Easy | Linux file-system enumeration with find, grep, and hashing |
| [Kenobi](Enumeration-and-Linux-Fundamentals/Kenobi/walkthrough.md) | Easy | SMB/NFS/FTP service enumeration, ProFTPd 1.3.5 mod_copy (CVE-2015-3306) to stage SSH key, NFS export mount to retrieve it, SUID `menu` PATH hijack to root |

## Password and Hash Cracking
Rooms focused on identifying and cracking hashes.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [Crack the Hash](Password-and-Hash-Cracking/Crack%20the%20Hash/walkthrough.md) | Easy | Hash identification, wordlist attacks with hashcat and John the Ripper |
| [Brute It](Password-and-Hash-Cracking/Brute%20It/walkthrough.md) | Easy | hydra HTTP-form brute force, SSH key passphrase crack (ssh2john), sudo /bin/cat shadow crack to root |
| [Anonforce](Password-and-Hash-Cracking/Anonforce/walkthrough.md) | Easy | Anonymous FTP leaks a PGP key + encrypted backup, crack the key passphrase (gpg2john), decrypt a shadow backup, crack root's hash to SSH root |

## Phishing Analysis
Blue-team rooms centered on analyzing phishing emails: header forensics, sender spoofing, SPF/DMARC, and malicious attachments.

| Room | Difficulty | Key Techniques |
|------|------------|----------------|
| [The Greenholt Phish](Phishing-Analysis/The%20Greenholt%20Phish/walkthrough.md) | Easy | BEC email header analysis, Reply-To spoofing, SPF/DMARC inspection, attachment hashing and file-type analysis |

---

Each room folder contains its full `walkthrough.md`. Writeups are my own; where a room required a public exploit written by someone else, that author is credited within the writeup.

## 🔗 Connect
- [My TryHackMe Profile](https://tryhackme.com/p/yourusername)
- [LinkedIn](https://linkedin.com/in/aminuz-zaman)

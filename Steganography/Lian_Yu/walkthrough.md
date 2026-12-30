# Lian_Yu -- TryHackMe Writeup

**Difficulty:** Easy  
**Category:** Web Enumeration / Steganography / Privilege Escalation

## Introduction

Lian_Yu is an Arrowverse-themed "follow the breadcrumbs" box. Deep web enumeration uncovers a hidden numeric directory and a `.ticket` file holding a Base58-encoded FTP password. FTP access yields images that hide a password via steganography; cracking the stego with StegSeek recovers an SSH password for the `slade` user. Privilege escalation is a one-liner: `slade` can run `/usr/bin/pkexec` as root via sudo, which spawns a root shell.

## Enumeration

### Nmap Scan

```bash
nmap -sVC -p- -T4 10.66.129.1 -oN nmap-scan.txt
```

<img width="1920" height="838" alt="nmap-scan" src="images/01-nmap-scan.png" />

Open ports:

- **21/tcp** - vsftpd 3.0.2
- **22/tcp** - OpenSSH 6.7p1 (Debian)
- **80/tcp** - Apache httpd, page title "Purgatory"
- **111/tcp** - rpcbind (only `status` registered behind it - no NFS, so a dead end here)

### Web Enumeration

The homepage is an Arrowverse fan page about Oliver Queen and Lian Yu - lore, nothing actionable:

<img width="1920" height="1006" alt="website-home" src="images/02-website-home.png" />

Directory brute-forcing the root turns up `/island`:

```bash
ffuf -u http://10.66.129.1/FUZZ -w /usr/share/wordlists/dirb/big.txt -e .php,.txt,.py,.html,.css,.js -mc 200,301,302
```

<img width="1920" height="698" alt="ffuf-root" src="images/03-ffuf-root.png" />

`/island` says "Ohh Noo, Don't Talk..." and teases a **Code Word**:

<img width="1920" height="1001" alt="island-codeword" src="images/04-island-codeword.png" />

The code word is hidden with white-on-white text - view the page source to read it: **`vigilante`**.

<img width="1071" height="472" alt="island-viewsource-vigilante" src="images/05-island-viewsource-vigilante.png" />

### Deeper directory enumeration

Fuzzing `/island` (a numeric wordlist works well, per the "in numbers" hint) reveals a hidden **4-digit directory, `2100`**:

```bash
ffuf -u http://10.66.129.1/island/FUZZ -w numbers.txt -mc 200,301,302
```

<img width="1365" height="645" alt="ffuf-island-2100" src="images/06-ffuf-island-2100.png" />

`/island/2100` is a page with a (dead) YouTube embed:

<img width="1920" height="1002" alt="2100-page" src="images/07-2100-page.png" />

Its source has the next hint - a comment: *"you can avail your .ticket here but how?"*:

<img width="1920" height="997" alt="2100-viewsource-ticket" src="images/08-2100-viewsource-ticket.png" />

So fuzz `/island/2100` for files with a `.ticket` extension:

```bash
ffuf -u http://10.66.129.1/island/2100/FUZZ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -e .ticket -mc 200,301,302
```

<img width="1466" height="855" alt="ffuf-ticket" src="images/09-ffuf-ticket.png" />

That finds **`green_arrow.ticket`**, which contains a token:

```
This is just a token to get into Queen's Gambit(Ship)
RTy8yhBQdscX
```

<img width="796" height="197" alt="green-arrow-token" src="images/10-green-arrow-token.png" />

## Foothold

### Decoding the token (Base58)

The token isn't a password yet. Running it through CyberChef's **Magic** detects a Base58 candidate:

<img width="1920" height="995" alt="cyberchef-magic-base58" src="images/11-cyberchef-magic-base58.png" />

Applying **From Base58** decodes `RTy8yhBQdscX` to **`!#th3h00d`**:

<img width="1920" height="1002" alt="cyberchef-base58-decode" src="images/12-cyberchef-base58-decode.png" />

### FTP access

That's the FTP password for the `vigilante` user (the web code word):

```bash
ftp 10.66.129.1
# Name: vigilante   Password: !#th3h00d
```

<img width="1920" height="734" alt="ftp-login-files" src="images/13-ftp-login-files.png" />

The directory holds `Leave_me_alone.png`, `Queen's_Gambit.png`, and `aa.jpg` - download them all:

```bash
ftp> get aa.jpg
ftp> get Leave_me_alone.png
ftp> get Queen's_Gambit.png
```

<img width="1920" height="959" alt="ftp-download" src="images/14-ftp-download.png" />

Listing `/home` shows two users, `slade` and `vigilante` - `slade` is the target for the next step:

<img width="1001" height="168" alt="ftp-home-users" src="images/15-ftp-home-users.png" />

### Steganography

`steghide` on `aa.jpg` with a blank passphrase fails, so brute-force the stego passphrase with **StegSeek** against rockyou:

```bash
steghide extract -sf aa.jpg          # fails - needs a passphrase
stegseek --crack aa.jpg              # cracks it
```

<img width="945" height="376" alt="stegseek-crack" src="images/16-stegseek-crack.png" />

StegSeek finds the passphrase **`password`** and extracts an embedded file - a ZIP archive (`ss.zip`), written as `aa.jpg.out`:

<img width="1920" height="737" alt="extracted-zip" src="images/17-extracted-zip.png" />

Unzip it to get two files, `passwd.txt` (a troll note) and `shado`:

```bash
unzip aa.jpg.out
cat passwd.txt      # "This is your visa to Land on Lian_Yu" - decoy
```

<img width="1300" height="632" alt="unzip-passwd-shado" src="images/18-unzip-passwd-shado.png" />

`shado` holds the real secret - **`M3tahuman`**:

```bash
cat shado
```

<img width="671" height="109" alt="cat-shado" src="images/19-cat-shado.png" />

### SSH as slade

The recovered string is `slade`'s SSH password (SSH as `vigilante` is denied - wrong user):

<img width="1274" height="396" alt="ssh-vigilante-fail" src="images/20-ssh-vigilante-fail.png" />

```bash
ssh slade@10.66.129.1      # password: M3tahuman
```

<img width="690" height="536" alt="ssh-slade-success" src="images/21-ssh-slade-success.png" />

That lands a shell as `slade`.

## Privilege Escalation

### Sudo pkexec

Check sudo rights:

```bash
sudo -l
```

<img width="973" height="146" alt="sudo-l-pkexec" src="images/22-sudo-l-pkexec.png" />

`slade` may run **`/usr/bin/pkexec`** as root. `pkexec` (PolicyKit) executes a program as another user - run as root via sudo, it executes a shell with root privileges.

#### How this works

`pkexec` is designed to run a command as another user (root by default). Because sudo already grants `slade` permission to run the `pkexec` binary as root, invoking it on a shell (`pkexec /bin/sh`) simply launches that shell with root's privileges - no exploit needed, it's a GTFOBins-style sudo misconfiguration.

### Root

```bash
sudo /usr/bin/pkexec /bin/sh
whoami      # root
cat /root/root.txt
```

<img width="923" height="386" alt="pkexec-root-flag" src="images/23-pkexec-root-flag.png" />

## Flag Capture

```
Root flag: THM{MY_W0RD_I5_MY_B0ND_IF_I_ACC3PT_YOUR_CONTRACT_THEN_IT_WILL_BE_COMPL3TED_OR_I'LL_BE_D34D}
```

Recovered secrets along the way: FTP `vigilante:!#th3h00d` (Base58-decoded), SSH `slade:M3tahuman` (stego-recovered).

## OWASP Top 10 (2025) Mapping

This room maps to **A02:2025 - Security Misconfiguration**: a hidden code word relying on white-on-white text (security by obscurity), an FTP password merely Base58-encoded in a web-reachable `.ticket` file, and a sudo rule letting a user run `pkexec` as root.

It also maps to **A04:2025 - Cryptographic Failures / weak secret protection**, since Base58 is encoding (not encryption) and the stego passphrase (`password`) and the embedded secret fall instantly to StegSeek, and to **A07:2025 - Authentication Failures** for the weak, reused secrets that chain FTP -> SSH -> root.

## Defense / Remediation

- **Don't hide secrets with obscurity.** A white-on-white "code word" and a Base58-"encoded" password in a web-accessible file provide no protection; Base58 is trivially reversible (encoding, not encryption).
- **Don't embed credentials in files served or downloadable.** The `.ticket` token and the stego image both handed over working passwords. Keep secrets out of web roots and FTP shares entirely.
- **Harden FTP.** `vigilante`'s FTP access exposed the stego images; restrict FTP, disable it if unused, and never store credential-bearing files there.
- **Lock down the sudo rule.** `(root) /usr/bin/pkexec` is a direct root escalation (GTFOBins). Grant sudo only to specific, safe commands, never a general-purpose runner like `pkexec`.
- **Use strong, unique passwords.** `M3tahuman`, `!#th3h00d`, and a stego passphrase of `password` all fall to wordlists; enforce strong secrets so a leaked artifact isn't instantly usable.

## Lessons Learned

- **Enumerate recursively and read the source.** Each step pointed at the next: `/island` (view-source code word) -> numeric `/island/2100` -> source comment -> `.ticket` fuzz. The hints were in HTML comments and hidden text.
- **"In numbers" = numeric fuzzing.** A `seq 0 9999` / numbers wordlist against `/island/FUZZ` found `2100` fast - the right wordlist matters.
- **Recognize encoding vs encryption.** CyberChef Magic flagged Base58; decoding (not cracking) gave the FTP password instantly.
- **StegSeek beats manual steghide guessing.** When `steghide` needs a passphrase you don't have, `stegseek --crack` brute-forces it against rockyou in seconds - here revealing a ZIP with the real SSH password.
- **Always run `sudo -l`.** A single allowed binary (`pkexec`) was the entire privesc; GTFOBins has the one-liner.

## Tools Used

- nmap
- ffuf / gobuster
- CyberChef (Magic, From Base58)
- ftp
- steghide / StegSeek
- unzip
- SSH
- pkexec (GTFOBins sudo abuse)

# Anonforce -- TryHackMe Writeup

**Difficulty:** Easy  
**Category:** Anonymous FTP / Password & Hash Cracking / GPG

## Introduction

Anonforce is a cracking-focused box. Anonymous FTP access exposes a user's home directory containing a PGP-encrypted backup and the matching private key. Cracking the private key's passphrase with John lets you decrypt the backup, which turns out to be a copy of `/etc/shadow`. Cracking root's hash from that backup gives the root password for a straight SSH login. No exploit code - the whole room is offline cracking of a GPG key and then a shadow hash.

## Enumeration

### Nmap Scan

```bash
nmap -sVC -p- -T4 10.66.178.125 -oN nmap-scan.txt
```

<img width="871" height="751" alt="nmap-scan" src="images/01-nmap-scan.png" />

Two ports open:

- **21/tcp** - vsftpd 3.0.3, with **anonymous login allowed** (FTP code 230)
- **22/tcp** - OpenSSH 7.2p2 (Ubuntu)

The nmap `ftp-anon` script already lists the filesystem, confirming the anonymous session can read the whole FTP root.

## Foothold

### Anonymous FTP

Log in to FTP with the `anonymous` user (no password) and browse. The root listing shows the full filesystem:

```bash
ftp 10.66.178.125
# Name: anonymous   (blank password)
ftp> ls
```

<img width="1428" height="700" alt="ftp-anon-root-listing" src="images/02-ftp-anon-root-listing.png" />

Head into `/home`, where there's a single user, `melodias`:

<img width="863" height="102" alt="ftp-home-melodias" src="images/03-ftp-home-melodias.png" />

`melodias`'s directory holds two interesting files - a PGP-encrypted backup and a PGP private key:

```
backup.pgp     524 bytes
private.asc   3762 bytes
```

<img width="1908" height="175" alt="ftp-melodias-files" src="images/04-ftp-melodias-files.png" />

Download them (and the user flag):

```bash
ftp> get backup.pgp
ftp> get private.asc
ftp> get user.txt
```

<img width="893" height="147" alt="ftp-download-files" src="images/05-ftp-download-files.png" />

### User flag

```bash
cat user.txt
```

<img width="1024" height="165" alt="user-flag" src="images/06-user-flag.png" />

## Privilege Escalation

### Cracking the GPG private key's passphrase

The `backup.pgp` file is encrypted and needs `melodias`'s private key - but the private key itself is passphrase-protected. Convert the key to a John-crackable hash and crack it:

```bash
gpg2john private.asc > hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

<img width="1906" height="711" alt="crack-gpg-passphrase" src="images/07-crack-gpg-passphrase.png" />

#### How this works

A PGP private key is stored encrypted under a passphrase (an s2k-derived key). `gpg2john` extracts that passphrase-verification material into a hash format John understands, so it can be brute-forced offline with a wordlist - no interaction with the target. The passphrase cracks to **`xbox360`**.

### Decrypting the backup

Import the private key (supplying the cracked passphrase) and decrypt the backup:

```bash
gpg --import private.asc
gpg --decrypt backup.pgp
```

<img width="1906" height="867" alt="decrypt-backup-shadow" src="images/08-decrypt-backup-shadow.png" />

The "backup" is a copy of **`/etc/shadow`**, exposing the password hashes for `root` and `melodias`:

```
root:$6$07nYFaYf$F4VMaegmz7dKjsTukBLh6cP01iMmL7CiQDt1ycIm6a.bsOIBp0DwXVb9XI2EtULXJzBtaMZMNd2tV4uob5RVM0:...
```

### Cracking root's hash

Save root's `$6$` (sha512crypt) hash and crack it:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

<img width="1198" height="355" alt="crack-root-hash" src="images/09-crack-root-hash.png" />

Root's password is **`hikari`**.

### Root

The password-reuse pays off directly - SSH in as root:

```bash
ssh root@10.66.178.125      # password: hikari
cat /root/root.txt
```

<img width="1168" height="799" alt="ssh-root-flag" src="images/10-ssh-root-flag.png" />

## Flag Capture

```
User flag: 606083fd33beb1284fc51f411a706af8
Root flag: f706456440c7af4187810c31c6cebdce
```

## OWASP Top 10 (2025) Mapping

This room maps to **A02:2025 - Security Misconfiguration**: anonymous FTP left wide open, serving a user's private GPG key and an encrypted backup to any unauthenticated visitor.

It also maps to **A04:2025 - Cryptographic Failures** - a weak passphrase (`xbox360`) on the PGP private key and a weak, crackable root password (`hikari`) mean the encryption and hashing provide little real protection once the material leaks - and to **A07:2025 - Authentication Failures**, since the recovered root hash cracks straight to an SSH login.

## Defense / Remediation

- **Disable anonymous FTP** (or lock it to a chroot with no sensitive files). Serving `/home` and private keys to unauthenticated users is the entire break.
- **Never expose private keys or secret backups.** A PGP private key and a shadow backup should never sit in a world-readable, anonymously-accessible location.
- **Use strong passphrases and passwords.** `xbox360` and `hikari` both fall to rockyou instantly; enforce long, random passphrases on keys and strong root passwords so a leaked hash isn't trivially crackable.
- **Don't store shadow backups in user directories.** Backups of `/etc/shadow` belong in root-only, access-controlled storage, encrypted with a strong key.
- **Prefer key-based SSH with root login disabled.** `PermitRootLogin no` would have blocked the final step even with the password in hand.

## Lessons Learned

- **Always test anonymous FTP first** (`anonymous` / blank password). nmap's `ftp-anon` flags it, and it's a free foothold that often leaks exactly the material you need.
- **A passphrase-protected key isn't a dead end** - `gpg2john` + John cracks the passphrase offline, then the key decrypts whatever it was protecting.
- **Encrypted backups are worth chasing**, especially named `backup.*`; here it was a shadow copy handing over root's hash.
- **This is a two-stage crack:** key passphrase first (`gpg2john`), then the shadow hash (`$6$` = sha512crypt). Recognizing the hash type tells John what it's dealing with.

## Tools Used

- nmap
- ftp (anonymous login)
- gpg / gpg2john
- John the Ripper
- SSH

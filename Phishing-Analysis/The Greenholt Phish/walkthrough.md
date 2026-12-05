# The Greenholt Phish -- TryHackMe Writeup

**Difficulty:** Easy  
**Category:** Phishing Analysis / Email Forensics / Blue Team

## Introduction
The Greenholt Phish is a blue-team email-forensics room. The task is to analyze a Business Email Compromise (BEC) phishing email, inspecting its headers, sender, reply-to address, originating IP, SPF and DMARC records, and malicious attachment, to extract indicators of compromise and understand how the attacker spoofed a vendor to solicit a fraudulent payment.

## The Phishing Email
The email impersonates "Mr. James Jackson" of `mutawamarine.com`, claiming a SWIFT transfer was completed and attaching a "payment receipt." This is a classic BEC lure designed to get the recipient to open the malicious attachment:

<img width="2556" height="1139" alt="email-overview" src="images/01-email-overview.png" />

## Header Analysis
### Subject and Sender
The subject line and sender fields hold the first indicators:

<img width="862" height="139" alt="email-headers" src="images/02-email-headers.png" />

- **Transfer Reference Number (subject):** `09674321`

<img width="297" height="52" alt="sender-display-name" src="images/03-sender-display-name.png" />

- **Display name of sender:** Mr. James Jackson

<img width="297" height="52" alt="sender-email" src="images/04-sender-email.png" />

- **Sender's email address:** `info@mutawamarine.com`

### Reply-To
The Reply-To address does not match the From address:

<img width="483" height="57" alt="reply-to" src="images/05-reply-to.png" />

- **Reply address:** `info.mutawamarine@mail.com`

A Reply-To that differs from the From address is a hallmark of BEC: a reply silently goes to an attacker-controlled inbox instead of the spoofed sender.

### Originating IP
Reading the raw email source, the originating `Received` line shows the mail was sent from `hwsrv-737338.hostwindsdns.com`:

<img width="753" height="461" alt="raw-headers" src="images/06-raw-headers.png" />

- **Originating IP:** `192.119.71.157`

A whois lookup on that IP:

<img width="957" height="992" alt="ip-whois" src="images/07-ip-whois.png" />

- **Owner of the originating IP:** Hostwinds (NetName `HOSTWINDS-18-2`; the range is currently registered under HostPapa). The attacker sent the email from a Hostwinds VPS rather than a legitimate `mutawamarine.com` mail server.

## Authentication Records
### SPF
Looking up the domain's SPF record:

<img width="2545" height="1308" alt="spf-record" src="images/08-spf-record.png" />

- **Full SPF record:** `v=spf1 include:spf.protection.outlook.com -all`

The domain authorizes only Microsoft 365 to send on its behalf. Because the email originated from a Hostwinds IP (`192.119.71.157`), it fails SPF.

### DMARC
Looking up the domain's DMARC record:

<img width="2544" height="1307" alt="dmarc-record" src="images/09-dmarc-record.png" />

- **Complete DMARC record:** `v=DMARC1; p=quarantine; fo=1`

`p=quarantine` tells receivers to send DMARC-failing mail to the spam folder rather than rejecting it outright, which is why this spoofed email still reached the mailbox (as spam).

## Malicious Attachment
The email carried an attachment named `SWT_#09674321___PDF__.CAB` (~400 KB), named to look like a PDF.

### Hashing
Hashing the file with `sha256sum`:

<img width="2295" height="279" alt="sha256-hash" src="images/10-sha256-hash.png" />

- **SHA256:** `2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f`

### VirusTotal
Submitting the hash to VirusTotal revealed the file's true properties:

<img width="945" height="934" alt="virustotal-details" src="images/11-virustotal-details.png" />

<img width="863" height="271" alt="virustotal-filetype" src="images/12-virustotal-filetype.png" />

- **File size:** 400.26 KB (409,868 bytes)
- **Actual file type:** RAR archive. Despite the `.CAB` extension and "PDF" in the name, the magic bytes identify it as `RAR archive data, v5`. The double extension and mismatched file type are strong malware-delivery indicators.

## Indicators of Compromise (IOCs)
```
Sender (From):   info@mutawamarine.com  (display: Mr. James Jackson)
Reply-To:        info.mutawamarine@mail.com
Originating IP:  192.119.71.157  (Hostwinds VPS, hostwindsdns.com)
Subject ref #:   09674321
Attachment:      SWT_#09674321___PDF__.CAB  (actually RAR, 400.26 KB)
SHA256:          2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f
SPF:             v=spf1 include:spf.protection.outlook.com -all   (email FAILED SPF)
DMARC:           v=DMARC1; p=quarantine; fo=1
```

## Defense / Remediation
- **Flag From / Reply-To mismatches.** The reply address (`info.mutawamarine@mail.com`) differed from the sender, routing replies to the attacker. This is a core BEC indicator and should be flagged automatically by the mail gateway.
- **Enforce SPF and move DMARC to `p=reject`.** The domain's SPF ended in `-all` and the mail failed it, but DMARC was only `p=quarantine`, so the phish reached the spam folder instead of being blocked. A `p=reject` policy drops spoofed mail outright.
- **Treat mismatched file types and double extensions as malicious.** The attachment claimed to be a PDF but was a RAR archive. Inspect magic bytes, not extensions, and block archive/executable attachments from untrusted senders.
- **Never act on wire/payment requests from email alone.** BEC relies on urgency ("funds transferred via SWIFT"). Verify any payment or account change out-of-band through a known, trusted phone number.
- **Detonate or reputation-check attachments** (sandbox, VirusTotal) before anyone opens them, as done here.

## Lessons Learned
- **BEC is caught in the headers.** A From/Reply-To mismatch, an originating IP on a VPS provider, and an SPF failure together expose the spoof.
- **SPF says who may send; DMARC says what to do when they don't.** Reading both explains why the mail still reached the inbox (quarantined, not rejected).
- **File names lie; magic bytes don't.** A "PDF" attachment that is actually a RAR archive is a textbook malware-delivery trick.
- **Hash everything and pivot to threat intel.** The SHA256 ties the attachment to VirusTotal detections and reveals its true file type.

## Tools Used
- Email header analysis (raw source)
- Talos Intelligence / ARIN whois
- EasyDMARC (SPF lookup)
- dmarcian (DMARC lookup)
- `sha256sum`
- VirusTotal

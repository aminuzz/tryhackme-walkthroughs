# Sakura Dojo -- TryHackMe Writeup

**Difficulty:** Easy  
**Category:** OSINT

## Introduction
Sakura Dojo is an OSINT investigation room. Starting from a single leaked file, you pivot across platforms, image metadata, a PGP key, a people-search site, GitHub, the Ethereum blockchain, and social media, to fully deanonymize an attacker who goes by "SakuraSnowAngelAiko," recovering their real name, email, cryptocurrency wallet, social accounts, and home location.

## Tip-Off
**What username does the attacker go by?**

Running `exiftool` on the leaked SVG exposed an export path containing the attacker's username:

<img width="729" height="452" alt="exif-username" src="images/01-exif-username.png" />

The `Export-filename` field reads `/home/SakuraSnowAngelAiko/Desktop/pwnedletter.png`, giving the username **SakuraSnowAngelAiko**.

## Reconnaissance
**What is the attacker's full email address and real name?**

Importing the attacker's PGP public key and inspecting it with `gpg -v` revealed the email address embedded in the key's UID:

<img width="572" height="217" alt="pgp-email" src="images/02-pgp-email.png" />

Email: **SakuraSnowAngel83@protonmail.com**.

Pivoting the username through a people-search service (LeadContact) tied the persona to a real identity:

<img width="1895" height="992" alt="leadcontact-name" src="images/03-leadcontact-name.png" />

Real name: **Aiko Abe** (listed as a software engineer with prior roles at Microsoft and the Georgia Institute of Technology).

## Unveil
**What cryptocurrency does the attacker own, what is their wallet, which mining pool paid them, and what other currency did they exchange?**

The attacker's GitHub account (`sakurasnowangelaiko`) contained an `ETH/miningscript`:

<img width="1891" height="942" alt="github-miningscript-template" src="images/04-github-miningscript-template.png" />

The committed script exposed the wallet directly in its stratum URL:

<img width="570" height="22" alt="miningscript-wallet" src="images/05-miningscript-wallet.png" />

```
stratum://0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef.Aiko:pswd@eu1.ethermine.org:4444
```

- Cryptocurrency: **Ethereum**
- Wallet: **0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef**
- Mining pool: **Ethermine** (`eu1.ethermine.org`)

Looking the wallet up on Etherscan showed the transaction history, including payments from Ethermine and transfers involving Tether:

<img width="1905" height="992" alt="etherscan-transactions" src="images/06-etherscan-transactions.png" />

<img width="959" height="234" alt="etherscan-tether" src="images/07-etherscan-tether.png" />

- Mining pool payments received: **Ethermine** (notably on January 23, 2021)
- Other currency exchanged: **Tether (USDT)**

## Taunt
**What is the attacker's current Twitter handle, and what is their home WiFi BSSID?**

Pivoting the username and profile photo led to the attacker's X (Twitter) account:

<img width="1906" height="993" alt="twitter-profile" src="images/08-twitter-profile.png" />

Twitter handle: **@SakuraLoverAiko** (display name "Aiko," posting cherry-blossom photos).

Home WiFi BSSID: recovered by searching the attacker's leaked network name on **WiGLE** (no screenshot captured for this step).

## Homebound
The attacker's posted travel photos were geolocated to reconstruct their route home:

- **Closest airport before the flight:** DCA, the Washington Monument is visible in the background of a pre-flight photo.
- **Last layover airport:** HND (Haneda), identified from the airport lounge name.
- **Lake seen on the final flight:** Lake Inawashiro, found via reverse image search (a photo matched a ramen shop in Japan, then zooming out on the map revealed the lake).
- **Home city:** Hirosaki, known for its cherry blossoms, matching the "Sakura" persona.

## Findings Summary
```
Username:        SakuraSnowAngelAiko
Email:           SakuraSnowAngel83@protonmail.com
Real name:       Aiko Abe
ETH wallet:      0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef
Mining pool:     Ethermine
Exchanged with:  Tether (USDT)
Twitter:         @SakuraLoverAiko
Home city:       Hirosaki, Japan
```

## Defense / Remediation (OPSEC)
- **Strip metadata before sharing files.** The entire investigation started from an EXIF export path that leaked the username and a local folder structure. Scrub metadata with `exiftool` or `mat2` on any shared image or document.
- **Do not reuse usernames across platforms.** A single handle linked the PGP key, GitHub, the people-search profile, and social media. Separate personas need distinct, unlinkable identities.
- **Keep secrets out of public repositories.** A mining script in a public GitHub repo exposed the ETH wallet, permanently and publicly, tying real financial history to the persona.
- **Treat a crypto wallet as a public identity.** Once the address was known, Etherscan exposed every transaction, counterparty, and timestamp. Never link a wallet to an identifiable persona.
- **Scrub geolocation cues from photos.** Landmarks, a lounge name, and scenery were enough to reconstruct the full travel route and home city. Avoid posting identifiable location imagery.

## Lessons Learned
- **One leaked artifact can unravel everything.** A single SVG's metadata produced a username that chained into email, real name, finances, social accounts, and physical location.
- **Username reuse is an investigator's best friend.** Cross-platform handle matching drove most of the pivoting.
- **Public blockchains are an OSINT goldmine.** A wallet address becomes a complete, timestamped financial trail on Etherscan.
- **Reverse image search plus landmarks geolocates people.** Travel photos reconstructed an entire itinerary and a home city.

## Tools Used
- `exiftool`
- `gpg`
- Etherscan
- WiGLE
- Reverse image search
- GitHub, X (Twitter), LeadContact

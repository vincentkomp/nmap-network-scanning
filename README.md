# Network Scanning and Host Enumeration with Nmap

## Overview
This project is a hands-on network reconnaissance project on devices that I have permissions to test on. I used a free tool called Nmap to scan devices on a network to answer 
three questions which were what devices are on this network, which services do each one offer, and if it is vulnerable or not. I compared several scan types (ping sweep, 
service detection, OS detection, UDP, SYN, all ports and a vulnerability scan). I did it because it's real SOC work, it builds asset discovery skills, and it taught me 
to validate scanner results instead of trusting them.

## What I did
- Ping sweep to discover live devices
- Service and version detection on my router
- OS detection
- TCP SYN scan, UDP scan, and an all-ports scan with reasons
- Vulnerability scripts against my own PC

## Key findings
- A ping sweep found 15 live devices and I was able to identify 7 immediately and 8 were left as unidentified
- The default scan checks only the 1000 most common ports and found 4 open but the scan that scanned all 65,535 ports found 9 open and 1 filtered. 5 of the open ports were
high numbered ones that the default scan never touched/looked for
- Service detection named my devices MiniUPnP service as a device model I don't own in the results but later tests found that that the software was a MiniPUnP which is an 
open source service that many devices share and the hostname, MAC vendor, and login page all agreed with that. I treated the scanners answer as a lead and not a fact.
- I ran Nmap's vulnerability scripts against my own device and three SMB checks ran and no vulnerabilities were flagged. One reported not vulnerable and two errored. I
recorded the errors as inconclusive instead of passes, then checked my devices SMB settings with PowerShell. SMB version 1 is off, which is consistent with the errors but
doesn't prove why they happened

## What I learned
- I learned that a scanner's output is a starting point, not the final answer. Nmap named my device wrongly, and I only caught it by checking it against other evidence.
This taught me to confirm important results with a second method. I also learned that default scans miss a lot and that is due to it scanning the most common 1000 ports rather
than the other scan which scanned all 65,535 ports. My default scan found 4 open ports while my full scan found 9 open ports.
- I learned what scanning looks like from a defender's side. A SYN scan or ping sweep appears in firewall and IDS logs as one source touching many ports or addresses in a 
very short time, and that pattern is how analysts recognize reconnaissance. 
- I replaced device names and addresses, used opaque redaction in screenshots, kept raw scan files out of Git with a .gitignore, and checked what I staged before committing

## Tools
Nmap, Windows Command Prompt, PowerShell, Git and GitHub

## Repository contents
- `findings.md`: my full write-up of every scan
- `sanitized/scan-outputs-sanitized.md`: scan output with identifying details replaced
- `screenshots/`: sanitized screenshots of two scans

## Ethics and privacy
I scanned only my own network and devices. Device names, MAC addresses, brands, and IP addresses are removed or replaced in everything published here.
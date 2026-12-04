# Project 2 Findings: Network Scanning and Host Enumeration with Nmap

**Date:** 2026-12-03
**Tool:** Nmap 7.993 on Windows (Administrator Command Prompt)
**Scope:** My own home network and devices I own. No other targets.
**Labels:** Device names, MAC addresses, vendor and firmware names, some version numbers, and IP addresses are removed or replaced on purpose.

## Summary

- A ping sweep of my home network found **15 live devices**. I identified 7 and recorded 8 as unidentified.
- I scanned my **router** in depth. The default TCP scan found 4 open ports, a full 65,535-port scan found **9 open and 1 filtered**, and a UDP scan found 5 open.
- Two results needed validation: service detection named the **wrong router model**, and one port showed as **filtered**. I cross-checked the first against independent evidence and reproduced the second.
- Version detection also found a **SIP (VoIP) service and several unidentified high ports** on the router that I did not expect.
- I ran the vulnerability scripts against my own PC, not the router. **No vulnerabilities were flagged**, two checks were inconclusive, and I verified the likely cause with a second method.
- **Limit:** all scans came from inside my network, so they show what the devices expose to my local network, not to the internet.

## 1. Host discovery (ping sweep)

| Command | Result |
|---|---|
| `nmap -sn <home-subnet>/24` | 15 of 256 addresses responded ("host up"), scanned in 3.23 seconds |

On a local network, running as Administrator lets Nmap discover hosts with ARP requests, which are more reliable than ping because devices must answer ARP to work on the network.

### Device inventory (sanitized)

| Device (generic label) | Count | Status |
|---|---|---|
| Router | 1 | Identified |
| Workstation (my PC) | 1 | Identified |
| Smart TV | 2 | Identified |
| IoT hub | 1 | Identified |
| Streaming device | 2 | Identified |
| Unidentified | 8 | Unknown |
| **Total** | **15** | |

Devices were identified by hostname and MAC vendor, then confirmed against what I own.

## 2. Router: service detection on the default ports

**Command:** `nmap -sV <router-address> -oN step4_router_service_scan.txt` (scan time 89.88 seconds)

| Port | State | Service | Version reported | Notes |
|---|---|---|---|---|
| 53/tcp | open | domain | Cloudflare public DNS | Expected on a router. The label suggests the router forwards my DNS lookups to a public resolver, not that the router itself is that service. |
| 80/tcp | open | http | httpd/3.0 | Admin web interface over HTTP. It leads to a login page. |
| 8443/tcp | open | ssl/https-alt | httpd/3.0 | The same admin interface over HTTPS (encrypted). Nmap could not name the web server product, which is common for custom router firmware. |
| 49152/tcp | open | upnp | Cisco-Linksys E4200 WAP upnpd (UPnP 1.0) | The service is real (UPnP). The model Nmap named is a false positive. See section 8. |
| 996 other ports | closed | n/a | n/a | Replied with a reset. Only the 1,000 most common ports were scanned. |

## 3. Router: OS detection

**Command:** `nmap -O <router-address> -oN task1_router_os_detection.txt` (scan time 13.13 seconds)

| Field | Value |
|---|---|
| Target | Router |
| Detected OS | No exact match from fingerprinting (starting TTL 64, consistent with Linux) |
| OS accuracy | Not applicable |
| Device type | Not reported |
| MAC address | Masked |
| Network distance | 1 hop |
| Suspicious mismatch? | No. See the follow-up below. |

**Follow-up:** the later version-detection scan (section 6) reported the device as a wireless access point running a Linux-based router firmware on an ARM processor. So the OS question was answered by service banners even though fingerprinting found no match. When one method fails, a second independent method can fill the gap.

## 4. Router: TCP SYN scan

**Command:** `nmap -sS <router-address> -oN task2_router_syn_scan.txt` (scan time 0.33 seconds)

| Port | State | Service | Comments |
|---|---|---|---|
| 53 | open | domain | DNS, expected on a router |
| 80 | open | http | Admin web interface (HTTP), login required |
| 8443 | open | https-alt | Admin web interface over HTTPS |
| 49152 | open | unknown | UPnP (identified by version detection in section 2) |
| 996 ports | closed | n/a | Reset responses, which is normal |

The result matches the service scan and the OS scan, which is the point of this task: three different scan types agree. The scan took 0.33 seconds because every one of the 1,000 ports replied immediately. SSH (22) and Telnet (23) are among the ports scanned, and both are closed.

## 5. Router: UDP scan

**Command:** `nmap -sU <router-address> -oN task3_router_udp_scan.txt` (scan time 1,007.36 seconds, about 17 minutes)

| Port | State | Service | Notes |
|---|---|---|---|
| 53/udp | open | domain | DNS, expected on a router |
| 67/udp | open | dhcps | The DHCP server that hands out addresses to my devices |
| 1900/udp | open | upnp | SSDP, the discovery side of UPnP |
| 5351/udp | open | nat-pmp | A second mechanism for devices to request port forwards automatically |
| 5353/udp | open | zeroconf | mDNS, which lets devices announce themselves on the local network |
| 995 ports | closed | n/a | Replied with ICMP "port unreachable" |

**Why it was slow:** UDP has no handshake. Closed ports answer with an ICMP "port unreachable" message, and this router sends those at about one per second, so 995 closed ports took about 995 seconds.
**Why five ports show "open":** Nmap sends service-specific probes to well-known UDP ports, and a real reply confirms the port is open. No port was left as "open|filtered," so the picture for these 1,000 ports is complete. Only the 1,000 most common UDP ports were scanned.

## 6. Router: all ports with reasons

**Commands:**
- `nmap -sS -p- --reason <router-address> -oN task4_router_reason_scan.txt` (5.30 seconds)
- `nmap -sV -p 7788,18017,36553,36554,46450 <router-address> -oN task4b_router_unknown_ports_sV.txt` (150.22 seconds)
- `nmap -sS -p 5152 --reason <router-address> -oN task4c_router_port5152_retest.txt` (0.51 seconds)

| Port | State | Reason | Service identified | Notes |
|---|---|---|---|---|
| 53/tcp | open | syn-ack ttl 64 | DNS | Expected |
| 80/tcp | open | syn-ack ttl 64 | HTTP admin | Admin page (HTTP) |
| 8443/tcp | open | syn-ack ttl 64 | HTTPS admin | Encrypted admin page |
| 49152/tcp | open | syn-ack ttl 64 | UPnP | Same service as section 2 |
| 46450/tcp | open | syn-ack ttl 64 | UPnP | MiniUPnP, a second UPnP port |
| 18017/tcp | open | syn-ack ttl 64 | HTTP | The router firmware's WAN connection monitor |
| 36553/tcp | open | syn-ack ttl 64 | SIP | A VoIP signaling service was unexpected on a router. |
| 36554/tcp | open | syn-ack ttl 64 | TLS, unidentified | Nmap could not name it. It sits next to the SIP port, so it may be the encrypted counterpart, but that is an assumption. |
| 7788/tcp | open | syn-ack ttl 64 | Unidentified | Replies with a few bytes of binary data that match no known protocol. Probably a firmware helper service. |
| 5152/tcp | filtered | no-response | n/a | Silent on both scans, so it is a real result. Something on the router drops packets to this port. |
| 65,525 ports | closed | reset | n/a | Normal |

**What this shows:** the default scans checked only the 1,000 most common ports and found 4 open. Scanning all 65,535 found 9 open, and five of them were on high-numbered ports the default scan never touched. Every open port replied with `syn-ack` and a TTL of 64, consistent with a Linux-based device. No FTP, Telnet, or SSH service is open on any of the router's TCP ports.

## 7. Vulnerability scan on my own PC

**Why my PC:** the vulnerability scripts can stress a target, so I did not run them against my router. My own PC is a safe target that I am authorized to test.

**Command:** `nmap -sV --script vuln <my-PC-address> -oN task5_pc_vuln_scan.txt` (scan time 29.56 seconds)

| Port | State | Service |
|---|---|---|
| 135/tcp | open | Microsoft Windows RPC |
| 139/tcp | open | NetBIOS session service |
| 445/tcp | open | SMB (Windows file sharing). Nmap could not confirm the service and guessed from the port number. |
| 997 other ports | closed | n/a |

| Port and service | Script | Result | State | Notes |
|---|---|---|---|---|
| 445/tcp SMB | smb-vuln-ms10-054 | false | Not vulnerable | A 2010 SMB flaw, expected to be absent on a current Windows |
| 445/tcp SMB | smb-vuln-ms10-061 | error: could not negotiate a connection | Inconclusive | The check could not finish, so this is neither "safe" nor "vulnerable" |
| 445/tcp SMB | samba-vuln-cve-2012-1182 | error: could not negotiate a connection | Inconclusive, not applicable | Targets Samba (Linux SMB software), not Windows |

**Result:** no vulnerabilities were flagged. One script reported not vulnerable and two were inconclusive.

**Validation with a second method:** I checked my PC's own SMB configuration with a Windows command. SMB version 1 is disabled and SMB version 2 and later is enabled. Older scripts like these rely on SMB version 1, so this supports the explanation that they errored because that version is off, which is the secure setting. It is consistent with the errors, but I did not test the scripts directly to prove it.

**Caveat:** scanning my own address from the same machine shows which services are listening, not necessarily which ones other devices can reach, because Windows Firewall can treat local traffic differently.

## 8. Validation: false positives and lessons

- **Wrong router model (resolved).** The default service scan named the UPnP service as a Cisco-Linksys model. The later scan showed the real software: MiniUPnP, an open-source UPnP service that many routers share. That explains the mistake, because a signature written for one router matched another. The MAC vendor, the hostname, and the login page all agreed with the second result. A scanner's identification is a lead, not a fact, and a vulnerability lookup using the wrong model would report flaws for a device I do not own.
- **Default scans miss ports.** The all-ports scan found five open ports that the default scan could not see.
- **A filtered port needs a retest.** One silent reply could be noise. The second scan gave the same result, so I record it as reproduced.
- **Labels without version detection are guesses.** Names like `sde-discovery` and `afs3-fileserver` are lookups by port number. I only trust service names from scans that used `-sV`.
- **An error is not a clean result.** Two vulnerability scripts failed to complete. I recorded them as inconclusive and checked my PC's SMB configuration directly instead of assuming they passed.

## 9. Bonus host: Smart TV

| Port | State | Service | Version | Notes |
|---|---|---|---|---|
| 7000/tcp | open | rtsp | AirTunes rtspd [version omitted] | Expected: this is the AirPlay receiver used for casting from phones and computers. The TV is set to require a code before a device can connect. Scanned from inside my home network only, so internet exposure was not tested. |
| 999 other ports | closed | n/a | n/a | Replied with a reset. Only the 1,000 most common ports were scanned. |

- **Validated with a second method:** Nmap reported AirPlay on port 7000. I checked the TV's own settings and confirmed AirPlay is on and requires a code, so this is a real finding.
- **A labeling lesson:** a scan without version detection named the same port `afs3-fileserver`. Version detection read the service's actual reply and named it correctly.
- **OS detection on the TV:** no exact match, same as the router.
- **Limit:** I did not run a full 65,535-port scan on the TV, so there may be open ports outside the default range that I have not seen.

**Evidence:** `screenshots/step4_tv_scan_sanitized.png`, `screenshots/task2_router_syn_scan_sanitized.png`

## 10. Reflection: unfamiliar devices and services

- **Unfamiliar devices:** 8 of the 15 devices could not be identified. Three use randomized MAC addresses, which is consistent with phones or laptops using Wi-Fi privacy settings, so the MAC vendor lookup cannot identify them. Others show a hidden vendor ("Private") or a generic hostname. I recorded them as unidentified instead of guessing. In a business, unidentified devices would be escalated and checked against DHCP and switch records.
- **Expected services:** the router offers DNS, DHCP, an admin web interface, and UPnP-related discovery. The TV offers AirPlay. My PC listens on the usual Windows file-sharing and RPC ports.
- **Unexpected services:** a SIP service and several unidentified high ports on the router.
- **Risky services:** no FTP, Telnet, or SSH was open on the router's TCP ports, or on the default ports of the TV and my PC.

## 11. How to read the port states and reasons

- **open:** a service answered the probe (`syn-ack` for TCP).
- **closed:** the host answered with a reset (TCP) or "port unreachable" (UDP), so it is reachable but nothing is listening.
- **filtered:** no answer at all (`no-response`), usually a firewall dropping the probe, so the real state is unknown.
- **open|filtered:** UDP only. No reply, so Nmap cannot tell whether a service is listening or a firewall dropped the probe.

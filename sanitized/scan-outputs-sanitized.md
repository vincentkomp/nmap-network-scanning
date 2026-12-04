# Sanitized Scan Outputs

These are my real Nmap results (plus one Windows command used to double-check a result) with identifying details replaced:

- Hostnames are replaced with generic labels. Devices I could not identify are labeled "Unidentified-N".
- MAC addresses are masked and vendor names are removed (except "Unknown" and "Private", which describe randomized or hidden vendors).
- IP addresses are replaced with sequential addresses in `192.168.1.x`. They do not match my real network.
- Router brand and firmware names are replaced with `[vendor]`.
- Version strings and the name of one SIP software package are replaced with `[version omitted]` or a bracketed label.
- Long service and OS fingerprint blocks are omitted because they add nothing for a reader.

Everything else, including ports, services, versions, latencies, and timings, is exactly as Nmap printed it.

## Step 3: ping sweep

```
nmap -sn 192.168.1.0/24

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 19:23 -0700
Nmap scan report for Router (192.168.1.1)
Host is up (0.0010s latency).
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Nmap scan report for Unidentified-1 (192.168.1.2)
Host is up (0.033s latency).
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Nmap scan report for Unidentified-2 (192.168.1.3)
Host is up (0.11s latency).
MAC Address: XX:XX:XX:XX:XX:XX (Unknown)
Nmap scan report for IoT-Hub (192.168.1.4)
Host is up (0.0040s latency).
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Nmap scan report for Streaming-Device-1 (192.168.1.5)
Host is up (0.12s latency).
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Nmap scan report for Unidentified-3 (192.168.1.6)
Host is up (0.056s latency).
MAC Address: XX:XX:XX:XX:XX:XX (Private)
Nmap scan report for Unidentified-4 (192.168.1.7)
Host is up (0.068s latency).
MAC Address: XX:XX:XX:XX:XX:XX (Unknown)
Nmap scan report for Unidentified-5 (192.168.1.8)
Host is up (0.053s latency).
MAC Address: XX:XX:XX:XX:XX:XX (Private)
Nmap scan report for Unidentified-6 (192.168.1.9)
Host is up (0.11s latency).
MAC Address: XX:XX:XX:XX:XX:XX (Private)
Nmap scan report for Streaming-Device-2 (192.168.1.10)
Host is up (0.11s latency).
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Nmap scan report for Smart-TV-1 (192.168.1.11)
Host is up (0.11s latency).
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Nmap scan report for Unidentified-7 (192.168.1.12)
Host is up (0.11s latency).
MAC Address: XX:XX:XX:XX:XX:XX (Unknown)
Nmap scan report for Smart-TV-2 (192.168.1.13)
Host is up (0.034s latency).
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Nmap scan report for Unidentified-8 (192.168.1.14)
Host is up.
Nmap scan report for My-PC (192.168.1.15)
Host is up.
Nmap done: 256 IP addresses (15 hosts up) scanned in 3.23 seconds
```

## Router: service and version detection (default ports)

```
nmap -sV 192.168.1.1 -oN step4_router_service_scan.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 21:48 -0700
Nmap scan report for Router (192.168.1.1)
Host is up (0.00044s latency).
Not shown: 996 closed tcp ports (reset)
PORT      STATE SERVICE       VERSION
53/tcp    open  domain        Cloudflare public DNS
80/tcp    open  http          httpd/3.0
8443/tcp  open  ssl/https-alt httpd/3.0
49152/tcp open  upnp          Cisco-Linksys E4200 WAP upnpd (UPnP 1.0)
2 services unrecognized despite returning data. [service fingerprints omitted]
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Service Info: CPE: cpe:/h:cisco:e4200

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 89.88 seconds
```

## Router: OS detection

```
nmap -O 192.168.1.1 -oN task1_router_os_detection.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 21:39 -0700
Nmap scan report for Router (192.168.1.1)
Host is up (0.00074s latency).
Not shown: 996 closed tcp ports (reset)
PORT      STATE SERVICE
53/tcp    open  domain
80/tcp    open  http
8443/tcp  open  https-alt
49152/tcp open  unknown
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint: [omitted]

Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 13.13 seconds
```

## Router: TCP SYN scan

```
nmap -sS 192.168.1.1 -oN task2_router_syn_scan.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 22:04 -0700
Nmap scan report for Router (192.168.1.1)
Host is up (0.00049s latency).
Not shown: 996 closed tcp ports (reset)
PORT      STATE SERVICE
53/tcp    open  domain
80/tcp    open  http
8443/tcp  open  https-alt
49152/tcp open  unknown
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)

Nmap done: 1 IP address (1 host up) scanned in 0.33 seconds
```

## Router: UDP scan

```
nmap -sU 192.168.1.1 -oN task3_router_udp_scan.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 22:13 -0700
Nmap scan report for Router (192.168.1.1)
Host is up (0.00096s latency).
Not shown: 995 closed udp ports (port-unreach)
PORT     STATE SERVICE
53/udp   open  domain
67/udp   open  dhcps
1900/udp open  upnp
5351/udp open  nat-pmp
5353/udp open  zeroconf
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)

Nmap done: 1 IP address (1 host up) scanned in 1007.36 seconds
```

## Router: all TCP ports with reasons

```
nmap -sS -p- --reason 192.168.1.1 -oN task4_router_reason_scan.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 22:47 -0700
Nmap scan report for Router (192.168.1.1)
Host is up, received arp-response (0.00010s latency).
Not shown: 65525 closed tcp ports (reset)
PORT      STATE    SERVICE       REASON
53/tcp    open     domain        syn-ack ttl 64
80/tcp    open     http          syn-ack ttl 64
5152/tcp  filtered sde-discovery no-response
7788/tcp  open     unknown       syn-ack ttl 64
8443/tcp  open     https-alt     syn-ack ttl 64
18017/tcp open     unknown       syn-ack ttl 64
36553/tcp open     unknown       syn-ack ttl 64
36554/tcp open     unknown       syn-ack ttl 64
46450/tcp open     unknown       syn-ack ttl 64
49152/tcp open     unknown       syn-ack ttl 64
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)

Nmap done: 1 IP address (1 host up) scanned in 5.30 seconds
```

## Router: version detection on the unidentified ports

```
nmap -sV -p 7788,18017,36553,36554,46450 192.168.1.1 -oN task4b_router_unknown_ports_sV.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 22:57 -0700
Nmap scan report for Router (192.168.1.1)
Host is up (0.0010s latency).

PORT      STATE SERVICE     VERSION
7788/tcp  open  unknown
18017/tcp open  http        [vendor] WAN monitor httpd
36553/tcp open  sip         [SIP software, version omitted] (Status: 405 Method Not Allowed)
36554/tcp open  ssl/unknown
46450/tcp open  upnp        MiniUPnP [version omitted] ([vendor] firmware; UPnP 1.1)
2 services unrecognized despite returning data. [service fingerprints omitted]
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
Service Info: Device: WAP; CPE: [vendor firmware identifier removed]

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 150.22 seconds
```

## Router: retest of the filtered port

```
nmap -sS -p 5152 --reason 192.168.1.1 -oN task4c_router_port5152_retest.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 23:00 -0700
Nmap scan report for Router (192.168.1.1)
Host is up, received arp-response (0.0010s latency).

PORT     STATE    SERVICE       REASON
5152/tcp filtered sde-discovery no-response
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)

Nmap done: 1 IP address (1 host up) scanned in 0.51 seconds
```

## My PC: vulnerability scan

```
nmap -sV --script vuln 192.168.1.15 -oN task5_pc_vuln_scan.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 23:11 -0700
Nmap scan report for My-PC (192.168.1.15)
Host is up (0.00s latency).
Not shown: 997 closed tcp ports (reset)
PORT    STATE SERVICE       VERSION
135/tcp open  msrpc         Microsoft Windows RPC
139/tcp open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp open  microsoft-ds?
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_smb-vuln-ms10-061: Could not negotiate a connection:SMB: Failed to receive bytes: ERROR
|_smb-vuln-ms10-054: false
|_samba-vuln-cve-2012-1182: Could not negotiate a connection:SMB: Failed to receive bytes: ERROR

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 29.56 seconds
```

## My PC: SMB configuration check (second method)

```
powershell -NoProfile -Command "Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol,EnableSMB2Protocol"

EnableSMB1Protocol EnableSMB2Protocol
------------------ ------------------
             False               True
```

## Smart TV: service and version detection

```
nmap -sV 192.168.1.11 -oN step4_tv_service_scan.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 19:30 -0700
Nmap scan report for Smart-TV-1 (192.168.1.11)
Host is up (0.0021s latency).
Not shown: 999 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
7000/tcp open  rtsp    AirTunes rtspd [version omitted]
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 7.50 seconds
```

## Smart TV: OS detection

```
nmap -O 192.168.1.11 -oN task1_os_detection.txt

Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 21:29 -0700
Nmap scan report for Smart-TV-1 (192.168.1.11)
Host is up (0.0017s latency).
Not shown: 999 closed tcp ports (reset)
PORT     STATE SERVICE
7000/tcp open  afs3-fileserver
MAC Address: XX:XX:XX:XX:XX:XX (vendor removed)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint: [omitted]

Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 12.96 seconds
```

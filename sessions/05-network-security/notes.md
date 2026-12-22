# Session 05 notes

## Overview

Almost every attack in this course, from phishing to ransomware, travels across a network at some point, so defenders must understand how traffic moves and where it can be observed, filtered and protected. This session refreshes the OSI (Open Systems Interconnection) and TCP/IP (Transmission Control Protocol/Internet Protocol) models, maps common ports and protocols to their secure alternatives, and introduces the core network security controls: firewalls, segmentation, VPNs (virtual private networks), IDS/IPS (intrusion detection and prevention systems), NAC (network access control) and wireless security. Learners then examine common network attacks (DoS/DDoS, on-path and DNS attacks) through a real UAE-targeted DNS hijacking campaign. In the lab, learners read packets in Wireshark, scan their own lab VM with nmap and harden it with a host firewall.

- **SY0-701 objectives:** 3.1 (network infrastructure concepts: physical isolation, logical segmentation, SDN), 3.2 (apply security principles to secure enterprise infrastructure), 4.1 (wireless security settings), 4.5 (firewall rules, IDS/IPS, secure protocols, DNS filtering, NAC), 2.4 (network attack indicators) (CompTIA, 2023).
- **NICE work roles (v2.2.0):** PD-WRL-001 Defensive Cybersecurity; PD-WRL-007 Vulnerability Analysis; DD-WRL-001 Cybersecurity Architecture (introductory).
- **Course learning outcomes:** CLO4 (configure basic network security controls), CLO5 (analyse network traffic).

## Learning Objectives

By the end of this session, learners will be able to:

- **5.1** **Map** common protocols to their OSI/TCP-IP layer, default port and secure alternative.
- **5.2** **Compare** firewall types (stateless, stateful, NGFW, WAF) and **select** an appropriate placement using zones, a screened subnet (DMZ) and VLANs.
- **5.3** **Explain** how VPNs/IPsec, IDS/IPS, NAC and WPA3 protect data and network access.
- **5.4** **Analyse** a packet capture in Wireshark to identify a TCP three-way handshake, DNS resolution and cleartext credentials.
- **5.5** **Configure** host firewall rules with ufw and **verify** their effect using an nmap scan of the learner's own lab VM.
- **5.6** **Identify** indicators of DoS/DDoS, on-path and DNS attacks and **recommend** mitigations.

## Student Notes

### 5.1 Why network security matters

A network is the set of paths that data takes between systems. Attackers use those paths to reach targets, move between systems once inside ("lateral movement") and send stolen data out ("exfiltration"). Defenders use the same paths to observe, filter and protect traffic. Network security is therefore one layer of defence in depth (Session 1): it does not replace secure endpoints, identity controls or secure applications, but it reduces what an attacker can reach and increases the chance of detection.

Three questions drive almost every network security decision:

1. **Who should be able to talk to whom?** (segmentation and firewall rules)
2. **Can anyone read or alter the conversation?** (secure protocols, encryption, VPNs)
3. **Would we notice if something abnormal happened?** (IDS/IPS, logging, traffic analysis)

Zero trust (Session 1) adds a fourth principle: no network location is trusted by default. Being "inside" the corporate network should not, on its own, grant access to anything (Rose et al., 2020).

### 5.2 OSI and TCP/IP refresher

Networking is described in layers. Each layer has one job and passes data to the layer above or below it. The **OSI model** has seven layers and is a teaching and troubleshooting reference; the **TCP/IP model** has four layers and describes how the internet actually works.

| OSI layer | TCP/IP layer | What it does | Examples | Security controls that operate here |
| --- | --- | --- | --- | --- |
| 7 Application | Application | Services users and apps talk to | HTTP, DNS, SMTP, SSH | WAF, proxy, NGFW application rules, DNS filtering |
| 6 Presentation | Application | Data format, encoding, encryption | TLS (often placed here or at 5–7), JPEG | TLS encryption |
| 5 Session | Application | Manages sessions between apps | RPC, NetBIOS sessions | Session timeouts |
| 4 Transport | Transport | End-to-end delivery, ports | TCP, UDP | Stateful firewall, port-based rules |
| 3 Network | Internet | Logical addressing and routing | IPv4, IPv6, ICMP, IPsec | Router ACLs, IPsec VPN |
| 2 Data link | Link | Local delivery using MAC addresses | Ethernet, Wi-Fi (802.11), VLAN tags (802.1Q) | Port security, 802.1X, VLANs |
| 1 Physical | Link | Bits on cable or radio | Copper, fibre, radio | Locked comms rooms, cable protection |

A simple memory aid for OSI from layer 1 upward: "Please Do Not Throw Sausage Pizza Away".

**TCP versus UDP.** TCP (Transmission Control Protocol) is connection-oriented: it sets up a session, numbers every byte and re-sends lost data. UDP (User Datagram Protocol) is connectionless: it sends datagrams with no handshake and no delivery guarantee, which makes it fast and suitable for DNS queries, voice and video (Eddy, 2022).

**The TCP three-way handshake.** Before any TCP data flows, the two sides agree on starting sequence numbers:

1. Client → Server: **SYN** ("I want to talk; my sequence starts at X").
2. Server → Client: **SYN-ACK** ("OK; mine starts at Y; I acknowledge X+1").
3. Client → Server: **ACK** ("I acknowledge Y+1").

A connection ends with FIN/ACK exchanges, or abruptly with RST (reset). You will see all of these in the lab. Knowing the handshake explains several security tools: a stateful firewall tracks it, nmap's SYN scan abuses it, and a SYN flood attack exhausts servers by never completing it.

**Ports.** A port number (0–65535) identifies which service on a host should receive the data. Ports 0–1023 are "well-known" ports reserved for standard services. An IP address plus a port plus a protocol (for example 192.168.56.101:22/TCP) identifies one service endpoint.

### 5.3 Common ports and protocols, and their secure alternatives

Many older protocols were designed for trusted networks and send everything, including passwords, in **cleartext**. Anyone who can capture the traffic can read it. Security+ expects you to know the insecure protocol, its port and the secure replacement (CompTIA, 2023).

| Purpose | Insecure protocol (port) | Secure alternative (port) | Why the alternative is better |
| --- | --- | --- | --- |
| Remote shell | Telnet (23/TCP) | SSH (22/TCP) | Encrypts the session and supports key-based authentication |
| File transfer | FTP (20, 21/TCP) | SFTP (22/TCP, runs over SSH) or FTPS (989, 990/TCP, FTP over TLS) | Credentials and files encrypted |
| Web | HTTP (80/TCP) | HTTPS (443/TCP, HTTP over TLS) | Confidentiality, integrity and server authentication |
| Email sending | SMTP (25/TCP) | SMTP with STARTTLS (587/TCP submission) or SMTPS (465/TCP) | Encrypts mail in transit between client and server |
| Email retrieval | POP3 (110/TCP), IMAP (143/TCP) | POP3S (995/TCP), IMAPS (993/TCP) | Encrypts mailbox logins and content |
| Directory | LDAP (389/TCP) | LDAPS (636/TCP) | Protects directory queries and bind credentials |
| Name resolution | DNS (53/UDP and TCP) | DNSSEC (integrity), DNS over HTTPS (443) / DNS over TLS (853) (privacy) | DNSSEC proves answers are authentic; DoH/DoT hide queries from eavesdroppers |
| Network management | SNMPv1/v2c (161, 162/UDP) | SNMPv3 | Adds authentication and encryption |
| Time | NTP (123/UDP) | NTP with authentication / NTS (Network Time Security) | Prevents forged time, which breaks logs and certificates |
| Remote desktop | RDP (3389/TCP) exposed directly to the internet | RDP only through a VPN or gateway with MFA and NLA (Network Level Authentication) | RDP itself encrypts, but internet exposure invites brute force |
| Windows file sharing | SMBv1 (445/TCP) | SMBv3 with signing/encryption | SMBv1 is obsolete and was exploited by WannaCry-era malware |

Protocol names in the table: FTP (File Transfer Protocol), SFTP (SSH File Transfer Protocol), FTPS (FTP over TLS), SMTP (Simple Mail Transfer Protocol), POP3 (Post Office Protocol 3), IMAP (Internet Message Access Protocol), LDAP (Lightweight Directory Access Protocol), DNS (Domain Name System), DoH/DoT (DNS over HTTPS/TLS), SNMP (Simple Network Management Protocol), NTP (Network Time Protocol), RDP (Remote Desktop Protocol), SMB (Server Message Block), TFTP (Trivial FTP), ICMP (Internet Control Message Protocol).

Note on DNSSEC (DNS Security Extensions): it adds digital signatures to DNS records so a resolver can verify the answer came from the real zone owner and was not altered. It does **not** encrypt queries (Arends et al., 2005). DoH and DoT encrypt queries but do not prove the records are authentic. They solve different problems.

Note on TLS (Transport Layer Security): TLS 1.3 is the current version (Rescorla, 2018). SSL and TLS 1.0/1.1 are deprecated and should be disabled.

**Worked example.** An auditor finds a hospital's medical-imaging server accepting FTP logins on port 21 from the whole internal network. Risk: any compromised workstation on the same network can capture radiologists' credentials as they log in. Recommendation: replace FTP with SFTP, restrict the server to the imaging VLAN (Section 5.5) and log all logins. You will see exactly how readable a cleartext login is in Lab 5.

### 5.4 Firewalls

A **firewall** enforces rules about which traffic may pass between networks or into a host. Rules are evaluated in order, and almost every firewall ends with an **implicit deny**: anything not explicitly allowed is dropped. A rule typically names source, destination, protocol, port and action (allow/deny) (Scarfone & Hoffman, 2009).

| Type | Works at | How it decides | Strengths | Limits |
| --- | --- | --- | --- | --- |
| Packet filter (stateless) | Layers 3–4 | Each packet checked alone against an ACL (access control list) | Fast, simple, used in routers | No memory of connections; must open return traffic explicitly |
| Stateful firewall | Layers 3–4 | Tracks each connection in a state table; return traffic for an allowed session is permitted automatically | Much harder to fool than stateless | Does not understand application content |
| NGFW (next-generation firewall) | Layers 3–7 | Identifies applications and users, not just ports; often includes IPS, URL filtering, TLS inspection | Can block "Facebook chat" while allowing "Facebook", or detect SSH on port 443 | Cost, complexity; TLS inspection raises privacy questions |
| WAF (web application firewall) | Layer 7 (HTTP/S) | Inspects web requests for attacks such as SQL injection and XSS | Protects web apps you cannot patch quickly | Only protects web traffic; needs tuning |
| UTM (unified threat management) | Layers 3–7 | Several functions (firewall, IPS, antivirus, VPN) in one box | Good for small sites | Single point of failure; performance |
| Host-based firewall | On the endpoint | Rules per host (Windows Defender Firewall, Linux ufw/nftables (Canonical, n.d.-a)) | Protects laptops on untrusted networks; limits lateral movement | Must be managed on every host |

**Layer 4 versus Layer 7.** SY0-701 uses these terms (CompTIA, 2023). A layer 4 firewall sees "TCP to port 443"; a layer 7 firewall sees "HTTPS to a file-sharing site, uploading a 2 GB file".

**Fail-open versus fail-closed.** When a security device fails, does traffic keep flowing unprotected (fail-open, favours availability) or stop (fail-closed, favours confidentiality)? A hospital might choose fail-open for a link carrying clinical systems; a bank's payment gateway might choose fail-closed. This is a design decision, not a default.

**Worked example: reading a rule set.**

| # | Source | Destination | Protocol/Port | Action |
| --- | --- | --- | --- | --- |
| 1 | Any | Web server 203.0.113.10 | TCP/443 | Allow |
| 2 | Admin VLAN 10.10.5.0/24 | Web server 203.0.113.10 | TCP/22 | Allow |
| 3 | Any | Any | Any | Deny (implicit) |

Question: an admin connects via SSH from home (not via VPN). Result: rule 2 does not match the source, so rule 3 denies it. That is correct behaviour; admins should connect via VPN into the admin VLAN first.

### 5.5 Segmentation, zones, screened subnet (DMZ) and VLANs

**Segmentation** divides a network into zones so that a compromise in one zone does not automatically reach the others. Traffic between zones passes through a control point (a firewall or ACL) where it can be filtered and logged.

Typical zones:

- **Internet (untrusted).**
- **Screened subnet / DMZ (demilitarised zone):** hosts that must be reachable from the internet, such as a public web server, mail relay or reverse proxy. If one is compromised, the attacker is still separated from internal systems by another firewall.
- **Internal zones:** user workstations, servers, management, and sensitive zones such as payment card data or medical devices.
- **Management network:** used only for administering devices; often reached through a **jump server** (a hardened host that admins log into first).

**VLANs (virtual LANs, IEEE 802.1Q)** separate traffic logically on the same physical switches. Each VLAN is its own broadcast domain; traffic between VLANs must be routed, which means it can be filtered. VLANs alone are not a security boundary: they become one when inter-VLAN routing is controlled by ACLs or a firewall.

Other segmentation concepts in SY0-701 (CompTIA, 2023):

- **Physical isolation / air gap:** no network connection at all (common for some OT systems and offline backups).
- **Logical segmentation:** VLANs, subnets, ACLs.
- **SDN (software-defined networking):** the control plane (decisions) is separated from the data plane (forwarding) and managed centrally by software, which allows segmentation policies to be deployed consistently.
- **Microsegmentation:** very fine-grained rules, often per workload, used in zero trust architectures.

**Worked example (GCC-style clinic network).**

- VLAN 10 Reception PCs; VLAN 20 Doctors' workstations; VLAN 30 Medical devices (infusion pumps, imaging); VLAN 40 Servers (EMR, electronic medical record); VLAN 99 Management; DMZ for the patient-portal reverse proxy.
- Rule idea: VLAN 30 devices may only talk to the EMR integration server on specific ports; no internet access; no inbound connections from VLAN 10. Health-sector rules expect network segregation of this kind: ADHICS V2 control CO 12.2 (Segregation in Networks) requires entities to segregate networks by criticality, maintain security zones with controlled data-flow paths, and segregate medical device and remote patient monitoring networks from the corporate network (Department of Health – Abu Dhabi, 2024).

### 5.6 Network appliances: proxies, load balancers, jump servers and sensors

- **Forward proxy:** sits between internal users and the internet; can filter URLs, cache content and log browsing. **Reverse proxy:** sits in front of web servers; hides their addresses, terminates TLS and can host a WAF.
- **Load balancer:** spreads traffic across several servers for availability and performance (revisited in Session 6).
- **Jump server (jump box/bastion host):** the single, hardened, heavily logged entry point into a sensitive zone.
- **Sensors and taps:** collect copies of traffic for IDS or monitoring. A device is **inline** if traffic flows through it (it can block) or **passive** if it receives a copy via a **TAP** (test access point) or a **SPAN** (switched port analyser)/mirror port (it can only alert) (CompTIA, 2023).

### 5.7 VPNs, IPsec and secure remote access

A **VPN (virtual private network)** creates an encrypted tunnel across an untrusted network.

- **Remote-access VPN:** a user's device to the organisation. **Site-to-site VPN:** office to office, or office to cloud, usually between firewalls.
- **Full tunnel** sends all the user's traffic through the VPN (more control, more bandwidth); **split tunnel** sends only corporate traffic through it (less load, but the device talks to the internet directly).
- **TLS-based VPNs** run over TCP/443 and pass easily through most networks.
- **IPsec (Internet Protocol Security)** protects traffic at layer 3 (Kent & Seo, 2005):
  - **AH (Authentication Header):** integrity and authentication, **no encryption**.
  - **ESP (Encapsulating Security Payload):** encryption plus integrity; the one normally used.
  - **Transport mode** protects the payload only (host-to-host). **Tunnel mode** wraps the whole original IP packet (gateway-to-gateway, typical for site-to-site VPNs).
  - **IKE (Internet Key Exchange)** negotiates keys and security associations (Barker et al., 2020).

Newer architectures appear in SY0-701: **SD-WAN** (software-defined wide area network) steers branch traffic intelligently over several links, and **SASE** (secure access service edge) delivers networking and security (secure web gateway, cloud access security broker, zero trust network access, firewall-as-a-service) from the cloud close to the user (CompTIA, 2023). Zero trust network access (ZTNA) grants access per application after checking identity and device health, rather than placing the user "on the network" (Rose et al., 2020).

### 5.8 IDS and IPS

An **IDS (intrusion detection system)** monitors traffic or host activity and **alerts**. An **IPS (intrusion prevention system)** sits inline and can **block** (Scarfone & Mell, 2007).

| Feature | IDS | IPS |
| --- | --- | --- |
| Placement | Passive (TAP/SPAN copy) | Inline |
| Action | Alert | Alert and block/drop/reset |
| Risk of a false positive | An unnecessary alert | A legitimate business transaction blocked |

Detection methods:

- **Signature-based:** matches known attack patterns. Accurate for known threats, blind to new ones; signatures must be updated.
- **Anomaly/behaviour-based:** learns a baseline of normal and alerts on deviation. Can catch new attacks but produces more false positives.
- **Heuristic/reputation-based:** rules of thumb, threat intelligence feeds.

Detection outcomes you must know: **true positive** (real attack, alert), **false positive** (no attack, alert), **true negative** (no attack, no alert), **false negative** (real attack, **no** alert, the most dangerous). **NIDS/NIPS** watch the network; **HIDS/HIPS** watch one host. Open-source examples include Snort, Suricata and Zeek (a network security monitor).

### 5.9 Network access control and port security

**NAC (network access control)** checks a device **before** it is allowed onto the network: Is the user authenticated? Is the device corporate-owned, patched and running endpoint protection? Non-compliant devices can be placed into a quarantine/remediation VLAN. NAC can be **agent-based** (software on the device, permanent or dissolvable) or **agentless** (CompTIA, 2023).

**IEEE 802.1X** is the standard for port-based access control. Three roles: the **supplicant** (the device), the **authenticator** (switch or wireless access point) and the **authentication server** (usually RADIUS, Remote Authentication Dial-In User Service). The switch port stays closed until the server says yes. 802.1X carries **EAP (Extensible Authentication Protocol)** methods such as EAP-TLS (certificate-based, strongest) and PEAP (Institute of Electrical and Electronics Engineers \[IEEE], 2020).

**Port security** on switches can also limit the number of MAC addresses per port and disable unused ports.

### 5.10 Wireless security

Wi-Fi broadcasts over radio, so anyone within range can attempt to capture traffic or connect.

| Standard | Status | Notes |
| --- | --- | --- |
| WEP | Broken; never use | Weak RC4 implementation |
| WPA | Deprecated | Interim fix (TKIP) |
| WPA2 | Still common | AES-CCMP; Personal mode (pre-shared key, PSK) is vulnerable to offline guessing of weak passphrases |
| WPA3 | Current (Wi-Fi Alliance, 2018 onward) | **SAE (Simultaneous Authentication of Equals)** replaces PSK and resists offline dictionary attacks; forward secrecy; Enterprise mode offers a 192-bit security option; **Enhanced Open (OWE)** encrypts open hotspots (Wi-Fi Alliance, n.d.) |

Abbreviations: TKIP (Temporal Key Integrity Protocol); AES-CCMP (Advanced Encryption Standard with Counter Mode CBC-MAC Protocol); OWE (Opportunistic Wireless Encryption); SSID (service set identifier, the network name).

**Personal vs Enterprise.** Personal mode uses one shared password for everyone. Enterprise mode uses 802.1X/RADIUS so each user or device authenticates individually and can be revoked individually.

Other wireless controls: **site surveys and heat maps** (to place access points so signal does not leak into the car park), disabling WPS (Wi-Fi Protected Setup), separate guest SSIDs on isolated VLANs, and wireless IDS to spot **rogue access points** and **evil twins** (attacker access points that copy a legitimate network name) (Souppaya & Scarfone, 2012).

### 5.11 Network attacks and their indicators

SY0-701 objective 2.4 asks you to recognise indicators of network attacks (CompTIA, 2023).

| Attack | How it works | Indicators | Mitigations |
| --- | --- | --- | --- |
| **DoS** (denial of service) | One source overwhelms a service (e.g., SYN flood: many SYNs, no final ACK) (MITRE, n.d.-b) | Many half-open connections; service slow/unavailable | SYN cookies, rate limiting, firewall state limits |
| **DDoS** (distributed DoS) | Many sources (often a botnet) at once | Traffic spike from many IPs; bandwidth saturation | ISP/cloud scrubbing, CDN, anycast, upstream filtering |
| **Reflected / amplified DDoS** | Attacker spoofs the victim's IP and sends small requests to open servers (DNS, NTP, memcached) that send much larger replies to the victim (Cybersecurity and Infrastructure Security Agency \[CISA], 2014) | Floods of unsolicited UDP responses from port 53/123 | Disable open resolvers/unused services; BCP 38 anti-spoofing filtering; DDoS protection service |
| **On-path** (formerly man-in-the-middle) | Attacker positions between two parties to read or alter traffic, e.g., ARP poisoning, rogue access point, evil twin (MITRE, n.d.-a) | Duplicate MAC for the gateway IP; certificate warnings; unexpected default gateway | TLS everywhere, HSTS, Dynamic ARP Inspection, 802.1X, VPN on public Wi-Fi |
| **Credential replay** | Captured credentials or session tokens reused | Logins from unusual locations with valid credentials | Encrypted protocols, MFA, short-lived tokens |
| **DNS poisoning / spoofing** | Fake records inserted into a resolver cache or hosts file | Correct name resolving to an unexpected IP | DNSSEC validation, patched resolvers, randomised source ports |
| **DNS hijacking** | Attacker changes the authoritative records (via a stolen registrar or DNS provider account) | Records changed without a change ticket; new TLS certificates issued for your domain | Registrar lock, MFA on DNS accounts, Certificate Transparency monitoring (CISA, 2019) |
| **DNS tunnelling** | Data hidden inside DNS queries for exfiltration or command-and-control | Very long or high-entropy subdomains; unusual volume of TXT queries | DNS filtering and monitoring |

Abbreviations in this table: ARP (Address Resolution Protocol, which maps IP addresses to MAC, media access control, addresses); HSTS (HTTP Strict Transport Security); CDN (content delivery network); BCP 38 (IETF Best Current Practice 38 on ingress filtering).

Large-scale DDoS often uses compromised IoT (Internet of Things) devices. The Mirai botnet, built mainly from cameras and routers with default passwords, was used in 2016 against the DNS provider Dyn, disrupting many well-known websites (Antonakakis et al., 2017). The lesson links back to Session 4: default credentials on cheap devices become a network-wide availability problem.

### 5.12 DNS filtering and secure DNS operations

**DNS filtering** blocks resolution of known-malicious or unwanted domains (malware, phishing, newly registered domains). Because almost every connection starts with a DNS lookup, it is a cheap and effective early control (CompTIA, 2023). Secure DNS operations also include protecting registrar accounts with MFA, using registry/registrar locks, monitoring Certificate Transparency logs for unexpected certificates, and logging resolver queries so that the security operations centre (SOC) can investigate. The case below shows why.

> **Real-world case: DNSpionage — DNS redirection against UAE and Lebanese domains (2018)**
>
> In November 2018, Cisco Talos reported a campaign it named DNSpionage (Mercer & Rascagneres, 2018). Between September and November 2018 the attackers redirected DNS records for several government and private hostnames in Lebanon and the UAE, including hostnames under adpolice.gov.ae, mgov.ae and apc.gov.ae, plus the email domain of a Lebanese airline. Hostnames used for email and VPN were pointed, for short periods, to an attacker-controlled IP address.
>
> **Why it matters for network security:** shortly before each redirection, the attackers obtained a valid TLS certificate from Let's Encrypt for the targeted name. Users therefore saw no certificate warning, and the attackers were in a position to collect credentials. Talos noted it could not confirm whether the redirections ultimately succeeded.
>
> **Response:** in January 2019 the US Cybersecurity and Infrastructure Security Agency issued Emergency Directive 19-01, requiring federal agencies to audit DNS records, change DNS account passwords, enable MFA on DNS management accounts and monitor Certificate Transparency logs (CISA, 2019).
>
> **Lessons:** (1) TLS proves you reached *whoever holds a valid certificate for that name*; if DNS is hijacked, that can be the attacker. (2) DNS and registrar accounts are critical assets that deserve privileged-account protection. (3) Monitoring Certificate Transparency and DNS changes provides early warning.
>
> **Discussion:** Which of today's controls (DNSSEC, MFA, NGFW, IDS, DNS filtering, change management) would have prevented, detected or limited this attack, and why?

### 5.13 Seeing the network: packet capture and scanning

Two tools give defenders direct visibility.

**Wireshark** (current stable branch 4.6; 4.6.9 released 23 September 2026) captures and decodes packets (Wireshark Foundation, 2026; Wireshark Foundation, n.d.-b). Useful features:

- **Display filters** such as `dns`, `http.request`, `telnet`, `tcp.flags.syn == 1 && tcp.flags.ack == 0` (only first SYN packets), `ip.addr == 192.168.0.1`.
- **Follow → TCP Stream**, which reassembles the conversation into readable text. With cleartext protocols this shows credentials.
- **Statistics → Conversations** and **Protocol Hierarchy** for a quick overview.

**Nmap** (current release 7.991, August 2026; distribution packages may lag, e.g., Ubuntu 24.04 ships 7.94) discovers hosts, open ports and service versions (Lyon, n.d.-a). Port states you will see:

- **open:** a service is accepting connections.
- **closed:** the host answered (TCP RST) but nothing is listening.
- **filtered:** no answer, or an ICMP error; a firewall is probably dropping the probe (Lyon, n.d.-b).

Common options: `-sT` (full TCP connect scan, no root needed), `-sS` (SYN "half-open" scan, needs root), `-sV` (service/version detection), `-p` (port list), `-Pn` (skip host discovery).

**Ethics.** Scanning or capturing traffic on networks you do not own or have written permission to test can be a crime. In the UAE, Federal Decree-Law No. 34 of 2021 criminalises unauthorised access to information systems (United Arab Emirates, 2021). In this course you scan **only your own lab VM**.

### 5.14 Common mistakes

- Treating a VLAN as a security boundary without filtering inter-VLAN routing.
- Leaving "temporary" any-any allow rules in a firewall and never reviewing them.
- Assuming HTTPS means the site is legitimate (DNS hijacking with valid certificates proves otherwise).
- Confusing DNSSEC (authenticity of records) with DoH/DoT (privacy of queries).
- Exposing RDP or SSH management ports directly to the internet.
- Placing an IPS inline without tuning, then disabling it after it blocks business traffic.
- Using WPA2/WPA3-Personal with one shared passphrase for a whole company instead of Enterprise mode.
- Forgetting that a host firewall must also allow the services you need, and locking yourself out of a remote server (always allow SSH before enabling ufw remotely).
- Ignoring IPv6: a host firewall that only filters IPv4 leaves IPv6 open.

### 5.15 Key terms

| Term | Definition |
| --- | --- |
| ACL (access control list) | Ordered list of allow/deny rules applied to traffic |
| Implicit deny | Final rule that blocks anything not explicitly allowed |
| Stateful firewall | Firewall that tracks connection state and allows return traffic automatically |
| NGFW | Next-generation firewall with application and user awareness |
| WAF | Web application firewall that inspects HTTP/S for attacks |
| Screened subnet (DMZ) | Zone for internet-facing services, isolated from internal networks |
| VLAN | Logical layer 2 network separation on shared switches (802.1Q) |
| Jump server | Hardened host used as the controlled entry point to a sensitive zone |
| IPsec ESP | IPsec protocol providing encryption and integrity |
| IDS / IPS | Detects and alerts / detects and blocks intrusions |
| False negative | Real attack that produced no alert |
| NAC | Checks identity and device posture before granting network access |
| 802.1X | Port-based network access control standard using EAP and RADIUS |
| WPA3-SAE | Wi-Fi authentication that resists offline password guessing |
| On-path attack | Attacker intercepts or alters traffic between two parties |
| DNSSEC | Digital signatures that prove DNS records are authentic |
| SYN flood | DoS attack that leaves many half-open TCP connections |
| Amplification attack | Reflected DDoS that turns small spoofed requests into large responses |

### 5.16 Summary

- Network security answers three questions: who can talk to whom, can anyone read or alter it, and would we notice.
- Know the layers, the TCP handshake and the common ports; replace cleartext protocols with secure alternatives.
- Firewalls range from stateless filters to NGFWs and WAFs; every rule set should end in implicit deny and be reviewed.
- Segment networks into zones (DMZ, internal, management, sensitive) and control traffic between them.
- VPNs/IPsec protect data in transit; ZTNA and SASE move access decisions to identity and device health.
- IDS alerts, IPS blocks; false negatives are the most dangerous outcome.
- NAC and 802.1X control who joins the network; WPA3 and Enterprise mode secure Wi-Fi.
- DDoS, on-path and DNS attacks have recognisable indicators; DNS and registrar accounts are critical assets.

## References

Antonakakis, M., April, T., Bailey, M., Bernhard, M., Bursztein, E., Cochran, J., Durumeric, Z., Halderman, J. A., Invernizzi, L., Kallitsis, M., Kumar, D., Lever, C., Ma, Z., Mason, J., Menscher, D., Seaman, C., Sullivan, N., Thomas, K., & Zhou, Y. (2017). Understanding the Mirai botnet. In *Proceedings of the 26th USENIX Security Symposium* (pp. 1093–1110). USENIX Association. https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/antonakakis

Arends, R., Austein, R., Larson, M., Massey, D., & Rose, S. (2005). *DNS security introduction and requirements* (RFC 4033). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc4033

Barker, E., Dang, Q., Frankel, S., Scarfone, K., & Wouters, P. (2020). *Guide to IPsec VPNs* (NIST Special Publication 800-77 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-77r1

Canonical. (n.d.-a). *Firewalls* \[Ubuntu Server documentation]. Retrieved October 10, 2026, from https://documentation.ubuntu.com/server/how-to/security/firewalls/

Canonical. (n.d.-b). *ufw(8)* \[Ubuntu 24.04 LTS manual page]. Retrieved October 10, 2026, from https://manpages.ubuntu.com/manpages/noble/man8/ufw.8.html

CompTIA. (2023). *CompTIA Security+ SY0-701 exam objectives* (Version 5.0). https://www.comptia.org/certifications/security

Cybersecurity and Infrastructure Security Agency. (2014). *UDP-based amplification attacks* (Alert TA14-017A). https://www.cisa.gov/news-events/alerts/2014/01/17/udp-based-amplification-attacks

Cybersecurity and Infrastructure Security Agency. (2019). *Emergency Directive 19-01: Mitigate DNS infrastructure tampering*. https://www.cisa.gov/emergency-directive-19-01

Department of Health – Abu Dhabi. (2024). *Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS) V2* (DOH/SD/ICSO/ADHICS/V2/2024). https://www.doh.gov.ae/-/media/78A323607B4C4ACAA58D0C9ACCFB3D59.ashx

Eddy, W. (Ed.). (2022). *Transmission Control Protocol (TCP)* (RFC 9293). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc9293

Institute of Electrical and Electronics Engineers. (2020). *IEEE standard for local and metropolitan area networks—Port-based network access control* (IEEE Std 802.1X-2020). https://standards.ieee.org/ieee/802.1X/7345/

Kent, S., & Seo, K. (2005). *Security architecture for the Internet Protocol* (RFC 4301). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc4301

Lyon, G. (n.d.-a). *Nmap changelog*. Nmap.org. Retrieved October 10, 2026, from https://nmap.org/changelog.html

Lyon, G. (n.d.-b). *Port scanning basics*. In *Nmap reference guide*. Retrieved October 10, 2026, from https://nmap.org/book/man-port-scanning-basics.html

Mercer, W., & Rascagneres, P. (2018, November 27). *DNSpionage campaign targets Middle East*. Cisco Talos Intelligence Group. https://blog.talosintelligence.com/dnspionage-campaign-targets-middle-east/

MITRE. (n.d.-a). *Adversary-in-the-middle* (T1557). MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1557/

MITRE. (n.d.-b). *Network denial of service* (T1498). MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1498/

Rescorla, E. (2018). *The Transport Layer Security (TLS) protocol version 1.3* (RFC 8446). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc8446

Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020). *Zero trust architecture* (NIST Special Publication 800-207). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207

Scarfone, K., & Hoffman, P. (2009). *Guidelines on firewalls and firewall policy* (NIST Special Publication 800-41 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-41r1

Scarfone, K., & Mell, P. (2007). *Guide to intrusion detection and prevention systems (IDPS)* (NIST Special Publication 800-94). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-94

Souppaya, M., & Scarfone, K. (2012). *Guidelines for securing wireless local area networks (WLANs)* (NIST Special Publication 800-153). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-153

United Arab Emirates. (2021). *Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes*. https://uaelegislation.gov.ae/en/legislations/1526

Wi-Fi Alliance. (n.d.). *Wi-Fi CERTIFIED WPA3*. Retrieved October 10, 2026, from https://www.wi-fi.org/discover-wi-fi/security

Wireshark Foundation. (n.d.-a). *Sample captures*. Wireshark Wiki. Retrieved October 10, 2026, from https://wiki.wireshark.org/SampleCaptures

Wireshark Foundation. (n.d.-b). *Wireshark user's guide*. Retrieved October 10, 2026, from https://www.wireshark.org/docs/wsug_html_chunked/

Wireshark Foundation. (2026, September 23). *Wireshark 4.6.9 and 4.4.19 released*. https://www.wireshark.org/news/20260923.html

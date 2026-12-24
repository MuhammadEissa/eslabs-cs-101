# Lab 05 — Packet Analysis, Port Scanning and Host Firewall

## Objectives

Analyse a public sample packet capture in Wireshark to identify a TCP handshake, DNS resolution and cleartext credentials; scan your own Ubuntu lab VM with nmap; configure ufw firewall rules; and verify the change by re-scanning.

- **5.4** Analyse a packet capture in Wireshark to identify a TCP three-way handshake, DNS resolution and cleartext credentials.
- **5.5** Configure host firewall rules with ufw and verify their effect using an nmap scan of your own lab VM.
- Course learning outcomes: CLO4 (configure basic network security controls), CLO5 (analyse network traffic).

## Safety

- You may scan **only** your own Ubuntu Desktop 24.04 LTS lab VM on the VirtualBox **host-only** network. Do not scan your home network or router, your employer's systems or any internet host, not even "just to test".
- The packet captures used are public educational samples published by the Wireshark project. Do not capture traffic on any network you do not own.
- In the UAE, Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes criminalises unauthorised access to information systems. Authorisation must be explicit and in writing in a real job; in this course, the lab scope above is your authorisation.
- Take the `Before-Lab5` snapshot before you change anything, so you can always roll back.

## Real-tool procedure

**Time:** 75 minutes (Part A 30 min, Part B 35 min, worksheet 10 min).

**Prerequisites:** Lab 1 completed (Kali Linux and Ubuntu VMs built, snapshots taken). Basic Linux CLI.

**Environment**

| Item | Detail |
| --- | --- |
| Kali Linux VM | Analyst machine; Wireshark and nmap are preinstalled |
| Ubuntu Desktop 24.04 LTS VM | Target/defender machine |
| Network | Both VMs have Adapter 2 on VirtualBox **Host-only Adapter** (default network 192.168.56.0/24). Your IP addresses may differ; use the ones you find in step B1 |
| Sample captures | `telnet-cooked.pcap` and `http.cap` from the Wireshark SampleCaptures wiki (URLs below) |

**Sample capture files (public, from the Wireshark project)**

| File | URL | Size | SHA-256 (as downloaded 10 Oct 2026) |
| --- | --- | --- | --- |
| telnet-cooked.pcap | `https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/telnet-cooked.pcap` | 9,244 bytes | `ae870805f1e5f6a2621b1f6e1e0229b47cc96d917f42c215acbcfcd46f9d72fc` |
| http.cap | `https://wiki.wireshark.org/uploads/27707187aeb30df68e70c8fb9d614981/http.cap` | 25,803 bytes | `25a72bdf10339f2c29916920c8b9501d294923108de8f29b19aba7cc001ab60d` |

Both files are listed on the Wireshark SampleCaptures wiki page (Wireshark Foundation, n.d.-a): [https://wiki.wireshark.org/SampleCaptures](https://wiki.wireshark.org/SampleCaptures). If the wiki is unreachable, try again later. If you still cannot download the files, do the whole lab with the evidence pack at the end of this lesson and answer its questions instead.

### Part A — Wireshark analysis (Kali VM)

**A1. Take a snapshot.** In VirtualBox, snapshot both VMs: `Before-Lab5`.

**A2. Download and verify the captures.**

```bash
mkdir -p ~/lab5 && cd ~/lab5
wget https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/telnet-cooked.pcap
wget https://wiki.wireshark.org/uploads/27707187aeb30df68e70c8fb9d614981/http.cap
sha256sum telnet-cooked.pcap http.cap
```

Expected output (hash values must match the table above):

```text
ae870805f1e5f6a2621b1f6e1e0229b47cc96d917f42c215acbcfcd46f9d72fc  telnet-cooked.pcap
25a72bdf10339f2c29916920c8b9501d294923108de8f29b19aba7cc001ab60d  http.cap
```

(If your Kali VM has no internet access, download the files on your host, copy them into the VM and still verify the hashes. You practised this integrity check in Lab 3.)

**A3. Open the Telnet capture.**

```bash
wireshark ~/lab5/telnet-cooked.pcap &
```

The status bar should show **Packets: 92**.

**A4. Find the TCP three-way handshake.** In the display filter bar type:

```text
tcp.flags.syn == 1
```

Expected: two packets, shown in this format:

- Frame N: `<client IP> → <server IP>`, `<client port> → <server port> [SYN]`
- Frame N+1: `<server IP> → <client IP>`, `<server port> → <client port> [SYN, ACK]`

Clear the filter and find the packet right after the `[SYN, ACK]`: it is the client's final `[ACK]`. Record on your worksheet: client IP, server IP, server port, the three frame numbers, and the protocol this port normally indicates.

**A5. Read the cleartext login.** Apply the filter `telnet`, right-click any packet in the list → **Follow → TCP Stream**. Wireshark reassembles the session. You should see (client text shown in one colour, server in another):

```text
OpenBSD/i386 (oof) (ttyp2)

login: <username>
Password:<password>

Last login: Sat Nov 27 20:11:43 on ttyp2 from bam.zing.org
Warning: no Kerberos tickets issued.
OpenBSD 2.6-beta (OOF) ...
$ /sbin/ping www.yahoo.com
...
$ ls
$ ls -a
.         ..        .cshrc    .login    .mailrc   .profile  .rhosts
$ exit
```

(Some Telnet option-negotiation bytes may appear as dots. You can switch "Show data as" to ASCII.) Close the stream window. Filter `telnet.data` and note the frame numbers that carry the username and the password.

**A6. Find the session teardown.** Apply `tcp.flags.fin == 1`. Expected: two packets, one from each side. Note which side sent its `[FIN]` first. This is the graceful close of the session.

**A7. Open the HTTP capture.** File → Open → `~/lab5/http.cap`. Status bar: **Packets: 43**.

**A8. DNS resolution.** Filter `dns`. Expected two packets:

- Frame 13: a standard query (`Standard query 0x.... A <hostname>`) from the client to its DNS server on UDP port 53.
- The response a few frames later. Expand **Domain Name System (response) → Answers**. You will see a chain of CNAME (alias) records, each in the form `<name>: type CNAME, class IN, cname <alias>`, then one or more A records in the form `<name>: type A, class IN, addr <IPv4 address>`. Record the queried name, the DNS server's IP and every returned address.

**A9. HTTP request in cleartext.** Filter `http.request`. Frame 4 is `GET /download.html` with `Host: www.ethereal.com`. Expand **Hypertext Transfer Protocol** and record the `User-Agent` value. Now find the second HTTP request: its destination IP is one of the addresses returned by DNS in step A8. Record its frame number. That link (DNS answer → next connection) is how analysts trace where a host really went.

**A10. Overview statistics.** Open **Statistics → Protocol Hierarchy** and **Statistics → Conversations → TCP** tab. Record how many TCP conversations exist (expected: 2).

### Part B — Scan and harden your own Ubuntu VM

**B1. Find the Ubuntu VM's host-only IP.** On the **Ubuntu** VM:

```bash
ip -brief address
```

Example output (yours may differ):

```text
lo        UNKNOWN  127.0.0.1/8 ::1/128
enp0s3    UP       10.0.2.15/24 ...
enp0s8    UP       192.168.56.101/24 ...
```

The host-only address is the one in 192.168.56.0/24. In the steps below, replace `UBUNTU_IP` with that address. Confirm from Kali that you can reach it: `ping -c 2 UBUNTU_IP`.

**B2. Start two services on Ubuntu to create a realistic target.** On the **Ubuntu** VM (the NAT adapter provides internet for package installation):

```bash
sudo apt update
sudo apt install -y openssh-server apache2
sudo systemctl enable --now ssh apache2
sudo ss -tlnp | grep -E ':22|:80'
```

Expected: lines showing `LISTEN` on port 22 (`0.0.0.0:22` and `[::]:22`) and `*:80` (apache2). On Ubuntu 24.04, SSH uses systemd socket activation, so the process shown for port 22 may be `systemd` rather than `sshd` until the first connection; both are normal.

**B3. Check the firewall state.** On Ubuntu:

```bash
sudo ufw status verbose
```

Expected on a fresh Ubuntu Desktop install: `Status: inactive`.

**B4. Baseline scan from Kali (own VM only).** On **Kali**:

```bash
nmap -sT -sV UBUNTU_IP -oN ~/lab5/scan_before.txt
```

Expected output (version strings vary with patch level):

```text
Nmap scan report for 192.168.56.101
Host is up (0.00050s latency).
Not shown: 998 closed tcp ports (conn-refused)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.x (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

Note the phrase **closed** for the other 998 ports: the host replied with a reset because nothing listens there.

**B5. Configure ufw on Ubuntu.** Policy: default deny incoming; allow SSH only from the host-only lab network; do **not** allow HTTP. On **Ubuntu**:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'SSH from lab net only'
sudo ufw logging on
sudo ufw enable
sudo ufw status numbered
```

Expected (abridged):

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    192.168.56.0/24            # SSH from lab net only
```

Note: rules created with a specific IPv4 source apply to IPv4 only; the default deny incoming policy applies to IPv6 too.

**B6. Re-scan from Kali.**

```bash
nmap -sT -sV UBUNTU_IP -oN ~/lab5/scan_after.txt
```

Expected:

```text
Not shown: 999 filtered tcp ports (no-response)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.x (Ubuntu Linux; protocol 2.0)
```

Port 80 has disappeared and the other ports have changed from **closed** to **filtered**, because ufw now silently drops the probes. Apache is still running; it is simply unreachable.

**B7. Compare scans.**

```bash
diff ~/lab5/scan_before.txt ~/lab5/scan_after.txt
```

**B8. See the firewall's evidence.** On **Ubuntu**:

```bash
sudo grep 'UFW BLOCK' /var/log/ufw.log | tail -5
```

Expected: lines such as `[UFW BLOCK] IN=enp0s8 ... SRC=192.168.56.102 DST=192.168.56.101 ... PROTO=TCP SPT=xxxxx DPT=80 ...` showing the Kali IP probing blocked ports. (If `/var/log/ufw.log` is empty, use `sudo journalctl -k | grep 'UFW BLOCK' | tail -5`.)

**B9. Prove the rule works for a real client.** From Kali: `ssh youruser@UBUNTU_IP` should still prompt for a password (type `exit` after logging in). `curl -m 5 http://UBUNTU_IP` should time out.

### Checkpoint questions (answer on the worksheet)

1. In telnet-cooked.pcap, what are the client IP, server IP and server port? Which three flags/frames form the handshake?
2. What username and password were sent, and in which frame numbers? Why could you read them?
3. Name the secure protocol that should replace Telnet and its default port.
4. In http.cap, which hostname was queried in frame 13, which DNS server answered, and which IP addresses were returned?
5. Which later frame shows the client connecting to one of those IP addresses?
6. In your baseline scan, which ports were open and which service versions were reported? Why is version information useful to an attacker and to a defender?
7. After enabling ufw, what changed in the port states? Explain the difference between **closed** and **filtered**.
8. Paste one `UFW BLOCK` log line and identify source IP, destination port and protocol.
9. Is ufw a stateless or stateful firewall? How can you tell from the behaviour of your SSH session?

**Stretch task (optional).**

- Rate-limit SSH: `sudo ufw limit from 192.168.56.0/24 to any port 22 proto tcp` (ufw's `limit` denies an address that attempts 6 or more connections within 30 seconds (Canonical, n.d.-b)). Then delete the original allow rule (`sudo ufw status numbered`, `sudo ufw delete N`) and test.
- Capture your own lab traffic: on Kali, start Wireshark on the host-only interface (e.g., `eth1`), run `curl http://UBUNTU_IP` **before** enabling ufw (restore the snapshot if needed) and follow the HTTP stream. Then `ssh` to Ubuntu and follow that stream: what can and cannot you read?

**Cleanup.**

```bash
# Ubuntu VM
sudo systemctl disable --now apache2
# Optional: only if you want to remove the lab rules and disable ufw
# sudo ufw --force reset
```

Recommended: keep the hardened state (ufw enabled, SSH allowed from the lab network only), or restore the `Before-Lab5` snapshot. Before you restore, paste the contents of `scan_before.txt` and `scan_after.txt` and the output of steps A5 (the Telnet stream), A8 (the DNS answers) and B8 (the `UFW BLOCK` lines) into your worksheet as text: copy the lines from Wireshark or the terminal, or type the values.

## No lab VM? Use the evidence pack

If you cannot run the Kali and Ubuntu VMs, complete the lab from the two synthetic evidence files attached to this lesson. They reproduce the same evidence as Parts A and B, but every address is a reserved documentation address (RFC 5737), so the IP addresses and some frame numbers differ from the real captures above. Do not scan or capture anything; just read the files.

- `lab05_packets.json`: a decoded capture summary. Each packet has a frame number, source and destination IP, protocol, ports and, where relevant, TCP flags, a DNS query or answer, or the cleartext Telnet data.
- `lab05_scan.txt`: synthetic `nmap -sV` output for the hosts in the capture.

Open both files in any text editor (or `jq . lab05_packets.json` on Linux) and answer:

1. Which host is the client and which is the server, and on which server port? Which three frames form the TCP three-way handshake, and what flags does each carry?
2. Which username and password were sent, in which frame numbers, and with which protocol? Why could you read them?
3. Name the secure protocol that should replace this one and its default port.
4. Which hostname was queried in frame 13, which host answered as the DNS server, and which IP address was returned? Which host in the capture does that answer point to?
5. Which frames show the session being closed, and which side sent each one?
6. How many distinct hosts (IP addresses) appear in the capture? List them.
7. In `lab05_scan.txt`, which ports are open on each host, and which service versions are reported? Why is version information useful to an attacker and to a defender?
8. Suppose you applied the Part B policy to host-web: default deny incoming, and allow SSH only from 198.51.100.0/24. Predict what a re-scan from host-analyst would show for each port you found open on host-web, and explain the difference between **closed** and **filtered**.
9. Which two services in the scan would you remove or restrict first, and why?

Record your answers on the worksheet and say that you used the evidence pack.

## Deliverable checklist

- Worksheet with answers to checkpoint questions 1–9 (or evidence-pack questions 1–9 if you had no lab VM).
- The contents of `scan_before.txt` and `scan_after.txt` from Part B, pasted as text (VM route).
- The output of steps A5 (Telnet stream), A8 (DNS answers) and B8 (`UFW BLOCK` lines), pasted as text (VM route).
- One `UFW BLOCK` log line annotated with source IP, destination port and protocol (VM route).
- A note confirming you restored the `Before-Lab5` snapshot or left Ubuntu in the hardened state.

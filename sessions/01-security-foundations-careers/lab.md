# Lab 01 — Build Your Cybersecurity Lab

## Objectives

Build an isolated virtual lab with an Ubuntu Desktop 24.04 LTS virtual machine (VM) (defender/target) and a Kali Linux VM (tools), connected on a private NAT network; verify download integrity with hashes; take baseline snapshots; and use basic Linux commands. This lab maps to session objectives 1.1, 1.4 and 1.6.

By the end of the lab you will have:

- two working VMs, `kali-cs101` and `ubuntu-cs101`, on the NAT Network `cs101net` (`10.10.10.0/24`)
- verified SHA256 hashes for the images you downloaded
- a baseline snapshot named `S01-baseline` on each VM, and proof that you can restore it
- your first hands-on practice of confidentiality, integrity, least privilege and accounting on a Linux system

You will use these VMs in every session, so take your time and get them right.

## Safety

> **Ethics and authorisation**
>
> - You may only scan, test or attack systems you own or have **written permission** to test. In this course, that means **your own lab VMs** and **files supplied by the instructor**.
> - UAE Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes criminalises unauthorised access to websites and information systems (UAE Government, 2021). "I was only learning" is not a defence.
> - Never connect lab tools to your employer's network or to third-party systems.
> - Change the default Kali password in this lab.

If you plan to use a work laptop, get written approval from your employer's IT or security team first; some endpoint security tools flag the tools that ship with Kali. A personal laptop is simpler.

## Real-tool procedure

### Time and prerequisites

**Time:** 75 minutes, plus the downloads. Take a break whenever you need one.

**Prerequisites**

- Laptop with 16 GB RAM (8 GB minimum), 60 GB free disk, hardware virtualisation (Intel VT-x or AMD-V) enabled in BIOS/UEFI.
- Administrator rights on your laptop to install software.
- These files, downloaded from the official sites before you start (they are large, so allow time):
  - Oracle VirtualBox 7.2.x for your host operating system (Oracle, 2026).
  - Kali Linux pre-built **VirtualBox** image (.7z) from kali.org and its SHA256 checksum (OffSec, n.d.-a).
  - Ubuntu Desktop 24.04.x LTS ISO and the `SHA256SUMS` file from ubuntu.com (Canonical, n.d.).
  - 7-Zip (Windows) or another tool that can extract .7z files.

### Environment

| Item | Value |
| --- | --- |
| Hypervisor | VirtualBox 7.2.x |
| Lab network | VirtualBox **NAT Network** named `cs101net`, subnet `10.10.10.0/24`, DHCP on |
| VM 1 | `kali-cs101`: Kali Linux (pre-built image), 2 vCPU, 4 GB RAM (2 GB if host has 8 GB) |
| VM 2 | `ubuntu-cs101`: Ubuntu Desktop 24.04 LTS, 2 vCPU, 4 GB RAM, 25 GB disk |
| Worksheet | The **Lab 01 deliverable** practical in this session (answer there) |

A NAT Network lets the VMs reach each other and the internet (for updates) while the outside world cannot connect in to them.

### Part A — Prepare the host (10 min)

**Step 1. Confirm virtualisation is enabled.** On Windows, open Task Manager → Performance → CPU and check **Virtualization: Enabled**. On macOS with Apple silicon, note that the x86 images in this lab will not run; ask your instructor for an ARM alternative in this lesson's discussion area before you download anything.

**Step 2. Install VirtualBox 7.2.x** with default options. Accept the network driver prompts. Open VirtualBox and confirm the version: *Help → About VirtualBox*.

**Step 3. Create the lab network.** In VirtualBox: *File → Tools → Network Manager → NAT Networks → Create*. Set **Name** `cs101net`, **IPv4 Prefix** `10.10.10.0/24`, tick **Enable DHCP**, click **Apply**. The GUI is the default path; use it unless you prefer the command line.

Command-line alternative, macOS/Linux host terminal:

```sh
VBoxManage natnetwork add --netname cs101net --network "10.10.10.0/24" --enable --dhcp on
VBoxManage natnetwork list
```

Command-line alternative, Windows PowerShell (VBoxManage is not on the PATH by default, so give its full path):

```text
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" natnetwork add --netname cs101net --network "10.10.10.0/24" --enable --dhcp on
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" natnetwork list
```

Expected: the list shows `Name: cs101net`, `Network: 10.10.10.0/24`, `DHCP Server: Yes`.

### Part B — Verify integrity before you trust a download (10 min)

**Step 4. Hash the Kali image** in a host terminal, from the folder you downloaded it to. Windows PowerShell:

```text
cd $HOME\Downloads
Get-FileHash .\kali-linux-*-virtualbox-amd64.7z -Algorithm SHA256
```

macOS/Linux:

```sh
cd ~/Downloads
shasum -a 256 kali-linux-*-virtualbox-amd64.7z
```

Compare the result, character by character (or with a text editor's Find), to the SHA256 value published next to the download on kali.org.

**Step 5. Hash the Ubuntu ISO** the same way and compare with the matching line in `SHA256SUMS`. Expected: both values match exactly. If they do not, **delete the file and download again**. Record both hashes on the worksheet. *This is integrity (CIA) in practice.*

### Part C — Build the Kali VM (15 min)

**Step 6.** Extract the `.7z` file. Inside is a folder containing a `.vbox` file and a `.vdi` disk.

**Step 7.** In VirtualBox choose *Machine → Add…* and select the `.vbox` file. Rename the VM `kali-cs101` (*Settings → General*).

**Step 8.** *Settings → Network → Adapter 1*: **Attached to: NAT Network**, **Name: cs101net**. Click OK.

**Step 9.** Start the VM and log in with the documented default credentials `kali` / `kali` (OffSec, n.d.-b). Open a terminal and change the password immediately:

```sh
passwd
```

Expected: `passwd: password updated successfully`.

**Step 10.** Update the system (this may take several minutes; continue with Part D while it runs):

```sh
sudo apt update && sudo apt full-upgrade -y
```

### Part D — Build the Ubuntu VM (15 min)

**Step 11.** *Machine → New*. Name `ubuntu-cs101`, ISO image = the Ubuntu 24.04.x ISO. Keep unattended installation enabled so VirtualBox installs Ubuntu for you. In VirtualBox 7.2 the option is labelled **Install OS Using Unattended Installation** and is selected by default; older 7.0 builds show **Skip Unattended Installation**, which must stay unticked. Replace the default user name and password with your own username and a strong password, and set hostname `ubuntu-cs101` (Oracle, 2026). Hardware: 4096 MB RAM, 2 CPUs. Disk: 25 GB, dynamically allocated. Finish.

**Step 12.** Before first boot: *Settings → Network → Adapter 1 → NAT Network → cs101net*.

**Step 13.** Start the VM and let the installation complete. Log in and open **Terminal** (Ctrl+Alt+T). Check that your account can use `sudo`:

```sh
groups
```

Expected: the list includes `sudo`. If it does not (unattended installs sometimes create the user without administrator rights), fix it once using the `root` account, which VirtualBox creates with the same password you set (Oracle, 2026):

```sh
su -
usermod -aG sudo <your-username>
exit
```

Log out and back in, then run `groups` again.

**Step 14.** Update:

```sh
sudo apt update && sudo apt upgrade -y
```

### Part E — Linux command-line basics (15 min)

Run these in the Ubuntu VM unless stated otherwise.

**Step 15. Who and where am I?**

```sh
whoami
id
hostname
pwd
```

Expected: your username; `uid=1000(<you>) gid=1000(<you>) groups=1000(<you>),...` with the list including `27(sudo)` (other groups such as `4(adm)` and `24(cdrom)` vary by install); `ubuntu-cs101` (or the hostname you set); `/home/<you>`.

**Step 16. Find the VM's IP address.**

```sh
ip -br a
```

Expected: a line similar to `enp0s3  UP  10.10.10.x/24 ...`. Record it. Repeat on Kali (the interface is usually `eth0`).

**Step 17. Test lab connectivity from Kali to Ubuntu** (your own VM only):

```sh
ping -c 4 10.10.10.x
```

Expected: `4 packets transmitted, 4 received, 0% packet loss`.

**Step 18. Create a working folder structure and a file** (Ubuntu):

```sh
mkdir -p ~/cs101/{notes,evidence}
cd ~/cs101
echo "CIA = Confidentiality, Integrity, Availability" > notes/cia.txt
cat notes/cia.txt
ls -la
ls -l notes
```

Expected (dates and owner will differ; the `total …` line at the top of each `ls` listing is omitted):

```text
CIA = Confidentiality, Integrity, Availability
drwxrwxr-x 4 <you> <you> 4096 ... .
drwxr-x--- .. <you> <you> 4096 ... ..   (parent folder; details vary)
drwxrwxr-x 2 <you> <you> 4096 ... evidence
drwxrwxr-x 2 <you> <you> 4096 ... notes
-rw-rw-r-- 1 <you> <you> 47 ... cia.txt
```

**Step 19. Integrity check with a hash.**

```sh
sha256sum notes/cia.txt
echo "tampered" >> notes/cia.txt
sha256sum notes/cia.txt
```

Expected:

```text
a64e900ca0bf355b62d9596a8df4d5e27baf16f3d3764ed5ef9326f254de2aa9  notes/cia.txt
da8213de74cdbefaca33f05c3a8c14b728ae01f4ff746d09d0728cb693aba7e3  notes/cia.txt
```

One extra word changed the entire hash.

**Step 20. Confidentiality through permissions.**

```sh
ls -l /etc/shadow
cat /etc/shadow
sudo head -n 1 /etc/shadow
```

Expected: `-rw-r----- 1 root shadow ... /etc/shadow`; `cat: /etc/shadow: Permission denied`; after your password, a line beginning `root:`. The file holds password hashes; only root and the `shadow` group can read it. `sudo` gave you temporary, logged elevated rights (least privilege + accounting).

**Step 21. Accounting.** See that your `sudo` use was logged:

```sh
sudo grep -i "sudo" /var/log/auth.log | tail -n 3
```

Expected: lines containing `COMMAND=/usr/bin/head -n 1 /etc/shadow` (and the grep itself). If your VM has no `/var/log/auth.log` (some systems log only to the systemd journal), run this instead:

```sh
sudo journalctl _COMM=sudo -n 5
```

**Step 22. Get help and review history.** Run `man ls` (press `q` to quit), then `history | tail -n 10`.

### Part F — Change management with snapshots (10 min)

**Step 23. Create a change log entry** (Ubuntu):

```sh
echo "$(date -Iseconds) | CHG-001 | Baseline build complete | Owner: <your name> | Backout: snapshot S01-baseline" >> ~/cs101/notes/change_log.txt
cat ~/cs101/notes/change_log.txt
```

**Step 24. Take the baseline snapshots.** Shut down both VMs cleanly (`sudo poweroff`). In VirtualBox select each VM → **Snapshots** → **Take**, name `S01-baseline`, description "Clean install, updated, Session 1". The GUI is the default path. Command-line alternative, macOS/Linux host terminal (one line per VM):

```sh
VBoxManage snapshot "ubuntu-cs101" take "S01-baseline" --description "Clean install, Session 1"
VBoxManage snapshot "kali-cs101" take "S01-baseline" --description "Clean install, Session 1"
```

Windows PowerShell:

```text
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" snapshot "ubuntu-cs101" take "S01-baseline" --description "Clean install, Session 1"
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" snapshot "kali-cs101" take "S01-baseline" --description "Clean install, Session 1"
```

**Step 25. Test the backout plan.** Start Ubuntu, delete your notes (`rm -r ~/cs101/notes`), confirm they are gone (`ls ~/cs101`), power off, then in **Snapshots** select `S01-baseline` → **Restore** (untick "Create a snapshot of the current machine state"). Start the VM and run `ls ~/cs101/notes`. Expected: `cia.txt  change_log.txt` are back.

### Checkpoint questions

Answer these in the **Lab 01 deliverable** practical.

1. Record the SHA256 hashes you calculated for the Kali image and Ubuntu ISO. Did they match the published values? Which CIA goal does this check protect?
2. What IP addresses did your Ubuntu and Kali VMs receive? What is the network prefix?
3. Why did `cat /etc/shadow` fail while `sudo head -n 1 /etc/shadow` worked? Name the security principle(s) shown.
4. In step 19, how many characters of the hash changed after adding one word? What does this tell you about using hashes for integrity?
5. Which entry in `/var/log/auth.log` (or the journal) proves you used `sudo`? Which "A" in AAA does this support?
6. Classify a VM snapshot as a security control: category and type. Explain.
7. Write a one-sentence backout plan for "upgrade Kali to the next release".

### Stretch task

On Kali, list three tool categories in the Applications menu and, for each, name one NICE work role (from the Session 01 notes table) that would most likely use it. Then use `apropos hash` on Ubuntu and list two other hashing commands available.

### Cleanup

- Leave both VMs **powered off** with the `S01-baseline` snapshot in place; you will use them every session.
- Do not delete the downloaded images until Session 2 confirms your VMs work.

## Deliverable checklist

Submit everything as text in the **Lab 01 deliverable** practical (copy and paste terminal output; the practical accepts text, not images).

- Both SHA256 hashes (Kali image and Ubuntu ISO) and whether each matched the published value
- Output of `ip -br a` from both VMs (step 16) and the `ping` summary line (step 17)
- Both `sha256sum` lines from step 19
- Output of the three commands in step 20 (the `root:` line may be shortened to `root:...` so you do not paste a hash)
- The `auth.log` or journal line from step 21 that shows your `sudo` command
- Your change log line (step 23) and the `ls ~/cs101/notes` output after the restore (step 25)
- Answers to checkpoint questions 1–7
- Optional: your stretch task answer
- Both VMs powered off with snapshot `S01-baseline`

## References

Canonical. (n.d.). *Download Ubuntu Desktop*. Retrieved October 10, 2026, from https://ubuntu.com/download/desktop

OffSec. (n.d.-a). *Get Kali: Virtual machines*. Retrieved October 10, 2026, from https://www.kali.org/get-kali/#kali-virtual-machines

OffSec. (n.d.-b). *Default credentials*. Kali Linux documentation. Retrieved October 10, 2026, from https://www.kali.org/docs/introduction/default-credentials/

Oracle. (2026). *Oracle VirtualBox 7.2 user guide and release notes*. https://docs.oracle.com/en/virtualization/virtualbox/7.2/

UAE Government. (2021). *Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes*. The Official Portal of the UAE Government. https://u.ae/en/information-and-services/justice-safety-and-the-law/cyber-safety-and-digital-security/law-on-combatting-rumours-and-cybercrimes

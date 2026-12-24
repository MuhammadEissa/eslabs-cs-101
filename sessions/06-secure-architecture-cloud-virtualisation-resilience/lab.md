# Lab 06 — Shared Responsibility, Classification and Backup & Restore

## Objectives

Assign cloud security responsibilities and classifications for a fictional UAE clinic, check a backup design against RPO/RTO and residency rules, then perform a full backup, integrity check, mirror, simulated data loss and restore on the Ubuntu lab VM.

- **6.2** Assign security responsibilities between a cloud provider and a customer for a given service model.
- **6.4** Classify data by sensitivity and apply UAE data-sovereignty rules to a hosting decision.
- **6.5** Calculate whether a backup and recovery design meets stated RPO/RTO targets and justify a backup strategy using the 3-2-1 rule.
- **6.6** Perform a file-level backup, integrity check and restore on a Linux VM using tar, sha256sum and rsync.
- Course learning outcomes: CLO1 (explain core security principles and controls), CLO7 (relate governance and compliance frameworks, including UAE regulation, to everyday work).

## Safety

- Work **only** on your own Ubuntu Desktop 24.04 LTS lab VM and the fictional data created in this lab. The "patient" records are invented test data; never copy real personal or health data into a lab.
- Deletion commands in Part B are scoped to `~/lab6`. Read every `rm` command before pressing Enter.
- UAE Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes criminalises unauthorised access to, and damage of, information systems and data. In this course, your own lab VM is your only authorised target.
- Take the `Before-Lab6` snapshot before Part B, so you can always roll back.

## Real-tool procedure

**Time:** 75 minutes (Part A case study 30 min, Part B hands-on 35 min, worksheet 10 min).

**Prerequisites:** Lab 1 (Ubuntu VM with a snapshot), Lab 3 (sha256sum and OpenSSL basics).

**Environment**

| Item | Detail |
| --- | --- |
| Ubuntu Desktop 24.04 LTS VM | All Part B commands |
| Tools | `tar`, `sha256sum` (preinstalled), `rsync` (install in step B1 if missing), `openssl` (stretch task) |
| Case files | The Al Noor Family Clinic scenario below; `lab06_scenario.txt` (attached to this lesson) for the A5 extension |

### Part A — Case study (30 min)

**Scenario: Al Noor Family Clinic (fictional), Abu Dhabi, UAE.** A DoH-licensed outpatient clinic with 40 staff plans to:

1. Move email and documents to **Microsoft 365 (SaaS)**.
2. Move its **EMR** (electronic medical record) to a vendor-hosted **PaaS** application with a managed database.
3. Run a **patient-booking website** on an **IaaS** virtual machine.
4. Back up the EMR database nightly at 01:00 to a cloud storage bucket that the vendor's default template places in a **European region**.

The clinic's business-impact analysis states: EMR RPO = **1 hour**, RTO = **4 hours**. Booking website RPO = 24 hours, RTO = 24 hours.

**A1. Shared responsibility.** Copy the table to your worksheet and write **C** (customer), **P** (provider) or **S** (shared) in each cell.

| Task | M365 (SaaS) | EMR (PaaS) | Booking site (IaaS) |
| --- | --- | --- | --- |
| Patch the operating system |  |  |  |
| Enable MFA for staff accounts |  |  |  |
| Physical data-centre security |  |  |  |
| Configure who can export patient data |  |  |  |
| Patch the web server software (e.g., Apache) |  |  |  |
| Configure network rules (security groups) |  |  |  |
| Classify and label data |  |  |  |
| Choose the region where data and backups are stored |  |  |  |

**A2. Classification.** Using the four-level scheme in Section 6.6 (Public, Internal, Confidential, Restricted), classify: (a) clinic opening hours, (b) staff rota, (c) supplier contracts and invoices, (d) patient diagnoses and lab results, (e) staff national ID copies, (f) the booking website's admin password.

**A3. Backup design review.** For the EMR backup plan in point 4: Does it meet the RPO? Does it support the RTO (what else would you need to know)? Does it follow 3-2-1? Does it comply with UAE health-data residency rules? Propose a corrected design in three bullet points.

**A4. Self-check** (5 minutes). Compare your A1 table and A2 labels with Sections 6.3 and 6.6 of the Session 06 notes. Then check your A3 review against Sections 6.8 (residency), 6.10 (3-2-1) and 6.11 (RPO and RTO), make sure your design fixes every weakness, and correct your answers before you go on.

**A5. Extension: architecture sketch** (optional, 10 minutes). Open `lab06_scenario.txt` (attached to this lesson). It describes a different fictional organisation, Al Noor Health (not the Al Noor Family Clinic in this lab), a DoH-licensed healthcare provider in Abu Dhabi, UAE, so UAE health-data rules apply. Its patient portal spans an on-premises data centre and a public cloud tenant, with a DMZ reverse proxy, an application tier, a database tier and a management jump host (all on documentation IP addresses). On your worksheet:

1. Draw the trust zones and the allowed flows between them (who may talk to whom, on which service).
2. Mark where TLS terminates, and say whether traffic is re-encrypted behind that point.
3. Place the WAF (web application firewall) and justify the position.
4. List two resilience controls for the database tier: one for backup and one for failover. Say where the copies live and why that location is permitted for health data.

### Part B — Backup, damage and restore on Ubuntu (35 min)

**B1. Snapshot and prepare.** Take a VirtualBox snapshot of the Ubuntu VM named `Before-Lab6`. Then in a terminal:

```bash
sudo apt update && sudo apt install -y rsync
rsync --version | head -1
```

Expected: `rsync  version 3.2.7  protocol version 31` (or similar).

**B2. Create the fictional clinic data.**

```bash
mkdir -p ~/lab6/clinic-data/{patients,finance} ~/lab6/backups
cd ~/lab6/clinic-data
printf 'PatientID,Name,Diagnosis\nP001,Test Patient A,Hypertension\nP002,Test Patient B,Diabetes\n' > patients/records.csv
printf 'Invoice,Amount_AED\nINV-1001,450\nINV-1002,1200\n' > finance/invoices.csv
echo "Clinic opening hours: Sat-Thu 08:00-20:00" > public_notice.txt
cd ~/lab6
find clinic-data
```

Expected:

```text
clinic-data
clinic-data/patients
clinic-data/patients/records.csv
clinic-data/public_notice.txt
clinic-data/finance
clinic-data/finance/invoices.csv
```

(The order of lines may differ.) On your worksheet, write a classification label for each of the three files.

**B3. Full backup with tar.**

```bash
tar -czvf backups/clinic-full.tar.gz clinic-data
ls -lh backups/
```

Expected: the six paths are listed as they are archived, then `clinic-full.tar.gz` of a few hundred bytes. Options: `-c` create, `-z` gzip compress, `-v` verbose, `-f` file name.

**B4. Record and verify integrity.**

```bash
sha256sum backups/clinic-full.tar.gz | tee backups/clinic-full.sha256
sha256sum -c backups/clinic-full.sha256
```

Expected: a 64-character hash followed by the file name, then `backups/clinic-full.tar.gz: OK`. Your hash value will differ from another learner's because tar records file timestamps and ownership.

**B5. List the archive without extracting.**

```bash
tar -tzvf backups/clinic-full.tar.gz
```

Expected: six entries with permissions, owner, size and timestamp.

**B6. Create a mirror copy with rsync.**

```bash
rsync -av clinic-data/ backups/mirror/
```

Expected (abridged):

```text
sending incremental file list
created directory backups/mirror
./
public_notice.txt
finance/
finance/invoices.csv
patients/
patients/records.csv
```

Note the trailing slash on `clinic-data/`: it copies the *contents* of the folder into `mirror`.

**B7. Make a change and run an incremental sync.**

```bash
echo "P003,Test Patient C,Asthma" >> clinic-data/patients/records.csv
rsync -av clinic-data/ backups/mirror/
```

Expected: only `patients/records.csv` is transferred. This is how rsync behaves like an incremental backup: it copies only what changed.

**B8. Simulate data loss.** (A user deletes the patient folder.)

```bash
rm -rf ~/lab6/clinic-data/patients
ls ~/lab6/clinic-data
```

Expected: only `finance` and `public_notice.txt` remain.

**B9. Restore from the mirror.**

```bash
rsync -av ~/lab6/backups/mirror/patients ~/lab6/clinic-data/
cat ~/lab6/clinic-data/patients/records.csv
```

Expected: the file is back with **four** lines including `P003,Test Patient C,Asthma`.

**B10. Restore from the tar archive into a test location and compare.**

```bash
mkdir -p ~/lab6/restore-test
tar -xzvf ~/lab6/backups/clinic-full.tar.gz -C ~/lab6/restore-test
diff -r ~/lab6/restore-test/clinic-data ~/lab6/clinic-data
```

Expected:

```text
diff -r /home/<you>/lab6/restore-test/clinic-data/patients/records.csv /home/<you>/lab6/clinic-data/patients/records.csv
3a4
> P003,Test Patient C,Asthma
```

The tar archive was taken **before** P003 was added, so restoring from it loses that record. That gap is your data loss, and the time between the backup and the failure is what RPO measures.

**B11. See how mirroring propagates mistakes.** Delete a file and preview what a "true mirror" sync would do:

```bash
rm ~/lab6/clinic-data/public_notice.txt
rsync -av --delete --dry-run ~/lab6/clinic-data/ ~/lab6/backups/mirror/
```

Expected: `deleting public_notice.txt` and `(DRY RUN)`. With `--delete`, a mirror faithfully copies deletions (and ransomware encryption). This is why mirrors and replication are not enough on their own. Do **not** run it without `--dry-run`.

**B12. Restore the whole VM from a snapshot.** Shut down Ubuntu; in VirtualBox select the VM → **Snapshots** → `Before-Lab6` → **Restore** (untick "Create a snapshot of the current machine state" if asked, or keep it, your choice). Start the VM and run `ls ~/lab6`. Expected: `No such file or directory`, because the VM is back to the state before the lab. Record how long the snapshot restore took. Note: paste your worksheet evidence (the output of B4, B9, B10 and B11) into your worksheet as text **before** this step.

### Checkpoint questions (answer on the worksheet)

1. Complete the Part A shared-responsibility table. Which three rows are **customer** responsibility in all three models?
2. Give your classification for items (a)–(f) in A2 and for the three files in B2.
3. Does the clinic's nightly EMR backup meet its 1-hour RPO? Explain with a failure at 16:00.
4. Name two problems with storing the EMR backups in a European region, citing the relevant UAE law.
5. Paste your `sha256sum -c` output. What would `FAILED` tell you?
6. In B7, which file did rsync transfer, and why only that one?
7. In B10, what data was missing from the tar restore, and how does this relate to RPO?
8. In B11, why is a mirror with `--delete` not a sufficient backup against ransomware?
9. How long did the snapshot restore (B12) take? Which recovery-site type is closest to restoring a snapshot on the same host, and why is a snapshot on the same disk not an off-site backup?

**Stretch task (optional).**

- Encrypt the backup before sending it "off-site" (lab passphrase only):

```bash
openssl enc -aes-256-cbc -pbkdf2 -salt -in ~/lab6/backups/clinic-full.tar.gz -out ~/lab6/backups/clinic-full.tar.gz.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in ~/lab6/backups/clinic-full.tar.gz.enc -out /tmp/check.tar.gz
cmp /tmp/check.tar.gz ~/lab6/backups/clinic-full.tar.gz && echo identical
```

Expected: two passphrase prompts on encryption, one on decryption, then `identical`.

- Write a one-line cron entry (`crontab -e`) that runs the tar backup every hour with a timestamp in the file name, and explain which RPO it supports. Do not leave it running after the lab.

**Cleanup.** If you did not restore the snapshot in B12: `rm -rf ~/lab6 /tmp/check.tar.gz` and remove any cron entry (`crontab -r` removes **all** your cron entries; use `crontab -e` to delete just the lab line). Keep the `Before-Lab6` snapshot or delete it to save disk space.

## Deliverable checklist

- Worksheet with answers to checkpoint questions 1–9, including your completed A1 table and A2 classifications.
- Your corrected backup design from A3 (three bullet points).
- The output of steps B4 (`sha256sum -c` output), B9 (restored CSV), B10 (`diff` output) and B11 (dry-run deletion), pasted as text **before** the B12 snapshot restore.
- The time your B12 snapshot restore took.
- Optional: your A5 architecture sketch and the stretch-task output (`identical`).

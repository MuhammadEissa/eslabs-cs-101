# Lab 09 — Ransomware Tabletop Exercise, Timeline & Chain of Custody

## Objectives

Respond to a simulated ransomware incident at a fictional UAE company, taking each role in the response team in turn. Make and justify decisions at each phase of the incident response process, build an incident timeline, complete a chain-of-custody form, and hash evidence files to prove integrity.

By the end of this lab you will have:

- Worked through eight timed injects and recorded a decision, owner and incident response (IR) phase for each.
- Built an incident timeline in Gulf Standard Time (GST, UTC+4) and Coordinated Universal Time (UTC).
- Completed a chain-of-custody form for two evidence items.
- Hashed stand-in evidence files with `sha256sum` and shown that a single change is detected.
- Written a root cause using the 5 Whys and a list of lessons-learned actions with owners.

**Time:** 75 minutes. Take a break whenever you need one, for example after Inject 4. **Prerequisites:** Sessions 3 (hashing) and 8 (logs). Ubuntu Desktop 24.04 LTS lab virtual machine (VM) from Lab 1. **Environment:** Ubuntu lab VM (terminal); the **Lab 09 deliverable** worksheet; the role cards and injects below.

## Safety

- This is a **tabletop exercise** that you do on paper. You will not touch any real system except your own isolated lab VM for the hashing task.
- Run the hashing commands only on your own lab VM, on the isolated lab network you built in Lab 1. Never on a work or university machine, and never on a system you do not own.
- The company, people and events are **fictional**. Any resemblance to real organisations or people is coincidental. Do not replace the fictional names with your employer's name in your worksheet.
- Never collect "evidence" from systems you are not authorised to access. In the UAE, unauthorised access to information systems is a criminal offence under Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes (Clyde & Co, 2022).
- Never download real ransomware samples for "practice". The lab files are harmless text files.

Reference: Clyde & Co. (2022, March). *UAE updates cybercrime law*. [https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law](https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law)

## Real-tool procedure

### Scenario background

**Dune Harbour Logistics LLC** (fictional) is a mid-sized freight forwarding and warehousing company headquartered in Abu Dhabi, with a warehouse in Jebel Ali and about 280 staff. It runs:

- A Windows Active Directory (AD) domain with about 300 accounts.
- An on-premises enterprise resource planning (ERP) server holding shipment, customs and invoicing data, plus customer contact details (personal data).
- File servers for operations and finance.
- Microsoft 365 email.
- A backup server that writes nightly backups to a network-attached storage (NAS) device on the same network, plus a weekly copy to an offsite tape stored with a vendor.
- An endpoint detection and response (EDR) tool on workstations only (not on servers).
- A virtual private network (VPN) appliance for remote staff.

**IR plan status:** an IR policy exists (approved 2024) but has never been exercised. The IT Manager is the default incident lead. No ransomware playbook exists.

**Business context:** customs clearance deadlines mean that every hour the ERP is down delays shipments. The CEO is travelling. It is a Thursday evening; Friday is a short working day for this company and most staff are off until Monday.

### Role cards

You work through this exercise on your own and play the whole response team. At every inject, take each role in turn and answer that role's key question.

| Role | You are responsible for | Your key question |
| --- | --- | --- |
| **Incident Lead (IT Manager)** | Running the response, making technical decisions, keeping the timeline | "What do we do next, and who does it?" |
| **SOC/Security Analyst** | Analysing alerts and logs, scoping, recommending containment, evidence collection | "What do we know, and what is the evidence?" |
| **Systems Administrator** | Executing containment and recovery on servers, backups, AD | "Can we do it safely, and what breaks?" |
| **Legal & Compliance / DPO** | Regulatory and contractual obligations, personal data impact, legal hold, law enforcement | "Do we have to notify anyone, and by when?" |
| **Communications / HR** | Internal staff messages, customer and media statements, staff-related issues | "What do we tell people, and through which channel?" |
| **Executive Sponsor (COO, acting for CEO)** | Business decisions: shutdowns, budget, external firms, ransom stance | "What is the business impact, and what do we accept?" |

### Injects

Read one inject at a time, and write down your decisions before you read the next: in a real incident you would not know what comes later. Times are scenario times in Gulf Standard Time (GST, UTC+4). Each inject has questions to answer; record decisions and times on the timeline template.

**Inject 1 — Thursday 19:40 GST (exercise minute 0–6).** The EDR console raises a "high" alert on workstation FIN-WS-07 (Finance): a PowerShell process launched from an Excel file downloaded from email attempted to contact an unknown external domain. The EDR blocked the process. The user, an accounts assistant, has already left for the weekend. *Questions:* Is this an incident yet? What would you check first? Which data sources (SY0-701 4.9) help? Who should be told now?

**Inject 2 — Thursday 21:15 GST (minute 6–12).** The analyst reviews the logs. The phishing email was received at 16:52 by FIN-WS-07's user and by 11 other staff. Firewall logs show FIN-WS-07 successfully connected to the same external domain at 17:03 — before the EDR blocked a later attempt. AD logs show the user's account logged on to the file server FS-02 at 18:10, which is unusual. *Questions:* What severity would you assign now? What containment actions are appropriate for FIN-WS-07, the user's account, and the domain? What evidence should be preserved before any changes?

**Inject 3 — Friday 02:30 GST (minute 12–20).** The on-call administrator receives a monitoring alert: FS-02 and the ERP server are at 100% CPU. On login, files have the extension `.dhvpr` and a note `READ_ME_RESTORE.txt` is present in every folder. The note claims data has been stolen and will be published unless payment is made within 72 hours. It references a fictional group "SandViper". A domain administrator account, `adm.khalid`, shows logons to 14 servers between 01:05 and 02:20. *Questions:* What are your immediate containment priorities? Do you shut down servers or isolate them? Who is woken up? Which channel do you use to coordinate, given the domain admin account is compromised?

**Inject 4 — Friday 04:00 GST (minute 20–28).** The administrator reports that the backup NAS is also encrypted. The last offsite tape is from the previous Sunday (5 days ago). The ERP vendor says a clean rebuild of the ERP server takes about 2 days. Operations warns that 40 shipments have customs deadlines on Monday. *Questions:* What are the realistic recovery time objective (RTO) and recovery point objective (RPO) now? What business workarounds exist? Should you engage an external IR firm? What does the business impact analysis (BIA), if any, say? What would the executive sponsor need to decide?

**Inject 5 — Friday 09:30 GST (minute 28–34).** A journalist from a regional logistics news site emails the communications inbox: "We have been told your company has suffered a cyberattack and customer data is on a leak site. Can you comment?" Separately, two large customers have called asking why the shipment tracking portal is down. *Questions:* Who approves external statements? What do you say, and what do you avoid saying? Is personal data involved, and what are the legal implications? (Hint: think about the UAE Personal Data Protection Law, PDPL, and contracts.) Should you contact law enforcement?

**Inject 6 — Friday 13:00 GST (minute 34–40).** The external IR firm's forensic analyst arrives and asks for: the FIN-WS-07 laptop, a memory capture of the ERP server (still powered on but isolated), the firewall logs, and a copy of the ransom note. The laptop is currently in the IT Manager's office drawer. Nobody has documented who has handled it. *Questions:* How do you hand over evidence correctly? Complete the chain-of-custody form for the laptop and the memory image. How do you prove the copies you provide have not been altered? (Go to the evidence hashing task below.)

**Inject 7 — Saturday 10:00 GST (minute 40–45).** The IR firm confirms the initial access was the phishing email; the attacker then used a cached domain admin credential found on FIN-WS-07 (the IT Manager had logged in to fix a printer driver last month). Persistence was found as a scheduled task on three servers. Exfiltration of about 30 GB from FS-02 to a cloud storage service is visible in firewall logs. *Questions:* What must eradication include? What is the root cause (use the 5 Whys)? How does this change the notification analysis?

**Inject 8 — Monday 08:00 GST (minute 45–50).** ERP is restored from the week-old tape plus manual re-entry from email and paper records. Operations is running, slowly. The COO asks: "Can we close this incident now?" *Questions:* What criteria must be met before closing? What goes into the lessons-learned report? List at least five improvements with owners.

### Step 1 — Read the scenario and the roles (5 min)

Read the scenario background and all six role cards. Open your worksheet at the timeline, ready to take notes.

### Step 2 — Work through Injects 1–8 (50 min)

For each inject, use the suggested minutes to answer the questions from each role's point of view, decide, and record entries on the **timeline template**. Where the roles disagree, the Incident Lead makes the final technical call and the Executive Sponsor makes the business call. Note which role made each decision.

### Step 3 — Evidence hashing task (10 min)

Do this during or right after Inject 6, on your own Ubuntu lab VM:

```bash
mkdir -p ~/lab9/evidence && cd ~/lab9/evidence
# Create stand-in evidence files (harmless text)
echo "READ ME: your files are encrypted by SandViper (FICTIONAL LAB FILE)" > READ_ME_RESTORE.txt
printf "2026-10-08T13:03:11Z ALLOW FIN-WS-07 -> 203.0.113.45:443\n" > fw_extract.log
# Hash the evidence
sha256sum READ_ME_RESTORE.txt fw_extract.log | tee evidence_hashes.sha256
# Make a working copy and verify integrity
mkdir -p ~/lab9/copy && cp READ_ME_RESTORE.txt fw_extract.log ~/lab9/copy/
cd ~/lab9/copy && sha256sum -c ~/lab9/evidence/evidence_hashes.sha256
# Simulate tampering and verify again
echo "tampered" >> fw_extract.log
sha256sum -c ~/lab9/evidence/evidence_hashes.sha256
```

`203.0.113.45` is from a documentation-only IP range (RFC 5737), not a real host. Record these hashes in Part 3 of your worksheet: they belong to the two stand-in files, not to the items on the chain-of-custody form.

### Step 4 — Complete the chain-of-custody form (5 min)

Complete the form for two items: the FIN-WS-07 laptop and the ERP memory image file.

Neither item exists as a file in this exercise, so you have no hash value to record for them. In Section A, fill in "Hash algorithm" and "Hash value at collection" like this:

- **Item 1, the laptop:** write "not applicable: physical device" in both. You hash a file or a disk image, not a device.
- **Item 2, the memory image:** write "SHA-256" as the algorithm and "no file in this exercise" as the value. In a real case you would hash the image as soon as it is captured.

In Section B, under "Hash verified?", write "N, not applicable: physical device" for item 1 and "N, no file in this exercise" for item 2.

### Step 5 — Debrief (5 min)

Write down your single most important decision and your top three lessons learned. Use the lessons in checkpoint question 8. The decision is for your own review; you do not submit it.

### Timeline template

Record all times in GST (UTC+4) and also convert to UTC in the second column.

| # | Date/time (GST) | Date/time (UTC) | Source (log, person, tool) | Event / observation | Action taken / decision | By (role) | IR phase |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 |  |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |  |
| 6 |  |  |  |  |  |  |  |
| 7 |  |  |  |  |  |  |  |
| 8 |  |  |  |  |  |  |  |
| 9 |  |  |  |  |  |  |  |
| 10 |  |  |  |  |  |  |  |

### Chain-of-custody form template

**Case / incident number:** \_\_\_\_\_\_\_\_\_\_\_\_ **Organisation:** Dune Harbour Logistics LLC (fictional)

**Section A — Evidence item**

| Field | Entry |
| --- | --- |
| Item number |  |
| Description (make, model, serial number, or file name) |  |
| Type (physical device / disk image / memory image / log file / other) |  |
| Location collected from |  |
| Collected by (name, role) |  |
| Date and time collected (with time zone) |  |
| Collection method / tool used |  |
| Hash algorithm |  |
| Hash value at collection |  |
| Condition / notes (seals, damage, power state) |  |

**Section B — Transfer log** (every change of hands must be recorded)

| # | Date/time (TZ) | Released by (name, signature) | Received by (name, signature) | Purpose of transfer | Storage location after transfer | Hash verified? (Y/N, value) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |

**Section C — Final disposition**

| Field | Entry |
| --- | --- |
| Disposition (returned / retained under legal hold / destroyed) |  |
| Authorised by (name, role, signature) |  |
| Date and time |  |

### Checkpoint questions (answer on your worksheet)

1. At which inject did the situation become a confirmed incident, and why?
2. List the containment actions you chose at Inject 3 and justify isolating rather than powering off (or vice versa).
3. Using the order of volatility, which evidence should be collected first from the ERP server, and why?
4. After Inject 4, what were your realistic RTO and RPO for the ERP system? What should they have been, and what control would close the gap?
5. Write the root cause of this incident using the 5 Whys (at least four "whys").
6. What was the output of `sha256sum -c` before and after tampering? Explain what this proves.
7. Identify two gaps in the handling of the FIN-WS-07 laptop before Inject 6 and how a chain-of-custody process fixes them.
8. List five lessons-learned actions, each with an owner role and a target date.
9. Map your actions to the CompTIA seven phases and to the CSF 2.0 Functions (one table).

### Stretch task

Draft a one-page **ransomware playbook** for Dune Harbour Logistics covering: trigger conditions, severity criteria, first five containment actions, evidence to collect, notification decision points (DPO, executive, law enforcement, customers), and closure criteria.

### Extra practice (optional): follow-up inject drill

The resources for this lesson include a short, separate drill set at a different fictional organisation, Al Noor Health. It reuses evidence you analysed in Lab 2 (the phishing email) and Lab 8 (the SSH authentication log).

- `lab09_injects.txt` — five timed injects (T+00 to T+30). For each one, record the detection source, the phase, your decision and the owner. Use the CompTIA phase names from the Session 9 notes for the phase column.
- `lab09_roles.txt` — five roles for the drill (Incident Commander, Technical Lead, Communications Lead, Scribe, Legal/Compliance).

This drill is optional practice. Your Lab 9 deliverable is based on the Dune Harbour Logistics exercise above.

### Cleanup

```bash
rm -rf ~/lab9
```

## Deliverable checklist

Submit one worksheet through the **Lab 09 deliverable** practical. Include:

- Completed timeline: at least one entry per inject, with times in GST and UTC, source, decision, role and IR phase.
- Completed chain-of-custody forms (Sections A–C) for the FIN-WS-07 laptop and the ERP memory image, with the hash fields filled in as Step 4 describes.
- Your `evidence_hashes.sha256` contents and the `sha256sum -c` output before and after tampering (pasted as text from your own lab VM).
- Answers to checkpoint questions 1–9, including the 5 Whys root cause and the phase-to-Function mapping table.
- Five lessons-learned actions, each with an owner role and a target date.
- Optional: the stretch-task ransomware playbook.
- Confirmation that you ran the cleanup step.

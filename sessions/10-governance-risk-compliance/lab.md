# Lab 10 — Mini Risk Assessment for a Small Abu Dhabi Clinic

## Objectives

Identify risks for a small healthcare clinic, rate them qualitatively, calculate SLE, ALE and safeguard value for four risks, choose treatments, and complete a risk register.

By the end of this lab you will have:

- Rated seven risks (R1–R7) for likelihood and impact on the 5×5 heat map and banded them.
- Calculated single loss expectancy (SLE), annualised loss expectancy (ALE) before and after a control, and the value of the safeguard for R1–R4.
- Chosen a treatment (avoid, transfer, mitigate, accept), a control, an owner and a residual score for each risk.
- Linked three risks to a regulatory requirement area (ADHICS V2 domain or PDPL obligation) and the evidence an auditor would ask for.
- Drafted a personal career and Security+ study plan (homework).

**Time:** 75 minutes in the standard design; delivered as 45 minutes in the live Session 10 to make room for the final exam. Steps marked (\*) can be completed as homework. On the academy the final exam is the separate **Final exam** module, so you can take the full 75 minutes here. **Prerequisites:** Session 10 notes 10.4–10.7; a calculator (phone or spreadsheet). **Environment:** lab worksheet (printed or spreadsheet); optional LibreOffice Calc or Excel to compute values. No virtual machines are used in this lab.

## Safety

- This is a paper-based exercise using a **fictional** clinic. All names, figures and events are invented for training. Do not substitute real organisations or real patient data.
- Never assess, scan or test a real organisation's systems without written authorisation. Any hands-on practice in this course runs only on your own isolated lab VMs. In the UAE, unauthorised access to information systems is a crime under Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes (Clyde & Co, 2022).
- The figures (asset values, frequencies) are illustrative assumptions, not industry statistics.

Reference: Clyde & Co. (2022, March). *UAE updates cybercrime law*. [https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law](https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law)

## Real-tool procedure

### Scenario: Ghaf Grove Family Clinic (fictional)

Ghaf Grove Family Clinic is a privately owned outpatient clinic in Khalifa City, Abu Dhabi, licensed by the DoH. It has 3 general practitioners, 1 paediatrician, 6 nurses, 4 reception/admin staff, 1 part-time IT technician (outsourced company, 2 days/week) and about 18,000 registered patients.

Facts discovered during interviews (all fictional):

1. The electronic medical record (EMR) system runs on one on-premises server in a small storeroom that also stores cleaning supplies. No air-conditioning alarm; a consumer uninterruptible power supply (UPS) gives 10 minutes of power.
2. Backups run nightly to a USB drive permanently attached to the EMR server. Restores have never been tested.
3. Doctors use 4 laptops for home visits and telemedicine. Laptops store downloaded patient summaries; disk encryption is not enabled.
4. Reception PCs share one Windows account with the password written on a sticky note.
5. The finance officer pays suppliers by bank transfer based on emailed invoices; changes of supplier bank details are accepted by email.
6. Patient Wi-Fi and the clinic network share the same router and subnet.
7. Staff have never received security awareness training. Former staff accounts are not removed promptly.
8. The outsourced IT company has remote administrative access through a remote-access tool with no MFA. The contract has no security or breach-notification clauses.

### Asset list

| ID | Asset | Owner | Classification | Asset value (AED) — includes replacement, recovery effort, downtime and estimated breach costs |
| --- | --- | --- | --- | --- |
| A1 | EMR server and patient database | Medical Director | Confidential (health data) | 400,000 |
| A2 | Doctor laptops (4) with patient summaries | Medical Director | Confidential | 150,000 per laptop incident (6,000 hardware + 144,000 breach handling, notification, legal and reputational costs) |
| A3 | Clinic bank account / supplier payments | Clinic Manager | Restricted | 80,000 (average single supplier payment) |
| A4 | Server room infrastructure (EMR hardware, network) | Clinic Manager | Internal | 60,000 |
| A5 | Reception PCs and shared account | Clinic Manager | Internal | 20,000 |
| A6 | Clinic network and Wi-Fi | Clinic Manager | Internal | 15,000 |

### Threat and vulnerability list

| Risk ID | Threat | Vulnerability | Asset |
| --- | --- | --- | --- |
| R1 | Ransomware | Single server, backups attached to server, no tested restore, no endpoint detection and response (EDR) | A1 |
| R2 | Laptop theft or loss | No disk encryption; patient data stored locally | A2 |
| R3 | Business email compromise (invoice fraud) | Bank detail changes accepted by email; no call-back verification | A3 |
| R4 | Overheating / power failure | No cooling alarm; short UPS runtime; storeroom location | A4 |
| R5 | Unauthorised access / insider misuse | Shared reception account; delayed leaver removal | A1, A5 |
| R6 | Third-party compromise | Vendor remote access without MFA; no security clauses | A1 |
| R7 | Guest Wi-Fi attacks | Patient Wi-Fi on same subnet as clinic systems | A6, A1 |

### Quantitative data for calculation

| Risk | AV (AED) | EF (before) | ARO (before) | Proposed control | Annual control cost (AED) | EF (after) | ARO (after) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 Ransomware | 400,000 | 0.6 | 0.25 (1 in 4 years) | Offline/immutable cloud-free backup appliance with tested restores + EDR on server and PCs | 25,000 | 0.2 | 0.1 |
| R2 Laptop theft | 150,000 | 1.0 | 0.5 (1 in 2 years) | Full-disk encryption + remote wipe via device management | 3,000 | 0.04 | 0.5 |
| R3 Invoice fraud | 80,000 | 1.0 | 0.2 (1 in 5 years) | Call-back verification on known number + dual approval for bank-detail changes | 2,000 | 1.0 | 0.02 |
| R4 Overheating/power | 60,000 | 0.5 | 0.1 (1 in 10 years) | Dedicated cooling alarm + larger UPS with monitored shutdown | 8,000 | 0.1 | 0.1 |

Note: R2 EF after = 0.04 because, with encryption, only the hardware (AED 6,000 of 150,000) is lost.

### Steps

1. **(5 min) Read** the scenario, asset list and threat list. Clarify questions with the instructor.
2. **(10 min) Qualitative rating.** For R1–R7, rate likelihood (1–5) and impact (1–5) using the heat map in Student Notes 10.5. Record the inherent score and band in the risk register.
3. **(15 min) Quantitative calculation.** For R1–R4 calculate: SLE(before), ALE(before), SLE(after), ALE(after), and value of safeguard = ALE(before) − ALE(after) − annual control cost. Show your working.
4. **(10 min) Treatment.** For each risk choose avoid, transfer, mitigate or accept; propose at least one control; assign an owner; estimate residual score.
5. **(5 min) Regulatory link.** For three risks, note which requirement area applies (ADHICS V2 domain or PDPL obligation) and what evidence an auditor would request.
6. *(\*) Stretch / homework: see the stretch task below.*
7. *(\*) Career plan (homework, submitted with the lab worksheet).* Choose one target NICE work role from Student Notes 10.17, list two skills from this course that support it and one gap, and adapt the 10-week Security+ roadmap in 10.16 into a dated weekly plan that fits your own schedule.

### Risk register template

| ID | Asset | Threat | Vulnerability | Likelihood (1–5) | Impact (1–5) | Inherent score | Band | ALE before (AED) | Treatment (A/T/M/Ac) | Planned controls | Control cost/yr (AED) | ALE after (AED) | Residual score | Risk owner | Due date | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| R2 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| R3 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| R4 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| R5 |  |  |  |  |  |  |  | n/a |  |  |  | n/a |  |  |  |  |
| R6 |  |  |  |  |  |  |  | n/a |  |  |  | n/a |  |  |  |  |
| R7 |  |  |  |  |  |  |  | n/a |  |  |  | n/a |  |  |  |  |

### Checkpoint questions (answer on your worksheet)

1. What are the SLE and ALE for R1 before the control?
2. What is the value of the safeguard for R2? Is the control cost-justified?
3. For R3, why does the control change the ARO but not the EF?
4. The R4 control has a negative safeguard value. Give two non-financial reasons the clinic might still implement it, or a cheaper alternative.
5. Which risk would you treat by **transfer**, and what does transfer not cover?
6. Which risk(s) involve personal health data, and which UAE laws or standards are relevant?
7. Rank R1–R7 in order of priority and justify your top two.
8. Which two findings would an ADHICS auditor most likely raise, and what evidence would close them?

### Stretch task

(\*) Add the outsourced IT company to a **third-party risk** entry: list five contract clauses you would add (for example MFA for remote access, breach notification within an agreed time, right to audit, data location in the UAE, return/deletion of data at contract end) and the vendor evidence you would request annually.

### Extra practice (optional): treatment-plan drill

The resources for this lesson include a short, separate drill at a different fictional organisation, Al Noor Health, a UAE clinic chain moving patient records to the cloud.

- `lab10_clinic.txt` — the brief: for each risk pick accept, mitigate, transfer or avoid, name the control, and map it to one framework reference (an ISO/IEC 27001:2022 Annex A control or a NIST CSF 2.0 Function).
- `lab10_risk_register.csv` — five risks (D1–D5) with likelihood, impact, inherent rating and a proposed treatment. Open it in a spreadsheet and add your columns for the control, the framework reference and the owner. Check whether you agree with each proposed treatment.

This drill is optional practice. Your Lab 10 deliverable is based on the Ghaf Grove Family Clinic exercise above.

### Cleanup

Paste your worksheet as text into the **Lab 10 deliverable** practical, with the risk register as a pasted table or CSV lines (one row per risk). Delete any local copies containing other learners' work.

## Deliverable checklist

Submit one worksheet through the **Lab 10 deliverable** practical. Include:

- Qualitative ratings for R1–R7: likelihood, impact, inherent score and band.
- Working for R1–R4: SLE and ALE before, SLE and ALE after, and the value of each safeguard.
- A completed risk register: treatment, planned controls, owner (a business role, not "IT"), due date, residual score and status for every risk; a review date for any accepted risk.
- The regulatory link for three risks, with the evidence an auditor would request.
- Answers to checkpoint questions 1–8.
- Homework: your career plan (one NICE work role, two supporting skills, one gap, a dated weekly Security+ plan).
- Optional: the stretch-task third-party risk entry with five contract clauses and the annual vendor evidence.

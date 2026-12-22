# Session 01 notes

## Overview

This first session builds the vocabulary that the rest of Cybersecurity 101 depends on. Learners study why security matters to organisations, the core goals of security (confidentiality, integrity, availability, non-repudiation), the AAA model (authentication, authorisation, accounting), how security controls are grouped by category and type, and the design principles of defence in depth, least privilege and zero trust. The session also introduces gap analysis and change management, then shows how these ideas map to real cybersecurity jobs through the NICE Framework. In the lab, every learner builds the isolated virtual lab used for the rest of the course and takes a first look at the Linux command line.

- **SY0-701 objectives covered:** 1.1 Compare and contrast various types of security controls; 1.2 Summarize fundamental security concepts; 1.3 Explain the importance of change management processes and the impact to security (CompTIA, 2023).
- **NICE work roles introduced:** PD-WRL-001 Defensive Cybersecurity; PD-WRL-003 Incident Response; PD-WRL-007 Vulnerability Analysis; OG-WRL-002 Cybersecurity Policy and Planning; OG-WRL-012 Security Control Assessment; DD-WRL-001 Cybersecurity Architecture (NIST, 2026).
- **Course learning outcomes (CLOs):** CLO1 (explain core security principles and classify controls); CLO8 (plan a career and certification path using the NICE Framework).

## Learning objectives

By the end of this session, learners will be able to:

1. **1.1 Explain** the CIA triad, non-repudiation and the AAA model, giving one workplace example of each.
2. **1.2 Classify** a given security control by category (technical, managerial, operational, physical) and by type (preventive, deterrent, detective, corrective, compensating, directive).
3. **1.3 Describe** defence in depth, least privilege and the main components of a zero trust architecture.
4. **1.4 Explain** how gap analysis and change management reduce security risk.
5. **1.5 Identify** NICE Framework work role categories and select an entry-level work role that fits their background.
6. **1.6 Build** an isolated virtual lab with snapshots and use basic Linux commands to navigate, create and verify files.

## 1. Why security matters

Almost every organisation now depends on information systems to make money, deliver public services or care for patients. When those systems are attacked, the effects are not only technical. A bank may be unable to process payments, a hospital may have to divert ambulances, and a logistics company may lose track of shipments. Information security exists to protect the information and systems an organisation depends on, so that it can keep operating and keep the trust of its customers, regulators and staff.

Two recent data points show the scale of the problem. The United States Federal Bureau of Investigation (FBI) Internet Crime Complaint Center (IC3) received 1,008,597 complaints in 2025, with reported losses of USD 20.877 billion, a 26% increase in losses over 2024 (Federal Bureau of Investigation Internet Crime Complaint Center \[FBI IC3\], 2026). These figures only count what victims chose to report to one agency, so the real total is higher. On the workforce side, a survey of 16,029 security practitioners found that 59% of respondents said their teams had critical or significant skills needs (ISC2, 2025). In short: attacks are frequent and costly, and employers need people with solid fundamentals. That is the gap this course starts to close.

Security is also a legal duty. In the United Arab Emirates (UAE), Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes makes unauthorised access to information systems a criminal offence (UAE Government, 2021). The same law applies to well-meaning learners who "test" a system they do not own. For this reason, every lab in this course is performed only on your own isolated virtual machines or on files supplied by the instructor.

## 2. The CIA triad

The CIA triad is the classic model of what security protects. The three goals are defined in United States federal standards from the National Institute of Standards and Technology (NIST) and used worldwide (National Institute of Standards and Technology \[NIST\], 2004; Nieles et al., 2017).

| Goal | Plain meaning | Example of a failure | Example controls |
| --- | --- | --- | --- |
| **Confidentiality** | Only authorised people, processes or systems can read the information. | A patient list is emailed to the wrong recipient. | Encryption, access control lists, need-to-know, data classification |
| **Integrity** | Information and systems are accurate, complete and not changed without authorisation. | An attacker changes the beneficiary bank account in a supplier's invoice. | Hashing, digital signatures, input validation, change control, audit logs |
| **Availability** | Authorised users can access information and systems when they need them. | Ransomware encrypts the hospital's appointment system. | Backups, redundancy, high availability, distributed denial-of-service (DDoS) protection, patching |

**Worked example.** A clinic in Abu Dhabi stores lab results in an electronic medical record (EMR) system.

- If a receptionist can read psychiatric notes they do not need, **confidentiality** is broken.
- If a lab technician mistypes a result and no review catches it, or malware alters it, **integrity** is broken.
- If the EMR is down for six hours because of a failed update, **availability** is broken.

The three goals sometimes pull against each other. Strong encryption with a single key holder improves confidentiality but can harm availability if that person is on leave. Good security is about balance, guided by the value of the asset and the risks it faces.

## 3. Non-repudiation

Non-repudiation is the ability to prove that a specific person or system performed an action, so they cannot credibly deny it later. NIST describes it as protection against an individual falsely denying having performed an action, such as creating, sending or approving information (Joint Task Force, 2020). In practice, non-repudiation is usually achieved with **digital signatures**: only the holder of a private key can create the signature, and anyone with the matching public key can verify it. You will build and verify a signature in Session 3.

Example: a finance manager approves a payment of AED 500,000 in the bank's portal using a smart card that signs the transaction. If the manager later says "I never approved that", the bank can show the signature that only the manager's key could have produced. A shared username and password cannot provide this, because several people could have used it.

## 4. AAA: authentication, authorisation and accounting

The AAA model describes how systems control what users and devices do (CompTIA, 2023).

| Step | Question it answers | Example |
| --- | --- | --- |
| **Identification** (comes first) | Who do you claim to be? | Typing a username or presenting a badge |
| **Authentication** | Can you prove it? | Password plus a one-time code from an authenticator app |
| **Authorisation** | What are you allowed to do? | The nurse role can view but not delete patient records |
| **Accounting** | What did you do? | Logs record that user "nurse.ali" viewed record 4471 at 09:12 |

AAA applies to **systems** as well as people. A web server authenticates to a database with a certificate or service account; a laptop proves it is a managed company device before joining the network. Authorisation is implemented through **authorisation models** such as role-based access control (RBAC), which you will study in Session 4. Accounting is what makes investigation possible: without logs, the Incident Response team in Session 9 has nothing to analyse.

## 5. Security control categories

A **security control** is any safeguard or countermeasure that reduces risk. The Security+ exam (SY0-701 objective 1.1) groups controls in two ways: by **category** (how the control is implemented) and by **type** (what the control does) (CompTIA, 2023).

| Category | Implemented by | Examples |
| --- | --- | --- |
| **Technical** (also called logical) | Hardware, software or firmware | Firewall, antivirus, encryption, multi-factor authentication (MFA) |
| **Managerial** (also called administrative) | Decisions, policies and oversight by management | Information security policy, risk assessment, vendor due diligence |
| **Operational** | Day-to-day procedures carried out by people | Security awareness training, guard patrol routines, backup checks |
| **Physical** | Tangible barriers in the physical world | Fences, locks, bollards, CCTV, badge readers, access control vestibules |

A quick test: *Does a machine enforce it?* (technical). *Is it a decision or document from management?* (managerial). *Is it a routine people perform?* (operational). *Can you touch it?* (physical).

## 6. Security control types

| Type | Purpose | Examples |
| --- | --- | --- |
| **Preventive** | Stop an incident before it happens | Firewall rule, door lock, MFA |
| **Deterrent** | Discourage an attacker from trying | Warning banner, visible CCTV, "Guard dogs on duty" sign |
| **Detective** | Identify and record an incident while or after it happens | Intrusion detection system (IDS), log review, motion sensor |
| **Corrective** | Reduce impact and restore normal operations after an incident | Restoring from backup, reimaging a laptop, patching after exploit |
| **Compensating** | An alternative control used when the preferred control is not possible | Extra monitoring and network isolation for a legacy system that cannot be patched |
| **Directive** | Tell people what to do or not do | Acceptable use policy, "Authorised staff only" sign, standard operating procedure |

One control can be more than one type. Visible CCTV is both a **deterrent** (people behave because they see it) and **detective** (it records what happened). Exam questions usually ask for the *best* answer: focus on the main purpose described in the scenario.

**Worked example: classify each control.**

1. "All staff must complete phishing awareness training every year" — category: managerial (the policy) delivered as operational (the training); type: directive/preventive.
2. A server that cannot be patched is placed in an isolated network segment with extra logging — category: technical; type: compensating.
3. A security guard checks badges at reception — category: physical/operational; type: preventive and deterrent.
4. The Security Operations Centre (SOC) reviews firewall logs daily — category: operational; type: detective.

## 7. Physical security and deception technologies

SY0-701 objective 1.2 also expects you to recognise common physical controls and deception tools (CompTIA, 2023).

- **Bollards** stop vehicles from reaching building entrances.
- **Access control vestibules** (formerly "mantraps") are two-door spaces where the second door opens only after the first closes, preventing tailgating.
- **Fencing, lighting, guards, badges and video surveillance** create layers that deter and detect intruders.
- **Sensors** include infrared (heat), pressure, microwave and ultrasonic types that detect movement or presence.

**Deception and disruption** technologies trick attackers into revealing themselves:

- **Honeypot**: a fake system that looks valuable; any connection to it is suspicious.
- **Honeynet**: a network of honeypots.
- **Honeyfile**: a decoy document (for example "Salaries\_2026.xlsx") that raises an alert when opened.
- **Honeytoken**: a fake credential, API key or database record that should never be used; if it appears in a login attempt, you know data was stolen.

## 8. Defence in depth and least privilege

**Defence in depth** means using multiple, independent layers of controls so that the failure of one layer does not lead to compromise. Think of a bank branch: a guard at the door, cameras inside, a vault with a time lock, dual control for opening it, and an alarm linked to the police. An attacker must defeat several different controls, and each layer gives defenders a chance to detect them.

A typical IT example: email filtering (layer 1) misses a phishing email; MFA (layer 2) stops the stolen password from being used; endpoint detection (layer 3) flags a suspicious process; network segmentation (layer 4) limits where the attacker can move; backups (layer 5) allow recovery.

**Least privilege** means giving each user, process and system only the access needed to perform its task, and only for as long as needed (Joint Task Force, 2020, control AC-6). A helpdesk analyst who resets passwords does not need domain administrator rights. Least privilege limits the "blast radius" when an account is compromised. A closely related idea is **separation of duties**: no single person should be able to complete a sensitive process (such as creating and approving a payment) alone.

## 9. Zero trust

Traditional networks used a "castle and moat" model: anything inside the corporate network was trusted. Cloud services, remote work and personal devices have made the perimeter much less meaningful. **Zero trust** is a set of principles that removes implicit trust based on network location or asset ownership; every access request is authenticated and authorised before a session to a resource is established (Rose et al., 2020).

NIST SP 800-207 describes a logical architecture that the Security+ objectives split into two planes (CompTIA, 2023; Rose et al., 2020):

| Plane | Component | Role |
| --- | --- | --- |
| **Control plane** (makes decisions) | **Policy Engine (PE)** | Decides whether to grant access, using policy and signals such as identity, device health and threat intelligence |
|  | **Policy Administrator (PA)** | Carries out the PE's decision by setting up or shutting down the communication path |
|  | **Adaptive identity, threat scope reduction, policy-driven access control** | Concepts: use context (location, device, behaviour) to judge risk; limit what each user can reach; enforce access through central policy |
| **Data plane** (carries traffic) | **Policy Enforcement Point (PEP)** | The gate that enables, monitors and terminates connections between the subject and the resource |
|  | **Subject/system** | The user or device requesting access |
|  | **Implicit trust zone** | The area behind the PEP where the resource sits; kept as small as possible |

**Example.** A doctor opens the EMR from home. The PEP (for example, an access gateway) passes the request to the PE. The PE checks the doctor's identity with MFA, sees the laptop is company-managed and patched, and grants access to the EMR only, not to the whole hospital network. If the laptop's antivirus later reports malware, the PA instructs the PEP to cut the session.

Zero trust is a journey, not a product. Vendors may sell "zero trust" tools, but the principle is an organisational design approach.

## 10. Gap analysis

A **gap analysis** compares where an organisation is today (current state) with where it needs to be (target state), then lists the gaps and a plan to close them. The target is often defined by a framework or regulation such as the NIST Cybersecurity Framework (CSF) 2.0, which uses **Current Profiles** and **Target Profiles** for exactly this purpose (NIST, 2024).

| Requirement (target) | Current state | Gap | Action | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| MFA for all remote access | MFA on VPN only, not on webmail | Webmail exposed with password only | Enable MFA on webmail | IT Manager | 30 days |
| Backups tested quarterly | Backups run, never tested | No assurance backups can be restored | Quarterly restore test | Infrastructure lead | 60 days |

Gap analysis is one of the first tasks given to junior Governance, Risk and Compliance (GRC) analysts and auditors. You will build a fuller version in Session 10.

## 11. Change management and security

Many outages and breaches start with an uncontrolled change: a firewall rule opened "temporarily", a patch installed without testing, a server added without monitoring. **Change management** is the process of requesting, assessing, approving, implementing and reviewing changes so that they do not create unexpected risk. SY0-701 objective 1.3 lists the main elements (CompTIA, 2023):

- **Business processes:** approval process (often a Change Advisory Board, CAB), ownership, stakeholders, impact analysis, test results, a **backout plan** (how to undo the change), maintenance windows and standard operating procedures (SOPs).
- **Technical implications:** allow lists and deny lists, restricted activities, downtime, service and application restarts, legacy applications and dependencies.
- **Documentation:** update network diagrams, policies and procedures after the change.
- **Version control:** track versions of configuration files, scripts and documents so you can see who changed what and roll back.

**Example change request (summary).** "Open TCP 443 from the internet to the new appointment-booking web server. Owner: Applications Manager. Impact: exposes a new service; requires web application firewall (WAF) rule and monitoring. Test: completed in staging, vulnerability scan clean. Window: Friday 22:00–23:00. Backout: remove the firewall rule and revert DNS." NIST SP 800-53 captures the same idea in control CM-3, Configuration Change Control (Joint Task Force, 2020).

In the lab you will practise a small version: taking a **snapshot** before changes is your backout plan.

## 12. Careers: the NICE Framework

The Workforce Framework for Cybersecurity (NICE Framework), published by the US National Institute of Standards and Technology (NIST) as SP 800-181 Rev. 1, gives a common language for describing cybersecurity work (Petersen et al., 2020). Its building blocks are **Task, Knowledge and Skill (TKS) statements**, grouped into **Work Roles**, which are grouped into **Work Role Categories**. The current components release is v2.2.0, published in April 2026 (NIST, 2026).

| Category (code) | What the work is about | Entry-friendly example roles |
| --- | --- | --- |
| Oversight and Governance (OG) | Leadership, policy, risk, audit, legal and training | OG-WRL-002 Cybersecurity Policy and Planning; OG-WRL-012 Security Control Assessment; OG-WRL-016 Technology Program Auditing |
| Design and Development (DD) | Designing and building secure systems and software | DD-WRL-001 Cybersecurity Architecture |
| Implementation and Operation (IO) | Running and maintaining systems and networks securely | Systems and network administration roles |
| Protection and Defense (PD) | Detecting, analysing and responding to threats | PD-WRL-001 Defensive Cybersecurity; PD-WRL-003 Incident Response; PD-WRL-007 Vulnerability Analysis; PD-WRL-002 Digital Forensics; PD-WRL-006 Threat Analysis |
| Investigation (IN) | Investigating cybercrime and handling digital evidence | Cybercrime investigation roles |
| Cyberspace Intelligence (CI) | Collecting and analysing intelligence | All-source analysis roles |
| Cyberspace Effects (CE) | Planning and conducting cyberspace operations (mainly government) | Cyber operations planning roles |

Each work role lists the knowledge it needs. For example, knowledge statement K0832, "Knowledge of cyberattack characteristics", is shared by the Defensive Cybersecurity, Incident Response and Vulnerability Analysis roles (CISA, n.d.). This tells you that learning how attacks work (Session 2) is useful in several different jobs.

**Typical entry paths.**

- From **IT support/helpdesk** → SOC Tier 1 analyst (Defensive Cybersecurity) → Incident Response.
- From **networking/system administration** → Vulnerability Analysis or security engineering.
- From **business, audit, finance or law** → GRC analyst, IT auditor (Technology Program Auditing, Security Control Assessment).
- From **software development** → application security (Session 7).

Certifications such as CompTIA Security+ show employers that you know the fundamentals. In the Gulf Cooperation Council (GCC) countries, regulators and sector frameworks (for example the Central Bank of the UAE for financial institutions and the Abu Dhabi Department of Health's ADHICS standard for healthcare) create steady demand for people who understand both controls and compliance, which you will explore in Session 10.

> ### Real-world case: Shamoon wiper attack on Saudi Aramco (2012)
>
> **What happened.** On 15 August 2012, Saudi Aramco, the world's largest oil producer, reported that a malicious virus had affected its network services. The company said about 30,000 workstations were infected, and a post on Pastebin by self-professed hackers claimed to have destroyed 30,000 clients and servers (Dark Reading, 2012). Researchers linked the attack to the **Shamoon** malware, a Windows wiper that overwrites data so that machines cannot boot. MITRE ATT&CK tracks Shamoon as software S0140, records that it was first used in 2012 by a group calling itself the "Cutting Sword of Justice", and notes later variants in 2016 and 2018 (MITRE, n.d.).
>
> **Which CIA goal was hit?** Mainly **availability** (and integrity): data was destroyed, not stolen. Aramco said its core oil exploration and production operations were not affected because they ran on isolated networks, but business IT was heavily disrupted (NATO Cooperative Cyber Defence Centre of Excellence \[CCDCOE\], n.d.).
>
> **Lessons for Session 1 concepts.**
>
> - *Defence in depth*: separation between business IT and operational technology limited the damage.
> - *Corrective controls*: tested offline backups and rebuild procedures decide how fast you recover from a wiper.
> - *Least privilege and accounting*: wipers often spread using privileged accounts; limiting admin rights and logging their use slows attackers and supports investigation.
> - *Timing*: the attack was launched during Ramadan, when many employees were on holiday leave (Control Engineering, 2021). Holiday on-call plans and monitoring coverage matter.
>
> **Discussion.** Which control *type* would have reduced the impact most: preventive, detective or corrective? Justify your answer.

## 13. Common mistakes

- **Confusing integrity with confidentiality.** Encryption mainly protects confidentiality; hashing and signatures protect integrity.
- **Thinking authentication and authorisation are the same.** Logging in (authentication) does not mean you may access everything (authorisation).
- **Classifying by appearance, not purpose.** A sign can be directive ("Wear your badge") or deterrent ("Trespassers will be prosecuted"); read the scenario.
- **Treating "compensating" as "any extra control".** A compensating control replaces a required control that cannot be implemented.
- **Believing zero trust means "trust no one, block everything".** It means *verify explicitly* each time, using context, and grant least privilege.
- **Skipping the backout plan.** Every change needs a tested way to undo it. In the lab, the snapshot is your backout plan.
- **Practising on systems you do not own.** It is illegal in the UAE and almost everywhere else. Use your lab.

## 14. Key terms

| Term | Definition |
| --- | --- |
| Accounting | Recording user and system activity (for example, in logs) so actions can be traced |
| Authentication | Proving a claimed identity |
| Authorisation | Deciding what an authenticated subject may do |
| Availability | Timely and reliable access to information and systems |
| Backout plan | Steps to reverse a change if it fails |
| Compensating control | Alternative control used when the preferred control is not feasible |
| Confidentiality | Preventing unauthorised disclosure of information |
| Defence in depth | Multiple independent layers of security controls |
| Gap analysis | Comparison of current state against a target state to find missing controls |
| Honeytoken | Fake data or credential that triggers an alert when used |
| Integrity | Preventing unauthorised or accidental modification of information |
| Least privilege | Granting only the minimum access needed, for the minimum time |
| NICE Framework | NIST framework describing cybersecurity work using TKS statements and work roles |
| Non-repudiation | Assurance that someone cannot credibly deny an action they performed |
| Policy Enforcement Point (PEP) | Zero trust component that allows, monitors and ends connections |
| Policy Engine (PE) | Zero trust component that decides whether access is granted |
| Snapshot | Saved point-in-time state of a virtual machine that can be restored |
| Zero trust | Security model that removes implicit trust based on network location |

## 15. Summary

- Security protects the information and systems organisations depend on; attacks are frequent, costly and, in the UAE, unauthorised access is a crime.
- The CIA triad (confidentiality, integrity, availability) plus non-repudiation describe *what* we protect.
- AAA (authentication, authorisation, accounting) describes *how* access is controlled and traced.
- Controls are classified by **category** (technical, managerial, operational, physical) and **type** (preventive, deterrent, detective, corrective, compensating, directive).
- Defence in depth layers controls; least privilege limits damage; zero trust verifies every request using a policy engine, policy administrator and policy enforcement point.
- Gap analysis shows what is missing; change management stops changes from creating new risk.
- The NICE Framework maps cybersecurity work to categories, work roles and TKS statements, helping you plan your career.

## References

CISA. (n.d.). *K0832: Knowledge of cyberattack characteristics*. NICE Framework, National Initiative for Cybersecurity Careers and Studies. https://niccs.cisa.gov/tools/nice-framework/knowledge/k0832

CompTIA. (2023). *CompTIA Security+ SY0-701 certification exam objectives* (Version 5.0). https://www.comptia.org/certifications/security

Control Engineering. (2021, December 13). *Throwback attack: Hackers take advantage of the holidays to hit oil giant Saudi Aramco*. https://www.controleng.com/throwback-attack-hackers-take-advantage-of-the-holidays-to-hit-oil-giant-saudi-aramco/

Dark Reading. (2012, August 27). *30,000 machines infected in targeted attack on Saudi Aramco*. https://www.darkreading.com/cyberattacks-data-breaches/30-000-machines-infected-in-targeted-attack-on-saudi-aramco

Federal Bureau of Investigation Internet Crime Complaint Center. (2026). *Internet crime report 2025*. https://www.ic3.gov/AnnualReport/Reports/2025\_IC3Report.pdf

ISC2. (2025, December 4). *2025 ISC2 cybersecurity workforce study*. https://www.isc2.org/insights/2025/12/2025-isc2-cybersecurity-workforce-study

Joint Task Force. (2020). *Security and privacy controls for information systems and organizations* (NIST Special Publication 800-53 Rev. 5, updated). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-53r5

MITRE. (n.d.). *Shamoon (S0140)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/software/S0140/

NATO Cooperative Cyber Defence Centre of Excellence. (n.d.). *Shamoon (2012)*. International cyber law: Interactive toolkit. Retrieved October 10, 2026, from https://cyberlaw.ccdcoe.org/wiki/Shamoon\_(2012)

National Institute of Standards and Technology. (2004). *Standards for security categorization of federal information and information systems* (FIPS PUB 199). https://doi.org/10.6028/NIST.FIPS.199

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

National Institute of Standards and Technology. (2026, April 28). *NICE releases NICE Framework Components v2.2.0*. https://www.nist.gov/news-events/news/2026/04/nice-releases-nice-framework-components-v220

Nieles, M., Dempsey, K., & Pillitteri, V. Y. (2017). *An introduction to information security* (NIST Special Publication 800-12 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-12r1

Petersen, R., Santos, D., Wetzel, K., Smith, M., & Witte, G. (2020). *Workforce framework for cybersecurity (NICE Framework)* (NIST Special Publication 800-181 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-181r1

Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020). *Zero trust architecture* (NIST Special Publication 800-207). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207

UAE Government. (2021). *Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes*. The Official Portal of the UAE Government. https://u.ae/en/information-and-services/justice-safety-and-the-law/cyber-safety-and-digital-security/law-on-combatting-rumours-and-cybercrimes

# Session 02 notes

## Overview

Session 2 moves from "what we protect" to "who attacks and how". Learners compare the main threat actors and what drives them, map the attack surfaces and threat vectors they use, and study social-engineering techniques in detail: phishing, vishing, smishing, business email compromise (BEC), pretexting, watering-hole attacks and typosquatting. The session then covers the main malware families and the indicators that suggest malicious activity, and introduces MITRE ATT&CK as a shared language for describing attacker behaviour. A UAE case study on a BEC network arrested in Dubai links the theory to the region. In the lab, learners safely analyse a supplied phishing email: they read the authentication results (SPF, DKIM, DMARC), extract indicators of compromise (IOCs), check hashes without uploading files, and write a short report.

- **SY0-701 objectives covered:** 2.1 Compare and contrast common threat actors and motivations; 2.2 Explain common threat vectors and attack surfaces; 2.4 Given a scenario, analyze indicators of malicious activity (malware and indicators) (CompTIA, 2023).
- **NICE work roles introduced:** PD-WRL-001 Defensive Cybersecurity; PD-WRL-003 Incident Response; PD-WRL-006 Threat Analysis (introductory). Related knowledge statements: K0832 "Knowledge of cyberattack characteristics" and K0833 "Knowledge of cyberattack actor characteristics" (CISA, n.d.-a, n.d.-b).
- **Course learning outcomes (CLOs):** CLO2 (identify threat actors, attack vectors, social-engineering techniques and malware types, and recommend mitigations).

## Learning objectives

By the end of this session, learners will be able to:

1. **2.1 Compare** threat actors (nation-state, organised crime, hacktivist, insider, unskilled attacker, shadow IT) by attributes and motivation.
2. **2.2 Identify** attack surfaces and threat vectors, including message-based, file-based, voice, removable media, supply chain and unsecure network vectors.
3. **2.3 Recognise** social-engineering techniques (phishing, vishing, smishing, BEC, pretexting, watering hole, typosquatting, brand impersonation) and recommend a mitigation for each.
4. **2.4 Distinguish** common malware types and the indicators of malicious activity they produce.
5. **2.5 Map** an observed attack step to a MITRE ATT&CK tactic and technique.
6. **2.6 Analyse** a suspicious email's headers and content to extract IOCs and write a triage report.

## 1. Threats, vulnerabilities and risk

Before looking at attackers, fix three words that are often confused:

| Term | Meaning | Example |
| --- | --- | --- |
| **Threat** | Anything that could cause harm by exploiting a weakness | A criminal group sending fake invoices |
| **Vulnerability** | A weakness that a threat could exploit | Finance staff who never verify bank-detail changes by phone |
| **Risk** | The likelihood that a threat exploits a vulnerability, combined with the impact | High: frequent attacks and a large payment value at stake |

A **threat actor** is the person or group behind a threat. A **threat vector** (or attack vector) is the path the actor uses to reach the target, such as email or a USB stick. The **attack surface** is the sum of all points where an attacker could try to get in. Reducing the attack surface (for example, closing unused ports, removing old accounts, training staff) is one of the most effective defensive actions.

## 2. Threat actors and their attributes

SY0-701 asks you to compare actors on three attributes: **internal or external**, **resources and funding**, and **level of sophistication** (CompTIA, 2023).

| Actor | Internal/External | Resources | Sophistication | Typical motivations |
| --- | --- | --- | --- | --- |
| **Nation-state** (including advanced persistent threats, APTs) | External | Very high (government budgets) | Very high; custom malware, zero-days | Espionage, war, service disruption, political goals |
| **Organised crime** | External | High; run like a business | Medium to high | Financial gain (ransomware, BEC, fraud), blackmail |
| **Hacktivist** | External | Low to medium | Low to medium | Philosophical or political beliefs; disruption; defacement; leaks |
| **Insider threat** | Internal | Has legitimate access | Varies | Revenge, financial gain, ideology; or simple carelessness |
| **Unskilled attacker** (formerly "script kiddie") | External | Low | Low; uses ready-made tools | Curiosity, status, disruption/chaos |
| **Shadow IT** | Internal | Business budget | Usually low security awareness | Not malicious: staff use unapproved apps or cloud services to "get work done", creating unmanaged risk |

Key points:

- **Nation-state actors** are patient. An APT may stay hidden in a network for months, collecting data. Groups targeting the Gulf region's energy, government and telecommunications sectors have been documented for over a decade (see Shamoon in Session 1).
- **Organised crime** is the actor most organisations will actually meet. Ransomware-as-a-Service (RaaS) lets developers rent their malware to "affiliates" who carry out attacks and share the profit.
- **Insiders** are dangerous because they bypass perimeter controls. An insider may be **malicious** (deliberately stealing data) or **unintentional** (emailing a spreadsheet to the wrong person).
- **Shadow IT** is listed as a threat actor because unknown systems cannot be patched, monitored or backed up.

**Motivations** listed in SY0-701 include data exfiltration, espionage, service disruption, blackmail, financial gain, philosophical/political beliefs, ethics (for example, "ethical" hackers who still act without permission), revenge, disruption/chaos and war (CompTIA, 2023). Understanding motivation helps you predict behaviour: a financially motivated group wants money quickly; an espionage group wants to stay hidden.

## 3. Attack surfaces and threat vectors

SY0-701 objective 2.2 groups vectors as follows (CompTIA, 2023):

| Vector group | Examples | Typical mitigation |
| --- | --- | --- |
| **Message-based** | Email, Short Message Service (SMS), instant messaging (WhatsApp, Teams) | Email filtering, link rewriting, user awareness, reporting button |
| **Image-based** | Malicious QR codes, images with embedded scripts | Awareness ("quishing"), mobile security tools |
| **File-based** | Malicious Office documents, PDFs, HTML attachments, archives | Attachment sandboxing, macro blocking, application allow lists |
| **Voice call** | Fake bank or IT support calls | Call-back verification procedures |
| **Removable devices** | USB drives left in car parks | Disable autorun, block unknown USB storage |
| **Vulnerable software** | Unpatched apps; client-based (agent installed) vs agentless scanning | Patch management, vulnerability scanning |
| **Unsupported systems and applications** | End-of-life operating systems | Upgrade, isolate (compensating control) |
| **Unsecure networks** | Open Wi-Fi, weak wired port security, Bluetooth | WPA3, network access control, disable unused ports |
| **Open service ports** | Internet-exposed Remote Desktop Protocol (RDP) | Close or restrict ports, VPN with MFA |
| **Default credentials** | Routers or cameras with "admin/admin" | Change defaults at installation |
| **Supply chain** | Managed service providers (MSPs), vendors, suppliers | Third-party risk management, least privilege for vendor access |

**Supply chain** risk deserves special attention: a supplier, managed service provider or software vendor with access to your systems is part of your attack surface. The 2026 Verizon Data Breach Investigations Report (DBIR) found that 31% of breaches now start with the exploitation of software vulnerabilities, ahead of stolen credentials as the most common way in (Verizon, 2026). The same report stresses that the most frequent causes of breaches still heavily involve the human element (social engineering, phishing and stolen credentials), which is why social engineering gets so much attention.

## 4. Social engineering: how it works

**Social engineering** manipulates people into doing something that helps the attacker: clicking a link, revealing a password, or sending money. It works because it targets human tendencies rather than technical flaws. Common psychological levers are:

- **Authority:** "This is the CEO."
- **Urgency:** "Pay before 5 PM or a penalty applies."
- **Scarcity/fear:** "Your account will be closed."
- **Familiarity/trust:** using a known supplier's name or a colleague's compromised mailbox.
- **Social proof and helpfulness:** "Your colleague already approved this; I just need your part."

The UAE Cyber Security Council stated in April 2026 that more than 75% of cyber breaches begin with phishing emails or fraudulent messages, and listed red flags such as pressure to act immediately and requests for advance payment (Gulf Today, 2026). Treat such single-figure headlines with care (methods differ between reports), but the message is consistent across sources: people are the most targeted entry point.

## 5. Social-engineering techniques

| Technique | Description | Red flags | Mitigation |
| --- | --- | --- | --- |
| **Phishing** | Fraudulent email that tricks users into clicking, opening or revealing data | Unexpected request, mismatched sender, urgent tone, login page on odd domain | Email filtering, awareness training, MFA, "Report phishing" button |
| **Spear phishing** | Phishing targeted at a specific person or team using researched details | Mentions real projects or names | Same, plus reduced public exposure of staff details |
| **Whaling** | Spear phishing aimed at senior executives | "Board", "legal", "confidential acquisition" themes | Executive awareness, strict payment controls |
| **Vishing** | Voice phishing by phone call, sometimes with AI-cloned voices | Caller pressures you, refuses call-back | Call back on a known number; never share one-time passwords (OTPs) |
| **Smishing** | SMS phishing | Delivery fee, traffic fine or bank alert with a link | Do not click; use official app or website |
| **Business email compromise (BEC)** | Attacker uses a compromised or spoofed business email to redirect payments or obtain data | "Our bank details have changed", "Keep this confidential" | Out-of-band verification of payment changes, dual approval, DMARC, MFA |
| **Pretexting** | Attacker invents a believable scenario (pretext) to obtain information | "I'm from IT, auditing your mailbox" | Verify identity through a separate channel |
| **Impersonation / brand impersonation** | Pretending to be a trusted person or brand (bank, courier, Microsoft) | Logos and wording copied, sender domain wrong | Check the actual domain, use bookmarks |
| **Watering hole** | Attacker compromises a website the target group often visits | Legitimate site suddenly serving downloads | Patching, browser isolation, web filtering |
| **Typosquatting** | Registering look-alike domains (e.g. `rnicrosoft.example`, `gulf-freight-logistlcs`) | One letter different, extra hyphen | Domain monitoring, careful reading, link previews |
| **Misinformation / disinformation** | False information spread unintentionally (mis-) or deliberately (dis-) | Viral claims without sources | Verify with official sources |

**BEC deserves special attention.** The FBI IC3 received 24,768 BEC complaints in 2025, with adjusted losses of USD 3,046,598,558, making BEC the second-costliest crime type it tracks after investment fraud (Federal Bureau of Investigation Internet Crime Complaint Center \[FBI IC3\], 2026). BEC often involves **no malware at all**: just convincing emails, which is why technical controls alone are not enough. The strongest control is a **process control**: any change to supplier bank details must be verified by calling the supplier on a phone number already on file (not one from the email), and large payments need two approvers.

## 6. Email authentication: SPF, DKIM and DMARC

Email was designed without built-in sender verification, so it is easy to forge the "From" address. Three standards help receiving servers judge whether a message really comes from the domain it claims:

| Standard | What it checks | Where it lives | Result in headers |
| --- | --- | --- | --- |
| **SPF** (Sender Policy Framework) | Is the sending server's IP address authorised to send mail for the envelope sender (Return-Path) domain? | DNS TXT record of the sending domain | `spf=pass`, `fail`, `softfail`, `neutral`, `none` |
| **DKIM** (DomainKeys Identified Mail) | Was the message signed with the domain's private key and is it unaltered? | Public key in DNS; signature in a `DKIM-Signature` header | `dkim=pass`, `fail`, `none` |
| **DMARC** (Domain-based Message Authentication, Reporting and Conformance) | Did SPF or DKIM pass **and align** with the visible From domain? What should the receiver do if not? | DNS TXT record at `_dmarc.<domain>` | `dmarc=pass` or `fail`, with policy `p=none`, `quarantine` or `reject` |

Sources: Kitterman (2014) for SPF; Crocker et al. (2011) for DKIM; Herr and Levine (2026) for DMARC. In May 2026 the Internet Engineering Task Force (IETF) published Request for Comments (RFC) 9989, which makes DMARC a Proposed Standard and obsoletes the earlier informational RFC 7489 (and RFC 9091) (Herr & Levine, 2026). Existing records starting `v=DMARC1` still work; the old `pct` tag has been removed, so do not rely on it in new records.

The receiving server records its checks in an **Authentication-Results** header (Kucherawy, 2019). Analysts read this header first. A typical failing result looks like:

```text
Authentication-Results: mx1.example;
    spf=fail smtp.mailfrom=billing@lookalike.example;
    dkim=none (message not signed);
    dmarc=fail (p=reject) header.from=realcompany.example
```

**Important limits.**

- A message can **pass** SPF, DKIM and DMARC and still be malicious if it comes from a typosquatted domain the attacker owns or from a genuinely compromised mailbox. Authentication proves *which domain* sent the email, not that the sender is honest.
- Only trust Authentication-Results headers added by **your own** mail server; attackers can insert fake ones lower in the message.

## 7. Reading email headers

Headers are read **bottom-up** for the path: each mail server adds a `Received:` line at the **top**, so the lowest `Received:` line is closest to the original sender.

| Header | What to look for |
| --- | --- |
| `From:` | Display name vs actual address. Display names are free text and easily faked. |
| `Reply-To:` | If different from From (especially a free webmail address), replies go to the attacker. Classic BEC sign. |
| `Return-Path:` | Envelope sender used for SPF. A look-alike domain here is suspicious. |
| `Received:` | Hops and IP addresses; the first external hop shows the sending server. |
| `Authentication-Results:` | SPF, DKIM, DMARC verdicts from your server. |
| `Message-ID:` | Domain inside often reveals the real sending system. |
| `Date:` | Odd times (e.g. 06:12 local time) may suggest a different time zone. |

## 8. Malware types

**Malware** is malicious software. SY0-701 objective 2.4 lists the following (CompTIA, 2023):

| Type | How it behaves | Typical indicators |
| --- | --- | --- |
| **Virus** | Attaches to a host file and spreads when that file runs | Modified executables, antivirus alerts |
| **Worm** | Self-replicates across networks without user action, usually by exploiting vulnerabilities | Sudden network scanning traffic, many hosts infected quickly |
| **Trojan** | Disguised as legitimate software; often installs a backdoor or remote access trojan (RAT) | Unknown outbound connections, new services |
| **Ransomware** | Encrypts (and often steals) data, then demands payment | Mass file renaming, ransom notes, high disk activity, deleted shadow copies |
| **Spyware** | Secretly collects information about the user | Unexpected data uploads, browser changes |
| **Keylogger** | Records keystrokes to capture passwords and messages | Unknown drivers or processes; credential misuse later |
| **Logic bomb** | Code that runs when a condition is met (date, event, account deleted) | Damage triggered at a specific time; often inserted by insiders |
| **Rootkit** | Hides itself and other malware deep in the operating system, often with administrator/kernel privileges | Security tools disabled, missing logs, discrepancies between tools |
| **Bloatware** | Unwanted pre-installed software that wastes resources and may add vulnerabilities | Performance drop, unnecessary services |

**Ransomware in the UAE.** A Sophos survey of 48 UAE organisations hit by ransomware (fieldwork January to March 2026) found the most common technical root causes were phishing (33%) and malicious email (29%), with exploited vulnerabilities at 19%; data was encrypted in 38% of attacks, and the mean recovery cost excluding ransoms was USD 665,208 (Sophos, 2026). The sample is small, so treat the percentages as indicative, but they show again that email is a primary entry point. The FBI IC3 received more than 3,600 ransomware complaints in 2025 (FBI IC3, 2026).

**Modern ransomware uses "double extortion"**: attackers steal data *before* encrypting it, then threaten to publish it if the victim refuses to pay. Backups restore availability but cannot undo the confidentiality breach.

## 9. Other attack indicators

SY0-701 also lists **indicators of malicious activity** that analysts look for (CompTIA, 2023):

| Indicator | What it might mean |
| --- | --- |
| **Account lockouts** | Password guessing (brute force or password spraying) |
| **Concurrent session usage** | Same account logged in from two places at once: stolen credentials |
| **Blocked content** | Security tools stopping repeated malicious downloads or connections |
| **Impossible travel** | Logins from Abu Dhabi and London 20 minutes apart |
| **Resource consumption** | High CPU, disk or bandwidth: crypto-mining, ransomware encryption, data exfiltration |
| **Resource inaccessibility** | Files or services suddenly unavailable: ransomware, DoS |
| **Out-of-cycle logging** | Log entries at unusual times, e.g. admin activity at 03:00 |
| **Missing logs** | Gaps in logs: an attacker covering tracks |
| **Published/documented indicators** | Matches against threat intelligence feeds (known bad IPs, hashes, domains) |

**Indicators of compromise (IOCs)** are specific artefacts that suggest an intrusion: IP addresses, domain names, URLs, file hashes, email addresses, registry keys. They are easy to share and block, but attackers can change them cheaply. Behaviours (how attackers operate) are harder for attackers to change, which is why frameworks like MITRE ATT&CK focus on behaviour.

## 10. MITRE ATT&CK

MITRE ATT&CK (Adversarial Tactics, Techniques and Common Knowledge) is a free, globally used knowledge base of attacker behaviour based on real-world observations (MITRE, n.d.-a). It is organised as:

- **Tactics**: the attacker's goal at a stage ("why"), e.g. Initial Access.
- **Techniques and sub-techniques**: how the goal is achieved ("how"), e.g. T1566 Phishing → T1566.001 Spearphishing Attachment.
- **Procedures**: specific examples of how a group used a technique.
- **Groups, software, campaigns, mitigations and detection strategies.**

ATT&CK version 19, released 28 April 2026 (current point release v19.2), has **15 Enterprise tactics**. A notable change in v19 was splitting the old Defense Evasion tactic into **Stealth** (TA0005) and **Defense Impairment** (TA0112) (MITRE, 2026). If you use older study materials, you will see 14 tactics with Defense Evasion; both describe the same behaviours, organised differently.

| # | Tactic (ID) | Attacker goal |
| --- | --- | --- |
| 1 | Reconnaissance (TA0043) | Gather information to plan the attack |
| 2 | Resource Development (TA0042) | Set up infrastructure: domains, accounts, tools |
| 3 | Initial Access (TA0001) | Get into the network |
| 4 | Execution (TA0002) | Run malicious code |
| 5 | Persistence (TA0003) | Keep access across reboots and password changes |
| 6 | Privilege Escalation (TA0004) | Gain higher permissions |
| 7 | Stealth (TA0005) | Avoid being noticed |
| 8 | Defense Impairment (TA0112) | Disable or weaken security tools |
| 9 | Credential Access (TA0006) | Steal account names and passwords |
| 10 | Discovery (TA0007) | Learn about the environment |
| 11 | Lateral Movement (TA0008) | Move to other systems |
| 12 | Collection (TA0009) | Gather data of interest |
| 13 | Command and Control (TA0011) | Communicate with compromised systems |
| 14 | Exfiltration (TA0010) | Steal data out of the network |
| 15 | Impact (TA0040) | Manipulate, interrupt or destroy systems and data |

**Worked example: mapping a BEC-with-phishing attack.**

| Step observed | Tactic | Technique |
| --- | --- | --- |
| Attacker registers `gulf-freight-logistlcs.example` | Resource Development | T1583.001 Acquire Infrastructure: Domains |
| Email with fake login page link sent to finance | Initial Access | T1566.002 Phishing: Spearphishing Link |
| User opens HTML attachment | Execution | T1204.002 User Execution: Malicious File |
| Email pretends to be the real supplier | Stealth | T1684.001 Social Engineering: Impersonation |
| Victim pays the fraudulent bank account | Impact | T1657 Financial Theft |

(Technique pages: MITRE, n.d.-b, n.d.-c, n.d.-d, n.d.-e, n.d.-f.) You do not need to memorise technique IDs for Security+, but you should be able to name the tactic for a described action.

## 11. Defending against social engineering and malware

Combine controls from all categories (defence in depth, Session 1):

- **Technical:** email filtering with attachment sandboxing; DMARC at `p=reject` for your own domains; MFA (preferably phishing-resistant, Session 4); endpoint detection and response (EDR); blocking macros from the internet; DNS filtering.
- **Managerial:** payment verification policy; acceptable use policy; supplier onboarding rules.
- **Operational:** awareness training with realistic simulations; a clear, blame-free reporting process; call-back procedures.
- **Physical:** clean-desk policy; USB port controls; visitor escorts (against impersonation in person).

The most valuable employee behaviour is **reporting quickly**. One report in the first minutes lets the Security Operations Centre (SOC) block a link for everyone.

> ### Real-world case: Operation "Fox Hunt 2" — BEC network arrested in Dubai (2020)
>
> **What happened.** On 25 June 2020, Dubai Police announced "Fox Hunt 2", synchronised raids by six special weapons and tactics (SWAT) teams that arrested 12 suspected international cybercriminals, including a suspect known online as "Ray Hushpuppi". Police said the gang was behind frauds worth about AED 1.6 billion (USD 435 million) committed against victims outside the UAE, and seized more than AED 150 million in cash, 13 luxury cars, 21 computers, 47 smartphones, 15 memory sticks and five hard disks holding 119,580 fraud files, along with the addresses of 1,926 victims (Khaleej Times, 2020). U.S. court records identify Hushpuppi as Ramon Olorunwa Abbas (U.S. Attorney's Office, Central District of California, 2022).
>
> **The schemes.** Abbas was handed over to the United States, pleaded guilty to conspiracy to engage in money laundering and, in November 2022, was sentenced to 135 months in federal prison and ordered to pay USD 1,732,841 in restitution. Court records describe a BEC scheme that tricked a New York law firm into wiring about USD 922,857 to a fraudster-controlled account, and a pretexting scheme in which a businessperson in Qatar, seeking a USD 15 million loan to build a school, was pressured into paying "fees" and "taxes" (U.S. Attorney's Office, Central District of California, 2022).
>
> **Mapping to this session.**
>
> - *Actor:* organised crime; motivation: financial gain.
> - *Techniques:* BEC, impersonation, pretexting, urgency ("pay the tax to release the loan").
> - *Vector:* message-based (email) and voice.
> - *Why controls failed:* payment instructions were trusted because they *looked* right. Out-of-band verification and dual approval would have broken the chain.
>
> **Regional lesson.** The UAE can be a base for cybercriminals as well as a target, and UAE law enforcement actively investigates and cooperates internationally. For defenders, BEC is a **process** problem as much as a technical one.
>
> **Think about it.** You are the finance manager of a UAE logistics company. Write three rules your team must follow before changing any supplier's bank details.

## 12. Common mistakes

- **Trusting the display name.** "Gulf Freight Logistics – Accounts" can be typed by anyone; check the actual address and domain.
- **Assuming DMARC pass = safe.** Attackers can own a look-alike domain with perfect SPF/DKIM/DMARC.
- **Uploading suspicious files to public scanners.** Files submitted to VirusTotal may be shared with premium customers (VirusTotal, n.d.). Search the **hash** instead; never upload confidential or internal documents.
- **Clicking a link "just to check".** Inspect links as text, defang them, and use safe lookups.
- **Confusing worms and viruses.** Worms spread on their own over networks; viruses need a host file to be run.
- **Thinking insiders are always malicious.** Many insider incidents are accidents; awareness and data loss prevention help.
- **Reading Received headers top-down.** The original sender is at the **bottom**.
- **Blaming the user who clicked.** Blame stops reporting. Thank reporters and fix processes.

## 13. Key terms

| Term | Definition |
| --- | --- |
| Advanced persistent threat (APT) | Skilled, well-resourced actor (often nation-state) that keeps long-term hidden access |
| Attack surface | All points where an attacker could try to enter or extract data |
| Business email compromise (BEC) | Fraud using a compromised or spoofed business email to redirect payments or obtain data |
| Defang | Modify an IOC so it cannot be clicked, e.g. `hxxp://bad[.]example` |
| DKIM | Email standard that signs messages with a domain's private key |
| DMARC | Email policy standard that checks SPF/DKIM alignment with the From domain and tells receivers how to handle failures |
| Double extortion | Ransomware tactic of stealing data before encrypting it |
| Indicator of compromise (IOC) | Artefact (IP, domain, hash, URL) suggesting an intrusion |
| Insider threat | Threat from someone with legitimate access, malicious or accidental |
| MITRE ATT&CK | Knowledge base of attacker tactics and techniques |
| Pretexting | Creating a fabricated scenario to obtain information or action |
| Rootkit | Malware that hides itself and others, often with kernel-level privilege |
| Shadow IT | Technology used without IT approval |
| Smishing / vishing | Phishing by SMS / by voice call |
| SPF | Email standard listing which servers may send mail for a domain |
| Threat vector | The path used to reach a target |
| Typosquatting | Registering look-alike domains to deceive users |
| Watering hole | Compromising a website frequented by the target group |

## 14. Summary

- Threat actors differ in location (internal/external), resources, sophistication and motivation; organised crime and insiders are the most common for typical organisations.
- Attack surfaces include message, file, voice, removable media, software, network and supply chain vectors; reduce them wherever possible.
- Social engineering exploits authority, urgency and trust; BEC causes billions in losses and is best stopped by verification processes.
- SPF, DKIM and DMARC show whether an email genuinely comes from a domain, but not whether the sender is honest.
- Know the malware types and the indicators they produce, from mass file renaming (ransomware) to missing logs (rootkits).
- MITRE ATT&CK (v19, 15 Enterprise tactics) gives a shared language for attacker behaviour.

## References

CISA. (n.d.-a). *K0832: Knowledge of cyberattack characteristics*. NICE Framework, National Initiative for Cybersecurity Careers and Studies. https://niccs.cisa.gov/tools/nice-framework/knowledge/k0832

CISA. (n.d.-b). *K0833: Knowledge of cyberattack actor characteristics*. NICE Framework, National Initiative for Cybersecurity Careers and Studies. https://niccs.cisa.gov/tools/nice-framework/knowledge/k0833

CompTIA. (2023). *CompTIA Security+ SY0-701 certification exam objectives* (Version 5.0). https://www.comptia.org/certifications/security

Crocker, D., Hansen, T., & Kucherawy, M. (Eds.). (2011). *DomainKeys Identified Mail (DKIM) signatures* (RFC 6376). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc6376

Federal Bureau of Investigation Internet Crime Complaint Center. (2026). *Internet crime report 2025*. https://www.ic3.gov/AnnualReport/Reports/2025\_IC3Report.pdf

Gulf Today. (2026, April 5). *UAE Cyber Security Council: 75% of cyber attacks start with phishing emails*. https://www.gulftoday.ae/business/2026/04/05/uae-cyber-security-council-75-of-cyber-attacks-start-with-phishing-emails

Herr, T., & Levine, J. (Eds.). (2026). *Domain-based Message Authentication, Reporting, and Conformance (DMARC)* (RFC 9989). Internet Engineering Task Force. https://www.rfc-editor.org/info/rfc9989

Khaleej Times. (2020, June 26). *Video: Dubai Police bust Dh1.6b online fraud plan, arrest "Hushpuppi" among 12 cybercriminals*. https://www.khaleejtimes.com/uae/crime/video-dubai-police-bust-dh1-6b-online-fraud-plan-arrest-hushpuppi-among-12-cybercriminals

Kitterman, S. (2014). *Sender Policy Framework (SPF) for authorizing use of domains in email, version 1* (RFC 7208). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc7208

Kucherawy, M. (2019). *Message header field for indicating message authentication status* (RFC 8601). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc8601

MITRE. (2026, April 28). *Updates – April 2026 (ATT&CK v19)*. https://attack.mitre.org/resources/updates/updates-april-2026/

MITRE. (n.d.-a). *MITRE ATT&CK: Enterprise tactics*. Retrieved October 10, 2026, from https://attack.mitre.org/tactics/enterprise/

MITRE. (n.d.-b). *Phishing (T1566)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1566/

MITRE. (n.d.-c). *User execution (T1204)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1204/

MITRE. (n.d.-d). *Social engineering: Impersonation (T1684.001)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1684/001/

MITRE. (n.d.-e). *Financial theft (T1657)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1657/

MITRE. (n.d.-f). *Acquire infrastructure: Domains (T1583.001)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1583/001/

Sophos. (2026). *The state of ransomware in the United Arab Emirates 2026*. https://assets.sophos.com/X24WTUEQ/at/xm6cjn9k3rsbbvgmr6cxsrm4/sophos-state-of-ransomware-in-united-arab-emirates-2026.pdf

U.S. Attorney's Office, Central District of California. (2022, November 7). *Nigerian man sentenced to over 11 years in federal prison for conspiring to launder tens of millions of dollars from scams* \[Press release\]. U.S. Department of Justice. https://www.justice.gov/usao-cdca/pr/nigerian-man-sentenced-over-11-years-federal-prison-conspiring-launder-tens-millions

Verizon. (2026). *2026 data breach investigations report*. https://www.verizon.com/business/resources/reports/dbir/

VirusTotal. (n.d.). *How it works*. VirusTotal documentation. Retrieved October 10, 2026, from https://docs.virustotal.com/docs/how-it-works

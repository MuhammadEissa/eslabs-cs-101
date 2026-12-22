# Session 09 notes

## Overview

This session teaches learners what happens after a security alert turns out to be real. It covers the incident response (IR) lifecycle used by CompTIA, the newer NIST SP 800-61 Rev. 3 model built on the NIST Cybersecurity Framework (CSF) 2.0, playbooks, threat hunting, root cause analysis, the basics of digital forensics (order of volatility, legal hold, chain of custody, acquisition, preservation, e-discovery), and how incident response connects to business continuity and disaster recovery (BC/DR). Learners finish with a ransomware tabletop exercise set in a fictional UAE company, where they build an incident timeline, fill in a chain-of-custody form and hash evidence files.

- **SY0-701 objectives covered:** 4.8 (Explain appropriate incident response activities), 4.9 (Given a scenario, use data sources to support an investigation), 3.4 (Explain the importance of resilience and recovery in security architecture); BIA metrics (RTO, RPO, MTTR, MTBF) are listed under 5.2 and are previewed here.
- **NICE work roles (introductory):** PD-WRL-003 Incident Response; PD-WRL-002 Digital Forensics; PD-WRL-001 Defensive Cybersecurity; PD-WRL-006 Threat Analysis (Petersen et al., 2020; NICE Framework Components v2.2.0, NIST, 2026).
- **Course learning outcomes:** CLO6 (primary), CLO5 (supporting).

## Learning objectives

By the end of this session, learners will be able to:

- **9.1** **Sequence** the seven phases of the CompTIA incident response process and **compare** them with the NIST SP 800-61 Rev. 3 model based on the CSF 2.0 Functions.
- **9.2** **Select** appropriate containment, eradication and recovery actions for a given incident scenario, including ransomware.
- **9.3** **Explain** threat hunting, root cause analysis and the role of playbooks and tabletop exercises in improving response.
- **9.4** **Apply** digital forensics principles (order of volatility, chain of custody, legal hold, hashing for integrity) to collect and preserve evidence.
- **9.5** **Relate** incident response to business continuity and disaster recovery using RTO, RPO and the business impact analysis.
- **9.6** **Construct** an incident timeline and chain-of-custody record during a simulated incident.

## 9.1 What is a security incident?

An **event** is any observable occurrence in a system or network: a user logs in, a file is saved, a firewall drops a packet. An **alert** is an event that a tool has flagged as potentially important. A **security incident** is an occurrence that actually or imminently jeopardises the confidentiality, integrity or availability (CIA) of information or a system, or that breaks security policy (Nelson et al., 2025). Most events are not incidents, and many alerts turn out to be false positives. Part of the responder's job is to decide which is which.

Examples of incidents:

- Ransomware encrypts file servers.
- An attacker logs in with a stolen password and downloads customer data.
- An employee emails a spreadsheet of patient records to a personal address.
- A distributed denial-of-service (DDoS) attack takes the public website offline.

Not every incident is a **breach**. A breach usually means that protected data (for example personal data) was accessed or disclosed without authorisation. A breach can trigger legal notification duties, which Session 10 covers under the UAE Personal Data Protection Law (PDPL). Because of those legal consequences, responders should be careful with the word "breach" in writing until legal counsel has confirmed it.

## 9.2 Why incident response must be prepared in advance

Incidents happen under time pressure, with incomplete information, often out of hours. Decisions made in panic tend to destroy evidence, alert the attacker, or restore systems that are still infected. NIST notes that incidents today "occur frequently and cause far more damage" than when the earlier guidance was written, and that recovery "often takes weeks or months" (Nelson et al., 2025). The answer is preparation: an approved IR policy, a plan, a trained team, contact lists, tools, and practised playbooks.

An **incident response plan (IRP)** typically contains:

| Element | What it answers |
| --- | --- |
| Scope and definitions | What counts as an incident? What severity levels exist? |
| Roles and responsibilities | Who leads? Who decides to shut systems down? Who talks to regulators and media? |
| Communication plan | Internal escalation, out-of-band channels, external parties (law enforcement, regulator, insurer, customers) |
| Severity/priority matrix | How quickly must we respond to a "critical" versus a "low" incident? |
| Playbooks | Step-by-step actions for common incident types |
| Evidence handling | How to collect, hash, store and transfer evidence |
| Testing and review | How often the plan is exercised and updated |

The **computer security incident response team (CSIRT)** is the group that executes the plan. In a small organisation it may be two IT staff plus an external retainer; in a bank it may be a dedicated team inside the security operations centre (SOC). Non-technical members matter just as much: legal, human resources (HR), communications, the data protection officer (DPO), and senior management who can authorise business decisions.

## 9.3 The CompTIA incident response process (SY0-701)

The Security+ SY0-701 objectives list seven activities in the incident response process (CompTIA, 2023). Learn them in order; exam questions often ask "what should the analyst do NEXT?"

| # | Phase | Key activities | Typical outputs |
| --- | --- | --- | --- |
| 1 | **Preparation** | Policy, plan, team, training, tools, jump bag, contact lists, logging, baselines, playbooks | Approved IRP, trained staff, ready tools |
| 2 | **Detection** | Monitoring alerts (security information and event management (SIEM), endpoint detection and response (EDR), intrusion detection system (IDS)), user reports, threat intelligence, external notifications | A ticket or case opened |
| 3 | **Analysis** | Validate the alert, determine scope, severity and impact, identify indicators of compromise (IOCs) | Confirmed incident, severity rating, initial scope |
| 4 | **Containment** | Stop the spread: isolate hosts, disable accounts, block IPs/domains, segment networks | Damage limited, evidence preserved |
| 5 | **Eradication** | Remove the cause: delete malware, close the vulnerability, remove persistence, reset credentials | Clean environment |
| 6 | **Recovery** | Restore systems from known-good backups, rebuild, monitor closely, return to normal operations | Services restored and validated |
| 7 | **Lessons learned** | Post-incident review, root cause analysis, update plans, controls and training | Report, action plan |

A few points that learners often miss:

- **Containment comes before eradication.** If you delete malware from one machine while it is still spreading to ten others, you have not solved the problem. First stop the bleeding.
- **Containment has trade-offs.** Pulling the network cable stops the spread but may also stop the business and alert the attacker. Isolation through the endpoint detection and response (EDR) console keeps the machine powered on (preserving memory evidence) while cutting it off from the network.
- **Recovery is not "turn it back on".** It includes validating that restored systems are clean, patched and monitored, because attackers frequently return through the same weakness.
- **Lessons learned is not optional.** It is the phase that makes the next incident smaller.

## 9.4 The NIST SP 800-61 Rev. 3 model and CSF 2.0

For more than a decade, the best-known incident handling guide was NIST SP 800-61 Rev. 2 (2012), with its four-phase lifecycle: Preparation; Detection & Analysis; Containment, Eradication & Recovery; and Post-Incident Activity. In April 2025 NIST published **SP 800-61 Rev. 3**, *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*, which supersedes Rev. 2 (Nelson et al., 2025).

Rev. 3 is written as a **CSF 2.0 Community Profile**. Instead of a separate lifecycle, it shows how incident response fits into all six CSF 2.0 Functions (National Institute of Standards and Technology \[NIST\], 2024):

| CSF 2.0 Function | Role in the Rev. 3 model |
| --- | --- |
| **Govern (GV)** | Preparation: strategy, policy, roles, oversight |
| **Identify (ID)** | Preparation: know your assets and risks (except the Improvement category, see below) |
| **Protect (PR)** | Preparation: safeguards that reduce incidents |
| **Detect (DE)** | Incident response: find and analyse possible incidents |
| **Respond (RS)** | Incident response: manage, analyse, contain, eradicate, communicate |
| **Recover (RC)** | Incident response: restore assets and operations, communicate recovery |
| *Improvement category (ID.IM), part of Identify — not a seventh Function* | Continuous improvement layer: lessons from all six Functions feed back into all of them |

In the Rev. 3 figure, Govern, Identify and Protect sit at the bottom as preparation; Detect, Respond and Recover sit at the top as incident response; and the Identify Improvement category (ID.IM) sits in the middle, connecting everything (Nelson et al., 2025). The message is that incident response is not a separate island but part of everyday cybersecurity risk management. NIST explains the change by noting that the old model assumed incidents were rare and solved within a day or two, which no longer matches reality (Nelson et al., 2025).

**How to use both models:** for the Security+ exam, use the CompTIA seven-phase list. In the workplace, especially when talking to management or auditors who use CSF 2.0, map your activities to the CSF Functions. They are compatible: CompTIA's Preparation maps to Govern/Identify/Protect, Detection and Analysis map mainly to Detect (with incident analysis, RS.AN, continuing under Respond), Containment and Eradication map to Respond, Recovery maps to Recover, and Lessons Learned maps to Improvement.

## 9.5 Detection and analysis: severity and scope

Detection sources include security information and event management (SIEM) alerts, EDR alerts, intrusion detection system (IDS) alerts, data loss prevention (DLP) alerts, users reporting strange behaviour, threat intelligence feeds, and external parties such as a regulator, a partner, or even the attacker's ransom note.

During **analysis** the responder asks:

1. **Is it real?** Rule out false positives by checking the raw logs, not only the alert.
2. **What is affected?** Which hosts, accounts, data and business services?
3. **How did it start?** Identify the initial access vector if possible (phishing, exposed remote desktop, unpatched VPN).
4. **Is it still happening?** Active attacker activity raises severity.
5. **What is the business impact?** Use the asset criticality and data classification from Sessions 6 and 10.

Session 8's data sources come back here (SY0-701 4.9): firewall logs, application logs, endpoint logs, operating system logs, IDS/IPS logs, network logs, metadata (for example email headers), vulnerability scans, automated reports, dashboards and packet captures (CompTIA, 2023). A good analyst correlates several sources. For example, a suspicious login in the virtual private network (VPN) log + a new administrator account in the Windows Security log + a large outbound transfer in the firewall log together tell a much stronger story than any single alert.

A simple **severity matrix** helps teams act consistently:

| Severity | Example | Target initial response |
| --- | --- | --- |
| Critical | Ransomware spreading across servers; confirmed data exfiltration of sensitive data | Immediate, 24/7 |
| High | Compromised privileged account, no confirmed exfiltration yet | Within 1 hour |
| Medium | Malware blocked on a single workstation, contained | Same business day |
| Low | Policy violation with no data impact | Within agreed period |

The times above are an illustration. Each organisation sets its own targets in its IR policy.

## 9.6 Containment, eradication and recovery in practice

**Containment strategies** (choose based on the incident and business impact):

| Strategy | Example | Trade-off |
| --- | --- | --- |
| Isolation | EDR network isolation of an infected laptop | Keeps memory for forensics; user cannot work |
| Segmentation | Block traffic between the infected virtual LAN (VLAN) and the server VLAN | May disrupt legitimate services |
| Account action | Disable a compromised account, revoke sessions and tokens | Legitimate user locked out |
| Blocking | Block command-and-control (C2) domains and IPs at the firewall/DNS | Attacker may switch infrastructure |
| Shutdown | Power off a server | Stops damage but loses volatile evidence (memory) |

**Eradication** removes the attacker's foothold: delete malware and persistence mechanisms (scheduled tasks, services, registry run keys), patch the exploited vulnerability, remove attacker-created accounts, reset passwords, and for serious compromises of identity systems, rotate privileged and service account credentials. Rebuilding from a trusted image is often safer than "cleaning" a heavily compromised machine.

**Recovery** restores from known-good backups, brings systems back in priority order (most critical business service first), validates integrity, and applies heightened monitoring for a period afterwards because re-infection is common.

**Ransomware-specific notes:**

- Never assume the encrypted systems are the only affected systems; modern ransomware operators often steal data first ("double extortion").
- Check backups **before** you need them: are they offline or immutable, and were they also encrypted?
- Payment decisions are business, legal and ethical decisions, not technical ones. Payment does not guarantee recovery or deletion of stolen data. Organisations should involve legal counsel and law enforcement. This course does not state a UAE-specific rule on ransom payments; check current guidance from your sector regulator and legal counsel before advising on payment.

## 9.7 Playbooks and runbooks

A **playbook** is a documented, step-by-step response for a specific incident type, such as phishing, ransomware, lost laptop, or business email compromise (BEC). A **runbook** is usually more technical and narrower, describing exactly how to perform one task (for example, "how to isolate a host in our EDR") and is often automated by security orchestration, automation and response (SOAR) tools (Session 8).

A good playbook includes: trigger conditions, severity criteria, roles, decision points (for example "is customer data involved? if yes, notify DPO"), containment steps, evidence to collect, communication templates, and closure criteria. Playbooks reduce errors and make junior analysts productive quickly, but they must be reviewed after every major incident.

## 9.8 Training and testing: tabletop exercises and simulations

SY0-701 4.8 lists **training** and two **testing** methods, tabletop exercises and simulations (CompTIA, 2023):

| Method | What it is | Cost/effort |
| --- | --- | --- |
| **Tabletop exercise (TTX)** | Discussion-based. Participants sit together and talk through a scenario presented as a series of "injects" (new pieces of information). No systems are touched. | Low |
| **Simulation** | Participants perform actions in a realistic but controlled environment (for example, a phishing simulation or a cyber range). | Medium |
| **Training** | Formal learning for responders and staff on their roles and tools. | Varies |

NIST SP 800-84 describes tabletop exercises as discussion-based sessions where team members meet to discuss their roles and responses to a particular emergency situation, guided by a facilitator (Grance et al., 2006). The U.S. Cybersecurity and Infrastructure Security Agency (CISA) also publishes free tabletop exercise packages that organisations can adapt (Cybersecurity and Infrastructure Security Agency \[CISA\], n.d.). A tabletop reveals gaps cheaply: unclear decision authority, missing phone numbers, unrealistic recovery assumptions. That is exactly what you will practise in Lab 9.

## 9.9 Threat hunting

Traditional detection waits for an alert. **Threat hunting** is proactive: analysts assume an attacker may already be inside and search for evidence that the tools missed. Hunts usually start from a **hypothesis**, for example: "If an attacker used stolen credentials for remote access, we would see logins from unusual countries or at unusual hours for administrative accounts."

Typical hunt inputs:

- Threat intelligence (new IOCs, adversary tactics reported for your sector).
- MITRE ATT&CK techniques (MITRE, n.d.) — for example, hunting for T1053 Scheduled Task/Job persistence.
- Baselines of normal behaviour, so deviations stand out.

A successful hunt either finds an incident (which then enters the IR process) or improves detection by creating a new SIEM rule. Either outcome has value. Threat hunting connects to the NICE work role PD-WRL-006 Threat Analysis.

## 9.10 Root cause analysis

**Root cause analysis (RCA)** asks why the incident was possible, not only what happened. A simple and effective method is the **5 Whys**:

> The file server was encrypted. **Why?** Ransomware ran with domain administrator rights. **Why?** The attacker obtained a domain admin password. **Why?** A domain admin logged in to a compromised workstation, leaving credentials in memory. **Why?** Administrators use their privileged accounts for daily work. **Why?** No privileged access management (PAM) policy or tiered administration was in place.

The root cause here is a process and governance gap (no PAM, Session 4), not "the ransomware". Fixing only the technical symptom (removing the malware) leaves the organisation exposed to the next attacker. RCA findings feed directly into the lessons-learned report and the risk register (Session 10).

## 9.11 Digital forensics fundamentals

**Digital forensics** is the collection, examination, analysis and reporting of digital data in a way that preserves its integrity so that findings can be trusted and, where necessary, presented in legal or disciplinary proceedings (Kent et al., 2006). NIST SP 800-86 describes four basic phases: **collection, examination, analysis, reporting** (Kent et al., 2006). ISO/IEC 27037:2012 provides international guidelines for identifying, collecting, acquiring and preserving digital evidence (International Organization for Standardization \[ISO\], 2012).

The SY0-701 forensic concepts (CompTIA, 2023):

| Concept | Meaning | Practical example |
| --- | --- | --- |
| **Legal hold** | A formal instruction to preserve all data relevant to a legal matter; normal deletion and retention schedules are suspended | Legal tells IT to stop auto-deleting a former employee's mailbox |
| **Chain of custody** | A documented, unbroken record of who collected, handled, transferred and stored each item of evidence, when, and why | Form signed each time a hard disk changes hands |
| **Acquisition** | Collecting evidence in a forensically sound way, ideally creating a bit-for-bit image rather than working on the original | Using a write blocker to image a disk |
| **Reporting** | Documenting methods, findings and conclusions clearly and objectively | Forensic report attached to the incident case |
| **Preservation** | Protecting evidence from change, loss or contamination, including secure storage and hashing | Storing the image on encrypted, access-controlled media with its SHA-256 hash recorded |
| **E-discovery** | The process of identifying, collecting and producing electronically stored information for legal proceedings | Producing all emails matching search terms for a court case |

**Hashing proves integrity.** When you acquire evidence, you compute a cryptographic hash (for example SHA-256, from Session 3) of the original and of your copy. Matching hashes show the copy is identical. Recomputing the hash later proves the evidence has not changed since collection. If the hashes do not match, the evidence's reliability is in doubt.

**Golden rules for first responders:**

1. Do not "look around" on a suspect machine unless instructed; every click changes timestamps.
2. Document everything: time (with time zone), what you saw, what you did, who was present.
3. Photograph screens and physical setups before touching them.
4. Prefer isolation over shutdown when memory evidence may matter.
5. Hand over to trained forensic staff for anything that may go to court.

## 9.12 Order of volatility

Some evidence disappears faster than other evidence. Request for Comments (RFC) 3227 recommends collecting the most volatile evidence first (Brezinski & Killalea, 2002). The order it gives is:

| Order | Evidence source | Why volatile |
| --- | --- | --- |
| 1 | Registers, cache | Changes in nanoseconds |
| 2 | Routing table, Address Resolution Protocol (ARP) cache, process table, kernel statistics, memory (RAM) | Lost at power-off; changes constantly |
| 3 | Temporary file systems | Cleared on reboot |
| 4 | Disk | Persists, but can be overwritten |
| 5 | Remote logging and monitoring data relevant to the system | May roll over based on retention |
| 6 | Physical configuration, network topology | Changes slowly |
| 7 | Archival media (backups) | Most stable |

**Worked example:** A server is suspected of running malware that exists only in memory ("fileless" malware). If an administrator reboots it "to be safe", the RAM contents (running processes, network connections, decrypted keys) are lost forever. The correct sequence is: isolate from the network, capture memory, record running processes and network connections, then image the disk, then collect relevant remote logs.

Also remember **time synchronisation**: forensic timelines combine logs from many systems. If servers use different clocks or time zones (for example Coordinated Universal Time (UTC) versus Gulf Standard Time (GST), UTC+4), the timeline will be misleading. Always record the time zone and normalise times, usually to UTC.

## 9.13 Business continuity and disaster recovery

Incident response deals with the security event. **Business continuity (BC)** keeps critical business functions running during and after a disruption. **Disaster recovery (DR)** restores the IT systems that support those functions. In a major ransomware attack all three run in parallel.

The **business impact analysis (BIA)** identifies critical processes and how long the business can survive without them. Key metrics (Swanson et al., 2010; CompTIA, 2023):

| Term | Meaning | Example (clinic) |
| --- | --- | --- |
| **Recovery time objective (RTO)** | Maximum acceptable time to restore a system after disruption | Appointment system back within 4 hours |
| **Recovery point objective (RPO)** | Maximum acceptable data loss measured in time | No more than 1 hour of records lost, so back up at least hourly |
| **Maximum tolerable downtime (MTD)** | Total time after which the business suffers unacceptable harm | 24 hours without patient records |
| **Mean time to repair (MTTR)** | Average time to fix a failed component | 2 hours |
| **Mean time between failures (MTBF)** | Average operating time between failures | 10,000 hours |

The RTO must be shorter than the MTD. Session 6 covered backup strategies (3-2-1, offline/immutable copies) and site types (hot, warm, cold); in an incident these choices determine how quickly you recover. SY0-701 3.4 also covers **testing** resilience: tabletop exercises, failover tests, simulations and parallel processing (CompTIA, 2023).

## 9.14 Communication and legal considerations

During an incident, assume your normal email or chat platform may be compromised. Use an **out-of-band** channel agreed in advance (for example, a separate messaging group or phone bridge). Keep a **need-to-know** approach: rumours spread fast and may reach the attacker or the media.

Possible external notifications:

- **Regulators**, such as the UAE Data Office for personal data breaches under the PDPL, the Central Bank of the UAE (CBUAE) for licensed financial institutions, or the Department of Health – Abu Dhabi (DoH) for healthcare entities. Exact timelines and channels are covered in Session 10 and must be confirmed with legal counsel.
- **Law enforcement.** In the UAE, cybercrime is addressed by Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes, which took effect on 2 January 2022 (Clyde & Co, 2022).
- **Cyber insurers**, who often require notification within a set time and may appoint their own response firm.
- **Customers and partners**, usually through prepared, legally reviewed statements.

## Case study: Shamoon at Saudi Aramco (2012)

On 15 August 2012, the Shamoon "wiper" malware was unleashed inside Saudi Aramco's network. It erased data on infected hard drives, replacing it with an image of a burning flag, and overwrote files so they could not be recovered. Over 30,000 Aramco computers were affected and had to be replaced. Aramco shut down its internal corporate network, disabling email and internet access, to stop the spread. Oil production and exploration systems were not affected because they ran on isolated networks. A group calling itself the "Cutting Sword of Justice" claimed responsibility; reports note the attack was launched by an insider with privileged access, and attribution has not been officially confirmed. On 29 August 2012, account credentials (including the CEO's) were posted publicly, showing the attackers still had access weeks later. Aramco reported restoring its main internal services by the end of August (CCDCOE, n.d.).

**IR lessons:**

1. Network segmentation between corporate IT and operational technology limited the business impact (Containment by design).
2. A drastic containment action, disconnecting the corporate network, was chosen deliberately despite major business disruption.
3. Eradication was incomplete while credentials were still in attacker hands; credential reset is part of eradication.
4. Destructive attacks make offline backups and rebuild capability essential for Recovery.

## 9.15 Common mistakes

- **Rebooting or wiping first.** Destroys volatile evidence and often the root cause. Isolate first.
- **Eradicating before containing.** The attacker keeps spreading while you clean one host.
- **Skipping lessons learned** because "everyone is tired". The same incident returns.
- **No time zone in notes.** Timelines become unreliable; always record "GST (UTC+4)" or "UTC".
- **Working on original evidence.** Always image and work on a copy; hash both.
- **Gaps in the chain of custody.** An unsigned handover can make evidence inadmissible or unreliable.
- **Using compromised channels** to discuss the response.
- **Calling something a "breach" in writing too early** before legal review.
- **Restoring from backups without checking** they are clean and not themselves encrypted or backdoored.
- **Treating the playbook as fixed.** Playbooks must be updated after incidents and exercises.

## 9.16 Key terms

| Term | Definition |
| --- | --- |
| Incident | An occurrence that actually or imminently jeopardises CIA of information or systems, or violates policy |
| CSIRT | Computer security incident response team |
| IRP | Incident response plan |
| Indicator of compromise (IOC) | Artefact that suggests a system has been compromised (hash, IP, domain, file name) |
| Containment | Actions that limit the spread and impact of an incident |
| Eradication | Removing the cause and the attacker's foothold |
| Recovery | Restoring systems and operations to normal, validated state |
| Lessons learned | Post-incident review to improve future response |
| Playbook | Documented step-by-step response for a specific incident type |
| Tabletop exercise (TTX) | Discussion-based exercise of a scenario using injects |
| Inject | New information given during an exercise to drive decisions |
| Threat hunting | Proactive, hypothesis-driven search for undetected threats |
| Root cause analysis (RCA) | Method to identify the underlying reason an incident was possible |
| Chain of custody | Documented record of evidence handling from collection to presentation |
| Legal hold | Instruction to preserve data relevant to legal matters |
| Order of volatility | Collecting the most short-lived evidence first |
| E-discovery | Identifying and producing electronically stored information for legal proceedings |
| Write blocker | Device or software that prevents writes to evidence media during acquisition |
| BIA | Business impact analysis |
| RTO / RPO / MTD | Recovery time objective / recovery point objective / maximum tolerable downtime |
| Out-of-band communication | Communication channel separate from potentially compromised systems |

## 9.17 Summary

- An incident threatens CIA or violates policy; not every alert is an incident and not every incident is a breach.
- CompTIA's seven phases: Preparation, Detection, Analysis, Containment, Eradication, Recovery, Lessons learned.
- NIST SP 800-61 Rev. 3 (April 2025) replaces the old lifecycle with a CSF 2.0 Community Profile: Govern, Identify and Protect prepare; Detect, Respond and Recover respond; ID.IM drives improvement.
- Contain before you eradicate; choose containment considering evidence and business impact.
- Playbooks standardise response; tabletop exercises test them cheaply.
- Threat hunting is proactive and hypothesis-driven; RCA finds the underlying cause.
- Forensics depends on order of volatility, hashing, documentation and an unbroken chain of custody.
- BIA metrics (RTO, RPO, MTD) connect incident response to business continuity and disaster recovery.
- Communicate out of band, involve legal early, and know your regulatory and law enforcement contacts.

## References

Brezinski, D., & Killalea, T. (2002). *Guidelines for evidence collection and archiving* (RFC 3227). Internet Engineering Task Force. [https://www.rfc-editor.org/rfc/rfc3227](https://www.rfc-editor.org/rfc/rfc3227)

CCDCOE. (n.d.). *Shamoon (2012)*. International Cyber Law: Interactive Toolkit. NATO Cooperative Cyber Defence Centre of Excellence. [https://cyberlaw.ccdcoe.org/wiki/Shamoon_(2012)](https://cyberlaw.ccdcoe.org/wiki/Shamoon_(2012))

Clyde & Co. (2022, March). *UAE updates cybercrime law*. [https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law](https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law)

CompTIA. (2023). *CompTIA Security+ SY0-701 certification exam objectives* (Version 5.0). [https://www.comptia.org/certifications/security](https://www.comptia.org/certifications/security)

Cybersecurity and Infrastructure Security Agency. (n.d.). *CISA tabletop exercise packages*. [https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages)

Grance, T., Nolan, T., Burke, K., Dudley, R., White, G., & Good, T. (2006). *Guide to test, training, and exercise programs for IT plans and capabilities* (NIST Special Publication 800-84). National Institute of Standards and Technology. [https://doi.org/10.6028/NIST.SP.800-84](https://doi.org/10.6028/NIST.SP.800-84)

International Organization for Standardization. (2012). *ISO/IEC 27037:2012 Information technology — Security techniques — Guidelines for identification, collection, acquisition and preservation of digital evidence*. [https://www.iso.org/standard/44381.html](https://www.iso.org/standard/44381.html)

Kent, K., Chevalier, S., Grance, T., & Dang, H. (2006). *Guide to integrating forensic techniques into incident response* (NIST Special Publication 800-86). National Institute of Standards and Technology. [https://doi.org/10.6028/NIST.SP.800-86](https://doi.org/10.6028/NIST.SP.800-86)

MITRE. (n.d.). *MITRE ATT&CK*. [https://attack.mitre.org/](https://attack.mitre.org/)

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). [https://doi.org/10.6028/NIST.CSWP.29](https://doi.org/10.6028/NIST.CSWP.29)

National Institute of Standards and Technology. (2026, April 28). *NICE releases NICE Framework Components v2.2.0*. [https://www.nist.gov/news-events/news/2026/04/nice-releases-nice-framework-components-v220](https://www.nist.gov/news-events/news/2026/04/nice-releases-nice-framework-components-v220)

Nelson, A., Rekhi, S., Souppaya, M., & Scarfone, K. (2025). *Incident response recommendations and considerations for cybersecurity risk management: A CSF 2.0 community profile* (NIST Special Publication 800-61 Rev. 3). National Institute of Standards and Technology. [https://doi.org/10.6028/NIST.SP.800-61r3](https://doi.org/10.6028/NIST.SP.800-61r3)

Petersen, R., Santos, D., Wetzel, K., Smith, M., & Witte, G. (2020). *Workforce framework for cybersecurity (NICE Framework)* (NIST Special Publication 800-181 Rev. 1). National Institute of Standards and Technology. [https://doi.org/10.6028/NIST.SP.800-181r1](https://doi.org/10.6028/NIST.SP.800-181r1)

Swanson, M., Bowen, P., Phillips, A. W., Gallup, D., & Lynes, D. (2010). *Contingency planning guide for federal information systems* (NIST Special Publication 800-34 Rev. 1). National Institute of Standards and Technology. [https://doi.org/10.6028/NIST.SP.800-34r1](https://doi.org/10.6028/NIST.SP.800-34r1)

# Session 08 notes

## Overview

Prevention fails eventually, so security operations has two jobs: make systems hard to break (hardening) and make sure that when something does break, someone sees it quickly and acts (monitoring and response). This session starts with secure baselines and CIS Benchmarks, endpoint protection (antivirus, EDR/XDR, host firewalls and HIPS) and mobile device management. It then follows a log event from its source to a SIEM (security information and event management) platform, through normalisation, correlation, alerting and tuning, and on to SOAR (security orchestration, automation and response). Email security (SPF, DKIM and the newly standardised DMARC) and DLP (data loss prevention) are revisited as enterprise capabilities. The session closes with how a SOC (security operations centre) is organised and measured, illustrated by the 2013 Target breach, where security tools raised alerts that were not acted on. In the lab, learners investigate a synthetic Linux authentication log with grep and awk, repeat the investigation in Splunk with SPL (Search Processing Language), and write an alert triage note mapped to MITRE ATT&CK.

- **SY0-701 objectives:** 4.1 (apply common security techniques to computing resources), 4.4 (security alerting and monitoring concepts and tools), 4.5 (modify enterprise capabilities to enhance security), 4.7 (importance of automation and orchestration in secure operations), 4.9 (use data sources to support an investigation) (CompTIA, 2023).
- **NICE work roles (v2.2.0):** PD-WRL-001 Defensive Cybersecurity; PD-WRL-003 Incident Response.
- **Course learning outcome:** CLO5 (analyse logs, network traffic and vulnerability data to detect and prioritise security issues).

## Learning Objectives

By the end of this session, learners will be able to:

- **8.1** **Explain** how secure baselines are established, deployed and maintained, and **apply** hardening techniques (including CIS Benchmarks) to servers, workstations and network devices.
- **8.2** **Compare** endpoint security controls (antivirus, EDR, XDR, host firewall, HIPS) and mobile device management options, and **select** an appropriate control for a scenario.
- **8.3** **Identify** key log and data sources and **describe** how a SIEM collects, normalises, correlates and alerts on events, including tuning to reduce false positives and false negatives.
- **8.4** **Explain** the benefits and risks of SOAR, automation and orchestration in security operations.
- **8.5** **Interpret** SPF, DKIM and DMARC records and **describe** how DLP protects data in use, in motion and at rest.
- **8.6** **Describe** SOC tiers, the analyst triage workflow and monitoring metrics (MTTD, MTTR).
- **8.7** **Analyse** a Linux authentication log with command-line tools and SPL to detect brute-force and post-compromise activity, and **write** an alert triage note mapped to MITRE ATT&CK.

## Student Notes

### 8.1 From prevention to detection

Sessions 4 to 7 built preventive controls: strong authentication, firewalls, segmentation and patching. Security operations accepts that some attacks will still get through, so it adds two disciplines. **Hardening** reduces the number of ways in. **Monitoring** shortens the time an attacker can operate unseen. Both depend on knowing what "normal" looks like, which is why this session begins with baselines. In SY0-701 these topics sit in Domain 4.0 Security Operations, the largest domain on the exam at 28% (CompTIA, 2023).

### 8.2 Secure baselines and hardening

A **secure baseline** is a documented, approved minimum configuration for a type of system (for example "Ubuntu 24.04 web server" or "Windows 11 finance laptop"). SY0-701 describes a three-stage lifecycle (CompTIA, 2023):

| Stage | What happens | Example |
|---|---|---|
| **Establish** | Choose a reference (vendor guide, CIS Benchmark, DISA STIG (US Defense Information Systems Agency Security Technical Implementation Guide)), adapt it to business needs, get it approved | "All servers follow CIS Ubuntu 24.04 Level 1 – Server, with documented exceptions" |
| **Deploy** | Apply it consistently, ideally automatically | Group Policy (Windows), Ansible or other configuration management, golden images, infrastructure as code |
| **Maintain** | Detect and correct **configuration drift**; update the baseline when software or threats change | Weekly compliance scans; review after each major OS release |

**CIS Benchmarks** are consensus-developed configuration guides published free (as PDFs) by the Center for Internet Security (CIS) for operating systems, cloud platforms, databases, browsers and network devices (Center for Internet Security, n.d.). Most define **Level 1** (practical, low-impact settings) and **Level 2** (defence-in-depth settings that may affect functionality) profiles. The current benchmark for the course VM is **CIS Ubuntu Linux 24.04 LTS Benchmark v2.0.0**, announced in CIS's June 2026 update (Center for Internet Security, 2026). Benchmarks are versioned and revised regularly, so always record which version a baseline is built on. Benchmarks can be checked automatically with **SCAP (Security Content Automation Protocol)** tools such as OpenSCAP, with CIS-CAT, or on Ubuntu Pro with Canonical's Ubuntu Security Guide (Canonical, n.d.).

Do not confuse Benchmarks with the **CIS Critical Security Controls**, a prioritised list of safeguards for a whole security programme. Version 8.1, published in June 2024, is an iterative update to v8 that adds a "Governance" security function and realigns its mappings to NIST CSF 2.0 (Center for Internet Security, 2024). Control 4 (secure configuration) and Control 8 (audit log management) map directly to this session.

**Common hardening techniques** (CompTIA, 2023):

- Remove or disable unnecessary software, services and accounts; change all **default passwords**.
- Patch the OS, firmware and applications (Session 7).
- Apply **least privilege**: no daily use of administrator or root accounts; restrict `sudo`.
- Close unused ports and enable a **host-based firewall** (ufw in Lab 5).
- Harden remote access: for SSH, disable direct root login, prefer key-based authentication over passwords, and limit which users may log in.
- Enable **logging** and send logs off the host (Section 8.5); enable **FIM (file integrity monitoring)** on critical files.
- Encrypt disks; enable **Secure Boot**; use mandatory access control such as **SELinux** or **AppArmor** (the default on Ubuntu).
- Disable unused physical ports and interfaces (USB storage, Bluetooth) where policy allows.

**Hardening targets** listed in SY0-701 include mobile devices, workstations, switches, routers, cloud infrastructure, servers, ICS/SCADA, embedded systems, RTOS (real-time operating systems) and IoT devices (CompTIA, 2023). The principle is the same everywhere; only the settings differ. For network devices, that means changing default credentials, disabling unused services (Telnet, HTTP management), using SSH and SNMPv3 (Simple Network Management Protocol version 3), and backing up configurations. For OT, Session 6 explained why changes must be tested with the vendor first.

**Wireless** hardening (also in objective 4.1): WPA3, RADIUS-backed 802.1X authentication for enterprises, and site surveys/heat maps to place access points so coverage does not leak far beyond the building.

### 8.3 Endpoint security

An **endpoint** is any device that connects to the network: laptops, desktops, servers, phones, virtual machines. Endpoints are where users click links and where malware runs, so they need layered controls.

| Control | What it does | Strength | Limitation |
|---|---|---|---|
| **Antivirus / anti-malware (AV)** | Blocks known malicious files using signatures, plus some heuristics | Cheap, low noise, stops commodity malware | Weak against new, fileless or "living off the land" attacks |
| **EDR (endpoint detection and response)** | Continuously records process, file, registry and network activity; detects suspicious behaviour; lets responders isolate the host, kill processes and collect evidence remotely | Behavioural detection, investigation history, remote response | Needs skilled analysts; produces many alerts that must be tuned |
| **XDR (extended detection and response)** | Correlates EDR data with email, identity, network and cloud telemetry, usually within one vendor's ecosystem | Cross-domain view of an attack | Often tied to one vendor; overlaps with SIEM |
| **Host-based firewall** | Filters traffic in and out of the individual host | Protects even inside a "trusted" network; limits lateral movement | Must be centrally managed or rules drift |
| **HIDS / HIPS (host-based intrusion detection / prevention system)** | Monitors host activity and logs for attack patterns; HIPS can block | Sees decrypted, local activity that network IDS cannot | Resource use; tuning |
| **FIM** | Alerts when protected files (e.g., `/etc/passwd`, system binaries) change | Detects tampering and persistence | Noisy if patching is not excluded |

NIST's malware guidance stresses that no single tool is sufficient and that endpoint tools must be kept updated and centrally monitored (Souppaya & Scarfone, 2013). **Agent-based** tools install software on the endpoint and see the most; **agentless** tools query devices remotely (for example over WMI (Windows Management Instrumentation) or SSH) and are easier to deploy but see less (CompTIA, 2023).

**UBA/UEBA (user and entity behaviour analytics)**, also in objective 4.5, builds a profile of normal behaviour for each user or device and flags anomalies, such as an account that normally logs in from Abu Dhabi during office hours suddenly logging in at 03:00 from another country.

### 8.4 Mobile device management

Phones and tablets hold corporate email, documents and MFA apps, so they need the same governance as laptops. **MDM (mobile device management)** lets an organisation enrol devices, push configuration, enforce passcodes and encryption, deploy or block apps, and remotely lock or wipe. Broader **UEM (unified endpoint management)** platforms manage phones, laptops and desktops from one console (Howell et al., 2023).

**Deployment models** (CompTIA, 2023):

| Model | Who owns the device | Security trade-off |
|---|---|---|
| **BYOD** (bring your own device) | Employee | Lowest cost; least control; privacy concerns. Use containerisation (separate work profile) and selective wipe |
| **CYOD** (choose your own device) | Organisation, from an approved list | Standardised hardware; full management |
| **COPE** (corporate-owned, personally enabled) | Organisation, personal use allowed | Strong control with user convenience |

Typical MDM policies: minimum OS version, screen lock and biometric unlock, device encryption, jailbreak/root detection, approved app stores only, **geofencing** (features that change when the device leaves an area), and remote wipe on loss. Connection methods also matter: disable Bluetooth discoverability and auto-joining of open Wi-Fi, and be aware that cellular connections bypass the corporate network's monitoring (CompTIA, 2023).

### 8.5 Log sources and centralisation

A **log** is a time-stamped record of an event. A **security event** is any observable occurrence; an **alert** is an event (or pattern of events) that a tool judges worth human attention; an **incident** is a confirmed violation of security policy. Logs are the raw evidence for all three.

**Key data sources for investigations** (SY0-701 objective 4.9; CompTIA, 2023):

| Source | Examples | Answers questions like |
|---|---|---|
| OS security logs | Linux `/var/log/auth.log`; Windows Security event log (e.g., Event ID 4625 failed logon) | Who logged in, from where, with what privileges? |
| Application logs | Web server access logs, database audit logs | What was requested, by whom, with what result? |
| Endpoint logs | AV/EDR detections, process creation | What ran on the host? |
| Firewall logs | Allowed/denied connections | Did the host talk to that IP address? |
| IDS/IPS logs | Signature matches | Did known attack traffic cross the network? |
| Network logs and metadata | NetFlow, DNS queries, proxy logs, email headers | Who talked to whom, how much, when? |
| Other data sources | Vulnerability scans, automated reports, dashboards, packet captures | Was the target vulnerable? What exactly was sent? |

**Why centralise?** Logs left on the host can be deleted by an attacker who gains root, are hard to search across hundreds of systems, and are lost if the disk fails. Central collection (Linux `rsyslog`/`syslog-ng`, Windows Event Forwarding, or SIEM agents) copies events to a protected platform in near real time. NIST log management guidance highlights the need to plan which events to log, protect log integrity, keep time synchronised and define retention (Kent & Souppaya, 2006; Scarfone & Souppaya, 2023).

Good logging practice:

- **Synchronise clocks** with NTP (network time protocol) and record time zones. The lab log uses `+04:00` (UAE time); mixing time zones is a classic source of wrong timelines.
- **Protect integrity**: forward logs off-host, restrict who can delete them, consider write-once storage, and hash exported evidence (Lab 3).
- **Define retention**: long enough for investigations and regulation; sector regulators may set minimum periods, so check the rules that apply to your organisation rather than assuming a number.
- **Log the right things**: authentication success and failure, privilege use, account changes, configuration changes, and security tool events. Logging everything at maximum verbosity costs money and buries the signal.

### 8.6 SIEM: from raw events to alerts

A **SIEM** collects security data from many sources, makes it searchable and raises alerts. Examples include Splunk Enterprise Security, Microsoft Sentinel, IBM QRadar, Elastic Security and the open-source Wazuh. The pipeline is the same in all of them:

1. **Collection (aggregation):** agents, syslog, APIs and cloud connectors bring data in.
2. **Parsing and normalisation:** each format is broken into fields and mapped to common names, so that "source IP" is `src` whether it came from a firewall, sshd or a VPN. Splunk calls its common schema the CIM (Common Information Model).
3. **Enrichment:** adding context such as asset owner, user department, geolocation or threat-intelligence reputation.
4. **Correlation:** rules that link events. A single failed login means little; 15 failures from one IP in a minute, followed by a success, means a lot.
5. **Alerting:** a correlation rule fires and creates an alert or ticket with a severity.
6. **Dashboards, reporting and archiving:** trends, compliance reports and long-term storage (CompTIA, 2023).

**Alert quality** is described with a confusion matrix:

|  | Malicious activity happened | Nothing malicious happened |
|---|---|---|
| **Alert fired** | True positive (TP) | **False positive (FP)**: wasted analyst time, alert fatigue |
| **No alert** | **False negative (FN)**: missed attack, the most dangerous outcome | True negative (TN) |

**Tuning** adjusts rules to raise TPs and cut FPs without creating FNs: adjust thresholds (5 failures in 1 minute instead of 3 in 1 hour), add exclusions for known-good behaviour (the vulnerability scanner's IP), add context (alert only on privileged accounts), and retire rules that never produce useful alerts. Every exclusion is a potential blind spot, so document why it exists and review it. SY0-701 lists **alert tuning**, **quarantine** and **validation** of remediation as part of alert response (CompTIA, 2023).

Other monitoring tools named in objective 4.4: **SNMP traps** (devices push status alerts), **NetFlow** (traffic summaries), vulnerability scanners and SCAP-based compliance checks.

### 8.7 SOAR, automation and orchestration

**SOAR** platforms (and the automation features now built into most SIEM and XDR products) run **playbooks**: predefined workflows that carry out routine steps. **Orchestration** connects different tools through APIs (application programming interfaces); **automation** executes steps without a human.

Example phishing playbook: a user reports an email → SOAR extracts URLs and attachment hashes → checks them against threat intelligence → searches all mailboxes for the same message → if malicious, deletes copies and blocks the sender domain → opens a ticket with the evidence → asks a Tier 1 analyst to approve user notification.

| Benefits (CompTIA, 2023) | Considerations and risks |
|---|---|
| Faster reaction time; consistent enforcement of baselines; scaling without hiring at the same rate; reduces repetitive work that burns out analysts ("workforce multiplier"); standard ticket creation and escalation | Complexity and cost; a broken playbook can cause an outage (e.g., auto-blocking a partner's IP); single point of failure; technical debt; ongoing supportability when the author leaves |

Other automation use cases in objective 4.7: user and resource provisioning, guard rails, security group changes, enabling or disabling services, and continuous integration and testing. Rule of thumb for beginners: automate **enrichment** freely, automate **containment** only where the action is low-risk and reversible, and keep a human approval step for high-impact actions.

### 8.8 Email security: SPF, DKIM and DMARC

Lab 2 showed authentication results in phishing headers. Here we look at the records a defender configures (SY0-701 objective 4.5).

| Mechanism | Standard | What it checks | DNS record example |
|---|---|---|---|
| **SPF** (Sender Policy Framework) | RFC 7208 (Kitterman, 2014) | Is the sending server's IP authorised to send for the envelope sender (MAIL FROM) domain? | `example.com TXT "v=spf1 ip4:192.0.2.25 include:_spf.mailprovider.example -all"` |
| **DKIM** (DomainKeys Identified Mail) | RFC 6376 (Crocker et al., 2011) | Was the message signed by a key published by the signing domain, and is it unaltered? | `sel1._domainkey.example.com TXT "v=DKIM1; k=rsa; p=MIIB..."` |
| **DMARC** (Domain-based Message Authentication, Reporting and Conformance) | RFC 9989 (Herr & Levine, 2026) | Does SPF or DKIM pass **and align** with the visible From: domain? What should receivers do if not, and where should reports go? | `_dmarc.example.com TXT "v=DMARC1; p=reject; rua=mailto:dmarc@example.com"` |

DMARC policies: `p=none` (monitor only), `p=quarantine` (treat as suspicious, e.g., spam folder) and `p=reject`. Organisations normally start at `none`, read the aggregate reports to find all legitimate senders, then move to `quarantine` and `reject`.

**Standards update.** DMARC was originally published in 2015 as RFC 7489, an Informational document. In May 2026 the IETF published **RFC 9989** as a Proposed Standard; it obsoletes RFC 7489 and RFC 9091, with aggregate and failure reporting moved to companion RFCs 9990 and 9991 (Herr & Levine, 2026; RFC Editor, n.d.). Notable changes include removal of the `pct` tag (RFC 9989, Appendix A.6), a new `t` (test mode) tag, the `np` tag for non-existent subdomains (previously experimental in RFC 9091) (both Section 4.7), and a DNS "tree walk" to find the organisational domain instead of relying on the Public Suffix List (Section 4.10) (Herr & Levine, 2026). Security+ SY0-701 material predates RFC 9989, so expect exam questions to use the general concepts above, which have not changed.

An **email gateway** (secure email gateway) adds attachment sandboxing, URL rewriting, impersonation detection and outbound DLP.

### 8.9 Data loss prevention

**DLP** tools identify sensitive data and stop it leaving through unapproved channels. They detect data using patterns (e.g., card number formats with checksum validation, Emirates ID formats), keywords, document fingerprints and classification labels (Session 6).

| DLP type | Data state | Example action |
|---|---|---|
| Endpoint DLP | In use | Block copying a "Restricted" file to USB or a personal cloud drive |
| Network/email DLP | In motion | Quarantine an email with 50 card numbers sent to a Gmail address |
| Storage/cloud DLP (often in a CASB, cloud access security broker) | At rest | Find patient files in a publicly shared SharePoint folder |

DLP depends on good classification and produces false positives (a test card number in a developer's email), so it needs the same tuning discipline as a SIEM. Start in monitor mode, then block.

### 8.10 The SOC: tiers, workflow and metrics

A **SOC** is the team (in-house, outsourced to an MSSP (managed security service provider), or hybrid) that monitors and responds 24×7. A common tiered model:

| Role | Main tasks |
|---|---|
| **Tier 1 – triage analyst** | Watches the alert queue, validates alerts, gathers context, closes false positives, escalates true positives using playbooks |
| **Tier 2 – incident responder / investigator** | Deep analysis, scoping, containment and eradication actions, coordination with IT |
| **Tier 3 – threat hunter / senior analyst** | Proactive hunting, malware analysis, forensics, writing and tuning detections |
| **Detection engineering / SOC engineering** | Maintains SIEM, data sources, parsers, correlation rules and SOAR playbooks |
| **SOC manager** | Staffing, metrics, reporting, escalation to the CISO (chief information security officer) and incident management |

The NICE Framework places this work mainly in **PD-WRL-001 Defensive Cybersecurity** and **PD-WRL-003 Incident Response**; knowledge statement K0724 covers incident response principles and practices.

**Tier 1 triage workflow** (the lab practises it):

1. **Acknowledge** the alert and record the time.
2. **Validate**: read the raw events, not just the alert title. Is the rule logic satisfied?
3. **Enrich and scope**: Which host and user? Is the asset critical? Is the IP internal, a known scanner, or external? Did anything succeed? What happened before and after?
4. **Decide**: true positive, false positive, or benign true positive (real activity that is authorised, such as a penetration test).
5. **Act**: close with justification, or escalate with a severity, and recommend containment.
6. **Document** in a triage note so another analyst can follow the reasoning.
7. **Feed back**: suggest tuning if the rule was noisy.

Mapping findings to **MITRE ATT&CK** (Session 2) gives a shared vocabulary: "T1110.001 Password Guessing followed by T1078 Valid Accounts" tells a Tier 2 colleague in seconds what happened.

**Monitoring metrics:**

- **MTTD (mean time to detect):** average time from the start of malicious activity to its detection.
- **MTTR (mean time to respond):** average time from detection to containment or resolution. In Session 6, MTTR meant mean time to *repair*; the acronym is used for repair, respond, recover and remediate, so always define it in a report.
- Others: alert volume per analyst, false-positive rate per rule, percentage of alerts closed within the service-level target, and log-source coverage (how many critical assets send logs).

Measure trends inside your own organisation rather than comparing your numbers with published industry averages that use different definitions. A falling MTTD shows monitoring is improving; a rising false-positive rate shows tuning is overdue.

> **Real-world case: Target, 2013 — the alerts that nobody acted on**
>
> In March 2014, the majority staff of the US Senate Committee on Commerce, Science, and Transportation published *A "Kill Chain" Analysis of the 2013 Target Data Breach*. According to the report, attackers first gained access to Target's network using credentials stolen from an HVAC (heating, ventilation and air conditioning) vendor, Fazio Mechanical Services, then moved from less sensitive areas of the network to systems holding customer data, suggesting that Target had not properly isolated its most sensitive assets (Committee on Commerce, Science, and Transportation, 2014, pp. 1, 5–6).
>
> The attackers installed malware on point-of-sale systems. Target had deployed FireEye malware-detection technology, which, the report states (citing Bloomberg Businessweek), "triggered urgent alerts with each installation of the data exfiltration malware"; Symantec software also detected malicious behaviour around 28 November. The report states that Target's security team neither reacted to the alarms nor allowed FireEye to automatically delete the malware (Committee on Commerce, Science, and Transportation, 2014, p. 4). From 2 December the malware sent stolen data to an external FTP server, and about 11 GB of data was collected. Some 40 million card accounts were exposed, and Target later disclosed that non-financial data for up to 70 million customers was also stolen (Committee on Commerce, Science, and Transportation, 2014, pp. 2–5).
>
> **Lessons for security operations:**
>
> 1. **Detection is not response.** The tools worked; the alert-handling process did not. A SIEM or EDR is only as good as the triage workflow behind it.
> 2. **Alert fatigue is a real risk.** If analysts are flooded with low-value alerts, high-value alerts look like noise. Tuning protects the alerts that matter.
> 3. **Automation decisions matter.** An automatic containment action that was available was not enabled; decide in advance which actions are safe to automate.
> 4. **Hardening and segmentation reduce blast radius.** Third-party access should reach only what the vendor needs.
>
> **Discussion:** You are the Tier 1 analyst who sees a "malware.binary" alert on a point-of-sale server during the busiest shopping week of the year. What do you do in the first 15 minutes, and who do you call?

### 8.11 Common mistakes

- Building a baseline once and never checking for drift.
- Applying a CIS Level 2 profile to production without testing, then breaking an application and abandoning hardening altogether.
- Treating antivirus as enough endpoint protection, or buying EDR without staff to watch it.
- Leaving logs only on the host where an attacker with root can delete them.
- Ignoring time zones and clock drift when building a timeline.
- Collecting everything and alerting on everything, which produces alert fatigue and missed true positives.
- Closing alerts by reading only the alert title, without checking the raw events or whether anything succeeded.
- Adding broad SIEM exclusions (a whole subnet) to silence noise, creating permanent false negatives.
- Automating disruptive containment (blocking, disabling accounts) without testing or human approval.
- Publishing DMARC `p=reject` before identifying all legitimate senders, so real business email is rejected.
- Quoting MTTR without saying which "R" is meant.

### 8.12 Key terms

| Term | Definition |
|---|---|
| Secure baseline | Approved minimum security configuration for a system type |
| Configuration drift | Gradual divergence of a system from its baseline |
| CIS Benchmark | Consensus configuration guide for a specific product, with Level 1 and Level 2 profiles |
| SCAP | Standards for automated configuration and vulnerability checking |
| EDR / XDR | Endpoint (or extended, cross-domain) detection and response |
| HIPS | Host-based intrusion prevention system |
| FIM | File integrity monitoring |
| MDM / UEM | Mobile (or unified) endpoint management |
| BYOD / CYOD / COPE | Mobile device ownership models |
| SIEM | Platform that aggregates, normalises, correlates and alerts on security data |
| Normalisation | Mapping different log formats to common field names |
| Correlation rule | Logic linking multiple events into one alert |
| False positive / false negative | Alert without an attack / attack without an alert |
| Alert tuning | Adjusting detection rules to improve accuracy |
| SOAR / playbook | Automated, orchestrated response workflow |
| SPF / DKIM / DMARC | Email sender authorisation, signing and policy/alignment standards |
| DLP | Controls that detect and block unauthorised movement of sensitive data |
| SOC tiers | Triage (1), investigation/response (2), hunting/engineering (3) |
| MTTD / MTTR | Mean time to detect / mean time to respond (or repair, recover) |

### 8.13 Summary

- Baselines are established, deployed and maintained; CIS Benchmarks (Ubuntu 24.04: v2.0.0) are a practical starting point, and CIS Controls v8.1 frame the wider programme.
- Endpoint security is layered: AV, EDR/XDR, host firewall, HIPS and FIM; MDM extends control to mobile devices.
- Logs must be collected centrally, time-synchronised and integrity-protected.
- A SIEM collects, normalises, enriches, correlates and alerts; tuning balances false positives against false negatives.
- SOAR multiplies analyst capacity, but automated containment needs care.
- SPF, DKIM and DMARC (now RFC 9989) work together; DLP protects data in all three states.
- SOC analysts triage, enrich, decide, act and document; MTTD and MTTR measure how well that works.
- Target 2013 shows that alerts without response do not stop breaches.

## References

Canonical. (n.d.). *CIS compliance with Ubuntu LTS*. Ubuntu. Retrieved October 10, 2026, from https://ubuntu.com/security/certifications/docs/cis

Center for Internet Security. (n.d.). *Ubuntu Linux benchmarks*. Retrieved October 10, 2026, from https://www.cisecurity.org/benchmark/ubuntu_linux/

Center for Internet Security. (2024, June 24). *CIS Critical Security Controls v8.1*. https://www.cisecurity.org/insights/white-papers/cis-critical-security-controls-v8-1

Center for Internet Security. (2026). *CIS Benchmarks June 2026 update*. https://www.cisecurity.org/insights/blog/cis-benchmarks-june-2026-update

Committee on Commerce, Science, and Transportation, U.S. Senate. (2014, March 26). *A "kill chain" analysis of the 2013 Target data breach* (Majority staff report for Chairman Rockefeller). https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883

CompTIA. (2023). *CompTIA Security+ SY0-701 exam objectives* (Version 5.0). https://www.comptia.org/certifications/security

Crocker, D., Hansen, T., & Kucherawy, M. (Eds.). (2011). *DomainKeys Identified Mail (DKIM) signatures* (RFC 6376). Internet Engineering Task Force. https://doi.org/10.17487/RFC6376

Herr, T., & Levine, J. (Eds.). (2026). *Domain-based Message Authentication, Reporting, and Conformance (DMARC)* (RFC 9989). Internet Engineering Task Force. https://datatracker.ietf.org/doc/rfc9989/

Howell, G., Franklin, J., Sritapan, V., Souppaya, M., & Scarfone, K. (2023). *Guidelines for managing the security of mobile devices in the enterprise* (NIST Special Publication 800-124 Rev. 2). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-124r2

Kent, K., & Souppaya, M. (2006). *Guide to computer security log management* (NIST Special Publication 800-92). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-92

Kitterman, S. (2014). *Sender Policy Framework (SPF) for authorizing use of domains in email, version 1* (RFC 7208). Internet Engineering Task Force. https://doi.org/10.17487/RFC7208

MITRE. (n.d.-a). *Brute force: Password guessing (T1110.001)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1110/001/

MITRE. (n.d.-b). *Create account: Local account (T1136.001)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1136/001/

MITRE. (n.d.-c). *OS credential dumping: /etc/passwd and /etc/shadow (T1003.008)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1003/008/

MITRE. (n.d.-d). *Valid accounts (T1078)*. MITRE ATT&CK. Retrieved October 10, 2026, from https://attack.mitre.org/techniques/T1078/

RFC Editor. (n.d.). *RFCs on DMARC*. Retrieved October 10, 2026, from https://www.rfc-editor.org/subjects/dmarc/

Scarfone, K., & Souppaya, M. (2023). *Cybersecurity log management planning guide* (NIST Special Publication 800-92 Rev. 1, Initial Public Draft). National Institute of Standards and Technology. https://csrc.nist.gov/pubs/sp/800/92/r1/ipd

Souppaya, M., & Scarfone, K. (2013). *Guide to malware incident prevention and handling for desktops and laptops* (NIST Special Publication 800-83 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-83r1

Splunk. (n.d.). *Reference hardware*. In *Splunk Enterprise capacity planning manual* (Version 10.2). Retrieved October 10, 2026, from https://help.splunk.com/en/splunk-enterprise/get-started/deployment-capacity-manual/10.2/performance-reference/reference-hardware

Splunk. (2026). *About Splunk Free*. In *Splunk Enterprise admin manual* (Version 10.2). https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.2/configure-splunk-licenses/about-splunk-free

United Arab Emirates. (2021). *Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes*. https://uaelegislation.gov.ae/en/legislations/1526

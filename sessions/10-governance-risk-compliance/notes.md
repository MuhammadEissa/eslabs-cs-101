# Session 10 notes

## Overview

This final session connects the technical skills from Sessions 1–9 to the way organisations actually direct, fund and prove their security: governance, risk management and compliance (GRC). Learners study the security document hierarchy, data and security roles, qualitative and quantitative risk analysis (SLE, ARO, ALE), risk treatment, third-party risk, audits, security awareness, and the frameworks and regulations they will meet in UAE workplaces: NIST CSF 2.0, ISO/IEC 27001:2022, PCI DSS v4.0.1, the EU General Data Protection Regulation (GDPR), the UAE Personal Data Protection Law (PDPL), Central Bank of the UAE (CBUAE) requirements and the Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS) V2. A shortened lab builds a risk register for a fictional Abu Dhabi clinic. The course closes with a Security+ study roadmap, career paths mapped to the NICE Framework, and the 50-item final exam. On the academy, the final exam is not part of this session: it is the separate **Final exam** module at the end of the course. Complete this session's notes, lab and quiz first, then open the Final exam module.

- **SY0-701 objectives covered:** 5.1 (security governance), 5.2 (risk management process), 5.3 (third-party risk), 5.4 (security compliance), 5.5 (audits and assessments), 5.6 (security awareness practices).
- **NICE work roles:** OG-WRL-002 Cybersecurity Policy and Planning; OG-WRL-008 Privacy Compliance; OG-WRL-012 Security Control Assessment; OG-WRL-016 Technology Program Auditing; career mapping across all course roles.
- **Course learning outcomes:** CLO7 (primary), CLO8 (primary).

## Learning objectives

By the end of this session, learners will be able to:

- **10.1** **Differentiate** policies, standards, procedures and guidelines, and **identify** the responsibilities of data owners, controllers, processors and custodians.
- **10.2** **Calculate** single loss expectancy (SLE), annualised loss expectancy (ALE) and the value of a safeguard from given asset values, exposure factors and annualised rates of occurrence.
- **10.3** **Select** an appropriate risk treatment (avoid, transfer, mitigate, accept), including for third-party (vendor) risks, and **record** it in a risk register with owner, appetite and residual risk.
- **10.4** **Compare** NIST CSF 2.0, ISO/IEC 27001:2022 and PCI DSS v4.0.1 by purpose, structure and type (framework, certifiable standard, contractual standard), and **distinguish** internal audits, external audits and attestation.
- **10.5** **Explain** key obligations of the UAE PDPL and sector regulation (CBUAE, ADHICS V2) and their impact on everyday security work.
- **10.6** **Plan** a personal Security+ study schedule and career path using NICE Framework work roles.

## 10.1 What GRC means

**Governance** is how an organisation's leadership sets direction, assigns accountability and oversees security. **Risk management** is how the organisation identifies, analyses and treats the uncertainties that could harm its objectives. **Compliance** is how it demonstrates that it meets laws, regulations, contracts and its own policies. The three are linked: governance decides how much risk is acceptable, risk management finds and treats the risks, and compliance proves that agreed controls are in place.

NIST Cybersecurity Framework (CSF) 2.0, released on 26 February 2024, added **Govern (GV)** as a sixth Function and placed it at the centre of the framework, because cybersecurity decisions are business decisions (National Institute of Standards and Technology \[NIST\], 2024). For an entry-level analyst, GRC explains *why* you are asked to collect a log, close a vulnerability within 15 days, or attend awareness training.

## 10.2 The security document hierarchy

Organisations express their security intent through a hierarchy of documents (CompTIA, 2023):

| Document | Purpose | Mandatory? | Example |
| --- | --- | --- | --- |
| **Policy** | High-level statement of management intent and rules; approved by senior management | Yes | "All access to information systems shall follow least privilege." |
| **Standard** | Specific, measurable requirements that support a policy | Yes | "Passwords must be at least 14 characters; MFA required for all remote access." |
| **Procedure** | Step-by-step instructions to perform a task | Yes (for those who perform it) | "How to create a new user account in Active Directory." |
| **Guideline** | Recommendations and best practice; flexible | No | "Consider using a password manager." |

Common policies named in SY0-701 5.1 include the acceptable use policy (AUP), information security policy, business continuity, disaster recovery, incident response, software development life cycle (SDLC) and change management policies (CompTIA, 2023). Policies should be reviewed regularly (commonly annually), approved by an accountable executive, communicated to staff, and enforced.

**External considerations** that shape governance include regulatory, legal, industry, local/regional, national and global requirements. In the UAE, a hospital in Abu Dhabi must consider federal law (the PDPL where applicable, the health information and communications technology (ICT) law), emirate-level requirements (ADHICS V2 from the Department of Health – Abu Dhabi, DoH), and global standards it chooses to adopt (such as ISO/IEC 27001).

**Governance structures** include boards, committees (for example an information security steering committee), government entities and centralised or decentralised models. Monitoring and revision keep documents current as threats, technology and laws change.

## 10.3 Roles and responsibilities for data and systems

SY0-701 lists four data roles (CompTIA, 2023):

| Role | Responsibility | Example in a clinic |
| --- | --- | --- |
| **Owner** | Senior person accountable for the data; decides classification and who may access it | Medical Director for patient records |
| **Controller** | Determines the purposes and means of processing personal data (a legal concept in privacy law) | The clinic as a legal entity |
| **Processor** | Processes personal data on behalf of the controller | An outsourced billing company |
| **Custodian / steward** | Implements and operates the controls day to day (backups, access configuration, quality) | IT administrator; health information management staff |

Other roles: the **data subject** (the person the data is about, such as the patient), the **data protection officer (DPO)**, the **chief information security officer (CISO)**, and **users**, who follow policy. A common exam trap: the custodian implements controls but does not decide who should have access; the owner decides.

## 10.4 The risk management process

Risk is commonly described as the combination of **likelihood** that a threat exploits a vulnerability and the **impact** if it does. SY0-701 5.2 describes the process (CompTIA, 2023):

1. **Risk identification** — find assets, threats, vulnerabilities (Sessions 2 and 7 gave you the tools).
2. **Risk assessment** — ad hoc, one-time, recurring or continuous.
3. **Risk analysis** — qualitative or quantitative.
4. **Risk register** — record risks, owners, ratings and treatments.
5. **Risk treatment (strategies)** — avoid, transfer, mitigate, accept.
6. **Risk reporting** — communicate to management.

Key governance terms:

| Term | Meaning |
| --- | --- |
| **Risk appetite** | The amount and type of risk an organisation is willing to pursue or retain to achieve objectives (e.g., expansionary, conservative, neutral) |
| **Risk tolerance** | The acceptable variation around the appetite for a specific risk or objective |
| **Risk threshold** | The level at which a risk must be escalated or treated |
| **Inherent risk** | Risk before controls are applied |
| **Residual risk** | Risk remaining after controls are applied |
| **Risk owner** | The person accountable for managing a specific risk |
| **Key risk indicator (KRI)** | A metric that warns a risk is increasing (e.g., number of unpatched critical servers) |

## 10.5 Qualitative risk analysis

**Qualitative** analysis rates likelihood and impact on a scale (for example 1–5) and combines them, usually by multiplication, into a risk score shown in a **heat map**. It is fast and works when you lack reliable financial data.

| Likelihood ↓ / Impact → | 1 Negligible | 2 Minor | 3 Moderate | 4 Major | 5 Severe |
| --- | --- | --- | --- | --- | --- |
| **5 Almost certain** | 5 | 10 | 15 | 20 | 25 |
| **4 Likely** | 4 | 8 | 12 | 16 | 20 |
| **3 Possible** | 3 | 6 | 9 | 12 | 15 |
| **2 Unlikely** | 2 | 4 | 6 | 8 | 10 |
| **1 Rare** | 1 | 2 | 3 | 4 | 5 |

Example banding (each organisation defines its own): 1–4 Low, 5–9 Medium, 10–16 High, 20–25 Critical. Weakness: scores are subjective, so two analysts may rate the same risk differently. Define each scale level clearly (for example, "Major impact = patient care disrupted for more than 4 hours").

## 10.6 Quantitative risk analysis: SLE, ARO and ALE

**Quantitative** analysis expresses risk in money. You need four values (CompTIA, 2023):

| Term | Meaning | Formula |
| --- | --- | --- |
| **Asset value (AV)** | Value of the asset, including replacement, data, lost revenue | — |
| **Exposure factor (EF)** | Percentage of the asset value lost in one occurrence (0–1) | — |
| **Single loss expectancy (SLE)** | Expected loss from one occurrence | **SLE = AV × EF** |
| **Annualised rate of occurrence (ARO)** | Expected number of occurrences per year | 1 per 4 years = 0.25 |
| **Annualised loss expectancy (ALE)** | Expected loss per year | **ALE = SLE × ARO** |

**Worked example 1 — laptop theft.** A clinic doctor's laptop is worth AED 6,000. Theft happens on average twice a year across the clinic's laptops (ARO = 2). Each theft loses the whole laptop (EF = 1.0).

- SLE = 6,000 × 1.0 = **AED 6,000**
- ALE = 6,000 × 2 = **AED 12,000 per year**

**Worked example 2 — partial loss.** A file server worth AED 200,000 (hardware + data + downtime) is expected to lose 25% of its value if flooded (EF = 0.25). Flooding is expected once every 20 years (ARO = 0.05).

- SLE = 200,000 × 0.25 = **AED 50,000**
- ALE = 50,000 × 0.05 = **AED 2,500 per year**

**Is a control worth it?** Compare the ALE before and after the control with the annual cost of the control:

> **Value of safeguard = ALE(before) − ALE(after) − annual cost of control**

If the result is positive, the control is cost-justified on financial grounds. In example 2, a flood sensor and raised flooring costing AED 4,000 per year that reduces EF to 0.05 gives ALE(after) = 200,000 × 0.05 × 0.05 = AED 500. Value = 2,500 − 500 − 4,000 = **−AED 2,000**, so the control is not justified on numbers alone. Management may still choose it for safety, regulatory or reputational reasons, which numbers do not capture well. That is why most organisations combine quantitative and qualitative analysis.

Related business impact analysis (BIA) metrics from Session 9 — recovery time objective (RTO), recovery point objective (RPO), mean time to repair (MTTR) and mean time between failures (MTBF) — also appear in SY0-701 5.2 (CompTIA, 2023).

## 10.7 Risk treatment and the risk register

There are four main treatment strategies (CompTIA, 2023):

| Strategy | Meaning | Example |
| --- | --- | --- |
| **Avoid** | Stop the activity that creates the risk | Do not offer an online portal until it can be secured |
| **Transfer** (share) | Shift financial impact to a third party | Cyber insurance; outsourcing with contractual liability |
| **Mitigate** (reduce) | Apply controls to lower likelihood or impact | Multi-factor authentication (MFA), encryption, backups |
| **Accept** | Consciously retain the risk, documented and approved by the risk owner | Accept low risk of a legacy kiosk until replacement next year |

SY0-701 also mentions **exemptions** and **exceptions**: formal, time-limited approval not to meet a requirement, usually with compensating controls. Transferring risk does not transfer accountability: if your outsourced provider leaks patient data, your organisation still answers to the regulator and patients.

A **risk register** is the living record of risks. Typical columns: ID, asset, threat, vulnerability, likelihood, impact, inherent score, existing controls, treatment, planned controls, owner, due date, residual score, status. You will build one in Lab 10.

## 10.8 Third-party (vendor) risk

Many incidents start at suppliers. SY0-701 5.3 covers vendor assessment (penetration testing evidence, right-to-audit clauses, independent assessments, supply chain analysis), vendor selection (due diligence, conflict of interest), agreement types and ongoing monitoring (CompTIA, 2023).

| Agreement | Purpose |
| --- | --- |
| **Service-level agreement (SLA)** | Defines measurable service levels (e.g., 99.9% availability, 4-hour response) |
| **Memorandum of understanding (MOU) / agreement (MOA)** | Records intent and responsibilities between parties; MOU often not legally binding |
| **Master service agreement (MSA)** | Overall terms for future work; detailed in statements of work |
| **Statement of work (SOW) / work order (WO)** | Specific deliverables, timeline and cost |
| **Non-disclosure agreement (NDA)** | Protects confidential information |
| **Business partners agreement (BPA)** | Defines how business partners work together, share profits and responsibilities |

Good practice: classify vendors by risk (for example, a vendor with access to patient data is high risk), send security questionnaires, request independent assurance (ISO/IEC 27001 certificate, audit reports), include security and breach-notification clauses in contracts, and review vendors periodically.

## 10.9 Compliance, audits and assessments

**Compliance reporting** may be internal (to management and the board) or external (to regulators, customers, card brands). Consequences of non-compliance include fines, sanctions, reputational damage, loss of licence and contractual impacts (CompTIA, 2023). **Due diligence** is investigating and understanding risks; **due care** is acting on that knowledge to protect the organisation.

SY0-701 5.5 distinguishes (CompTIA, 2023):

- **Attestation:** a formal statement that something is true, often signed by management or an auditor.
- **Internal audit:** performed by the organisation's own independent audit function or committee; also **self-assessments**.
- **External audit:** by an independent third party, for regulatory or certification purposes (e.g., an ISO/IEC 27001 certification body, a DoH-appointed ADHICS auditor).
- **Penetration testing:** physical, offensive, defensive, integrated; known, partially known or unknown environment; passive and active reconnaissance.

Auditors test that controls are **designed** properly and **operating** effectively, and they need **evidence**: approved documents, system configurations, logs, tickets, interview notes. "We do it but don't write it down" usually counts as non-compliance. This is the daily work of the NICE roles OG-WRL-012 Security Control Assessment and OG-WRL-016 Technology Program Auditing.

## 10.10 Frameworks and standards you will meet

**NIST CSF 2.0 (2024).** A voluntary framework usable by organisations of any size and sector, not only critical infrastructure (NIST, 2024). It has six Functions: **Govern, Identify, Protect, Detect, Respond, Recover**, broken into Categories and Subcategories. Organisations use **Profiles** (current and target) and **Tiers** (1 Partial to 4 Adaptive) to describe their posture and maturity. You saw in Session 9 how NIST SP 800-61 Rev. 3 uses CSF 2.0 for incident response (Nelson et al., 2025).

**ISO/IEC 27001:2022.** An international, **certifiable** standard for an information security management system (ISMS). Clauses 4–10 contain the management system requirements (context, leadership, planning, support, operation, performance evaluation, improvement); Annex A lists **93 controls in four themes**: organisational (37), people (8), physical (14) and technological (34), down from 114 controls in the 2013 edition (Sundaram, 2024; International Organization for Standardization \[ISO\], 2022). ISO/IEC 27002:2022 gives implementation guidance for those controls. Organisations select applicable controls in a **Statement of Applicability (SoA)** based on their risk assessment. The transition period for certificates from the 2013 edition ended on 31 October 2025 (Sundaram, 2024).

**PCI DSS v4.0.1.** The Payment Card Industry Data Security Standard, published by the PCI Security Standards Council (PCI SSC), applies to entities that store, process or transmit cardholder data. Version 4.0.1, a limited revision, was published in June 2024; v4.0 was retired on 31 December 2024, and the requirements that were "future-dated" in v4.0 became mandatory after 31 March 2025 (PCI Security Standards Council \[PCI SSC\], 2024; usd AG, n.d.). It has 12 principal requirements grouped under six goals (for example, "Protect Account Data"). Compliance is enforced through contracts with card brands and acquiring banks rather than by law.

**GDPR.** The European Union's General Data Protection Regulation (Regulation (EU) 2016/679) applies to processing of personal data of people in the EU, including by organisations outside the EU in certain cases. It requires personal data breaches to be notified to the supervisory authority within 72 hours where feasible (Art. 33) and allows fines up to EUR 20 million or 4% of worldwide annual turnover, whichever is higher, for the most serious infringements (Art. 83) (European Parliament & Council of the European Union, 2016). UAE organisations serving EU residents may fall under it.

|  | NIST CSF 2.0 | ISO/IEC 27001:2022 | PCI DSS v4.0.1 |
| --- | --- | --- | --- |
| Type | Voluntary framework | Certifiable international standard | Contractual industry standard |
| Scope | Any organisation's cybersecurity risk | ISMS scope defined by organisation | Cardholder data environment |
| Structure | 6 Functions → Categories → Subcategories | Clauses 4–10 + Annex A (93 controls, 4 themes) | 12 requirements under 6 goals |
| Proof | Self-assessment / profiles | Third-party certification audit | Report on Compliance (RoC) or Self-Assessment Questionnaire (SAQ) |

## 10.11 UAE data protection: the PDPL

**Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data** (PDPL) is the UAE's federal data protection law. It was issued in September 2021 and came into force on 2 January 2022 (UAE Government, 2021). Key points for security staff (Bird & Bird, 2021):

- **Scope and exclusions.** It applies to processing of personal data in the UAE and of data subjects in the UAE, but excludes, among others, government data and entities, personal health data and banking/credit data that have their own legislation, and free zones with their own data protection laws (the Dubai International Financial Centre, DIFC, and Abu Dhabi Global Market, ADGM). This is a summary from legal commentary, not the wording of the law; read the official text before quoting the scope.
- **Legal basis and consent.** Consent is the main basis, with listed exceptions such as performance of a contract and public health (Arts. 4–6).
- **Security of processing.** Controllers and processors must apply appropriate technical and organisational measures to protect personal data.
- **Breach notification (Art. 9).** The controller must notify the UAE Data Office upon becoming aware of a breach that would prejudice the privacy, confidentiality and security of personal data; processors must inform the controller without delay. Data subjects may also need to be informed.
- **Data protection officer (Arts. 10–11).** Required in specified cases, such as high-risk processing or large-scale processing of sensitive data.
- **Data subject rights (Arts. 13–18).** Including access, correction, erasure, restriction, objection and data portability.
- **Cross-border transfers (Arts. 22–23).** Permitted to countries with adequate protection or under specified exceptions.

**Status of the Executive Regulations.** The law expected implementing Executive Regulations, and the six-month compliance period runs from their publication. DLA Piper reported that, as of 6 January 2025, the Executive Regulations had not yet been published (DLA Piper, 2025). Treat any specific notification deadline or penalty amount as unconfirmed until the official text is published, and check the UAE Data Office and the official UAE legislation portal for the current status.

Health data has its own federal law: **Federal Law No. 2 of 2019** on the use of information and communications technology in health fields, which restricts storing, processing or transferring health data outside the UAE except as permitted, and requires retention for at least 25 years from the last procedure (Al Tamimi & Company, 2019).

## 10.12 Sector regulation: CBUAE and ADHICS V2

**Central Bank of the UAE (CBUAE).** CBUAE regulates licensed financial institutions (LFIs) such as banks, finance companies and stored value facility providers. Its regulations, standards and notices are published on the CBUAE Rulebook (Central Bank of the UAE \[CBUAE\], n.d.). Expect requirements on information security governance, outsourcing, business continuity, consumer protection and incident reporting. According to a consultancy summary, a CBUAE notice dated June 2024 asked LFIs to target full compliance with the UAE Information Assurance (IA) Regulation and to submit at least an annual self-assessment (MBG Corporate Services, n.d.); this has not been confirmed against the notice text on the Rulebook, so treat it as reported, not as settled, and check the Rulebook for current CBUAE cyber requirements.

**ADHICS V2 (Abu Dhabi healthcare).** The DoH first launched ADHICS in 2019 as a mandatory standard for healthcare facilities in Abu Dhabi (Department of Health – Abu Dhabi \[DoH\], 2019), and in November 2020 launched the **AAMEN** audit programme to check compliance (DoH, 2020). The revised **ADHICS V2** (reference DOH/SD/ICSO/ADHICS/V2/2024) was published in May 2024 and effective from August 2024 (DoH, 2024). Key features:

- Applies to any entity handling health information, including healthcare facilities, payers, and healthcare technology and service providers.
- **Section A** covers governance: governance structure, risk management, Statement of Applicability, asset classification, compliance and audit.
- **Section B** contains control domains such as Human Resources Security, Asset Management, Physical and Environmental Security, Access Control, and Communications and Operations Management, among others.
- Controls are categorised as **Basic, Transitional, Advanced** and **Service Provider**, linked to the type and size of entity (for example, Advanced for hospitals with 21 or more beds and for payers).

For an entry-level analyst in an Abu Dhabi clinic, ADHICS V2 explains why you see access reviews, asset registers, awareness records and incident reports: these are the evidence auditors will ask for.

## 10.13 Security awareness practices

People remain a primary attack vector (Session 2). SY0-701 5.6 covers phishing campaigns (simulations, recognising and responding to phishing), anomalous behaviour recognition (risky, unexpected, unintentional), user guidance and training (policy/handbooks, situational awareness, insider threat, password management, removable media, social engineering, operational security, hybrid/remote work), and reporting and monitoring of the programme (initial and recurring), with development and execution phases (CompTIA, 2023).

A good programme measures outcomes, not attendance: phishing report rates, time to report, repeat-clicker trends, and incidents caused by user error. Training should be short, relevant, in the learner's language, and supportive rather than punitive, so staff report mistakes quickly.

## Case study: Careem data breach (2018)

Dubai-headquartered ride-hailing company Careem announced on 23 April 2018 that it had identified a cyber incident on 14 January 2018 involving unauthorised access to a computer system storing customer and captain (driver) account information. A company spokesperson said 14 million of its 20 million registered users were affected. Data included names, email addresses, phone numbers and trip data; Careem said it had no evidence that passwords or credit card numbers were compromised, and no evidence of fraud or misuse (Khaleej Times, 2018).

**GRC lessons:**

1. The roughly three-month gap between identification and public disclosure was widely discussed; today, breach notification duties such as PDPL Art. 9 (UAE Data Office) and GDPR Art. 33 (72 hours) make documented notification decisions a governance requirement.
2. Personal data inventories and classification determine who must be notified.
3. Incident response, legal and communications teams need pre-agreed decision authority (Session 9).

Note: the PDPL was not in force in 2018; the case illustrates why such laws were introduced, not a violation of them.

## 10.14 Common mistakes

- **Confusing policy and procedure.** Policies state *what* and *why*; procedures state *how*.
- **Thinking the custodian decides access.** The owner decides; the custodian implements.
- **Mixing ARO and EF.** EF is a percentage of the asset lost per event; ARO is events per year. "Once every 4 years" is ARO 0.25, not 4.
- **Forgetting the control cost** when judging cost-effectiveness.
- **Believing transfer removes accountability.** Insurance pays money; it does not satisfy the regulator or restore trust.
- **Accepting risk informally.** Acceptance must be documented and approved by the risk owner, with a review date.
- **Treating compliance as security.** Passing an audit shows controls existed at a point in time; it does not prove you are secure.
- **Assuming one framework fits all.** A UAE bank may need CBUAE requirements, PCI DSS for cards and ISO/IEC 27001 for certification at the same time; map controls once and reuse evidence.
- **Quoting law from blogs.** Always check the official legal text and seek legal advice for compliance decisions.

## 10.15 Key terms

| Term | Definition |
| --- | --- |
| Governance | Leadership direction, accountability and oversight of security |
| Policy / standard / procedure / guideline | Intent / measurable requirement / step-by-step how / recommendation |
| Data owner | Accountable for data, decides classification and access |
| Data controller / processor | Decides purpose and means of processing / processes on controller's behalf |
| Data custodian | Implements and operates controls for data |
| Risk appetite / tolerance | Risk willing to pursue / acceptable variation |
| Inherent / residual risk | Risk before / after controls |
| SLE | Single loss expectancy = AV × EF |
| ARO | Annualised rate of occurrence |
| ALE | Annualised loss expectancy = SLE × ARO |
| Risk register | Living record of identified risks, owners and treatments |
| Avoid / transfer / mitigate / accept | The four risk treatment strategies |
| SLA / MOU / MSA / SOW / NDA / BPA | Common third-party agreement types |
| Attestation | Formal statement that something is true |
| SoA | Statement of Applicability (ISO/IEC 27001, ADHICS) |
| ISMS | Information security management system |
| PDPL | UAE Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data |
| ADHICS V2 | Abu Dhabi Healthcare Information and Cyber Security Standard, version 2 (2024) |
| CBUAE / LFI | Central Bank of the UAE / licensed financial institution |

## 10.16 Security+ study roadmap

Cybersecurity 101 covers every SY0-701 domain at foundation depth; it is not full exam preparation. A realistic plan for a learner who studies about 8–10 hours a week is 8–10 weeks after this course:

| Weeks | Focus | Activities |
| --- | --- | --- |
| 1 | Plan | Download the official exam objectives; self-rate each objective red/amber/green |
| 2–3 | Domain 1 + 2 (General concepts; Threats) | Re-read Sessions 1–3, 7; flashcards for acronyms |
| 4–5 | Domain 3 (Architecture) | Sessions 5–6; draw network and cloud diagrams from memory |
| 6–7 | Domain 4 (Security operations, the largest domain) | Sessions 4, 8, 9; repeat labs; practise performance-based style tasks |
| 8 | Domain 5 (Program management) | Session 10; practise SLE/ALE calculations |
| 9–10 | Practice and review | Timed practice exams; review every wrong answer against the objectives |

**Which exam version?** Two versions overlap. CompTIA gives 17 November 2026 as the launch date of SY0-801 (Security+ V8) (CompTIA, n.d.-b). It says that SY0-701 (Security+ V7), the version this course follows, stays available until it retires: 11 June 2027 for the English exam and 13 August 2027 for translated exams (CompTIA, n.d.-a). These dates were checked on 24 December 2026 and can change. If you will not be ready before the retirement date, prepare for SY0-801. **Check CompTIA's official Security+ page before booking to decide which version to sit, and use the matching objectives document.**

## 10.17 Career paths and the NICE Framework

The NICE Workforce Framework for Cybersecurity describes work in terms of work roles and the tasks, knowledge and skills they need (Petersen et al., 2020). The roles below match the skills you practised in this course (NICE Framework Components v2.2.0; NIST, 2026):

| NICE work role | What the job looks like | Where this course touched it | Typical next steps |
| --- | --- | --- | --- |
| PD-WRL-001 Defensive Cybersecurity | SOC analyst monitoring alerts and defending networks | Sessions 5, 8 | Security+, then a SIEM vendor or analyst-level certification |
| PD-WRL-003 Incident Response | Responding to and containing incidents | Session 9 | IR tabletop practice, IR-focused training |
| PD-WRL-002 Digital Forensics | Collecting and analysing digital evidence | Session 9 | Forensics tools and courses |
| PD-WRL-006 Threat Analysis | Tracking threat actors, hunting | Sessions 2, 9 | MITRE ATT&CK, threat intelligence courses |
| PD-WRL-007 Vulnerability Analysis | Scanning, assessing and prioritising vulnerabilities | Session 7 | Hands-on labs, scanning tools |
| DD-WRL-001 Cybersecurity Architecture | Designing secure systems and networks | Sessions 5, 6 | Cloud provider security courses |
| OG-WRL-002 Cybersecurity Policy and Planning | Writing policies, strategy, plans | Session 10 | GRC training, ISO/IEC 27001 courses |
| OG-WRL-008 Privacy Compliance | Privacy programmes, PDPL/GDPR compliance | Session 10 | Privacy certifications and law courses |
| OG-WRL-012 Security Control Assessment | Testing whether controls work | Sessions 7, 10 | Audit and assessment practice |
| OG-WRL-016 Technology Program Auditing | IT/IS audits against standards and regulation | Session 10 | IT audit certifications, ADHICS/ISO audit experience |

Practical advice: build a portfolio from your lab worksheets (sanitised), write short blog posts on what you learned, join local security communities, and target entry roles (SOC analyst tier 1, IT auditor associate, GRC analyst, IT support with security duties). Your lab skills are only legal to practise on systems you own or are authorised to test.

## 10.18 Summary

- Governance sets direction, risk management treats uncertainty, compliance proves it.
- Policies (what/why) → standards (measurable) → procedures (how) → guidelines (optional).
- Owners decide; custodians implement; controllers decide purposes; processors act for controllers.
- SLE = AV × EF; ALE = SLE × ARO; a control is cost-justified if ALE reduction exceeds its annual cost.
- Treat risks by avoiding, transferring, mitigating or accepting, recorded in a risk register with an owner.
- NIST CSF 2.0 (6 Functions), ISO/IEC 27001:2022 (93 Annex A controls, 4 themes), PCI DSS v4.0.1 (12 requirements) serve different purposes.
- UAE context: PDPL (in force 2 January 2022; check Executive Regulations status), Federal Law No. 2 of 2019 for health data, CBUAE for financial institutions, ADHICS V2 for Abu Dhabi health entities.
- Check CompTIA's site to choose between SY0-701 and SY0-801, and use NICE work roles to plan your career.
- When you have finished this session's notes, Lab 10 and the Session 10 quiz, go to the **Final exam** module at the end of the course. It holds the 50-item final exam (three parts, pass mark 65%).

## References

Al Tamimi & Company. (2019). *The Federal Law regulating the use of information and communication technology in the UAE healthcare sector*. [https://www.tamimi.com/law-update-articles/the-federal-law-regulating-the-use-of-information-and-communication-technology-in-the-uae-healthcare-sector/](https://www.tamimi.com/law-update-articles/the-federal-law-regulating-the-use-of-information-and-communication-technology-in-the-uae-healthcare-sector/)

DLA Piper. (2025). *Data protection laws of the world: United Arab Emirates*. [https://www.dlapiperdataprotection.com/index.html?t=law&c=AE](https://www.dlapiperdataprotection.com/index.html?t=law&c=AE)

Bird & Bird. (2021). *How does the new UAE Federal Decree Law on Personal Data Protection compare against the GDPR?* [https://www.twobirds.com/en/insights/2021/uae/how-does-the-new-uae-federal-decree-law-on-personal-data-protection-compare-against-the-gdpr](https://www.twobirds.com/en/insights/2021/uae/how-does-the-new-uae-federal-decree-law-on-personal-data-protection-compare-against-the-gdpr)

Central Bank of the UAE. (n.d.). *CBUAE Rulebook*. [https://rulebook.centralbank.ae/](https://rulebook.centralbank.ae/)

Clyde & Co. (2022, March). *UAE updates cybercrime law*. [https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law](https://www.clydeco.com/en/insights/2022/03/uae-updates-cybercrime-law)

CompTIA. (2023). *CompTIA Security+ SY0-701 certification exam objectives* (Version 5.0). [https://www.comptia.org/certifications/security](https://www.comptia.org/certifications/security)

CompTIA. (n.d.-a). *Security+ certification*. Retrieved December 24, 2026, from [https://www.comptia.org/en-us/certifications/security/](https://www.comptia.org/en-us/certifications/security/)

CompTIA. (n.d.-b). *CompTIA Security+ V8*. [https://www.comptia.org/en/certifications/security/v8/](https://www.comptia.org/en/certifications/security/v8/)

Department of Health – Abu Dhabi. (2019). *Department of Health launches Abu Dhabi Healthcare Information and Cyber Security Standard*. [https://www.doh.gov.ae/en/news/department-of-health-launches-abu-dhabi-healthcare-information-and-cyber-security](https://www.doh.gov.ae/en/news/department-of-health-launches-abu-dhabi-healthcare-information-and-cyber-security)

Department of Health – Abu Dhabi. (2020). *DoH launches AAMEN audit programme*. [https://doh.gov.ae/en/news/DoH-launches-AAMEN-audit-programme](https://doh.gov.ae/en/news/DoH-launches-AAMEN-audit-programme)

Department of Health – Abu Dhabi. (2024). *Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS) V2* (DOH/SD/ICSO/ADHICS/V2/2024). [https://www.doh.gov.ae/-/media/78A323607B4C4ACAA58D0C9ACCFB3D59.ashx](https://www.doh.gov.ae/-/media/78A323607B4C4ACAA58D0C9ACCFB3D59.ashx)

European Parliament & Council of the European Union. (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation)*. [https://eur-lex.europa.eu/eli/reg/2016/679/oj](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

International Organization for Standardization. (2022). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. [https://www.iso.org/standard/27001](https://www.iso.org/standard/27001)

Khaleej Times. (2018, April 24). *Dubai's Careem admits to data breach of 14 million users*. [https://www.khaleejtimes.com/nation/dubai//dubais-careem-admits-to-data-breach-of-14-million-users](https://www.khaleejtimes.com/nation/dubai//dubais-careem-admits-to-data-breach-of-14-million-users)

MBG Corporate Services. (n.d.). *UAE Information Assurance Regulation assessment and reporting in line with a latest circular from CBUAE*. [https://mbgcorp.com/ae/insights/uae-information-assurance-regulation-assessment-and-reporting-in-line-with-a-latest-circular-from-cbuae](https://mbgcorp.com/ae/insights/uae-information-assurance-regulation-assessment-and-reporting-in-line-with-a-latest-circular-from-cbuae)

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). [https://doi.org/10.6028/NIST.CSWP.29](https://doi.org/10.6028/NIST.CSWP.29)

National Institute of Standards and Technology. (2026, April 28). *NICE releases NICE Framework Components v2.2.0*. [https://www.nist.gov/news-events/news/2026/04/nice-releases-nice-framework-components-v220](https://www.nist.gov/news-events/news/2026/04/nice-releases-nice-framework-components-v220)

Nelson, A., Rekhi, S., Souppaya, M., & Scarfone, K. (2025). *Incident response recommendations and considerations for cybersecurity risk management: A CSF 2.0 community profile* (NIST Special Publication 800-61 Rev. 3). National Institute of Standards and Technology. [https://doi.org/10.6028/NIST.SP.800-61r3](https://doi.org/10.6028/NIST.SP.800-61r3)

PCI Security Standards Council. (2024). *Payment Card Industry Data Security Standard: Requirements and testing procedures* (Version 4.0.1). [https://www.pcisecuritystandards.org/document_library/](https://www.pcisecuritystandards.org/document_library/)

Petersen, R., Santos, D., Wetzel, K., Smith, M., & Witte, G. (2020). *Workforce framework for cybersecurity (NICE Framework)* (NIST Special Publication 800-181 Rev. 1). National Institute of Standards and Technology. [https://doi.org/10.6028/NIST.SP.800-181r1](https://doi.org/10.6028/NIST.SP.800-181r1)

Sundaram, J. (2024). Navigating the ISO/IEC 27001:2022 transition: A 90-day challenge. *ISACA Journal, 3*. [https://www.isaca.org/resources/isaca-journal/issues/2024/volume-3/navigating-the-iso-iec-27001-2022-transition-a-90-day-challenge](https://www.isaca.org/resources/isaca-journal/issues/2024/volume-3/navigating-the-iso-iec-27001-2022-transition-a-90-day-challenge)

UAE Government. (2021). *Federal Decree-Law No. 45 of 2021 regarding the protection of personal data*. [https://uaelegislation.gov.ae/en/legislations/1972](https://uaelegislation.gov.ae/en/legislations/1972)

usd AG. (n.d.). *PCI DSS v4.0.1*. [https://www.usd.de/en/pci-payment-security/pci-dss-v4-0-1/](https://www.usd.de/en/pci-payment-security/pci-dss-v4-0-1/)

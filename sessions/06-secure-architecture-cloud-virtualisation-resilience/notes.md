# Session 06 notes

## Overview

Where systems run, and where data lives, changes who is responsible for securing them and which laws apply. This session compares architecture models (on-premises, cloud IaaS/PaaS/SaaS, hybrid, serverless, microservices and containers), explains the cloud shared responsibility model, and introduces the special security needs of IoT, OT/ICS/SCADA and embedded systems. Learners then classify data, protect it in its three states, and apply UAE data-sovereignty rules. The session closes with resilience: high availability, backups, RPO/RTO and recovery sites, illustrated by a data-centre fire in which some customers lost both production data and backups. In the lab, learners work through a shared-responsibility and classification case, then back up, damage and restore data on their Ubuntu VM.

- **SY0-701 objectives:** 3.1 (security implications of architecture models), 3.3 (concepts and strategies to protect data), 3.4 (importance of resilience and recovery in security architecture); RPO/RTO are introduced here and revisited under 5.2 (business impact analysis) in Session 10 (CompTIA, 2023).
- **NICE work roles (v2.2.0):** DD-WRL-001 Cybersecurity Architecture (introductory); OG-WRL-002 Cybersecurity Policy and Planning; PD-WRL-001 Defensive Cybersecurity.
- **Course learning outcomes:** CLO1 (explain core security principles and controls), CLO7 (relate governance and compliance frameworks, including UAE regulation, to everyday work).

## Learning Objectives

By the end of this session, learners will be able to:

- **6.1** **Differentiate** on-premises, IaaS, PaaS, SaaS, hybrid, serverless, microservice and container architectures and their security implications.
- **6.2** **Assign** security responsibilities between a cloud provider and a customer for a given service model using the shared responsibility model.
- **6.3** **Explain** why IoT, OT/ICS/SCADA and embedded systems need different security approaches from traditional IT.
- **6.4** **Classify** data by sensitivity and type, **select** protections for data at rest, in transit and in use, and **apply** UAE data-sovereignty rules to a hosting decision.
- **6.5** **Calculate** whether a backup and recovery design meets stated RPO/RTO targets and **justify** a backup strategy using the 3-2-1 rule.
- **6.6** **Perform** a file-level backup, integrity check and restore on a Linux VM using tar, sha256sum and rsync.

## Student Notes

### 6.1 Why architecture is a security decision

Every architecture choice moves risk around. Moving an email system to a SaaS (software as a service) provider removes the need to patch mail servers, but adds dependence on the provider, on identity controls and on the contract. Splitting an application into microservices makes it easier to scale, but multiplies the number of network connections that must be secured. Security professionals are rarely the ones who choose the architecture, but they must be able to explain its implications in plain language to the people who do. SY0-701 objective 3.1 lists these considerations as: **availability, resilience, cost, responsiveness, scalability, ease of deployment, risk transference, ease of recovery, patch availability, inability to patch, power and compute**, alongside the responsibility matrix and attack surface of each model (CompTIA, 2023).

### 6.2 On-premises, cloud and hybrid

**On-premises:** the organisation owns or leases the facility, hardware and software. It has full control and full responsibility, including power, cooling, physical security and hardware replacement.

**Cloud computing**, as defined by NIST, is "a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources... that can be rapidly provisioned and released with minimal management effort or service provider interaction" (Mell & Grance, 2011, p. 2). Its five essential characteristics are on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.

**Service models (Mell & Grance, 2011):**

| Model | The customer gets | Examples | The customer still manages |
| --- | --- | --- | --- |
| IaaS (infrastructure as a service) | Virtual machines, storage, networks | Amazon EC2, Azure Virtual Machines | Guest OS, patching, middleware, applications, data, identities, network rules |
| PaaS (platform as a service) | A managed runtime or database | Azure App Service, Google App Engine, managed databases | Application code, configuration, data, identities |
| SaaS (software as a service) | A finished application | Microsoft 365, Salesforce | Data, user accounts and access, configuration settings |

**Deployment models:** public cloud (shared by many customers), private cloud (one organisation), community cloud (a group with shared needs, e.g., government entities), and **hybrid** (a combination, typically on-premises plus public cloud). Hybrid adds security complexity: identities, logging and policies must work consistently across both sides. Many organisations also use several public clouds (**multi-cloud**), which reduces dependence on one provider but multiplies the configuration to secure.

**Third-party vendors** in the cloud stack (for example, a managed service provider operating your Azure tenant) extend your supply chain; they are covered in Session 10 under third-party risk.

### 6.3 The shared responsibility model

The single most important cloud security concept is that **the provider and the customer share security duties, and the split depends on the service model**. Amazon Web Services (AWS) summarises it as the provider being responsible for security "of" the cloud and the customer for security "in" the cloud (Amazon Web Services, n.d.). Microsoft makes the same point: in every model, the customer always retains responsibility for its data, endpoints, accounts and access management (Microsoft, 2026).

| Responsibility | On-prem | IaaS | PaaS | SaaS |
| --- | --- | --- | --- | --- |
| Data classification and accountability | Customer | Customer | Customer | Customer |
| Identities, accounts and access | Customer | Customer | Customer | Customer |
| Client endpoints | Customer | Customer | Customer | Customer |
| Application code and configuration | Customer | Customer | Customer (code) / Shared | Provider (code) / Customer (settings) |
| Network controls (security groups, firewalls) | Customer | Customer | Shared | Provider |
| Operating system patching | Customer | Customer | Provider | Provider |
| Physical hosts, network, data centre | Customer | Provider | Provider | Provider |

**Key rule:** responsibility for the data and for who can access it never transfers to the provider. A cloud provider can give you encryption, logging and MFA (multi-factor authentication) features, but you must switch them on and configure them.

**Worked example.** A clinic uses a SaaS appointment system. A receptionist's password is phished and the attacker exports 5,000 patient records. Whose failure is it? The provider ran the application correctly; the gap was in account protection (no MFA) and access rights (a receptionist could export everything). Both are customer responsibilities under every model.

**Common cloud risks** (for the exam and the job): misconfiguration (publicly readable storage buckets, open management ports), excessive permissions, weak identity protection, unencrypted data, missing logs, and unclear contracts on data location and backups (Cloud Security Alliance, 2024).

### 6.4 Infrastructure as code, serverless, microservices and containers

- **Infrastructure as code (IaC):** infrastructure is defined in text files (for example Terraform or AWS CloudFormation templates) and deployed automatically. Benefit: consistent, reviewable, repeatable builds. Risk: one insecure template is copied everywhere. Treat IaC like code: version control, peer review, automated security scanning.
- **Serverless (functions as a service):** the customer uploads small functions (for example AWS Lambda) that run on events; the provider manages servers entirely. Attack surface shifts to function code, permissions given to each function, and event inputs.
- **Microservices:** an application is split into many small services that talk via APIs (application programming interfaces). Benefits: independent scaling and deployment; a failure in one service need not stop the others. Risks: many more API endpoints to authenticate, authorise and monitor.
- **Virtualisation:** a **hypervisor** runs multiple virtual machines (VMs) on one physical host. **Type 1** (bare-metal, e.g., VMware ESXi, Microsoft Hyper-V) runs directly on hardware; **Type 2** (hosted, e.g., VirtualBox, which you use in this course) runs on top of a host operating system. Risks: **VM escape** (code in a guest breaks out to the hypervisor), **VM sprawl** (unmanaged, unpatched VMs) and **resource reuse** (data left in memory or disk reused by another tenant) (CompTIA, 2023).
- **Containers** (e.g., Docker) package an application with its libraries and share the host's OS kernel. They are lighter than VMs but isolation is weaker, because all containers depend on the same kernel. Key controls: trusted, scanned images; minimal base images; no containers running as root unless required; orchestration (Kubernetes) secured and segmented; secrets kept out of images (Souppaya et al., 2017).

|  | Virtual machine | Container |
| --- | --- | --- |
| Includes | Full guest OS | App plus libraries; shares host kernel |
| Start time | Minutes | Seconds |
| Isolation | Strong (hypervisor) | Weaker (kernel shared) |
| Typical risk | VM escape, sprawl | Vulnerable/untrusted images, privileged containers |

**Centralised versus decentralised** architecture also appears in SY0-701: centralised designs (one data centre, one identity provider) are easier to control but create single points of failure; decentralised designs are more resilient but harder to govern consistently (CompTIA, 2023).

### 6.5 IoT, OT/ICS/SCADA and embedded systems

**IoT (Internet of Things)** devices are network-connected sensors and appliances: cameras, smart TVs, building sensors, medical wearables. Typical weaknesses: default passwords, no update mechanism, weak encryption, long life without vendor support. Session 5 showed the Mirai botnet built from such devices.

**OT (operational technology)** refers to systems that monitor and control physical processes. It includes **ICS (industrial control systems)**, **SCADA (supervisory control and data acquisition)** systems that supervise geographically spread assets such as pipelines and power grids, **PLCs (programmable logic controllers)** and **SIS (safety instrumented systems)**, which automatically shut a process down to prevent harm (Stouffer et al., 2023).

Why OT security differs from IT:

| Aspect | Typical IT | Typical OT |
| --- | --- | --- |
| Top priority | Confidentiality | Safety and availability |
| System life | 3–5 years | Often 10–15 years and sometimes longer; an OT system's lifespan can exceed 20 years (Stouffer et al., 2023) |
| Patching | Monthly, automated | Rare; needs vendor approval and plant downtime |
| Impact of failure | Data loss, outage | Physical damage, injury, environmental harm |
| Scanning | Routine | Active scans can crash fragile devices; prefer passive monitoring |

Key OT controls: strict segmentation between IT and OT (often using a layered model with an industrial DMZ, a demilitarised zone between the IT and OT networks), air gaps or one-way data diodes where appropriate, passive network monitoring, strict remote-access control through jump hosts, and compensating controls where patching is impossible (Stouffer et al., 2023).

**Embedded systems and RTOS (real-time operating systems)** are computers built into a product (a car's braking controller, an infusion pump, a smart meter). They often have limited CPU, memory and power, which constrains encryption and logging, and they may be impossible to patch in the field. Typical **constraints** are power, compute, network, cryptographic capability, inability to patch, authentication, range, cost and implied trust; SY0-701 objective 3.1 names power, compute and inability to patch among its architecture considerations (CompTIA, 2023).

> **Real-world case (OT): TRITON/TRISIS at a Saudi petrochemical plant (2017)** In December 2017, FireEye Mandiant reported an intrusion at a critical infrastructure organisation in which attackers deployed malware they named TRITON, built to reprogram Triconex safety instrumented system controllers. Some SIS controllers entered a failed-safe state, which automatically shut the industrial process down; Mandiant assessed with moderate confidence that the attacker inadvertently caused the shutdown while developing the ability to cause physical damage (Johnson et al., 2017). The New York Times later reported that the targeted facility was a petrochemical plant in Saudi Arabia (Perlroth & Krauss, 2018). **Lesson:** in OT, the goal of an attacker may be physical harm, and the safety systems themselves can be targeted. The attackers reached the SIS through an engineering workstation, which shows why IT/OT segmentation and strict control of engineering access matter.

### 6.6 Data types and classification

Before data can be protected, it must be known and labelled. **Data classification** assigns each data set a sensitivity level that drives the controls applied to it. A common commercial scheme:

| Level | Meaning | Examples | Typical controls |
| --- | --- | --- | --- |
| Public | Approved for anyone | Clinic opening hours, published price list | Integrity protection only |
| Internal | For staff; low harm if leaked | Internal phone list, policies | Access limited to staff |
| Confidential | Significant harm if leaked | Contracts, financial records, source code | Need-to-know access, encryption, DLP (data loss prevention) |
| Restricted / Secret | Severe harm; often regulated | Patient health records, card data, credentials | Strong encryption, MFA, logging, data-residency rules |

Government schemes often use labels such as *Public, Sensitive, Confidential, Secret* or *Top Secret*; the names vary by organisation, so always use your organisation's policy.

**Data types** in SY0-701 (CompTIA, 2023):

- **Regulated** data (subject to law or industry rules): health data, payment card data, personal data.
- **PII (personally identifiable information)** and **PHI (protected health information)**.
- **Financial information**, **intellectual property**, **trade secrets**, **legal information**.
- **Human-readable versus non-human-readable** (for example, data encoded in a barcode or binary format still needs protecting).

**Roles** (expanded in Session 10): the **data owner** (a senior business person accountable for the data and its classification) and the **data custodian** (IT staff who implement the controls).

### 6.7 Data states and protection methods

Data exists in three states, and each needs its own protection (CompTIA, 2023):

| State | Meaning | Protections |
| --- | --- | --- |
| **At rest** | Stored on disk, database, backup media, cloud storage | Full-disk encryption, database/file encryption, access control, secure key management |
| **In transit (in motion)** | Moving across a network | TLS, VPN/IPsec, SSH/SFTP (Session 5) |
| **In use** | Loaded in memory and being processed | Access control, memory protection, secure enclaves / confidential computing |

Other data-protection methods covered in SY0-701 objective 3.3 (several were introduced in Session 3):

- **Encryption** and **hashing** (Session 3).
- **Masking:** hides part of the data (`**** **** **** 1234`).
- **Tokenisation:** replaces sensitive data with a random token; the mapping is held in a secure vault. Widely used for payment cards.
- **Obfuscation**, **segmentation** of data stores, and **permission restrictions**.
- **Geographic restrictions** and **geolocation** controls: limiting where data may be stored or accessed from.

### 6.8 Data sovereignty and residency: the UAE context

**Data sovereignty** means data is subject to the laws of the country where it is located. **Data residency (localisation)** is a requirement that certain data be stored, or processed, within a specific jurisdiction. When you choose a cloud region, you are also choosing which laws apply.

Key UAE rules at foundation level (always check the current official text before advising):

| Instrument | Scope | Data-location effect |
| --- | --- | --- |
| Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data (PDPL) | Personal data processed in the UAE (the law lists exclusions, e.g., government data and health or banking data covered by their own legislation) | Cross-border transfer is allowed to countries with adequate protection, or otherwise under listed conditions such as contractual safeguards or the data subject's express consent (United Arab Emirates, 2021b). Check the official text and any Executive Regulations or UAE Data Office guidance before advising |
| Federal Law No. 2 of 2019 on the use of ICT in health fields | Health data and information in the UAE | Article 13: health data may not be stored, processed, generated or transferred outside the State except in cases set by decision of the health authority in coordination with the Ministry (United Arab Emirates, 2019) |
| Ministerial Resolution No. 51 of 2021 (Ministry of Health and Prevention) | Exceptions to the health-data rule | Lists exceptions such as treatment abroad, overseas laboratory samples, approved research and insurance, subject to conditions such as patient consent, encryption and keeping a copy in the UAE (Al Tamimi & Company, 2021) |
| Department of Health – Abu Dhabi (DoH) Circular No. 147 of 2022 | Abu Dhabi licensed healthcare entities | Required ADHICS compliance certification and, as reported at the time, restricted transmission of health data outside the UAE, including through cloud services (Habib Al Mulla & Partners, 2022). The current cloud rules are in ADHICS V2 (next row) |
| ADHICS V2 (2024), the current Abu Dhabi Healthcare Information and Cyber Security Standard | Abu Dhabi licensed healthcare entities | Control DP 1.4 requires that health information and its copies in any form (including encrypted or de-identified) are not stored, processed or transferred outside the UAE, with exemptions approved by entity management and then by DoH; control CS 1.2 requires cloud environments, including backup and disaster recovery, to be physically hosted within the UAE (Department of Health – Abu Dhabi, 2024) |
| CBUAE (Central Bank of the UAE) Retail Payment Services and Card Schemes Regulation (Circular No. 15/2021) | Licensed payment service providers | Reported to require personal and payment data to be stored and maintained in the UAE (Clifford Chance, 2021). Check the current CBUAE Rulebook for the exact provision before quoting it |
| DIFC (Dubai International Financial Centre) Data Protection Law No. 5 of 2020; ADGM (Abu Dhabi Global Market) Data Protection Regulations 2021 | Entities in those financial free zones | Own data-protection regimes with their own transfer rules |

**Practical implications for a security analyst:**

1. Ask "which data, and which law?" before any cloud migration. A UAE clinic's patient records fall under the health-data law and DoH rules, not just the PDPL.
2. Many hyperscale providers now operate UAE regions, which helps meet residency rules, but residency also covers **backups, disaster-recovery copies, logs and support access**. A backup replicated to Europe can breach a localisation rule even if the primary copy is in Abu Dhabi.
3. The UAE Cyber Security Council has published a National Cloud Security Policy covering both cloud customers and providers, including data protection and data location (UAE Cyber Security Council, n.d.).

### 6.9 Resilience and high availability

**Resilience** is the ability to keep operating, or recover quickly, when something fails. Availability is the "A" in the CIA triad, and in a hospital or a payment network it can be a safety and a financial issue.

- **High availability (HA):** designing to minimise downtime, often expressed as a percentage ("five nines" = 99.999% uptime, roughly five minutes of downtime a year).
- **Single point of failure (SPOF):** any component whose failure stops the service. Resilience design removes SPOFs.
- **Load balancing:** spreads traffic across several active servers (**active-active**).
- **Clustering / failover:** a standby server takes over when the primary fails (**active-passive**).
- **Redundancy** at every layer: multiple power supplies, RAID (redundant array of independent disks), dual network links, **UPS (uninterruptible power supply)** for short outages and **generators** for long ones (CompTIA, 2023).
- **Platform diversity / multi-cloud:** using different vendors or technologies so that one flaw or outage does not hit everything.
- **Capacity planning** for people, technology and infrastructure.

Note: **RAID is not a backup.** Mirroring copies an accidental deletion or ransomware encryption to the second disk instantly.

### 6.10 Backups and the 3-2-1 rule

A **backup** is a separate copy of data that can be restored if the original is lost, corrupted or encrypted.

| Type | What it copies | Restore needs | Trade-off |
| --- | --- | --- | --- |
| Full | Everything | The full backup only | Slowest to create, simplest to restore |
| Incremental | Changes since the last backup of any type | Last full + every incremental since | Fastest to create, slowest restore |
| Differential | Changes since the last full | Last full + latest differential | Middle ground |
| Snapshot | Point-in-time state of a VM or volume | The snapshot (and usually the base disk) | Very fast; usually on the same storage, so not a backup on its own |
| Replication / journaling | Continuous copy to another system | The replica | Near-zero data loss, but also replicates corruption or deletion |

**The 3-2-1 rule:** keep at least **3** copies of data, on **2** different types of media or storage, with **1** copy off-site (Ruggiero & Heckathorn, 2012). Modern ransomware guidance adds an **offline or immutable** copy that an attacker with administrator rights cannot delete or encrypt (CISA et al., 2023). This is sometimes written as 3-2-1-1-0: one immutable/offline copy and zero errors on restore testing.

Other backup good practice:

- **Encrypt** backups (they contain everything) and protect the keys separately.
- **Test restores** regularly; an untested backup is a hope, not a control.
- **Verify integrity** with hashes (as in Lab 3 and Lab 6).
- Respect **data residency**: off-site copies must still be in a permitted jurisdiction (Section 6.8).
- Document **frequency** and **retention**; for UAE health records, Article 20 of Federal Law No. 2 of 2019 requires health information to be kept for a period commensurate with need and no less than 25 years from the date of the last health procedure (United Arab Emirates, 2019).

### 6.11 RPO, RTO and recovery sites

Two metrics drive backup and recovery design (Swanson et al., 2010):

- **RPO (recovery point objective):** the maximum acceptable amount of data loss, measured in time. "RPO = 4 hours" means you must never lose more than 4 hours of data, so backups or replication must happen at least every 4 hours.
- **RTO (recovery time objective):** the maximum acceptable time to restore the service after a disruption.
- Related terms: **MTD (maximum tolerable downtime)** is the absolute limit the business can survive; RTO must be shorter. **MTTR (mean time to repair)** and **MTBF (mean time between failures)** describe reliability.

**Worked example.** A pharmacy's dispensing system has RPO = 1 hour and RTO = 4 hours. Current design: nightly full backup at 02:00 to a tape stored on-site; restore takes 6 hours.

- RPO check: if the server fails at 17:00, data since 02:00 (15 hours) is lost. **Fails RPO.** Fix: hourly incrementals or database log shipping.
- RTO check: 6-hour restore > 4-hour RTO. **Fails RTO.** Fix: a warm standby or a cloud recovery site that can be activated in under 4 hours.
- 3-2-1 check: one copy on-site tape plus production = 2 copies, 1 media type besides disk, no off-site copy. **Fails.** Fix: add an encrypted off-site/cloud copy in a UAE region.

**Recovery sites** (CompTIA, 2023):

| Site | State | Recovery speed | Cost |
| --- | --- | --- | --- |
| Hot | Fully equipped, data near real-time, ready to run | Minutes to hours | Highest |
| Warm | Hardware in place, data needs loading | Hours to days | Medium |
| Cold | Space and power only | Days to weeks | Lowest |
| Cloud-based DR (disaster recovery) | Infrastructure provisioned on demand | Varies by design | Pay-as-you-go |

**Geographic dispersion:** recovery sites should be far enough away not to share the same disaster (flood, fire, power grid), yet within permitted jurisdictions for regulated data. **Testing** methods include tabletop exercises, failover tests, simulations and parallel processing (CompTIA, 2023); Session 9 runs a tabletop. **COOP (continuity of operations planning)** keeps essential functions running, including manual workarounds (for example, paper prescriptions during an EMR outage).

> **Real-world case: OVHcloud Strasbourg data-centre fire (March 2021)**
>
> On 10 March 2021, a fire at OVHcloud's Strasbourg campus in France destroyed the SBG2 data centre and destroyed part of SBG1; power was cut across the site, so services in SBG3 and SBG4 were also disrupted. OVHcloud's incident notice advised customers with production in Strasbourg to activate their business recovery plans (Sharwood, 2021; Mellor, 2023). Many websites and services hosted there went offline, and some customers found that their backups had been stored on the same campus as their production servers and were lost too.
>
> Two customers later sued in the Commercial Court of Lille Métropole. In one case the production server was in SBG1 and its backups in SBG2; in the other, the backup system was in the same building as the production server, although the contract described the backup option as physically isolated from the server's infrastructure. The court ruled against OVHcloud in both cases, awarding €153,837 and €101,102 respectively; OVHcloud was reported to be appealing (Mellor, 2023).
>
> **Lessons:**
>
> 1. "Off-site" must mean a different building and, ideally, a different region; check where backups physically live.
>
> 2. Shared responsibility applies to backups too: read the contract and verify the provider's claims.
>
> 3. Geographic dispersion and restore testing are not optional extras.
>
> 4. In the UAE, the "different region" must also satisfy data-residency rules, for example two separate UAE locations for regulated health data.
>
> **Discussion:** You are the security lead for an Abu Dhabi clinic hosting its EMR with a single local provider. What three questions would you ask the provider tomorrow?

### 6.12 Common mistakes

- Believing that "the cloud provider handles security", forgetting that identity, data and configuration always stay with the customer.
- Leaving cloud storage publicly accessible or management ports open to the internet.
- Treating VM snapshots, RAID or replication as backups.
- Storing backups in the same building, account or domain as production (ransomware and fire both reach them).
- Never testing a restore until a real incident.
- Picking a cloud region on price alone without checking data-residency rules, including where backups and logs replicate.
- Running containers as root and pulling unverified images from public registries.
- Actively scanning fragile OT devices with IT tools.
- Classifying data once and never reviewing it, or having a classification policy nobody labels against.

### 6.13 Key terms

| Term | Definition |
| --- | --- |
| IaaS / PaaS / SaaS | Cloud service models: infrastructure, platform, software |
| Shared responsibility model | Division of security duties between cloud provider and customer |
| Hybrid cloud | Combination of on-premises/private and public cloud |
| Serverless | Event-driven functions where the provider manages all servers |
| Container | Packaged app sharing the host OS kernel |
| Hypervisor (Type 1/Type 2) | Software running VMs on bare metal / on a host OS |
| VM escape | Attack breaking out of a VM to the hypervisor or host |
| OT / ICS / SCADA | Technology controlling physical processes |
| SIS | Safety instrumented system that shuts down a process to prevent harm |
| Data classification | Labelling data by sensitivity to drive controls |
| Data at rest / in transit / in use | The three data states |
| Tokenisation | Replacing sensitive data with a non-sensitive token |
| Data sovereignty | Data is subject to the laws of where it is located |
| Data residency | Requirement to store/process data in a specific jurisdiction |
| High availability | Design that minimises downtime |
| 3-2-1 rule | Three copies, two media types, one off-site |
| RPO | Maximum acceptable data loss, measured in time |
| RTO | Maximum acceptable time to restore service |
| Hot / warm / cold site | Recovery sites in decreasing readiness and cost |

### 6.14 Summary

- Architecture choices shift responsibility, attack surface and recovery options.
- In every cloud model, the customer keeps responsibility for data, identities, access and configuration.
- Containers and serverless move risk to images, code and permissions; VMs carry escape and sprawl risks.
- OT prioritises safety and availability; segment it, monitor passively and use compensating controls.
- Classify data, protect each state, and know which UAE law governs where it can live.
- Resilience needs HA, tested backups following 3-2-1 (plus an offline/immutable copy) and designs that meet RPO/RTO.
- Off-site means genuinely separate, and still within permitted jurisdictions.

## References

Al Tamimi & Company. (2021, June 29). *Health data transfers outside the UAE*. https://www.tamimi.com/news/health-data-transfers-outside-the-uae/

Amazon Web Services. (n.d.). *Shared responsibility model*. Retrieved October 10, 2026, from https://aws.amazon.com/compliance/shared-responsibility-model/

Clifford Chance. (2021, November). *Data protection in the UAE: A year in review*. https://www.cliffordchance.com/insights/resources/blogs/talking-tech/en/articles/2021/11/data-protection-in-the-uae.html

Cloud Security Alliance. (2024). *Top threats to cloud computing 2024*. https://cloudsecurityalliance.org/artifacts/top-threats-to-cloud-computing-2024

CompTIA. (2023). *CompTIA Security+ SY0-701 exam objectives* (Version 5.0). https://www.comptia.org/certifications/security

Cybersecurity and Infrastructure Security Agency, Federal Bureau of Investigation, National Security Agency, & Multi-State Information Sharing and Analysis Center. (2023). *#StopRansomware guide*. https://www.cisa.gov/resources-tools/resources/stopransomware-guide

Department of Health – Abu Dhabi. (2024). *Abu Dhabi Healthcare Information and Cyber Security Standard (ADHICS) V2* (DOH/SD/ICSO/ADHICS/V2/2024). https://www.doh.gov.ae/-/media/78A323607B4C4ACAA58D0C9ACCFB3D59.ashx

Habib Al Mulla & Partners. (2022). *UAE: Abu Dhabi Department of Health requires licensed entities to comply with strict data localization requirements*. Baker McKenzie InsightPlus, via Global Compliance News. https://www.globalcompliancenews.com/2022/10/07/https-insightplus-bakermckenzie-com-bm-data-technology-uae-abu-dhabi-department-of-health-requires-licensed-entities-to-comply-with-strict-data-localization-requirements_09222022/

Johnson, B., Caban, D., Krotofil, M., Scali, D., Brubaker, N., & Glyer, C. (2017, December 14). *Attackers deploy new ICS attack framework "TRITON" and cause operational disruption to critical infrastructure*. Mandiant (FireEye). https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton

Mell, P., & Grance, T. (2011). *The NIST definition of cloud computing* (NIST Special Publication 800-145). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-145

Mellor, C. (2023, March 23). *OVHcloud must pay damages for lost backup data*. Blocks & Files. https://www.blocksandfiles.com/data-protection/2023/03/23/ovhcloud-must-pay-damages-for-lost-backup-data/1594496

Microsoft. (2026). *Shared responsibility in the cloud*. Microsoft Learn. https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility

Perlroth, N., & Krauss, C. (2018, March 15). A cyberattack in Saudi Arabia had a deadly goal. Experts fear another try. *The New York Times*. https://www.nytimes.com/2018/03/15/technology/saudi-arabia-hacks-cyberattacks.html

Ruggiero, P., & Heckathorn, M. A. (2012). *Data backup options*. United States Computer Emergency Readiness Team. https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf

Sharwood, S. (2021, March 10). OVH data centre destroyed by fire in Strasbourg – all services unavailable. *The Register*. https://www.theregister.com/2021/03/10/ovh_strasbourg_fire/

Souppaya, M., Morello, J., & Scarfone, K. (2017). *Application container security guide* (NIST Special Publication 800-190). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-190

Stouffer, K., Pease, M., Tang, C., Zimmerman, T., Pillitteri, V., Lightman, S., Hahn, A., Saravia, S., Sherule, A., & Thompson, M. (2023). *Guide to operational technology (OT) security* (NIST Special Publication 800-82 Rev. 3). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-82r3

Swanson, M., Bowen, P., Phillips, A. W., Gallup, D., & Lynes, D. (2010). *Contingency planning guide for federal information systems* (NIST Special Publication 800-34 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-34r1

UAE Cyber Security Council. (n.d.). *National cloud security policy*. UAE Government Portal. Retrieved October 10, 2026, from https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/National-Cloud-Security-Policy

United Arab Emirates. (2019). *Federal Law No. 2 of 2019 on the use of information and communication technology in health fields* \[Official English translation; the Arabic text prevails]. Emirates Health Services. Retrieved October 12, 2026, from https://www.ehs.gov.ae/app_content/legislations/php-law-en-77/files/basic-html/page5.html (Article 13) and https://www.ehs.gov.ae/app_content/legislations/php-law-en-77/files/basic-html/page7.html (Article 20)

United Arab Emirates. (2021a). *Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes*. https://uaelegislation.gov.ae/en/legislations/1526

United Arab Emirates. (2021b). *Federal Decree-Law No. 45 of 2021 on the protection of personal data*. https://uaelegislation.gov.ae/en/legislations/1972

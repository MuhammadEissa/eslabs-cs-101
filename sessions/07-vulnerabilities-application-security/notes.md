# Session 07 notes

## Overview

Most successful attacks still begin with a weakness that was already known: an unpatched server, a default password, or an application that trusts its input. This session teaches learners to think like defenders who find and fix weaknesses before attackers use them. It starts with the main vulnerability types in SY0-701 (operating system, application, web, hardware, virtualisation, cloud, supply chain, cryptographic, misconfiguration, mobile and zero-day). Learners then study the OWASP Top 10:2025 and the most common application flaws: injection, cross-site scripting (XSS), cross-site request forgery (CSRF), buffer overflows and race conditions. For each flaw they learn what it is, why it happens, how it is found, what damage it causes and how to fix it, using vulnerable-versus-fixed code. The second half covers the vulnerability management lifecycle: identification, CVE and CWE identifiers, CVSS v3.1 and v4.0 scoring, prioritisation with CISA's Known Exploited Vulnerabilities (KEV) catalog and the Exploit Prediction Scoring System (EPSS), patching, exceptions and validation. The real-world case is the 2023 mass exploitation of MOVEit Transfer by the CL0P ransomware gang. In the lab, learners map OWASP Juice Shop challenge categories to the Top 10 and to preventive controls, read real NVD vector strings, and write a prioritised remediation plan.

This is a **defender-focused** session. It explains vulnerability classes conceptually and shows how to fix them. It does not teach exploitation, and the lab does not require learners to attack anything.

- **SY0-701 objectives:** 2.3 (explain various types of vulnerabilities), 2.5 (explain the purpose of mitigation techniques used to secure the enterprise), 4.3 (explain various activities associated with vulnerability management) (CompTIA, 2023). CSRF and other request-forgery attacks are listed by CompTIA under 2.4 (application attacks: forgery), so the CSRF exam-bank item is labelled 2.4.
- **NICE work role (v2.2.0):** PD-WRL-007 Vulnerability Analysis; supporting PD-WRL-001 Defensive Cybersecurity.
- **Course learning outcome:** CLO5 (analyse logs, network traffic and vulnerability data to detect and prioritise security issues).

## Learning Objectives

By the end of this session, learners will be able to:

- **7.1** **Differentiate** the vulnerability types listed in SY0-701 (OS, application, web, hardware, virtualisation, cloud, supply chain, cryptographic, misconfiguration, mobile, zero-day) and give an example of each.
- **7.2** **Explain** the cause, detection, impact and remediation of injection, XSS, CSRF, buffer overflow and race-condition vulnerabilities, and **identify** the fix in a vulnerable-versus-fixed code pair.
- **7.3** **Map** application weaknesses to the OWASP Top 10:2025 categories and to the defensive control that prevents each.
- **7.4** **Describe** the vulnerability management lifecycle, including identification methods, confirmation (false positives and negatives), remediation options, exceptions and validation.
- **7.5** **Interpret** a CVSS v3.1 vector string metric by metric and **explain** why scores for the same CVE can differ between sources.
- **7.6** **Prioritise** vulnerability findings using CVSS, CISA KEV status, EPSS, asset criticality and exposure, and **justify** an exception with compensating controls.

## Student Notes

### 7.1 Vulnerabilities, threats and risk

A **vulnerability** is a weakness in a system, application, process or configuration that a threat could exploit. A **threat** is anything that could exploit it (Session 2), and **risk** combines the likelihood that this happens with its impact. An **exploit** is the technique or code that takes advantage of a vulnerability. Defenders cannot control threat actors, but they can control vulnerabilities, which is why vulnerability management is one of the most valuable routine activities in security operations. The CIS Critical Security Controls make it a dedicated control: Control 7, Continuous Vulnerability Management, alongside Control 16, Application Software Security (Center for Internet Security \[CIS\], 2024).

Two identifier systems give every weakness a common name:

- **CVE (Common Vulnerabilities and Exposures):** an ID for one specific vulnerability in one product, for example CVE-2021-44228 in Apache Log4j. IDs are assigned by **CNAs (CVE Numbering Authorities)**, often the vendor itself (CVE Program, n.d.).
- **CWE (Common Weakness Enumeration):** an ID for a *class* of weakness, for example CWE-89 (SQL injection) or CWE-125 (out-of-bounds read) (MITRE, n.d.). Many CVEs share the same CWE.

The **NVD (National Vulnerability Database)**, run by NIST (the US National Institute of Standards and Technology), enriches CVE records with CVSS scores, CWE mappings and affected-product data.

### 7.2 Types of vulnerabilities (SY0-701 2.3)

| Type | What goes wrong | Example | Typical mitigation |
|---|---|---|---|
| Operating system | Flaws in OS code or services | SMBv1 flaw in Windows (CVE-2017-0144, EternalBlue) | Patch management, disable unused services |
| Application | Flaws in software logic or memory handling: buffer overflow, memory injection, race conditions, malicious updates | Log4Shell in the Log4j library (CVE-2021-44228) | Secure coding, patching, dependency management |
| Web-based | Flaws in web apps: SQL injection, XSS | MOVEit Transfer SQL injection (CVE-2023-34362) | Parameterised queries, output encoding, WAF (web application firewall) |
| Hardware | Firmware flaws, end-of-life (EOL) and legacy devices that no longer get updates | Unsupported network appliance | Firmware updates, replacement plans, segmentation |
| Virtualisation | VM escape, resource reuse (Session 6) | Guest breaks out to hypervisor | Hypervisor patching, isolation |
| Cloud-specific | Misconfigured storage, weak identity, exposed APIs | Publicly readable storage bucket | Configuration baselines, CSPM (cloud security posture management), MFA (multifactor authentication) |
| Supply chain | Weakness introduced by a service, hardware or software provider | Compromised software update; vulnerable open-source component | Vendor risk management, SBOM, code signing |
| Cryptographic | Weak or broken algorithms, poor key management, implementation bugs | Heartbleed in OpenSSL (CVE-2014-0160) | Current libraries and protocols (Session 3) |
| Misconfiguration | Insecure settings: default passwords, open ports, verbose errors | Admin console exposed to the internet | Hardening baselines, configuration management |
| Mobile device | Side loading apps, jailbreaking/rooting | App installed from unofficial source | MDM (mobile device management) policy (Session 8) |
| Zero-day | Vulnerability exploited before a patch exists or is widely known | Several KEV entries were exploited before vendor fixes | Defence in depth, monitoring, rapid response |

(CompTIA, 2023)

Key definitions:

- **EOL (end-of-life):** the vendor no longer sells or supports a product; **EOSL (end-of-service-life)** means no more patches. An EOL system will accumulate vulnerabilities that are never fixed.
- **SBOM (software bill of materials):** a list of all components and libraries inside a piece of software. It lets an organisation answer "are we affected?" within hours when a library flaw such as Log4Shell is announced.
- **Zero-day:** strictly, a vulnerability unknown to the vendor or without an available patch at the time it is exploited. Defence relies on layered controls, monitoring and fast emergency patching once a fix appears.

### 7.3 The OWASP Top 10:2025

The **OWASP (Open Worldwide Application Security Project)** Top 10 is an awareness document listing the most critical web application security risk categories. The 2025 edition was released in late 2025 (first as a release candidate for community feedback) and is now presented on the OWASP site as the current release (OWASP Foundation, 2025). It replaces the 2021 edition, which most training material still cites.

| ID | Category (2025) | Change from 2021 | Core preventive control |
|---|---|---|---|
| A01 | Broken Access Control | Still #1; now includes SSRF (server-side request forgery) | Deny by default; enforce authorisation on the server for every request |
| A02 | Security Misconfiguration | Up from #5 | Hardened, repeatable configuration baselines |
| A03 | Software Supply Chain Failures | Expands 2021's "Vulnerable and Outdated Components" | Component inventory (SBOM), trusted sources, timely updates |
| A04 | Cryptographic Failures | Down from #2 | Strong current algorithms, TLS everywhere, key management |
| A05 | Injection | Down from #3; includes XSS | Parameterised queries, input validation, output encoding |
| A06 | Insecure Design | Down from #4 | Threat modelling, secure design patterns |
| A07 | Authentication Failures | Renamed from "Identification and Authentication Failures" | MFA, rate limiting, secure session management |
| A08 | Software or Data Integrity Failures | Same position | Code signing, integrity checks, safe deserialisation |
| A09 | Security Logging and Alerting Failures | Renamed from "...Monitoring Failures" | Log security events and alert on them |
| A10 | Mishandling of Exceptional Conditions | New | Handle errors safely; fail closed; no sensitive detail in errors |

(OWASP Foundation, 2025)

Two points to remember: the Top 10 is a list of risk **categories**, not individual bugs; and it is an awareness starting point, not a complete standard. For full verification requirements, OWASP publishes the ASVS (Application Security Verification Standard).

### 7.4 Injection (OWASP A05)

**What it is.** Injection happens when an application builds a command or query by joining untrusted input directly into it, so that the interpreter (a database, an operating-system shell, an LDAP (Lightweight Directory Access Protocol) directory) treats part of the input as code instead of data. SQL injection (CWE-89) is the best-known form; OS command injection (CWE-77/78) is another.

**Why it happens.** Developers concatenate strings to build queries because it is quick, and the interpreter cannot tell which part came from the user.

**How it is detected.** Static application security testing (SAST) tools flag string-built queries in source code; dynamic application security testing (DAST) scanners and penetration testers probe running applications in authorised tests; WAF (web application firewall) and database logs may show malformed queries and unusual error rates.

**Impact.** Reading or changing database contents, bypassing login, and in some cases executing commands on the server. MOVEit Transfer (Section 7.11) shows how a single SQL injection flaw led to mass data theft (CISA & FBI, 2023).

**How to fix it.** The primary defence is **parameterised queries (prepared statements)**, which send the query structure and the data separately so the data can never change the structure. Supporting defences are **allow-list input validation**, **least-privilege database accounts** and safe framework APIs (OWASP Cheat Sheet Series, n.d.-c).

Vulnerable (Python, illustrative):

```python
# VULNERABLE: user input is joined into the SQL text
def find_order(db, order_id):
    query = "SELECT * FROM orders WHERE id = '" + order_id + "'"
    return db.execute(query).fetchall()
```

Fixed:

```python
# FIXED: parameterised query; the driver passes order_id strictly as data
def find_order(db, order_id):
    if not order_id.isdigit():          # allow-list validation: digits only
        raise ValueError("invalid order id")
    query = "SELECT * FROM orders WHERE id = ?"
    return db.execute(query, (order_id,)).fetchall()
```

For OS commands, avoid calling a shell at all; use a library function, or pass arguments as a list without shell interpretation.

### 7.5 Cross-site scripting (XSS) (OWASP A05)

**What it is.** XSS (CWE-79) happens when an application includes untrusted data in a web page without encoding it, so the victim's browser runs it as script in the context of the trusted site. Three forms:

- **Reflected:** input from the current request is echoed straight back in the response.
- **Stored (persistent):** input is saved (for example in a product review) and shown to every later visitor.
- **DOM-based:** client-side JavaScript writes untrusted data into the page itself.

**Impact.** Script running in the user's session can read data shown on the page, perform actions as the user, steal session tokens that are not protected, or display a fake login form.

**How to fix it.**

1. **Context-aware output encoding:** encode data for where it is placed (HTML body, attribute, JavaScript, URL). Modern frameworks (React, Angular, Django and Jinja2 templates) encode by default; problems arise when developers bypass this.
2. **Safe DOM APIs:** use `textContent` rather than `innerHTML` for untrusted data.
3. **Content Security Policy (CSP):** an HTTP response header telling the browser which script sources are allowed, which limits damage if encoding is missed.
4. **HttpOnly cookies**, so script cannot read session cookies (OWASP Cheat Sheet Series, n.d.-b).

Vulnerable (JavaScript):

```javascript
// VULNERABLE: untrusted text is parsed as HTML
const name = new URLSearchParams(location.search).get("name");
document.getElementById("greeting").innerHTML = "Welcome, " + name;
```

Fixed:

```javascript
// FIXED: textContent treats the value as plain text, never as markup
const name = new URLSearchParams(location.search).get("name") || "guest";
document.getElementById("greeting").textContent = "Welcome, " + name;
```

Example defensive header (set on the server):

```text
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

### 7.6 Cross-site request forgery (CSRF)

**What it is.** CSRF (CWE-352) tricks a logged-in user's browser into sending an unwanted request (for example, "change email address") to a site where the user is authenticated. The browser automatically attaches the session cookie, so the site cannot tell the request was not intended. In OWASP terms it is an access-control weakness: CWE-352 is mapped to A01:2025 Broken Access Control, as it was to A01 in 2021, alongside CWE-1275 (sensitive cookie with improper SameSite attribute) (OWASP Foundation, 2025).

**XSS versus CSRF:** XSS abuses the user's trust in a site (the site serves malicious script); CSRF abuses the site's trust in the user's browser.

**How to fix it.**

- **Anti-CSRF (synchronizer) tokens:** a random, unpredictable token tied to the user's session is placed in each form and checked by the server on every state-changing request.
- **SameSite cookie attribute** (`Lax` or `Strict`) so browsers do not send the session cookie on most cross-site requests.
- Use POST (never GET) for state changes; re-authenticate for sensitive actions such as password changes (OWASP Cheat Sheet Series, n.d.-a).

Vulnerable (Flask-style Python):

```python
# VULNERABLE: any request carrying the session cookie is accepted
@app.post("/account/email")
def change_email():
    current_user.email = request.form["email"]
    return "updated"
```

Fixed:

```python
# FIXED: server verifies a per-session anti-CSRF token on state changes
@app.post("/account/email")
def change_email():
    sent = request.form.get("csrf_token", "")
    if not hmac.compare_digest(sent, session["csrf_token"]):
        abort(403)
    current_user.email = request.form["email"]
    return "updated"

# Session cookie set with: Secure; HttpOnly; SameSite=Lax
```

In practice, use your framework's built-in CSRF protection rather than writing your own.

### 7.7 Memory vulnerabilities: buffer overflows and memory injection

**What it is.** A **buffer overflow** (CWE-120, and the broader CWE-119) occurs when a program writes more data into a fixed-size memory area (a buffer) than it can hold, overwriting neighbouring memory. An **out-of-bounds read** (CWE-125) reads beyond the buffer, leaking memory contents; Heartbleed was such a flaw. **Memory injection** is a SY0-701 term for placing malicious code into the memory of a running process (CompTIA, 2023).

**Why it happens.** Languages such as C and C++ let programmers manage memory directly and do not check bounds automatically.

**Impact.** Crashes (denial of service), leaked secrets such as keys and session data, or in the worst case execution of attacker-controlled code.

**How to fix it.**

- **Memory-safe languages** (for example Rust, Go, Java, C#, Python) prevent most of these errors by design. CISA and partner agencies urge software makers to publish roadmaps for moving to memory-safe languages (Cybersecurity and Infrastructure Security Agency \[CISA\] et al., 2023).
- **Bounds checking** in C/C++ code: always check lengths; use size-limited functions.
- **Compiler and OS protections:** stack canaries, ASLR (address space layout randomisation) and DEP/NX (data execution prevention / no-execute) make exploitation harder but do not remove the bug.
- **Fuzzing** (feeding many random inputs automatically) finds these bugs before release.

Vulnerable (C):

```c
/* VULNERABLE: strcpy copies until the end of input, whatever its length */
void save_name(const char *input) {
    char name[32];
    strcpy(name, input);
}
```

Fixed:

```c
/* FIXED: length is bounded and the result is always terminated */
void save_name(const char *input) {
    char name[32];
    if (strlen(input) >= sizeof(name)) {
        return;                      /* reject over-long input */
    }
    snprintf(name, sizeof(name), "%s", input);
}
```

### 7.8 Race conditions and other application flaws

**Race condition** (CWE-362): the result depends on the timing of two operations that should be atomic. A common form is **TOC/TOU (time-of-check to time-of-use)**: the program checks a condition (balance is sufficient; file is safe) and then acts, but the state changes in between. Example: two withdrawal requests arriving at the same moment both pass the balance check.

Vulnerable (pseudo-SQL in application code):

```python
# VULNERABLE: check and update are separate steps
balance = db.query("SELECT balance FROM accounts WHERE id = ?", acct)
if balance >= amount:
    db.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", (amount, acct))
```

Fixed:

```python
# FIXED: one atomic, conditional update; the database enforces the rule
rows = db.execute(
    "UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?",
    (amount, acct, amount)).rowcount
if rows == 0:
    raise InsufficientFunds()
```

Other fixes: transactions with proper isolation, locks, and idempotency keys for payment APIs.

**Other flaws to recognise:**

- **Malicious update:** an attacker compromises the update channel so customers install malicious code. Defence: code signing and signature verification (A08).
- **Insecure deserialisation** (CWE-502): an application rebuilds objects from untrusted data. Defence: avoid deserialising untrusted input; use simple data formats such as JSON with schema validation.
- **Mishandling of exceptional conditions** (A10): errors that "fail open" (grant access when a check crashes) or reveal stack traces. Defence: fail closed, generic user-facing errors, detailed internal logs.

### 7.9 Secure coding and application security testing

Fixing flaws one at a time is expensive; building security into development is cheaper. NIST's **SSDF (Secure Software Development Framework)**, SP 800-218, groups practices into preparing the organisation, protecting the software, producing well-secured software and responding to vulnerabilities (Souppaya et al., 2022).

Secure coding basics (SY0-701 4.1 and 2.5):

- **Input validation:** allow-list what is expected (type, length, format, range), on the server side.
- **Output encoding** for the context where data is used.
- **Parameterised queries** for all database access.
- **Secure cookies:** `Secure`, `HttpOnly`, `SameSite`.
- **Least privilege** for application and database accounts.
- **Error handling** that fails closed and does not reveal internals.
- **Code signing** and **sandboxing**.

Testing approaches:

| Method | What it examines | When | Strength / limit |
|---|---|---|---|
| SAST (static application security testing) | Source code without running it | During development | Finds flaws early; false positives common |
| DAST (dynamic application security testing) | Running application from outside | Test/staging | Finds runtime issues; no view of code |
| SCA (software composition analysis) / package monitoring | Third-party libraries against CVE data | Continuously | Finds vulnerable components (A03) |
| Manual code review | Logic and design | Before release | Finds business-logic flaws tools miss |
| Penetration test | Whole system, by authorised testers | Periodically | Shows real impact; point-in-time |
| Bug bounty / responsible disclosure programme | External researchers report flaws | Continuously | Broad coverage; needs clear rules |

### 7.10 The vulnerability management lifecycle (SY0-701 4.3)

Vulnerability management is a continuous cycle, not a yearly scan (CompTIA, 2023; Souppaya & Scarfone, 2022):

1. **Identify:** asset inventory first (you cannot scan what you do not know about). Then vulnerability scans (credentialed scans log in and see far more than non-credentialed ones), application security testing, threat feeds (OSINT (open-source intelligence), vendor, ISAC (information sharing and analysis centre) and paid feeds), penetration tests, audits and bug bounties.
2. **Analyse:** **confirm** findings. A **false positive** is a reported vulnerability that does not exist (wasted effort); a **false negative** is a real vulnerability the scanner missed (hidden risk, and more dangerous). Classify with CVE/CWE and score with CVSS.
3. **Prioritise:** combine severity with exploitation evidence (KEV, EPSS), exposure (internet-facing or internal), asset criticality, environmental factors and the organisation's risk tolerance (Section 7.13).
4. **Remediate or respond:**
   - **Patch** or upgrade (the preferred fix).
   - **Configuration change** (disable a vulnerable feature or protocol).
   - **Compensating controls** when patching is not possible: segmentation, WAF rules, access restrictions, extra monitoring.
   - **Exceptions/exemptions:** a formal, documented, time-limited acceptance of risk, approved by the risk owner (not by IT alone), with compensating controls and a review date.
   - **Insurance** (risk transfer) and **decommissioning** of systems that cannot be secured.
5. **Validate:** rescan, verify the fix, and audit that the process works.
6. **Report:** metrics such as mean time to remediate, number of overdue critical findings and SLA (service-level agreement) compliance, to management.

**Patch management** (NIST SP 800-40 Rev. 4) treats patching as preventive maintenance: maintain inventories, define risk-based maintenance plans, test patches, and have an emergency process for actively exploited vulnerabilities (Souppaya & Scarfone, 2022). **Configuration management** keeps systems on approved, hardened baselines (CIS Benchmarks, Session 8) and detects drift; many findings in scans are misconfigurations, not missing patches.

### 7.11 Real-world case: MOVEit Transfer and CL0P (2023)

> **Real-world case: MOVEit Transfer mass exploitation (May–June 2023)**
>
> MOVEit Transfer is a managed file transfer application used by organisations to exchange files with customers and partners, which means it is normally **internet-facing** and holds **sensitive data**. CVE-2023-34362 is a **SQL injection** flaw (CWE-89) in its web application, scored 9.8 Critical by NVD (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H) (National Institute of Standards and Technology \[NIST\], n.d.-d).
>
> According to the joint CISA and FBI advisory AA23-158A, the CL0P ransomware gang (also tracked as TA505) began exploiting the flaw on 27 May 2023, based on open-source information. The attackers installed a web shell named **LEMURLOOT**, disguised with a name resembling a legitimate application file, and used it to steal data from MOVEit Transfer databases; it could also create administrator accounts that would survive if only the web server were rebuilt (CISA & FBI, 2023). CISA added the CVE to the KEV catalog on 2 June 2023 (NIST, n.d.-d). Progress Software published its first advisory, with patches and mitigation guidance, on 31 May 2023 (Tenable, 2023). The advisory describes a campaign centred on stealing data (CISA & FBI, 2023). Because organisations use managed file transfer to exchange files with customers and partners, an organisation's data can be exposed through a supplier's MOVEit server even if it never ran MOVEit itself.
>
> **Defender lessons:**
>
> 1. A classic, well-understood flaw class (injection) in an internet-facing product led to mass compromise. Parameterised queries (Section 7.4) are not "academic".
> 2. For an actively exploited flaw, **patching is not enough**: hunt for indicators of compromise, check for unknown administrator accounts and web shells, and review data-transfer logs (CISA & FBI, 2023).
> 3. The advisory's mitigations are vulnerability-management basics: asset inventory, prompt patching that prioritises known exploited vulnerabilities on internet-facing systems, regular vulnerability assessments, least privilege, MFA, segmentation and tested immutable backups.
> 4. Third-party risk: your data can be stolen from a supplier's system (Session 10).
>
> **Discussion:** Your company receives shipping documents from customers through a managed file transfer product. A critical, KEV-listed SQL injection is announced on a Friday afternoon. List your first five actions, in order.

### 7.12 Scoring severity: CVSS v3.1 and v4.0

The **CVSS (Common Vulnerability Scoring System)**, maintained by FIRST (the Forum of Incident Response and Security Teams), describes the technical **severity** of a vulnerability as a number from 0.0 to 10.0 plus a **vector string** that records how the score was reached (FIRST, 2019).

**CVSS v3.1 base metrics:**

| Metric | Abbrev. | Values | Question it answers |
|---|---|---|---|
| Attack Vector | AV | Network (N), Adjacent (A), Local (L), Physical (P) | How close must the attacker be? |
| Attack Complexity | AC | Low (L), High (H) | Are special conditions outside the attacker's control needed? |
| Privileges Required | PR | None (N), Low (L), High (H) | Must the attacker already have an account? |
| User Interaction | UI | None (N), Required (R) | Must a user do something (e.g., click)? |
| Scope | S | Unchanged (U), Changed (C) | Can impact spread beyond the vulnerable component? |
| Confidentiality / Integrity / Availability | C / I / A | High (H), Low (L), None (N) | How badly is each CIA property affected? |

**Severity ratings (v3.1):** None 0.0; Low 0.1–3.9; Medium 4.0–6.9; High 7.0–8.9; Critical 9.0–10.0 (FIRST, 2019).

**Reading a vector.** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` (Heartbleed, 7.5) means: reachable over the network, no special conditions, no account, no user action, impact stays in the vulnerable component, high confidentiality impact but no integrity or availability impact (NIST, n.d.-b). It is serious, but because only confidentiality is affected, the score stops at 7.5.

**Base, temporal and environmental.** The **base** score is the same for everyone. In v3.1, **temporal** metrics adjust for exploit maturity and patch availability, and **environmental** metrics let an organisation adjust for its own security requirements and controls. NVD publishes base scores only, so **a base score is not your risk**.

**Why scores differ between sources.** Vendors (as CNAs), NVD analysts and others may score the same CVE differently because they interpret the impact differently or have different information. CVE-2023-4966 (Citrix Bleed) is scored **7.5 High** by NVD (`.../C:H/I:N/A:N`) but **9.4 Critical** by the CNA, Citrix (`.../C:H/I:H/A:L`) (NIST, n.d.-f). NVD scored the direct effect, information disclosure. Citrix's vector also counts integrity and availability impact, which reflects the consequence that leaked session tokens let attackers take over authenticated sessions. Lesson: always check *who* scored it and read the vector, not just the number. CISA listed the flaw in KEV regardless of the score.

**CVSS v4.0**, released by FIRST on 1 November 2023, changes the model (FIRST, 2023):

- Metric groups are **Base, Threat, Environmental and Supplemental**; "Threat" replaces "Temporal".
- Naming makes clear which groups were used: **CVSS-B** (base only), **CVSS-BT**, **CVSS-BE**, **CVSS-BTE**.
- New **Attack Requirements (AT)** metric; **User Interaction** becomes None/Passive/Active.
- **Scope** is removed and replaced by separate impacts on the **vulnerable system** and **subsequent systems**.

NVD added support for CVSS v4.0 in 2024 (NIST, n.d.-g), but many records still carry only v3.1 scores, and SY0-701 expects you to understand both.

### 7.13 Prioritisation: KEV, EPSS and context

CVSS measures severity, not likelihood. Thousands of CVEs are published every year and most organisations cannot fix every High and Critical immediately, so they add **exploitation evidence** and **business context**.

**CISA KEV (Known Exploited Vulnerabilities) catalog.** A list maintained by CISA (the US Cybersecurity and Infrastructure Security Agency) of vulnerabilities with reliable evidence of active exploitation. A vulnerability is added when it has a CVE ID, evidence of active exploitation and clear remediation guidance. Under Binding Operational Directive (BOD) 22-01, issued in November 2021, US federal civilian agencies must fix KEV entries by the listed due date; for everyone else it is a free, high-confidence prioritisation input (CISA, 2021; CISA, n.d.). The catalog is searchable on the CISA website and downloadable as CSV and JSON; NVD also shows a KEV notice on affected CVE pages.

**EPSS (Exploit Prediction Scoring System).** A data-driven model maintained by a FIRST special interest group that estimates the **probability (0 to 1) that a CVE will be exploited in the wild in the next 30 days**, with a percentile ranking. Scores are updated **daily** (FIRST, n.d.). Look-up options: the FIRST EPSS pages (data downloads) or the public API, for example `https://api.first.org/data/v1/epss?cve=CVE-2021-44228`, which returns the `epss` probability, `percentile` and `date`. Always record the date with an EPSS value, because it changes.

**Comparing the three inputs:**

| Input | Measures | Source | Changes over time? |
|---|---|---|---|
| CVSS base | Technical severity | CNA / NVD | Rarely |
| KEV | Confirmed exploitation in the wild | CISA | Entries are added as evidence appears |
| EPSS | Predicted likelihood of exploitation (30 days) | FIRST | Daily |

**Context that only you know:** asset criticality (does it support a critical service or hold regulated data?), exposure (internet-facing or internal), compensating controls already in place, and data sensitivity. A practical rule many teams use: *KEV-listed and internet-facing comes first, regardless of CVSS*. Lab 7 Part C applies a written rule of this kind.

### 7.14 Mitigation techniques (SY0-701 2.5)

When a vulnerability cannot be removed immediately, or as general hardening, SY0-701 lists these mitigation techniques (CompTIA, 2023):

| Technique | How it reduces vulnerability risk |
|---|---|
| Segmentation | Limits who can reach a vulnerable system |
| Access control (ACLs (access control lists), permissions) | Restricts use of vulnerable functions |
| Application allow list | Only approved software can run |
| Isolation | Separates a high-risk system completely (e.g., quarantine VLAN (virtual local area network)) |
| Patching | Removes the flaw |
| Encryption | Protects data even if a system is compromised |
| Monitoring | Detects exploitation attempts quickly |
| Least privilege | Limits what a compromised account or process can do |
| Configuration enforcement | Keeps systems on hardened baselines |
| Decommissioning | Removes systems that cannot be secured |
| Hardening (disable ports/protocols, default password changes, host firewall, HIPS (host-based intrusion prevention system), EDR (endpoint detection and response)) | Shrinks the attack surface |

### 7.15 Common mistakes

- Treating CVSS base score as risk and fixing strictly from highest number down, ignoring KEV status, exposure and asset criticality.
- Quoting an NVD score without checking whether the vendor (CNA) scored it differently, and why.
- Running only non-credentialed scans and believing the clean result (false negatives).
- Patching an actively exploited system and closing the ticket without checking for compromise.
- Approving exceptions with no compensating controls, no owner and no expiry date.
- Relying on input "blacklists" (blocking known-bad characters) instead of parameterised queries and allow-list validation.
- Turning off framework protections (auto-escaping, CSRF middleware) to "make it work".
- Treating a WAF as the fix rather than as a compensating control while the code is fixed.
- Forgetting third-party and open-source components; having no SBOM when the next Log4Shell appears.
- Citing the OWASP Top 10 2021 numbering after the 2025 update without noting the change.

### 7.16 Key terms

| Term | Definition |
|---|---|
| Vulnerability | Weakness that a threat could exploit |
| Exploit | Technique or code that takes advantage of a vulnerability |
| Zero-day | Vulnerability exploited before a fix is available or widely known |
| CVE / CNA | Unique ID for a specific vulnerability / authority that assigns it |
| CWE | ID for a class of software weakness |
| NVD | NIST database that enriches CVE records with CVSS and CWE data |
| CVSS | FIRST standard scoring technical severity 0.0–10.0 with a vector string |
| KEV | CISA catalog of vulnerabilities known to be exploited in the wild |
| EPSS | FIRST model estimating 30-day probability of exploitation |
| Injection | Untrusted input interpreted as part of a command or query |
| Parameterised query | Query where structure and data are sent separately |
| XSS | Untrusted data executed as script in a victim's browser |
| CSP | HTTP header restricting which content sources a browser may load |
| CSRF | Forged request sent by a logged-in user's browser |
| Anti-CSRF token | Unpredictable per-session value verified on state-changing requests |
| Buffer overflow | Writing past the end of a fixed-size memory area |
| Race condition / TOC/TOU | Flaw caused by timing between check and use |
| SAST / DAST / SCA | Static code testing / testing a running app / third-party component analysis |
| SBOM | Inventory of components in a piece of software |
| False positive / false negative | Reported flaw that does not exist / real flaw not reported |
| Compensating control | Alternative control that reduces risk when the primary fix is not possible |
| Exception | Formal, time-limited, risk-owner-approved acceptance of a known vulnerability |

### 7.17 Summary

- Vulnerabilities come in many types (OS, application, web, hardware, virtualisation, cloud, supply chain, cryptographic, misconfiguration, mobile, zero-day); defenders control them, not the threats.
- The OWASP Top 10:2025 groups web risks into ten categories, led by Broken Access Control and Security Misconfiguration, with new categories for supply chain failures and exceptional conditions.
- Injection is fixed with parameterised queries and allow-list validation; XSS with output encoding and CSP; CSRF with anti-CSRF tokens and SameSite cookies; memory flaws with memory-safe languages and bounds checking; race conditions with atomic operations.
- Vulnerability management is a cycle: identify, analyse, prioritise, remediate, validate, report.
- CVSS measures severity, not risk; read the vector and note who scored it.
- Prioritise with KEV, EPSS, exposure and asset criticality; for actively exploited flaws, patch and hunt.
- Exceptions need an owner, compensating controls and an expiry date.

## References

Center for Internet Security. (2024). *CIS Critical Security Controls* (Version 8.1). https://www.cisecurity.org/controls/v8-1

CompTIA. (2023). *CompTIA Security+ SY0-701 exam objectives* (Version 5.0). https://www.comptia.org/certifications/security

CVE Program. (n.d.). *About the CVE program*. Retrieved October 10, 2026, from https://www.cve.org/About/Overview

Cybersecurity and Infrastructure Security Agency. (n.d.). *Known exploited vulnerabilities catalog*. Retrieved October 10, 2026, from https://www.cisa.gov/known-exploited-vulnerabilities-catalog

Cybersecurity and Infrastructure Security Agency. (2021). *BOD 22-01: Reducing the significant risk of known exploited vulnerabilities*. https://www.cisa.gov/news-events/directives/bod-22-01-reducing-significant-risk-known-exploited-vulnerabilities

Cybersecurity and Infrastructure Security Agency, & Federal Bureau of Investigation. (2023). *#StopRansomware: CL0P ransomware gang exploits CVE-2023-34362 MOVEit vulnerability* (Advisory AA23-158A). https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a

Cybersecurity and Infrastructure Security Agency, National Security Agency, Federal Bureau of Investigation, et al. (2023, December 6). *The case for memory safe roadmaps* (Co-authored with the Australian Signals Directorate's Australian Cyber Security Centre, Canadian Centre for Cyber Security, UK National Cyber Security Centre, New Zealand NCSC and CERT NZ). https://www.cisa.gov/resources-tools/resources/case-memory-safe-roadmaps

FIRST. (2019). *Common Vulnerability Scoring System v3.1: Specification document*. https://www.first.org/cvss/v3.1/specification-document

FIRST. (2023). *Common Vulnerability Scoring System v4.0: Specification document*. https://www.first.org/cvss/v4.0/specification-document

FIRST. (n.d.). *Exploit Prediction Scoring System (EPSS)*. Retrieved October 10, 2026, from https://www.first.org/epss/

Kimminich, B. (n.d.-a). *Pwning OWASP Juice Shop* (Companion guide). Retrieved October 10, 2026, from https://pwning.owasp-juice.shop/companion-guide/latest/part1/categories.html

Kimminich, B. (n.d.-b). *bkimminich/juice-shop* \[Docker image\]. Docker Hub. Retrieved October 10, 2026, from https://hub.docker.com/r/bkimminich/juice-shop

MITRE. (n.d.). *CWE: Common Weakness Enumeration*. Retrieved October 10, 2026, from https://cwe.mitre.org/

National Institute of Standards and Technology. (n.d.-a). *CVE-2021-44228 detail*. National Vulnerability Database. Retrieved October 10, 2026, from https://nvd.nist.gov/vuln/detail/CVE-2021-44228

National Institute of Standards and Technology. (n.d.-b). *CVE-2014-0160 detail*. National Vulnerability Database. Retrieved October 10, 2026, from https://nvd.nist.gov/vuln/detail/CVE-2014-0160

National Institute of Standards and Technology. (n.d.-c). *CVE-2017-0144 detail*. National Vulnerability Database. Retrieved October 10, 2026, from https://nvd.nist.gov/vuln/detail/CVE-2017-0144

National Institute of Standards and Technology. (n.d.-d). *CVE-2023-34362 detail*. National Vulnerability Database. Retrieved October 10, 2026, from https://nvd.nist.gov/vuln/detail/CVE-2023-34362

National Institute of Standards and Technology. (n.d.-e). *CVE-2024-3400 detail*. National Vulnerability Database. Retrieved October 10, 2026, from https://nvd.nist.gov/vuln/detail/CVE-2024-3400

National Institute of Standards and Technology. (n.d.-f). *CVE-2023-4966 detail*. National Vulnerability Database. Retrieved October 10, 2026, from https://nvd.nist.gov/vuln/detail/CVE-2023-4966

National Institute of Standards and Technology. (n.d.-g). *Vulnerability metrics*. National Vulnerability Database. Retrieved October 10, 2026, from https://nvd.nist.gov/vuln-metrics/cvss

OWASP Cheat Sheet Series. (n.d.-a). *Cross-site request forgery prevention cheat sheet*. Retrieved October 10, 2026, from https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

OWASP Cheat Sheet Series. (n.d.-b). *Cross site scripting prevention cheat sheet*. Retrieved October 10, 2026, from https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

OWASP Cheat Sheet Series. (n.d.-c). *SQL injection prevention cheat sheet*. Retrieved October 10, 2026, from https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

OWASP Foundation. (2025). *OWASP Top 10:2025*. https://owasp.org/Top10/2025/

Tenable. (2023, June 1). *CVE-2023-34362: MOVEit Transfer critical zero-day vulnerability exploited in the wild*. https://www.tenable.com/blog/cve-2023-34362-moveit-transfer-critical-zero-day-vulnerability-exploited-in-the-wild

Souppaya, M., & Scarfone, K. (2022). *Guide to enterprise patch management planning: Preventive maintenance for technology* (NIST Special Publication 800-40 Rev. 4). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-40r4

Souppaya, M., Scarfone, K., & Dodson, D. (2022). *Secure Software Development Framework (SSDF) version 1.1* (NIST Special Publication 800-218). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-218

United Arab Emirates. (2021). *Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes*. https://uaelegislation.gov.ae/en/legislations/1526

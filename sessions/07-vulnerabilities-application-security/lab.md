# Lab 07 — Vulnerability Management in Practice

## Objectives

Run OWASP Juice Shop locally and map its challenge categories to the OWASP Top 10:2025 and to preventive controls; interpret real NVD CVSS v3.1 vector strings and look up KEV and EPSS data; and write a prioritised remediation plan with one justified exception. (Objectives 7.3, 7.4, 7.5, 7.6; CLO5.) Sources cited in this lab are listed in the References section of the Session 07 notes.

By the end of the lab you will have:

- mapped five Juice Shop challenge categories to the OWASP Top 10:2025 and to the control that prevents each;
- decoded real NVD CVSS v3.1 vector strings and recorded KEV and EPSS data for six CVEs;
- written a prioritised remediation plan with one justified exception.

## Safety

> **Ethics and authorisation**
>
> - OWASP Juice Shop is a deliberately insecure application. Run it **only** on your own Ubuntu lab VM, bound to `127.0.0.1` so it is not reachable from any network, and stop it at the end of the lab.
> - In this lab you **read** Juice Shop's built-in challenge descriptions and hints; you do not need to attack anything. Any further practice with Juice Shop must stay on your own local instance.
> - Never test, scan or probe a real website or system, including your employer's, without written authorisation from its owner.
> - UAE Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes criminalises unauthorised access to information systems, networks and data, including attempts. In this course your own lab VM is your only authorised target (United Arab Emirates, 2021).
> - The company and findings in Part C are fictional.

## Real-tool procedure

**Time:** about 75 minutes (reading and setup 10 min, Part A 20 min, Part B 25 min, Part C 20 min), plus the time to download the Juice Shop image.

**Prerequisites:** Lab 1 (Ubuntu VM with snapshot and NAT network adapter for internet access); Session 07 notes, Sections 7.3, 7.12 and 7.13.

**Environment**

| Item | Detail |
|---|---|
| Ubuntu Desktop 24.04 LTS VM | Docker and Juice Shop (Part A); browser for NVD/KEV/EPSS (Part B) |
| Docker | `docker.io` package from Ubuntu repositories |
| Image | `bkimminich/juice-shop` (Docker Hub; Kimminich, n.d.-b), bound to `127.0.0.1:3000` |
| Web resources | nvd.nist.gov, cisa.gov KEV catalog, first.org EPSS, owasp.org Top 10:2025 |
| Worksheet | The **Lab 07 deliverable** in this course (tables for Parts A, B and C) |

### Part A — OWASP Juice Shop: categories, Top 10 and controls (20 min)

1. **Snapshot.** In VirtualBox, take a snapshot of the Ubuntu VM named `Before-Lab7`.
2. **Install Docker** (package `docker.io` from the Ubuntu repositories):

```bash
sudo apt update && sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker --version
```

Expected: a line beginning `Docker version` followed by a version number.

3. **Start Juice Shop, bound to localhost only:**

```bash
sudo docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
sudo docker ps
```

Expected: the image downloads on first run (a few minutes on a slow link), then `docker ps` shows a container named `juice-shop` with ports `127.0.0.1:3000->3000/tcp`. The `127.0.0.1` part means only your VM can reach it.

4. **Confirm it is local only:**

```bash
sudo ss -tlnp | grep 3000
```

Expected: a listener on `127.0.0.1:3000`, not `0.0.0.0:3000`. Record this on the worksheet: it is a configuration control (A02).

5. **Open the application.** In Firefox on the VM, browse to `http://localhost:3000`. Dismiss the welcome banner and cookie notice.
6. **Open the Score Board.** Browse to `http://localhost:3000/#/score-board`. (Finding this page is itself a Juice Shop challenge, so the menu may not show it at first. If the address does not work in your version, ask in this lesson's discussion area.) The Score Board lists every challenge with its **category**, **difficulty (stars)**, **description** and a **hint** link. The layout varies between Juice Shop versions.
7. **Filter by category.** Using only the Score Board's challenge descriptions and built-in hints (and the Juice Shop companion guide if linked), read the challenges in each of these five categories:
   - Injection
   - Cross Site Scripting (XSS)
   - Broken Access Control
   - Security Misconfiguration
   - Vulnerable Components
8. **Complete the mapping table** on your worksheet. For each category, write: one challenge name you read; the OWASP Top 10:2025 category it maps to (use Section 7.3); the root cause in one sentence; and the **defensive control** that would prevent it.

| Juice Shop category | Example challenge (name only) | OWASP Top 10:2025 | Root cause | Preventive control |
|---|---|---|---|---|
| Injection |  |  |  |  |
| Cross Site Scripting (XSS) |  |  |  |  |
| Broken Access Control |  |  |  |  |
| Security Misconfiguration |  |  |  |  |
| Vulnerable Components |  |  |  |  |

9. **Defender's view.** Pick one category and write two sentences: how would a defender **detect** this weakness before release (which testing method from Section 7.9), and what log or alert would show someone trying it in production?
10. Leave Juice Shop running until you have pasted your Part A evidence into your worksheet: the `docker ps` output as text and a one-sentence description of the Score Board filtered by one category.

### Part B — Reading CVSS vectors; KEV and EPSS lookups (25 min)

The table gives NVD CVSS v3.1 base scores (NIST, n.d.-a, n.d.-b, n.d.-c, n.d.-d, n.d.-e, n.d.-f). The scores and vectors were checked again on NVD on 12 October 2026. Open each NVD page from the References list to see the vector yourself. The same six vectors are in the evidence pack file `lab07_findings.json`.

| CVE | Common name | Product | NVD v3.1 score | NVD vector |
|---|---|---|---|---|
| CVE-2021-44228 | Log4Shell | Apache Log4j 2 | 10.0 Critical | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H |
| CVE-2014-0160 | Heartbleed | OpenSSL | 7.5 High | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N |
| CVE-2017-0144 | EternalBlue | Microsoft Windows SMBv1 | 8.8 High | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H |
| CVE-2023-34362 | MOVEit Transfer SQL injection | Progress MOVEit Transfer | 9.8 Critical | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H |
| CVE-2024-3400 | PAN-OS GlobalProtect command injection | Palo Alto Networks PAN-OS | 10.0 Critical | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H |
| CVE-2023-4966 | Citrix Bleed | Citrix NetScaler ADC and Gateway | 7.5 High (NVD); 9.4 Critical (CNA: Citrix) | NVD: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N; Citrix: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L |

11. **Decode the vectors.** For each CVE, fill the worksheet table: write each metric in words (e.g., "AV:N = attack over the network"). Use the metric table in Section 7.12.
12. **Compare pairs.** Answer on the worksheet: a. Log4Shell and MOVEit differ by one metric. Which one, and what does it mean? b. EternalBlue scores 8.8, not 9.8. Which metric lowers it? c. Heartbleed has "High" confidentiality impact but scores only 7.5. Why?
13. **Two scores, one CVE.** Open the NVD page for CVE-2023-4966. Find both the NIST and the CNA (Citrix) scores. Identify the metrics that differ and explain in two or three sentences why a vendor and NVD might score the same flaw differently, and which you would use for prioritisation.
14. **KEV lookup.** Open the CISA KEV catalog (`https://www.cisa.gov/known-exploited-vulnerabilities-catalog`) and search for each CVE ID, or read the KEV notice on each NVD page. Record for each: listed (yes/no), date added and the required action.
15. **EPSS lookup.** For each CVE, open in a browser: `https://api.first.org/data/v1/epss?cve=<CVE-ID>` (for example `https://api.first.org/data/v1/epss?cve=CVE-2014-0160`). Firefox shows the JSON response; record the `epss` value, `percentile` and `date`. Do not copy values from another learner or an article; use today's values.
16. **Reflect.** Rank the six CVEs by (a) CVSS only and (b) KEV plus EPSS. Did the order change? Write two sentences on what each input adds.
17. **Score a vector yourself.** `lab07_findings.json` also holds a seventh, fictional finding, `LAB-TLS-DEV`: an analyst's vector for legacy TLS on the developer test server, `CVSS:3.1/AV:L/AC:H/PR:H/UI:R/S:U/C:L/I:N/A:N`. Write each metric in words, then enter the vector in the FIRST CVSS v3.1 calculator ([first.org/cvss/calculator/3.1](https://www.first.org/cvss/calculator/3.1)) and record the base score and severity. Part C lists the same weakness (F10) with a scanner-assigned 5.3. In two sentences, explain why an analyst who knows the environment might score it so differently from a scanner.


### Part C — Prioritised remediation plan (20 min)

**Scenario: Falcon Freight Logistics LLC (fictional), Dubai.** A 600-employee logistics company exchanges shipping documents with customers online. The quarterly authenticated vulnerability scan produced the findings below. CVE-based rows use real NVD scores and real KEV status; rows without a CVE (F7–F10) carry fictional scanner-assigned scores.

| # | Asset | Asset criticality | Finding | CVSS v3.1 | KEV | Internet-facing |
|---|---|---|---|---|---|---|
| F1 | Customer file-exchange server (MOVEit Transfer) | Critical | CVE-2023-34362 SQL injection | 9.8 | Yes | Yes |
| F2 | Perimeter firewall with GlobalProtect VPN portal (PAN-OS) | Critical | CVE-2024-3400 command injection | 10.0 | Yes | Yes |
| F3 | Remote-access gateway (NetScaler Gateway) | High | CVE-2023-4966 information disclosure (Citrix Bleed) | 7.5 (NVD) | Yes | Yes |
| F4 | Internal HR portal (Java application using Log4j 2) | Medium | CVE-2021-44228 Log4Shell | 10.0 | Yes | No |
| F5 | Legacy marketing site reverse proxy (old OpenSSL) | Medium | CVE-2014-0160 Heartbleed | 7.5 | Yes | Yes |
| F6 | Warehouse conveyor control PC (vendor-supported Windows embedded build, SMBv1 enabled; vendor certifies no OS patches) | High | CVE-2017-0144 EternalBlue | 8.8 | Yes | No |
| F7 | Domain controller | Critical | Latest cumulative OS update missing (no KEV-listed CVEs in the bundle) | 8.1 | No | No |
| F8 | Public corporate website | Medium | No Content-Security-Policy header | 4.3 | No (no CVE) | Yes |
| F9 | Floor-3 network printer | Low | Default administrator password | 9.8 | No (no CVE) | No |
| F10 | Developer test server | Low | TLS 1.0/1.1 enabled | 5.3 | No (no CVE) | No |

**Prioritisation rule (company policy for this exercise):**

| Tier | Condition (first match wins) | Remediation deadline |
|---|---|---|
| P1 Emergency | KEV = Yes **and** internet-facing | 72 hours, via emergency change; plus compromise check |
| P2 High | KEV = Yes (internal) **or** CVSS ≥ 9.0 and internet-facing **or** CVSS ≥ 7.0 on a Critical asset | 14 days |
| P3 Medium | Any other CVSS ≥ 7.0 | 30 days |
| P4 Low | Everything else | 90 days / next maintenance cycle |

Within a tier, order by asset criticality, then EPSS (from Part B where available), then CVSS. If a fix is impossible by the deadline, raise a formal exception (risk-owner approval, compensating controls, expiry date of 90 days or less).

18. **Assign tiers.** Apply the rule to F1–F10 and order the findings within each tier. Show your reasoning for any row where CVSS alone would give a different answer.
19. **Write the plan.** For each finding, state the remediation action (patch/upgrade, configuration change, decommission) and the owner role (e.g., network team, application owner).
20. **Actively exploited items.** For the P1 items, add the extra step required beyond patching (hint: Section 7.11 lesson 2, and what leaked session tokens mean for F3).
21. **Exception.** One finding cannot be patched. Write an exception request (5–7 lines) with: finding, business reason, risk owner, compensating controls (at least three, from Section 7.14), expiry date and the long-term fix.
22. **Self-check.** Explain your top three and your exception aloud in 60 seconds, as if to a manager. Then check that every P1 item meets both P1 conditions, and that your exception has all six parts listed in step 21.

### Checkpoint questions (answer on the worksheet)

1. Paste your `docker ps` and `ss` output. Why does binding to `127.0.0.1` matter for a deliberately vulnerable application?
2. Give your completed Part A mapping table.
3. Which Juice Shop category maps to OWASP Top 10:2025 A03, and what is the preventive control?
4. Explain every metric in the Log4Shell vector. What does `S:C` mean?
5. Why does CVE-2023-4966 have two different scores on NVD, and which would you use?
6. Record the KEV date added and today's EPSS value and percentile for CVE-2023-34362. What does the EPSS value mean in words?
7. In Part C, which finding has the highest CVSS score but is not P1 or P2, and why?
8. Give your P1 list in order, and the extra step for F1 and F3.
9. Paste your exception request.

**Stretch task (optional).**

- Look up CVE-2024-3400 on NVD and check whether a CVSS v4.0 score is shown from any source. If one is, compare its nomenclature (CVSS-B, CVSS-BT) and metrics with v3.1; if none is, explain what "NVD assessment not yet provided" means.
- Open the OWASP Top 10:2025 page for A10 (Mishandling of Exceptional Conditions) and write three secure-coding rules for error handling in your own words.
- Download the KEV catalog CSV and, using a spreadsheet, count how many entries were added in the current month. Record the download date.

**Cleanup.**

```bash
sudo docker stop juice-shop
sudo docker rm juice-shop
sudo docker image rm bkimminich/juice-shop
sudo docker ps -a
```

Expected: the final command prints only the header line and lists no `juice-shop` container. Alternatively, restore the `Before-Lab7` snapshot. Later labs do not use Docker, so you can also remove it: `sudo apt remove -y docker.io`.

## No lab VM? Use the evidence pack

If you cannot run the Ubuntu VM or Docker, you can still complete most of this lab with the evidence pack attached to this lesson and a browser.

- **Evidence file:** `lab07_findings.json` (synthetic; JSON). It lists seven findings: the six real CVEs from Part B with their NVD CVSS v3.1 vectors, plus the fictional `LAB-TLS-DEV` finding used in step 17. The asset context in the file is fictional.
- **Part A without Juice Shop:** read the category descriptions in the Juice Shop companion guide ([pwning.owasp-juice.shop](https://pwning.owasp-juice.shop/companion-guide/latest/part1/categories.html)) instead of the Score Board. Complete the mapping table for the five categories and write "companion guide" in the example-challenge column. Skip steps 1–6 and 10 and checkpoint question 1, and write "no VM" in their place. Use the companion guide for step 7, and complete step 8.
- **Part B:** decode the vectors from `lab07_findings.json` (steps 11–13 and 17). The KEV and EPSS lookups (steps 14–15) need only a browser, so do them as written.
- **Part C:** unchanged; it is a paper exercise.

Your instructor marks the evidence-pack route against the same rubric, except for the Juice Shop evidence (the `docker ps` output and the Score Board description).

## Deliverable checklist

Submit the **Lab 07 deliverable** with:

- Part A: your `docker ps` output pasted as text and a one-sentence description of the Score Board filtered by one category (or "no VM" if you used the evidence pack), the completed five-row mapping table and the two-sentence defender's view (step 9).
- Part B: the vector-decoding table for all six CVEs, answers to 12a–12c and 13, the KEV table (listed, date added, required action), the EPSS table with the date you looked each value up, the two rankings (step 16) and the `LAB-TLS-DEV` score, severity and explanation (step 17).
- Part C: tier assignment and order for F1–F10 with reasoning, the remediation plan with owner roles, the extra P1 steps and the exception request.
- Answers to checkpoint questions 1–9.
- Confirmation that you stopped and removed the Juice Shop container (or restored the `Before-Lab7` snapshot).

# Lab 02 — Phishing Email Analysis

## Objectives

Safely analyse a supplied phishing email: inspect headers and SPF/DKIM/DMARC results, extract and defang indicators of compromise (IOCs), decode and hash the attachment without opening it in a browser, check reputation by hash and URL lookup only, map findings to MITRE ATT&CK, and write a short triage report. This lab maps to session objectives 2.3, 2.5 and 2.6.

By the end of the lab you will have:

- the SPF, DKIM and DMARC verdicts for the sample, with what each means
- the sender-related domains, the originating IP address and the Reply-To trick
- the attachment's SHA256 hash and the address its fake login form posts to
- a defanged IOC list, an ATT&CK mapping and a short triage report

## Safety

> **Ethics and authorisation**
>
> - Analyse **only** the file supplied with this lesson (`lab02_invoice_phish.eml.txt`). Do not forward it, and do not analyse real emails from your employer without authorisation.
> - **Never click** links or open attachments from the sample in a browser. Work with text tools in your Ubuntu virtual machine (VM).
> - In VirusTotal, **search hashes, domains and URLs only**. Do **not** upload files: submitted content may be shared with premium VirusTotal customers (VirusTotal, n.d.).
> - All domains (`.example`) and IP addresses (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) in the sample are reserved for documentation (Eastlake & Panitz, 1999; Arkko et al., 2010) and do not belong to real organisations.
> - UAE Federal Decree-Law No. 34 of 2021 criminalises unauthorised access to information systems (UAE Government, 2021).

The sample is a course-made file. It contains no malware, but treat it exactly as you would a real phishing email: the habits are the point of the lab.

## Real-tool procedure

### Time and prerequisites

**Time:** 75 minutes (plus a 10-minute break at the instructor's discretion).

**Prerequisites**

- Lab 01 complete; `ubuntu-cs101` VM working with snapshot `S01-baseline`.
- The sample `lab02_invoice_phish.eml.txt`, attached to this lesson (SHA256 `64a73d58ea2b618200cfa4d05c0631977cc28a274814343db248e29c60c9c724`). It is a standard `.eml` email file; it ships with a `.txt` ending so that it downloads as plain text.
- Internet access from the **host** browser for VirusTotal searches (no account needed for basic searches).
- The **Lab 02 deliverable** practical in this session (your worksheet and report).

### Environment

| Item | Value |
| --- | --- |
| VM | `ubuntu-cs101` (Ubuntu Desktop 24.04 LTS) |
| Tools | `grep`, `sed`, `base64`, `sha256sum`, `md5sum`, `file`, `less` (all pre-installed) |
| Working folder | `~/cs101/lab02` |
| Online | virustotal.com (search only) from the host browser |

### Part A — Prepare (5 min)

**Step 1.** Start `ubuntu-cs101`. Take a snapshot named `S02-before-lab` (*Snapshots → Take*). This is your backout plan.

**Step 2.** Download `lab02_invoice_phish.eml.txt` from this lesson **inside the VM** (or copy it in with a shared folder or drag-and-drop). Save it as a file; do not open it in a mail client. Then copy it into your working folder under its original `.eml` name and check its hash:

```sh
mkdir -p ~/cs101/lab02 && cd ~/cs101/lab02
cp ~/Downloads/lab02_invoice_phish.eml.txt lab02_invoice_phish.eml
sha256sum lab02_invoice_phish.eml
```

Expected:

```text
64a73d58ea2b618200cfa4d05c0631977cc28a274814343db248e29c60c9c724  lab02_invoice_phish.eml
```

If the hash differs, download a fresh copy (integrity check, Session 1). Opening and saving the file in an editor or email client changes its line endings and therefore its hash.

### Part B — Read the headers (20 min)

**Step 3.** View the whole message as text (press `q` to quit):

```sh
less lab02_invoice_phish.eml
```

**Step 4.** Extract the key identity headers:

```sh
grep -E '^(Return-Path|From|Reply-To|To|Subject|Date|Message-ID):' lab02_invoice_phish.eml
```

Expected:

```text
Return-Path: <billing@gulf-freight-logistlcs.example>
From: "Gulf Freight Logistics - Accounts" <accounts@gulffreightlogistics.example>
Reply-To: accounts.gfl@freemail-box.example
To: finance@eslabs-lab.example
Subject: URGENT: Updated bank details - overdue invoice INV-2026-0418
Date: Tue, 14 Apr 2026 06:12:39 +0400
Message-ID: <20260414021239.77AB1@mail.gulf-freight-logistlcs.example>
```

**Step 5.** List the domains in sender-related headers:

```sh
grep -E '^(From|Reply-To|Return-Path):' lab02_invoice_phish.eml | grep -oE '@[a-z0-9.-]+' | sort -u
```

Expected:

```text
@freemail-box.example
@gulf-freight-logistlcs.example
@gulffreightlogistics.example
```

Three different domains for one "sender". Look carefully at the spelling of `logistlcs`.

**Step 6.** Trace the mail path (remember: the bottom `Received:` line is closest to the sender):

```sh
grep -n -A2 '^Received:' lab02_invoice_phish.eml
```

Expected format (abridged; you work out the values):

```text
<line>:Received: from <receiving host> (<host name> [<IP address>])
...
<line>:Received: from <sending host> (<name or unknown> [<IP address>])
<line>-	by <next host> (Postfix) with ESMTP id <queue id>
```

Two `Received:` headers appear. Decide which one is closest to the sender and record its IP address on the worksheet.

**Step 7.** Read the authentication verdict added by **our** mail server:

```sh
grep -A3 '^Authentication-Results:' lab02_invoice_phish.eml
```

Expected format:

```text
Authentication-Results: <your mail server>;
	spf=<pass|fail|softfail|neutral|none> (<explanation>) smtp.mailfrom=<envelope sender>;
	dkim=<pass|fail|none> (<explanation>);
	dmarc=<pass|fail> (p=<none|quarantine|reject> dis=<disposition>) header.from=<From domain>
```

Interpret each result on the worksheet.

### Part C — Extract IOCs from the body and attachment (20 min)

**Step 8.** Extract URLs from the email:

```sh
grep -oE 'https?://[^ "<>]+' lab02_invoice_phish.eml | sort -u
```

Expected format: one URL per line, for example:

```text
http://<host>/<path>
```

**Step 9.** Identify the attachment without opening it:

```sh
grep -E 'Content-(Type|Disposition|Transfer-Encoding)' lab02_invoice_phish.eml
```

Expected:

```text
Content-Type: multipart/mixed; boundary="==BOUNDARY_ESL_01=="
Content-Type: text/plain; charset="utf-8"
Content-Transfer-Encoding: 7bit
Content-Type: text/html; name="INV-2026-0418.html"
Content-Disposition: attachment; filename="INV-2026-0418.html"
Content-Transfer-Encoding: base64
```

The second part is an HTML file, `INV-2026-0418.html`, encoded in base64. An HTML "invoice" is a red flag: it can display a fake login page locally.

**Step 10.** Decode the attachment to a **.txt** file (so it will not open in a browser by double-click):

```sh
sed -n '/^Content-Transfer-Encoding: base64/,/^--==BOUNDARY/p' lab02_invoice_phish.eml | sed '1,2d;$d' | base64 -d > INV-2026-0418.html.txt
file INV-2026-0418.html.txt
```

Expected: `INV-2026-0418.html.txt: HTML document, ASCII text`.

**Step 11.** Hash the attachment:

```sh
sha256sum INV-2026-0418.html.txt
md5sum INV-2026-0418.html.txt
```

Expected format:

```text
<64 hex characters>  INV-2026-0418.html.txt
<32 hex characters>  INV-2026-0418.html.txt
```

**Step 12.** Find where the fake form sends credentials:

```sh
grep -oE 'action="[^"]+"' INV-2026-0418.html.txt
grep -oE '<title>[^<]+' INV-2026-0418.html.txt
```

Expected format:

```text
action="<URL the form posts to>"
<title><page title>
```

**Step 13.** Defang all URL IOCs for safe sharing:

```sh
grep -ohE 'https?://[^ "<>]+' lab02_invoice_phish.eml INV-2026-0418.html.txt | sed -e 's/http/hxxp/' -e 's/\./[.]/g' | tee iocs_urls.txt
```

Expected format: two defanged URLs, one from the email body (step 8) and one from the attachment's form (step 12), for example:

```text
hxxp://<host>[.]<domain>/<path>
```

### Part D — Reputation checks without uploading (10 min)

Do this part in the **host** browser.

**Step 14.** Go to [VirusTotal](https://www.virustotal.com), choose **Search**, and paste the **SHA256** of the attachment. Record the result. Expected: "No matches found" — this file was created for the course. **No match does not mean safe**; new phishing kits are often unique per victim.

**Step 15.** For comparison, search this hash of the well-known EICAR antivirus test file (harmless by design): `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f`. Expected: a report where many security vendors flag the file (names such as "EICAR-Test-File"). Exact vendor counts change over time. Note the **Details**, **Relations** and **Community** tabs.

**Step 16.** Search the domain `gulf-freight-logistlcs.example` in VirusTotal. Expected: no meaningful data (reserved domain). In a real investigation you would also check domain age (WHOIS) and passive DNS.

### Part E — Map and report (20 min)

**Step 17.** Map the attack to MITRE ATT&CK using the table in the Session 02 notes, section 10 (at least three tactics with techniques).

**Step 18.** Write a triage report in `~/cs101/lab02/report.txt` using this template, then paste it into the practical:

```text
Title: Phishing / BEC attempt - INV-2026-0418
Analyst: <name>      Date/time: <now>
Verdict: Malicious (credential phishing + BEC payment redirection)
Summary (2-3 sentences):
Evidence: (headers, auth results, red flags)
IOCs (defanged): sender domains, IPs, URLs, attachment SHA256
ATT&CK mapping:
Recommended actions: (block, search mailboxes, notify finance, verify supplier by phone, user awareness)
```

### Checkpoint questions

Answer these in the **Lab 02 deliverable** practical.

1. List the three sender-related domains. Which one is a typosquat of which, and what character trick is used?
2. What are the SPF, DKIM and DMARC results? Explain in one sentence each what they mean for this email.
3. Why is the `Reply-To` header important in a BEC attempt?
4. What is the IP address of the originating mail server, and how did you identify it?
5. Give the SHA256 hash of the attachment and the URL the fake login form posts to (defanged).
6. List three social-engineering levers (e.g. urgency) used in the email body, quoting the words.
7. Your VirusTotal search of the attachment hash returned "No matches found". Does this prove the file is safe? Explain.
8. Map at least three observed steps to ATT&CK tactics and techniques.
9. Name one technical, one managerial and one operational control that would have stopped or reduced this attack.

### Stretch task

Write the DMARC DNS TXT record you would recommend for the *genuine* supplier domain `gulffreightlogistics.example` so that spoofed mail is rejected and aggregate reports go to `dmarc-reports@gulffreightlogistics.example`. Then explain why DMARC on the genuine domain would **not** stop mail from the typosquatted domain, and what control would.

### Cleanup

- Delete the decoded attachment: `rm ~/cs101/lab02/INV-2026-0418.html.txt` (keep `report.txt` and `iocs_urls.txt`).
- Close VirusTotal tabs; do not save the sample to your host.
- Optional: restore `S02-before-lab` if you changed anything else; then power off.

## No lab VM? Use the evidence pack

If your VM is not working yet, you can still complete most of this lab with the same evidence file, `lab02_invoice_phish.eml.txt` (attached to this lesson). It is byte-for-byte the sample used above; all names and addresses in it are reserved for documentation.

- **Safe viewing:** open the file in a plain text editor (Notepad, TextEdit in plain-text mode, or any code editor) and use its Find function. Do not open it in an email client or a browser, and **do not save it** from the editor: saving can change line endings and the hash.
- **Questions 1–4 and 6** need only reading: find the `Return-Path:`, `From:`, `Reply-To:`, `Received:` and `Authentication-Results:` headers and the text of the email body. Remember that the lowest `Received:` line is closest to the sender.
- **Question 5** needs the attachment decoded and hashed. On a macOS or Linux terminal on your own computer, steps 2 and 8–13 work as written (on macOS, use `shasum -a 256` in place of `sha256sum` and `md5` in place of `md5sum`). On Windows, follow "Question 5 on Windows" below.
- **Questions 7–9, the report and the stretch task** do not need a VM. For question 7, Part D runs in your normal host browser: search hashes only, never upload.

### Question 5 on Windows (PowerShell)

These steps use only tools built into Windows: `certutil` and `Get-FileHash`.

**W1.** Make a working folder and copy the evidence file into it:

```text
mkdir $HOME\cs101\lab02
cd $HOME\cs101\lab02
Copy-Item $HOME\Downloads\lab02_invoice_phish.eml.txt .
```

**W2.** Open `lab02_invoice_phish.eml.txt` in Notepad. Find the line `Content-Transfer-Encoding: base64`. Copy **only** the block of base64 text below it (the lines of letters and digits after the blank line), stopping before the closing `--==BOUNDARY_ESL_01==--` line. Paste it into a new Notepad file and save it as `attachment.b64` in the same folder. Close the original file **without saving**.

**W3.** Decode the attachment to a `.txt` file (so it cannot open in a browser), then hash it:

```text
certutil -decode attachment.b64 INV-2026-0418.html.txt
Get-FileHash .\INV-2026-0418.html.txt -Algorithm SHA256
Get-FileHash .\INV-2026-0418.html.txt -Algorithm MD5
```

`Get-FileHash` prints hashes in upper case; that is the same value as the lower-case output of `sha256sum`.

**W4.** Find where the fake form posts credentials, without opening the file in a browser:

```text
Select-String -Path .\INV-2026-0418.html.txt -Pattern 'action="[^"]+"' | ForEach-Object { $_.Matches.Value }
```

Defang the address before you record it (replace `http` with `hxxp` and each `.` with `[.]`).

Note in your deliverable that you used the evidence pack without a VM.

## Deliverable checklist

Submit everything as text in the **Lab 02 deliverable** practical (copy and paste terminal output; the practical accepts text, not images).

- The `sha256sum` line for the sample (step 2)
- The output of the Authentication-Results step (step 7)
- Both attachment hash lines (step 11)
- Your defanged IOC list (step 13)
- What you saw when searching the EICAR hash (step 15), in one or two sentences
- Answers to checkpoint questions 1–9
- Your triage report (step 18)
- Optional: your stretch task answer
- If you used the evidence pack without a VM, say so

## References

Arkko, J., Cotton, M., & Vegoda, L. (2010). *IPv4 address blocks reserved for documentation* (RFC 5737). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc5737

Eastlake, D., & Panitz, A. (1999). *Reserved top level DNS names* (RFC 2606). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc2606

UAE Government. (2021). *Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes*. The Official Portal of the UAE Government. https://u.ae/en/information-and-services/justice-safety-and-the-law/cyber-safety-and-digital-security/law-on-combatting-rumours-and-cybercrimes

VirusTotal. (n.d.). *How it works*. VirusTotal documentation. Retrieved October 10, 2026, from https://docs.virustotal.com/docs/how-it-works

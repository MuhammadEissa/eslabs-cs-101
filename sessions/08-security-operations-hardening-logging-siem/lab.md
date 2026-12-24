# Lab 08 — Log Investigation with Linux Tools and Splunk

## Objectives

Investigate a synthetic Linux authentication log from the fictional server `lab-web01`, first with `grep`, `awk`, `sort` and `uniq`, then in Splunk with SPL. Identify brute-force sources, the successful compromise and the attacker's post-login actions, then write an alert triage note mapped to MITRE ATT&CK with containment and baseline-hardening recommendations. (Objectives 8.3, 8.6, 8.7, with 8.1 practised through the hardening recommendations; CLO5.) Sources cited in this lab are listed in the References section of the Session 08 notes.

By the end of the lab you will have:

- verified the evidence file and counted failed and successful SSH logins per source with `grep`, `awk`, `sort` and `uniq`;
- repeated the investigation in Splunk with SPL, including a hand-built correlation search;
- written an alert triage note mapped to MITRE ATT&CK, with containment and hardening recommendations.

## Safety

> **Ethics and authorisation**
>
> - The log file is **synthetic** and uses only IP address ranges reserved for documentation (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24). No real system or person is involved.
> - Do **not** look up, scan, probe or "hack back" any IP address in this log or any IP address you find in real logs. Analysis is passive and limited to the provided file and your own lab VM.
> - Install Splunk only on your own lab VM. Do not upload the file or any real organisational log to third-party online services.
> - UAE Federal Decree-Law No. 34 of 2021 on Combatting Rumours and Cybercrimes criminalises unauthorised access to information systems (United Arab Emirates, 2021). Reading your employer's real logs also requires authorisation; in this course, your lab VM and the provided file are your only authorised scope.

## Real-tool procedure

**Time:** 75 minutes once Splunk is installed (reading and setup 10 min, Part A 20 min, Part B 30 min, Part C 15 min).

**Prerequisites:** Lab 1 (Ubuntu VM and basic Linux CLI), Lab 3 (`sha256sum`), Session 2 (MITRE ATT&CK basics). **Install Splunk Enterprise on your Ubuntu VM before you start Part B.** Follow Splunk's own installation instructions for the `.deb` package; you need a splunk.com account to download it, and the installation takes 15–20 minutes. Create an admin user when asked, then check that `http://localhost:8000` opens. If you cannot install it, use the evidence pack at the end of this lesson.

**Environment**

| Item | Detail |
|---|---|
| Ubuntu Desktop 24.04 LTS VM | Parts A and B; give the VM 8 GB RAM and 2 vCPUs while Splunk runs. Splunk's published reference hardware is sized for production deployments (Splunk, n.d.), not for a 57-event lab |
| Tools | `grep`, `awk`, `sort`, `uniq`, `cut`, `sha256sum` (preinstalled) |
| Splunk Enterprise | Current release, installed from the `.deb` package on the Ubuntu VM. A new installation runs under a **60-day Enterprise Trial** licence; it can then be switched to **Splunk Free**, which allows 500 MB/day of indexing but disables alerting and features that rely on user authentication (Splunk, 2026). The lab works under either licence except stretch step C3 |
| Lab file | `lab08_auth.log` (57 lines, SHA-256 `e442568815e756819a8569602bdeae928c9010cb9d44f5148103d0ae99ad3e00`), attached to this lesson |
| Worksheet | The **Lab 08 deliverable** in this course (checkpoint questions and triage note template) |

### Part A — Command-line investigation (20 min)

**A1. Set up and verify the evidence file.** Download `lab08_auth.log` from this lesson's resources into `~/Downloads`, then:

```bash
mkdir -p ~/lab8 && cp ~/Downloads/lab08_auth.log ~/lab8/ && cd ~/lab8
sha256sum lab08_auth.log
wc -l lab08_auth.log
```

Expected output:

```text
e442568815e756819a8569602bdeae928c9010cb9d44f5148103d0ae99ad3e00  lab08_auth.log
57 lab08_auth.log
```

If the hash differs, stop and download the file again: you would be analysing different evidence.

**A2. Read the format.** Open the file with `less lab08_auth.log` (press `q` to quit). Each line has: an ISO 8601 timestamp with UAE time zone (`+04:00`), the host name (`lab-web01`), the program and process ID (e.g., `sshd[1201]:`) and a message. Note the three message types that matter: `Failed password`, `Accepted password/publickey` and `sudo: ... COMMAND=`.

**A3. Which programs wrote the log?**

```bash
awk '{print $3}' lab08_auth.log | sed 's/\[.*//' | sort | uniq -c | sort -rn
```

Expected output:

```text
     44 sshd
      7 sudo:
      4 CRON
      2 useradd
```

`awk '{print $3}'` prints the third whitespace-separated field; `sed` strips the `[PID]`; `sort | uniq -c` counts identical lines; `sort -rn` sorts by count, highest first.

**A4. Count failed SSH passwords.**

```bash
grep -c "Failed password" lab08_auth.log
```

Expected output: a single number, the count of `Failed password` lines. Record it on your worksheet.

**A5. Failed logins per source IP.**

```bash
grep "Failed password" lab08_auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn
```

Expected output: one line per source IP in the form `<count> <IP address>`, highest count first. Record each line on your worksheet and check that the counts add up to the number A4 printed.

Every failure line ends `from <IP> port <N> ssh2`, so counting back from the last field (`NF`), the IP is `$(NF-3)`. This works whether or not the line contains "invalid user".

**A6. Which usernames were targeted?**

```bash
grep "Failed password" lab08_auth.log | awk '{print $(NF-5)}' | sort | uniq -c | sort -rn
```

Expected output: one line per username in the form `<count> <username>`, highest count first.

**A7. Combine IP and username.**

```bash
grep "Failed password" lab08_auth.log | awk '{print $(NF-3), $(NF-5)}' | sort | uniq -c | sort -k2,2 -k1,1rn
```

Expected output: one line per IP address and username pair in the form `<count> <IP address> <username>`, grouped by IP address.

Note how many different usernames each source tried, and whether any source concentrated on a single account.

**A8. When did each source attack?**

```bash
grep "Failed password" lab08_auth.log | awk '{ip=$(NF-3); t=substr($1,12,8); if (!(ip in first)) first[ip]=t; last[ip]=t} END {for (i in first) print i, first[i], last[i]}' | sort
```

Expected output: one line per source IP in the form `<IP address> <first HH:MM:SS> <last HH:MM:SS>`.

`substr($1,12,8)` extracts `HH:MM:SS` from the timestamp. Compare each source's failure count (A5) with the length of its window: many attempts within a minute is automated, not a user mistyping a password.

**A9. Did any login succeed?**

```bash
grep "Accepted" lab08_auth.log | awk '{print substr($1,12,8), $7, $9, $11}'
```

Expected output: one line per successful login in the form `<HH:MM:SS> <username> <source IP> <source port>`.

For each success, check whether the same source IP also appears in A5 and A8. If it does, note the account, how long after that source's last failure the login came and after how many failures.

**A10. Flag sources with failures followed by a success.**

```bash
grep -E "Failed password|Accepted" lab08_auth.log | awk '{for (k=1; k<NF; k++) if ($k=="from") ip=$(k+1); if ($4=="Failed") f[ip]++; else a[ip]++} END {for (i in f) if (a[i]>0) print "ALERT: " i " had " f[i] " failures then " a[i] " success(es)"}'
```

Expected output: one line for each source IP that had failed passwords and then a successful login, in the form `ALERT: <IP address> had <n> failures then <m> success(es)`.

This is a hand-made **correlation rule**, the same logic a SIEM uses.

**A11. What did the attacker do after logging in?** Replace `<account>` with the account that logged in from the flagged source in A9–A10:

```bash
grep -v "Failed password" lab08_auth.log | grep -w "<account>" | cut -d" " -f1,3-
```

If the output shows a new local account being created, run the command again with `grep -E "<account>|<new account>"` in place of `grep -w "<account>"` to follow that account too.

Expected output: the attacker's activity from the accepted login to the session close, one log line per event (timestamp, program and message), including the privileged commands and any account changes.

(`cut -d" " -f1,3-` drops the host-name field to keep lines short.)

**A12. List every privileged command.**

```bash
grep "COMMAND=" lab08_auth.log | awk -F"COMMAND=" '{split($1,a," "); print substr(a[1],12,8), a[4], "->", $2}'
```

Expected output: one line per sudo command in the form `<HH:MM:SS> <user> -> <command>`.

`-F"COMMAND="` makes awk split each line at the text `COMMAND=`, so `$2` is the command. Decide which commands are routine administration and which are not.

**A13. Spot the counting traps.**

```bash
grep -c "Invalid user" lab08_auth.log
grep -c "Failed password for invalid user" lab08_auth.log
grep "preauth" lab08_auth.log
```

Expected output: two counts, one per line, then each line that contains `[preauth]`.

Different message types give different counts, and a connection can close before any password result is logged. Find the lines that explain why the two counts differ, and always state which message you counted.

### Part B — The same investigation in Splunk (30 min)

Splunk reads the same 57 lines you analysed in Part A, so every search below should agree with a Part A result; the step text tells you which one. If a result differs, the cause is usually the upload (B2), the time range or a typing error in the search, not the evidence. Menu labels can differ slightly between Splunk versions.

**B1. Log in and create an index.** Browse to `http://localhost:8000` on the Ubuntu VM and log in as the admin user you created at install (under a Splunk Free licence there is no login page; you go straight in as administrator). Go to **Settings → Indexes → New Index**, name it `lab8`, keep defaults, **Save**. A separate index makes cleanup easy.

**B2. Upload the file.** **Settings → Add Data → Upload**, select `~/lab8/lab08_auth.log`, **Next**. On **Set Source Type**, choose **Source type:** **`linux_secure`** (search for it under *Operating System*). Check the preview shows **one event per line** with timestamps parsed from the start of each line. **Next** → Host: *Constant value* `lab-web01`; Index: `lab8` → **Review** → **Submit** → **Start Searching**.

**B3. Confirm the event count.** Set the time picker to **All time** for every search in this lab (the events are dated 5 October 2026).

```spl
index=lab8 sourcetype=linux_secure
| stats count
```

Record the count. It should equal the line count from A1; if you get fewer, check line breaking in B2. Note: Splunk displays times in the time zone of your Splunk user profile; if it is not set to Asia/Dubai (UTC+4), the clock times in the file will appear shifted.

**B4. Count failures.**

```spl
index=lab8 sourcetype=linux_secure "Failed password"
| stats count
```

Record the count and compare it with A4.

**B5. Extract fields with rex and count by source.** Depending on which add-ons are installed, the `linux_secure` source type may not extract `src` or `user` fields for these lines, so we extract them ourselves with `rex` (a regular expression with named groups):

```spl
index=lab8 sourcetype=linux_secure "Failed password"
| rex "for (?:invalid user )?(?<target_user>\S+) from (?<src>\d{1,3}(?:\.\d{1,3}){3}) port (?<src_port>\d+)"
| stats count by src
| sort - count
```

Record the table and compare it with A5.

**B6. Users tried per source.**

```spl
index=lab8 sourcetype=linux_secure "Failed password"
| rex "for (?:invalid user )?(?<target_user>\S+) from (?<src>\d{1,3}(?:\.\d{1,3}){3}) port (?<src_port>\d+)"
| stats count dc(target_user) AS distinct_users values(target_user) AS users earliest(_time) AS first latest(_time) AS last BY src
| convert ctime(first) ctime(last)
| sort - count
```

Record the result and compare the counts and users with A7 and the first and last times with A8. The times agree only if your Splunk profile uses UTC+4 (Asia/Dubai).

**B7. Failures over time with timechart.**

```spl
index=lab8 sourcetype=linux_secure "Failed password" earliest="10/05/2026:07:00:00" latest="10/05/2026:11:00:00"
| rex "from (?<src>\d{1,3}(?:\.\d{1,3}){3}) port"
| timechart span=1m count BY src
```

Switch to the **Visualization** tab and choose a column chart. Describe the bursts you see (which source, which minute, how many failures) and compare them with A8. The `earliest`/`latest` values are interpreted in your profile's time zone; widen them if your profile is not UTC+4.

**B8. Correlation: failures followed by success.** (`outcome` is used rather than `action` to avoid clashing with fields an add-on may define.)

```spl
index=lab8 sourcetype=linux_secure ("Failed password" OR "Accepted")
| rex "(?<outcome>Failed|Accepted) \S+ for (?:invalid user )?(?<target_user>\S+) from (?<src>\d{1,3}(?:\.\d{1,3}){3})"
| stats count(eval(outcome="Failed")) AS failures count(eval(outcome="Accepted")) AS successes values(target_user) AS users BY src
| where failures>=5 AND successes>0
```

Record the result and compare it with A10. Then remove the `where` line to see every source and compare with A5 and A9.

**B9. Privileged commands.**

```spl
index=lab8 sourcetype=linux_secure "COMMAND="
| rex "sudo:\s+(?<sudo_user>\S+) : .*COMMAND=(?<command>.*)$"
| table _time sudo_user command
| sort _time
```

Record the rows and compare them with A12.

**B10. Build the incident timeline.** Replace the placeholders with the source IP flagged in A10, the account it logged in to (A9) and the account created in A11:

```spl
index=lab8 sourcetype=linux_secure ("<source IP>" OR "<account>" OR "<new account>")
| sort _time
| table _time _raw
```

Record how many events the timeline holds and its first and last times, and compare them with A8 and A11. Copy the timeline rows as text into your worksheet as evidence for Part C.

### Part C — Alert triage note (15 min)

Assume your SIEM fired the alert built in B8: **"SSH brute force followed by successful login — lab-web01"**. Complete the template in your deliverable.

**Triage note template**

| Field | Your entry |
|---|---|
| Alert name / ID |  |
| Alert time and triage start time |  |
| Analyst |  |
| Affected host(s) and account(s) |  |
| Source IP(s) |  |
| Summary (2–3 sentences) |  |
| Timeline (key events with timestamps) |  |
| Verdict (TP / FP / benign TP) and justification |  |
| MITRE ATT&CK techniques (ID, name, evidence) |  |
| Impact assessment |  |
| Severity and escalation (to whom) |  |
| Recommended containment |  |
| Evidence preserved (files, hashes, searches) |  |
| Open questions / next steps |  |
| Detection tuning and hardening recommendations (at least three SSH/sudo baseline settings, CIS Benchmark style) |  |

Verify ATT&CK technique IDs and names on attack.mitre.org; do not rely on memory.

### Checkpoint questions (answer on the worksheet)

1. What is the SHA-256 hash of your lab file, and why check it before analysis?
2. How many failed password attempts are in the log, and how many came from each source IP?
3. Which source tried the most different usernames? List them. What does this pattern suggest about the attacker's knowledge of the server?
4. Which source succeeded, at what time, against which account, after how many failures?
5. What two privileged commands did the compromised account run, and why is each one significant?
6. In A13, why do the "Invalid user" and "Failed password for invalid user" counts differ?
7. Paste your Splunk `stats count by src` result (B5). Does it match A5? If not, what might explain the difference?
8. Describe the timechart (B7). What would a SIEM rule look like that fires on the largest burst but not on a user mistyping a password twice?
9. Is the B8 alert a true positive, false positive or benign true positive? Justify in two sentences.
10. Under Splunk Free, which part of this lab could you not turn into an automated alert, and why?

**Stretch task (optional).**

- **C1.** Calculate the average gap between failures per IP with awk (hint: convert `HH:MM:SS` to seconds) and explain what it says about automation.
- **C2.** Write a Sigma-style rule description (in plain English or YAML) for "new local account created via sudo within 10 minutes of an SSH password login".
- **C3.** Under the Enterprise Trial licence only: save B8 as an **alert** (Save As → Alert), scheduled every 5 minutes over the last 15 minutes, trigger when results > 0, action "Add to Triggered Alerts". (Exact dialog labels may vary by version.)
- **C4.** On your own Ubuntu VM, review `/etc/ssh/sshd_config` and list which settings would have prevented this incident (e.g., `PasswordAuthentication no`, `PermitRootLogin no`, `AllowUsers`). Do not restart SSH with changes unless you have console access to the VM.

**Cleanup.** In Splunk: **Settings → Indexes**, delete the `lab8` index (or keep it until your worksheet is graded). Delete any saved alert from C3. On the VM: `rm -rf ~/lab8`. If you no longer need Splunk, stop it with `sudo /opt/splunk/bin/splunk stop` to free RAM. If the index delete option is not shown in the web interface, use the command line: `sudo /opt/splunk/bin/splunk remove index lab8`.


## No lab VM? Use the evidence pack

The evidence for this lab is a single file, so you can do most of it without the Ubuntu VM.

- **Evidence file:** `lab08_auth.log` (synthetic Linux authentication log, 57 lines, documentation IP ranges only), attached to this lesson. Check its SHA-256 before you start: `e442568815e756819a8569602bdeae928c9010cb9d44f5148103d0ae99ad3e00`. On Windows, `Get-FileHash .\lab08_auth.log -Algorithm SHA256` in PowerShell prints the same value in upper case; on macOS, use `shasum -a 256 lab08_auth.log`.
- **Part A without Ubuntu:** the `grep`, `awk`, `sort`, `uniq` and `cut` commands also run in the macOS Terminal and in Git Bash or WSL on Windows. Column spacing in `uniq -c` output may differ slightly from the expected output shown; the counts do not. If you have no shell at all, open the file in a text editor and answer A4–A13 by reading and counting the lines; it is 57 lines long.
- **Part B without Splunk:** skip B1–B10 and checkpoint questions 7, 8 and 10, and write "no Splunk" in their place. Answer checkpoint 9 from your Part A evidence instead of the B8 search.
- **Part C:** unchanged; build the triage note from your Part A results.

## Deliverable checklist

Submit the **Lab 08 deliverable** with:

- The SHA-256 and line count of your copy of `lab08_auth.log` (A1).
- Part A: the output of A3–A13, pasted as text.
- Part B: the B5, B8 and B9 results pasted as text (copy the result table), a description of the B7 chart and the B10 timeline rows pasted as text (or "no Splunk" if you used the evidence-pack route).
- Part C: the completed triage note, including ATT&CK technique IDs checked on attack.mitre.org and at least three SSH or sudo hardening settings.
- Answers to checkpoint questions 1–10.
- Confirmation that you deleted the `lab8` index and any saved alert, or kept them only until grading.

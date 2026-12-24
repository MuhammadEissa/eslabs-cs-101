# Lab 04 — Linux Identity, Permissions & Why Weak Hashes Fail

## Objectives

Configure identities and access on a Linux system — create users and groups, apply file permissions and `sudo`, and set a password policy — then demonstrate *defensively*, against a provided lab hash file of deliberately weak test passwords only, why weak passwords fall quickly even when every hash is salted, and why length, blocklists, slow hashing and MFA are required. This proves objectives 4.6 and 4.7.

- Create users and a group, and verify membership (`useradd`, `usermod`, `getent`).
- Apply least-privilege file permissions (`chown`, `chmod`) and interpret the mode.
- Grant audited, scoped elevation with `sudo`, and set account policy with `chage`.
- Show, defensively, how a weak-password hash file falls, and name the controls that prevent it.

**Time:** 75 minutes. **Prerequisites:** Lab 1 (working Ubuntu 24.04 LTS VM, basic CLI, a user with `sudo`). **Environment:** Ubuntu Desktop 24.04 LTS VM. Tools: built-in `useradd`/`usermod`/`chmod`/`chown`/`chage`, and **John the Ripper** (`john`, Ubuntu package `john`, version 1.9.0 in the 24.04 repository) used **only** on the provided lab file. The VM hash file is `lab04_vm_md5crypt.txt`: download it from this lesson's resources into your VM home directory before Part E.

## Safety

You work **only on your own isolated lab VM**. The password-cracking step uses **only the provided `lab04_vm_md5crypt.txt` file (or, on the offline route, `lab04_hashes.txt`) of fake, deliberately weak test passwords created for this course** — never a real system's hashes, never another person's credentials, and never a file you were not given for this purpose. The purpose is defensive: to understand why strong policy and hashing matter. Unauthorised access to accounts or credentials is a criminal offence in the UAE under Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes. Do not attempt these techniques on any account that is not a lab test account. Take a VM snapshot before you start.

## Real-tool procedure

### Part A — Users and groups (12 min)

**A1.** Create a group and two test users (all fictitious lab accounts):

```text
sudo groupadd analysts
sudo useradd -m -s /bin/bash -G analysts alice
sudo useradd -m -s /bin/bash -G analysts bob
```

**A2.** Verify membership and identity:

```text
id alice
getent group analysts
```

Expected: `id alice` shows `uid=...(alice) ... groups=...(analysts)`; `getent` lists `analysts:x:<gid>:alice,bob`.

**A3.** Set passwords for the test accounts when prompted:

```text
sudo passwd alice
sudo passwd bob
```

> **Checkpoint Q1:** Which AAA component does creating `alice` and assigning her to `analysts` support — identification, authorisation, or both? Explain.

### Part B — File permissions and least privilege (15 min)

**B1.** Create a shared file and inspect default permissions:

```text
sudo mkdir -p /srv/analysts && cd /srv/analysts
sudo touch report.txt
ls -l report.txt
```

Expected: a line like `-rw-r--r-- 1 root root 0 ... report.txt`.

**B2.** Give the `analysts` group ownership and read/write, remove access for others (least privilege):

```text
sudo chown root:analysts report.txt
sudo chmod 660 report.txt
ls -l report.txt
```

Expected: `-rw-rw---- 1 root analysts 0 ... report.txt`.

**B3.** Interpret the mode. Explain the three permission triads (owner, group, other) and the numeric meaning (`6` = rw-, `0` = ---).

> **Checkpoint Q2:** After `chmod 660`, can a user who is NOT in `analysts` read `report.txt`? Which access-control model is Linux file permission an example of?

### Part C — sudo and privilege (12 min)

**C1.** Grant `alice` administrative rights by adding her to the `sudo` group, and confirm `bob` has none:

```text
sudo usermod -aG sudo alice
groups alice
groups bob
```

Expected: `alice` lists `sudo`; `bob` does not.

**C2.** Think about this and note your answer: membership of the `sudo` group is still *standing* privilege — `alice` keeps admin rights until someone removes her. Contrast it with *just-in-time* elevation, where rights are granted for a limited window and then revoked automatically, and with logging in directly as root. Explain why direct root login is usually disabled, and what `sudo` already gains over a shared root password (every elevated command runs under, and is logged against, her own identity).

> **Checkpoint Q3:** Why is adding a user to `sudo` preferable to sharing the root password? Reference least privilege and accounting (audit) in your answer.

### Part D — Password policy (12 min)

**D1.** View and set account ageing / policy on a test account (NIST now advises against *forced* rotation — this step shows the mechanism):

```text
sudo chage -l alice
sudo chage -M 365 -m 1 -W 14 alice
sudo chage -l alice
```

Expected: the maximum-days value changes to 365 with a 14-day warning.

**D2.** Inspect the password-quality mechanism (do not weaken it):

```text
grep -i "pam_pwquality\|pam_unix" /etc/pam.d/common-password
```

Expected: lines referencing `pam_pwquality.so` and/or `pam_unix.so` (the modules that enforce length/complexity and hashing).

> **Checkpoint Q4:** Based on the Student Notes, which TWO changes does current NIST SP 800-63B-4 guidance favour over forced 90-day rotation and complexity rules?

### Part E — Why weak hashes fail (defensive demonstration, 24 min)

This part uses **only the provided `lab04_vm_md5crypt.txt`** — fake, deliberately weak test passwords. Check that you have downloaded that file from this lesson before you continue.

**E1.** Look at the provided file (six fake accounts, each a username and an md5crypt `$1$` hash of a deliberately weak test password):

```text
cd ~ && cat lab04_vm_md5crypt.txt
```

Expected: six lines in `username:$1$salt$hash` format, for the fictitious accounts `analyst1`, `analyst2`, `helpdesk`, `intern`, `backup_svc`, `guest_test`. The hashes are md5crypt (the `$1$` prefix), a fast format John 1.9.0 recognises by itself.

**E2.** Run John the Ripper against the provided file only, in default mode (John auto-detects the md5crypt format and runs its built-in wordlist and rules):

```text
john lab04_vm_md5crypt.txt
```

Expected: John loads "6 password hashes ... (md5crypt ...)" and cracks all six trivial test passwords quickly (typically within seconds), printing each recovered value next to its username.

**E3.** Show the recovered results and reflect:

```text
john --show lab04_vm_md5crypt.txt
```

Expected: a list pairing each test account with its (deliberately weak) recovered password, and the line `6 password hashes cracked, 0 left`.

**E4.** **Now the defensive point.** Notice that every md5crypt line already carries its own per-user salt (the field between the second and third `$`) — and the file still fell in seconds. Salting stops precomputed (rainbow) tables and hides when two users share a password, but it does nothing against a dictionary attack on a weak password: the attacker simply hashes each candidate word with that account's salt. Think about what would actually have helped, and note your answer: (a) a long (15+ character), unique password checked against a blocklist would not be in any dictionary, and (b) a **slow, cost-tuned** hash (ideally memory-hard, e.g. Argon2 or scrypt; bcrypt is slow but not memory-hard) would make each guess thousands of times more expensive than fast md5crypt, turning "seconds" into "infeasible." Multi-factor authentication would make even a cracked password insufficient on its own.

> **Checkpoint Q5:** These hashes were already salted per user, yet they fell almost immediately. Explain what the salt did and did not protect against, name the policy change and the storage change that would have stopped them falling so quickly, and state which single additional control would make a cracked password useless to an attacker.

**Stretch task.** Without cracking anything, explain how `/etc/shadow` on a modern Linux system stores passwords: identify from a `sudo grep alice /etc/shadow` line the hash scheme prefix (e.g. `$6$` = SHA-512 crypt, `$y$` = yescrypt) and the salt field, and relate these to salting and key stretching. Do not copy, share or attempt to crack real `/etc/shadow` entries — this is a read-only inspection of your own lab VM to identify the *format* only.

**Cleanup.** Remove the test accounts, group and lab files:

```text
sudo userdel -r alice
sudo userdel -r bob
sudo groupdel analysts
sudo rm -rf /srv/analysts
rm -f ~/lab04_vm_md5crypt.txt ~/.john/john.pot 2>/dev/null; sudo rm -f /root/.john/john.pot 2>/dev/null
```

Confirm with `id alice` (expected: `no such user`). If you have the disk space, take a VM snapshot named `after-lab4`.

## No lab VM? Use the evidence pack

If you cannot run the VM, you can still complete the defensive objective (4.7) offline with the provided synthetic evidence pack. It uses **salted SHA-256** rather than md5crypt, because SHA-256 can be reproduced with any standard tool (no John the Ripper needed). The real-tool Part E above, using John against md5crypt, stays exactly as written; this offline path only changes the hash scheme so you can verify guesses by hand.

**The scheme (read carefully).** The file `lab04_hashes.txt` has one account per line in the format `username:salt:sha256hex`, where `sha256hex = SHA-256(salt + password)`. The `salt` is an ASCII string **prepended** to the password before hashing (no binary decoding is needed). The accompanying `lab04_wordlist.txt` is the candidate list; "cracking" here means: for each account, hash every candidate word with that account's salt and look for a digest that matches the account's `sha256hex` column.

**P1.** Verify one guess by hand. Concatenate the salt and the candidate password and hash the result, then compare to the digest column:

```text
echo -n "<salt><password>" | sha256sum
```

For example, for `analyst1` with salt `8ed767c3` and candidate `dragon`, run `echo -n "8ed767c3dragon" | sha256sum` and compare the result with the digest column for `analyst1`. If they differ, `dragon` is not the password; try the next word. You may equally use `openssl dgst -sha256` or Node `crypto.createHash('sha256').update(salt + word).digest('hex')`.

**P2.** Crack all six accounts. Hash each word in `lab04_wordlist.txt` with each account's salt and match against the digest column. All six accounts crack. Record the recovered `username:password` pairs.

**P3.** Answer the offline checkpoints in your worksheet:

- List the six recovered weak passwords (the offline form of Part E's result).
- Q5 offline: every line in `lab04_hashes.txt` is already salted per user, yet all six fell. Explain what the salt did and did not protect against, name the policy change and the storage change that would have stopped these falling so quickly, and state the single additional control that makes a cracked password useless.
- Explain why the per-user salt means an attacker cannot reuse one precomputed table across all six accounts, and why it still did not stop your wordlist attack.

The teaching point is identical to the real-tool lab: salting is necessary but not sufficient — weak passwords fall quickly to a wordlist even when salted, so length and blocklists, slow hashing and MFA are what protect a real store.

## Deliverable checklist

Submit the Lab 4 worksheet (`Lab 04 deliverable` in the practical) with:

- Evidence that `alice` and `bob` were created and `alice` is in `analysts` (Part A), and the Q1 answer.
- The `ls -l report.txt` mode after `chmod 660`, with the Q2 answer (no access for others; DAC).
- Confirmation `alice` has `sudo` and `bob` does not, with the Q3 answer (least privilege + audit).
- The `chage -l` output showing the policy change, with the Q4 answer (length + blocklist).
- For Part E (on the VM, or Part P on the evidence pack): the six recovered test passwords and your Q5 answer.
- Confirmation that cleanup was run and all accounts, the group and the hash/pot files were removed.

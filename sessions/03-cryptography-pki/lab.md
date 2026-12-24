# Lab 03 — OpenSSL, Hashing & Certificates

## Objectives

Perform the core cryptographic operations by hand: hash and verify a file's integrity, encrypt and decrypt data with AES, generate an RSA key pair, create and verify a digital signature, and inspect a real website's certificate chain. This makes objectives 3.2, 3.3, 3.4 and 3.5 concrete.

- Hash a file and verify integrity with `sha256sum`.
- Encrypt and decrypt data with AES-256 (`openssl enc`).
- Generate an RSA key pair, sign a file and verify the signature.
- Inspect a live certificate chain and read its issuer and validity dates.

**Time:** 75 minutes. **Prerequisites:** completed Lab 1 (working Ubuntu 24.04 LTS VM, basic CLI). **Environment:** Ubuntu Desktop 24.04 LTS VM with OpenSSL (pre-installed) and `sha256sum` / `coreutils`. Confirm with `openssl version` and `sha256sum --version`. Reference build for this lab: OpenSSL 3.0.13 on Ubuntu 24.04. Internet access is only needed for Part E.

## Safety

You work **only on your own isolated lab VM** and your own files. Inspecting a public website's certificate is a normal, read-only client action. Do not use these tools against systems you do not own or lack written authorisation to test. Unauthorised access to systems and data is a criminal offence in the UAE under Federal Decree-Law No. 34 of 2021 on combatting rumours and cybercrimes. Never upload confidential files to online services. Take a VM snapshot before you start so you can roll back cleanly.

## Real-tool procedure

### Part A — Hashing and integrity (12 min)

**A1.** Create a working directory and a test file:

```text
mkdir -p ~/lab3 && cd ~/lab3
echo "ESLabs Academy - Cybersecurity 101" > message.txt
```

**A2.** Produce a SHA-256 digest:

```text
sha256sum message.txt
```

Expected output is one 64-hex-character digest followed by the filename. Using `echo` exactly as above (which appends a trailing newline) on Ubuntu 24.04, the digest is:

```text
4223a973cc216dcdecff6f1be0d23bb4117f72a7d40b8f7ec956e144721bd040  message.txt
```

If your digest differs, your file's bytes differ (e.g. a different trailing newline or editor) — which is itself the integrity lesson.

**A3.** Save the digest to a file, then verify integrity:

```text
sha256sum message.txt > message.sha256
sha256sum -c message.sha256
```

Expected: `message.txt: OK`.

**A4.** Now tamper with the file and re-check:

```text
echo "tampered" >> message.txt
sha256sum -c message.sha256
```

Expected: `message.txt: FAILED` and a warning that 1 computed checksum did NOT match.

**A5.** Restore the file so later parts work:

```text
echo "ESLabs Academy - Cybersecurity 101" > message.txt
```

> **Checkpoint Q1:** Why did one extra line change the entire digest, and what security property does this demonstrate?

### Part B — Symmetric encryption with AES (14 min)

**B1.** Encrypt the file with AES-256 in CBC mode, using a password-derived key (PBKDF2):

```text
openssl enc -aes-256-cbc -pbkdf2 -salt -in message.txt -out message.enc
```

Enter a passphrase when prompted. Inspect that the output is not readable with `cat message.enc` (expected: binary/garbled ciphertext).

**B2.** Decrypt it back:

```text
openssl enc -d -aes-256-cbc -pbkdf2 -in message.enc -out message.dec
cat message.dec
```

Expected: the original text, `ESLabs Academy - Cybersecurity 101`.

**B3.** Try decrypting with the wrong passphrase and observe the failure (a "bad decrypt" error).

> **Checkpoint Q2:** What are the roles of `-salt` and `-pbkdf2` here, and why is a wrong passphrase unable to recover any readable data?

### Part C — RSA key pair, signing and verification (20 min)

**C1.** Generate a 2048-bit RSA private key and extract its public key:

```text
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.pem
openssl pkey -in private.pem -pubout -out public.pem
```

**C2.** Inspect the public key (safe to share) and keep the private key protected (never share it):

```text
cat public.pem
```

Expected: a `-----BEGIN PUBLIC KEY-----` block.

**C3.** Create a digital signature of the message with the **private** key:

```text
openssl dgst -sha256 -sign private.pem -out message.sig message.txt
```

**C4.** Verify the signature with the **public** key:

```text
openssl dgst -sha256 -verify public.pem -signature message.sig message.txt
```

Expected output: `Verified OK`.

**C5.** Simulate tampering: change `message.txt` (e.g. `echo x >> message.txt`) and re-run the verify command. Expected output: `Verification failure`. Then restore the original line.

> **Checkpoint Q3:** Which key signed and which key verified? Name the three security properties a successful verification demonstrates.

### Part D — Hybrid intuition (6 min)

Think about why real systems do not RSA-encrypt large files directly, and note your reasons before you answer Q4. A thought experiment: AES handles gigabytes per second; RSA handles only small inputs and is far slower.

> **Checkpoint Q4:** In one sentence, describe how TLS uses asymmetric cryptography *once* and symmetric cryptography for the *rest* of the session.

### Part E — Inspect a real certificate chain (18 min)

**E1.** Connect to a public HTTPS site and view the presented certificates (read-only client action):

```text
openssl s_client -connect www.tdra.gov.ae:443 -servername www.tdra.gov.ae -showcerts < /dev/null
```

If that host is unreachable from your lab network, use `www.comptia.org:443`.

**E2.** Extract and read the leaf certificate's key fields. Use the host you chose in E1 (the example below shows the fallback host; substitute `www.tdra.gov.ae` in both places if that one worked):

```text
echo | openssl s_client -connect www.comptia.org:443 -servername www.comptia.org 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

Expected: lines showing `subject=`, `issuer=` (the CA), and `notBefore` / `notAfter` validity dates.

**E3.** Identify in the `-showcerts` output where the **leaf**, **intermediate** and chain to the **root** appear, and note the `issuer` of each.

> **Checkpoint Q5:** From your output, what is the issuing CA, when does the certificate expire, and how many certificates were in the presented chain?

**Stretch task.** Generate a self-signed certificate and explain why a browser would warn about it:

```text
openssl req -x509 -newkey rsa:2048 -keyout selfkey.pem -out selfcert.pem -days 365 -nodes -subj "/CN=lab.local"
openssl x509 -in selfcert.pem -noout -issuer -subject
```

Observe that `issuer` and `subject` are identical — there is no external CA, so no chain of trust exists.

**Cleanup.** Remove sensitive key material and lab files:

```text
cd ~ && rm -rf ~/lab3
```

Confirm removal with `ls ~/lab3` (expected: "No such file or directory"). If you have the disk space, take a VM snapshot named `after-lab3`.

## No lab VM? Use the evidence pack

If you cannot run the VM, you can still complete the integrity objective (3.2) offline with the provided synthetic evidence pack `lab03_files.json`. The pack covers Part A only: Parts B (AES), C (RSA signing), D (hybrid intuition) and E (live certificate chain) need OpenSSL on a VM, and there is no offline equivalent for them. If you take the pack route, submit Part A from the pack and complete Parts B–E when you have VM access; the practical is scored accordingly (see the deliverable checklist). It is fully synthetic and safe to open. It contains four small files — `message.txt`, `policy.txt`, `invoice.txt` and `tampered.txt` — each with its literal `content`. Your task is to hash each file's content with SHA-256, confirm the digests, and identify the tampered file by comparing against the clean baseline.

**P1.** Hash every file's content and print the digest beside its name (any machine with Node.js, no VM needed):

```text
node -e "const d=require('./lab03_files.json');const c=require('crypto');for(const f of d.files)console.log(c.createHash('sha256').update(f.content).digest('hex'), f.name)"
```

**P2.** Compare `message.txt` and `tampered.txt`. They start from the same baseline line, but `tampered.txt` has an extra line appended, so its digest is completely different — the same avalanche effect you would see with `sha256sum` in Part A.

**P3.** Answer the offline checkpoints in your worksheet:

- Why does appending one line to `tampered.txt` change its entire digest, and what property does this demonstrate? (This is the offline form of Checkpoint Q1.)
- Record the SHA-256 digest of `message.txt` and confirm it matches the real-tool value `4223a973cc216dcdecff6f1be0d23bb4117f72a7d40b8f7ec956e144721bd040`.
- State how a published digest lets a downloader detect tampering before trusting a file.

The recovered digests are the instructor key; your four values must match the key exactly, byte for byte.

## Deliverable checklist

Submit the Lab 3 worksheet (`Lab 03 deliverable` in the practical). Parts B–E can only be done on a VM. A submission that uses the evidence pack instead of the VM is marked on Part A only (20 of the 100 points) until Parts B–E are completed on a VM and added. Include:

- The SHA-256 digest of `message.txt` and a one-line explanation of the integrity property (Part A on the VM, or the offline pack — the only part the pack covers).
- Evidence of a successful AES encrypt/decrypt round trip, and what `-salt` and `-pbkdf2` do (Part B).
- The `Verified OK` result and a statement of which key signed and which verified, naming the three signature properties (Part C).
- One sentence describing the hybrid asymmetric-then-symmetric design of TLS (Part D).
- For Part E (VM only, needs outbound HTTPS): the issuing CA, the certificate expiry, and the number of certificates in the chain.
- Confirmation that cleanup was run and all key material removed.

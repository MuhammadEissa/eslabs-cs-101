# Session 03 notes

## Overview

This session gives learners the working vocabulary and hands-on intuition of applied cryptography: what hashing, symmetric encryption and asymmetric encryption actually do, and when each is the right tool. It builds from the integrity and confidentiality goals of the CIA triad (Session 1) toward the systems that make everyday trust possible — digital signatures, certificates and the public key infrastructure (PKI) behind every HTTPS padlock. Learners finish able to reason about key exchange, salting, the chain of trust and certificate revocation, and to perform these operations themselves with OpenSSL. The session covers CompTIA Security+ SY0-701 objective 1.4 (cryptographic solutions) and supports NICE work roles PD-WRL-001 Defensive Cybersecurity and DD-WRL-001 Cybersecurity Architecture (introductory). It delivers course learning outcome CLO3 (apply cryptographic concepts using command-line tools).

## Learning objectives

By the end of this session the learner can:

- **3.1** Distinguish symmetric from asymmetric encryption and select the appropriate type for a given confidentiality or performance requirement.
- **3.2** Explain how hashing and salting protect integrity and stored passwords, and identify weak versus strong hash functions.
- **3.3** Describe how digital signatures provide integrity, authentication and non-repudiation using a key pair.
- **3.4** Trace the chain of trust in a PKI, including certificate authorities (CAs), intermediate CAs, and the role of CRL and OCSP in revocation.
- **3.5** Apply OpenSSL and hashing utilities to hash files, encrypt and decrypt data, generate an RSA key pair, sign and verify data, and inspect a website certificate chain.
- **3.6** Compare data-protection techniques for data at rest and in transit, and classify obfuscation methods (steganography, tokenisation, masking).

## 1. Why cryptography matters

Cryptography is the mathematics of protecting information so that only authorised parties can read it, confirm it has not changed, and prove who produced it. Almost every control you will meet in this course relies on it: HTTPS, VPNs, disk encryption, password storage, software updates and digital certificates all stand on a small set of primitives. Security+ treats cryptography as foundational because a professional who misunderstands it tends to misuse it — choosing a reversible encoding where a one-way hash is needed, or trusting a certificate without understanding what the trust actually rests on.

Three of the goals from Session 1 map directly onto cryptographic tools:

- **Confidentiality** — keeping data secret — is provided by **encryption**.
- **Integrity** — detecting change — is provided by **hashing** and, with authentication added, by **digital signatures**.
- **Non-repudiation** — preventing a signer from later denying their action — is provided by **digital signatures**.

A term to retire from the start: *encoding* (such as Base64) is not encryption. Encoding changes the representation of data for transport and uses no key; anyone can reverse it. Encryption requires a key and is designed to resist an adversary who knows the algorithm but not the key. This follows **Kerckhoffs's principle**: a system should remain secure even if everything about it except the key is public knowledge (Kerckhoffs, 1883). Modern cryptography is public and peer-reviewed; "security by obscurity" of the algorithm is a mistake.

## 2. Symmetric encryption

In **symmetric encryption** the same secret key both encrypts and decrypts. It is fast and well suited to protecting large amounts of data — files, disks, database contents, the bulk payload of a network session.

The dominant symmetric algorithm is the **Advanced Encryption Standard (AES)**, standardised by NIST in FIPS 197 (NIST, 2001). AES is a **block cipher**: it encrypts fixed-size 128-bit blocks and supports key sizes of 128, 192 or 256 bits. Because real messages are longer than one block, a **mode of operation** chains the blocks together. You should recognise:

| Mode | Property | Note |
|---|---|---|
| ECB (Electronic Codebook) | Each block encrypted independently | Weak — identical plaintext blocks produce identical ciphertext, leaking patterns. Avoid. |
| CBC (Cipher Block Chaining) | Each block XORed with the previous ciphertext | Needs a random initialisation vector (IV); provides confidentiality but not integrity on its own. |
| GCM (Galois/Counter Mode) | Counter mode plus an authentication tag | Provides both confidentiality and integrity (authenticated encryption). Preferred for TLS. |

AES is a block cipher, but a second family exists: the **stream cipher**, which encrypts data one byte or bit at a time by combining it with a pseudo-random keystream. The modern stream cipher you should recognise is **ChaCha20** (often paired with the Poly1305 authenticator as ChaCha20-Poly1305), favoured on mobile and low-power devices where it outperforms AES without hardware acceleration (IETF, 2018). The obsolete stream cipher **RC4** must not be used. As a rule of thumb: block ciphers (AES) suit files and disks; stream ciphers suit continuous real-time streams, though in practice AES-GCM dominates both.

The practical weakness of symmetric encryption is **key distribution**: both parties need the same secret key, but how do they share it safely over an untrusted network without an eavesdropper capturing it? That problem is solved by asymmetric cryptography.

A worked example makes the trade-off concrete. Imagine ten colleagues who must all exchange encrypted messages with one another. With symmetric-only keys, every *pair* needs its own shared secret, giving n(n−1)/2 = 45 keys to distribute and protect; for 1,000 people that explodes to nearly half a million keys. With asymmetric cryptography each person needs only one key pair (their own public and private key), so ten people need ten pairs and a thousand people need a thousand — the public keys can be published openly. This dramatic reduction in key-management burden, not speed, is the real reason public-key cryptography transformed security.

## 3. Asymmetric encryption

**Asymmetric encryption** (also called public-key cryptography) uses a mathematically linked **key pair**: a **public key** that can be shared freely and a **private key** that is never shared. What one key encrypts, only the other can decrypt. This gives two distinct uses:

- **Confidentiality:** anyone encrypts with the recipient's *public* key; only the recipient, holding the matching *private* key, can decrypt.
- **Authentication / signatures:** the owner encrypts (signs) with their *private* key; anyone can verify with the matching *public* key, proving the data came from that key holder.

The best-known algorithm is **RSA** (Rivest–Shamir–Adleman), whose security rests on the difficulty of factoring the product of two large primes (Rivest, Shamir & Adleman, 1978). RSA keys must be large — 2048 bits is today's common minimum, 3072 or 4096 bits for longer-term protection. **Elliptic Curve Cryptography (ECC)** achieves equivalent strength with much smaller keys (a 256-bit ECC key is roughly comparable to a 3072-bit RSA key), which is why mobile and TLS increasingly use it.

Asymmetric operations are far slower than symmetric ones, so they are not used to encrypt bulk data. Instead systems combine the two in a **hybrid** approach: asymmetric cryptography is used once, to agree or deliver a random symmetric key (the **session key**), and the fast symmetric cipher then protects the actual traffic. This is exactly how TLS works.

## 4. Key exchange

**Key exchange** is how two parties establish a shared symmetric key over an insecure channel. The classic method is **Diffie–Hellman (DH)**, which lets two parties derive the same secret by exchanging only public values; an eavesdropper who sees the exchange still cannot compute the secret (Diffie & Hellman, 1976). Modern TLS uses the elliptic-curve, ephemeral variant **ECDHE**. "Ephemeral" means a fresh key pair is generated for each session, which provides **perfect forward secrecy (PFS)**: if a server's long-term private key is later stolen, past recorded sessions still cannot be decrypted, because their session keys were temporary and never stored.

## 5. Hashing and salting

A **cryptographic hash function** takes an input of any size and produces a fixed-length **digest** (a "fingerprint"). It is **one-way** (you cannot reverse the digest back to the input) and **deterministic** (the same input always gives the same digest). A good hash is **collision-resistant**: it is computationally infeasible to find two different inputs with the same digest. Hashing provides **integrity**, not confidentiality — it does not hide data, it detects change.

| Algorithm | Digest size | Status |
|---|---|---|
| MD5 | 128-bit | Broken — practical collisions exist; never use for security (NIST, 2022). |
| SHA-1 | 160-bit | Deprecated — collisions demonstrated (SHAttered, 2017); being removed from use. |
| SHA-256 / SHA-512 | 256 / 512-bit | Current standard (SHA-2 family, FIPS 180-4). Recommended. |
| SHA-3 | variable | Newer standard (FIPS 202), different internal design; alternative to SHA-2. |

Common uses of hashing: verifying a downloaded file matches the publisher's posted digest; detecting tampering in logs; and storing passwords. For passwords, plain hashing is not enough, for two reasons:

1. Identical passwords produce identical hashes, so an attacker who steals the database sees which users share a password, and can precompute a dictionary of hashes (a **rainbow table**) to reverse common ones.
2. General-purpose hashes like SHA-256 are *fast*, which helps an attacker guess billions of candidates per second.

The fixes are **salting** and **key stretching**. A **salt** is a unique random value added to each password before hashing, so identical passwords hash differently and precomputed tables become useless. **Key stretching** uses a deliberately slow, resource-heavy password-hashing function so each guess costs real time and memory. Use purpose-built password hashes — **bcrypt, scrypt, Argon2** or **PBKDF2** — never a bare SHA-256. NIST SP 800-63B-4 (2025) requires that stored passwords be salted and hashed using a suitable password-hashing scheme, with a salt of at least 32 bits and a cost factor set as high as practical and raised over time (NIST, 2025). We return to this in Session 4.

A related construction is the **HMAC (Hash-based Message Authentication Code)**, which combines a hash with a secret key to prove both integrity *and* that the message came from someone holding the key. The difference between a plain hash and an HMAC matters: a plain hash detects *accidental* change, but an attacker who alters a message can simply recompute the hash to match — so a bare hash alone does not prove authenticity. An HMAC uses a shared secret key, so only parties who hold the key can produce a valid code; this is how APIs verify that requests have not been forged or tampered with in transit.

A quick worked example of why salting changes everything: suppose two users both choose the weak password `Sunshine`. Hashed with plain SHA-256, both rows in the database store the *identical* digest, so an attacker instantly sees they share a password and can look that one digest up in a precomputed table. Now add a unique random salt to each — user A gets salt `9f2a…`, user B gets salt `c71e…`. The stored values become the hash of (salt A + `Sunshine`) and the hash of (salt B + `Sunshine`), which are completely different, reveal nothing about reuse, and cannot be found in any table built in advance because the attacker could not have known the salts. The attacker must now attack each password individually, and if the hash is also *slow*, each guess costs real time.

## 6. Digital signatures

A **digital signature** proves three things at once: the data has not changed (**integrity**), it came from the holder of a specific private key (**authentication**), and the signer cannot later deny it (**non-repudiation**). The mechanism combines hashing and asymmetric cryptography:

1. The sender **hashes** the message to get a digest.
2. The sender encrypts that digest with their **private key** (RSA intuition) — this encrypted digest is the signature.
3. The receiver decrypts the signature with the sender's **public key** to recover the original digest, independently hashes the received message, and compares. If the two digests match, the message is authentic and unaltered.

Note the direction is the reverse of confidentiality: signing uses the *private* key and verifying uses the *public* key. Only the private-key holder could have produced a signature that the public key validates — which is precisely why it supports non-repudiation. Software vendors sign their updates this way so your system can refuse a tampered or forged package.

## 7. Certificates, CAs and the chain of trust

Public-key cryptography has one remaining gap: how do you know a public key really belongs to the organisation you think it does, rather than to an attacker performing an on-path (man-in-the-middle) attack? The answer is a **digital certificate** — a file that binds a public key to an identity (such as a domain name) and is **signed by a trusted third party** called a **certificate authority (CA)**. The standard format is **X.509**, and a certificate contains the subject identity, the public key, validity dates, the issuing CA and the CA's signature.

Trust is built as a **chain of trust (certification path)**:

- A small number of **root CAs** have their certificates pre-installed and trusted by operating systems and browsers (the **trust store**). Root keys are kept offline and precious.
- Roots sign **intermediate CA** certificates.
- Intermediates sign the **end-entity (leaf)** certificate for an actual website.

When your browser connects to a site, the server presents its leaf certificate plus the intermediates. The browser verifies each signature up the chain until it reaches a root it already trusts. If every link validates and the names and dates are correct, the padlock appears. **Certificate pinning** can further restrict a client to accept only a specific certificate or CA for a given service.

Certificate types you should recognise: **Domain Validated (DV)** (proves control of the domain only), **Organisation Validated (OV)** and **Extended Validation (EV)** (verify the legal organisation); **wildcard** (covers all sub-domains of a name) and **Subject Alternative Name (SAN)** (one certificate listing multiple names). A **certificate signing request (CSR)** is what a subject sends to a CA to request a certificate; it contains the public key and identity, signed by the subject's private key.

## 8. Revocation: CRL and OCSP

Sometimes a certificate must be distrusted before it expires — for example if its private key is stolen. Two mechanisms communicate this:

- **Certificate Revocation List (CRL):** a signed list of revoked serial numbers published by the CA. Clients download it periodically. CRLs can grow large and lag reality.
- **Online Certificate Status Protocol (OCSP):** the client asks the CA (or a responder) in real time whether a specific certificate is still valid. **OCSP stapling** improves privacy and performance by having the web server attach a recent, CA-signed status response to its own certificate, so the client need not contact the CA separately.

A current trend reinforces why revocation matters less if certificates simply live shorter lives: the CA/Browser Forum has agreed (Ballot SC-081v3) to cut the maximum lifetime of public TLS certificates in stages — to 200 days from 15 March 2026, 100 days from 15 March 2027, and 47 days from 15 March 2029 (CA/Browser Forum, 2025). Shorter lifetimes shrink the window a stolen certificate is useful and push organisations toward automated renewal (for example via ACME / Let's Encrypt).

## 9. TLS: putting it together

**Transport Layer Security (TLS)** is the protocol behind HTTPS and most secure network traffic. It uses every concept above. In a simplified TLS 1.3 handshake: the client and server agree on parameters, use **ECDHE key exchange** to establish a shared **session key**, the server proves its identity with its **X.509 certificate** (which the client validates up the **chain of trust**), and all subsequent application data is protected with fast **AES-GCM** symmetric encryption that provides both confidentiality and integrity. TLS 1.2 (2008) and TLS 1.3 (2018) are the versions you should see in use; SSL and TLS 1.0/1.1 are obsolete and should be disabled (IETF, 2018).

## 10. Encryption at rest and in transit

Data has three **states**, and different controls protect each:

- **Data in transit** (moving across a network) — protected by TLS, IPsec VPNs, SSH, SFTP.
- **Data at rest** (stored) — protected by **full-disk encryption** (e.g. BitLocker, LUKS), **file/folder encryption**, and **database or transparent data encryption (TDE)**.
- **Data in use** (in memory, being processed) — the hardest to protect; emerging approaches include confidential-computing enclaves.

Hardware helps: a **Trusted Platform Module (TPM)** is a chip that securely stores keys on an endpoint; a **Hardware Security Module (HSM)** is a dedicated appliance for generating and protecting keys at scale; and cloud **key management services (KMS)** centralise key lifecycle. **Key escrow** is the controlled storage of a copy of keys so encrypted data is not lost if a key holder leaves — useful but a sensitive trust decision.

## 11. Obfuscation: steganography, tokenisation, masking

These techniques hide or substitute data rather than encrypting it, and are often confused with encryption:

- **Steganography** hides the *existence* of a message by concealing it inside another file (an image, audio or video). It provides secrecy of presence, not cryptographic strength.
- **Tokenisation** replaces a sensitive value (such as a card number) with a non-sensitive **token**; the real value is held in a separate secure vault. Widely used in payments to reduce PCI DSS scope, because the systems handling tokens never touch the real card data.
- **Data masking** shows a partial or scrambled version of data (for example a card number shown as `**** **** **** 1234`) so that people who do not need the full value cannot see it, commonly in test environments and on receipts.

**Blockchain** is worth a brief mention: it is a distributed, append-only ledger that uses hashing (each block contains the hash of the previous block) and digital signatures to make records tamper-evident without a central authority. It is an *application* of the cryptographic primitives in this session, not a new primitive.

## 12. Choosing the right tool: a decision guide

Learners often know the primitives individually but freeze when asked which to apply. Use this mapping:

| Requirement | Correct tool | Wrong tool to avoid |
|---|---|---|
| Keep a stored file secret | Symmetric encryption (AES-GCM) | Hashing (one-way, cannot be read back) |
| Detect if a downloaded file was altered | Hash + published digest | Encryption (does not prove integrity by itself) |
| Prove a message came from a specific person and they cannot deny it | Digital signature | HMAC (shared key, so either party could have made it) |
| Both parties already share a key and want integrity + confidentiality fast | AES-GCM | RSA (too slow for bulk) |
| Verify a request came from a trusted API client sharing a secret | HMAC | Plain hash (attacker can recompute) |
| Protect a password in a database | Salted, slow hash (bcrypt/Argon2) | AES encryption or plain SHA-256 |
| Prove you are talking to the real bank website | Certificate validated to a trusted root | Trusting the padlock alone |

Two subtleties to stress. First, **non-repudiation requires a signature, not an HMAC**: because an HMAC uses a *shared* secret, either holder could have produced it, so it cannot prove *which* party did — it gives integrity and authenticity between trusting parties, but not non-repudiation to a third party. Second, **passwords are hashed, not encrypted**: you never need to read a password back (you only need to check a match), so a one-way salted hash is correct; encrypting passwords is a design error because anyone who steals the key recovers every password.

## 13. Cryptographic agility and the quantum horizon

A system is **cryptographically agile** if it can swap algorithms without a redesign — important because algorithms weaken over time (MD5 and SHA-1 both did). The next large shift is **post-quantum cryptography (PQC)**: a sufficiently large quantum computer could break RSA and ECC by solving the factoring and discrete-logarithm problems efficiently, though symmetric ciphers and hashes are far less affected (roughly, you double the key size). In 2024 NIST published its first finalised PQC standards — including ML-KEM (FIPS 203) for key establishment and ML-DSA (FIPS 204) for signatures — and organisations are beginning "harvest now, decrypt later" risk planning, because data encrypted today could be captured and decrypted once quantum capability matures (NIST, 2024). Learners do not need the maths; they need to know the migration is real and that agility is the design response.

## 14. Real-world case: DigiNotar (2011)

**When a certificate authority is compromised.** DigiNotar was a Dutch CA whose certificates were trusted by browsers worldwide. In mid-2011 an attacker gained control of its systems and issued **fraudulent certificates for domains the attacker did not own, including Google**. These rogue certificates were used in on-path attacks against internet users in Iran; the independent Fox-IT investigation ("Black Tulip") identified at least **531 rogue certificates** and estimated roughly **300,000 Iranian users** were exposed to interception of their Google traffic (Fox-IT, 2012). Because the trust was broken at the root, Microsoft, Mozilla and Google removed DigiNotar from their trust stores, and the company was declared bankrupt within weeks (Fox-IT, 2012). The case shows why the chain of trust is only as strong as the weakest CA, and why root CAs, revocation and today's move to shorter certificate lifetimes matter so much. The lesson applies to every organisation, in the UAE as anywhere else: decide deliberately which authorities your systems trust, and manage cryptographic keys and certificates as critical assets.

## 15. Common mistakes

- Confusing **encoding** (Base64, URL encoding) with **encryption** — encoding has no key and protects nothing.
- Using **MD5 or SHA-1** for anything security-relevant.
- Storing passwords with a **fast, unsalted hash** instead of bcrypt/scrypt/Argon2/PBKDF2.
- Reusing the same **IV** or using **ECB mode**, which leaks plaintext patterns.
- Thinking a hash provides **confidentiality** — it does not; it provides integrity.
- Believing the **padlock means the site is safe** — it means the connection is encrypted and the certificate validates; a phishing site can hold a valid DV certificate.
- Reversing the **key direction** for signatures (signing uses the *private* key, verifying uses the *public* key).

## Key terms

| Term | Definition |
|---|---|
| Symmetric encryption | Same secret key encrypts and decrypts; fast, for bulk data (e.g. AES). |
| Asymmetric encryption | Public/private key pair; one encrypts, the other decrypts (e.g. RSA, ECC). |
| Hash | One-way fixed-length digest used for integrity (e.g. SHA-256). |
| Salt | Unique random value added before hashing to defeat precomputation. |
| Key stretching | Deliberately slow password hashing (bcrypt, Argon2, PBKDF2). |
| Digital signature | Private-key operation giving integrity, authentication and non-repudiation. |
| Certificate (X.509) | File binding a public key to an identity, signed by a CA. |
| Certificate authority (CA) | Trusted third party that issues and signs certificates. |
| Chain of trust | Root to intermediate to leaf signature path a client validates. |
| CRL / OCSP | Mechanisms to check whether a certificate has been revoked. |
| TLS | Protocol securing HTTPS using hybrid encryption and certificates. |
| Perfect forward secrecy | Ephemeral session keys so past traffic stays safe if a long-term key leaks. |
| Tokenisation | Replacing sensitive data with a token mapped to a secure vault. |

## Summary

- Cryptography provides confidentiality (encryption), integrity (hashing), and non-repudiation (signatures).
- Symmetric (AES) is fast for bulk data but needs safe key distribution; asymmetric (RSA, ECC) solves distribution but is slow — real systems use both (hybrid).
- Hashes are one-way; store passwords salted and key-stretched, never with bare SHA-256, and never with MD5/SHA-1.
- Digital signatures sign with the private key and verify with the public key.
- PKI builds trust through a chain from trusted roots down to leaf certificates; CRL and OCSP handle revocation, and certificate lifetimes are shrinking sharply.
- Protect data in transit (TLS), at rest (disk/file/DB encryption) and in use, and know obfuscation methods (steganography, tokenisation, masking) are not substitutes for encryption.

## References

CA/Browser Forum. (2025). *Ballot SC-081v3: Introduce schedule of reducing validity and data reuse periods.* https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/

CompTIA. (2023). *CompTIA Security+ certification exam objectives (SY0-701), v5.0.* https://www.comptia.org/certifications/security

Diffie, W., & Hellman, M. (1976). New directions in cryptography. *IEEE Transactions on Information Theory, 22*(6), 644–654. https://doi.org/10.1109/TIT.1976.1055638

Fox-IT. (2012). *Black Tulip: Report of the investigation into the DigiNotar certificate authority breach.* Ministry of the Interior and Kingdom Relations, Netherlands. https://zoek.officielebekendmakingen.nl/blg-191225.pdf

Internet Engineering Task Force. (2018). *The Transport Layer Security (TLS) protocol version 1.3* (RFC 8446). https://www.rfc-editor.org/rfc/rfc8446

Kerckhoffs, A. (1883). La cryptographie militaire. *Journal des sciences militaires, IX*, 5–38.

National Institute of Standards and Technology. (2001). *Advanced Encryption Standard (AES)* (FIPS 197). https://doi.org/10.6028/NIST.FIPS.197

National Institute of Standards and Technology. (2015). *Secure Hash Standard (SHS)* (FIPS 180-4). https://doi.org/10.6028/NIST.FIPS.180-4

National Institute of Standards and Technology. (2022). *Policy on hash functions.* Computer Security Resource Center. https://csrc.nist.gov/projects/hash-functions

National Institute of Standards and Technology. (2024). *Module-lattice-based key-encapsulation mechanism standard* (FIPS 203) and *Module-lattice-based digital signature standard* (FIPS 204). https://csrc.nist.gov/projects/post-quantum-cryptography

National Institute of Standards and Technology. (2025). *Digital identity guidelines: Authentication and authenticator management* (SP 800-63B-4). https://pages.nist.gov/800-63-4/sp800-63b/

Rivest, R. L., Shamir, A., & Adleman, L. (1978). A method for obtaining digital signatures and public-key cryptosystems. *Communications of the ACM, 21*(2), 120–126. https://doi.org/10.1145/359340.359342

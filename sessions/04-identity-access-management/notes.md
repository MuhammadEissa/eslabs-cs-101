# Session 04 notes

## Overview

This session covers how systems decide *who you are*, *what you may do*, and *what you did* — the discipline of identity and access management (IAM). Learners move from the four pillars of AAA (identification, authentication, authorisation, accounting) through multi-factor and passwordless authentication, single sign-on and federation, the major access-control models, and the principle of least privilege with privileged access management. The session then turns defensive: because weak and stolen credentials cause a large share of breaches, learners examine password attacks and see first-hand, on a safe lab hash file of deliberately weak test passwords, why strong password policy and slow, salted hashing matter. It covers CompTIA Security+ SY0-701 objectives 4.6 (identity and access management) and the password-attack elements of 2.4, supports NICE work roles PD-WRL-001 Defensive Cybersecurity and OG-WRL-012 Security Control Assessment, and delivers course learning outcome CLO4 (configure basic identity and access controls on a lab system).

## Learning objectives

By the end of this session the learner can:

- **4.1** Differentiate the four components of AAA (identification, authentication, authorisation, accounting) with an example of each.
- **4.2** Classify authentication factors and explain why multi-factor authentication (MFA) and passwordless (FIDO2/passkeys) resist common credential attacks.
- **4.3** Compare the access-control models DAC, MAC, RBAC, ABAC and rule-based, and match each to a scenario.
- **4.4** Explain least privilege, privileged access management (PAM) and just-in-time (JIT) access, and describe the account lifecycle.
- **4.5** Describe how SSO and federation (SAML, OAuth 2.0, OpenID Connect) separate authentication from authorisation across organisations.
- **4.6** Configure Linux users, groups, file permissions and sudo, and apply a password policy on a lab system.
- **4.7** Analyse why weak passwords fall to offline attack even when their hashes are salted, and justify length, blocklists, slow hashing and MFA as controls.

## 1. AAA: the backbone of access

Every access decision rests on four questions, together called **AAA**:

| Component | Question answered | Example |
|---|---|---|
| Identification | Who do you claim to be? | Entering a username `m.eissa` |
| Authentication | Can you prove it? | Supplying the correct password plus a one-time code |
| Authorisation | What are you allowed to do? | Being granted read access to a shared folder but not delete |
| Accounting | What did you actually do? | A log entry recording the file you opened and when |

Identification is a *claim*; authentication is the *proof* of that claim; authorisation is the *permission* granted after proof; and accounting (also called auditing) is the *record* that supports detection and non-repudiation. A frequent beginner error is to blur authentication and authorisation — being *authenticated* (you proved who you are) does not mean you are *authorised* for a given action. A useful analogy: at an airport, showing your passport is **authentication** (you prove who you are), your boarding pass and visa decide **authorisation** (which flight and country you may enter), and the border-control stamp is **accounting** (a record that you crossed). You can be fully authenticated — a valid passport — and still be refused boarding because you lack authorisation for that particular flight.

Networks often centralise AAA so that many devices consult one authority rather than each keeping its own user list. Two protocols dominate: **RADIUS (Remote Authentication Dial-In User Service)**, widely used for Wi-Fi, VPN and network-device logins, which encrypts only the password in its exchange; and **TACACS+ (Terminal Access Controller Access-Control System Plus)**, a Cisco-originated protocol that encrypts the entire payload and separates authentication, authorisation and accounting into distinct functions, making it popular for administering network equipment. Cloud identity providers (Microsoft Entra ID, Okta, Google) extend the same AAA model to SaaS and web applications, which leads directly into federation later in this session.

## 2. Authentication factors

Authentication evidence falls into **factors**:

- **Something you know** — a password, PIN or passphrase (knowledge).
- **Something you have** — a phone with an authenticator app, a hardware security key, a smart card (possession).
- **Something you are** — a fingerprint, face or iris (inherence/biometric).
- **Somewhere you are** — location/geofencing (contextual).
- **Something you do** — behavioural patterns such as typing rhythm (contextual).

**Multi-factor authentication (MFA)** requires evidence from **two or more different categories**. Two passwords are *not* MFA — they are the same factor twice. MFA matters because it breaks the single point of failure of a stolen password: an attacker who buys a leaked password still lacks the second factor. Biometrics are measured by two error rates you should know: the **False Acceptance Rate (FAR)** — accepting an impostor (a security risk) — and the **False Rejection Rate (FRR)** — rejecting a legitimate user (a usability problem). The point where they balance is the **Crossover Error Rate (CER)**; a lower CER is a better sensor.

Not all second factors are equal. **SMS one-time codes** are weak — vulnerable to SIM-swapping and interception — and **push-approval** MFA is vulnerable to **MFA fatigue**, where an attacker who already has the password sends repeated prompts until a tired user approves one. **Phishing-resistant** methods (hardware security keys, FIDO2) are strongly preferred.

## 3. Passwords and passwordless

Passwords remain the most common and most attacked credential. Modern guidance has shifted sharply. **NIST SP 800-63B-4 (2025)** requires verifiers to:

- enforce a **minimum of 15 characters** for passwords used as a single factor (and at least 8 characters where the password is only one part of MFA);
- **support at least 64 characters**, and accept spaces and Unicode;
- **not impose composition rules** (no forced mixtures of character types);
- **not force periodic password changes** — change only on evidence of compromise;
- **check new passwords against a blocklist** of common, expected or breached values;
- **salt and hash** stored passwords with a suitable scheme and a salt of at least 32 bits (NIST, 2025).

This overturns the old "8 characters, one upper, one number, one symbol, change every 90 days" habit, which pushed users toward predictable patterns (`Password1!`, then `Password2!`). Length and blocklist checking beat forced complexity.

**Passwordless** authentication removes the shared secret entirely. **FIDO2** (comprising WebAuthn and CTAP) and **passkeys** use a cryptographic key pair: the private key stays on the user's device or security key, the service holds only the public key, and authentication is a signature challenge — so there is no password to phish, reuse or leak from a breached database (FIDO Alliance, n.d.). This directly reuses the asymmetric-signature concept from Session 3: the device signs a random challenge with its private key, the service verifies with the stored public key, and because the private key never leaves the device and is tied to the site's real domain, a phishing page cannot capture anything reusable. This is the single most effective defence against the credential attacks later in this session.

A note on single sign-on's relationship to MFA: SSO reduces the *number* of times a user authenticates, which is good for usability but concentrates risk — if the one SSO login is compromised, many applications are exposed at once. That is precisely why strong, phishing-resistant MFA (or passkeys) on the identity provider is non-negotiable: the SSO account becomes the "keys to the kingdom," and its protection must match that value.

## 4. Single sign-on and federation

**Single sign-on (SSO)** lets a user authenticate once and access many applications without re-entering credentials. **Federation** extends this *across organisational boundaries*, so an identity provider (IdP) in one domain can vouch for a user to a service provider (SP) in another. Three protocols dominate, and learners must not confuse authentication (login) with authorisation (delegated access):

| Protocol | Purpose | Format | Typical use |
|---|---|---|---|
| SAML 2.0 | Federated authentication (and attributes) | XML assertions | Enterprise SSO to SaaS apps |
| OAuth 2.0 | Authorisation / delegated access (not login) | Access tokens | "Allow App X to access your calendar" |
| OpenID Connect (OIDC) | Authentication layer built on OAuth 2.0 | ID tokens (JWT) | "Sign in with Google" |

The common mistake is calling OAuth 2.0 a login protocol. OAuth 2.0 grants *authorisation* (a token to access a resource); OIDC adds the *authentication* (identity) layer on top. SAML is the long-standing enterprise choice for workforce SSO.

A worked example clarifies the three roles. Suppose you use a photo-printing website and click "Sign in with Google," then allow it to import photos from Google Photos:

- **OpenID Connect** handles the *sign-in*: Google (the identity provider) proves to the printing site *who you are* by returning an **ID token**, so the site knows your verified identity without ever seeing your Google password.
- **OAuth 2.0** handles the *delegated access*: when you consent, Google issues the printing site an **access token** scoped only to read your photos — not your email, not your contacts. The site uses that limited token, and you can revoke it later without changing your password.
- **SAML** would be used instead if this were a workplace: your employer's identity provider sends a signed XML **assertion** to a SaaS application (say, an HR portal) confirming you are an authenticated employee with certain attributes.

Think of OAuth as a hotel **valet key** that starts the car but will not open the boot or the glovebox — limited, revocable, delegated access — while OIDC is the **ID card** that proves who is holding the key.

## 5. Access-control models

Once a user is authenticated, an **access-control model** governs authorisation decisions:

| Model | How access is decided | Example |
|---|---|---|
| DAC (Discretionary) | The resource owner sets permissions at their discretion | Linux/Windows file permissions; you share your folder |
| MAC (Mandatory) | A central authority enforces labels/clearances; users cannot override | Military "Top Secret" classification; SELinux |
| RBAC (Role-Based) | Permissions attach to roles, users get roles | "Nurse" role in a hospital system grants chart access |
| ABAC (Attribute-Based) | Decisions use attributes (user, resource, context) and policies | "Allow if department = Finance AND time = business hours" |
| Rule-based | Global rules apply regardless of identity | A firewall rule that blocks a port for everyone |

RBAC is the workhorse of most enterprises because it scales: you manage a few dozen roles rather than thousands of individual grants. ABAC is more flexible and context-aware but harder to reason about. MAC is used where classification is legally mandated.

A worked scenario shows how the models differ for the *same* decision — "should Dr Khan open patient record 4821?":

- **DAC:** whoever *owns* the record (perhaps the admitting doctor) decides and grants Dr Khan access at their discretion.
- **MAC:** the record carries a sensitivity label (e.g. "Confidential – Cardiology") and Dr Khan's clearance must dominate that label; no one locally can override the central policy.
- **RBAC:** Dr Khan holds the "Cardiologist" role, which is permitted to open cardiology records — access follows the role, not the individual.
- **ABAC:** a policy evaluates attributes at request time — role = physician AND department = cardiology AND time = on-shift AND patient = assigned-to-Khan — granting access only when all conditions hold.
- **Rule-based:** a blanket rule ("no record access from outside the hospital network") applies to everyone regardless of who they are.

In healthcare specifically, the UAE's ADHICS standard and ISO/IEC 27001 both expect role-based access with least privilege and regular review — the model Session 10 revisits under compliance. Most real systems combine models: RBAC for the baseline, ABAC-style conditions for context (time, location, device health), and rule-based network controls layered on top.

## 6. Least privilege, PAM and JIT

The **principle of least privilege** states that every identity should hold only the permissions needed to do its job, and no more. It limits the blast radius of a compromised account and of insider error. Related controls:

- **Separation of duties** — splitting a sensitive task between two people so no single person can complete fraud alone (e.g. one requests a payment, another approves it).
- **Privileged Access Management (PAM)** — controls specifically for powerful accounts (administrators, root): credential vaulting, session recording, and approval workflows.
- **Just-in-time (JIT) access** — granting elevated rights only for a limited time window when needed, instead of standing admin rights that sit idle (and exposed) permanently.

**Privilege creep** is the slow accumulation of rights as people change roles without old access being removed; periodic **access reviews (recertification)** catch it. A common real-world pattern: an employee starts in finance, moves to procurement, then to management — and keeps *all three* sets of permissions because each move only *added* access. After a few years they can approve invoices, raise purchase orders *and* sign them off, quietly breaking separation of duties. A scheduled access review, in which each manager re-confirms (or revokes) their team's access, is the control that detects and reverses this. Regulators including ADHICS, ISO/IEC 27001 and PCI DSS all require periodic access recertification for this reason.

**Zero trust** is the architectural philosophy that ties these controls together. Its maxim is "never trust, always verify": instead of assuming that anything inside the corporate network is safe, every access request is authenticated, authorised and evaluated against context (user identity, device health, location, sensitivity of the resource) *each time*, and granted at least privilege (NIST, 2020). Zero trust is why modern access decisions increasingly blend RBAC with ABAC-style context and continuous verification rather than a one-time login at a network perimeter. We introduce it here and return to architecture in later sessions.

## 7. Account lifecycle

Identities must be managed from creation to removal — **provisioning, review and de-provisioning**. Key practices:

- **Onboarding/provisioning** — create accounts with least-privilege roles, ideally automated from the HR system.
- **Changes** — adjust rights when a person changes role; remove the old rights (prevent privilege creep).
- **De-provisioning** — disable accounts *promptly* on departure. Orphaned and stale accounts, especially of former staff and contractors, are a frequent breach entry point.
- **Account types** — separate **user**, **privileged/admin**, **service** (for applications) and **guest** accounts; service accounts need special care because they often hold standing credentials.

**Service accounts** deserve a closer look because they are a frequent blind spot. They are non-human identities used by applications, scripts and scheduled jobs — a web app connecting to its database, a backup job, a monitoring agent. They often have broad standing privileges, passwords that are rarely rotated (because rotation might break the application), and no MFA (because no human is present to approve a prompt). Attackers love them for exactly these reasons. Good practice is to give each service account only the narrow permissions it needs, use managed identities or vaulted secrets rather than hard-coded passwords, monitor their use for anomalies, and inventory them so none are forgotten. The same discipline applies to **API keys** and **tokens**, which are credentials in their own right and must be stored securely (never in source code or shared chat), scoped narrowly, and revocable.

Underpinning the whole lifecycle is **identity governance**: knowing *who has access to what, why, and since when*, and being able to prove it to an auditor. Joiner-mover-leaver (JML) processes, access reviews, and a clean inventory of human and non-human identities are what turn the principles above into something a regulator — CBUAE, ADHICS, PCI DSS — will accept as evidence of control.

## 8. Password attacks

Knowing how credentials are attacked explains why the controls above exist. Security+ expects you to recognise:

- **Brute-force** — trying every possible combination; defeated by length and lockouts.
- **Dictionary attack** — trying lists of likely words and known passwords.
- **Password spraying** — trying a *few* common passwords across *many* accounts to avoid lockout thresholds.
- **Credential stuffing** — replaying username/password pairs leaked from other breaches, exploiting password reuse.
- **Rainbow-table attack** — using precomputed hash lookups; defeated by **salting**.
- **On-path / keylogger / phishing** — capturing credentials in transit or at the keyboard; defeated by MFA, FIDO2 and encryption.

A crucial distinction is **online versus offline** attacks. An **online** attack goes through the live login system, so it is slowed by lockouts, rate limiting and MFA — the attacker gets only a few tries. An **offline** attack happens *after* a password database has been stolen: the attacker now holds the hashes and can guess billions of candidates per second on their own hardware, with no lockout to stop them. This is why *how passwords are stored* matters so much: online defences do nothing once the database is exfiltrated, and the only protection left is that each password is long and unique, salted, and hashed slowly. Lab Part E demonstrates an offline attack against a safe test file precisely to make this visible.

The defensive chain is layered: strong, unique passwords (or passwordless) resist guessing and reuse; **salting** defeats rainbow tables; **slow hashing** (bcrypt/scrypt/Argon2/PBKDF2) makes offline cracking of a stolen database expensive; **MFA** means a cracked or stolen password is not enough; and **lockout/rate limiting** blunts online guessing. No single layer is sufficient — a long password still leaks if stored as plain MD5, and perfect hashing does not help if the user reused the password on a breached site. Depth across the whole chain is what protects real systems.

## 9. Why weak hashes fall — the defensive point of the lab

If an attacker steals a password database, their success depends entirely on how it was stored. A short password stored as an unsalted, fast hash (plain MD5 or SHA-256) can be reversed almost instantly against a dictionary or rainbow table — identical passwords even share the same hash, exposing reuse at a glance. Storing the same password **salted** defeats precomputed tables and hides reuse (each guess must be recomputed per user) — but salting does **not** stop a dictionary attack: the attacker simply hashes each candidate word with that user's salt, so a weak salted password still falls quickly. What stops that is a password long and unusual enough not to be in any wordlist (length plus blocklist checks), and a **slow, cost-tuned** function that makes each guess expensive (ideally memory-hard, e.g. Argon2 or scrypt; bcrypt is slow but not memory-hard). In Lab 4 you will see, using only a provided file of deliberately weak *test* passwords that are already salted per user, how quickly trivial choices still fall — and therefore why 15-plus-character length, blocklists, slow hashing and MFA are not bureaucratic box-ticking but the difference between a contained and a catastrophic breach.

## 10. Real-world case: Uber (2022) and Colonial Pipeline (2021)

**Uber (September 2022) — MFA fatigue beats a second factor.** An attacker obtained an Uber external contractor's corporate password — Uber assessed it was "likely... purchased... on the dark web" after the contractor's personal device was infected with malware. The account was protected by MFA, so the first login attempts were blocked. The attacker then repeatedly triggered push-approval prompts and, Uber states, "the contractor accepted one, and the attacker successfully logged in." From that foothold the attacker reached internal tools including G-Suite and Slack; Uber attributed the intrusion to the Lapsus$ group (Uber, 2022). The lesson is precise: MFA is essential but *not all second factors are equal* — push-approval is vulnerable to fatigue, which is why phishing-resistant FIDO2 keys and number-matching prompts are now recommended.

A regionally relevant parallel is **Colonial Pipeline (2021)**: although US-based, its root cause is one every GCC organisation should heed. The company's CEO told a U.S. Senate committee that the attackers are believed to have exploited "the legacy VPN profile that was not intended to be in use," and that it "did only have single-factor authentication. It was a complicated password" (Blount, 2021). A strong password was not enough on its own: one forgotten account without a second factor was the way in, and the ransomware attack that followed led the company to shut the pipeline down. Instructors who want a locally named incident for class discussion can draw on current TDRA/aeCERT advisories; the teaching point stands on the two documented cases above.

## 11. Common mistakes

- Treating **authentication and authorisation as the same thing** — proving identity is not the same as being permitted.
- Calling **two passwords MFA** — it is one factor used twice.
- Describing **OAuth 2.0 as a login protocol** — it is authorisation; OIDC adds authentication.
- Keeping **forced 90-day password changes and complex composition rules** — current NIST guidance drops both in favour of length and blocklists.
- Leaving **standing admin rights** everywhere instead of JIT, and never running **access reviews**, so privilege creep accumulates.
- Forgetting to **de-provision leavers and contractors** — orphaned accounts are a classic entry point.
- Trusting **SMS/push MFA** as if it were phishing-resistant.

## Key terms

| Term | Definition |
|---|---|
| AAA | Identification, authentication, authorisation, accounting. |
| Authentication factor | Something you know / have / are (plus context: where/what you do). |
| MFA | Authentication using two or more *different* factor categories. |
| FIDO2 / passkey | Passwordless key-pair authentication; phishing-resistant. |
| SSO | Authenticate once, access many applications. |
| Federation | Trust-based identity across organisational boundaries (IdP to SP). |
| SAML / OAuth 2.0 / OIDC | Federated auth / delegated authorisation / authentication-on-OAuth. |
| DAC/MAC/RBAC/ABAC | Access-control models: owner-set / label-based / role-based / attribute-based. |
| Least privilege | Grant only the access an identity needs. |
| PAM | Privileged Access Management for admin/root accounts. |
| JIT access | Time-limited elevation instead of standing privilege. |
| Salt / key stretching | Per-password randomness / deliberately slow hashing. |
| Credential stuffing | Replaying leaked username/password pairs across sites. |
| Password spraying | A few common passwords tried across many accounts. |

## Summary

- AAA answers who you claim to be, proof, permission and record; authentication is not authorisation.
- MFA combines different factor categories; passwordless (FIDO2/passkeys) is the strongest, phishing-resistant option.
- Current NIST password guidance favours length (15+), blocklists and salted slow hashing over forced complexity and rotation.
- SSO/federation separate concerns: SAML and OIDC authenticate, OAuth 2.0 authorises.
- Choose an access model to fit the scenario (RBAC scales for enterprises); enforce least privilege with PAM, JIT and access reviews.
- Manage identities across the full lifecycle and de-provision leavers promptly.
- Password attacks (brute-force, dictionary, spraying, stuffing, rainbow tables) are defeated by a layered chain: strong/unique or passwordless credentials, salting, slow hashing, MFA and lockouts.

## References

Blount, J. (2021, June 8). Testimony. In *Threats to critical infrastructure: Examining the Colonial Pipeline cyber attack* (S. Hrg. 117-429). U.S. Senate Committee on Homeland Security and Governmental Affairs. https://www.govinfo.gov/content/pkg/CHRG-117shrg46569/html/CHRG-117shrg46569.htm

CompTIA. (2023). *CompTIA Security+ certification exam objectives (SY0-701), v5.0.* https://www.comptia.org/certifications/security

FIDO Alliance. (n.d.). *How FIDO works: Passwordless authentication (FIDO2/WebAuthn).* Retrieved October 2026, from https://fidoalliance.org/how-fido-works/

Internet Engineering Task Force. (2012). *The OAuth 2.0 authorization framework* (RFC 6749). https://www.rfc-editor.org/rfc/rfc6749

National Institute of Standards and Technology. (2020). *Zero trust architecture* (SP 800-207). https://doi.org/10.6028/NIST.SP.800-207

National Institute of Standards and Technology. (2025). *Digital identity guidelines: Authentication and authenticator management* (SP 800-63B-4). https://pages.nist.gov/800-63-4/sp800-63b.html

OASIS. (2005). *Security Assertion Markup Language (SAML) v2.0.* https://docs.oasis-open.org/security/saml/v2.0/

OpenID Foundation. (2014). *OpenID Connect core 1.0.* https://openid.net/specs/openid-connect-core-1_0.html

Uber Technologies. (2022, September 16; updated 2022, September 19). *Security update.* https://www.uber.com/newsroom/security-update/

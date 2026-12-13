# OWASP Top 10

## What Is the OWASP Top 10?
- OWASP (Open Worldwide Application Security Project) is a nonprofit foundation dedicated to improving software security.
- Its flagship document, the OWASP Top 10, is a globally recognized awareness report ranking the 10 most critical security risks to web applications.

### What It Is
- A shared vocabulary between developers, security teams, and leadership.
- A prioritization guide for where to focus training, code reviews, and tooling first.
- A living snapshot of real-world vulnerability trends, updated every ~3–4 years.

### What It Is Not
- A complete security standard or exhaustive checklist, use OWASP ASVS for that.
- A compliance certification, passing a Top 10 scan does not mean an app is "secure".
- A replacement for threat modeling a specific business logic.

## Why Was It Needed (and Why Does It Still Matter)?
- Before the first edition in 2003, web security was mostly ad-hoc.
- Developers focused on shipping features, while security teams spoke in obscure vulnerability jargon.
- There was no consensus on which flaws actually caused breaches.
- The OWASP Top 10 solved three lasting problems:
	1. **Bridging the Dev–Sec Gap:** It translates hundreds of low-level weakness codes (CWEs — Common Weakness Enumerations) into 10 understandable risk categories.
	2. **Evidence Over Hype:** Instead of guessing what sounds scary, modern editions are driven by real vulnerability data from hundreds of thousands of tested applications and CVEs, combined with an industry practitioner survey.
   3. **Shifting Culture:** It gives organizations a concrete baseline for developer training, pull-request checklists, and automated CI/CD gates.

## How the List Evolves Over Time
- The Top 10 is revised every 3–4 years (2003, 2004, 2007, 2010, 2013, 2017, 2021, 2025).
- Tracking how it changes shows how software architecture itself has evolved.
- **2003–2007 (The Raw Code Era)**
	- Dominated by basic input bugs.
	— Unvalidated Input, Buffer Overflows, XSS, and SQL Injection in hand-rolled PHP/CGI apps.
- **2010–2017 (The Framework & Cloud Era)**
	- Modern frameworks (Django, Rails, React) began neutralizing basic XSS and CSRF by default.
	- Risks shifted toward Security Misconfiguration, Broken Access Control, and Vulnerable Third-Party Components.
- **2021–2025 (The Design & Supply Chain Era)**
	- Attacks increasingly target architecture (Insecure Design), build pipelines (Software Supply Chain Failures), and edge-case failure modes (Mishandling of Exceptional Conditions).

## How OWASP Compiles the List
- Modern editions combine two inputs:
- **Empirical Data (8 of 10 categories)**
	- Aggregated vulnerability findings from real-world pentests, bug bounties, and NVD/CVE records mapped to CWEs, scored by incidence rate, exploitability, and impact.
- **Community Survey (2 of 10 categories)**
	- Captures emerging risks that security practitioners see in the wild before automated scanners have signatures to detect them (e.g., Insecure Design or Exceptional Conditions).

## Current Edition: OWASP Top 10:2025

| Rank | Category | Core Risk | Primary Defense |
| :--- | :--- | :--- | :--- |
| **A01** | **Broken Access Control** | Users or servers act outside their permissions (now includes SSRF, BOLA, BFLA). | Deny by default; enforce authorization server-side on every request; allow-list outbound URLs. |
| **A02** | **Security Misconfiguration** | Default credentials, open cloud storage, missing security headers, or verbose errors. | Harden environments via IaC; strip unused features; keep dev/QA/prod configs consistent. |
| **A03** | **Software Supply Chain Failures** | Compromised dependencies, malicious packages, or tampered CI/CD pipelines. | Maintain an SBOM; pin & scan dependencies; sign artifacts; lock down build pipelines. |
| **A04** | **Cryptographic Failures** | Unencrypted sensitive data, weak algorithms (MD5/SHA-1/CBC), or poor key management. | Enforce TLS 1.2+/1.3 + HSTS; use AEAD (AES-GCM); hash passwords with Argon2id; use KMS/HSM. |
| **A05** | **Injection** | Untrusted input interpreted as SQL, OS commands, LDAP, or XSS. | Parameterized queries/ORMs; strict input validation; context-aware output encoding. |
| **A06** | **Insecure Design** | Missing security controls in the architecture or business logic itself. | Threat modeling, secure design patterns, and abuse-case testing before writing code. |
| **A07** | **Authentication Failures** | Weak passwords, credential stuffing, broken session handling, or missing MFA. | Enforce MFA/passkeys; rate-limit logins; invalidate sessions server-side on logout. |
| **A08** | **Software or Data Integrity Failures** | Accepting code, updates, or serialized objects without verifying provenance. | Verify digital signatures; avoid insecure deserialization; protect CI/CD artifacts. |
| **A09** | **Security Logging & Alerting Failures** | Attacks go unrecorded, or logs exist without triggering actionable alerts. | Log auth/access failures (never secrets); centralize logs; test that alerts actually fire. |
| **A10** | **Mishandling of Exceptional Conditions** | Unhandled errors leak internals or cause the system to fail open. | Catch errors cleanly; fail closed (deny access on error); roll back partial transactions. |

### Notable Shifts in 2025 (vs. 2021)
- SSRF merged into A01
	- Server-Side Request Forgery is no longer a standalone item.
	- It is treated as a server-side access control failure.
- A02 Misconfiguration rose from #5 to #2
	- Reflecting the complexity of cloud infrastructure, IAM policies, and container deployments.
- A03 Supply Chain expanded
	- Evolved from "Vulnerable & Outdated Components" to cover the entire build, dependency, and delivery pipeline.
- New A10 (Exceptional Conditions)
	- Calls out systems that bypass security checks when a downstream service times out or throws an exception.

## How to Use It in Practice
- **During Design:** Ask *"How could someone abuse this feature?"* (A06) and *"What happens if this dependency times out. Do we fail open or closed?"* (A10).
- **During Code Review:** Check server-side authorization on every endpoint (A01), parameterized queries (A05), and secret handling (A04).
- **In CI/CD:** Pair SAST (code flaws like A04/A05), SCA (dependencies like A03), and DAST (live config/headers like A02).
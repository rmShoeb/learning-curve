# Encryption at Rest & In Transit

- Data exists in three states.
- At rest - stored on disk or in a database.
- In transit - moving across a network.
- In use - loaded in active memory.
- Application security focuses on protecting the first two states so stolen storage media or intercepted network traffic yields only unreadable ciphertext.

| Dimension | Encryption at Rest | Encryption in Transit |
|-----------|--------------------|-----------------------|
Primary Threat | Physical drive theft, unauthorized backup access, SQL injection data dumps, misconfigured cloud storage buckets. | Packet sniffing, MitM interception, BGP hijacking, rogue Wi-Fi access points. |
| Core Mechanism | Symmetric block/stream ciphers applied to files, volumes, database tables, or individual columns. | Hybrid cryptosystems combining asymmetric key exchange with symmetric session encryption. |
| Standard Protocols & Algorithms | AES-256-GCM, ChaCha20-Poly1305, LUKS, BitLocker, AWS KMS / HashiCorp Vault envelope encryption. | TLS 1.3 (HTTPS), mTLS, SSH, IPsec, WireGuard. |
| Key Lifecycle | Long-lived master keys rotated on a schedule (e.g., every 90–365 days) alongside short-lived data keys. | Ephemeral session keys generated per connection and destroyed immediately when the session closes. |

## Symmetric vs. Asymmetric Encryption
- Modern applications rarely choose between symmetric and asymmetric cryptography.
- They combine both to balance raw throughput with safe key distribution.

### Symmetric Encryption (Single Shared Key)
- Both the sender and receiver use the exact same secret key ($K$) to encrypt plaintext and decrypt ciphertext.
- Strengths:
	- Extremely fast.
	- Modern CPUs include dedicated hardware instructions (such as AES-NI) that encrypt gigabytes per second with minimal latency.
- Weakness:
	- The Key Distribution Problem.
	- If two parties do not already share the secret key, sending it over an untrusted network exposes it to attackers.
	- It also scales poorly.
	- $N$ users require $\frac{N(N-1)}{2}$ distinct keys for pairwise privacy.
- Application Security Standards:
	- **AES-256-GCM:** Advanced Encryption Standard with a 256-bit key in Galois/Counter Mode. Provides Authenticated Encryption with Associated Data (AEAD).
	- **ChaCha20-Poly1305:** High-speed stream cipher preferred on mobile devices and hardware without dedicated AES acceleration.
	- Avoid DES, 3DES, RC4, and AES-ECB (Electronic Codebook mode leaks structural patterns in plaintext).

### Asymmetric Encryption (Public/Private Key Pair)
- Each party generates a mathematically linked key pair: a Public Key ($K_{pub}$), shared openly with anyone, and a Private Key ($K_{priv}$), kept strictly secret.
- Two Core Operations:
	- **Confidentiality (Encryption):** Anyone encrypts data with the recipient's $K_{pub}$. Only the holder of $K_{priv}$ can decrypt it.
	- **Authentication & Integrity (Digital Signatures):** The sender signs a hash of the message with their $K_{priv}$. Anyone with $K_{pub}$ can verify the signature came from that sender and was not altered.
- Strengths:
	- Eliminates the need to share secrets beforehand and enables cryptographic identity verification.
- Weakness:
	- Computationally expensive - roughly 100 to 1,000 times slower than symmetric encryption, and limited in payload size.
- Application Security Standards:
	- **RSA-2048 / RSA-4096:** Legacy and broad-compatibility standard based on prime factorization.
	- **Elliptic Curve Cryptography (ECC):** Curve25519 (X25519 for key exchange, Ed25519 for signatures) and NIST P-256 deliver equivalent security to RSA-3072 using much smaller keys and faster computation.

## Encryption at Rest
- Protecting stored data requires defense-in-depth across three layers.
- Relying solely on cloud provider default disk encryption protects against physical hard drive theft, not against an attacker who compromises the application or database credentials.
- **Full-Disk / Volume Encryption (Infrastructure Layer):**
	- Encrypts entire virtual disks, EBS volumes, or storage buckets transparently at the OS or hypervisor layer.
	- Protects against physical media disposal leaks.
- **Database Transparent Data Encryption (TDE):**
	- Encrypts underlying database data files and transaction logs on disk while decrypting pages automatically in memory for authorized queries.
- **Application-Level / Field-Level Encryption (App Layer):**
	- The application encrypts sensitive columns (SSNs, API tokens, health records) before sending them to the database.
	- Even a DBA or an attacker with full SQL read access sees only ciphertext.

### Envelope Encryption Pattern
- Hardcoding encryption keys in source code or environment variables is a critical vulnerability.
- Production systems use Envelope Encryption via a Key Management Service (KMS).
- The application requests a unique, high-entropy Data Encryption Key (DEK) from the KMS.
- The application encrypts the sensitive payload locally using the plaintext DEK and immediately wipes the plaintext DEK from memory.
-The KMS encrypts the DEK itself using a non-exportable Key Encryption Key (KEK) stored inside a Hardware Security Module (HSM).
- The application stores the encrypted payload alongside the encrypted DEK.
- Rotating the master KEK later only requires re-encrypting small DEKs rather than terabytes of application data.

## Encryption in Transit & TLS
- Transport Layer Security (TLS) secures network communication between clients and servers (HTTPS, SMTPS, gRPC over TLS).
- It solves the speed-versus-trust dilemma using a hybrid cryptosystem.
- Asymmetric cryptography authenticates the server and negotiates a shared secret, which then switches to fast symmetric encryption for the actual session traffic.

### Anatomy of the TLS Handshake

![TLS Handshake Flow](../images/tls-handshake-flow.png)

- Establishing a secure channel follows four logical phases:
- **Negotiation (`ClientHello` / `ServerHello`):**
	- The client sends supported TLS versions, cipher suites, and a random nonce.
	- The server selects the strongest mutually supported TLS version and cipher suite, returning its own random nonce.
- **Authentication & Key Exchange:**
	- The server sends its X.509 Digital Certificate, containing its domain name, public key, and a digital signature from a trusted Certificate Authority (CA).
	- The client validates the signature chain against its local trust store and checks expiration/revocation.
	- Both sides perform an ephemeral key exchange (typically ECDHE, Elliptic Curve Diffie-Hellman Ephemeral) to derive an identical shared master secret over the open network without ever transmitting the key itself.
- **Verification (`Finished`):**
	- Both sides derive symmetric session keys from the shared secret and exchange encrypted `Finished` messages containing a cryptographic hash of the entire handshake transcript.
	- This prevents downgrade attacks where an attacker forces an older, weaker cipher.
- **Secure Tunnel (Application Data):** All HTTP requests, headers, cookies, and payloads travel inside a symmetric AEAD tunnel (e.g., `TLS_AES_256_GCM_SHA384`).

#### TLS 1.2 vs. TLS 1.3
- Classic TLS 1.2 (shown in the four-step flow above) requires two network round-trips (2-RTT) before application data moves, and still permits static RSA key exchange.
- TLS 1.3 removes all legacy weak ciphers, mandates Perfect Forward Secrecy (PFS) via ephemeral keys (meaning compromising a server's long-term private key later cannot decrypt past recorded traffic), and bundles the client's key share directly into `ClientHello`, cutting connection setup to 1-RTT (and 0-RTT for resumed sessions).

### Mutual TLS (mTLS)
- In standard TLS, only the server presents a certificate so the client knows who it is talking to.
- In mTLS, both the client and server present X.509 certificates and verify each other.
- DevSecOps teams use mTLS heavily for zero-trust service-to-service communication inside Kubernetes clusters, service meshes (Istio, Linkerd), and B2B API integrations.

## DevSecOps Implementation Checklist
- When auditing or hardening an application stack, enforce these baseline controls.
- **Disable Legacy Protocols:**
	- Configure load balancers, reverse proxies (Nginx, Envoy, Cloudflare), and ingress controllers to accept TLS 1.2 and TLS 1.3 only.
	- Explicitly disable SSLv3, TLS 1.0, and TLS 1.1.
- **Enforce HTTPS Everywhere:**
	- Return `301 Permanent Redirect` from port 80 to 443 and set the `Strict-Transport-Security` (HSTS) header (`max-age=31536000; includeSubDomains; preload`) to prevent protocol downgrade attacks.
- **Never Roll Custom Crypto or Reuse Nonces:**
	- Use vetted, high-level cryptographic libraries.
	- `cryptography` / `Fernet` in Python, `crypto` / `WebCrypto` in Node.js.
	- Never reuse an Initialization Vector (IV) or nonce with the same key in GCM or ChaCha20 modes, as nonce reuse completely breaks confidentiality.
- **Automate Certificate & Key Rotation:**
	- Use ACME clients (Certbot, `cert-manager` in Kubernetes) for short-lived TLS certificates (90 days or fewer) and automated KMS key rotation policies.
- **Scan Repositories for Secrets:**
	- Run pre-commit hooks and CI scanners (Gitleaks, TruffleHog) to block raw private keys (`.pem`, `.key`) and hardcoded symmetric keys from entering version control.
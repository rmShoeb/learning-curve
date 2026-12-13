# API Request Signing & HMAC

## The Problem: Why Static API Keys Aren't Enough
- Sending a static key (`Authorization: Bearer sk_live_123`) over HTTPS is simple, but it has three major blind spots.
- **No Request Integrity**
	- If a proxy, compromised middleware, or attacker intercepts and modifies the request body (e.g., changing `"amount": 10` to `"amount": 10000`), the static key is still valid.
- **Secret Exposure**
	- Because the secret travels on every request, any accidental leak in access logs, error trackers, or browser history compromises the key permanently until rotated.
- **No Replay Protection**
	- Anyone who captures a valid request can resend it 50 times, and the server cannot tell the duplicates apart.
- API request signing solves this.
- Instead of sending the secret, the client uses the secret to mathematically sign the request.
- The secret never crosses the wire.

## What is HMAC?
- HMAC (Hash-based Message Authentication Code) is a mechanism for calculating a cryptographic fingerprint of a message using a shared secret key and a hash function (typically `SHA-256`).

$$\text{Signature} = \text{HMAC-SHA256}(\text{SecretKey}, \text{Message})$$

### What HMAC Guarantees (and What It Doesn't)
| Property | Guaranteed? | Explanation |
| :--- | :---: | :--- |
| **Authentication** | Yes | Only someone holding `SecretKey` could produce a valid signature. |
| **Integrity** | Yes | Changing a single character in the message completely changes the signature. |
| **Confidentiality** | No | HMAC does not encrypt the message. Anyone can read the payload. Use TLS (HTTPS) for secrecy. |
| **Non-Repudiation** | No | Both client and server share the same secret, so either could have created the signature. Use asymmetric signatures like Ed25519/RSA if there is need for third-party proof. |

### Why Not Just `SHA256(secret + message)`?
- A naive keyed hash like `SHA256(secret || message)` is vulnerable to a Length-Extension Attack.
- Because SHA-256 processes data in blocks, an attacker who knows `SHA256(secret || message)` and the length of `secret` can append extra data (`&admin=true`) and compute a valid hash for `SHA256(secret || message || padding || extra_data)` without knowing the secret.
- HMAC prevents this by hashing twice with two derived keys (`ipad` and `opad`).
- The outer hash seals the internal state of the inner hash, making length-extension attacks mathematically impossible.

$$\text{HMAC}(K, m) = H\Big((K' \oplus \text{opad}) \;\Vert{}\; H\big((K' \oplus \text{ipad}) \;\Vert{}\; m\big)\Big)$$

## Anatomy of an API Request Signing Protocol
- For both client and server to produce the exact same signature, they must agree on a strict canonicalization format.
- Otherwise a difference in whitespace, header order, or casing will break verification.

### Step 1: Build the Canonical Request
- Combine every part of the HTTP request that must be protected from tampering into a deterministic string.
- Hashing the body first keeps the string-to-sign small and fixed-length, avoids encoding/newline issues with binary or JSON payloads, and allows gateways to stream large payloads.

```
HTTP_METHOD       (uppercase, e.g., POST)
REQUEST_PATH      (exact path, e.g., /v1/transfers)
CANONICAL_QUERY   (query parameters sorted alphabetically by key)
TIMESTAMP         (Unix epoch in UTC seconds, e.g., 1733674620)
PAYLOAD_HASH      (hex-encoded SHA-256 of the raw request body; hash of "" if empty)
```

### Step 2: Compute & Attach Headers
- The client computes HMAC-SHA256(`api_secret`, `canonical_request`) and sends request.
- `X-API-Key`: Public identifier so the server knows which user's secret to fetch.
- `X-Timestamp`: Protects against replay attacks.
- `X-Signature`: The hex or Base64-encoded HMAC digest.

```http
POST /v1/transfers HTTP/1.1
Host: api.example.com
Content-Type: application/json
X-API-Key: pk_live_987654
X-Timestamp: 1733674620
X-Signature: 4b9c8f1a2d3e...
```

### Step 3: Server-Side Verification (Exact Order Matters)
1. **Validate Timestamp**
	- Cheap Check First.
	- Reject immediately if `abs(now - X-Timestamp) > 300` (5-minute tolerance for clock skew).
2. **Optional Nonce Check**
	- Strict Replay Defense.
	- For high-value actions (e.g., payments), require an `X-Nonce` (UUID) included in the signed string.
	- Store seen nonces in Redis with a 5-minute TTL and reject duplicates.
3. **Fetch Secret**
	- Look up `api_secret` using `X-API-Key`.
4. **Reconstruct & Recompute**
	- Build the exact same canonical request from the incoming HTTP request and compute `expected_signature`.
5. **Constant-Time Comparison**
	- Compare `X-Signature` against `expected_signature` using a constant-time function (`hmac.compare_digest`, `crypto.timingSafeEqual`).

## Defense Against Common Attacks

| Attack | How It Works | Defense in Signing Protocol |
|---|---|---|
| Replay Attack | Attacker captures a valid signed request and resends it later. | Include `X-Timestamp` in the signed string (reject >5 min old) + optional `X-Nonce` cache. |
| Timing Attack | Standard `==` string comparison stops at the first mismatched byte. Attacker measures microsecond differences to guess the signature byte-by-byte. | Always use constant-time comparison, which checks every byte regardless of where a mismatch occurs. |
| Length-Extension | Attacker appends data to a `SHA256(secret + msg)` hash without knowing the secret. | Always use standard HMAC, never hand-rolled `hash(secret + msg)`. |
| Payload Tampering | Attacker alters JSON fields or query params in transit. | Include method, path, sorted query params, and `SHA256(raw_body)` in the canonical string. |
| Signature Stripping / Downgrade | Attacker removes signature headers hoping the server falls back to unsigned auth. | Enforce signature presence at the API gateway; fail closed (401 Unauthorized). |
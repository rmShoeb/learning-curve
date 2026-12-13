# JWT and Session Management
- Session management determines how an application remembers an authenticated user across stateless HTTP requests.
- The two primary architectural models are:
    - server-side stateful sessions
    - stateless token-based sessions (most commonly implemented using JSON Web Tokens).

## Anatomy of a JSON Web Token (JWT)
- A JWT (RFC 7519) is a compact, URL-safe string used to represent claims between two parties.
- It consists of three Base64URL-encoded JSON segments separated by dots: `Header.Payload.Signature`.

### Header (JOSE Header)
- Declares the token type and the cryptographic algorithm used to sign it.
- `alg`
    - Signing algorithm.
    - RS256 or ES256 for asymmetric public/private keys.
    - HS256 for symmetric shared secrets.
- `kid`
    - Key ID.
    - Tells the verifier which public key in the IdP's JWKS endpoint should be used to validate the signature, enabling seamless key rotation.

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "key-2026-01"
}
```

### Payload (Claims Set)
- Contains the statements (claims) about the user and metadata.
- Note that Base64URL encoding is not encryption.
- Anyone with the token can decode and read the payload.
- Never place secrets, passwords, or sensitive PII (Personally Identifiable Information) in a JWT payload.

```json
{
  "iss": "[https://auth.example.com/](https://auth.example.com/)",
  "sub": "usr_98234712",
  "aud": "[https://api.example.com](https://api.example.com)",
  "iat": 1795756200,
  "exp": 1795757100,
  "scope": "read:orders write:orders",
  "roles": ["editor"]
}
```

### Signature
- Guarantees integrity.
- Proving the header and payload were not altered after issuance by the IdP.

```
RSASHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  privateKey
)
```

## JWT Claims Categories
- Claims inside a JWT fall into three formal classifications under RFC 7519.
- **Registered Claims:**
    - Standardized, non-mandatory claims recommended for interoperability.
    - `iss`, `sub`, `aud`, `exp`, `nbf` (Not Before), `iat`, `jti` (JWT ID - a unique identifier used to prevent token replay or track revocation).
- **Public Claims:**
    - Custom claims defined for broad cross-system use, collision-resistant by registering in the IANA (Internet Assigned Numbers Authority) registry or naming via a URI namespace (e.g., `https://example.com/claims/tenant_id`).
- **Private Claims:**
    - Custom claims agreed upon strictly between the producer (IdP/Auth service) and consumer (the API), such as `roles`, `org_id`, or `tier`.

### Mandatory Verification Steps on the Resource Server
- A backend API receiving a JWT must execute all of the following checks on every request.
- **Algorithm Check:** Reject `alg: "none"` and enforce an explicit allowlist (e.g., only accept RS256).
- **Signature Verification:** Fetch the matching public key via `kid` from the IdP's JWKS (cached locally) and validate the cryptographic signature.
- **Temporal Checks:** Confirm current time is strictly less than `exp` and greater than or equal to `nbf` (allowing 30–60 seconds for clock skew).
- **Issuer & Audience Checks:** Confirm `iss` matches the trusted IdP and `aud` contains the API's identifier.

## Stateful Sessions vs. Stateless JWTs

| Dimension | Stateful Server Sessions | Stateless JWTs |
|---|---|---|
| Storage Location | Server memory or distributed cache (e.g., Redis). Client holds only an opaque `session_id` cookie. | Client holds the self-contained token; server stores no session state. |
| Verification Cost | Requires a database/Redis lookup on every incoming HTTP request. | Zero database lookups; verified purely via local CPU cryptographic math. |
| Revocation | Instant. Deleting the Redis key immediately terminates the user's session. | Difficult. Valid until `exp` expires unless a denylist or short TTL is introduced. |
| Payload Size | Tiny (~32-byte random ID in a cookie). | Larger (often 500 bytes to 2+ KB sent in every Authorization header). |
| Cross-Domain / Microservices | Requires shared session store or central introspection calls across services. | Any microservice with the IdP's public key can independently verify the token. |

## Hybrid Session Architecture
- Pure stateless JWTs struggle with immediate logout/revocation, while pure stateful sessions add latency to distributed APIs.
- Modern architectures combine both patterns.

### Pattern A: Short-Lived Access JWT + Rotating Refresh Token
- **Access Token (JWT):**
    - Given a short lifetime of 5 to 15 minutes.
    - APIs validate it statelessly without hitting a database.
- **Refresh Token (Opaque):**
    - Given a longer lifetime (e.g., 7 to 30 days) and stored server-side in a database or Redis alongside device metadata and a token family ID.
- **Revocation:**
    - When a user logs out or is banned, their refresh token is deleted from the server.
    - At worst, the existing access token remains valid for a few remaining minutes until it naturally expires.

### Pattern B: Backend-for-Frontend (BFF) Proxy
- For Single-Page Applications (SPAs), storing tokens in browser JavaScript (`localStorage` or `sessionStorage`) exposes them to Cross-Site Scripting (XSS) theft.
- **How BFF Works:** A lightweight server-side proxy sits between the SPA and the IdP/APIs.
- The BFF performs the OIDC code exchange, stores the Access and Refresh tokens server-side, and issues an `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`) cookie to the browser.
- JavaScript in the browser can never read the cookie or raw tokens, eliminating XSS token exfiltration while the BFF translates the session cookie into a `Bearer <access_token>` header for downstream microservices.

## Token Storage & Transport Security Matrix
| Storage Mechanism | XSS Vulnerable? | CSRF Vulnerable? | Verdict |
|---|---|---|---|
| `localStorage` / `sessionStorage` | Yes (Any injected JS can read it) | No | Avoid for sensitive access or refresh tokens. |
| In-Memory JS Variable | Partially (Only during active page runtime) | No | Acceptable for short-lived access tokens if paired with silent refresh via `HttpOnly` cookie. |
| `HttpOnly; Secure; SameSite=Strict` Cookie | No (Inaccessible to `document.cookie`) | Mitigated by `SameSite` + CSRF tokens | Recommended for web session IDs and refresh tokens. |

## Common Vulnerabilities & Mitigations
- **Algorithm Confusion:**
    - An attacker changes the header `alg` to HS256 and signs the token using the IdP's public RSA key as a symmetric HMAC secret.
    - *Mitigation:*
        - Hardcode the expected verification algorithm in the JWT library configuration.
        - never trust the token's alg header dynamically.
- **Missing Audience (`aud`) Validation:**
    - An access token issued for Service A is replayed against Service B.
    - *Mitigation:* Always validate that `aud` matches the specific receiving API.
- **Refresh Token Replay:**
    - An attacker steals a refresh token and exchanges it.
    - *Mitigation:*
        - Implement Refresh Token Rotation with Reuse Detection.
        - If an already-used refresh token is presented again, the IdP immediately revokes the entire token family, forcing full re-authentication.
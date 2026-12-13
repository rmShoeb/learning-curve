# Authentication vs. Authorization
- **Authentication (AuthN):** Verifying who a user, service, or device is.
- **Authorization (AuthZ):** Deciding what an authenticated entity is allowed to do.
- Think of a secure office building. Scanning someone's badge at the front desk proves thier identity (AuthN). The badge's clearance determines which floors and rooms they can enter (AuthZ).
- **Rule of Order:**
   - Authentication always happens before authorization.
   - We cannot evaluate permissions without first establishing an identity (even if that identity is "anonymous guest").

## Side-by-Side Comparison

| Dimension | Authentication (AuthN) | Authorization (AuthZ) |
| :--- | :--- | :--- |
| **Core Question** | "Who are you?" | "Are you allowed to do this?" |
| **Input** | Credentials (password, token, certificate) | Verified identity + requested action & resource |
| **Output** | An established Principal (user/service identity) | A binary decision: `Allow` or `Deny` |
| **HTTP Failure Code** | `401 Unauthorized` | `403 Forbidden` (or `404 Not Found`) |
| **Frequency** | Once per login/session, or verified via token per request | Evaluated on every protected action |

## How They Fit in a Request Lifecycle

1. **Request arrives** at the server (e.g., `DELETE /api/posts/42`).
2. **AuthN layer runs:** Extracts credentials (cookie, `Authorization` header, API key), validates them, and attaches a `Principal` (e.g., `user_id: 7`) to the request context.
	- *If invalid or missing:* Reject immediately with `401`.
3. **AuthZ layer runs:** Checks whether `user_id: 7` is permitted to perform `DELETE` on `post: 42`.
	- *If not permitted:* Reject with `403` (or `404`).
4. **Handler executes:** Processes the request and returns the response.

## Authentication Fundamentals

### Authentication Factors
Strong authentication combines two or more independent categories (**MFA**):

1. **Knowledge:** Something we know (password, PIN).
2. **Possession:** Something we have (hardware security key, authenticator app, SMS/device).
3. **Inherence:** Something we are (fingerprint, Face ID).

### Common Mechanisms
- **Passwords:** Still common, but vulnerable to phishing, reuse, and brute force. Always stored as salted cryptographic hashes (e.g., Argon2id, bcrypt).
- **Passkeys (WebAuthn/FIDO2):** Cryptographic key pairs bound to a device and domain. Phishing-resistant.
- **API Keys / Certificates (mTLS):** Primarily used for machine-to-machine (service) authentication.
- **Federated Identity:** Delegating AuthN to an external identity provider.

## Authorization Fundamentals
- Every authorization decision evaluates three core elements.
- **Subject:** Who is making the request? (The Principal produced by AuthN)
- **Action:** What operation is being attempted? (e.g., `read`, `write`, `delete`)
- **Resource:** What specific object or endpoint is targeted? (e.g., `invoice:1234`)

## HTTP Status Codes: `401` vs. `403` vs. `404`
- `401 Unauthorized`
	- Historically misnamed.
	- It actually means Unauthenticated.
	- The server does not know who the person is (missing, expired, or invalid credentials).
	- Logging in may fix it.
- `403 Forbidden`
	- The server knows who the person is, but he does not have permission to perform this action.
	- Logging in again will not help.
- `404 Not Found`
	- Intentional Masking.
	- Sometimes returned instead of `403` for private resources so an attacker cannot confirm whether a resource ID (e.g., `/api/users/999/notes`) exists at all.

## Core Security Principles & Common Pitfalls
- **Principle of Least Privilege:** Grant the minimum permissions needed to perform a task, and nothing more.
- **Deny by Default:** If no explicit rule allows an action, the system must reject it.
- **Enforce on the Server:** Hiding a "Delete" button in the frontend UI is a UX convenience, not authorization. Always check permissions on the backend.
- **Beware of IDOR / BOLA:** Insecure Direct Object Reference (also called Broken Object Level Authorization) happens when an API checks that a user is logged in, but forgets to verify they own the specific resource ID requested (e.g., changing `/invoices/101` to `/invoices/102`).
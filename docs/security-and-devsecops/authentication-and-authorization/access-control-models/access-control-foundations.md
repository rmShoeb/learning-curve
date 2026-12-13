# Access Control Foundations

## Prerequisites
- [Authentication vs. Authorization](/security-and-devsecops/authentication-and-authorization/authentication-and-sessions/authn-vs-authz.md)

## What Is Access Control?
- It is the security mechanism that governs who (or what) can access which resources, what actions they can perform, and under what conditions.
- Its purpose is dual, to prevent unauthorized access and to reliably grant appropriate access to authorized entities.

### The Boundary with Authentication
- In the broader security architecture, Authentication (AuthN) and Authorization (AuthZ) are distinct stages.
- Authentication verifies identity.
- Authorization (Access Control) evaluates permissions.
- Access control always operates after identity has been established.
- Whether an identity arrives via a session cookie, a signed token, or a mutual TLS certificate is an authentication concern.
- Access control takes that verified identity as an input and decides whether to allow or deny a requested operation.

## The Core Primitives
- Every access control system, regardless of complexity or model, evaluates requests using four fundamental primitives.
- An Access Control Policy is the set of rules that evaluates these primitives to produce a decision, typically `ALLOW` or `DENY`.

| Primitive | Also Known As | Description | Examples |
|---|---|---|---|
| Subject | Principal, Actor | The entity requesting access. | A human user, a microservice, a background job, an API client. |
| Object | Resource, Asset | The target entity being accessed. | A database record, a file, an API endpoint, a billing invoice. |
| Action | Operation | The specific operation the subject wants to perform on the object. | `read`, `write`, `delete`, `approve`, `execute`. |
| Context | Environment | Dynamic conditions surrounding the request. | Time of day, source IP address, device posture, risk score. |

## Foundational Security Principles
- Before selecting an access control model, every authorization system should be designed around five non-negotiable principles.
- **Default Deny (Fail-Closed)**
	- If no rule explicitly permits an action, the system must deny it.
	- Similarly, if the authorization service crashes or cannot reach its policy store, it must fail closed (deny access) rather than fail open.
- **Principle of Least Privilege**
	- A subject should be granted only the minimum permissions strictly necessary to perform its intended function, and only for the duration required.
- **Separation of Duties**
	- Critical or high-risk workflows must require more than one subject to complete.
	- For example, the person who submits an expense report should not be the same person who approves its payout.
- **Complete Mediation**
	- Every single access request to a resource must be checked against the authorization policy.
	- Never rely solely on UI hiding, client-side checks, or cached assumptions from earlier in a session.
- **Defense in Depth**
	- Access control should be enforced at multiple layers (e.g., API gateway, application service, and database) so that a failure in one layer does not result in a total breach.

## Conceptual Authorization Architecture
- In simple applications, authorization logic is often hardcoded directly into business logic (e.g., if (user.isAdmin)).
- As systems grow, this becomes fragile and impossible to audit.
- Mature architectures decouple policy evaluation into four standard logical components.
- **Policy Enforcement Point (PEP)**
	- The gatekeeper that intercepts the incoming request (e.g., an API gateway or middleware), asks the PDP for a decision, and enforces the `ALLOW` or `DENY` result.
- **Policy Decision Point (PDP)**
	- The "brain" that evaluates the request against the active policies and returns a decision.
- **Policy Information Point (PIP)**
	- The data source(s) the PDP queries to gather missing attributes or relationships needed to make a decision (e.g., user directories, databases, or risk engines).
- **Policy Administration Point (PAP)**
	- The management layer where administrators or developers author, update, version, and publish policies.
- Separating these responsibilities ensures consistent enforcement across services and prepares the ground for Policy as Code.

## Classical Access Control Models
- Modern authorization models (RBAC, ABAC, ReBAC) evolved from three classical foundations.

### Access Control Matrix & ACLs
- Conceptually, permissions can be visualized as a 2D matrix where rows are Subjects, columns are Objects, and each cell lists the allowed Actions.
- **Access Control List (ACL)**
	- Slicing the matrix by column.
	- Attaching a list of permitted subjects and actions directly to each object, like file permissions.
- **Capability List**
	- Slicing the matrix by row.
	- Giving each subject a list of objects and actions they are allowed to perform.

### Discretionary Access Control (DAC)
- In DAC, the owner of a resource decides who can access it and what permissions they get.
- Highly flexible and intuitive (e.g., sharing a personal document with a colleague).
- Difficult to audit at scale and prone to human error or accidental over-sharing.

### Mandatory Access Control (MAC)
- In MAC, a central authority defines strict security labels (e.g., Confidential, Secret, Top Secret) for objects and clearance levels for subjects.
- Users cannot override or delegate permissions, even for resources they create.
- *Strengths:* Extremely high security, prevents unauthorized data leakage.
- *Weaknesses:* Rigid, administratively heavy, and impractical for most commercial software.

### Looking Ahead: Modern Models
- Because DAC is too loose for enterprise governance and MAC is too rigid for dynamic applications, modern software relies on three primary paradigms.
- *RBAC:* Groups permissions into job-function roles.
- *ABAC:* Evaluates dynamic attributes of the subject, object, action, and context.
- *ReBAC:* Evaluates relationships in a graph between subjects and objects.

## Auditing and Accountability
- Access control is incomplete without auditing.
- An authorization system must record:
	- *Decision Logs:* Who requested what action on which resource, when, and whether it was allowed or denied (and which policy triggered the decision).
	- *Policy Change Logs:* Who modified a policy or permission, and when.
	- *Periodic Access Reviews:* Regular audits to detect privilege creep (users accumulating permissions over time as they change roles) and revoke stale access.
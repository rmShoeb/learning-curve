# Hybrid and Multi-Tenant Authorization

## Why Pure Models Rarely Suffice

| Model | Primary Question Answered | Best Used For | Blind Spot |
|-------|---------------------------|---------------|------------|
| RBAC | What job function does the user hold? | Coarse-grained capabilities, admin tiers, baseline feature access. | Resource ownership, deep hierarchies, runtime context. |
| ABAC | Do the properties and context satisfy the rule? | Compliance boundaries, time/location limits, data classification, thresholds. | Multi-hop hierarchies, ad-hoc user-to-user sharing. |
| ReBAC | How is the user connected to this resource? | Ownership, nested folders/projects, team-based collaboration. | Environmental conditions (IP, time, device posture). |

- In production systems, real-world business requirements rarely fit neatly into a single paradigm.
- Each model optimizes for a different dimension of an access decision.
- Attempting to force a single model to handle all three dimensions leads to brittle designs, such as creating thousands of roles in RBAC, stuffing graph paths into flat ABAC attributes, or trying to model "business hours" as a graph node in ReBAC.
- Hybrid authorization combines these models so each handles the dimension it is best suited for.

## Common Hybrid Authorization Patterns
- Most mature systems combine two (or all three) models in a layered evaluation pipeline.

### Pattern A: RBAC + ABAC (Role-Centric with Attribute Guardrails)
- The most common pattern in enterprise and financial software.
- RBAC establishes the baseline capability (*"Can this user approve invoices at all?"*).
- ABAC narrows the scope using dynamic attributes (*"Only if `invoice.amount <= user.approval_limit`, `invoice.region == user.region`, and `environment.device_managed == true`"*).
- *Why it works:* Administrators still manage intuitive roles, while ABAC prevents role explosion and enforces compliance rules.

### Pattern B: RBAC + ReBAC (Scoped Roles)
- The standard pattern for modern collaborative B2B SaaS applications.
- ReBAC defines the structural relationship between a user and a container or resource (*"Alice is a member of Project Alpha"*).
- RBAC defines what a named role can do within that scope (*"A ProjectEditor can create, update, and comment on tasks, but cannot delete the project"*).
- *Why it works:* Instead of global roles, roles become resource-scoped, combining the simplicity of RBAC permission bundles with the granularity of ReBAC graphs.

### Pattern C: ReBAC + ABAC (Contextual Graph Access)
- Used in high-security collaborative systems (e.g., healthcare, legal, or defense).
- ReBAC confirms the structural right to access a record (*"Dr. Patel is the assigned physician for Patient X"*).
- ABAC evaluates runtime conditions (*"Allow access only if the request originates from the hospital network, OR if `emergency_break_glass == true` with mandatory audit logging"*).

### Composition Rule: Default-Deny Intersection
- When layering models, a standard security practice is logical AND (intersection) for guardrails.
- A request must pass both the coarse capability check and the fine-grained contextual or relationship check to be allowed.
- Any explicit `DENY` from a compliance/ABAC policy should override an `ALLOW` from RBAC or ReBAC.

## Multi-Tenant Authorization Fundamentals
- In a multi-tenant system, a single software instance serves multiple distinct customer organizations (tenants), sharing compute and often storage infrastructure while keeping each tenant's data strictly isolated.
- In multi-tenant authorization, Tenant Isolation is a hard security boundary, not just another permission.
- A failure in standard authorization might let a Viewer edit a document.
- A failure in multi-tenant authorization lets Tenant A read or modify Tenant B's data - a catastrophic breach.

### The Golden Rule of Multi-Tenant AuthZ
- Every authorization decision must bind three things together.
	- Authenticated Subject (who is making the request)
	- Active Tenant Context (which tenant boundary the request is operating within)
	- Target Resource's Tenant (which tenant owns the object being accessed)
- If `request.tenant_id != resource.tenant_id`, the system must immediately `DENY`, regardless of whether the user holds an `Admin` role in their own tenant.

## Designing Multi-Tenant Access Models

### Tenant-Scoped Identities and Roles
- A single human user (e.g., an external consultant or a user with multiple workspaces) may belong to multiple tenants with completely different privileges.
	- In Tenant A, Alice is a `BillingAdmin`.
	- In Tenant B, Alice is a `ReadOnlyGuest`.
- Therefore, roles and permissions must never be attached globally to a user account.
- They must be scoped to a `(User, Tenant)` membership pair.

### Nested Tenant Hierarchies
- Enterprise B2B platforms frequently require multi-level tenancy: `Organization (Tenant) → Business Unit / Workspace → Project → Resource`
- This is a natural fit for Scoped RBAC + ReBAC:
	- Tenant-level admins (`OrgAdmin`) may inherit visibility into child workspaces.
	- Workspace-level roles (`WorkspaceEditor`) apply only to resources within that workspace.
	- Individual resources can still grant direct exceptions (e.g., sharing a single report with an external auditor).

### Controlled Cross-Tenant Access
- Occasionally, legitimate workflows require crossing tenant boundaries.
- **B2B Collaboration**
	- Tenant A shares a specific project with a partner from Tenant B.
	- This should be modeled as an explicit, narrow relationship tuple on that specific resource, never by disabling tenant checks.
- **Vendor Support / Impersonation**
	- A platform support engineer needs to troubleshoot Tenant A's account.
	- This must require just-in-time (JIT) elevation, explicit tenant consent or ticket linkage, a short time-to-live (TTL), and immutable audit logs recording both the impersonator and the impersonated identity.

## Enforcing Tenant Isolation in Depth
- Relying solely on application developers to remember `WHERE tenant_id = ?` on every database query is a frequent source of cross-tenant data leaks.
- Apply Defense in Depth across three layers:
	- **Gateway / Middleware Layer (PEP)**
		- Extract and validate the `tenant_id` from a trusted, tamper-proof source (such as a verified session or signed token, never solely from an unvalidated URL parameter or client header).
		- Verify that the authenticated subject is an active member of that tenant before the request even reaches business logic.
	- **Authorization Engine Layer (PDP)**
		- Include `tenant_id` as a mandatory attribute or graph root in every policy evaluation.
		- Ensure that tenant admins can only manage roles and policies scoped to their own tenant.
	- **Data Layer**
		- Enforce tenant boundaries as close to the data as possible.
		- for example, using database-level Row-Level Security (RLS) policies or scoped data-access repositories that automatically inject the active `tenant_id` predicate into every query.

## Architectural Pitfalls to Avoid
- **Token Bloat vs. Stale Permissions**
	- Embedding every tenant membership, role, and permission directly inside an authentication token makes tokens oversized and prevents instant revocation when a user is removed from a tenant.
	- Keep tokens lean (identity + active tenant context) and evaluate fine-grained permissions at the PDP.
- **Cache Poisoning Across Tenants**
	- If the PDP caches authorization decisions, the cache key must include `tenant_id` (e.g., `tenant_id:subject_id:resource_id:action`).
	- Omitting the tenant ID from a cache key can cause one tenant's `ALLOW` decision to be served to another tenant.
- **Confused Deputy in Background Jobs**
	- Asynchronous workers, webhooks, and scheduled jobs often run with elevated system privileges.
	- Always propagate the originating `tenant_id` into job payloads so background workers enforce the same tenant boundaries as interactive API requests.
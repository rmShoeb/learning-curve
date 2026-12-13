# Policy as Code

## What Is Policy as Code?
- It is the practice of writing, managing, testing, and deploying authorization rules as declarative, machine-readable source files rather than embedding them inside application code or clicking through manual admin consoles.
- In traditional applications, authorization logic is scattered across controllers, middleware, database queries, and frontend checks.
- When a compliance rule changes, or when an organization operates dozens of microservices written in different programming languages, keeping those scattered `if/else` statements synchronized becomes nearly impossible.
- Policy as Code completes the architectural decoupling introduced in [Access Control Foundations](/security-and-devsecops/authentication-and-authorization/access-control-models/access-control-foundations.md):
	- Application code (PEP) focuses strictly on business logic and delegates access decisions.
	- Policy files (PAP → PDP) act as the single source of truth for who can do what, managed with the same engineering rigor as application software.

## Declarative vs. Imperative Policies
- Most Policy as Code systems favor declarative policy languages over imperative programming languages.
- **Imperative (How)**
	- Describes step-by-step control flow, loops, and state mutations (e.g., standard application code).
	- Hard to analyze statically and easy to introduce subtle bugs.
- **Declarative (What)
	- Describes the conditions under which a decision is `ALLOW` or `DENY`.
	- The policy engine determines how to evaluate the rules efficiently.

### Example: Declarative Policy

```
default allow = false

# Rule 1: Tenant admins can manage resources within their own tenant
allow {
  input.subject.role == "TenantAdmin"
  input.subject.tenant_id == input.resource.tenant_id
}

# Rule 2: Document owners can edit their own draft documents during business hours
allow {
  input.action == "edit"
  input.subject.id == input.resource.owner_id
  input.resource.status == "Draft"
  input.environment.hour_utc >= 8
  input.environment.hour_utc <= 18
}
```

Two foundational properties in this example:

- *Explicit Default Deny:* `default allow = false` guarantees fail-closed behavior if no rule matches.
- *Model Agnosticism:* A single declarative policy file can seamlessly express RBAC (`subject.role`), ABAC (`environment.hour_utc`), and Multi-Tenant (`tenant_id`) rules side by side.

## The Policy Lifecycle
- Treating policies as code brings authorization directly into the DevSecOps pipeline.
- **Author:** Developers or security engineers write policies in plain-text files alongside or separate from application repositories.
- **Version Control & Peer Review:** Every policy change is committed to Git, reviewed via Pull Requests, and approved by security or domain owners, creating an immutable history of who changed a rule, when, and why.
- **Automated Testing:** CI pipelines automatically run unit and regression tests against every policy change before it can be merged.
- **Bundle & Distribute:** Approved policies are compiled/packaged into signed, versioned bundles and pushed (or pulled) to Policy Decision Points (PDPs).
- **Observe & Audit:** PDPs emit structured decision logs (input, policy version, decision) to centralized logging systems for compliance audits and anomaly detection.

## PDP Deployment Topologies
- When a project externalize policies into a Policy Decision Point (PDP), we must decide where that engine runs relative to the application (PEP).
- There are three primary topologies.

| Topology | Embedded Library | Sidecar / Local Daemon | Centralized Service |
|---|---|---|---|
| How It Works | Policy engine runs in-process inside the application binary. | Policy engine runs as a separate process on the same host/container pod, called over `localhost`. | Dedicated cluster of PDP servers called over the network. |
| Latency | Lowest (microseconds) | Very Low (<1–2 ms) | Higher (network hop) |
| Language Support | Must match app language (or use WebAssembly). | Language-agnostic (HTTP/gRPC). | Language-agnostic. |
| Best Fit | Ultra-low-latency services, monoliths. | Polyglot microservices, containerized platforms. | Centralized data access (e.g., large ReBAC graphs), API gateways. |

**Key Trade-Off:**

- Embedded libraries and sidecars eliminate network hops and improve availability, but require distributing policy bundles and relevant attribute data to every node.
- Centralized services simplify data consistency (especially for large ReBAC graphs) at the cost of network latency and a critical runtime dependency.

## Testing and Safe Rollout Strategies
- A single typo in an authorization policy can either lock out all users (availability outage) or expose sensitive data (security breach).
- Policy as Code enables three essential safety nets.
- **Unit & Boundary Testing:** Test each policy rule with synthetic inputs covering both expected `ALLOW` cases and expected `DENY` cases (e.g., cross-tenant attempts, expired sessions, missing attributes).
- **Regression ("Golden") Tests:** Maintain a suite of critical security invariants (e.g., *"A `ReadOnlyGuest` must never be able to edit/delete a record"*) that run on every commit to prevent accidental privilege escalation.
- **Shadow / Dry-Run Mode:** Before enforcing a new or modified policy in production, evaluate it alongside the existing policy against live traffic without enforcing its decision. Compare the outputs (diffs) to catch unintended denials before flipping the switch to active enforcement.

## Operational Pitfalls to Avoid
- **Mixing Volatile Data into Static Policy Bundles**
	- Policy files should contain rules (which change slowly), not rapidly changing data (like user lists, resource ownership, or active sessions).
	- Keep dynamic data in Policy Information Points (PIPs) or dedicated data stores.
- **Policy Sprawl**
	- Without clear modularization and ownership, policy repositories can grow into thousands of overlapping rules.
	- Organize policies by domain or resource type and enforce strict naming conventions.
- **Ignoring Performance & Partial Evaluation**
	- Checking authorization on a single resource (*Can Alice view Doc 1?*) is fast.
	- Checking authorization across a list of 10,000 search results (*Which docs can Alice view?*) cannot be done with 10,000 individual PDP calls.
	- Mature PaC architectures use partial evaluation (translating policy rules into database query filters) or batch checks to keep list endpoints fast.
- **Missing Fail-Closed Guarantees**
	- If a sidecar crashes, a policy bundle fails signature verification, or a PIP times out, the PEP must default to `DENY`
	- Never silently fall back to `ALLOW`.
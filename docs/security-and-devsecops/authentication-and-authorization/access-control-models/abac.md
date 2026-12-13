# Attribute-Based Access Control (ABAC)

## What Is ABAC?
- It is an authorization model that evaluates attributes (characteristics expressed as key-value pairs) associated with the subject, the resource, the action, and the environment against a set of policy rules to make an access decision.
- Where RBAC asks *"Does this user hold a role that grants this permission?"*, ABAC asks *"Do the current properties of this user, this resource, this action, and this environment satisfy the policy?"*
- Because decisions are computed dynamically from attributes rather than pre-assigned static roles, ABAC directly solves the two biggest limitations of pure RBAC: role explosion and context blindness.
- We no longer need a separate role for every combination of region, department, clearance level, and project.

## The Four Attribute Categories
- ABAC policies evaluate attributes across four standard categories.
- A user's role can itself be treated as just one subject attribute (e.g., `subject.role = "Editor"`).
- In this sense, RBAC can be viewed as a constrained subset of ABAC.

| Category | Describes | Example Attributes |
|---|---|---|
| Subject | Properties of the user or service making the request. | `department = "Finance"`, `clearance = "Secret"`, `employment_type = "Contractor"`, `region = "EU"` |
| Resource (Object) | Properties of the target asset being accessed. | `owner_id = "u_42"`, `classification = "Confidential"`, `status = "Draft"`, `tenant_id = "org_9"` |
| Action | Properties of the operation being attempted. | `action = "read"`, `action = "delete"`, `bulk_operation = true` |
| Environment (Context) | Dynamic conditions surrounding the request at runtime. | `time_of_day = "14:30 UTC"`, `ip_country = "DE"`, `device_managed = true`, `risk_score = 0.15` |

## How ABAC Policies Work
- An ABAC policy is a logical expression that combines attributes using boolean operators (`AND`, `OR`, `NOT`) and comparison operators (`==`, `!=`, `<`, `>`, `IN`).
- Suppose an organization wants to allow full-time employees to edit draft documents within their own department, but only during business hours from a managed device.
- When a user changes departments or a document moves from draft to published, access updates automatically without an administrator manually revoking or reassigning anything.

```
ALLOW IF
  action == "edit"
  AND subject.employment_type == "FullTime"
  AND subject.department == resource.department
  AND resource.status == "Draft"
  AND environment.device_managed == true
  AND environment.hour_utc >= 8 AND environment.hour_utc <= 18
```

### Policy Combining Algorithms
- In real systems, multiple policies may apply to the same request, one policy might return `ALLOW` while another returns `DENY`.
- ABAC engines resolve conflicts using a combining algorithm.
- **Deny-Overrides:** If any applicable policy evaluates to `DENY`, the final decision is `DENY`. This is the safest default for security-critical systems.
- **Permit-Overrides:** If any applicable policy evaluates to `ALLOW`, the final decision is `ALLOW`.
- **First-Applicable:** Policies are evaluated in a defined order, and the first matching rule determines the outcome.

## ABAC in the Authorization Architecture
- In ABAC, the Policy Information Point (PIP) becomes the most critical operational component.
- The PEP intercepts the request and sends the basic request context (subject ID, resource ID, action, IP address) to the PDP.
- The PDP inspects the relevant policies and discovers it needs additional attributes (e.g., `subject.department`, `resource.classification`, `environment.device_managed`).
- The PDP queries one or more PIPs (identity directories, HR databases, resource databases, device management APIs) to fetch those attributes.
- The PDP evaluates the policy rules and returns `ALLOW` or `DENY` to the PEP.
- Because the PDP relies on external attribute sources, attribute trustworthiness is paramount.
- If an attacker can tamper with a resource tag or a client-supplied header that the PDP trusts as an attribute, they can bypass authorization entirely.

## Strengths and Trade-Offs

### Strengths
- **Fine-Grained Control:** Expresses complex business and compliance rules (e.g., data residency, time-bound access, ownership checks) natively.
- **Eliminates Role Explosion:** One concise policy can replace hundreds of hyper-specific roles.
- **Dynamic Adaptation:** Access automatically reflects changes in user status, resource state, or environmental risk.

### Trade-Offs
- **The Auditability Problem**
	- In RBAC, answering *"Who can access Resource X?"* is a simple lookup of roles.
	- In ABAC, because decisions depend on runtime attributes and environment state, answering *"Who has access to Resource X right now?"* is much harder and often requires simulating policies across all users.
- **Policy Complexity**
	- Poorly structured ABAC rules can quickly become a tangled web of overlapping conditions that are difficult to reason about and test.
- **Runtime Latency & Dependencies**
	- Fetching attributes from multiple PIPs on every request adds latency and creates availability dependencies.
- **Data Quality Dependency**
	- ABAC is only as reliable as its underlying attribute data.
	- Stale HR records or missing resource tags lead to silent misconfigurations (either locking out valid users or granting unintended access).

## When to Choose ABAC
- ABAC is the right choice when access depends heavily on context (time, location, device), data classification (sensitivity labels, compliance boundaries), or matching properties between a user and a resource (same department, same region, same tenant).
- However, ABAC struggles when access depends on deep, multi-hop relationships between entities, *for example, "Allow access if the user is a member of a team that owns a folder containing this document."*
- Modeling arbitrary graphs of relationships using flat key-value attributes becomes awkward and slow.
- That is the exact problem solved by Relationship-Based Access Control (ReBAC).
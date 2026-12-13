# Role-Based Access Control (RBAC)

## What Is RBAC?
- It is an authorization model that restricts system access based on the roles assigned to a subject rather than assigning permissions directly to individual users.
- In a classical ACL system, if an organization has 1,000 employees and 500 resources, onboarding a new engineer or revoking access when someone changes departments requires updating hundreds of individual entries.
- RBAC introduces an indirection laye, the Role, that decouples who a user is from what they can do.
- *Without RBAC:* `User → Permissions`
- *With RBAC:* `User → Role → Permissions`
- When a user's job function changes, an administrator simply swaps their role.
- When a new permission is needed for a job function, it is added to the role once and automatically propagates to every user holding that role.

## Core RBAC Components
- RBAC is built on four primary entities and the many-to-many relationships between them.

| Entity | Description | Examples |
|---|---|---|
| Subject (User) | An authenticated human or machine identity. | `alice@example.com`, `billing-worker-service` |
| Role | A named collection of permissions representing a job function or responsibility. | `SupportAgent`, `BillingAdmin`, `ReadOnlyAuditor` |
| Permission | An approval to perform a specific action on a specific resource (or resource type). | `invoice:read`, `ticket:update`, `user:delete` |
| Session | A runtime mapping between a subject and the subset of their assigned roles currently active. | A user with both `Developer` and `ProdAdmin` roles activates only `Developer` for daily work. |

### The Principle of Permission Checking
- In a well-designed RBAC system, application code should check for permissions, not roles.
- *Fragile (Role Check):* `if (user.hasRole("Admin") || user.hasRole("SupportLead"))`
- *Resilient (Permission Check):* `if (user.hasPermission("refund:issue"))`
- Checking permissions instead of role names allows to create new roles or reorganize existing ones without modifying application code.

## The Standard RBAC Maturity Levels
- RBAC is not a single rigid specification.
- It is commonly structured into three progressive levels.

### 1. Core (Flat) RBAC
- The baseline model.
- Users are assigned to roles, roles are assigned to permissions, and users acquire permissions strictly through their roles.
- A user can hold multiple roles, and a role can be held by multiple users.

### 2. Hierarchical RBAC
- Introduces role inheritance, allowing one role to inherit all permissions of another role.
- This mirrors real-world organizational responsibility without duplicating permission lists.
- *Example:* `EngineeringManager` inherits all permissions from `SeniorEngineer`, which in turn inherits from `Engineer`.
- *Trade-off:* Deep inheritance trees can accidentally violate the Principle of Least Privilege if a senior role inherits low-level operational permissions it should not have (e.g., a VP inheriting direct production database write access).

### 3. Constrained RBAC
- Adds Separation of Duties (SoD) rules directly into the role model to prevent conflicts of interest.

| Constraint Type | Static SoD (SSD) | Dynamic SoD (DSD) |
|---|---|---|
| Enforced When? | At assignment time | At runtime (session) |
| How It Works | A user cannot be assigned two mutually exclusive roles simultaneously. | A user may hold both roles, but cannot activate both within the same session. |
| Example | A user cannot be assigned both `InvoiceCreator` and `InvoiceApprover`. | An engineer can be both `CodeAuthor` and `ReleaseDeployer`, but must switch sessions to deploy. |

## Designing Effective Roles
- Poorly designed roles turn RBAC into an unmanageable mess.
- Design practices to follow:
	- **Model Job Functions, Not Org Charts**
		- Avoid creating roles named after departments (`Marketing`, `Engineering`).
		- People in the same department often need vastly different access.
		- Name roles after capabilities or functions (`ContentPublisher`, `IncidentResponder`).
	- **Keep Permissions Atomic and Predictable**
		- Use a consistent `resource:action` naming convention (e.g., `order:create`, `order:read`, `order:cancel`).
		- Avoid ambiguous permissions like `order:manage`.
	- **Start Coarse, Refine When Needed**
		- Begin with a small, clear set of baseline roles (e.g., `Viewer`, `Editor`, `Admin`) and split them only when a real security boundary or compliance requirement demands it.
	- **Separate Administrative Roles from Operational Roles**
		- Ensure that the role allowed to assign roles (`AccessAdmin`) is distinct from roles that manipulate sensitive business data (`FinanceOperator`).

## Where RBAC Breaks Down
- RBAC is the default starting point for most systems because it is easy to understand, implement, and audit.
- However, it has structural limitations that become painful as applications grow.
- **Role Explosion**
	- When requirements become granular (e.g., *"Editor for Region A, but only for Project X, and only on weekdays"*), teams end up creating hundreds or thousands of hyper-specific roles (`RegionA_ProjectX_Weekday_Editor`).
	- At that point, RBAC loses its simplicity and becomes harder to manage than raw ACLs.
- **No Concept of Ownership or Relationships**
	- Standard RBAC can express *"An Editor can edit documents"*, but it cannot naturally express *"A user can edit only the documents they created"* without mixing custom business logic into the application.
- **Context Blindness**
	- RBAC evaluates static role assignments.
	- It cannot natively enforce rules based on dynamic context such as IP address, time of day, device compliance, or the sensitivity classification of a specific record.
- When a team hit these walls, it is a signal to introduce Attribute-Based Access Control (ABAC) or Relationship-Based Access Control (ReBAC).
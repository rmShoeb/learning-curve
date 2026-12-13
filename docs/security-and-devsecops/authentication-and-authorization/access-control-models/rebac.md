# Relationship-Based Access Control (ReBAC)

## What Is ReBAC?
- It is an authorization model where access decisions are determined by the relationships between a subject and a resource, represented as a graph.
- Where RBAC asks *"What role does this user hold?"* and ABAC asks *"Do these attributes match the policy?"*, ReBAC asks *"Is there a valid chain of relationships connecting this subject to this resource?"*
- ReBAC emerged to solve a class of problems that both RBAC and ABAC handle poorly: hierarchical, collaborative, and deeply nested access.
- Consider a cloud document platform:
	- `Alice` is a member of the `Engineering` team.
	- The `Engineering` team is an editor of the `Architecture` folder.
	- The `Architecture` folder is the parent of `SystemDesign.doc`.
	- Therefore, `Alice` can edit `SystemDesign.doc`.
- Modeling this in RBAC causes massive role explosion (a role per folder per team).
- Modeling it in ABAC requires flattening arbitrary-depth folder trees into static attributes that break whenever a folder is moved.
- In ReBAC, this is simply a graph traversal.

## Core Primitives: Graphs and Relationship Tuples
- In ReBAC, the entire authorization state is stored as a directed graph.
- Nodes represent entities (users, groups, folders, documents, organizations).
- Edges represent named relationships between those entities (`member`, `owner`, `parent`, `viewer`).
- To store and query this graph efficiently, modern ReBAC systems represent each edge as a relationship tuple with three parts: `(Object, Relation, Subject)`.

## Authorization Schemas and Computed Permissions
- Tuples store the facts (who is related to what), while an Authorization Schema (or type definition) defines the rules for how those relationships translate into permissions.
- A schema typically combines relations using four logical operations.
- **Direct Relation:** The subject has an explicit tuple on the object (e.g., `owner`).
- **Union (`OR`):** A permission is granted if any of several relations hold (e.g., an `owner` is automatically an `editor`, and an `editor` is automatically a `viewer`).
- **Intersection (`AND`):** A permission requires multiple relations to hold simultaneously.
- **Traversal (Arrow `->`):** A permission is inherited from a related object (e.g., `parent->view` means *"if you can view the parent folder, you can view this document"*).

### Example Schema

```
type User {}

type Team {
  relations:
    member: User
}

type Folder {
  relations:
    owner: User
    editor: User | Team#member
    viewer: User | Team#member
  permissions:
    edit = owner OR editor
    view = edit OR viewer
}

type Document {
  relations:
    parent: Folder
    owner: User
    viewer: User | Team#member
  permissions:
    edit = owner OR parent->edit
    view = edit OR viewer OR parent->view
}
```

- If `doc:design` is moved from `folder:arch` to `folder:public`, the application updates one single tuple (`parent`).
- Access for every user and team updates instantaneously without touching any user roles or document ACLs.

## How Evaluation Works
- At runtime, the Policy Decision Point (PDP) answers three primary types of graph queries.
- **Check (`Can Alice edit doc:design?`):**
	- The engine starts at `doc:design` and traverses outward along the edges permitted by the edit rule (`owner`, then `parent->edit`, then `Team#member`) until it either finds `user:alice` (`ALLOW`) or exhausts all valid paths (`DENY`).
- **Expand / List Subjects (`Who can view doc:design?`):**
	- Walks the graph from the resource to enumerate all users who have a valid path.
	- This makes auditing (*"who has access to this file?"*) much easier than in ABAC.
- **List Objects (`Which documents can Alice view?`):**
	- Walks the graph from the subject to find all accessible resources.
	- Essential for rendering filtered dashboards and search results.

## Strengths and Trade-Offs

### Strengths
- **Natural Fit for Collaborative & Hierarchical Apps:** Ideal for file systems, project management tools, social networks, healthcare records, and B2B SaaS workspaces.
- **Granular Per-Resource Sharing:** End users can share individual resources with other users or teams without needing an administrator to create roles.
- **Structural Auditability:** Because access is defined by explicit graph paths, it is straightforward to trace why a user has access to a resource.

### Trade-Offs
- **Data Synchronization Overhead**
	- ReBAC requires keeping relationship tuples in sync with the primary application database.
	- If a user is removed from a team in the database, the corresponding tuple must be deleted immediately. Otherwise, stale permissions remain.
- **Consistency & The "New Enemy" Problem**
	- To achieve low latency, ReBAC engines heavily cache graph traversals.
	- If a user is revoked from a document and sensitive new content is added to that document seconds later, a stale cache might briefly allow the revoked user to read the new content.
	- Preventing this requires careful consistency tokens (often called zookies or snap tokens).
- **Weak on Contextual Rules**
	- ReBAC models relationships, not environment.
	- It cannot natively express rules like *"Allow access only from a corporate IP address during business hours."*

## When to Choose ReBAC
- Choose ReBAC when who owns what, who belongs to what, and how resources are nested are the primary drivers of authorization.
- RBAC excels at coarse, job-function permissions.
- ABAC excels at dynamic, contextual, and compliance rules.
- ReBAC excels at resource ownership, hierarchies, and sharing.
- In practice, real-world enterprise and SaaS applications rarely rely on just one model.
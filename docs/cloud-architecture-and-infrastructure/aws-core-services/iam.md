# Identity and Access Management
- AWS Identity and Access Management (IAM) acts as the control plane gatekeeper for every API call made to AWS.
- In Amazon RDS, IAM controls two distinct layers:
	- who can manage database infrastructure (spinning up instances, modifying parameter groups)
	- and who can actually log into the database engine itself.
- In FinOps, IAM determines who can view billing dashboards, query Cost Explorer, set budgets, and apply the resource tags required for cost allocation.

## Core IAM Entities: Identities vs. Permissions
- To read an AWS environment effectively, separate who is making a request from what they are allowed to do.
- IAM Users
	- Long-term identities representing a specific human or service.
	- Each user has a unique name, optional console password, and up to two programmatic access keys.
	- Modern AWS environments avoid IAM Users for humans in favor of IAM Identity Center (SSO).
- IAM Groups
	- A collection of IAM users.
	- We cannot attach a group as a target in a resource policy (e.g., we cannot grant an S3 bucket access to an "IAM Group").
	- Groups exist solely to attach permission policies to multiple users at once.
- IAM Roles
	- Temporary identities with no long-term credentials (no passwords or static access keys).
	- Roles are assumed by trusted entities, such as an EC2 instance, a Lambda function, or a federated human user, generating short-lived session tokens via the AWS Security Token Service (STS).
- IAM Policies
	- JSON documents that define permissions.
	- Policies have no effect until attached to an identity (Identity-Based Policy) or a resource (Resource-Based Policy).

### Anatomy of an IAM Policy
- Every JSON policy consists of a `Version` and one or more `Statement` blocks.
- Effect: Either `Allow` or `Deny`.
- Action: The specific AWS API call, formatted as `service-prefix:ActionName` (supports wildcards like `rds:Describe*`).
- Resource: The ARN the action applies to.
- Condition (Optional): Extra guardrails that must evaluate to true for the statement to apply (e.g., requiring Multi-Factor Authentication, restricting by IP address, or enforcing specific tags).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadOnlyFinOpsAndRDS",
      "Effect": "Allow",
      "Action": [
        "ce:GetCostAndUsage",
        "rds:DescribeDBInstances"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }
  ]
}
```

## The Policy Evaluation Logic
- When an API request hits AWS, the IAM evaluation engine aggregates every policy that could possibly apply to that request and follows a strict, deterministic hierarchy.
- Default Deny: By default, every request starts as implicitly denied.
- Explicit Deny
	- AWS checks all applicable policies - SCPs, Resource-Based Policies, Permission Boundaries, Session Policies, and Identity-Based Policies.
	- If even a single `Deny` statement matches the request, the request is immediately rejected.
	- An explicit `Deny` can never be overridden.
- Organization SCPs & Permission Boundaries
	- If an SCP or Permission Boundary exists on the account or identity, it must explicitly `Allow` the action.
	- These act as filters, not permission granters.
- Identity-Based or Resource-Based Allow: At least one Identity-Based Policy (attached to the user/role), or one Resource-Based Policy (attached to the resource, like an S3 bucket) must explicitly `Allow` the action.
- Implicit Deny: If no explicit `Deny` was found, and no explicit `Allow` was found, the request falls back to an implicit deny.
- Troubleshooting Rule of Thumb: When a user or application receives an `AccessDenied` error, check for an explicit `Deny` first, then verify whether the missing permission is an implicit deny.

## Reading and Auditing Existing Permissions
- When inspecting an unfamiliar AWS account, use these built-in tools to understand effective permissions without touching configurations.
- AWS Managed vs. Customer Managed vs. Inline Policies
	- AWS Managed
		- Created and updated by AWS (e.g., `AmazonRDSReadOnlyAccess`).
		- Good for quick orientation, though often broader than necessary.
	- Customer Managed: Standalone JSON policies created by the organization and reusable across multiple roles.
	- Inline Policies
		- Embedded directly inside a single user or role.
		- Deleted if the identity is deleted.
- IAM Policy Simulator
	- A sandbox tool inside the IAM console that lets to select any existing user or role, pick an AWS service (like RDS or Cost Explorer), and test whether specific actions are allowed or denied, pinpointing the exact policy statement responsible.
- Access Advisor (Last Accessed Information)
	- Found as a tab on every IAM User, Group, Role, and Policy.
	- It shows which AWS services the identity actually used and when.
	- Vital for FinOps and security audits to identify unused roles or over-provisioned permissions.
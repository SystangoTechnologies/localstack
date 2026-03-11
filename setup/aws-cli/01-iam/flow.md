# IAM — Identity and Access Management

## Service Flow & Architecture

---

## 1. Purpose of IAM

AWS Identity and Access Management (IAM) is the foundational security service that controls **who** (authentication) can do **what** (authorization) across every AWS service.

IAM manages four core entities:

- **Users** — Individual identities representing a person or application.
- **Groups** — Collections of users that share the same permissions.
- **Roles** — Assumable identities with temporary credentials, used by services, applications, or cross-account access.
- **Policies** — JSON documents that define permissions (Allow/Deny) on specific resources and actions.

Every AWS API call is evaluated against IAM policies before it is permitted. IAM is a **global** service — its resources are not region-scoped.

---

## 2. IAM in LocalStack

LocalStack emulates the IAM API surface on a single endpoint (`http://localhost:4566`). Key behaviors:

| Aspect | LocalStack Behavior |
|---|---|
| **Default Account ID** | `000000000000` |
| **Policy Enforcement** | Policies are stored but **not enforced** by default. LocalStack accepts API calls regardless of attached permissions. |
| **ARN Format** | `arn:aws:iam::000000000000:<resource-type>/<resource-name>` |
| **Global Scope** | IAM resources are available across all regions within the LocalStack instance. |
| **Credential Validation** | LocalStack does not validate `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY`. Any non-empty values are accepted. |

> **Important:** Because LocalStack does not enforce IAM policies, the purpose of creating IAM resources locally is to **validate the structure, naming, and integration wiring** of your infrastructure — not to test actual access control.

---

### 3.1 — User Creation Flow

```
Developer (CLI)
    │
    ▼
aws iam create-user
    │
    ▼
LocalStack IAM Endpoint (localhost:4566)
    │
    ├── Stores user metadata
    ├── Returns: UserName, UserId, ARN, CreateDate
    │
    ▼
User is now available for policy attachment, group membership, and key generation
```

### 3.2 — Role Creation & Trust Flow

```
Developer (CLI)
    │
    ▼
aws iam create-role --assume-role-policy-document <trust-policy.json>
    │
    ▼
LocalStack IAM Endpoint
    │
    ├── Validates JSON structure of trust policy
    ├── Stores role with associated trust relationship
    ├── Returns: RoleName, RoleId, ARN
    │
    ▼
Role is now assumable by the principal defined in the trust policy
    │
    ▼
aws iam attach-role-policy --role-name <name> --policy-arn <arn>
    │
    ▼
Permissions are now associated with the role
```

### 3.3 — Policy Lifecycle

```
Developer (CLI)
    │
    ▼
aws iam create-policy --policy-document <policy.json>
    │
    ├── LocalStack validates JSON structure
    ├── Returns: PolicyName, PolicyId, ARN, VersionId
    │
    ▼
aws iam attach-role-policy / attach-user-policy / attach-group-policy
    │
    ▼
Policy is now associated with the target identity
```

---

## 4. Integration with Other AWS Services

IAM is a **prerequisite** for almost every other AWS service. The table below maps how IAM connects to the services covered in this guide.

| Target Service | IAM Resource Required | Purpose |
|---|---|---|
| **Lambda** | Execution Role | Lambda assumes this role to access other services (DynamoDB, S3, SQS, CloudWatch Logs). |
| **API Gateway** | IAM Role / Authorizer | Controls which identities can invoke API endpoints. |
| **SQS** | Queue Policy / Role | Grants Lambda or SNS permission to send/receive messages. |
| **SNS** | Topic Policy / Role | Grants publish/subscribe permissions to other services or users. |
| **DynamoDB** | Role Policy | Grants read/write access to tables from Lambda or other services. |
| **S3** | Bucket Policy / Role | Grants object-level access (GetObject, PutObject) to services or users. |
| **Secrets Manager** | Role Policy | Grants `secretsmanager:GetSecretValue` to Lambda or applications. |
| **CloudWatch** | Role Policy | Grants `logs:CreateLogGroup`, `logs:PutLogEvents` to Lambda execution roles. |

### Dependency Chain

```
IAM (must exist first)
 ├── Lambda Execution Role ──► Lambda Function
 ├── API Gateway Role ──► API Gateway
 ├── Service Policies ──► SQS, SNS, DynamoDB, S3, Secrets Manager
 └── Logging Policies ──► CloudWatch Logs
```

> **Best Practice:** Always create IAM users, roles, and policies **before** provisioning the services that depend on them. This guide follows that order.

---



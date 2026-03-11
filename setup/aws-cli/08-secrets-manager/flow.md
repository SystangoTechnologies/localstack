# Secrets Manager — Service Flow & Architecture


---


## 1. Purpose of Secrets Manager


AWS Secrets Manager is a fully managed service for **storing, retrieving, rotating, and auditing** sensitive configuration values — credentials, API keys, tokens, certificates, and connection strings.


Its core responsibilities:


- **Secure storage** — Secrets are encrypted at rest using AWS KMS and in transit via TLS.
- **Centralized management** — One source of truth for all secrets across all services and environments.
- **Automatic rotation** — Rotate secrets on a schedule without application downtime.
- **Fine-grained access** — IAM policies control which identities can access which secrets.
- **Audit trail** — Every secret access is logged via CloudTrail.
- **Versioning** — Multiple versions of a secret coexist using staging labels.


### Why Secrets Manager Instead of Environment Variables


```
ENVIRONMENT VARIABLES                     SECRETS MANAGER
─────────────────────                     ────────────────


Stored in plaintext                       Encrypted at rest (AES-256)
 in Lambda config,                       via KMS
 ECS task def, etc.


Visible in console/API                    Not visible without explicit
 to anyone with describe                 secretsmanager:GetSecretValue
 permissions                             permission


No rotation support                       Automatic rotation with
 Change requires redeploy                Lambda rotation function
                                         Zero-downtime rotation


No audit trail                            Every access logged in
                                         CloudTrail


No versioning                             Staging labels: AWSCURRENT,
 One value, overwrite                    AWSPREVIOUS, AWSPENDING


Scattered across services                 Centralized — one place to
 Hard to find all secrets                find, manage, rotate all secrets
```


---


## 2. Secrets Manager Data Model — Deep Dive


### Secret Structure


```
┌──────────────────────────────────────────────────────────────────┐
│  SECRET                                                           │
│                                                                   │
│  Name:  prod/order-service/database                               │
│  ARN:   arn:aws:secretsmanager:us-east-1:000000000000:secret:     │
│         prod/order-service/database-AbCdEf                        │
│                                            └──── random suffix    │
│                                                  (auto-generated) │
│                                                                   │
│  Description: "Order service database credentials"                │
│  KMS Key: aws/secretsmanager (default) or custom CMK              │
│  Tags: { Environment: prod, Service: order-service }              │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  VERSION 1 (staging label: AWSPREVIOUS)                     │  │
│  │  SecretString: {"username":"admin","password":"OldPass123"}  │  │
│  │  VersionId: "v1-uuid"                                       │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  VERSION 2 (staging label: AWSCURRENT)  ◄── active version  │  │
│  │  SecretString: {"username":"admin","password":"NewPass456"}  │  │
│  │  VersionId: "v2-uuid"                                       │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │  VERSION 3 (staging label: AWSPENDING)  ◄── during rotation │  │
│  │  SecretString: {"username":"admin","password":"Rotating789"} │  │
│  │  VersionId: "v3-uuid"                                       │  │
│  └─────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```


### Secret Value Types


| Type | Field | Format | Use Case |
|---|---|---|---|
| **String** | `SecretString` | Plain text or JSON | Database credentials, API keys, config |
| **Binary** | `SecretBinary` | Base64-encoded binary | Certificates, keystores, encryption keys |


**Best practice:** Always use JSON in `SecretString` for structured secrets:


```json
{
 "username": "admin",
 "password": "S3cur3P@ss!",
 "host": "db.example.com",
 "port": "5432",
 "dbname": "orders"
}
```


This allows applications to parse individual fields instead of managing multiple separate secrets.


---


## 3. Secret Naming — Hierarchical Convention


```
{environment}/{service}/{secret-type}


Examples:
 local/order-service/database        ── DB credentials for order service
 local/order-service/api-key         ── Third-party API key
 local/payment-service/stripe        ── Stripe payment credentials
 local/shared/jwt-signing-key        ── Shared JWT key across services
 local/notification-service/smtp     ── Email server credentials


Benefits of hierarchical naming:
 ✓ IAM policies can use wildcards: "local/order-service/*"
 ✓ Easy to list secrets by service: prefix filtering
 ✓ Clear ownership and responsibility
 ✓ Environment separation (local/dev/staging/prod)
```


---


## 4. Version Staging Labels — Deep Dive


Secrets Manager uses staging labels to manage secret versions during rotation:


```
NORMAL STATE (no rotation in progress):
┌────────────────────────────────────┐
│  Version 1:  AWSCURRENT           │  ◄── GetSecretValue returns this
└────────────────────────────────────┘


AFTER MANUAL UPDATE (put-secret-value):
┌────────────────────────────────────┐
│  Version 1:  AWSPREVIOUS           │  ◄── Old value (still accessible)
├────────────────────────────────────┤
│  Version 2:  AWSCURRENT           │  ◄── GetSecretValue returns this
└────────────────────────────────────┘


DURING ROTATION (multi-step process):
┌────────────────────────────────────┐
│  Version 1:  AWSPREVIOUS           │
├────────────────────────────────────┤
│  Version 2:  AWSCURRENT           │  ◄── Still active during rotation
├────────────────────────────────────┤
│  Version 3:  AWSPENDING           │  ◄── New value being validated
└────────────────────────────────────┘


AFTER ROTATION COMPLETES:
┌────────────────────────────────────┐
│  Version 2:  AWSPREVIOUS           │  ◄── Rollback target
├────────────────────────────────────┤
│  Version 3:  AWSCURRENT           │  ◄── New active value
└────────────────────────────────────┘
```


### Accessing Specific Versions


```
GetSecretValue (no version specified)
 → Returns AWSCURRENT (most recent active version)


GetSecretValue (VersionStage = "AWSPREVIOUS")
 → Returns the previous version (for rollback or comparison)


GetSecretValue (VersionStage = "AWSPENDING")
 → Returns the version being rotated (for validation)


GetSecretValue (VersionId = "specific-uuid")
 → Returns that exact version regardless of staging label
```


---


## 5. Secret Rotation — Full Lifecycle


```
┌──────────────────────────────────────────────────────────────────┐
│                    ROTATION LIFECYCLE                              │
│                                                                   │
│  Step 1: CREATE SECRET                                            │
│  ├── Secrets Manager creates a new version with AWSPENDING label  │
│  ├── Rotation Lambda generates new credential value               │
│  └── New version is stored but NOT yet active                     │
│                                                                   │
│  Step 2: SET SECRET                                               │
│  ├── Rotation Lambda sets the new credential in the target system │
│  ├── e.g., ALTER USER admin SET PASSWORD = 'NewPass456'           │
│  └── Target system now accepts BOTH old and new credentials       │
│                                                                   │
│  Step 3: TEST SECRET                                              │
│  ├── Rotation Lambda tests the new credential                     │
│  ├── e.g., connect to database with new password                  │
│  └── If test fails → rotation stops, AWSCURRENT unchanged        │
│                                                                   │
│  Step 4: FINISH SECRET                                            │
│  ├── AWSPENDING label → AWSCURRENT                                │
│  ├── Old AWSCURRENT → AWSPREVIOUS                                 │
│  └── All GetSecretValue calls now return the new value            │
│                                                                   │
│  Total: Zero-downtime rotation                                    │
│  Applications using AWSCURRENT automatically get new credentials  │
└──────────────────────────────────────────────────────────────────┘
```


---


## 6. Secret Caching — Application Pattern


Calling `GetSecretValue` on every request is expensive and slow. Use caching:


```
Application Startup:
 ┌──────────────┐    GetSecretValue    ┌────────────────┐
 │  Application │ ──────────────────── │ Secrets Manager │
 │              │ ◄── secret value ─── │                │
 │              │                      └────────────────┘
 │  Cache:      │
 │  secret = {  │
 │    user: ... │
 │    pass: ... │
 │    ttl: 300s │
 │  }           │
 └──────────────┘


Subsequent Requests:
 Request → Check cache → Cache HIT → Use cached secret
                            │
                       Cache MISS (TTL expired)
                            │
                            ▼
                       GetSecretValue → Update cache


AWS provides official caching libraries:
 Python:  aws-secretsmanager-caching
 Java:    aws-secretsmanager-caching-java
 .NET:    aws-secretsmanager-caching-net
 Go:      aws-secretsmanager-caching-go


Recommended cache TTL: 300 seconds (5 minutes)
```


---


## 7. Secrets Manager vs SSM Parameter Store


| Feature | Secrets Manager | SSM Parameter Store |
|---|---|---|
| **Primary purpose** | Sensitive credentials | Configuration and secrets |
| **Encryption** | Always encrypted | Optional (SecureString) |
| **Rotation** | Built-in automatic rotation | No built-in rotation |
| **Versioning** | Staging labels (CURRENT, PREVIOUS, PENDING) | Simple version numbers |
| **Cross-account** | Resource-based policies | No cross-account sharing |
| **Pricing** | $0.40/secret/month + $0.05/10K API calls | Free tier (standard) |
| **Max size** | 64 KB | 8 KB (standard) / 64 KB (advanced) |
| **Best for** | DB passwords, API keys, OAuth tokens | Feature flags, config, endpoints |


**Rule of thumb:** If it's a credential that needs rotation → Secrets Manager. If it's configuration → SSM Parameter Store.


---


## 8. Secret Recovery and Deletion


```
DELETE SECRET:
 delete-secret → Secret enters "scheduled deletion" state
                  │
                  ├── Recovery window: 7–30 days (default 30)
                  │   During this time: restore-secret recovers it
                  │
                  └── After recovery window: permanently deleted
                      Cannot be recovered


FORCE DELETE (no recovery):
 delete-secret --force-delete-without-recovery
                  │
                  └── Immediately and permanently deleted
                      Use with extreme caution


RESTORE:
 restore-secret → Cancels scheduled deletion
                  Secret returns to active state
                  All versions and staging labels preserved
```


---


## 9. Secrets Manager in LocalStack


| Aspect | LocalStack Behavior |
|---|---|
| **Secret ARN Format** | `arn:aws:secretsmanager:us-east-1:000000000000:secret:{name}-{random}` |
| **SecretString** | Fully supported (JSON and plain text) |
| **SecretBinary** | Supported |
| **Versioning** | Staging labels (AWSCURRENT, AWSPREVIOUS) supported |
| **Rotation** | Rotation configuration is stored but automatic Lambda-based rotation may not execute |
| **Encryption (KMS)** | Metadata stored but actual encryption not enforced |
| **Resource Policies** | Stored but not enforced |
| **Tags** | Fully supported |
| **Delete with Recovery** | Supported (recovery window honored) |
| **Force Delete** | Supported |
| **Describe / List** | Fully supported with filtering |
| **Batch Get** | `batch-get-secret-value` supported |


> **Key Note:** LocalStack Secrets Manager is fully functional for storing and retrieving secrets. The secret values are stored in memory/disk within the LocalStack container. Applications using the AWS SDK can retrieve secrets from LocalStack exactly as they would from real AWS.


---


## 10. Request / Response Flow


### 10.1 — Application Retrieves a Secret


```
Lambda Function (or any application)
   │
   │  aws secretsmanager get-secret-value --secret-id local/order-service/database
   ▼
┌─────────────────────────────────────────────┐
│           Secrets Manager                    │
│                                              │
│  1. Authenticate caller (IAM)                │
│  2. Authorize action (policy check)          │
│  3. Locate secret by name or ARN             │
│  4. Find version with AWSCURRENT label       │
│  5. Decrypt SecretString using KMS           │
│  6. Return decrypted value                   │
│  7. Log access in CloudTrail                 │
└──────────────────┬──────────────────────────┘
                  │
                  ▼
Application receives:
{
 "SecretString": "{\"username\":\"admin\",\"password\":\"S3cur3P@ss!\"}",
 "VersionId": "v2-uuid",
 "VersionStages": ["AWSCURRENT"]
}
   │
   ▼
Application parses JSON → connects to database
```


### 10.2 — Secret Update Flow


```
Admin / CI Pipeline
   │
   │  aws secretsmanager put-secret-value --secret-id ... --secret-string '...'
   ▼
┌─────────────────────────────────────────────┐
│           Secrets Manager                    │
│                                              │
│  1. Create new version with new value        │
│  2. Move AWSCURRENT label to new version     │
│  3. Move AWSPREVIOUS label to old version    │
│  4. Log change in CloudTrail                 │
└─────────────────────────────────────────────┘
   │
   ▼
Next GetSecretValue call returns the new value automatically.
Applications with caching will pick it up after cache TTL expires.
```


---


## 11. Integration with Other AWS Services


| Service | Direction | How It Connects |
|---|---|---|
| **Lambda** | Lambda → Secrets Manager | Lambda retrieves secrets at runtime using AWS SDK (most common pattern). |
| **RDS / Aurora** | Secrets Manager → RDS | Automatic rotation rotates database passwords directly in RDS. |
| **ECS / Fargate** | ECS → Secrets Manager | Task definitions reference secrets as environment variable sources. |
| **CloudTrail** | Secrets Manager → CloudTrail | Every GetSecretValue, PutSecretValue logged for audit. |
| **KMS** | Secrets Manager → KMS | Secrets are encrypted/decrypted using KMS keys. |
| **CloudWatch** | Secrets Manager → CloudWatch | Rotation failure events published to CloudWatch. |


---




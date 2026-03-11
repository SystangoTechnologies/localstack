# Secrets Manager — AWS CLI Commands for LocalStack


## Step-by-Step Execution Guide


> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** Secrets Manager is fully independent.
---


## PART A — Create Secrets


---


### Step 1 — Create a Database Credentials Secret (JSON)


```bash
awslocal secretsmanager create-secret \
 --name local/order-service/database \
 --description "Order service database credentials for local development" \
 --secret-string '{
   "username": "order_admin",
   "password": "L0calD3v!Pass#2026",
   "host": "localhost",
   "port": "5432",
   "dbname": "orders_db",
   "engine": "postgres"
 }' \
 --tags '[
   {"Key": "Environment", "Value": "local"},
   {"Key": "Service", "Value": "order-service"},
   {"Key": "SecretType", "Value": "database"}
 ]'
```


**What this does:**
Creates a secret with a hierarchical name (`local/order-service/database`) and a JSON-formatted value containing all database connection parameters. The hierarchical naming convention enables IAM policies to grant access by service or environment using wildcards. Tags are attached at creation for immediate organization.


**Verification:**


```bash
awslocal secretsmanager describe-secret \
 --secret-id local/order-service/database
```


**Expected Output:**


```json
{
   "ARN": "arn:aws:secretsmanager:us-east-1:000000000000:secret:local/order-service/database-AbCdEf",
   "Name": "local/order-service/database",
   "Description": "Order service database credentials for local development",
   "VersionIdsToStages": {
       "v1-uuid": ["AWSCURRENT"]
   },
   "Tags": [
       {"Key": "Environment", "Value": "local"},
       {"Key": "Service", "Value": "order-service"},
       {"Key": "SecretType", "Value": "database"}
   ]
}
```


---


### Step 2 — Create an API Key Secret


```bash
awslocal secretsmanager create-secret \
 --name local/order-service/api-key \
 --description "External shipping API key" \
 --secret-string '{
   "apiKey": "sk_local_abc123def456ghi789jkl012",
   "apiSecret": "ss_local_mno345pqr678stu901vwx234",
   "baseUrl": "https://api.shipping-provider.local/v2",
   "environment": "sandbox"
 }' \
 --tags '[
   {"Key": "Environment", "Value": "local"},
   {"Key": "Service", "Value": "order-service"},
   {"Key": "SecretType", "Value": "api-key"}
 ]'
```


**What this does:**
Creates a secret for a third-party API integration. Storing the base URL alongside the key allows environment-specific configuration (sandbox vs production) without code changes.


**Verification:**


```bash
awslocal secretsmanager describe-secret \
 --secret-id local/order-service/api-key
```


---


### Step 3 — Create Payment Service Credentials


```bash
awslocal secretsmanager create-secret \
 --name local/payment-service/stripe \
 --description "Stripe API credentials for payment processing" \
 --secret-string '{
   "publishableKey": "pk_test_local_51O2jK2eZvKYlo2C0E0",
   "secretKey": "sk_test_local_4eC39HqLyjWDarjtT1",
   "webhookSecret": "whsec_local_test_abc123def456",
   "apiVersion": "2025-12-01"
 }' \
 --tags '[
   {"Key": "Environment", "Value": "local"},
   {"Key": "Service", "Value": "payment-service"},
   {"Key": "SecretType", "Value": "payment-gateway"}
 ]'
```


**What this does:**
Creates credentials for the Stripe payment gateway. Storing the publishable key, secret key, and webhook secret together ensures they are always in sync when rotated.


---


### Step 4 — Create a Shared JWT Signing Key (Plain String)


```bash
awslocal secretsmanager create-secret \
 --name local/shared/jwt-signing-key \
 --description "HMAC-SHA256 key for JWT token signing" \
 --secret-string '<string>' \
 --tags '[
   {"Key": "Environment", "Value": "local"},
   {"Key": "Service", "Value": "shared"},
   {"Key": "SecretType", "Value": "signing-key"}
 ]'
```


**What this does:**
Creates a secret with a plain string value (not JSON). This is appropriate for single-value secrets like signing keys, tokens, or certificates. Shared across multiple services via IAM policies.


---


### Step 5 — Create SMTP Email Credentials


```bash
awslocal secretsmanager create-secret \
 --name local/notification-service/smtp \
 --description "SMTP credentials for email notifications" \
 --secret-string '{
   "host": "smtp.localstack.local",
   "port": "587",
   "username": "notifications@localstack.local",
   "password": "Sm7p!L0cal#2026",
   "encryption": "TLS",
   "fromAddress": "no-reply@localstack.local"
 }' \
 --tags '[
   {"Key": "Environment", "Value": "local"},
   {"Key": "Service", "Value": "notification-service"},
   {"Key": "SecretType", "Value": "smtp"}
 ]'
```


**What this does:**
Creates SMTP credentials including the encryption type and sender address. All connection details in one secret.


---


## PART B — Retrieve Secrets


---


### Step 6 — Get the Current Secret Value


```bash
awslocal secretsmanager get-secret-value \
 --secret-id local/order-service/database
```


**What this does:**
Retrieves the current active value (AWSCURRENT) of the database secret. This is the most common operation — applications call this at startup or on cache miss to get credentials.


**Expected Output:**


```json
{
   "ARN": "arn:aws:secretsmanager:us-east-1:000000000000:secret:local/order-service/database-AbCdEf",
   "Name": "local/order-service/database",
   "VersionId": "v1-uuid",
   "SecretString": "{\"username\":\"order_admin\",\"password\":\"L0calD3v!Pass#2026\",\"host\":\"localhost\",\"port\":\"5432\",\"dbname\":\"orders_db\",\"engine\":\"postgres\"}",
   "VersionStages": ["AWSCURRENT"],
   "CreatedDate": "2026-02-10T00:00:00.000Z"
}
```


---


### Step 7 — Parse a Specific Field from the Secret


Use `jq` to extract individual fields from the JSON secret:


```bash
awslocal secretsmanager get-secret-value \
 --secret-id local/order-service/database \
 --query 'SecretString' \
 --output text
  | jq -r '.password'
```


**What this does:**
Retrieves only the `password` field from the secret. The `--query 'SecretString'` extracts the JSON string, and `jq -r '.password'` parses the specific field. This pattern is common in shell scripts and CI/CD pipelines.


**Expected Output:**


```
L0calD3v!Pass#2026
```


---


### Step 8 — Get a Secret by ARN


```bash
awslocal secretsmanager get-secret-value \
 --secret-id "$(awslocal secretsmanager describe-secret --secret-id local/payment-service/stripe  --query 'ARN' --output text)"
```


**What this does:**
Retrieves a secret using its ARN instead of its name. ARN-based access is used in IAM policies and cross-account scenarios. The inner command dynamically fetches the ARN.


---


### Step 9 — Batch Get Multiple Secrets


```bash
awslocal secretsmanager batch-get-secret-value \
 --secret-id-list \
   local/order-service/database \
   local/order-service/api-key \
   local/payment-service/stripe
```


**What this does:**
Retrieves multiple secrets in a single API call. Reduces latency and API calls compared to individual `get-secret-value` calls. Useful at application startup when loading multiple secrets.


**Expected Output:**


```json
{
   "SecretValues": [
       {"Name": "local/order-service/database", "SecretString": "...", "VersionId": "..."},
       {"Name": "local/order-service/api-key", "SecretString": "...", "VersionId": "..."},
       {"Name": "local/payment-service/stripe", "SecretString": "...", "VersionId": "..."}
   ],
   "Errors": []
}
```


---


## PART C — Version Management


---


### Step 10 — Update a Secret Value (Creates New Version)


```bash
awslocal secretsmanager put-secret-value \
 --secret-id local/order-service/database \
 --secret-string '{
   "username": "order_admin",
   "password": "R0tated!N3wPass#2026",
   "host": "localhost",
   "port": "5432",
   "dbname": "orders_db",
   "engine": "postgres"
 }'
```


**What this does:**
Creates a new version of the secret with an updated password. The new version automatically receives the `AWSCURRENT` label. The previous version moves to `AWSPREVIOUS`. All subsequent `get-secret-value` calls return the new password.


**Verification:**


```bash
awslocal secretsmanager describe-secret \
 --secret-id local/order-service/database
```


**Expected Output (partial — VersionIdsToStages):**


```json
{
   "VersionIdsToStages": {
       "v1-uuid": ["AWSPREVIOUS"],
       "v2-uuid": ["AWSCURRENT"]
   }
}
```


---


### Step 11 — Retrieve the Previous Version


```bash
awslocal secretsmanager get-secret-value \
 --secret-id local/order-service/database \
 --version-stage AWSPREVIOUS
```


**What this does:**
Retrieves the previous version of the secret (before the update in Step 10). This is essential for rollback scenarios — if the new credentials cause issues, the old ones are still accessible.


**Expected Output:**


```json
{
   "SecretString": "{\"username\":\"order_admin\",\"password\":\"L0calD3v!Pass#2026\",...}",
   "VersionStages": ["AWSPREVIOUS"]
}
```


**Verify that AWSCURRENT returns the new value:**


```bash
awslocal secretsmanager get-secret-value \
 --secret-id local/order-service/database \
 --version-stage AWSCURRENT
```


**Expected:** Returns the updated password `R0tated!N3wPass#2026`.


---


### Step 12 — Retrieve a Specific Version by VersionId


```bash
awslocal secretsmanager get-secret-value \
 --secret-id local/order-service/database \
 --version-id "{v1-uuid}"
```


**What this does:**
Retrieves a specific version regardless of its staging label. Replace `{v1-uuid}` with the actual VersionId from Step 10's describe output. Useful for auditing and comparing versions.


---


## PART D — Secret Metadata and Policies


---


### Step 13 — Update Secret Description


```bash
awslocal secretsmanager update-secret \
 --secret-id local/order-service/database \
 --description "Order service PostgreSQL credentials — rotated 2026-02-10"
```


**What this does:**
Updates the secret's description without changing the secret value. Metadata-only updates do not create new versions.


**Verification:**


```bash
awslocal secretsmanager describe-secret \
 --secret-id local/order-service/database \
 --query 'Description' \
 --output text
```


**Expected Output:**


```
Order service PostgreSQL credentials — rotated 2026-02-10
```


---


### Step 14 — Apply a Resource Policy


```bash
awslocal secretsmanager put-resource-policy \
 --secret-id local/order-service/database \
 --resource-policy '{
   "Version": "2012-10-17",
   "Statement": [
     {
       "Sid": "AllowLambdaAccess",
       "Effect": "Allow",
       "Principal": {
         "AWS": "arn:aws:iam::000000000000:role/lambda-execution-role"
       },
       "Action": "secretsmanager:GetSecretValue",
       "Resource": "*"
     }
   ]
 }'
```


**What this does:**
Attaches a resource-based policy to the secret. This explicitly grants the Lambda execution role permission to retrieve this secret. Resource policies are evaluated alongside IAM policies. In LocalStack, the policy is stored but not enforced.


**Verification:**


```bash
awslocal secretsmanager get-resource-policy \
 --secret-id local/order-service/database
```


**Expected Output:**


```json
{
   "ARN": "arn:aws:secretsmanager:us-east-1:000000000000:secret:local/order-service/database-AbCdEf",
   "Name": "local/order-service/database",
   "ResourcePolicy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"AllowLambdaAccess\",\"Effect\":\"Allow\",\"Principal\":{\"AWS\":\"arn:aws:iam::000000000000:role/lambda-execution-role\"},\"Action\":\"secretsmanager:GetSecretValue\",\"Resource\":\"*\"}]}"
}
```


---


### Step 15 — Add Additional Tags


```bash
awslocal secretsmanager tag-resource \
 --secret-id local/order-service/database \
 --tags '[
   {"Key": "RotationSchedule", "Value": "30-days"},
   {"Key": "Owner", "Value": "backend-team"}
 ]'
```


**What this does:**
Adds two more tags without removing existing ones. Tags are additive — new tags are merged with existing tags.


**Verification:**


```bash
awslocal secretsmanager describe-secret \
 --secret-id local/order-service/database \
 --query 'Tags'
```


**Expected Output (5 tags total):**


```json
[
   {"Key": "Environment", "Value": "local"},
   {"Key": "Service", "Value": "order-service"},
   {"Key": "SecretType", "Value": "database"},
   {"Key": "RotationSchedule", "Value": "30-days"},
   {"Key": "Owner", "Value": "backend-team"}
]
```


---


### Step 16 — Remove a Tag


```bash
awslocal secretsmanager untag-resource \
 --secret-id local/order-service/database \
 --tag-keys '["RotationSchedule"]'
```


**What this does:**
Removes only the `RotationSchedule` tag. Other tags are unaffected.


**Verification:**


```bash
awslocal secretsmanager describe-secret \
 --secret-id local/order-service/database \
 --query 'Tags[*].Key'
```


**Expected Output:** `["Environment", "Service", "SecretType", "Owner"]`


---


## PART E — List and Filter Secrets


---


### Step 17 — List All Secrets


```bash
awslocal secretsmanager list-secrets
```


**What this does:**
Returns metadata for all secrets in the account. Does NOT return secret values — only names, ARNs, descriptions, and tags.


**Expected Output:**


```json
{
   "SecretList": [
       {"Name": "local/notification-service/smtp", "ARN": "..."},
       {"Name": "local/order-service/api-key", "ARN": "..."},
       {"Name": "local/order-service/database", "ARN": "..."},
       {"Name": "local/payment-service/stripe", "ARN": "..."},
       {"Name": "local/shared/jwt-signing-key", "ARN": "..."}
   ]
}
```


---


### Step 18 — Filter Secrets by Name


```bash
awslocal secretsmanager list-secrets \
 --filters '[{"Key": "name", "Values": ["local/order-service"]}]'
```


**What this does:**
Filters secrets whose name contains `local/order-service`. Returns only the database and api-key secrets.


**Expected Output:**


```json
{
   "SecretList": [
       {"Name": "local/order-service/api-key", "ARN": "..."},
       {"Name": "local/order-service/database", "ARN": "..."}
   ]
}
```


---


### Step 19 — Filter Secrets by Tag


```bash
awslocal secretsmanager list-secrets \
 --filters '[{"Key": "tag-key", "Values": ["SecretType"]}, {"Key": "tag-value", "Values": ["database"]}]'
```


**What this does:**
Filters secrets tagged with `SecretType = database`. Returns only the database credentials secret.


---


## PART F — Delete and Restore


---


### Step 20 — Delete a Secret (with Recovery Window)


```bash
awslocal secretsmanager delete-secret \
 --secret-id local/notification-service/smtp \
 --recovery-window-in-days 7
```


**What this does:**
Schedules the SMTP secret for deletion in 7 days. During this window, the secret cannot be accessed via `get-secret-value`, but it can be restored. The minimum recovery window is 7 days, maximum is 30 days.


**Expected Output:**


```json
{
   "ARN": "arn:aws:secretsmanager:us-east-1:000000000000:secret:local/notification-service/smtp-...",
   "Name": "local/notification-service/smtp",
   "DeletionDate": "2026-02-17T00:00:00.000Z"
}
```


**Verification — Secret is not accessible:**


```bash
awslocal secretsmanager get-secret-value \
 --secret-id local/notification-service/smtp
```


**Expected:** Error — `InvalidRequestException` (secret is scheduled for deletion).


---


### Step 21 — Restore a Deleted Secret


```bash
awslocal secretsmanager restore-secret \
 --secret-id local/notification-service/smtp
```


**What this does:**
Cancels the scheduled deletion and restores the secret to active state. All versions and staging labels are preserved.


**Verification:**


```bash
awslocal secretsmanager get-secret-value \
 --secret-id local/notification-service/smtp
```


**Expected:** Returns the SMTP credentials successfully.


---


### Step 22 — Force Delete a Secret (No Recovery)


Create a temporary secret to demonstrate force delete:


```bash
awslocal secretsmanager create-secret \
 --name local/temp/disposable-secret \
 --secret-string '{"key": "temporary-value"}'
```


```bash
awslocal secretsmanager delete-secret \
 --secret-id local/temp/disposable-secret \
 --force-delete-without-recovery
```


**What this does:**
Immediately and permanently deletes the secret with no recovery window. Cannot be undone. Use only for test or disposable secrets.


**Verification:**


```bash
awslocal secretsmanager describe-secret \
 --secret-id local/temp/disposable-secret
```


**Expected:** Error — `ResourceNotFoundException`.


---


## PART G — Full Audit


---


### Step 23 — Complete Resource Audit


### 23a — List All Secrets


```bash
awslocal secretsmanager list-secrets
```


### 23b — Describe Each Secret (Versions and Tags)


```bash
awslocal secretsmanager describe-secret --secret-id local/order-service/database
```


```bash
awslocal secretsmanager describe-secret --secret-id local/order-service/api-key
```


```bash
awslocal secretsmanager describe-secret --secret-id local/payment-service/stripe
```


```bash
awslocal secretsmanager describe-secret --secret-id local/shared/jwt-signing-key
```


```bash
awslocal secretsmanager describe-secret --secret-id local/notification-service/smtp
```


### 23c — Check Resource Policy


```bash
awslocal secretsmanager get-resource-policy --secret-id local/order-service/database
```


### 23d — Verify All Secret Values Are Accessible


```bash
awslocal secretsmanager batch-get-secret-value \
 --secret-id-list \
   local/order-service/database \
   local/order-service/api-key \
   local/payment-service/stripe \
   local/shared/jwt-signing-key \
   local/notification-service/smtp
```


---


## Execution Summary


| Step | Part | Action | Resource / Operation |
|---|---|---|---|
| 1 | A | Create secret (JSON) | `local/order-service/database` |
| 2 | A | Create secret (JSON) | `local/order-service/api-key` |
| 3 | A | Create secret (JSON) | `local/payment-service/stripe` |
| 4 | A | Create secret (string) | `local/shared/jwt-signing-key` |
| 5 | A | Create secret (JSON) | `local/notification-service/smtp` |
| 6 | B | Get secret value | AWSCURRENT retrieval |
| 7 | B | Parse specific field | Extract password with `jq` |
| 8 | B | Get by ARN | ARN-based retrieval |
| 9 | B | Batch get | 3 secrets in one API call |
| 10 | C | Update secret value | New version (AWSCURRENT shifts) |
| 11 | C | Get previous version | AWSPREVIOUS retrieval |
| 12 | C | Get by VersionId | Specific version retrieval |
| 13 | D | Update description | Metadata-only update |
| 14 | D | Resource policy | Grant Lambda access |
| 15 | D | Add tags | Merge new tags |
| 16 | D | Remove tag | Untag single key |
| 17 | E | List all secrets | Full secret inventory |
| 18 | E | Filter by name | Prefix-based filtering |
| 19 | E | Filter by tag | Tag-based filtering |
| 20 | F | Delete (recovery) | 7-day recovery window |
| 21 | F | Restore | Cancel scheduled deletion |
| 22 | F | Force delete | Immediate permanent delete |
| 23 | G | Full audit | All secrets, versions, policies, values |


---

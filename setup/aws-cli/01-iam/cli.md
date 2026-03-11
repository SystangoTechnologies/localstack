# IAM — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running (`docker compose up` or `localstack start`)
> - AWS CLI v2 is installed and configured
> - All parameter values are defined in [`parameters.md`](./parameters.md)

---

## Step 1 — Create an IAM User

Creates the primary admin user for the LocalStack environment.

```bash
awslocal iam create-user \
  --user-name local-admin
```

**What this does:**
Registers a new IAM user named `local-admin` in the LocalStack IAM store. This user can later be assigned to groups and have policies attached.

**Verification:**

```bash
awslocal iam get-user \
  --user-name local-admin
```

**Expected Output:**

```json
{
    "User": {
        "Path": "/",
        "UserName": "local-admin",
        "UserId": "generated-unique-id",
        "Arn": "arn:aws:iam::000000000000:user/local-admin",
        "CreateDate": "2026-02-10T00:00:00Z"
    }
}
```

---

## Step 2 — Create Access Keys for the User

Generates programmatic access credentials for the user.

```bash
awslocal iam create-access-key \
  --user-name local-admin
```

**What this does:**
Produces an `AccessKeyId` and `SecretAccessKey` pair associated with `local-admin`. In LocalStack, these are stored but not enforced.

**Verification:**

```bash
awslocal iam list-access-keys \
  --user-name local-admin
```

**Expected Output:**

```json
{
    "AccessKeyMetadata": [
        {
            "UserName": "local-admin",
            "AccessKeyId": "LKIA...",
            "Status": "Active",
            "CreateDate": "2026-02-10T00:00:00Z"
        }
    ]
}
```

---

## Step 3 — Create an IAM Group

Creates a group to organize users with shared permissions.

```bash
awslocal iam create-group \
  --group-name developers
```

**What this does:**
Creates the `developers` group. Groups simplify permission management — attach a policy once to the group, and all members inherit it.

**Verification:**

```bash
awslocal iam get-group \
  --group-name developers
```

**Expected Output:**

```json
{
    "Group": {
        "Path": "/",
        "GroupName": "developers",
        "GroupId": "generated-unique-id",
        "Arn": "arn:aws:iam::000000000000:group/developers",
        "CreateDate": "2026-02-10T00:00:00Z"
    },
    "Users": []
}
```

---

## Step 4 — Add User to Group

Associates the user with the group.

```bash
awslocal iam add-user-to-group \
  --user-name local-admin \
  --group-name developers
```

**What this does:**
Makes `local-admin` a member of the `developers` group. The user now inherits any policies attached to this group.

**Verification:**

```bash
awslocal iam list-groups-for-user \
  --user-name local-admin
```

**Expected Output:**

```json
{
    "Groups": [
        {
            "Path": "/",
            "GroupName": "developers",
            "GroupId": "generated-unique-id",
            "Arn": "arn:aws:iam::000000000000:group/developers",
            "CreateDate": "2026-02-10T00:00:00Z"
        }
    ]
}
```

---

## Step 5 — Create the Lambda Trust Policy File

Write the trust policy JSON to disk. This policy allows the Lambda service to assume the role.

```bash
cat <<'EOF' > lambda-trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
```

**What this does:**
Creates the trust policy document on the local filesystem. This file is referenced when creating the IAM role in the next step.

**Verification:**

```bash
cat lambda-trust-policy.json
```

**Expected Output:**
The JSON trust policy document as written above.

---

## Step 6 — Create the Lambda Execution Role

Creates the role that Lambda functions will assume at runtime.

```bash
awslocal iam create-role \
  --role-name lambda-execution-role \
  --assume-role-policy-document file://lambda-trust-policy.json
```

**What this does:**
Registers `lambda-execution-role` with a trust relationship that permits `lambda.amazonaws.com` to assume it. This is the most critical IAM resource — every Lambda function in this guide will use this role.

**Verification:**

```bash
awslocal iam get-role \
  --role-name lambda-execution-role
```

**Expected Output:**

```json
{
    "Role": {
        "Path": "/",
        "RoleName": "lambda-execution-role",
        "RoleId": "generated-unique-id",
        "Arn": "arn:aws:iam::000000000000:role/lambda-execution-role",
        "CreateDate": "2026-02-10T00:00:00Z",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "lambda.amazonaws.com"
                    },
                    "Action": "sts:AssumeRole"
                }
            ]
        }
    }
}
```

---

## Step 7 — Attach Managed Policies to the Lambda Execution Role

Attach AWS managed policies that grant the role access to downstream services.

### 7a — DynamoDB Full Access

```bash
awslocal iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess
```

### 7b — S3 Full Access

```bash
awslocal iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
```

### 7c — SQS Full Access

```bash
awslocal iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSQSFullAccess
```

### 7d — SNS Full Access

```bash
awslocal iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSNSFullAccess
```

### 7e — CloudWatch Logs Full Access

```bash
awslocal iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess
```

### 7f — Secrets Manager Read/Write

```bash
awslocal iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/SecretsManagerReadWrite
```

**What this does:**
Each command attaches one AWS managed policy to `lambda-execution-role`. Together, they grant the role permissions across all six downstream services used in this guide.

**Verification:**

```bash
awslocal iam list-attached-role-policies \
  --role-name lambda-execution-role
```

**Expected Output:**

```json
{
    "AttachedPolicies": [
        { "PolicyName": "AmazonDynamoDBFullAccess",  "PolicyArn": "arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess" },
        { "PolicyName": "AmazonS3FullAccess",        "PolicyArn": "arn:aws:iam::aws:policy/AmazonS3FullAccess" },
        { "PolicyName": "AmazonSQSFullAccess",       "PolicyArn": "arn:aws:iam::aws:policy/AmazonSQSFullAccess" },
        { "PolicyName": "AmazonSNSFullAccess",       "PolicyArn": "arn:aws:iam::aws:policy/AmazonSNSFullAccess" },
        { "PolicyName": "CloudWatchLogsFullAccess",   "PolicyArn": "arn:aws:iam::aws:policy/CloudWatchLogsFullAccess" },
        { "PolicyName": "SecretsManagerReadWrite",    "PolicyArn": "arn:aws:iam::aws:policy/SecretsManagerReadWrite" }
    ]
}
```

---

## Step 8 — Create a Custom Scoped Policy

For production-grade setups, create a least-privilege policy instead of using full-access managed policies.

### 8a — Write the Policy Document

```bash
cat <<'EOF' > custom-lambda-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:Query",
        "dynamodb:Scan"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:000000000000:table/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::*",
        "arn:aws:s3:::*/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:us-east-1:000000000000:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "sns:Publish",
        "sns:Subscribe"
      ],
      "Resource": "arn:aws:sns:us-east-1:000000000000:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:us-east-1:000000000000:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:000000000000:secret:*"
    }
  ]
}
EOF
```

### 8b — Create the Policy in IAM

```bash
awslocal iam create-policy \
  --policy-name custom-lambda-policy \
  --policy-document file://custom-lambda-policy.json
```

**What this does:**
Registers a customer-managed policy with least-privilege permissions scoped to exactly the actions Lambda needs. This is the production-recommended approach over full-access managed policies.

**Verification:**

```bash
awslocal iam get-policy \
  --policy-arn arn:aws:iam::000000000000:policy/custom-lambda-policy
```

**Expected Output:**

```json
{
    "Policy": {
        "PolicyName": "custom-lambda-policy",
        "PolicyId": "generated-unique-id",
        "Arn": "arn:aws:iam::000000000000:policy/custom-lambda-policy",
        "Path": "/",
        "DefaultVersionId": "v1",
        "AttachmentCount": 0,
        "CreateDate": "2026-02-10T00:00:00Z",
        "UpdateDate": "2026-02-10T00:00:00Z"
    }
}
```

---

## Step 9 — Create the API Gateway Trust Policy and Role

### 9a — Write the Trust Policy

```bash
cat <<'EOF' > apigateway-trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "apigateway.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
```

### 9b — Create the Role

```bash
awslocal iam create-role \
  --role-name apigateway-invocation-role \
  --assume-role-policy-document file://apigateway-trust-policy.json
```

**What this does:**
Creates a role that API Gateway can assume to invoke backend services such as Lambda. This role will be referenced in the API Gateway service setup.

**Verification:**

```bash
awslocal iam get-role \
  --role-name apigateway-invocation-role
```

**Expected Output:**

```json
{
    "Role": {
        "Path": "/",
        "RoleName": "apigateway-invocation-role",
        "RoleId": "generated-unique-id",
        "Arn": "arn:aws:iam::000000000000:role/apigateway-invocation-role",
        "CreateDate": "2026-02-10T00:00:00Z",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "apigateway.amazonaws.com"
                    },
                    "Action": "sts:AssumeRole"
                }
            ]
        }
    }
}
```

---

## Step 10 — List All IAM Resources (Final Verification)

### 10a — List Users

```bash
awslocal iam list-users
```

### 10b — List Groups

```bash
awslocal iam list-groups
```

### 10c — List Roles

```bash
awslocal iam list-roles
```

### 10d — List Customer-Managed Policies

```bash
awslocal iam list-policies \
  --scope Local
```

**What this does:**
Provides a complete inventory of all IAM resources created in this session. Use these commands at any time to audit the current state of the LocalStack IAM store.

**Expected Output:**
Each command returns a JSON array listing the respective IAM resources with their names, IDs, and ARNs as created in Steps 1–9.

---

## Execution Summary

| Step | Action | Resource Created |
|---|---|---|
| 1 | Create User | `local-admin` |
| 2 | Create Access Key | Access key for `local-admin` |
| 3 | Create Group | `developers` |
| 4 | Add User to Group | `local-admin` → `developers` |
| 5 | Write Trust Policy File | `lambda-trust-policy.json` |
| 6 | Create Lambda Role | `lambda-execution-role` |
| 7 | Attach Managed Policies | 6 managed policies → `lambda-execution-role` |
| 8 | Create Custom Policy | `custom-lambda-policy` |
| 9 | Create API Gateway Role | `apigateway-invocation-role` |
| 10 | Final Verification | Audit all resources |

---
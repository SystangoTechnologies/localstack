# IAM — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` are defined here. If a value changes, update it in this file only.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region for all commands |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |
| `AWS_ACCESS_KEY_ID` | `test` | Dummy access key (LocalStack does not validate) |
| `AWS_SECRET_ACCESS_KEY` | `test` | Dummy secret key (LocalStack does not validate) |
| `OUTPUT_FORMAT` | `json` | Default CLI output format |

---

## 2. IAM Users

| Parameter | Value | Description |
|---|---|---|
| User Name | `local-admin` | Primary admin user for LocalStack |
| User ARN | `arn:aws:iam::000000000000:user/local-admin` | Fully qualified ARN |
| User Path | `/` | Default IAM path |

---

## 3. IAM Groups

| Parameter | Value | Description |
|---|---|---|
| Group Name | `developers` | Developer group for shared permissions |
| Group ARN | `arn:aws:iam::000000000000:group/developers` | Fully qualified ARN |

---

## 4. IAM Roles

| Role Name | Trust Principal | Purpose |
|---|---|---|
| `lambda-execution-role` | `lambda.amazonaws.com` | Lambda function execution |
| `apigateway-invocation-role` | `apigateway.amazonaws.com` | API Gateway to invoke backend services |

### Role ARNs

| Role | ARN |
|---|---|
| Lambda Execution Role | `arn:aws:iam::000000000000:role/lambda-execution-role` |
| API Gateway Role | `arn:aws:iam::000000000000:role/apigateway-invocation-role` |

---

## 5. IAM Policies

### AWS Managed Policies Used

| Policy Name | ARN | Attached To |
|---|---|---|
| `AmazonDynamoDBFullAccess` | `arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess` | `lambda-execution-role` |
| `AmazonS3FullAccess` | `arn:aws:iam::aws:policy/AmazonS3FullAccess` | `lambda-execution-role` |
| `AmazonSQSFullAccess` | `arn:aws:iam::aws:policy/AmazonSQSFullAccess` | `lambda-execution-role` |
| `AmazonSNSFullAccess` | `arn:aws:iam::aws:policy/AmazonSNSFullAccess` | `lambda-execution-role` |
| `CloudWatchLogsFullAccess` | `arn:aws:iam::aws:policy/CloudWatchLogsFullAccess` | `lambda-execution-role` |
| `SecretsManagerReadWrite` | `arn:aws:iam::aws:policy/SecretsManagerReadWrite` | `lambda-execution-role` |

### Custom Policies

| Policy Name | File | Description |
|---|---|---|
| `lambda-trust-policy` | `lambda-trust-policy.json` | Trust relationship allowing Lambda to assume the role |
| `apigateway-trust-policy` | `apigateway-trust-policy.json` | Trust relationship allowing API Gateway to assume the role |
| `custom-lambda-policy` | `custom-lambda-policy.json` | Scoped permissions for Lambda (DynamoDB, S3, SQS, SNS, Logs, Secrets Manager) |

### Custom Policy ARN

| Policy | ARN |
|---|---|
| `custom-lambda-policy` | `arn:aws:iam::000000000000:policy/custom-lambda-policy` |

---

## 6. Trust Policy Documents

### lambda-trust-policy.json

```json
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
```

### apigateway-trust-policy.json

```json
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
```

### custom-lambda-policy.json

```json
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
```

---

## 7. Quick Reference — All Resource Names

| Resource Type | Name |
|---|---|
| User | `local-admin` |
| Group | `developers` |
| Role (Lambda) | `lambda-execution-role` |
| Role (API GW) | `apigateway-invocation-role` |
| Custom Policy | `custom-lambda-policy` |

---

*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*
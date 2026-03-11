# Secrets Manager — Parameters Reference


## Single Source of Truth


All parameter values used in `cli.md` for Secrets Manager are defined here.


---


## 1. Environment Defaults


| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |


---


## 2. Secrets


### Secret 1 — Database Credentials


| Parameter | Value | Description |
|---|---|---|
| Secret Name | `local/order-service/database` | Hierarchical name (env/service/type) |
| Secret ARN | `arn:aws:secretsmanager:us-east-1:000000000000:secret:local/order-service/database-{random}` | Auto-generated with random suffix |
| Description | `Order service database credentials for local development` | Human-readable description |


#### Secret Value (JSON)


```json
{
 "username": "order_admin",
 "password": "L0calD3v!Pass#2026",
 "host": "localhost",
 "port": "5432",
 "dbname": "orders_db",
 "engine": "postgres"
}
```


#### Updated Secret Value (for versioning demo)


```json
{
 "username": "order_admin",
 "password": "R0tated!N3wPass#2026",
 "host": "localhost",
 "port": "5432",
 "dbname": "orders_db",
 "engine": "postgres"
}
```


---


### Secret 2 — Third-Party API Key


| Parameter | Value | Description |
|---|---|---|
| Secret Name | `local/order-service/api-key` | API key for third-party integration |
| Description | `External shipping API key` | Human-readable description |


#### Secret Value (JSON)


```json
{
 "apiKey": "sk_local_abc123def456ghi789jkl012",
 "apiSecret": "ss_local_mno345pqr678stu901vwx234",
 "baseUrl": "https://api.shipping-provider.local/v2",
 "environment": "sandbox"
}
```


---


### Secret 3 — Payment Service Credentials


| Parameter | Value | Description |
|---|---|---|
| Secret Name | `local/payment-service/stripe` | Stripe payment gateway credentials |
| Description | `Stripe API credentials for payment processing` | Human-readable description |


#### Secret Value (JSON)


```json
{
 "publishableKey": "pk_test_local_51O2jK2eZvKYlo2C0E0",
 "secretKey": "sk_test_local_4eC39HqLyjWDarjtT1",
 "webhookSecret": "whsec_local_test_abc123def456",
 "apiVersion": "2025-12-01"
}
```


---


### Secret 4 — Shared JWT Signing Key


| Parameter | Value | Description |
|---|---|---|
| Secret Name | `local/shared/jwt-signing-key` | JWT signing key shared across services |
| Description | `HMAC-SHA256 key for JWT token signing` | Human-readable description |


#### Secret Value (Plain String)


```
```


> This is a base64-encoded string, stored as `SecretString` (not `SecretBinary`).


---


### Secret 5 — SMTP Email Credentials


| Parameter | Value | Description |
|---|---|---|
| Secret Name | `local/notification-service/smtp` | Email server credentials |
| Description | `SMTP credentials for email notifications` | Human-readable description |


#### Secret Value (JSON)


```json
{
 "host": "smtp.localstack.local",
 "port": "587",
 "username": "notifications@localstack.local",
 "password": "Sm7p!L0cal#2026",
 "encryption": "TLS",
 "fromAddress": "no-reply@localstack.local"
}
```


---


## 3. Resource Policy


### Cross-Service Access Policy (applied to database secret)


```json
{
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
}
```


---


## 4. Tags


| Secret | Tag Key | Tag Value |
|---|---|---|
| `local/order-service/database` | `Environment` | `local` |
| `local/order-service/database` | `Service` | `order-service` |
| `local/order-service/database` | `SecretType` | `database` |
| `local/order-service/api-key` | `Environment` | `local` |
| `local/order-service/api-key` | `Service` | `order-service` |
| `local/order-service/api-key` | `SecretType` | `api-key` |
| `local/payment-service/stripe` | `Environment` | `local` |
| `local/payment-service/stripe` | `Service` | `payment-service` |
| `local/payment-service/stripe` | `SecretType` | `payment-gateway` |
| `local/shared/jwt-signing-key` | `Environment` | `local` |
| `local/shared/jwt-signing-key` | `Service` | `shared` |
| `local/shared/jwt-signing-key` | `SecretType` | `signing-key` |
| `local/notification-service/smtp` | `Environment` | `local` |
| `local/notification-service/smtp` | `Service` | `notification-service` |
| `local/notification-service/smtp` | `SecretType` | `smtp` |


---


## 5. Quick Reference — All Secrets Manager Resource Names


| Resource Type | Name |
|---|---|
| Secret (DB creds) | `local/order-service/database` |
| Secret (API key) | `local/order-service/api-key` |
| Secret (Payment) | `local/payment-service/stripe` |
| Secret (JWT) | `local/shared/jwt-signing-key` |
| Secret (SMTP) | `local/notification-service/smtp` |


---


*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*


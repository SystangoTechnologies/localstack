# S3 — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` for S3 are defined here.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |

---

## 2. Buckets

### Bucket 1 — app-uploads

| Parameter | Value | Description |
|---|---|---|
| Bucket Name | `app-uploads` | Primary upload bucket for application files |
| Bucket ARN | `arn:aws:s3:::app-uploads` | Fully qualified ARN |
| Versioning | Enabled | Keeps all object versions |
| Event Notifications | Enabled | Triggers SQS on object creation |

### Bucket 2 — app-assets

| Parameter | Value | Description |
|---|---|---|
| Bucket Name | `app-assets` | Static assets (images, CSS, JS) |
| Bucket ARN | `arn:aws:s3:::app-assets` | Fully qualified ARN |
| Versioning | Disabled | Static assets don't need versioning |
| CORS | Enabled | Browser access from `http://localhost:3000` |
| Static Hosting | Enabled | Serves index.html as website |

### Bucket 3 — app-logs

| Parameter | Value | Description |
|---|---|---|
| Bucket Name | `app-logs` | Application and access logs |
| Bucket ARN | `arn:aws:s3:::app-logs` | Fully qualified ARN |
| Versioning | Disabled | Logs are append-only |
| Lifecycle | Enabled | Auto-expire after 90 days |

---

## 3. Object Keys and Test Files

### app-uploads Bucket

| Object Key | Content Type | Description |
|---|---|---|
| `documents/report-2026.pdf` | `application/pdf` | Sample document upload |
| `images/product-photo.jpg` | `image/jpeg` | Sample image upload |
| `data/orders-export.json` | `application/json` | JSON data export |

### app-assets Bucket

| Object Key | Content Type | Description |
|---|---|---|
| `index.html` | `text/html` | Static website index page |
| `css/style.css` | `text/css` | Stylesheet |
| `images/logo.png` | `image/png` | Logo image |

### app-logs Bucket

| Object Key | Content Type | Description |
|---|---|---|
| `2026/02/10/access.log` | `text/plain` | Daily access log |
| `2026/02/10/error.log` | `text/plain` | Daily error log |

---

## 4. Test File Contents

### report-2026.pdf (simulated as text)

```
Annual Report 2026 - Order Processing System
Generated: 2026-02-10
Total Orders: 5,432
Revenue: $1,234,567.89
```

### orders-export.json

```json
{
  "exportDate": "2026-02-10",
  "totalRecords": 5,
  "orders": [
    {"orderId": "ORD-2026-001", "item": "Laptop Pro", "amount": 1299.99},
    {"orderId": "ORD-2026-002", "item": "Wireless Mouse", "amount": 49.99}
  ]
}
```

### index.html

```html
<!DOCTYPE html>
<html>
<head><title>LocalStack App</title></head>
<body>
  <h1>Welcome to LocalStack S3 Static Hosting</h1>
  <p>This page is served directly from S3.</p>
</body>
</html>
```

### css/style.css

```css
body { font-family: Arial, sans-serif; margin: 2rem; background: #f5f5f5; }
h1 { color: #333; }
```

### access.log

```
2026-02-10T10:00:00Z GET /users 200 12ms
2026-02-10T10:00:01Z POST /orders 201 45ms
2026-02-10T10:00:02Z GET /health 200 3ms
```

---

## 5. Bucket Policy

### app-uploads — Read Access Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowLambdaRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::000000000000:role/lambda-execution-role"
      },
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::app-uploads",
        "arn:aws:s3:::app-uploads/*"
      ]
    }
  ]
}
```

### app-assets — Public Read Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForStaticHosting",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::app-assets/*"
    }
  ]
}
```

---

## 6. CORS Configuration

### app-assets CORS

```json
{
  "CORSRules": [
    {
      "AllowedOrigins": ["http://localhost:3000", "http://localhost:5173"],
      "AllowedMethods": ["GET", "HEAD"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag", "Content-Length"],
      "MaxAgeSeconds": 3600
    }
  ]
}
```

---

## 7. Lifecycle Configuration

### app-logs Lifecycle

```json
{
  "Rules": [
    {
      "ID": "expire-old-logs",
      "Status": "Enabled",
      "Filter": {
        "Prefix": ""
      },
      "Expiration": {
        "Days": 90
      }
    }
  ]
}
```

---

## 8. Event Notification Configuration

### app-uploads — Notify SQS on Object Creation

```json
{
  "QueueConfigurations": [
    {
      "Id": "upload-notification",
      "QueueArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue",
      "Events": ["s3:ObjectCreated:*"]
    }
  ]
}
```

---

## 9. Static Website Hosting Configuration

### app-assets

| Parameter | Value |
|---|---|
| Index Document | `index.html` |
| Error Document | `error.html` |
| Website URL (LocalStack) | `http://app-assets.s3-website.localhost.localstack.cloud:4566` |

---

## 10. Presigned URL Parameters

| Parameter | Value | Description |
|---|---|---|
| Bucket | `app-uploads` | Target bucket |
| Key | `documents/report-2026.pdf` | Target object |
| Expiration | `3600` seconds (1 hour) | URL validity period |
| Operation (GET) | `get-object` | Download presigned URL |
| Operation (PUT) | `put-object` | Upload presigned URL |

---

## 11. Object Metadata

### Custom Metadata Headers

| Object | Metadata Key | Value |
|---|---|---|
| `documents/report-2026.pdf` | `x-amz-meta-author` | `system` |
| `documents/report-2026.pdf` | `x-amz-meta-department` | `finance` |
| `data/orders-export.json` | `x-amz-meta-record-count` | `5` |

---

## 12. Tags

### Bucket Tags

| Bucket | Tag Key | Tag Value |
|---|---|---|
| `app-uploads` | `Environment` | `local` |
| `app-uploads` | `Service` | `upload-service` |
| `app-assets` | `Environment` | `local` |
| `app-assets` | `Service` | `static-hosting` |
| `app-logs` | `Environment` | `local` |
| `app-logs` | `Service` | `logging` |

### Object Tags

| Object | Tag Key | Tag Value |
|---|---|---|
| `documents/report-2026.pdf` | `Classification` | `internal` |
| `data/orders-export.json` | `Classification` | `confidential` |

---

## 13. Quick Reference — All S3 Resource Names

| Resource Type | Name |
|---|---|
| Bucket | `app-uploads` |
| Bucket | `app-assets` |
| Bucket | `app-logs` |
| Object | `app-uploads/documents/report-2026.pdf` |
| Object | `app-uploads/images/product-photo.jpg` |
| Object | `app-uploads/data/orders-export.json` |
| Object | `app-assets/index.html` |
| Object | `app-assets/css/style.css` |
| Object | `app-logs/2026/02/10/access.log` |

---

*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*
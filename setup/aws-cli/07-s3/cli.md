# S3 — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** S3 is fully independent for all bucket and object operations. Step 21 (event notifications) references an SQS queue from the SQS section. All other steps are self-contained.

---

## PART A — Bucket Creation and Configuration

---

### Step 1 — Create the `app-uploads` Bucket

```bash
awslocal s3api create-bucket \
  --bucket app-uploads
```

**What this does:**
Creates a new S3 bucket named `app-uploads`. Bucket names are globally unique within the LocalStack instance. This bucket will store user-uploaded files with versioning enabled.

**Verification:**

```bash
awslocal s3api head-bucket \
  --bucket app-uploads
```

**Expected Output:** No output on success (HTTP 200). An error means the bucket doesn't exist.

---

### Step 2 — Create the `app-assets` and `app-logs` Buckets

```bash
awslocal s3api create-bucket \
  --bucket app-assets
```

```bash
awslocal s3api create-bucket \
  --bucket app-logs
```

**What this does:**
Creates two additional buckets: `app-assets` for static website content and `app-logs` for application logs.

**Verification:**

```bash
awslocal s3api list-buckets
```

**Expected Output:**

```json
{
    "Buckets": [
        {"Name": "app-assets",  "CreationDate": "2026-02-10T00:00:00.000Z"},
        {"Name": "app-logs",    "CreationDate": "2026-02-10T00:00:00.000Z"},
        {"Name": "app-uploads", "CreationDate": "2026-02-10T00:00:00.000Z"}
    ]
}
```

---

### Step 3 — Enable Versioning on `app-uploads`

```bash
awslocal s3api put-bucket-versioning \
  --bucket app-uploads \
  --versioning-configuration Status=Enabled
```

**What this does:**
Enables versioning on the `app-uploads` bucket. Every subsequent PUT to the same key creates a new version instead of overwriting. Deleted objects get a delete marker instead of being permanently removed.

**Verification:**

```bash
awslocal s3api get-bucket-versioning \
  --bucket app-uploads
```

**Expected Output:**

```json
{
    "Status": "Enabled"
}
```

---

### Step 4 — Tag All Buckets

```bash
awslocal s3api put-bucket-tagging \
  --bucket app-uploads \
  --tagging '{"TagSet": [
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "upload-service"}
  ]}'
```

```bash
awslocal s3api put-bucket-tagging \
  --bucket app-assets \
  --tagging '{"TagSet": [
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "static-hosting"}
  ]}'
```

```bash
awslocal s3api put-bucket-tagging \
  --bucket app-logs \
  --tagging '{"TagSet": [
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "logging"}
  ]}'
```

**What this does:**
Adds metadata tags to all three buckets for organization.

**Verification:**

```bash
awslocal s3api get-bucket-tagging \
  --bucket app-uploads
```

**Expected Output:**

```json
{
    "TagSet": [
        {"Key": "Environment", "Value": "local"},
        {"Key": "Service", "Value": "upload-service"}
    ]
}
```

---

## PART B — Upload Objects

---

### Step 5 — Create Test Files Locally

```bash
cat <<'EOF' > report-2026.pdf
Annual Report 2026 - Order Processing System
Generated: 2026-02-10
Total Orders: 5,432
Revenue: $1,234,567.89
EOF
```

```bash
cat <<'EOF' > orders-export.json
{
  "exportDate": "2026-02-10",
  "totalRecords": 5,
  "orders": [
    {"orderId": "ORD-2026-001", "item": "Laptop Pro", "amount": 1299.99},
    {"orderId": "ORD-2026-002", "item": "Wireless Mouse", "amount": 49.99}
  ]
}
EOF
```

```bash
cat <<'EOF' > index.html
<!DOCTYPE html>
<html>
<head><title>LocalStack App</title></head>
<body>
  <h1>Welcome to LocalStack S3 Static Hosting</h1>
  <p>This page is served directly from S3.</p>
</body>
</html>
EOF
```

```bash
cat <<'EOF' > style.css
body { font-family: Arial, sans-serif; margin: 2rem; background: #f5f5f5; }
h1 { color: #333; }
EOF
```

```bash
cat <<'EOF' > access.log
2026-02-10T10:00:00Z GET /users 200 12ms
2026-02-10T10:00:01Z POST /orders 201 45ms
2026-02-10T10:00:02Z GET /health 200 3ms
EOF
```

**What this does:**
Creates local test files that will be uploaded to S3 in subsequent steps.

---

### Step 6 — Upload Objects to `app-uploads` (with Metadata)

```bash
awslocal s3api put-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf \
  --body report-2026.pdf \
  --content-type application/pdf \
  --metadata '{"author": "system", "department": "finance"}'
```

**What this does:**
Uploads the report file with explicit content type and custom metadata. Custom metadata is stored as `x-amz-meta-author` and `x-amz-meta-department` headers. Since versioning is enabled, this creates version 1 of the object.

**Expected Output:**

```json
{
    "ETag": "\"d41d8cd98f00b204e9800998ecf8427e\"",
    "VersionId": "version-id-1"
}
```

> **Save** the `VersionId` — it's used in versioning operations later.

```bash
awslocal s3api put-object \
  --bucket app-uploads \
  --key data/orders-export.json \
  --body orders-export.json \
  --content-type application/json \
  --metadata '{"record-count": "5"}'
```

**Verification:**

```bash
awslocal s3api list-objects-v2 \
  --bucket app-uploads
```

**Expected Output:**

```json
{
    "Contents": [
        {"Key": "data/orders-export.json", "Size": ..., "LastModified": "..."},
        {"Key": "documents/report-2026.pdf", "Size": ..., "LastModified": "..."}
    ],
    "KeyCount": 2
}
```

---

### Step 7 — Upload Objects to `app-assets`

```bash
awslocal s3api put-object \
  --bucket app-assets \
  --key index.html \
  --body index.html \
  --content-type text/html
```

```bash
awslocal s3api put-object \
  --bucket app-assets \
  --key css/style.css \
  --body style.css \
  --content-type text/css
```

**What this does:**
Uploads static website files with correct content types. Content-Type is critical for browsers to render files correctly.

---

### Step 8 — Upload Objects to `app-logs`

```bash
awslocal s3api put-object \
  --bucket app-logs \
  --key 2026/02/10/access.log \
  --body access.log \
  --content-type text/plain
```

**What this does:**
Uploads log files using a date-partitioned key pattern (`YYYY/MM/DD/`). This pattern enables efficient prefix-based listing and lifecycle rule targeting.

---

### Step 9 — Tag Objects

```bash
awslocal s3api put-object-tagging \
  --bucket app-uploads \
  --key documents/report-2026.pdf \
  --tagging '{"TagSet": [
    {"Key": "Classification", "Value": "internal"}
  ]}'
```

```bash
awslocal s3api put-object-tagging \
  --bucket app-uploads \
  --key data/orders-export.json \
  --tagging '{"TagSet": [
    {"Key": "Classification", "Value": "confidential"}
  ]}'
```

**What this does:**
Adds classification tags to objects. Object tags can be used by lifecycle rules, access policies, and analytics.

**Verification:**

```bash
awslocal s3api get-object-tagging \
  --bucket app-uploads \
  --key documents/report-2026.pdf
```

**Expected Output:**

```json
{
    "TagSet": [
        {"Key": "Classification", "Value": "internal"}
    ]
}
```

---

## PART C — Read Operations

---

### Step 10 — Download an Object

```bash
awslocal s3api get-object \
  --bucket app-uploads \
  --key data/orders-export.json \
  /tmp/downloaded-export.json
```

**What this does:**
Downloads the object to a local file. The response includes metadata about the object.

**Expected Output:**

```json
{
    "ContentType": "application/json",
    "ContentLength": ...,
    "ETag": "\"...\"",
    "LastModified": "2026-02-10T00:00:00.000Z",
    "Metadata": {
        "record-count": "5"
    },
    "VersionId": "..."
}
```

**Verify downloaded content:**

```bash
cat /tmp/downloaded-export.json
```

---

### Step 11 — Get Object Metadata Only (HEAD)

```bash
awslocal s3api head-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf
```

**What this does:**
Retrieves metadata without downloading the object body. Useful for checking existence, size, content type, and custom metadata without transferring data.

**Expected Output:**

```json
{
    "ContentType": "application/pdf",
    "ContentLength": ...,
    "ETag": "\"...\"",
    "LastModified": "...",
    "Metadata": {
        "author": "system",
        "department": "finance"
    },
    "VersionId": "..."
}
```

---

### Step 12 — List Objects with Prefix

```bash
awslocal s3api list-objects-v2 \
  --bucket app-uploads \
  --prefix documents/
```

**What this does:**
Lists only objects whose keys start with `documents/`. This is how "folder browsing" works in S3 — it's prefix filtering, not directory traversal.

**Expected Output:**

```json
{
    "Contents": [
        {"Key": "documents/report-2026.pdf", "Size": ..., "LastModified": "..."}
    ],
    "KeyCount": 1,
    "Prefix": "documents/"
}
```

---

### Step 13 — List Objects with Delimiter (Simulate Folders)

```bash
awslocal s3api list-objects-v2 \
  --bucket app-uploads \
  --delimiter "/"
```

**What this does:**
Lists "top-level folders" by using `/` as a delimiter. Objects with `/` in their key are grouped into `CommonPrefixes` instead of being listed individually.

**Expected Output:**

```json
{
    "CommonPrefixes": [
        {"Prefix": "data/"},
        {"Prefix": "documents/"}
    ],
    "KeyCount": 0
}
```

---

## PART D — Versioning Operations

---

### Step 14 — Upload a New Version (Overwrite)

```bash
cat <<'EOF' > report-2026-v2.pdf
Annual Report 2026 - Order Processing System (REVISED)
Generated: 2026-02-10
Total Orders: 5,567
Revenue: $1,298,432.10
Note: Figures updated after Q4 reconciliation.
EOF
```

```bash
awslocal s3api put-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf \
  --body report-2026-v2.pdf \
  --content-type application/pdf \
  --metadata '{"author": "system", "department": "finance", "revision": "2"}'
```

**What this does:**
Uploads a new version of the same key. Since versioning is enabled, the old version is preserved. GET without a version ID returns this latest version.

---

### Step 15 — List All Object Versions

```bash
awslocal s3api list-object-versions \
  --bucket app-uploads \
  --prefix documents/report-2026.pdf
```

**What this does:**
Shows all versions of the object. The version marked `IsLatest: true` is returned by default GET requests.

**Expected Output:**

```json
{
    "Versions": [
        {
            "Key": "documents/report-2026.pdf",
            "VersionId": "version-id-2",
            "IsLatest": true,
            "LastModified": "...",
            "Size": ...
        },
        {
            "Key": "documents/report-2026.pdf",
            "VersionId": "version-id-1",
            "IsLatest": false,
            "LastModified": "...",
            "Size": ...
        }
    ]
}
```

---

### Step 16 — Download a Specific Version

```bash
awslocal s3api get-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf \
  --version-id "{version-id-1}" \
  /tmp/report-v1.pdf
```

**What this does:**
Downloads the original version (v1) of the report, not the latest. Replace `{version-id-1}` with the actual VersionId from Step 15.

**Verification:**

```bash
cat /tmp/report-v1.pdf
```

**Expected:** Original content without "REVISED" note.

---

### Step 17 — Delete an Object (Creates Delete Marker)

```bash
awslocal s3api delete-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf
```

**What this does:**
In a versioned bucket, DELETE does **not** permanently remove the object. Instead, it creates a "delete marker" — a special version that makes the object appear deleted. All previous versions still exist.

**Verification — Object appears deleted:**

```bash
awslocal s3api get-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf \
  /tmp/test.pdf
```

**Expected:** Error — `NoSuchKey` (the object appears deleted).

**Verification — Versions still exist:**

```bash
awslocal s3api list-object-versions \
  --bucket app-uploads \
  --prefix documents/report-2026.pdf
```

**Expected:** Shows both versions PLUS a `DeleteMarkers` entry.

---

### Step 18 — Restore a Deleted Object (Remove Delete Marker)

```bash
awslocal s3api delete-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf \
  --version-id "{delete-marker-version-id}"
```

**What this does:**
Removes the delete marker, which "undeletes" the object. The latest actual version becomes the current version again. Replace `{delete-marker-version-id}` with the VersionId of the delete marker from Step 17.

**Verification:**

```bash
awslocal s3api head-object \
  --bucket app-uploads \
  --key documents/report-2026.pdf
```

**Expected:** Returns metadata successfully — the object is restored.

---

## PART E — Bucket Policies and CORS

---

### Step 19 — Apply a Bucket Policy

```bash
awslocal s3api put-bucket-policy \
  --bucket app-assets \
  --policy '{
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
  }'
```

**What this does:**
Applies a public read policy to the `app-assets` bucket. This allows anyone to GET objects — required for static website hosting. In LocalStack, the policy is stored but not enforced.

**Verification:**

```bash
awslocal s3api get-bucket-policy \
  --bucket app-assets
```

**Expected Output:**

```json
{
    "Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"PublicReadForStaticHosting\",\"Effect\":\"Allow\",\"Principal\":\"*\",\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::app-assets/*\"}]}"
}
```

---

### Step 20 — Configure CORS on `app-assets`

```bash
awslocal s3api put-bucket-cors \
  --bucket app-assets \
  --cors-configuration '{
    "CORSRules": [
      {
        "AllowedOrigins": ["http://localhost:3000", "http://localhost:5173"],
        "AllowedMethods": ["GET", "HEAD"],
        "AllowedHeaders": ["*"],
        "ExposeHeaders": ["ETag", "Content-Length"],
        "MaxAgeSeconds": 3600
      }
    ]
  }'
```

**What this does:**
Enables CORS for browser access from local development servers (React on port 3000, Vite on port 5173). Without CORS, browser JavaScript cannot fetch S3 objects directly.

**Verification:**

```bash
awslocal s3api get-bucket-cors \
  --bucket app-assets
```

**Expected Output:**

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

## PART F — Event Notifications, Lifecycle, and Static Hosting

---

### Step 21 — Configure Event Notifications on `app-uploads`

```bash
awslocal s3api put-bucket-notification-configuration \
  --bucket app-uploads \
  --notification-configuration '{
    "QueueConfigurations": [
      {
        "Id": "upload-notification",
        "QueueArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue",
        "Events": ["s3:ObjectCreated:*"]
      }
    ]
  }'
```

**What this does:**
Configures `app-uploads` to send a notification to the SQS queue whenever any object is created (PUT, POST, COPY, multipart complete). In LocalStack, this is functional — uploading an object will actually place a message in the SQS queue.

**Verification:**

```bash
awslocal s3api get-bucket-notification-configuration \
  --bucket app-uploads
```

**Test — Upload an object and check SQS:**

```bash
echo "test notification" | awslocal s3api put-object \
  --bucket app-uploads \
  --key test/notification-test.txt \
  --body /dev/stdin
```

```bash
awslocal sqs receive-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --max-number-of-messages 1 \
  --wait-time-seconds 5
```

**Expected:** SQS message containing S3 event details (bucket name, object key, event type).

---

### Step 22 — Configure Lifecycle Policy on `app-logs`

```bash
awslocal s3api put-bucket-lifecycle-configuration \
  --bucket app-logs \
  --lifecycle-configuration '{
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
  }'
```

**What this does:**
Configures automatic deletion of all objects in `app-logs` after 90 days. In LocalStack, the rule is stored but automatic expiration may not execute.

**Verification:**

```bash
awslocal s3api get-bucket-lifecycle-configuration \
  --bucket app-logs
```

**Expected Output:**

```json
{
    "Rules": [
        {
            "ID": "expire-old-logs",
            "Status": "Enabled",
            "Filter": {"Prefix": ""},
            "Expiration": {"Days": 90}
        }
    ]
}
```

---

### Step 23 — Enable Static Website Hosting on `app-assets`

```bash
awslocal s3api put-bucket-website \
  --bucket app-assets \
  --website-configuration '{
    "IndexDocument": {"Suffix": "index.html"},
    "ErrorDocument": {"Key": "error.html"}
  }'
```

**What this does:**
Configures `app-assets` as a static website. Requests to the website endpoint serve `index.html` by default and `error.html` for 404s.

**Verification:**

```bash
awslocal s3api get-bucket-website \
  --bucket app-assets
```

**Test — Access the website:**

```bash
curl -s http://app-assets.s3-website.localhost.localstack.cloud:4566/
```

**Expected Output:** The HTML content of `index.html`.

---

## PART G — Presigned URLs

---

### Step 24 — Generate a Presigned Download URL

```bash
awslocal s3 presign \
  s3://app-uploads/data/orders-export.json \
  --expires-in 3600
```

**What this does:**
Generates a time-limited URL that allows anyone to download the object without AWS credentials. The URL expires after 3600 seconds (1 hour).

**Expected Output:**

```
http://localhost:4566/app-uploads/data/orders-export.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-Expires=3600&X-Amz-Signature=...
```

**Test — Download using the presigned URL:**

```bash
curl -s "$(awslocal s3 presign s3://app-uploads/data/orders-export.json --expires-in 3600 )"
```

**Expected:** The JSON content of the orders export file.

---

## PART H — Copy and Batch Operations

---

### Step 25 — Copy an Object Within S3

```bash
awslocal s3api copy-object \
  --bucket app-uploads \
  --key backups/orders-export-backup.json \
  --copy-source app-uploads/data/orders-export.json
```

**What this does:**
Creates a server-side copy of the object under a new key. The data never leaves S3 — no download/upload needed. Useful for backups, reorganization, and renaming (copy + delete original).

**Verification:**

```bash
awslocal s3api head-object \
  --bucket app-uploads \
  --key backups/orders-export-backup.json
```

---

### Step 26 — Batch Delete Objects

```bash
awslocal s3api delete-objects \
  --bucket app-uploads \
  --delete '{
    "Objects": [
      {"Key": "test/notification-test.txt"},
      {"Key": "backups/orders-export-backup.json"}
    ],
    "Quiet": false
  }'
```

**What this does:**
Deletes multiple objects in a single API call (up to 1,000 per request). `Quiet: false` returns details for every deleted object. In the versioned `app-uploads` bucket, this creates delete markers.

**Expected Output:**

```json
{
    "Deleted": [
        {"Key": "test/notification-test.txt"},
        {"Key": "backups/orders-export-backup.json"}
    ]
}
```

---

### Step 27 — Sync a Local Directory to S3 (High-Level Command)

```bash
mkdir -p /tmp/local-assets
echo "<html><body><h1>404</h1></body></html>" > /tmp/local-assets/error.html
echo "console.log('app loaded');" > /tmp/local-assets/app.js

awslocal s3 sync /tmp/local-assets/ s3://app-assets/
```

**What this does:**
Uploads all files from the local directory to the S3 bucket. `s3 sync` only uploads new or modified files — it's idempotent. This is the `awslocal s3` high-level command (not `s3api`).

**Verification:**

```bash
awslocal s3api list-objects-v2 \
  --bucket app-assets
```

**Expected:** Shows `index.html`, `css/style.css`, `error.html`, and `app.js`.

---

## PART I — Full Audit

---

### Step 28 — Complete Resource Audit

### 28a — List All Buckets

```bash
awslocal s3api list-buckets
```

### 28b — List Objects in Each Bucket

```bash
awslocal s3api list-objects-v2 --bucket app-uploads
```

```bash
awslocal s3api list-objects-v2 --bucket app-assets
```

```bash
awslocal s3api list-objects-v2 --bucket app-logs
```

### 28c — Check Versioning Status

```bash
awslocal s3api get-bucket-versioning --bucket app-uploads
```

### 28d — Check Lifecycle Rules

```bash
awslocal s3api get-bucket-lifecycle-configuration --bucket app-logs
```

### 28e — Check CORS

```bash
awslocal s3api get-bucket-cors --bucket app-assets
```

### 28f — Check Website Configuration

```bash
awslocal s3api get-bucket-website --bucket app-assets
```

### 28g — Check Event Notifications

```bash
awslocal s3api get-bucket-notification-configuration --bucket app-uploads
```

---

## Execution Summary

| Step | Part | Action | Resource / Operation |
|---|---|---|---|
| 1 | A | Create bucket | `app-uploads` |
| 2 | A | Create buckets | `app-assets`, `app-logs` |
| 3 | A | Enable versioning | `app-uploads` |
| 4 | A | Tag buckets | All 3 buckets |
| 5 | B | Create test files | Local files for upload |
| 6 | B | Upload with metadata | `documents/report-2026.pdf`, `data/orders-export.json` |
| 7 | B | Upload static assets | `index.html`, `css/style.css` |
| 8 | B | Upload logs | `2026/02/10/access.log` |
| 9 | B | Tag objects | Classification tags |
| 10 | C | Download object | GET to local file |
| 11 | C | Head object | Metadata only |
| 12 | C | List with prefix | Prefix filtering |
| 13 | C | List with delimiter | Simulate folders |
| 14 | D | Upload new version | Overwrite in versioned bucket |
| 15 | D | List versions | All object versions |
| 16 | D | Get specific version | Download old version |
| 17 | D | Delete (versioned) | Creates delete marker |
| 18 | D | Restore deleted | Remove delete marker |
| 19 | E | Bucket policy | Public read on `app-assets` |
| 20 | E | CORS | Browser access config |
| 21 | F | Event notifications | S3 → SQS on object create |
| 22 | F | Lifecycle policy | 90-day expiration on `app-logs` |
| 23 | F | Static hosting | `app-assets` as website |
| 24 | G | Presigned URL | Time-limited download URL |
| 25 | H | Copy object | Server-side copy |
| 26 | H | Batch delete | Multi-object delete |
| 27 | H | Sync directory | Local → S3 sync |
| 28 | I | Full audit | All buckets, configs, objects |

---
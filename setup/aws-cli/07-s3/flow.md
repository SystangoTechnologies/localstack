# S3 — Simple Storage Service — Service Flow & Architecture

---

## 1. Purpose of S3

Amazon Simple Storage Service (S3) is a fully managed **object storage service** that provides unlimited, durable storage for any type of data.

Its core responsibilities:

- **Object storage** — Store and retrieve any amount of data (files, images, backups, logs, datasets) as objects in buckets.
- **Durability** — 99.999999999% (11 nines) durability. Data is replicated across a minimum of 3 availability zones.
- **Scalability** — No capacity planning. S3 scales automatically from bytes to petabytes.
- **Access control** — Fine-grained permissions via bucket policies, ACLs, and IAM integration.
- **Event-driven** — Trigger Lambda, SQS, or SNS when objects are created, modified, or deleted.

### S3 vs Traditional File Storage

```
Traditional File System                   S3 Object Storage
────────────────────────                  ────────────────────

Hierarchical directories                  Flat namespace (simulated folders)
  /home/user/docs/file.txt                  s3://bucket/docs/file.txt
                                            ("docs/" is a key prefix, not a real folder)

Fixed disk size                           Unlimited storage
  "We need a bigger drive"                  No capacity limits

File locking, in-place edits              Immutable objects (overwrite = new version)
  Open → Edit → Save                       PUT replaces entire object

Local or network access                   HTTP/HTTPS access (REST API)
  mount /dev/sda1                           GET https://bucket.s3.amazonaws.com/key

No built-in replication                   Automatic 3-AZ replication
```

---

## 2. S3 Data Model — Deep Dive

### Buckets, Objects, and Keys

```
┌─────────────────────────────────────────────────────────────┐
│  S3 NAMESPACE                                                │
│                                                              │
│  ┌────────────────────────────────────┐                     │
│  │  Bucket: my-app-uploads            │                     │
│  │  (globally unique name)            │                     │
│  │                                    │                     │
│  │  ┌──────────────────────────────┐  │                     │
│  │  │  Object                      │  │                     │
│  │  │  Key:  images/logo.png       │  │  ◄── Full path     │
│  │  │  Body: <binary data>         │  │  ◄── File content  │
│  │  │  Size: 45,230 bytes          │  │                     │
│  │  │  Metadata:                   │  │                     │
│  │  │    Content-Type: image/png   │  │  ◄── System meta   │
│  │  │    x-amz-meta-author: alice  │  │  ◄── Custom meta   │
│  │  │  ETag: "d41d8cd98f..."       │  │  ◄── Content hash  │
│  │  │  LastModified: 2026-02-10    │  │                     │
│  │  └──────────────────────────────┘  │                     │
│  │                                    │                     │
│  │  images/logo.png                   │                     │
│  │  images/banner.jpg                 │                     │
│  │  documents/report.pdf              │                     │
│  │  data/export-2026.csv              │                     │
│  │  config.json                       │                     │
│  └────────────────────────────────────┘                     │
│                                                              │
│  RULES:                                                      │
│  • Bucket names are globally unique across ALL AWS accounts  │
│  • Object keys can be up to 1,024 bytes                      │
│  • Object size: 0 bytes to 5 TB                              │
│  • Folders don't exist — "/" in keys simulates hierarchy      │
│  • Bucket limit: 100 per account (soft limit)                │
│  • Object limit: Unlimited per bucket                        │
└─────────────────────────────────────────────────────────────┘
```

### The "Folder" Illusion

```
S3 console shows:                     S3 actually stores:
                                      
📁 images/                            Key: "images/logo.png"
  📄 logo.png                         Key: "images/banner.jpg"
  📄 banner.jpg                       Key: "documents/report.pdf"
📁 documents/                         Key: "config.json"
  📄 report.pdf                       
📄 config.json                        There are NO folders.
                                      "/" is just a character in the key.
                                      Listing with prefix "images/" shows
                                      objects whose key starts with "images/"
```

---

## 3. Object Operations — The Complete Lifecycle

```
┌────────────────────────────────────────────────────────────────┐
│                    S3 OBJECT LIFECYCLE                           │
│                                                                  │
│  CREATE                                                          │
│  ├── PUT Object         (single upload, up to 5 GB)              │
│  ├── Multipart Upload   (for objects > 100 MB, up to 5 TB)      │
│  └── COPY Object        (server-side copy between keys/buckets)  │
│                                                                  │
│  READ                                                            │
│  ├── GET Object         (download full object)                   │
│  ├── GET Object (Range) (download partial object — byte range)   │
│  ├── HEAD Object        (metadata only, no body)                 │
│  └── List Objects        (list keys with prefix/delimiter)       │
│                                                                  │
│  UPDATE                                                          │
│  └── PUT Object         (full overwrite — no partial updates)    │
│      S3 is immutable: "update" = replace entire object           │
│                                                                  │
│  DELETE                                                          │
│  ├── DELETE Object      (permanent if unversioned)               │
│  ├── DELETE Object      (adds delete marker if versioned)        │
│  └── Delete Objects     (batch delete up to 1,000 keys)          │
│                                                                  │
│  METADATA                                                        │
│  ├── System metadata    (Content-Type, Content-Length, ETag)     │
│  ├── User metadata      (x-amz-meta-* headers)                  │
│  └── Tags              (key-value pairs for lifecycle/billing)   │
└────────────────────────────────────────────────────────────────┘
```

---

## 4. Versioning

Versioning keeps every version of every object in the bucket.

```
WITHOUT VERSIONING:                    WITH VERSIONING:

PUT config.json (v1)                   PUT config.json → VersionId: "aaa"
PUT config.json (v2)                   PUT config.json → VersionId: "bbb"
                                       PUT config.json → VersionId: "ccc"
Only v2 exists.                        
v1 is permanently gone.                All 3 versions exist.
                                       GET config.json → returns "ccc" (latest)
                                       GET config.json?versionId=aaa → returns v1

DELETE config.json                     DELETE config.json
Object is gone.                        → Adds "delete marker" (latest = marker)
                                       → Object appears deleted
                                       → But all versions still exist
                                       → Remove delete marker to "undelete"
```

### Versioning States

```
Bucket states:
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Unversioned │ ───► │  Enabled     │ ───► │  Suspended   │
│  (default)   │      │              │      │              │
└──────────────┘      └──────────────┘      └──────────────┘
                      Cannot go back         New objects get
                      to unversioned         null version ID
                                             Old versions preserved
```

---

## 5. Storage Classes

| Storage Class | Access Pattern | Durability | Availability | Use Case |
|---|---|---|---|---|
| `STANDARD` | Frequent | 99.999999999% | 99.99% | Active data, applications |
| `STANDARD_IA` | Infrequent | 99.999999999% | 99.9% | Backups, disaster recovery |
| `ONE_ZONE_IA` | Infrequent | 99.999999999% | 99.5% | Reproducible data, secondary backups |
| `GLACIER_IR` | Rare (instant) | 99.999999999% | 99.9% | Archive with instant access |
| `GLACIER` | Rare (mins-hours) | 99.999999999% | 99.99% | Long-term archive |
| `DEEP_ARCHIVE` | Very rare (12hr) | 99.999999999% | 99.99% | Compliance, regulatory archives |
| `INTELLIGENT_TIERING` | Unknown/changing | 99.999999999% | 99.9% | Unpredictable access patterns |

---

## 6. Lifecycle Policies

Lifecycle policies automatically transition objects between storage classes or delete them after a specified period.

```
Day 0:  Object created in STANDARD
         │
Day 30:  ──► Transition to STANDARD_IA
         │       (30-day minimum before transition)
Day 90:  ──► Transition to GLACIER
         │
Day 365: ──► Transition to DEEP_ARCHIVE
         │
Day 730: ──► Expiration (auto-delete)

Rules can target:
  • Entire bucket
  • Specific prefix (e.g., "logs/")
  • Specific tags
  • Current versions, noncurrent versions, or both
```

---

## 7. Access Control — Three Layers

### Layer 1: Bucket Policy (Resource-Based)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/public/*"
    }
  ]
}
```

Attached to the bucket. Controls who can access objects. Most powerful and recommended approach.

### Layer 2: ACLs (Legacy)

```
Bucket ACL:  bucket-owner → FULL_CONTROL
Object ACL:  bucket-owner → READ, WRITE

ACLs are LEGACY. AWS recommends disabling them.
Use bucket policies instead.
```

### Layer 3: IAM Policies (Identity-Based)

```
IAM policies attached to users/roles that grant s3:GetObject, s3:PutObject, etc.
Evaluated together with bucket policies.
```

### How Access Decisions Work

```
Request arrives
     │
     ▼
Is there an explicit DENY?  ──► YES ──► DENIED
     │ NO
     ▼
Is there an explicit ALLOW  ──► YES ──► ALLOWED
in bucket policy, IAM,
or ACL?
     │ NO
     ▼
DENIED (implicit deny)
```

---

## 8. Presigned URLs

Presigned URLs grant temporary access to private objects without requiring AWS credentials.

```
┌──────────────┐    "Generate presigned URL"    ┌──────────────┐
│  Your Server │ ─────────────────────────────► │  S3          │
│  (has creds) │                                │              │
│              │ ◄── URL with signature ────── │              │
└──────┬───────┘                                └──────────────┘
       │
       │  Share URL with client
       ▼
┌──────────────┐    "Use presigned URL"         ┌──────────────┐
│  Client      │ ─────────────────────────────► │  S3          │
│  (no creds)  │    (GET or PUT)                │              │
│              │ ◄── Object data ────────────── │              │
└──────────────┘                                └──────────────┘

URL contains: bucket, key, expiration, signature
Expires after configured time (default 1 hour, max 7 days)
Supports both GET (download) and PUT (upload)
```

---

## 9. Event Notifications

S3 can trigger events when objects are created, deleted, or modified.

```
S3 Bucket
   │
   │  Object created (s3:ObjectCreated:*)
   │  Object removed (s3:ObjectRemoved:*)
   │  Object restored (s3:ObjectRestore:*)
   │
   ├──► Lambda Function    (process uploaded file)
   ├──► SQS Queue          (queue processing job)
   └──► SNS Topic          (fan-out to multiple consumers)

Example: Image upload pipeline
  User uploads image.jpg to s3://uploads/
       │
       ▼
  S3 Event → Lambda → resize image → PUT to s3://thumbnails/
```

---

## 10. Multipart Upload

For large objects (recommended above 100 MB, required above 5 GB):

```
Step 1: Initiate Multipart Upload
        → Returns UploadId

Step 2: Upload Parts (parallel)
        ┌── Part 1 (5 MB) ──► S3 ──► ETag-1
        ├── Part 2 (5 MB) ──► S3 ──► ETag-2
        ├── Part 3 (5 MB) ──► S3 ──► ETag-3
        └── Part 4 (3 MB) ──► S3 ──► ETag-4

Step 3: Complete Multipart Upload
        Send list of {PartNumber, ETag}
        → S3 assembles parts into final object

Benefits:
  ✓ Parallel uploads (faster)
  ✓ Retry individual parts (resilient)
  ✓ Pause and resume
  ✓ Start upload before knowing total size
```

---

## 11. CORS (Cross-Origin Resource Sharing)

Required when browser JavaScript needs to access S3 directly:

```
Browser (https://myapp.com)
   │
   │  JavaScript fetch("https://s3-bucket/image.png")
   │
   ▼
S3 checks CORS configuration:
   Is "https://myapp.com" in AllowedOrigins?
   Is "GET" in AllowedMethods?
   │
   ├── YES → Return object with CORS headers
   └── NO  → Block request (browser enforced)
```

---

## 12. Static Website Hosting

S3 can serve static websites directly:

```
Bucket: my-website
├── index.html        (configured as index document)
├── error.html        (configured as error document)
├── css/style.css
├── js/app.js
└── images/logo.png

URL: http://my-website.s3-website-us-east-1.amazonaws.com
LocalStack: http://my-website.s3-website.localhost.localstack.cloud:4566
```

---

## 13. S3 in LocalStack

| Aspect | LocalStack Behavior |
|---|---|
| **Bucket URL** | `http://localhost:4566/{bucket-name}` or `http://{bucket-name}.s3.localhost.localstack.cloud:4566` |
| **Versioning** | Fully supported |
| **Lifecycle Policies** | Stored but automatic transitions may not execute |
| **Bucket Policies** | Stored but not enforced (all access allowed) |
| **ACLs** | Stored but not enforced |
| **Event Notifications** | Functional — triggers Lambda, SQS, SNS on object events |
| **Presigned URLs** | Supported (URLs point to LocalStack endpoint) |
| **Multipart Upload** | Fully supported |
| **CORS** | Stored and returned in preflight responses |
| **Static Hosting** | Supported |
| **Storage Classes** | Stored as metadata but no actual tiering |
| **Object Tags** | Fully supported |
| **Server-Side Encryption** | Metadata stored, not cryptographically enforced |
| **Object Size** | Limited by available disk space |

> **Key Note:** LocalStack S3 is fully functional for object operations. Objects are stored on the local filesystem inside the LocalStack container. Event notifications are real — uploading an object can trigger a Lambda function or send a message to SQS.

---

## 14. Integration with Other AWS Services

| Service | Direction | How It Connects |
|---|---|---|
| **Lambda** | S3 → Lambda | Event notifications trigger Lambda on object create/delete. |
| **Lambda** | Lambda → S3 | Lambda reads/writes objects using AWS SDK. |
| **SNS** | S3 → SNS | Event notifications publish to SNS for fan-out. |
| **SQS** | S3 → SQS | Event notifications send messages to SQS for queued processing. |
| **API Gateway** | API GW → S3 | Proxy S3 objects through API Gateway endpoints. |
| **DynamoDB** | S3 + DynamoDB | Store metadata in DynamoDB, binary content in S3. |
| **CloudWatch** | S3 → CloudWatch | Bucket metrics (request count, bytes transferred). |

---
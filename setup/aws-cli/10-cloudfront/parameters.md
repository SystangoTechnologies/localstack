# CloudFront — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` for CloudFront are defined here.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |

---

## 2. S3 Buckets (Origins)

### Bucket 1 — cf-static-site

Primary static website bucket used as the main CloudFront origin.

| Parameter | Value | Description |
|---|---|---|
| Bucket Name | `cf-static-site` | Static website content |
| Bucket ARN | `arn:aws:s3:::cf-static-site` | Fully qualified ARN |
| Bucket Domain | `cf-static-site.s3.amazonaws.com` | S3 domain for CloudFront origin |
| Region | `us-east-1` | Bucket region |

#### Files to Upload

| File | Content-Type | Content | Purpose |
|---|---|---|---|
| `index.html` | `text/html` | HTML welcome page | Default root object |
| `error.html` | `text/html` | HTML error page | Custom error response |
| `css/styles.css` | `text/css` | CSS stylesheet | Cache behavior testing |
| `api/data.json` | `application/json` | JSON data file | Path-based routing test |
| `images/logo.png` | `text/plain` | Placeholder text file | Invalidation testing |

### Bucket 2 — cf-failover-site

Secondary bucket for origin failover testing.

| Parameter | Value | Description |
|---|---|---|
| Bucket Name | `cf-failover-site` | Failover origin content |
| Bucket ARN | `arn:aws:s3:::cf-failover-site` | Fully qualified ARN |
| Bucket Domain | `cf-failover-site.s3.amazonaws.com` | S3 domain for failover origin |

#### Files to Upload

| File | Content-Type | Content | Purpose |
|---|---|---|---|
| `index.html` | `text/html` | HTML failover page | Failover verification |

---

## 3. Origin Access Identity (OAI)

| Parameter | Value | Description |
|---|---|---|
| Caller Reference | `oai-cf-static-site` | Unique reference string |
| Comment | `OAI for cf-static-site` | Human-readable description |
| OAI ID | *(returned on creation)* | e.g., `E1XXXXXXXXXX` |
| OAI S3 Canonical User | *(returned on creation)* | Used in S3 bucket policy |

---

## 4. Distributions

### Distribution 1 — Static Site (S3 Origin)

The primary distribution serving the static website from S3.

| Parameter | Value | Description |
|---|---|---|
| Caller Reference | `cf-static-site-dist-001` | Unique idempotency reference |
| Comment | `Static site distribution` | Human-readable description |
| Default Root Object | `index.html` | Object returned for `/` requests |
| Enabled | `true` | Distribution is active |
| Price Class | `PriceClass_100` | Edge locations in NA + EU only |
| HTTP Version | `http2` | Protocol version |
| Distribution ID | *(returned on creation)* | e.g., `EDFDVBD6EXAMPLE` |
| Domain Name | *(returned on creation)* | e.g., `<id>.cloudfront.localhost.localstack.cloud` |
| ETag | *(returned on creation)* | Required for updates and deletes |

#### Origin Configuration

| Parameter | Value | Description |
|---|---|---|
| Origin ID | `S3-cf-static-site` | Unique identifier within distribution |
| Domain Name | `cf-static-site.s3.amazonaws.com` | S3 bucket endpoint |
| Origin Path | *(empty)* | No path prefix |
| S3 Origin Config | `origin-access-identity/cloudfront/<OAI_ID>` | OAI reference |

#### Default Cache Behavior

| Parameter | Value | Description |
|---|---|---|
| Target Origin ID | `S3-cf-static-site` | Routes to S3 origin |
| Viewer Protocol Policy | `redirect-to-https` | HTTP → HTTPS redirect |
| Allowed Methods | `GET, HEAD` | Read-only access |
| Cached Methods | `GET, HEAD` | Cache responses for these methods |
| Compress | `true` | Enable automatic gzip/brotli compression |
| Min TTL | `0` | Minimum cache time (seconds) |
| Default TTL | `86400` | 24 hours when origin sends no Cache-Control |
| Max TTL | `31536000` | 1 year upper bound |
| Forward Query Strings | `false` | Query strings excluded from cache key |
| Forward Cookies | `none` | No cookies forwarded |
| Forward Headers | *(none)* | Minimal cache key |

#### Custom Error Responses

| Error Code | Response Page Path | Response Code | Cache TTL |
|---|---|---|---|
| `403` | `/error.html` | `404` | `300` (5 min) |
| `404` | `/error.html` | `404` | `300` (5 min) |

### Distribution 2 — Multi-Origin (with Custom Cache Behavior)

A distribution with S3 for static files and a simulated API path behavior.

| Parameter | Value | Description |
|---|---|---|
| Caller Reference | `cf-multi-origin-dist-001` | Unique idempotency reference |
| Comment | `Multi-origin distribution with path routing` | Description |
| Default Root Object | `index.html` | Object returned for `/` |
| Enabled | `true` | Distribution is active |

#### Origin 1 — Static Assets

| Parameter | Value | Description |
|---|---|---|
| Origin ID | `S3-static` | Identifier for static origin |
| Domain Name | `cf-static-site.s3.amazonaws.com` | S3 bucket endpoint |

#### Origin 2 — API Simulation

| Parameter | Value | Description |
|---|---|---|
| Origin ID | `S3-api` | Identifier for API-simulated origin |
| Domain Name | `cf-static-site.s3.amazonaws.com` | Same bucket, different path handling |
| Origin Path | `/api` | Prefix path appended to requests |

#### Cache Behavior — `/api/*`

| Parameter | Value | Description |
|---|---|---|
| Path Pattern | `/api/*` | Matches API requests |
| Target Origin ID | `S3-api` | Routes to API origin |
| Viewer Protocol Policy | `https-only` | HTTPS required |
| Allowed Methods | `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` | All methods |
| Forward Query Strings | `true` | All query strings forwarded |
| Forward Headers | `Authorization, Accept` | Selected headers forwarded |
| Min TTL | `0` | No minimum |
| Default TTL | `0` | No caching by default (API) |
| Max TTL | `0` | Never cache |

---

## 5. Origin Group (Failover)

| Parameter | Value | Description |
|---|---|---|
| Origin Group ID | `failover-group` | Identifier for the origin group |
| Primary Origin | `S3-cf-static-site` | Primary S3 origin |
| Failover Origin | `S3-cf-failover-site` | Secondary S3 origin |
| Failover Status Codes | `500, 502, 503, 504` | Codes that trigger failover |

---

## 6. Invalidation

| Parameter | Value | Description |
|---|---|---|
| Caller Reference | `invalidation-001` | Unique reference for invalidation batch |
| Paths — Single File | `/images/logo.png` | Invalidate one file |
| Paths — Wildcard | `/css/*` | Invalidate all CSS files |
| Paths — Everything | `/*` | Invalidate entire distribution |

---

## 7. Tags

| Key | Value | Applied To |
|---|---|---|
| `Environment` | `development` | Distribution |
| `Project` | `cdn-demo` | Distribution |
| `_custom_id_` | `cf-test-dist` | Distribution (LocalStack deterministic ID) |

---

## 8. Distribution Config JSON Templates

### Template — dist-config.json (used in cli.md Step 6)

```json
{
  "CallerReference": "cf-static-site-dist-001",
  "Comment": "Static site distribution",
  "DefaultRootObject": "index.html",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "S3-cf-static-site",
        "DomainName": "cf-static-site.s3.amazonaws.com",
        "OriginPath": "",
        "CustomHeaders": { "Quantity": 0 },
        "S3OriginConfig": {
          "OriginAccessIdentity": "origin-access-identity/cloudfront/OAI_ID_PLACEHOLDER"
        }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-cf-static-site",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": {
      "Quantity": 2,
      "Items": ["HEAD", "GET"],
      "CachedMethods": { "Quantity": 2, "Items": ["HEAD", "GET"] }
    },
    "Compress": true,
    "ForwardedValues": {
      "QueryString": false,
      "Cookies": { "Forward": "none" },
      "Headers": { "Quantity": 0 },
      "QueryStringCacheKeys": { "Quantity": 0 }
    },
    "MinTTL": 0,
    "DefaultTTL": 86400,
    "MaxTTL": 31536000
  },
  "CustomErrorResponses": {
    "Quantity": 2,
    "Items": [
      {
        "ErrorCode": 403,
        "ResponsePagePath": "/error.html",
        "ResponseCode": "404",
        "ErrorCachingMinTTL": 300
      },
      {
        "ErrorCode": 404,
        "ResponsePagePath": "/error.html",
        "ResponseCode": "404",
        "ErrorCachingMinTTL": 300
      }
    ]
  },
  "Comment": "Static site distribution",
  "PriceClass": "PriceClass_100",
  "Enabled": true,
  "HttpVersion": "http2"
}
```

### Template — multi-origin-config.json (used in cli.md Step 15)

```json
{
  "CallerReference": "cf-multi-origin-dist-001",
  "Comment": "Multi-origin distribution with path routing",
  "DefaultRootObject": "index.html",
  "Origins": {
    "Quantity": 2,
    "Items": [
      {
        "Id": "S3-static",
        "DomainName": "cf-static-site.s3.amazonaws.com",
        "OriginPath": "",
        "CustomHeaders": { "Quantity": 0 },
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      },
      {
        "Id": "S3-api",
        "DomainName": "cf-static-site.s3.amazonaws.com",
        "OriginPath": "/api",
        "CustomHeaders": { "Quantity": 0 },
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-static",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": {
      "Quantity": 2,
      "Items": ["HEAD", "GET"],
      "CachedMethods": { "Quantity": 2, "Items": ["HEAD", "GET"] }
    },
    "Compress": true,
    "ForwardedValues": {
      "QueryString": false,
      "Cookies": { "Forward": "none" },
      "Headers": { "Quantity": 0 },
      "QueryStringCacheKeys": { "Quantity": 0 }
    },
    "MinTTL": 0,
    "DefaultTTL": 86400,
    "MaxTTL": 31536000
  },
  "CacheBehaviors": {
    "Quantity": 1,
    "Items": [
      {
        "PathPattern": "/api/*",
        "TargetOriginId": "S3-api",
        "ViewerProtocolPolicy": "https-only",
        "AllowedMethods": {
          "Quantity": 7,
          "Items": ["HEAD", "DELETE", "POST", "GET", "OPTIONS", "PUT", "PATCH"],
          "CachedMethods": { "Quantity": 2, "Items": ["HEAD", "GET"] }
        },
        "Compress": false,
        "ForwardedValues": {
          "QueryString": true,
          "Cookies": { "Forward": "none" },
          "Headers": { "Quantity": 2, "Items": ["Authorization", "Accept"] },
          "QueryStringCacheKeys": { "Quantity": 0 }
        },
        "MinTTL": 0,
        "DefaultTTL": 0,
        "MaxTTL": 0
      }
    ]
  },
  "Comment": "Multi-origin distribution with path routing",
  "PriceClass": "PriceClass_100",
  "Enabled": true,
  "HttpVersion": "http2"
}
```
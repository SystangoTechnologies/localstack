# CloudFront — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running (Pro/Base plan required for CloudFront)
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** CloudFront requires S3 for origin buckets. Steps 1-5 set up S3 origins before creating any distributions. 

---

## PART A — S3 Origin Setup

---

### Step 1 — Create the Primary S3 Bucket

```bash
awslocal s3 mb s3://cf-static-site
```

**What this does:**
Creates the `cf-static-site` bucket that will serve as the primary origin for our CloudFront distributions. All static website content will be stored here.

**Verification:**

```bash
awslocal s3 ls
```

**Expected output:** Bucket `cf-static-site` listed.

---

### Step 2 — Upload Static Website Files

```bash
# index.html — default root object
awslocal s3 cp - s3://cf-static-site/index.html \
  --content-type "text/html"
   <<'EOF'
<!DOCTYPE html>
<html>
<head><title>CloudFront Demo</title></head>
<body>
  <h1>Welcome to CloudFront Demo</h1>
  <p>This page is served via CloudFront from S3.</p>
  <link rel="stylesheet" href="/css/styles.css">
</body>
</html>
EOF
```

```bash
# error.html — custom error page
awslocal s3 cp - s3://cf-static-site/error.html \
  --content-type "text/html"
   <<'EOF'
<!DOCTYPE html>
<html>
<head><title>404 Not Found</title></head>
<body>
  <h1>Page Not Found</h1>
  <p>The requested resource could not be found.</p>
</body>
</html>
EOF
```

```bash
# css/styles.css — for cache behavior and invalidation testing
awslocal s3 cp - s3://cf-static-site/css/styles.css \
  --content-type "text/css"
   <<'EOF'
body { font-family: Arial, sans-serif; margin: 2rem; background: #f5f5f5; }
h1 { color: #232f3e; }
EOF
```

```bash
# api/data.json — simulated API response for path-based routing
awslocal s3 cp - s3://cf-static-site/api/data.json \
  --content-type "application/json"
   <<'EOF'
{"status":"ok","message":"API response from S3 origin","timestamp":"2025-01-01T00:00:00Z"}
EOF
```

```bash
# images/logo.png — placeholder for invalidation testing
echo "PLACEHOLDER_IMAGE_DATA" | awslocal s3 cp - s3://cf-static-site/images/logo.png \
  --content-type "text/plain"
```

**What this does:**
Uploads five files that cover all testing scenarios: root object serving, custom error pages, cache behavior testing, path-based routing, and invalidation. Using heredoc (`<<'EOF'`) to create files inline without needing local files.

**Verification:**

```bash
awslocal s3 ls s3://cf-static-site/ --recursive
```

**Expected output:** All 5 files listed with sizes.

---

### Step 3 — Create the Failover S3 Bucket

```bash
awslocal s3 mb s3://cf-failover-site
```

```bash
awslocal s3 cp - s3://cf-failover-site/index.html \
  --content-type "text/html"
   <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Failover Site</title></head>
<body>
  <h1>Failover Origin Active</h1>
  <p>You are seeing this because the primary origin failed.</p>
</body>
</html>
EOF
```

**What this does:**
Creates a secondary bucket with a distinct page so you can verify when failover origin is being used. In production, this would be a cross-region replica.

---

### Step 4 — Verify Origin Content is Accessible

```bash
# Direct S3 access — confirm content exists before creating distribution
awslocal s3 cp s3://cf-static-site/index.html -
```

**Expected output:** The HTML content of index.html printed to stdout.

---

## PART B — Origin Access Identity

---

### Step 5 — Create Origin Access Identity (OAI)

```bash
awslocal cloudfront create-cloud-front-origin-access-identity \
  --cloud-front-origin-access-identity-config \
    CallerReference="oai-cf-static-site",Comment="OAI for cf-static-site"
```

**What this does:**
Creates an OAI — a special CloudFront identity that can be granted access to S3 bucket objects. When used with a bucket policy, this ensures objects are only accessible through CloudFront, not via direct S3 URLs.

**Why OAI instead of OAC in LocalStack:**
While AWS recommends Origin Access Control (OAC) over OAI for new distributions, LocalStack has mature OAI support. OAC is supported but the bucket policy enforcement differs from AWS. OAI is simpler for local testing.

**Capture the OAI ID:**

```bash
OAI_ID=$(awslocal cloudfront create-cloud-front-origin-access-identity \
  --cloud-front-origin-access-identity-config \
    CallerReference="oai-cf-static-site-2",Comment="OAI for cf-static-site" \
  --query 'CloudFrontOriginAccessIdentity.Id' \
  --output text
  )

echo "OAI_ID: $OAI_ID"
```

**Verification:**

```bash
awslocal cloudfront list-cloud-front-origin-access-identities
```

**Expected output:** At least one OAI listed with the comment "OAI for cf-static-site".

---

## PART C — Distribution Creation

---

### Step 6 — Create Distribution Config JSON

```bash
cat > /tmp/dist-config.json << HEREDOC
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
          "OriginAccessIdentity": ""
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
  "PriceClass": "PriceClass_100",
  "Enabled": true,
  "HttpVersion": "http2"
}
HEREDOC
```

**What this does:**
Writes the full distribution configuration JSON to a temp file. This is the approach AWS recommends for complex configurations. Key settings:

- **DefaultRootObject** — When a user requests `/`, CloudFront fetches `/index.html` from the origin.
- **ViewerProtocolPolicy: redirect-to-https** — Any HTTP request is 301-redirected to HTTPS.
- **Compress: true** — CloudFront automatically gzip/brotli compresses text-based responses.
- **CustomErrorResponses** — Remaps S3's 403 (access denied on missing keys) and 404 to our custom error page with a 5-minute cache.
- **ForwardedValues** — No query strings, cookies, or headers in cache key = maximum cache hit ratio.
- **PriceClass_100** — Only use North America and Europe edge locations (cheapest tier).

---

### Step 7 — Create the Distribution

```bash
awslocal cloudfront create-distribution \
  --distribution-config file:///tmp/dist-config.json
```

**Capture the Distribution ID and Domain:**

```bash
DIST_RESULT=$(awslocal cloudfront create-distribution \
  --distribution-config file:///tmp/dist-config.json
  --output json)

# If CallerReference already used, list and get existing
DIST_ID=$(echo "$DIST_RESULT" | python3 -c "import sys,json; print(json.load(sys.stdin)['Distribution']['Id'])" 2>/dev/null)
DIST_DOMAIN=$(echo "$DIST_RESULT" | python3 -c "import sys,json; print(json.load(sys.stdin)['Distribution']['DomainName'])" 2>/dev/null)

echo "Distribution ID: $DIST_ID"
echo "Domain Name: $DIST_DOMAIN"
```

**Note:** If the CallerReference was already used, the create call returns the existing distribution. CallerReference acts as an idempotency key.

**Verification:**

```bash
awslocal cloudfront get-distribution \
  --id "$DIST_ID"
```

---

### Step 8 — List All Distributions

```bash
awslocal cloudfront list-distributions
```

**What this does:**
Lists all CloudFront distributions in the account. Each entry includes the distribution ID, domain name, status, origins, and cache behavior summary.

**Extract just IDs and domains:**

```bash
awslocal cloudfront list-distributions \
  --query 'DistributionList.Items[*].[Id,DomainName,Status]' \
  --output table
```

---

### Step 9 — Get Distribution Config (needed for updates)

```bash
awslocal cloudfront get-distribution-config \
  --id "$DIST_ID"
```

**What this does:**
Returns the current configuration AND the `ETag`. The ETag is **required** for any update or delete operation — it's CloudFront's optimistic concurrency control mechanism.

**Capture the ETag:**

```bash
ETAG=$(awslocal cloudfront get-distribution-config \
  --id "$DIST_ID" \
  --query 'ETag' \
  --output text
  )

echo "ETag: $ETAG"
```

---

## PART D — Distribution Operations

---

### Step 10 — Access Content Through CloudFront

```bash
# Access root (should return index.html via DefaultRootObject)
curl -s -k "https://${DIST_DOMAIN}/" 2>/dev/null || \
curl -s "http://localhost:4566/_aws/cloudfront/distributions/${DIST_ID}/"

# Access a specific file
curl -s -k "https://${DIST_DOMAIN}/css/styles.css" 2>/dev/null || \
curl -s "http://localhost:4566/_aws/cloudfront/distributions/${DIST_ID}/css/styles.css"
```

**What this does:**
Tests that CloudFront proxies requests to the S3 origin. The `-k` flag skips TLS certificate verification (needed for LocalStack's self-signed cert). The fallback URL uses LocalStack's internal CloudFront proxy path.

**Expected output:** The HTML content of `index.html` and then the CSS content.

---

### Step 11 — Test Custom Error Response

```bash
# Request a non-existent file (should return error.html with 404)
curl -s -k -w "\nHTTP Status: %{http_code}\n" \
  "https://${DIST_DOMAIN}/nonexistent-page.html" 2>/dev/null || \
curl -s "http://localhost:4566/_aws/cloudfront/distributions/${DIST_ID}/nonexistent-page.html"
```

**What this does:**
Verifies that the custom error response configuration works. When S3 returns 403/404, CloudFront should serve `error.html` instead with the remapped status code.

---

### Step 12 — Create an Invalidation (Single Path)

```bash
awslocal cloudfront create-invalidation \
  --distribution-id "$DIST_ID" \
  --paths '/images/logo.png'
```

**What this does:**
Invalidates the cached copy of `/images/logo.png` at all edge locations. After invalidation, the next request for this path fetches a fresh copy from the origin. In LocalStack, this is instant (no real cache to clear), but the API behavior matches AWS.

**Capture the Invalidation ID:**

```bash
INV_ID=$(awslocal cloudfront create-invalidation \
  --distribution-id "$DIST_ID" \
  --paths '/images/logo.png' \
  --query 'Invalidation.Id' \
  --output text
  )

echo "Invalidation ID: $INV_ID"
```

---

### Step 13 — Create a Wildcard Invalidation

```bash
awslocal cloudfront create-invalidation \
  --distribution-id "$DIST_ID" \
  --paths '/css/*'
```

**What this does:**
Invalidates all objects under `/css/`. Wildcard invalidations match any object whose path starts with the prefix. On AWS, `/*` (everything) counts as a single invalidation path.

---

### Step 14 — List and Check Invalidation Status

```bash
# List all invalidations for this distribution
awslocal cloudfront list-invalidations \
  --distribution-id "$DIST_ID"
```

```bash
# Get details of a specific invalidation
awslocal cloudfront get-invalidation \
  --distribution-id "$DIST_ID" \
  --id "$INV_ID"
```

**Expected output:** Status should be `Completed` (in LocalStack, immediately). On AWS, status transitions from `InProgress` → `Completed` over 5-15 minutes.

---

## PART E — Multi-Origin Distribution with Path-Based Routing

---

### Step 15 — Create Multi-Origin Distribution Config

```bash
cat > /tmp/multi-origin-config.json << 'HEREDOC'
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
        "OriginPath": "",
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
  "PriceClass": "PriceClass_100",
  "Enabled": true,
  "HttpVersion": "http2"
}
HEREDOC
```

**What this does:**
Creates a distribution config with two origins and path-based routing:
- **Default behavior (`*`)** → `S3-static` origin with 24-hour caching. For static assets (HTML, CSS, JS, images).
- **`/api/*` behavior** → `S3-api` origin with zero caching. All query strings and selected headers forwarded. All HTTP methods allowed. This simulates an API backend where every request must reach the origin.

The key insight: cache behaviors are evaluated in order of path pattern specificity. `/api/*` is checked first; if it doesn't match, the default `*` behavior applies.

---

### Step 16 — Create the Multi-Origin Distribution

```bash
MULTI_DIST=$(awslocal cloudfront create-distribution \
  --distribution-config file:///tmp/multi-origin-config.json \
  --output json
  )

MULTI_DIST_ID=$(echo "$MULTI_DIST" | python3 -c "import sys,json; print(json.load(sys.stdin)['Distribution']['Id'])" 2>/dev/null)
MULTI_DIST_DOMAIN=$(echo "$MULTI_DIST" | python3 -c "import sys,json; print(json.load(sys.stdin)['Distribution']['DomainName'])" 2>/dev/null)

echo "Multi-Origin Distribution ID: $MULTI_DIST_ID"
echo "Multi-Origin Domain: $MULTI_DIST_DOMAIN"
```

---

### Step 17 — Test Path-Based Routing

```bash
# Request to default path → should hit S3-static origin → index.html
curl -s -k "https://${MULTI_DIST_DOMAIN}/" 2>/dev/null || echo "(use LocalStack proxy URL)"

# Request to /api/* → should hit S3-api origin → data.json
curl -s -k "https://${MULTI_DIST_DOMAIN}/api/data.json" 2>/dev/null || echo "(use LocalStack proxy URL)"
```

**Expected:** First request returns the HTML page, second returns the JSON data. Different origins handle different path patterns.

---

## PART F — Tagging and Custom IDs

---

### Step 18 — Tag an Existing Distribution

```bash
awslocal cloudfront tag-resource \
  --resource "arn:aws:cloudfront::000000000000:distribution/${DIST_ID}" \
  --tags 'Items=[{Key=Environment,Value=development},{Key=Project,Value=cdn-demo}]'
```

**What this does:**
Adds metadata tags to the distribution. Tags are used for cost allocation, access control (tag-based IAM policies), and organization. The ARN format for CloudFront includes no region (it's a global service).

---

### Step 19 — List Tags on a Distribution

```bash
awslocal cloudfront list-tags-for-resource \
  --resource "arn:aws:cloudfront::000000000000:distribution/${DIST_ID}"
```

**Expected output:** Tags `Environment=development` and `Project=cdn-demo`.

---

### Step 20 — Remove a Tag

```bash
awslocal cloudfront untag-resource \
  --resource "arn:aws:cloudfront::000000000000:distribution/${DIST_ID}" \
  --tag-keys 'Items=Project'
```

**Verification:**

```bash
awslocal cloudfront list-tags-for-resource \
  --resource "arn:aws:cloudfront::000000000000:distribution/${DIST_ID}"
```

**Expected:** Only `Environment=development` remains.

---

### Step 21 — Create Distribution with Custom ID (LocalStack-Specific)

```bash
cat > /tmp/dist-config-tagged.json << 'HEREDOC'
{
  "Tags": {
    "Items": [
      { "Key": "_custom_id_", "Value": "cf-test-dist" },
      { "Key": "Environment", "Value": "development" }
    ]
  },
  "DistributionConfig": {
    "CallerReference": "cf-custom-id-dist-001",
    "Comment": "Distribution with custom ID",
    "DefaultRootObject": "index.html",
    "Origins": {
      "Quantity": 1,
      "Items": [
        {
          "Id": "S3-cf-static-site",
          "DomainName": "cf-static-site.s3.amazonaws.com",
          "OriginPath": "",
          "CustomHeaders": { "Quantity": 0 },
          "S3OriginConfig": { "OriginAccessIdentity": "" }
        }
      ]
    },
    "DefaultCacheBehavior": {
      "TargetOriginId": "S3-cf-static-site",
      "ViewerProtocolPolicy": "allow-all",
      "AllowedMethods": {
        "Quantity": 2,
        "Items": ["HEAD", "GET"],
        "CachedMethods": { "Quantity": 2, "Items": ["HEAD", "GET"] }
      },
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
    "PriceClass": "PriceClass_100",
    "Enabled": true,
    "HttpVersion": "http2"
  }
}
HEREDOC
```

```bash
awslocal cloudfront create-distribution-with-tags \
  --distribution-config-with-tags file:///tmp/dist-config-tagged.json
```

**What this does:**
Creates a distribution with a **deterministic ID** using the `_custom_id_` tag. This is a LocalStack-specific feature. Instead of a random ID like `E1ABC2DEF3GHI`, the distribution ID will be `cf-test-dist`. This makes test assertions, environment configs, and CI pipelines much simpler.

**Verification:**

```bash
awslocal cloudfront get-distribution \
  --id "cf-test-dist"
```

---

## PART G — Update and Delete

---

### Step 22 — Update a Distribution (Disable It)

Updating requires the current ETag (optimistic locking):

```bash
# Get current config and ETag
ETAG=$(awslocal cloudfront get-distribution-config \
  --id "$DIST_ID" \
  --query 'ETag' \
  --output text
  )

# Get current config, modify Enabled to false, save
awslocal cloudfront get-distribution-config \
  --id "$DIST_ID" \
  --query 'DistributionConfig' \
  --output json
   |
python3 -c "
import sys, json
config = json.load(sys.stdin)
config['Enabled'] = False
json.dump(config, open('/tmp/dist-update.json', 'w'), indent=2)
print('Config saved with Enabled=False')
"
```

```bash
awslocal cloudfront update-distribution \
  --id "$DIST_ID" \
  --distribution-config file:///tmp/dist-update.json \
  --if-match "$ETAG"
```

**What this does:**
Disables the distribution. On AWS, you must disable a distribution before deleting it, and disabling takes ~15 minutes to propagate. In LocalStack, it's instant.

**Why the ETag dance:** CloudFront uses ETags for optimistic concurrency control. If someone else modified the distribution between your GET and UPDATE, the ETag won't match and the update will fail. This prevents lost updates.

---

### Step 23 — Delete a Distribution

```bash
# Must be disabled first (Step 22)
# Get the latest ETag after the update
DELETE_ETAG=$(awslocal cloudfront get-distribution \
  --id "$DIST_ID" \
  --query 'ETag' \
  --output text
  )

awslocal cloudfront delete-distribution \
  --id "$DIST_ID" \
  --if-match "$DELETE_ETAG"
```

**What this does:**
Permanently deletes the distribution. On AWS, the distribution must be in `Disabled` state first. The `--if-match` ensures no one modified the distribution since you last checked.

**Verification:**

```bash
awslocal cloudfront list-distributions \
  --query 'DistributionList.Items[*].[Id,Status]' \
  --output table
```

**Expected:** The deleted distribution no longer appears.

---

### Step 24 — Delete OAI

```bash
# List OAIs to find the one to delete
awslocal cloudfront list-cloud-front-origin-access-identities \
  --query 'CloudFrontOriginAccessIdentityList.Items[*].[Id,Comment]' \
  --output table
```

```bash
# Get the OAI ETag
OAI_ETAG=$(awslocal cloudfront get-cloud-front-origin-access-identity \
  --id "$OAI_ID" \
  --query 'ETag' \
  --output text
  )

awslocal cloudfront delete-cloud-front-origin-access-identity \
  --id "$OAI_ID" \
  --if-match "$OAI_ETAG"
```

---

### Step 25 — Full Cleanup

```bash
# Delete remaining distributions (disable first if needed)
for ID in $(awslocal cloudfront list-distributions \
  --query 'DistributionList.Items[*].Id' \
  --output text
   2>/dev/null); do

  echo "Processing distribution: $ID"

  # Get ETag
  ETAG=$(awslocal cloudfront get-distribution-config \
    --id "$ID" --query 'ETag' --output text
    )

  # Disable
  awslocal cloudfront get-distribution-config \
    --id "$ID" --query 'DistributionConfig' --output json
     |
  python3 -c "
import sys, json
c = json.load(sys.stdin)
c['Enabled'] = False
json.dump(c, open('/tmp/cleanup-config.json','w'))
  "

  awslocal cloudfront update-distribution \
    --id "$ID" \
    --distribution-config file:///tmp/cleanup-config.json \
    --if-match "$ETAG"
     2>/dev/null

  # Get new ETag after disable
  NEW_ETAG=$(awslocal cloudfront get-distribution \
    --id "$ID" --query 'ETag' --output text
    )

  # Delete
  awslocal cloudfront delete-distribution \
    --id "$ID" --if-match "$NEW_ETAG"
     2>/dev/null

  echo "Deleted distribution: $ID"
done

# Delete all OAIs
for OAI in $(awslocal cloudfront list-cloud-front-origin-access-identities \
  --query 'CloudFrontOriginAccessIdentityList.Items[*].Id' \
  --output text
   2>/dev/null); do

  OAI_ETAG=$(awslocal cloudfront get-cloud-front-origin-access-identity \
    --id "$OAI" --query 'ETag' --output text
    )

  awslocal cloudfront delete-cloud-front-origin-access-identity \
    --id "$OAI" --if-match "$OAI_ETAG"
     2>/dev/null

  echo "Deleted OAI: $OAI"
done

# Delete S3 buckets
awslocal s3 rb s3://cf-static-site --force
awslocal s3 rb s3://cf-failover-site --force

echo "Cleanup complete."
```

**What this does:**
Iterates through all distributions, disables each one, deletes it, then removes all OAIs and S3 buckets. The `--force` flag on `s3 rb` empties the bucket before deleting it.
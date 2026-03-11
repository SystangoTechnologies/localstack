# CloudFront — Service Flow & Architecture

---

## 1. Purpose of CloudFront

Amazon CloudFront is a **content delivery network (CDN)** that accelerates the distribution of web content, APIs, videos, and applications by caching copies at edge locations worldwide.

Its core responsibilities:

- **Edge caching** — Cache content at 600+ points of presence (PoPs) globally so users fetch data from the nearest location instead of your origin server.
- **Origin shielding** — Reduce load on your origin by collapsing duplicate requests through a regional cache layer.
- **SSL/TLS termination** — Serve all content over HTTPS with AWS-managed or custom certificates.
- **Access control** — Restrict content with signed URLs, signed cookies, origin access control (OAC), and geo-restrictions.
- **Real-time processing** — Transform requests and responses at the edge using CloudFront Functions or Lambda@Edge.

### CloudFront vs Direct S3/ALB Access

```
Direct Origin Access                      CloudFront CDN
──────────────────                        ──────────────

Single region                             600+ global edge locations
  User in Tokyo → S3 in us-east-1           User in Tokyo → Tokyo PoP (cached)
  Latency: 150-200ms                        Latency: 5-20ms

Origin handles every request              Edge handles most requests
  1M requests → 1M to origin                1M requests → ~50K to origin
  (no caching layer)                        (95% cache hit ratio possible)

No built-in HTTPS                         Automatic HTTPS
  Must configure ALB/API GW certs           AWS-managed certs via ACM
  Or S3 website (HTTP only)                 Free, auto-renewed

No request manipulation                   Edge compute
  What you send is what you get             Rewrite URLs, add headers,
                                            A/B testing, auth at edge

No DDoS protection                        Built-in protections
  Origin absorbs all traffic                AWS Shield Standard included
                                            Rate limiting available
```

---

## 2. CloudFront Architecture — Deep Dive

### Request Flow

```
                    ┌─────────────────────────────────────────────────┐
                    │              CLOUDFRONT NETWORK                  │
                    │                                                  │
User ──HTTPS──→ ┌──────────┐    ┌──────────────┐    ┌─────────┐     │
                │  Edge    │    │  Regional    │    │ Origin  │     │
                │ Location │───→│  Edge Cache  │───→│ Shield  │──────────→ Origin
                │  (PoP)   │    │  (REC)       │    │ (opt.)  │     │    (S3, ALB,
                └──────────┘    └──────────────┘    └─────────┘     │     Custom)
                    │                                                  │
                    └─────────────────────────────────────────────────┘

Cache HIT:  Edge Location has the object → return immediately (fastest)
REC HIT:    Regional cache has it → return to edge, cache at edge
Shield HIT: Origin Shield has it → return to regional, cache down
MISS:       Nothing cached → fetch from origin → cache at all layers
```

### Cache Hierarchy — Three Tiers

```
TIER 1: Edge Location (PoP)
├── Closest to the user (lowest latency)
├── Smallest cache (most objects evicted first)
├── Cache key = URL + headers/cookies/query strings (as configured)
└── If MISS → forward to Tier 2

TIER 2: Regional Edge Cache (REC)
├── Larger cache, fewer locations (~13 worldwide)
├── Sits between edge locations and origin
├── Retains objects longer than edge locations
└── If MISS → forward to Tier 3 (or origin)

TIER 3: Origin Shield (optional, extra cost)
├── Single chokepoint before your origin
├── Collapses duplicate requests from multiple RECs
├── Best for origins that are expensive to hit (DB-backed APIs)
└── If MISS → fetch from origin
```

---

## 3. Distribution Configuration Model

A CloudFront **distribution** is the top-level resource. It defines:

```
Distribution
├── Origins[]                        ← Where content comes from
│   ├── S3 bucket origin
│   ├── Custom origin (ALB, API GW, any HTTP server)
│   ├── Origin Access Control (OAC)  ← Secure S3 access
│   └── Origin Shield settings
│
├── Default Cache Behavior           ← Rules for path pattern "*"
│   ├── Viewer Protocol Policy       ← HTTP, HTTPS, redirect
│   ├── Allowed Methods              ← GET/HEAD or GET/HEAD/POST/PUT/DELETE...
│   ├── Cache Policy                 ← What to include in cache key
│   ├── Origin Request Policy        ← What to forward to origin
│   ├── TTL settings                 ← Min/Default/Max TTL
│   └── Function Associations        ← CloudFront Functions / Lambda@Edge
│
├── Cache Behaviors[]                ← Path-specific overrides (e.g., /api/*)
│   └── (same structure as default)
│
├── Error Pages                      ← Custom error responses (403 → /error.html)
├── Restrictions                     ← Geo-restrictions (whitelist/blacklist)
├── Logging                          ← Access logs to S3
└── HTTPS Certificate                ← ACM cert or default *.cloudfront.net
```

### Origins — Where Content Lives

```
ORIGIN TYPE 1: S3 Bucket
┌────────────────────────────────────────────────┐
│  S3 Origin                                      │
│                                                  │
│  DomainName: my-bucket.s3.amazonaws.com          │
│                                                  │
│  Access Control:                                 │
│  ├── OAC (recommended) — CloudFront signs        │
│  │   requests to S3 using SigV4                  │
│  ├── OAI (legacy) — Special CloudFront identity  │
│  └── Public bucket (not recommended)             │
│                                                  │
│  Use case: Static sites, media, downloads        │
└────────────────────────────────────────────────┘


ORIGIN TYPE 2: Custom Origin (HTTP server)
┌────────────────────────────────────────────────┐
│  Custom Origin                                   │
│                                                  │
│  DomainName: api.example.com                     │
│                                                  │
│  Settings:                                       │
│  ├── HTTPPort / HTTPSPort                        │
│  ├── OriginProtocolPolicy: https-only            │
│  ├── OriginSSLProtocols: TLSv1.2                 │
│  ├── OriginKeepaliveTimeout: 5s                  │
│  └── OriginReadTimeout: 30s                      │
│                                                  │
│  Use case: ALB, API Gateway, EC2, any HTTP       │
└────────────────────────────────────────────────┘
```

### Origin Groups — Failover

```
Origin Group: "high-availability"
├── Primary Origin:   S3 bucket us-east-1
├── Failover Origin:  S3 bucket us-west-2
└── Failover Criteria:
    ├── 500 (Internal Server Error)
    ├── 502 (Bad Gateway)
    ├── 503 (Service Unavailable)
    └── 504 (Gateway Timeout)

When primary returns a failover status code,
CloudFront automatically retries against the secondary origin.
```

---

## 4. Cache Behavior — How Caching Decisions Are Made

### Cache Key

The cache key determines whether two requests are treated as the same object:

```
DEFAULT cache key (minimal):
  URL path only
  Example: /images/logo.png

EXTENDED cache key (via Cache Policy):
  URL path
  + Selected query strings    (e.g., ?size=large&format=webp)
  + Selected headers          (e.g., Accept-Language)
  + Selected cookies          (e.g., session_prefs)

IMPORTANT: More items in cache key = lower cache hit ratio
           Only include what actually changes the response.
```

### Cache Policy vs Origin Request Policy

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                  │
│  Viewer Request                                                  │
│  ├── Query strings: ?size=large&tracking=abc123                  │
│  ├── Headers: Accept-Language, Authorization, User-Agent         │
│  └── Cookies: session_id, preferences                            │
│                                                                  │
│  ┌──────────────────────┐    ┌──────────────────────────┐       │
│  │  CACHE POLICY        │    │  ORIGIN REQUEST POLICY   │       │
│  │                      │    │                          │       │
│  │  Controls cache key  │    │  Controls what reaches   │       │
│  │                      │    │  your origin             │       │
│  │  Include in key:     │    │                          │       │
│  │  ├── size (QS)       │    │  Forward to origin:      │       │
│  │  └── Accept-Language │    │  ├── size (QS)           │       │
│  │                      │    │  ├── tracking (QS)       │       │
│  │  NOT in key:         │    │  ├── Authorization       │       │
│  │  ├── tracking (QS)   │    │  └── User-Agent          │       │
│  │  ├── Authorization   │    │                          │       │
│  │  └── User-Agent      │    │  NOT forwarded:          │       │
│  │                      │    │  └── session_id (cookie)  │       │
│  └──────────────────────┘    └──────────────────────────┘       │
│                                                                  │
│  Result: Two requests with same size + Accept-Language           │
│          but different tracking params → SAME cache entry        │
│          Origin still receives tracking + auth for processing    │
└─────────────────────────────────────────────────────────────────┘
```

### TTL (Time-to-Live) Hierarchy

```
Origin Response Headers take precedence (if present):
  Cache-Control: max-age=3600      → object cached for 1 hour
  Cache-Control: no-cache          → always revalidate with origin
  Cache-Control: no-store          → never cache

CloudFront TTL settings (fallback when origin doesn't set headers):
  MinTTL:     0 seconds   (minimum time in cache)
  DefaultTTL: 86400 (24h) (used when origin sends no Cache-Control)
  MaxTTL:     31536000 (1 year) (upper bound)

Resolution order:
  1. If origin sends Cache-Control: max-age=X
     → Actual TTL = clamp(X, MinTTL, MaxTTL)
  2. If origin sends no cache headers
     → Actual TTL = DefaultTTL
  3. If origin sends Cache-Control: no-store
     → Not cached (but MinTTL > 0 overrides this!)
```

---

## 5. Invalidation — Clearing the Cache

```
SCENARIO: You deployed new CSS but CloudFront serves the old version.

OPTION 1: Invalidation (force removal)
  aws cloudfront create-invalidation --paths "/css/*"
  ├── Takes 5-15 minutes to propagate globally
  ├── First 1,000 paths/month free, then $0.005 per path
  └── Use "/*" to invalidate everything (counts as 1 path)

OPTION 2: Versioned URLs (recommended)
  /css/styles.v2.css instead of /css/styles.css
  ├── Instantly available (new URL = new cache entry)
  ├── Free (no invalidation cost)
  ├── Old version remains cached for existing users
  └── Requires build pipeline to generate versioned URLs

OPTION 3: Wait for TTL expiry
  ├── Object naturally expires based on TTL settings
  └── Not suitable for urgent updates
```

---

## 6. Edge Computing — Functions at the Edge

CloudFront supports two types of edge functions:

```
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│  CloudFront Functions              Lambda@Edge               │
│  ────────────────────              ────────────               │
│                                                              │
│  Runs at: Edge locations (PoP)     Runs at: Regional Edge    │
│  Language: JavaScript only          Language: Node.js, Python │
│  Max duration: 1ms                  Max duration: 5-30s      │
│  Max memory: 2 MB                   Max memory: 128-10240 MB │
│  Max package: 10 KB                 Max package: 1-50 MB     │
│  Network access: No                 Network access: Yes      │
│  File system: No                    File system: Yes (/tmp)  │
│                                                              │
│  Use cases:                         Use cases:               │
│  ├── URL rewrites                   ├── Auth with external   │
│  ├── Header manipulation            │   service              │
│  ├── Cache key normalization        ├── Dynamic image resize │
│  ├── Simple redirects               ├── Server-side render   │
│  └── A/B testing (lightweight)      ├── Origin selection     │
│                                     └── Complex A/B testing  │
│                                                              │
│  Event types:                       Event types:             │
│  ├── viewer-request                 ├── viewer-request       │
│  └── viewer-response               ├── viewer-response      │
│                                     ├── origin-request       │
│                                     └── origin-response      │
└─────────────────────────────────────────────────────────────┘
```

### Event Flow with Functions

```
Viewer ──→ [viewer-request] ──→ Cache Lookup
                                    │
                              HIT? ─┤
                              │     │
                             YES    NO
                              │     │
                              ▼     ▼
                    [viewer-response]  [origin-request] ──→ Origin
                              │                               │
                              ▼                               ▼
                          Response              [origin-response]
                          to Viewer                       │
                                                          ▼
                                                [viewer-response]
                                                          │
                                                          ▼
                                                    Response
                                                    to Viewer
```

---

## 7. Security Features

### Access Control Methods

```
METHOD 1: Origin Access Control (OAC) — S3 origins
  ├── CloudFront signs requests to S3 using SigV4
  ├── S3 bucket policy allows only the CloudFront distribution
  ├── Users cannot bypass CloudFront to access S3 directly
  └── Recommended over legacy OAI

METHOD 2: Signed URLs
  ├── URL contains signature, expiry, key pair ID
  ├── Used for individual file access (downloads, media)
  ├── Can restrict by IP address and date/time
  └── Requires a trusted key group or AWS account key pair

METHOD 3: Signed Cookies
  ├── Cookie contains same policy info as signed URLs
  ├── Used for multiple files (e.g., HLS video segments)
  ├── User doesn't see policy in URL
  └── Useful when URL modification isn't possible

METHOD 4: Geo-Restriction
  ├── Whitelist: Only allow specific countries
  ├── Blacklist: Block specific countries
  └── Based on viewer's geographic location (IP-based)
```

---

## 8. LocalStack CloudFront Specifics

### How CloudFront Works in LocalStack

```
AWS CloudFront                          LocalStack CloudFront
──────────────                          ─────────────────────

Global edge network (600+ PoPs)         Local proxy (no actual edge caching)
  Content cached worldwide                Requests proxied to local origin

Domain: d111abc.cloudfront.net          Domain: <id>.cloudfront.localhost.localstack.cloud
  Globally routable                       Resolves to localhost

Real TLS with ACM certs                 Self-signed / LocalStack TLS
  Valid browser trust chain               May need to skip cert verification

Invalidation takes 5-15 min             Invalidation is instant (no real cache)

Lambda@Edge deploys globally            Lambda@Edge runs locally
  ~10 min deployment                      Instant (requires CLOUDFRONT_LAMBDA_EDGE=1)

Origin Access Control (OAC)             OAC supported
  S3 bucket policy enforced               Bucket policy not enforced by default
```

### LocalStack-Specific Features

```
CUSTOM DISTRIBUTION IDs (LocalStack only):
  Use the _custom_id_ tag when creating with create-distribution-with-tags
  to get a deterministic distribution ID (useful for testing/CI).

CUSTOM DOMAIN NAMES:
  Configure alternate domain names (CNAMEs) via local DNS
  to access distributions via custom URLs.

SUPPORTED APIS (subset):
  ✓ create-distribution
  ✓ get-distribution
  ✓ list-distributions
  ✓ update-distribution
  ✓ delete-distribution
  ✓ create-invalidation
  ✓ list-invalidations
  ✓ get-invalidation
  ✓ create-cloud-front-origin-access-identity
  ✓ create-distribution-with-tags (+ _custom_id_ tag)
  ✓ tag-resource / untag-resource / list-tags-for-resource
```

---

## 9. Common CloudFront Patterns

### Pattern 1: Static Website with S3

```
S3 Bucket (private)
    │
    ▼
CloudFront Distribution
├── Origin: my-bucket.s3.amazonaws.com
├── OAC: Secure S3 access
├── Default Root Object: index.html
├── Custom Error Page: 403 → /index.html (SPA routing)
└── Cache Behavior: * → S3 (cache everything)
```

### Pattern 2: API + Static Assets (Multi-Origin)

```
CloudFront Distribution
├── Origin 1: my-bucket.s3.amazonaws.com (static)
├── Origin 2: my-alb.us-east-1.elb.amazonaws.com (api)
│
├── Cache Behavior: /api/* → Origin 2
│   ├── Cache Policy: CachingDisabled
│   ├── Forward all headers, cookies, query strings
│   └── Allowed Methods: GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS
│
└── Default Behavior: * → Origin 1
    ├── Cache Policy: CachingOptimized
    └── Allowed Methods: GET, HEAD
```

### Pattern 3: Origin Failover

```
CloudFront Distribution
├── Origin 1 (Primary): S3 us-east-1
├── Origin 2 (Failover): S3 us-west-2
├── Origin Group: primary + failover on 500/502/503/504
└── Default Behavior → Origin Group
```
# DynamoDB — Service Flow & Architecture

---

## 1. Purpose of DynamoDB

Amazon DynamoDB is a fully managed **NoSQL key-value and document database** that delivers single-digit millisecond performance at any scale.

Its core responsibilities:

- **Key-value storage** — Store and retrieve items by primary key with predictable, low-latency performance.
- **Flexible schema** — Each item can have different attributes (no rigid column definitions). Only the primary key is enforced.
- **Automatic scaling** — Tables scale read/write capacity automatically based on traffic patterns.
- **Built-in replication** — Data is replicated across three availability zones within a region.
- **Event-driven integration** — DynamoDB Streams capture item-level changes for downstream processing.

### DynamoDB vs Relational Databases

```
Relational Database (SQL)                 DynamoDB (NoSQL)
─────────────────────────                 ────────────────────

Fixed schema                              Flexible schema
  CREATE TABLE orders (                     Only primary key is defined
    id INT PRIMARY KEY,                     Each item can have different
    name VARCHAR(100),                      attributes
    amount DECIMAL                        
  );                                      

Normalized data (JOINs)                   Denormalized data (single table)
  SELECT * FROM orders                      get-item by key → entire entity
  JOIN customers ON ...                     No JOINs — design for access patterns
  JOIN products ON ...                    

Vertical scaling                          Horizontal scaling
  Bigger server                             More partitions (automatic)

ACID transactions                         ACID on single item (eventual on table)
                                          Transactions available for multi-item
```

---

## 2. DynamoDB Data Model — Deep Dive

### Primary Key Types

Every DynamoDB table requires a primary key. There are exactly two options:

```
OPTION 1: Simple Primary Key (Partition Key only)

┌─────────────────────────────────────────┐
│  Table: users                            │
│                                          │
│  Partition Key (PK): userId              │
│                                          │
│  ┌──────────┬──────────┬───────────┐    │
│  │ userId   │ name     │ email     │    │
│  ├──────────┼──────────┼───────────┤    │
│  │ U-001    │ Alice    │ a@ex.com  │    │
│  │ U-002    │ Bob      │ b@ex.com  │    │
│  │ U-003    │ Charlie  │ c@ex.com  │    │
│  └──────────┴──────────┴───────────┘    │
│                                          │
│  Each userId MUST be unique.             │
│  Access: get-item(userId = "U-001")      │
└─────────────────────────────────────────┘


OPTION 2: Composite Primary Key (Partition Key + Sort Key)

┌──────────────────────────────────────────────────────────┐
│  Table: orders                                            │
│                                                           │
│  Partition Key (PK): customerId                           │
│  Sort Key (SK): orderId                                   │
│                                                           │
│  ┌────────────┬──────────┬──────────┬──────────┐         │
│  │ customerId │ orderId  │ item     │ amount   │         │
│  ├────────────┼──────────┼──────────┼──────────┤         │
│  │ C-001      │ ORD-001  │ Laptop   │ 1299.99  │         │
│  │ C-001      │ ORD-002  │ Mouse    │ 49.99    │         │
│  │ C-001      │ ORD-003  │ Keyboard │ 89.99    │         │
│  │ C-002      │ ORD-004  │ Monitor  │ 599.99   │         │
│  │ C-002      │ ORD-005  │ Webcam   │ 79.99    │         │
│  └────────────┴──────────┴──────────┴──────────┘         │
│                                                           │
│  Partition Key groups related items.                      │
│  Sort Key orders items within the partition.              │
│  Combination of PK + SK MUST be unique.                   │
│                                                           │
│  Access patterns:                                         │
│  get-item(customerId="C-001", orderId="ORD-001")         │
│  query(customerId="C-001")  → all orders for C-001       │
│  query(customerId="C-001", orderId begins_with "ORD-00") │
└──────────────────────────────────────────────────────────┘
```

### How Partitioning Works

```
Table: orders
                    ┌─────────────────┐
                    │  DynamoDB        │
                    │  routes by       │
                    │  hash(PK)        │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
     ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
     │ Partition 1  │ │ Partition 2  │ │ Partition 3  │
     │              │ │              │ │              │
     │ C-001: ORD-1 │ │ C-002: ORD-4 │ │ C-003: ORD-6 │
     │ C-001: ORD-2 │ │ C-002: ORD-5 │ │ C-003: ORD-7 │
     │ C-001: ORD-3 │ │              │ │              │
     └──────────────┘ └──────────────┘ └──────────────┘

     Items with same PK → same partition (sorted by SK)
     Different PKs → may land in different partitions
     Each partition: up to 10 GB, 3000 RCU, 1000 WCU
```

---

## 3. DynamoDB Attribute Types

| Type Code | Name | Example | Description |
|---|---|---|---|
| `S` | String | `"Alice"` | UTF-8 text |
| `N` | Number | `"1299.99"` | Numeric (sent as string, treated as number) |
| `B` | Binary | `base64data` | Binary data (images, compressed) |
| `BOOL` | Boolean | `true` / `false` | Boolean |
| `NULL` | Null | `true` | Null value |
| `SS` | String Set | `["red", "blue"]` | Unordered set of unique strings |
| `NS` | Number Set | `["1", "2", "3"]` | Unordered set of unique numbers |
| `L` | List | `[{"S": "a"}, {"N": "1"}]` | Ordered list (mixed types) |
| `M` | Map | `{"name": {"S": "Alice"}}` | Nested key-value (JSON-like) |

### Item Structure Example

```json
{
  "customerId": {"S": "C-001"},
  "orderId":    {"S": "ORD-001"},
  "item":       {"S": "Laptop Pro"},
  "amount":     {"N": "1299.99"},
  "quantity":   {"N": "1"},
  "tags":       {"SS": ["electronics", "premium"]},
  "shipping": {
    "M": {
      "address":  {"S": "123 Main St"},
      "city":     {"S": "Seattle"},
      "zipCode":  {"S": "98101"}
    }
  },
  "isPrime":    {"BOOL": true},
  "giftNote":   {"NULL": true},
  "createdAt":  {"S": "2026-02-10T00:00:00Z"}
}
```

---

## 4. Query vs Scan — The Critical Distinction

### Query (Efficient — uses index)

```
query(customerId = "C-001")

DynamoDB:
  1. Hash "C-001" → find partition
  2. Read items sorted by SK within that partition
  3. Return matching items

Cost: Reads ONLY the items in the target partition
Time: Milliseconds regardless of table size
```

### Scan (Expensive — reads entire table)

```
scan(filter: amount > 100)

DynamoDB:
  1. Read EVERY item in EVERY partition
  2. Apply filter AFTER reading
  3. Return matching items
  4. Charges you for ALL items read (not just matches)

Cost: Reads ENTIRE table, then filters
Time: Grows linearly with table size
```

```
Table size: 1,000,000 items

Query (PK = "C-001"):     reads ~50 items    → fast, cheap
Scan (amount > 100):      reads 1,000,000    → slow, expensive
                           returns ~200,000   → but you paid for all 1M
```

**Rule of thumb:** If you find yourself writing `scan` in production, you probably need a secondary index.

---

## 5. Secondary Indexes — GSI and LSI

### Global Secondary Index (GSI)

A GSI creates a **completely new partition/sort key combination** on the same table data.

```
Base Table:                          GSI: orders-by-status
PK: customerId                       PK: status
SK: orderId                          SK: createdAt

┌────────────┬──────────┐            ┌───────────┬─────────────────┐
│ customerId │ orderId  │            │ status    │ createdAt       │
├────────────┼──────────┤    ───►    ├───────────┼─────────────────┤
│ C-001      │ ORD-001  │            │ pending   │ 2026-02-09      │
│ C-001      │ ORD-002  │            │ pending   │ 2026-02-10      │
│ C-002      │ ORD-003  │            │ shipped   │ 2026-02-08      │
└────────────┴──────────┘            │ shipped   │ 2026-02-10      │
                                     └───────────┴─────────────────┘

Now you can:
  query(status = "pending")  → all pending orders, sorted by date
  
Without GSI, this would require a full table scan.
```

**GSI Rules:**
- Can be added to an existing table at any time.
- Has its own provisioned capacity (separate from base table).
- Supports eventual consistency only (not strong consistency).
- Up to 20 GSIs per table.
- PK and SK can be any attributes (not just base table keys).

### Local Secondary Index (LSI)

An LSI uses the **same partition key** as the base table but a **different sort key**.

```
Base Table:                          LSI: orders-by-amount
PK: customerId                       PK: customerId (same!)
SK: orderId                          SK: amount (different!)

Query on base table:                 Query on LSI:
  customerId = "C-001"                 customerId = "C-001"
  ordered by orderId                   ordered by amount

Use case: "Show me C-001's orders sorted by price"
```

**LSI Rules:**
- Must be defined at table creation (cannot be added later).
- Same partition key as base table, different sort key.
- Supports strong consistency.
- Up to 5 LSIs per table.
- Shares capacity with base table.

### GSI vs LSI Decision Matrix

| Aspect | GSI | LSI |
|---|---|---|
| Partition Key | Any attribute | Same as base table |
| Sort Key | Any attribute | Different from base table |
| Added after creation | Yes | No (must define at creation) |
| Consistency | Eventual only | Strong or eventual |
| Capacity | Own (separate) | Shared with base table |
| Max per table | 20 | 5 |
| Use when | Need entirely new access pattern | Need alternative sort within same partition |

---

## 6. Capacity Modes

### On-Demand Mode

```
No capacity planning needed.
DynamoDB scales instantly.
Pay per request.

Best for: Unpredictable traffic, new applications, development.
Cost: ~$1.25 per million write request units
      ~$0.25 per million read request units
```

### Provisioned Mode

```
You specify Read Capacity Units (RCU) and Write Capacity Units (WCU).

1 RCU = 1 strongly consistent read/sec for items up to 4 KB
        2 eventually consistent reads/sec for items up to 4 KB

1 WCU = 1 write/sec for items up to 1 KB

Best for: Predictable traffic, cost optimization.
Can enable auto-scaling to adjust RCU/WCU based on load.
```

---

## 7. DynamoDB Streams

Streams capture item-level changes in real time:

```
┌─────────────────┐         ┌──────────────────────┐
│   DynamoDB      │  change │   DynamoDB Stream     │
│   Table         │────────►│                       │
│                 │         │  ┌─────────────────┐  │
│  PUT item       │         │  │ INSERT: new item│  │
│  UPDATE item    │         │  │ MODIFY: old+new │  │
│  DELETE item    │         │  │ REMOVE: old item│  │
│                 │         │  └─────────────────┘  │
└─────────────────┘         └──────────┬───────────┘
                                       │
                                       ▼
                              Lambda Event Source Mapping
                              (processes changes in real time)
```

### Stream View Types

| View Type | Contains | Use Case |
|---|---|---|
| `KEYS_ONLY` | Only the key attributes | Lightweight triggers |
| `NEW_IMAGE` | Full item after change | Process current state |
| `OLD_IMAGE` | Full item before change | Audit / rollback |
| `NEW_AND_OLD_IMAGES` | Both before and after | Diff detection, compliance |

---

## 8. Consistency Models

```
EVENTUALLY CONSISTENT (default):
  Write ──► DynamoDB ──► Replicate across 3 AZs (takes ~milliseconds)
  Read  ──► May hit a replica that hasn't received the latest write
  Result: Might read stale data for a brief window
  Cost: 1 RCU = 2 reads/sec (half price)

STRONGLY CONSISTENT:
  Read  ──► DynamoDB ensures the latest write is reflected
  Result: Always returns the most recent data
  Cost: 1 RCU = 1 read/sec (full price)
  Limitation: Not available on GSIs
```

---

## 9. Time to Live (TTL)

TTL automatically deletes expired items at no additional cost:

```
Item: { userId: "U-001", sessionId: "S-100", expiresAt: 1707600000 }
                                                        │
                                              Unix epoch timestamp
                                              (seconds since 1970-01-01)

When current time > expiresAt:
  DynamoDB marks item for deletion
  Item deleted within 48 hours (not instant)
  Deletion appears in DynamoDB Streams (if enabled)
  
Use cases: Session management, temporary tokens, log expiry
```

---

## 10. DynamoDB Transactions

Multi-item ACID transactions across tables:

```
TransactWriteItems:
  ┌─────────────────────────────────────────────────┐
  │  Operation 1: Put order in "orders" table        │
  │  Operation 2: Update inventory in "products"     │
  │  Operation 3: Write audit log to "audit"         │
  │                                                   │
  │  ALL succeed together OR ALL fail together        │
  │  (no partial writes)                              │
  └─────────────────────────────────────────────────┘

TransactGetItems:
  Read multiple items atomically (consistent snapshot)
  
Limit: 100 items per transaction
Cost: 2x the capacity units of non-transactional operations
```

---

## 11. DynamoDB in LocalStack

| Aspect | LocalStack Behavior |
|---|---|
| **Table ARN Format** | `arn:aws:dynamodb:us-east-1:000000000000:table/{table-name}` |
| **On-Demand Mode** | Supported (billing mode `PAY_PER_REQUEST`) |
| **Provisioned Mode** | Supported (RCU/WCU stored but not enforced) |
| **GSI** | Fully supported (create with table or add later) |
| **LSI** | Fully supported (must create with table) |
| **Streams** | Fully supported (all 4 view types) |
| **TTL** | Supported (expiration behavior may differ slightly) |
| **Transactions** | Supported (`transact-write-items`, `transact-get-items`) |
| **Batch Operations** | `batch-write-item`, `batch-get-item` supported |
| **Query / Scan** | Fully supported with all operators |
| **Condition Expressions** | Fully supported |
| **Projection Expressions** | Fully supported |
| **Filter Expressions** | Fully supported |
| **PartiQL** | Supported (SQL-like syntax for DynamoDB) |

> **Key Note:** LocalStack DynamoDB is fully functional. Data persists for the lifetime of the LocalStack container. Queries, scans, indexes, streams, and transactions all work as expected.

---

## 12. Integration with Other AWS Services

| Service | Direction | How It Connects |
|---|---|---|
| **Lambda** | Lambda → DynamoDB | Lambda reads/writes items using AWS SDK (most common pattern). |
| **Lambda** | DynamoDB Streams → Lambda | Event Source Mapping triggers Lambda on item changes. |
| **API Gateway** | API GW → DynamoDB | Direct integration via VTL mapping templates (no Lambda needed). |
| **S3** | DynamoDB → S3 | Export table data to S3 for analytics. |
| **CloudWatch** | DynamoDB → CloudWatch | Table metrics (throttling, capacity, latency) auto-published. |

---

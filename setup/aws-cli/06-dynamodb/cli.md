# DynamoDB — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** DynamoDB is fully independent. No IAM, Lambda, or other services are required. Every command in this file is self-contained.

---

## PART A — Table Creation

---

### Step 1 — Create the `orders` Table (Composite Key + GSI + LSI + Stream)

```bash
awslocal dynamodb create-table \
  --table-name orders \
  --attribute-definitions \
    AttributeName=customerId,AttributeType=S \
    AttributeName=orderId,AttributeType=S \
    AttributeName=status,AttributeType=S \
    AttributeName=createdAt,AttributeType=S \
    AttributeName=amount,AttributeType=N \
  --key-schema \
    AttributeName=customerId,KeyType=HASH \
    AttributeName=orderId,KeyType=RANGE \
  --global-secondary-indexes '[
    {
      "IndexName": "orders-by-status",
      "KeySchema": [
        {"AttributeName": "status", "KeyType": "HASH"},
        {"AttributeName": "createdAt", "KeyType": "RANGE"}
      ],
      "Projection": {"ProjectionType": "ALL"}
    }
  ]' \
  --local-secondary-indexes '[
    {
      "IndexName": "orders-by-date",
      "KeySchema": [
        {"AttributeName": "customerId", "KeyType": "HASH"},
        {"AttributeName": "createdAt", "KeyType": "RANGE"}
      ],
      "Projection": {"ProjectionType": "ALL"}
    },
    {
      "IndexName": "orders-by-amount",
      "KeySchema": [
        {"AttributeName": "customerId", "KeyType": "HASH"},
        {"AttributeName": "amount", "KeyType": "RANGE"}
      ],
      "Projection": {"ProjectionType": "ALL"}
    }
  ]' \
  --billing-mode PAY_PER_REQUEST \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES
```

**What this does:**
Creates the `orders` table with a production-grade configuration:
- **Composite primary key** — `customerId` (partition) + `orderId` (sort) enables both single-item lookups and per-customer queries.
- **GSI `orders-by-status`** — Enables querying all orders by status (e.g., "all pending orders") sorted by creation date. Without this, finding orders by status would require a full table scan.
- **LSI `orders-by-date`** — Enables per-customer queries sorted by date instead of orderId.
- **LSI `orders-by-amount`** — Enables per-customer queries sorted by amount (e.g., "show me C-001's most expensive orders").
- **On-demand billing** — No capacity planning needed for development.
- **DynamoDB Streams** — Captures every change (insert, update, delete) with both old and new item images. Used by Lambda Event Source Mappings for real-time processing.

**Verification:**

```bash
awslocal dynamodb describe-table \
  --table-name orders
```

**Expected Output (key sections):**

```json
{
    "Table": {
        "TableName": "orders",
        "TableStatus": "ACTIVE",
        "KeySchema": [
            {"AttributeName": "customerId", "KeyType": "HASH"},
            {"AttributeName": "orderId", "KeyType": "RANGE"}
        ],
        "BillingModeSummary": {"BillingMode": "PAY_PER_REQUEST"},
        "GlobalSecondaryIndexes": [
            {"IndexName": "orders-by-status", "IndexStatus": "ACTIVE"}
        ],
        "LocalSecondaryIndexes": [
            {"IndexName": "orders-by-date"},
            {"IndexName": "orders-by-amount"}
        ],
        "StreamSpecification": {
            "StreamEnabled": true,
            "StreamViewType": "NEW_AND_OLD_IMAGES"
        },
        "LatestStreamArn": "arn:aws:dynamodb:us-east-1:000000000000:table/orders/stream/..."
    }
}
```

> **Save** the `LatestStreamArn` value — it's used for Lambda Event Source Mappings.

---

### Step 2 — Create the `sessions` Table (Simple Key)

```bash
awslocal dynamodb create-table \
  --table-name sessions \
  --attribute-definitions \
    AttributeName=sessionId,AttributeType=S \
  --key-schema \
    AttributeName=sessionId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

**What this does:**
Creates a simple key-value table for session management. No sort key, no indexes — just fast lookups by `sessionId`.

**Verification:**

```bash
awslocal dynamodb describe-table \
  --table-name sessions
```

---

### Step 3 — Enable TTL on Both Tables

```bash
awslocal dynamodb update-time-to-live \
  --table-name orders \
  --time-to-live-specification Enabled=true,AttributeName=expiresAt
```

```bash
awslocal dynamodb update-time-to-live \
  --table-name sessions \
  --time-to-live-specification Enabled=true,AttributeName=expiresAt
```

**What this does:**
Enables automatic item expiration on both tables. Any item with an `expiresAt` attribute (Unix epoch in seconds) will be automatically deleted after that timestamp passes. TTL deletions are free and appear in DynamoDB Streams.

**Verification:**

```bash
awslocal dynamodb describe-time-to-live \
  --table-name orders
```

**Expected Output:**

```json
{
    "TimeToLiveDescription": {
        "TimeToLiveStatus": "ENABLED",
        "AttributeName": "expiresAt"
    }
}
```

---

## PART B — Write Operations

---

### Step 4 — Put a Single Item

```bash
awslocal dynamodb put-item \
  --table-name orders \
  --item '{
    "customerId": {"S": "C-001"},
    "orderId": {"S": "ORD-2026-001"},
    "item": {"S": "Laptop Pro"},
    "amount": {"N": "1299.99"},
    "quantity": {"N": "1"},
    "status": {"S": "pending"},
    "createdAt": {"S": "2026-02-10T10:00:00Z"},
    "tags": {"SS": ["electronics", "premium"]},
    "shipping": {"M": {
      "address": {"S": "123 Main St"},
      "city": {"S": "Seattle"},
      "zipCode": {"S": "98101"}
    }}
  }'
```

**What this does:**
Writes a single item to the `orders` table. This item demonstrates multiple DynamoDB types: String (S), Number (N), String Set (SS), and Map (M). If an item with the same `customerId` + `orderId` already exists, it is fully replaced.

**Verification:**

```bash
awslocal dynamodb get-item \
  --table-name orders \
  --key '{"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}}'
```

**Expected Output:**

```json
{
    "Item": {
        "customerId": {"S": "C-001"},
        "orderId": {"S": "ORD-2026-001"},
        "item": {"S": "Laptop Pro"},
        "amount": {"N": "1299.99"},
        "quantity": {"N": "1"},
        "status": {"S": "pending"},
        "createdAt": {"S": "2026-02-10T10:00:00Z"},
        "tags": {"SS": ["electronics", "premium"]},
        "shipping": {"M": {
            "address": {"S": "123 Main St"},
            "city": {"S": "Seattle"},
            "zipCode": {"S": "98101"}
        }}
    }
}
```

---

### Step 5 — Batch Write Items (Load Test Data)

```bash
awslocal dynamodb batch-write-item \
  --request-items '{
    "orders": [
      {
        "PutRequest": {
          "Item": {
            "customerId": {"S": "C-001"},
            "orderId": {"S": "ORD-2026-002"},
            "item": {"S": "Wireless Mouse"},
            "amount": {"N": "49.99"},
            "quantity": {"N": "2"},
            "status": {"S": "shipped"},
            "createdAt": {"S": "2026-02-09T14:30:00Z"},
            "tags": {"SS": ["accessories"]}
          }
        }
      },
      {
        "PutRequest": {
          "Item": {
            "customerId": {"S": "C-001"},
            "orderId": {"S": "ORD-2026-003"},
            "item": {"S": "Mechanical Keyboard"},
            "amount": {"N": "89.99"},
            "quantity": {"N": "1"},
            "status": {"S": "delivered"},
            "createdAt": {"S": "2026-02-08T09:15:00Z"},
            "tags": {"SS": ["accessories", "premium"]}
          }
        }
      },
      {
        "PutRequest": {
          "Item": {
            "customerId": {"S": "C-002"},
            "orderId": {"S": "ORD-2026-004"},
            "item": {"S": "4K Monitor"},
            "amount": {"N": "599.99"},
            "quantity": {"N": "1"},
            "status": {"S": "pending"},
            "createdAt": {"S": "2026-02-10T11:00:00Z"},
            "tags": {"SS": ["electronics", "premium"]}
          }
        }
      },
      {
        "PutRequest": {
          "Item": {
            "customerId": {"S": "C-002"},
            "orderId": {"S": "ORD-2026-005"},
            "item": {"S": "USB-C Cable"},
            "amount": {"N": "12.99"},
            "quantity": {"N": "5"},
            "status": {"S": "shipped"},
            "createdAt": {"S": "2026-02-09T16:45:00Z"},
            "tags": {"SS": ["accessories"]}
          }
        }
      }
    ]
  }'
```

**What this does:**
Writes 4 items in a single API call (batch maximum is 25). Items span two customers (`C-001`, `C-002`) with different statuses (`shipped`, `delivered`, `pending`) to enable meaningful query testing in later steps.

**Verification:**

```bash
awslocal dynamodb scan \
  --table-name orders \
  --select COUNT
```

**Expected Output:**

```json
{
    "Count": 5,
    "ScannedCount": 5
}
```

---

### Step 6 — Put a Session Item (with TTL)

```bash
awslocal dynamodb put-item \
  --table-name sessions \
  --item '{
    "sessionId": {"S": "sess-abc-123"},
    "userId": {"S": "U-001"},
    "createdAt": {"S": "2026-02-10T10:00:00Z"},
    "expiresAt": {"N": "1739404800"},
    "userAgent": {"S": "Mozilla/5.0"},
    "isActive": {"BOOL": true}
  }'
```

**What this does:**
Writes a session item with an `expiresAt` TTL attribute. The value `1739404800` is a Unix timestamp. DynamoDB will automatically delete this item after that time (with some delay).

**Verification:**

```bash
awslocal dynamodb get-item \
  --table-name sessions \
  --key '{"sessionId": {"S": "sess-abc-123"}}'
```

---

## PART C — Read Operations (Query and Scan)

---

### Step 7 — Query All Orders for a Customer (Base Table)

```bash
awslocal dynamodb query \
  --table-name orders \
  --key-condition-expression "customerId = :cid" \
  --expression-attribute-values '{":cid": {"S": "C-001"}}'
```

**What this does:**
Queries the base table for all orders belonging to customer `C-001`. This reads only the items in the `C-001` partition — it does NOT scan the entire table. Results are sorted by `orderId` (sort key) in ascending order.

**Expected Output:**

```json
{
    "Items": [
        {"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}, "item": {"S": "Laptop Pro"}, ...},
        {"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-002"}, "item": {"S": "Wireless Mouse"}, ...},
        {"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-003"}, "item": {"S": "Mechanical Keyboard"}, ...}
    ],
    "Count": 3,
    "ScannedCount": 3
}
```

---

### Step 8 — Query with Sort Key Condition

```bash
awslocal dynamodb query \
  --table-name orders \
  --key-condition-expression "customerId = :cid AND orderId >= :oid" \
  --expression-attribute-values '{
    ":cid": {"S": "C-001"},
    ":oid": {"S": "ORD-2026-002"}
  }'
```

**What this does:**
Queries customer `C-001`'s orders where `orderId` is >= `ORD-2026-002`. Sort key conditions support `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, and `begins_with`.

**Expected Output:** Returns `ORD-2026-002` and `ORD-2026-003` (2 items).

---

### Step 9 — Query the GSI (Orders by Status)

```bash
awslocal dynamodb query \
  --table-name orders \
  --index-name orders-by-status \
  --key-condition-expression "#s = :status" \
  --expression-attribute-names '{"#s": "status"}' \
  --expression-attribute-values '{":status": {"S": "pending"}}'
```

**What this does:**
Queries the `orders-by-status` GSI for all pending orders across ALL customers, sorted by `createdAt`. The `#s` alias is required because `status` is a DynamoDB reserved word.

**Expected Output:**

```json
{
    "Items": [
        {"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}, "status": {"S": "pending"}, ...},
        {"customerId": {"S": "C-002"}, "orderId": {"S": "ORD-2026-004"}, "status": {"S": "pending"}, ...}
    ],
    "Count": 2
}
```

---

### Step 10 — Query the LSI (Customer Orders by Date)

```bash
awslocal dynamodb query \
  --table-name orders \
  --index-name orders-by-date \
  --key-condition-expression "customerId = :cid" \
  --expression-attribute-values '{":cid": {"S": "C-001"}}' \
  --scan-index-forward false
```

**What this does:**
Queries customer `C-001`'s orders using the `orders-by-date` LSI, sorted by `createdAt` in **descending** order (`--scan-index-forward false`). This returns the most recent orders first.

**Expected Output:** C-001's 3 orders sorted newest → oldest.

---

### Step 11 — Query the LSI (Customer Orders by Amount)

```bash
awslocal dynamodb query \
  --table-name orders \
  --index-name orders-by-amount \
  --key-condition-expression "customerId = :cid AND amount > :min" \
  --expression-attribute-values '{
    ":cid": {"S": "C-001"},
    ":min": {"N": "50"}
  }'
```

**What this does:**
Queries the `orders-by-amount` LSI for customer `C-001`'s orders above $50. Returns items sorted by amount ascending.

**Expected Output:** Returns `ORD-2026-003` ($89.99) and `ORD-2026-001` ($1299.99).

---

### Step 12 — Query with Filter Expression

```bash
awslocal dynamodb query \
  --table-name orders \
  --key-condition-expression "customerId = :cid" \
  --filter-expression "contains(item, :keyword)" \
  --expression-attribute-values '{
    ":cid": {"S": "C-001"},
    ":keyword": {"S": "Mouse"}
  }'
```

**What this does:**
Queries C-001's orders (3 items read from partition), then applies a post-read filter to return only items containing "Mouse" in the `item` attribute. Note that DynamoDB reads all 3 items and charges for all 3, even though only 1 matches the filter.

**Expected Output:** `Count: 1` (Wireless Mouse), `ScannedCount: 3`.

---

### Step 13 — Query with Projection Expression

```bash
awslocal dynamodb query \
  --table-name orders \
  --key-condition-expression "customerId = :cid" \
  --projection-expression "orderId, item, amount" \
  --expression-attribute-values '{":cid": {"S": "C-001"}}'
```

**What this does:**
Returns only the specified attributes (`orderId`, `item`, `amount`) instead of the full items. Reduces data transfer and response size.

**Expected Output:**

```json
{
    "Items": [
        {"orderId": {"S": "ORD-2026-001"}, "item": {"S": "Laptop Pro"}, "amount": {"N": "1299.99"}},
        {"orderId": {"S": "ORD-2026-002"}, "item": {"S": "Wireless Mouse"}, "amount": {"N": "49.99"}},
        {"orderId": {"S": "ORD-2026-003"}, "item": {"S": "Mechanical Keyboard"}, "amount": {"N": "89.99"}}
    ]
}
```

---

### Step 14 — Scan with Filter (Full Table)

```bash
awslocal dynamodb scan \
  --table-name orders \
  --filter-expression "amount > :min" \
  --expression-attribute-values '{":min": {"N": "100"}}'
```

**What this does:**
Scans the **entire** table, reads every item, then filters for items with amount > 100. In production, avoid scans on large tables — use queries with indexes instead.

**Expected Output:** Returns Laptop Pro ($1299.99) and 4K Monitor ($599.99). `ScannedCount: 5`, `Count: 2`.

---

## PART D — Update and Delete Operations

---

### Step 15 — Update an Item (Change Status)

```bash
awslocal dynamodb update-item \
  --table-name orders \
  --key '{"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}}' \
  --update-expression "SET #s = :newStatus, updatedAt = :ts" \
  --expression-attribute-names '{"#s": "status"}' \
  --expression-attribute-values '{
    ":newStatus": {"S": "shipped"},
    ":ts": {"S": "2026-02-10T15:00:00Z"}
  }' \
  --return-values ALL_NEW
```

**What this does:**
Updates the `status` to "shipped" and adds an `updatedAt` attribute. The `SET` expression can add new attributes or modify existing ones. `--return-values ALL_NEW` returns the complete item after the update.

**Expected Output:**

```json
{
    "Attributes": {
        "customerId": {"S": "C-001"},
        "orderId": {"S": "ORD-2026-001"},
        "status": {"S": "shipped"},
        "updatedAt": {"S": "2026-02-10T15:00:00Z"},
        ...
    }
}
```

---

### Step 16 — Conditional Update (Optimistic Locking)

```bash
awslocal dynamodb update-item \
  --table-name orders \
  --key '{"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}}' \
  --update-expression "SET #s = :newStatus" \
  --condition-expression "#s = :expectedStatus" \
  --expression-attribute-names '{"#s": "status"}' \
  --expression-attribute-values '{
    ":newStatus": {"S": "delivered"},
    ":expectedStatus": {"S": "shipped"}
  }' \
  --return-values ALL_NEW
```

**What this does:**
Updates status to "delivered" **only if** the current status is "shipped". If another process already changed the status, this fails with `ConditionalCheckFailedException`. This is the standard pattern for optimistic concurrency control.

**Expected Output:** Item with `status: "delivered"` (or error if condition fails).

---

### Step 17 — Atomic Counter (Increment Quantity)

```bash
awslocal dynamodb update-item \
  --table-name orders \
  --key '{"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-002"}}' \
  --update-expression "SET quantity = quantity + :inc" \
  --expression-attribute-values '{":inc": {"N": "3"}}' \
  --return-values ALL_NEW
```

**What this does:**
Atomically increments the `quantity` by 3. This is thread-safe — even with concurrent updates, DynamoDB guarantees no lost increments.

**Expected Output:** `"quantity": {"N": "5"}` (was 2, now 5).

---

### Step 18 — Add to a Set

```bash
awslocal dynamodb update-item \
  --table-name orders \
  --key '{"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}}' \
  --update-expression "ADD tags :newTags" \
  --expression-attribute-values '{":newTags": {"SS": ["urgent", "holiday-sale"]}}' \
  --return-values ALL_NEW
```

**What this does:**
Adds two new values to the `tags` String Set. `ADD` on a set performs a union — existing values are preserved, duplicates are ignored.

**Expected Output:** `"tags": {"SS": ["electronics", "holiday-sale", "premium", "urgent"]}`.

---

### Step 19 — Delete an Item

```bash
awslocal dynamodb delete-item \
  --table-name orders \
  --key '{"customerId": {"S": "C-002"}, "orderId": {"S": "ORD-2026-005"}}' \
  --return-values ALL_OLD
```

**What this does:**
Permanently removes the USB-C Cable order. `--return-values ALL_OLD` returns the item as it was before deletion — useful for audit logging.

**Verification:**

```bash
awslocal dynamodb scan \
  --table-name orders \
  --select COUNT
```

**Expected Output:** `"Count": 4` (was 5, one deleted).

---

## PART E — Transactions

---

### Step 20 — Transactional Write (Multi-Item Atomic Operation)

```bash
awslocal dynamodb transact-write-items \
  --transact-items '[
    {
      "Put": {
        "TableName": "orders",
        "Item": {
          "customerId": {"S": "C-003"},
          "orderId": {"S": "ORD-2026-006"},
          "item": {"S": "Tablet"},
          "amount": {"N": "449.99"},
          "quantity": {"N": "1"},
          "status": {"S": "pending"},
          "createdAt": {"S": "2026-02-10T16:00:00Z"}
        }
      }
    },
    {
      "Update": {
        "TableName": "sessions",
        "Key": {"sessionId": {"S": "sess-abc-123"}},
        "UpdateExpression": "SET lastOrderId = :oid",
        "ExpressionAttributeValues": {":oid": {"S": "ORD-2026-006"}}
      }
    }
  ]'
```

**What this does:**
Atomically performs two operations across two tables: inserts a new order in `orders` AND updates the session in `sessions`. Both succeed together or both fail. No partial writes.

**Verification:**

```bash
awslocal dynamodb get-item \
  --table-name orders \
  --key '{"customerId": {"S": "C-003"}, "orderId": {"S": "ORD-2026-006"}}'
```

```bash
awslocal dynamodb get-item \
  --table-name sessions \
  --key '{"sessionId": {"S": "sess-abc-123"}}' \
  --projection-expression "lastOrderId"
```

**Expected:** Both items reflect the transacted changes.

---

## PART F — Streams

---

### Step 21 — Describe the Stream

```bash
awslocal dynamodbstreams describe-stream \
  --stream-arn "$(awslocal dynamodb describe-table --table-name orders  --query 'Table.LatestStreamArn' --output text)"
```

**What this does:**
Retrieves stream metadata including shard information. The inner command dynamically fetches the stream ARN from the table description.

**Expected Output:**

```json
{
    "StreamDescription": {
        "StreamArn": "arn:aws:dynamodb:us-east-1:000000000000:table/orders/stream/...",
        "StreamStatus": "ENABLED",
        "StreamViewType": "NEW_AND_OLD_IMAGES",
        "Shards": [
            {
                "ShardId": "shardId-00000...",
                "SequenceNumberRange": {"StartingSequenceNumber": "..."}
            }
        ]
    }
}
```

---

### Step 22 — Read Stream Records

Get a shard iterator and read the change events:

```bash
STREAM_ARN=$(awslocal dynamodb describe-table --table-name orders  --query 'Table.LatestStreamArn' --output text)

SHARD_ID=$(awslocal dynamodbstreams describe-stream --stream-arn "$STREAM_ARN"  --query 'StreamDescription.Shards[0].ShardId' --output text)

ITERATOR=$(awslocal dynamodbstreams get-shard-iterator --stream-arn "$STREAM_ARN" --shard-id "$SHARD_ID" --shard-iterator-type TRIM_HORIZON  --query 'ShardIterator' --output text)

awslocal dynamodbstreams get-records \
  --shard-iterator "$ITERATOR"
```

**What this does:**
Reads all change records from the beginning of the stream (`TRIM_HORIZON`). Each record contains the event type (`INSERT`, `MODIFY`, `REMOVE`) and the item images based on the stream view type.

**Expected Output (partial):**

```json
{
    "Records": [
        {
            "eventName": "INSERT",
            "dynamodb": {
                "Keys": {"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}},
                "NewImage": { ... },
                "OldImage": null
            }
        },
        {
            "eventName": "MODIFY",
            "dynamodb": {
                "Keys": {"customerId": {"S": "C-001"}, "orderId": {"S": "ORD-2026-001"}},
                "NewImage": {"status": {"S": "delivered"}, ...},
                "OldImage": {"status": {"S": "pending"}, ...}
            }
        }
    ]
}
```

---

## PART G — Table Management and Audit

---

### Step 23 — Tag the Tables

```bash
awslocal dynamodb tag-resource \
  --resource-arn arn:aws:dynamodb:us-east-1:000000000000:table/orders \
  --tags '[
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "order-service"}
  ]'
```

```bash
awslocal dynamodb tag-resource \
  --resource-arn arn:aws:dynamodb:us-east-1:000000000000:table/sessions \
  --tags '[
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "auth-service"}
  ]'
```

**What this does:**
Adds metadata tags to both tables.

**Verification:**

```bash
awslocal dynamodb list-tags-of-resource \
  --resource-arn arn:aws:dynamodb:us-east-1:000000000000:table/orders
```

---

### Step 24 — Add a GSI to an Existing Table

```bash
awslocal dynamodb update-table \
  --table-name orders \
  --attribute-definitions AttributeName=item,AttributeType=S \
  --global-secondary-index-updates '[
    {
      "Create": {
        "IndexName": "orders-by-item",
        "KeySchema": [
          {"AttributeName": "item", "KeyType": "HASH"}
        ],
        "Projection": {"ProjectionType": "ALL"}
      }
    }
  ]'
```

**What this does:**
Adds a new GSI `orders-by-item` to the existing `orders` table. Unlike LSIs, GSIs can be added at any time. This enables querying orders by item name.

**Verification:**

```bash
awslocal dynamodb describe-table \
  --table-name orders \
  --query 'Table.GlobalSecondaryIndexes[*].IndexName'
```

**Expected Output:** `["orders-by-status", "orders-by-item"]`

---

### Step 25 — Full Audit

### 25a — List All Tables

```bash
awslocal dynamodb list-tables
```

**Expected Output:**

```json
{
    "TableNames": ["orders", "sessions"]
}
```

### 25b — Describe Table with Full Index Details

```bash
awslocal dynamodb describe-table \
  --table-name orders
```

### 25c — Get Item Count for All Tables

```bash
awslocal dynamodb scan --table-name orders --select COUNT
```

```bash
awslocal dynamodb scan --table-name sessions --select COUNT
```

### 25d — Verify TTL Status

```bash
awslocal dynamodb describe-time-to-live --table-name orders
```

```bash
awslocal dynamodb describe-time-to-live --table-name sessions
```

---

## Execution Summary

| Step | Part | Action | Resource / Operation |
|---|---|---|---|
| 1 | A | Create table | `orders` (composite key + GSI + 2 LSI + stream) |
| 2 | A | Create table | `sessions` (simple key) |
| 3 | A | Enable TTL | `expiresAt` on both tables |
| 4 | B | Put item | Single order item (all data types) |
| 5 | B | Batch write | 4 additional order items |
| 6 | B | Put item | Session item with TTL |
| 7 | C | Query base table | All orders for customer C-001 |
| 8 | C | Query with sort key | Orders with orderId >= threshold |
| 9 | C | Query GSI | All pending orders (cross-customer) |
| 10 | C | Query LSI | Customer orders sorted by date (desc) |
| 11 | C | Query LSI | Customer orders by amount (> $50) |
| 12 | C | Query with filter | Text search within partition |
| 13 | C | Query with projection | Return only selected attributes |
| 14 | C | Scan with filter | Full table scan (amount > 100) |
| 15 | D | Update item | Change status + add attribute |
| 16 | D | Conditional update | Optimistic locking pattern |
| 17 | D | Atomic counter | Increment quantity |
| 18 | D | Add to set | Add tags to String Set |
| 19 | D | Delete item | Remove with return old values |
| 20 | E | Transaction | Multi-table atomic write |
| 21 | F | Describe stream | Stream metadata and shards |
| 22 | F | Read stream records | Change events from stream |
| 23 | G | Tag tables | Environment + Service tags |
| 24 | G | Add GSI | `orders-by-item` on existing table |
| 25 | G | Full audit | List tables, counts, TTL, indexes |

---
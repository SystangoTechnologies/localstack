# DynamoDB — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` for DynamoDB are defined here.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |

---

## 2. Tables

### Table 1 — orders

The primary table, using a composite key to support multi-access-pattern queries.

| Parameter | Value | Description |
|---|---|---|
| Table Name | `orders` | Order records |
| Billing Mode | `PAY_PER_REQUEST` | On-demand capacity |
| Table ARN | `arn:aws:dynamodb:us-east-1:000000000000:table/orders` | Fully qualified ARN |
| Stream | Enabled | `NEW_AND_OLD_IMAGES` view type |
| Stream ARN | `arn:aws:dynamodb:us-east-1:000000000000:table/orders/stream/{timestamp}` | Dynamic — returned on creation |
| TTL Attribute | `expiresAt` | Unix epoch seconds |

#### Key Schema

| Key Type | Attribute Name | Attribute Type | Purpose |
|---|---|---|---|
| Partition Key (HASH) | `customerId` | `S` (String) | Groups orders by customer |
| Sort Key (RANGE) | `orderId` | `S` (String) | Uniquely identifies order within customer |

#### Attribute Definitions

| Attribute Name | Type | Used In |
|---|---|---|
| `customerId` | `S` | Table PK, LSI PK |
| `orderId` | `S` | Table SK |
| `status` | `S` | GSI PK (orders-by-status) |
| `createdAt` | `S` | GSI SK (orders-by-status), LSI SK (orders-by-date) |
| `amount` | `N` | LSI SK (orders-by-amount) |

#### Global Secondary Index — orders-by-status

| Parameter | Value |
|---|---|
| Index Name | `orders-by-status` |
| Partition Key | `status` (S) |
| Sort Key | `createdAt` (S) |
| Projection Type | `ALL` |

#### Local Secondary Index — orders-by-date

| Parameter | Value |
|---|---|
| Index Name | `orders-by-date` |
| Partition Key | `customerId` (S) — same as table |
| Sort Key | `createdAt` (S) |
| Projection Type | `ALL` |

#### Local Secondary Index — orders-by-amount

| Parameter | Value |
|---|---|
| Index Name | `orders-by-amount` |
| Partition Key | `customerId` (S) — same as table |
| Sort Key | `amount` (N) |
| Projection Type | `ALL` |

---

### Table 2 — sessions

A simple key table for session management with TTL.

| Parameter | Value | Description |
|---|---|---|
| Table Name | `sessions` | User session tracking |
| Billing Mode | `PAY_PER_REQUEST` | On-demand capacity |
| Table ARN | `arn:aws:dynamodb:us-east-1:000000000000:table/sessions` | Fully qualified ARN |
| TTL Attribute | `expiresAt` | Unix epoch seconds |

#### Key Schema

| Key Type | Attribute Name | Attribute Type | Purpose |
|---|---|---|---|
| Partition Key (HASH) | `sessionId` | `S` (String) | Unique session identifier |

#### Attribute Definitions

| Attribute Name | Type | Used In |
|---|---|---|
| `sessionId` | `S` | Table PK |

---

## 3. Test Items

### orders Table — Sample Items

#### Item 1

```json
{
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
```

#### Item 2

```json
{
  "customerId": {"S": "C-001"},
  "orderId": {"S": "ORD-2026-002"},
  "item": {"S": "Wireless Mouse"},
  "amount": {"N": "49.99"},
  "quantity": {"N": "2"},
  "status": {"S": "shipped"},
  "createdAt": {"S": "2026-02-09T14:30:00Z"},
  "tags": {"SS": ["accessories"]}
}
```

#### Item 3

```json
{
  "customerId": {"S": "C-001"},
  "orderId": {"S": "ORD-2026-003"},
  "item": {"S": "Mechanical Keyboard"},
  "amount": {"N": "89.99"},
  "quantity": {"N": "1"},
  "status": {"S": "delivered"},
  "createdAt": {"S": "2026-02-08T09:15:00Z"},
  "tags": {"SS": ["accessories", "premium"]}
}
```

#### Item 4

```json
{
  "customerId": {"S": "C-002"},
  "orderId": {"S": "ORD-2026-004"},
  "item": {"S": "4K Monitor"},
  "amount": {"N": "599.99"},
  "quantity": {"N": "1"},
  "status": {"S": "pending"},
  "createdAt": {"S": "2026-02-10T11:00:00Z"},
  "tags": {"SS": ["electronics", "premium"]}
}
```

#### Item 5

```json
{
  "customerId": {"S": "C-002"},
  "orderId": {"S": "ORD-2026-005"},
  "item": {"S": "USB-C Cable"},
  "amount": {"N": "12.99"},
  "quantity": {"N": "5"},
  "status": {"S": "shipped"},
  "createdAt": {"S": "2026-02-09T16:45:00Z"},
  "tags": {"SS": ["accessories"]}
}
```

### sessions Table — Sample Item

```json
{
  "sessionId": {"S": "sess-abc-123"},
  "userId": {"S": "U-001"},
  "createdAt": {"S": "2026-02-10T10:00:00Z"},
  "expiresAt": {"N": "1739404800"},
  "userAgent": {"S": "Mozilla/5.0"},
  "isActive": {"BOOL": true}
}
```

---

## 4. Query and Scan Expressions

### Key Condition Expressions (Query)

| Pattern | Expression | Values |
|---|---|---|
| All orders for customer | `customerId = :cid` | `:cid` → `{"S": "C-001"}` |
| Customer's orders starting with prefix | `customerId = :cid AND begins_with(orderId, :prefix)` | `:prefix` → `{"S": "ORD-2026"}` |
| Orders by status (GSI) | `#s = :status` | `:status` → `{"S": "pending"}` |
| Customer orders by date range (LSI) | `customerId = :cid AND createdAt BETWEEN :start AND :end` | date range values |

### Filter Expressions (Post-Query)

| Pattern | Expression | Values |
|---|---|---|
| Amount above threshold | `amount > :minAmount` | `:minAmount` → `{"N": "100"}` |
| Specific item name | `contains(item, :keyword)` | `:keyword` → `{"S": "Laptop"}` |
| Combined filter | `amount > :min AND #s = :status` | multiple values |

### Update Expressions

| Pattern | Expression | Values |
|---|---|---|
| Update status | `SET #s = :newStatus` | `:newStatus` → `{"S": "shipped"}` |
| Increment quantity | `SET quantity = quantity + :inc` | `:inc` → `{"N": "1"}` |
| Add attribute | `SET deliveredAt = :dt` | `:dt` → `{"S": "2026-02-10"}` |
| Remove attribute | `REMOVE giftNote` | — |
| Add to set | `ADD tags :newTag` | `:newTag` → `{"SS": ["urgent"]}` |

### Condition Expressions (Conditional Writes)

| Pattern | Expression | Purpose |
|---|---|---|
| Only if exists | `attribute_exists(orderId)` | Update only if item exists |
| Only if not exists | `attribute_not_exists(orderId)` | Put only if item doesn't exist |
| Only if status matches | `#s = :expected` | Optimistic locking |

---

## 5. Tags

| Table | Tag Key | Tag Value |
|---|---|---|
| `orders` | `Environment` | `local` |
| `orders` | `Service` | `order-service` |
| `sessions` | `Environment` | `local` |
| `sessions` | `Service` | `auth-service` |

---

## 6. Quick Reference — All DynamoDB Resource Names

| Resource Type | Name |
|---|---|
| Table | `orders` |
| Table | `sessions` |
| GSI | `orders-by-status` (on `orders` table) |
| LSI | `orders-by-date` (on `orders` table) |
| LSI | `orders-by-amount` (on `orders` table) |
| Stream | On `orders` table (`NEW_AND_OLD_IMAGES`) |
| TTL Attribute | `expiresAt` (on both tables) |

---

*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*
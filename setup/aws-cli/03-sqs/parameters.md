# SQS — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` for SQS are defined here.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |

---

## 2. Standard Queues

| Parameter | Value | Description |
|---|---|---|
| Queue Name | `order-processing-queue` | Primary standard queue for order events |
| Queue URL | `http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue` | Full URL (returned by `create-queue`) |
| Queue ARN | `arn:aws:sqs:us-east-1:000000000000:order-processing-queue` | Fully qualified ARN |

### Standard Queue Attributes

| Attribute | Value | Reason |
|---|---|---|
| `VisibilityTimeout` | `60` | 6x expected processing time (~10 sec) |
| `MessageRetentionPeriod` | `604800` | 7 days (production-safe retention) |
| `MaximumMessageSize` | `262144` | 256 KB (maximum allowed) |
| `DelaySeconds` | `0` | No delivery delay |
| `ReceiveMessageWaitTimeSeconds` | `10` | Long polling — reduces empty responses |

---

## 3. Dead-Letter Queue (DLQ)

| Parameter | Value | Description |
|---|---|---|
| DLQ Name | `order-processing-dlq` | Dead-letter queue for failed messages |
| DLQ URL | `http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-dlq` | Full URL |
| DLQ ARN | `arn:aws:sqs:us-east-1:000000000000:order-processing-dlq` | Fully qualified ARN |

### DLQ Attributes

| Attribute | Value | Reason |
|---|---|---|
| `VisibilityTimeout` | `60` | Same as main queue |
| `MessageRetentionPeriod` | `1209600` | 14 days (max) — extended retention for investigation |

### Redrive Policy (applied to main queue)

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-dlq",
  "maxReceiveCount": "3"
}
```

**Meaning:** After a message is received 3 times without being deleted, SQS moves it to `order-processing-dlq`.

---

## 4. FIFO Queue

| Parameter | Value | Description |
|---|---|---|
| Queue Name | `payment-processing-queue.fifo` | FIFO queue for payment events (must end in `.fifo`) |
| Queue URL | `http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo` | Full URL |
| Queue ARN | `arn:aws:sqs:us-east-1:000000000000:payment-processing-queue.fifo` | Fully qualified ARN |

### FIFO Queue Attributes

| Attribute | Value | Reason |
|---|---|---|
| `FifoQueue` | `true` | Enables FIFO behavior (must be set at creation, cannot be changed later) |
| `ContentBasedDeduplication` | `true` | SQS uses SHA-256 hash of body for deduplication (no need to supply `MessageDeduplicationId`) |
| `VisibilityTimeout` | `60` | Same as standard queue |
| `MessageRetentionPeriod` | `604800` | 7 days |
| `ReceiveMessageWaitTimeSeconds` | `10` | Long polling enabled |

---

## 5. FIFO Dead-Letter Queue

| Parameter | Value | Description |
|---|---|---|
| DLQ Name | `payment-processing-dlq.fifo` | FIFO DLQ (must also be FIFO if main queue is FIFO) |
| DLQ URL | `http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-dlq.fifo` | Full URL |
| DLQ ARN | `arn:aws:sqs:us-east-1:000000000000:payment-processing-dlq.fifo` | Fully qualified ARN |

### FIFO DLQ Attributes

| Attribute | Value | Reason |
|---|---|---|
| `FifoQueue` | `true` | Must match main queue type |
| `MessageRetentionPeriod` | `1209600` | 14 days — max retention for investigation |

### FIFO Redrive Policy (applied to FIFO main queue)

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:000000000000:payment-processing-dlq.fifo",
  "maxReceiveCount": "3"
}
```

---

## 6. Test Messages

### Standard Queue Test Message

| Field | Value |
|---|---|
| Body | `{"orderId": "ORD-2026-001", "item": "Laptop", "quantity": 1, "status": "pending"}` |
| Message Attribute — `OrderType` | `StringValue: "standard"`, `DataType: "String"` |
| Message Attribute — `Priority` | `StringValue: "high"`, `DataType: "String"` |

### FIFO Queue Test Messages (Ordered Set)

| Message | Body | MessageGroupId | Purpose |
|---|---|---|---|
| 1 | `{"paymentId": "PAY-001", "action": "authorize", "amount": 299.99}` | `payment-group-A` | First in sequence |
| 2 | `{"paymentId": "PAY-001", "action": "capture", "amount": 299.99}` | `payment-group-A` | Second in sequence |
| 3 | `{"paymentId": "PAY-001", "action": "confirm", "amount": 299.99}` | `payment-group-A` | Third in sequence |

---

## 7. Tags

| Queue | Tag Key | Tag Value |
|---|---|---|
| `order-processing-queue` | `Environment` | `local` |
| `order-processing-queue` | `Service` | `order-service` |
| `payment-processing-queue.fifo` | `Environment` | `local` |
| `payment-processing-queue.fifo` | `Service` | `payment-service` |

---

## 8. Quick Reference — All SQS Resource Names

| Resource Type | Name |
|---|---|
| Standard Queue | `order-processing-queue` |
| Standard DLQ | `order-processing-dlq` |
| FIFO Queue | `payment-processing-queue.fifo` |
| FIFO DLQ | `payment-processing-dlq.fifo` |

---

*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*
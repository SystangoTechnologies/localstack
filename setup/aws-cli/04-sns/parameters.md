# SNS — Parameters Reference

## Single Source of Truth

All parameter values used in `cli.md` for SNS are defined here.

---

## 1. Environment Defaults

| Parameter | Value | Description |
|---|---|---|
| `ENDPOINT` | `http://localhost:4566` | LocalStack gateway endpoint |
| `REGION` | `us-east-1` | Default AWS region |
| `ACCOUNT_ID` | `000000000000` | LocalStack default test account ID |

---

## 2. Standard Topics

| Parameter | Value | Description |
|---|---|---|
| Topic Name | `order-events` | Primary topic for order lifecycle events |
| Topic ARN | `arn:aws:sns:us-east-1:000000000000:order-events` | Fully qualified ARN |
| Display Name | `OrderEvents` | Friendly name shown in SMS/email messages |

| Parameter | Value | Description |
|---|---|---|
| Topic Name | `notification-alerts` | General notification topic for system alerts |
| Topic ARN | `arn:aws:sns:us-east-1:000000000000:notification-alerts` | Fully qualified ARN |
| Display Name | `Alerts` | Friendly name shown in SMS/email messages |

---

## 3. FIFO Topic

| Parameter | Value | Description |
|---|---|---|
| Topic Name | `payment-events.fifo` | FIFO topic for ordered payment events (must end in `.fifo`) |
| Topic ARN | `arn:aws:sns:us-east-1:000000000000:payment-events.fifo` | Fully qualified ARN |
| Content-Based Deduplication | `true` | SHA-256 of body used for deduplication |

---

## 4. Subscriptions

### Subscriptions for `order-events` Topic

| Subscriber | Protocol | Endpoint | Filter Policy | Raw Delivery |
|---|---|---|---|---|
| Order Processing Queue | `sqs` | `arn:aws:sqs:us-east-1:000000000000:order-processing-queue` | None (receives all) | `true` |
| Premium Orders Queue | `sqs` | `arn:aws:sqs:us-east-1:000000000000:order-processing-queue` | `{"orderType": ["premium"]}` | `true` |
| HTTP Webhook | `http` | `http://localhost:4566/_aws/sns/platform-endpoint` | None | `false` |

### Subscriptions for `payment-events.fifo` Topic

| Subscriber | Protocol | Endpoint | Notes |
|---|---|---|---|
| Payment Processing Queue | `sqs` | `arn:aws:sqs:us-east-1:000000000000:payment-processing-queue.fifo` | FIFO topic → FIFO queue only |

### Subscriptions for `notification-alerts` Topic

| Subscriber | Protocol | Endpoint | Notes |
|---|---|---|---|
| Email (simulated) | `email` | `devteam@example.com` | PendingConfirmation in LocalStack |

---

## 5. Filter Policies

### Premium Orders Filter

Applied to a subscription to receive only premium order events.

```json
{
  "orderType": ["premium"]
}
```

**Behavior:** Only messages where the `orderType` message attribute equals `"premium"` are delivered to this subscriber.

### High-Value Orders Filter

Example of a numeric range filter (used in flow.md examples).

```json
{
  "orderType": ["premium", "enterprise"],
  "amount": [{"numeric": [">=", 100]}]
}
```

**Behavior:** Delivers only if `orderType` is "premium" OR "enterprise" AND `amount` >= 100.

---

## 6. Test Messages

### Standard Topic — Order Created Event

| Field | Value |
|---|---|
| Topic ARN | `arn:aws:sns:us-east-1:000000000000:order-events` |
| Subject | `OrderCreated` |
| Message Body | `{"orderId": "ORD-2026-010", "item": "Laptop Pro", "quantity": 1, "amount": 1299.99, "status": "created"}` |
| Attribute — `orderType` | `StringValue: "premium"`, `DataType: "String"` |
| Attribute — `region` | `StringValue: "us-east"`, `DataType: "String"` |
| Attribute — `amount` | `StringValue: "1299.99"`, `DataType: "Number"` |

### Standard Topic — Standard Order Event (for filter testing)

| Field | Value |
|---|---|
| Topic ARN | `arn:aws:sns:us-east-1:000000000000:order-events` |
| Subject | `OrderCreated` |
| Message Body | `{"orderId": "ORD-2026-011", "item": "USB Cable", "quantity": 3, "amount": 12.99, "status": "created"}` |
| Attribute — `orderType` | `StringValue: "standard"`, `DataType: "String"` |
| Attribute — `region` | `StringValue: "us-west"`, `DataType: "String"` |
| Attribute — `amount` | `StringValue: "12.99"`, `DataType: "Number"` |

### FIFO Topic — Payment Event

| Field | Value |
|---|---|
| Topic ARN | `arn:aws:sns:us-east-1:000000000000:payment-events.fifo` |
| Message Body | `{"paymentId": "PAY-050", "action": "authorize", "amount": 499.99}` |
| MessageGroupId | `payment-group-B` |

---

## 7. Subscription Attributes

### Raw Message Delivery

| Attribute | Value | Effect |
|---|---|---|
| `RawMessageDelivery` | `true` | SQS receives the plain message body without SNS envelope wrapping |
| `RawMessageDelivery` | `false` (default) | SQS receives the full SNS notification envelope (Type, MessageId, TopicArn, Message, Timestamp, etc.) |

### Subscription Redrive Policy (DLQ for failed deliveries)

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-dlq"
}
```

---

## 8. Tags

| Topic | Tag Key | Tag Value |
|---|---|---|
| `order-events` | `Environment` | `local` |
| `order-events` | `Service` | `order-service` |
| `notification-alerts` | `Environment` | `local` |
| `notification-alerts` | `Service` | `alerting` |
| `payment-events.fifo` | `Environment` | `local` |
| `payment-events.fifo` | `Service` | `payment-service` |

---

## 9. SQS Cross-Reference (Minimal)

These SQS queues are referenced as subscription endpoints. They were created in the SQS section.

| Queue | ARN | Used As |
|---|---|---|
| `order-processing-queue` | `arn:aws:sqs:us-east-1:000000000000:order-processing-queue` | Subscription endpoint for `order-events` |
| `order-processing-dlq` | `arn:aws:sqs:us-east-1:000000000000:order-processing-dlq` | Subscription DLQ |
| `payment-processing-queue.fifo` | `arn:aws:sqs:us-east-1:000000000000:payment-processing-queue.fifo` | Subscription endpoint for `payment-events.fifo` |

---

## 10. Quick Reference — All SNS Resource Names

| Resource Type | Name |
|---|---|
| Standard Topic | `order-events` |
| Standard Topic | `notification-alerts` |
| FIFO Topic | `payment-events.fifo` |
| Subscription (SQS — all orders) | `order-events` → `order-processing-queue` |
| Subscription (SQS — premium only) | `order-events` → `order-processing-queue` (filtered) |
| Subscription (HTTP) | `order-events` → localhost webhook |
| Subscription (SQS FIFO) | `payment-events.fifo` → `payment-processing-queue.fifo` |
| Subscription (Email) | `notification-alerts` → `devteam@example.com` |

---

*All values in `cli.md` reference this file. Update here first, then align commands accordingly.*
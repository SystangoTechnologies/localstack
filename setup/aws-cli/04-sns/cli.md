# SNS — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** SNS is self-contained for topic creation, publishing, and subscription management. Steps that subscribe SQS queues (Steps 7–9, 16) reference queues created in the SQS section. If those queues do not exist, create them first or skip to the SNS-only steps.

---

## PART A — Standard Topic Lifecycle

---

### Step 1 — Create a Standard Topic

```bash
awslocal sns create-topic \
  --name order-events \
  --attributes '{"DisplayName": "OrderEvents"}'
```

**What this does:**
Creates a standard SNS topic named `order-events`. The `DisplayName` is a human-readable label that appears as the sender name in email and SMS deliveries. The command returns the `TopicArn` which every subsequent command requires.

**Verification:**

```bash
awslocal sns get-topic-attributes \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events
```

**Expected Output:**

```json
{
    "Attributes": {
        "TopicArn": "arn:aws:sns:us-east-1:000000000000:order-events",
        "Owner": "000000000000",
        "DisplayName": "OrderEvents",
        "SubscriptionsConfirmed": "0",
        "SubscriptionsPending": "0",
        "SubscriptionsDeleted": "0"
    }
}
```

---

### Step 2 — Create a Second Standard Topic

```bash
awslocal sns create-topic \
  --name notification-alerts \
  --attributes '{"DisplayName": "Alerts"}'
```

**What this does:**
Creates a general-purpose notification topic for system alerts. Having multiple topics allows clean separation of event domains — order events stay in `order-events`, system alerts go to `notification-alerts`.

**Verification:**

```bash
awslocal sns list-topics
```

**Expected Output:**

```json
{
    "Topics": [
        { "TopicArn": "arn:aws:sns:us-east-1:000000000000:order-events" },
        { "TopicArn": "arn:aws:sns:us-east-1:000000000000:notification-alerts" }
    ]
}
```

---

### Step 3 — Tag the Topics

```bash
awslocal sns tag-resource \
  --resource-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --tags '[
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "order-service"}
  ]'
```

```bash
awslocal sns tag-resource \
  --resource-arn arn:aws:sns:us-east-1:000000000000:notification-alerts \
  --tags '[
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "alerting"}
  ]'
```

**What this does:**
Adds metadata tags to topics for organization and filtering. Tags do not affect topic behavior.

**Verification:**

```bash
awslocal sns list-tags-for-resource \
  --resource-arn arn:aws:sns:us-east-1:000000000000:order-events
```

**Expected Output:**

```json
{
    "Tags": [
        { "Key": "Environment", "Value": "local" },
        { "Key": "Service", "Value": "order-service" }
    ]
}
```

---

## PART B — Subscriptions

---

### Step 4 — Subscribe an Email Endpoint

```bash
awslocal sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:000000000000:notification-alerts \
  --protocol email \
  --notification-endpoint devteam@example.com
```

**What this does:**
Creates an email subscription to the `notification-alerts` topic. On real AWS, the subscriber receives a confirmation email and must click the link to activate the subscription. In LocalStack, the subscription is created but email delivery is simulated.

**Verification:**

```bash
awslocal sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:000000000000:notification-alerts
```

**Expected Output:**

```json
{
    "Subscriptions": [
        {
            "SubscriptionArn": "arn:aws:sns:us-east-1:000000000000:notification-alerts:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "Owner": "000000000000",
            "Protocol": "email",
            "Endpoint": "devteam@example.com",
            "TopicArn": "arn:aws:sns:us-east-1:000000000000:notification-alerts"
        }
    ]
}
```

---

### Step 5 — Subscribe an HTTP Webhook Endpoint

```bash
awslocal sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --protocol http \
  --notification-endpoint http://localhost:4566/_aws/sns/platform-endpoint
```

**What this does:**
Creates an HTTP subscription. On real AWS, SNS sends a `SubscribeURL` to the endpoint, which must confirm by making a GET request to that URL. LocalStack may auto-confirm depending on the endpoint.

**Verification:**

```bash
awslocal sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events
```

**Expected Output:**

```json
{
    "Subscriptions": [
        {
            "SubscriptionArn": "arn:aws:sns:us-east-1:000000000000:order-events:xxxxxxxx-...",
            "Protocol": "http",
            "Endpoint": "http://localhost:4566/_aws/sns/platform-endpoint",
            "TopicArn": "arn:aws:sns:us-east-1:000000000000:order-events"
        }
    ]
}
```

---

### Step 6 — Confirm a Subscription (If PendingConfirmation)

If a subscription shows as `PendingConfirmation`, confirm it using the token from the confirmation request.

```bash
awslocal sns confirm-subscription \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --token "{confirmation-token}"
```

**What this does:**
Activates a pending subscription. The `{confirmation-token}` is found in the confirmation request that SNS sends to the HTTP/email endpoint. In LocalStack, SQS and Lambda subscriptions are auto-confirmed and do not require this step.

> **Note:** This step is only needed if the subscription status is `PendingConfirmation`. For SQS subscriptions (next steps), this is never required.

---

### Step 7 — Subscribe an SQS Queue (All Messages)

This creates the core fan-out integration — every message published to `order-events` is delivered to the SQS queue.

```bash
awslocal sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:us-east-1:000000000000:order-processing-queue
```

**What this does:**
Creates an SQS subscription. SQS subscriptions within the same account are auto-confirmed — no manual confirmation needed. Every message published to `order-events` will now appear in `order-processing-queue`.

**Verification:**

```bash
awslocal sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events
```

**Expected Output (now shows SQS + HTTP subscriptions):**

```json
{
    "Subscriptions": [
        {
            "SubscriptionArn": "arn:aws:sns:us-east-1:000000000000:order-events:sub-1-uuid",
            "Protocol": "http",
            "Endpoint": "http://localhost:4566/_aws/sns/platform-endpoint"
        },
        {
            "SubscriptionArn": "arn:aws:sns:us-east-1:000000000000:order-events:sub-2-uuid",
            "Protocol": "sqs",
            "Endpoint": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue"
        }
    ]
}
```

> **CRITICAL:** Save the SQS `SubscriptionArn`. You need it to set attributes like raw message delivery and filter policies.

---

### Step 8 — Enable Raw Message Delivery on SQS Subscription

```bash
awslocal sns set-subscription-attributes \
  --subscription-arn "{sqs-subscription-arn-from-step-7}" \
  --attribute-name RawMessageDelivery \
  --attribute-value true
```

**What this does:**
Enables raw message delivery for this subscription. Without this, SQS receives an SNS envelope wrapper around the message. With raw delivery enabled, SQS receives the plain message body directly — much cleaner for consumers.

**Verification:**

```bash
awslocal sns get-subscription-attributes \
  --subscription-arn "{sqs-subscription-arn-from-step-7}"
```

**Expected Output (partial):**

```json
{
    "Attributes": {
        "RawMessageDelivery": "true",
        "Protocol": "sqs",
        "Endpoint": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue",
        "TopicArn": "arn:aws:sns:us-east-1:000000000000:order-events"
    }
}
```

---

### Step 9 — Subscribe SQS with a Filter Policy (Premium Orders Only)

Create a second subscription to the same topic, but filtered.

```bash
awslocal sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:us-east-1:000000000000:order-processing-queue \
  --attributes '{
    "FilterPolicy": "{\"orderType\": [\"premium\"]}",
    "RawMessageDelivery": "true"
  }'
```

**What this does:**
Creates a filtered subscription. This subscriber only receives messages where the `orderType` message attribute equals `"premium"`. Messages with `orderType` = `"standard"` are silently skipped for this subscription. Raw delivery is also enabled.

**Verification:**

```bash
awslocal sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events
```

**Expected Output:** Three subscriptions now visible (HTTP, SQS all, SQS filtered).

> **Save** the filtered subscription ARN as `{filtered-subscription-arn}` for Step 13.

---

## PART C — Publishing Messages

---

### Step 10 — Publish a Simple Message

```bash
awslocal sns publish \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --subject "OrderCreated" \
  --message '{"orderId": "ORD-2026-010", "item": "Laptop Pro", "quantity": 1, "amount": 1299.99, "status": "created"}'
```

**What this does:**
Publishes a single message to the `order-events` topic. SNS immediately fans out this message to all confirmed subscribers. The `--subject` is included in email deliveries and the SNS envelope.

**Expected Output:**

```json
{
    "MessageId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

**Verification — Check the SQS Queue:**

```bash
awslocal sqs receive-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --max-number-of-messages 10 \
  --wait-time-seconds 5
```

**Expected:** The published message appears in the SQS queue, confirming the fan-out worked.

---

### Step 11 — Publish with Message Attributes

```bash
awslocal sns publish \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --subject "OrderCreated" \
  --message '{"orderId": "ORD-2026-010", "item": "Laptop Pro", "quantity": 1, "amount": 1299.99, "status": "created"}' \
  --message-attributes '{
    "orderType": {
      "DataType": "String",
      "StringValue": "premium"
    },
    "region": {
      "DataType": "String",
      "StringValue": "us-east"
    },
    "amount": {
      "DataType": "Number",
      "StringValue": "1299.99"
    }
  }'
```

**What this does:**
Publishes a message with three custom message attributes. These attributes are evaluated against subscription filter policies. Since `orderType` is `"premium"`, both the unfiltered SQS subscription AND the filtered subscription (from Step 9) will receive this message.

**Expected Output:**

```json
{
    "MessageId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

---

### Step 12 — Publish a Standard Order (Filter Test)

```bash
awslocal sns publish \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --subject "OrderCreated" \
  --message '{"orderId": "ORD-2026-011", "item": "USB Cable", "quantity": 3, "amount": 12.99, "status": "created"}' \
  --message-attributes '{
    "orderType": {
      "DataType": "String",
      "StringValue": "standard"
    },
    "region": {
      "DataType": "String",
      "StringValue": "us-west"
    },
    "amount": {
      "DataType": "Number",
      "StringValue": "12.99"
    }
  }'
```

**What this does:**
Publishes a message where `orderType` is `"standard"`. The unfiltered SQS subscription receives this message. The premium-filtered subscription does **NOT** receive it — the filter policy blocks delivery because `"standard"` ≠ `"premium"`.

**Verification — Confirm Filter Behavior:**

Check the SQS queue to observe that:
- The unfiltered subscription delivered the message (visible in queue).
- The filtered subscription did not deliver it (no duplicate for this message).

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attribute-names ApproximateNumberOfMessages
```

---

### Step 13 — Update a Filter Policy on an Existing Subscription

```bash
awslocal sns set-subscription-attributes \
  --subscription-arn "{filtered-subscription-arn}" \
  --attribute-name FilterPolicy \
  --attribute-value '{"orderType": ["premium", "enterprise"], "amount": [{"numeric": [">=", 100]}]}'
```

**What this does:**
Updates the existing filter policy to now accept both "premium" AND "enterprise" orders, but only if the `amount` is >= 100. This demonstrates that filter policies can be modified at any time without recreating the subscription.

**Verification:**

```bash
awslocal sns get-subscription-attributes \
  --subscription-arn "{filtered-subscription-arn}"
```

**Expected Output (partial):**

```json
{
    "Attributes": {
        "FilterPolicy": "{\"orderType\": [\"premium\", \"enterprise\"], \"amount\": [{\"numeric\": [\">=\", 100]}]}"
    }
}
```

---

## PART D — FIFO Topic

---

### Step 14 — Create a FIFO Topic

```bash
awslocal sns create-topic \
  --name payment-events.fifo \
  --attributes '{"FifoTopic": "true", "ContentBasedDeduplication": "true"}'
```

**What this does:**
Creates a FIFO SNS topic. Key constraints:
- Topic name **must** end with `.fifo`.
- `FifoTopic` must be set to `"true"` at creation (cannot be changed later).
- `ContentBasedDeduplication` uses SHA-256 of the message body for automatic dedup within the 5-minute window.
- FIFO topics can **only** have SQS FIFO queue subscriptions.

**Verification:**

```bash
awslocal sns get-topic-attributes \
  --topic-arn arn:aws:sns:us-east-1:000000000000:payment-events.fifo
```

**Expected Output:**

```json
{
    "Attributes": {
        "TopicArn": "arn:aws:sns:us-east-1:000000000000:payment-events.fifo",
        "FifoTopic": "true",
        "ContentBasedDeduplication": "true"
    }
}
```

---

### Step 15 — Tag the FIFO Topic

```bash
awslocal sns tag-resource \
  --resource-arn arn:aws:sns:us-east-1:000000000000:payment-events.fifo \
  --tags '[
    {"Key": "Environment", "Value": "local"},
    {"Key": "Service", "Value": "payment-service"}
  ]'
```

**What this does:**
Adds metadata tags to the FIFO topic.

**Verification:**

```bash
awslocal sns list-tags-for-resource \
  --resource-arn arn:aws:sns:us-east-1:000000000000:payment-events.fifo
```

---

### Step 16 — Subscribe a FIFO Queue to the FIFO Topic

```bash
awslocal sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:000000000000:payment-events.fifo \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:us-east-1:000000000000:payment-processing-queue.fifo \
  --attributes '{"RawMessageDelivery": "true"}'
```

**What this does:**
Subscribes the FIFO SQS queue to the FIFO topic. FIFO topics only support SQS FIFO subscriptions — attempting to subscribe a standard queue or any other protocol will fail. Raw delivery is enabled for clean payloads.

**Verification:**

```bash
awslocal sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:000000000000:payment-events.fifo
```

**Expected Output:**

```json
{
    "Subscriptions": [
        {
            "SubscriptionArn": "arn:aws:sns:us-east-1:000000000000:payment-events.fifo:xxxxxxxx-...",
            "Protocol": "sqs",
            "Endpoint": "arn:aws:sqs:us-east-1:000000000000:payment-processing-queue.fifo"
        }
    ]
}
```

---

### Step 17 — Publish to the FIFO Topic

```bash
awslocal sns publish \
  --topic-arn arn:aws:sns:us-east-1:000000000000:payment-events.fifo \
  --message '{"paymentId": "PAY-050", "action": "authorize", "amount": 499.99}' \
  --message-group-id "payment-group-B"
```

**What this does:**
Publishes a message to the FIFO topic with a `MessageGroupId`. FIFO guarantees:
- Messages within the same group are delivered in order.
- Content-based deduplication prevents the same message body from being published twice within 5 minutes.
- The subscribed FIFO queue receives this message in order.

**Expected Output:**

```json
{
    "MessageId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "SequenceNumber": "..."
}
```

**Verification — Check FIFO Queue:**

```bash
awslocal sqs receive-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --max-number-of-messages 1 \
  --wait-time-seconds 5 \
  --attribute-names All
```

**Expected:** The payment authorization message appears with `MessageGroupId` = `"payment-group-B"`.

---

## PART E — Advanced Operations and Audit

---

### Step 18 — Publish a Batch of Messages

Send multiple messages in a single API call (Standard topic only — FIFO batch requires MessageGroupId per entry).

```bash
awslocal sns publish-batch \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events \
  --publish-batch-request-entries '[
    {
      "Id": "msg-1",
      "Subject": "OrderShipped",
      "Message": "{\"orderId\": \"ORD-2026-012\", \"status\": \"shipped\"}",
      "MessageAttributes": {
        "orderType": {"DataType": "String", "StringValue": "premium"}
      }
    },
    {
      "Id": "msg-2",
      "Subject": "OrderDelivered",
      "Message": "{\"orderId\": \"ORD-2026-013\", \"status\": \"delivered\"}",
      "MessageAttributes": {
        "orderType": {"DataType": "String", "StringValue": "standard"}
      }
    }
  ]'
```

**What this does:**
Publishes 2 messages in a single API call. Each entry has its own `Id`, message body, subject, and attributes. Batching reduces API call overhead and improves throughput.

**Expected Output:**

```json
{
    "Successful": [
        { "Id": "msg-1", "MessageId": "...", "SequenceNumber": "" },
        { "Id": "msg-2", "MessageId": "...", "SequenceNumber": "" }
    ],
    "Failed": []
}
```

---

### Step 19 — Set a Subscription DLQ (Redrive Policy)

Configure a dead-letter queue for a subscription to capture failed deliveries.

```bash
awslocal sns set-subscription-attributes \
  --subscription-arn "{sqs-subscription-arn-from-step-7}" \
  --attribute-name RedrivePolicy \
  --attribute-value '{"deadLetterTargetArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-dlq"}'
```

**What this does:**
Configures a DLQ for this specific subscription. If SNS fails to deliver a message to the SQS endpoint after retrying, the message is sent to the DLQ instead of being dropped.

**Verification:**

```bash
awslocal sns get-subscription-attributes \
  --subscription-arn "{sqs-subscription-arn-from-step-7}"
```

**Expected Output (partial):**

```json
{
    "Attributes": {
        "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:000000000000:order-processing-dlq\"}"
    }
}
```

---

### Step 20 — Unsubscribe an Endpoint

```bash
awslocal sns unsubscribe \
  --subscription-arn "{subscription-arn-to-remove}"
```

**What this does:**
Removes a specific subscription from the topic. The subscriber immediately stops receiving messages. The topic itself and other subscriptions are unaffected.

**Verification:**

```bash
awslocal sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events
```

**Expected:** The removed subscription no longer appears in the list.

---

### Step 21 — Full Audit

### 21a — List All Topics

```bash
awslocal sns list-topics
```

**Expected Output:**

```json
{
    "Topics": [
        { "TopicArn": "arn:aws:sns:us-east-1:000000000000:order-events" },
        { "TopicArn": "arn:aws:sns:us-east-1:000000000000:notification-alerts" },
        { "TopicArn": "arn:aws:sns:us-east-1:000000000000:payment-events.fifo" }
    ]
}
```

### 21b — List All Subscriptions (Across All Topics)

```bash
awslocal sns list-subscriptions
```

### 21c — List Subscriptions for a Specific Topic

```bash
awslocal sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:000000000000:order-events
```

**What this does:**
Provides a complete inventory of all SNS topics and subscriptions in the LocalStack account.

---

## Execution Summary

| Step | Part | Action | Resource / Operation |
|---|---|---|---|
| 1 | A | Create Standard Topic | `order-events` |
| 2 | A | Create Standard Topic | `notification-alerts` |
| 3 | A | Tag Topics | Environment + Service tags |
| 4 | B | Subscribe Email | `notification-alerts` → `devteam@example.com` |
| 5 | B | Subscribe HTTP | `order-events` → localhost webhook |
| 6 | B | Confirm Subscription | Manual confirmation (if pending) |
| 7 | B | Subscribe SQS (all) | `order-events` → `order-processing-queue` |
| 8 | B | Enable Raw Delivery | SQS subscription attribute |
| 9 | B | Subscribe SQS (filtered) | `order-events` → filtered for `"premium"` |
| 10 | C | Publish Simple | One message to `order-events` |
| 11 | C | Publish with Attributes | Message + 3 attributes (premium) |
| 12 | C | Publish Standard Order | Filter test (`"standard"` — skipped by filter) |
| 13 | C | Update Filter Policy | Add `"enterprise"` + numeric range |
| 14 | D | Create FIFO Topic | `payment-events.fifo` |
| 15 | D | Tag FIFO Topic | Environment + Service tags |
| 16 | D | Subscribe FIFO Queue | `payment-events.fifo` → `payment-processing-queue.fifo` |
| 17 | D | Publish FIFO | Ordered message with MessageGroupId |
| 18 | E | Publish Batch | 2 messages in one API call |
| 19 | E | Set Subscription DLQ | Redrive policy on SQS subscription |
| 20 | E | Unsubscribe | Remove a subscription |
| 21 | E | Full Audit | List all topics + all subscriptions |

---
# SQS — AWS CLI Commands for LocalStack

## Step-by-Step Execution Guide

> **Prerequisites:**
> - LocalStack is running
> - AWS CLI v2 is installed
> - All parameter values are defined in [`parameters.md`](./parameters.md)
>
> **Dependency Note:** SQS is fully independent. No IAM roles, Lambda functions, or other services are required. Every command in this file is self-contained.

---

## PART A — Standard Queue with Dead-Letter Queue

---

### Step 1 — Create the Dead-Letter Queue (DLQ) First

The DLQ must exist before the main queue, because the main queue's redrive policy references the DLQ ARN.

```bash
awslocal sqs create-queue \
  --queue-name order-processing-dlq \
  --attributes '{
    "VisibilityTimeout": "60",
    "MessageRetentionPeriod": "1209600"
  }'
```

**What this does:**
Creates a standard queue named `order-processing-dlq` with a 14-day retention period (maximum). Failed messages from the main queue will land here for investigation.

**Verification:**

```bash
awslocal sqs get-queue-url \
  --queue-name order-processing-dlq
```

**Expected Output:**

```json
{
    "QueueUrl": "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-dlq"
}
```

---

### Step 2 — Get the DLQ ARN

The redrive policy requires the DLQ ARN, not the URL.

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-dlq \
  --attribute-names QueueArn
```

**What this does:**
Retrieves the ARN of the DLQ. This value is used in Step 3 to configure the redrive policy.

**Expected Output:**

```json
{
    "Attributes": {
        "QueueArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-dlq"
    }
}
```

---

### Step 3 — Create the Main Standard Queue with Redrive Policy

```bash
awslocal sqs create-queue \
  --queue-name order-processing-queue \
  --attributes '{
    "VisibilityTimeout": "60",
    "MessageRetentionPeriod": "604800",
    "MaximumMessageSize": "262144",
    "DelaySeconds": "0",
    "ReceiveMessageWaitTimeSeconds": "10",
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:000000000000:order-processing-dlq\",\"maxReceiveCount\":\"3\"}"
  }'
```

**What this does:**
Creates the primary order processing queue with these production-grade settings:
- **60-second visibility timeout** — 6x the expected processing time.
- **7-day retention** — messages are auto-deleted after 7 days if not processed.
- **256 KB max message size** — the SQS maximum.
- **10-second long polling** — reduces empty responses and unnecessary API calls.
- **Redrive policy** — after 3 failed receive attempts, messages are moved to the DLQ.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attribute-names All
```

**Expected Output:**

```json
{
    "Attributes": {
        "QueueArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-queue",
        "VisibilityTimeout": "60",
        "MessageRetentionPeriod": "604800",
        "MaximumMessageSize": "262144",
        "DelaySeconds": "0",
        "ReceiveMessageWaitTimeSeconds": "10",
        "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:000000000000:order-processing-dlq\",\"maxReceiveCount\":\"3\"}",
        "ApproximateNumberOfMessages": "0",
        "ApproximateNumberOfMessagesNotVisible": "0",
        "ApproximateNumberOfMessagesDelayed": "0",
        "CreatedTimestamp": "...",
        "LastModifiedTimestamp": "..."
    }
}
```

---

### Step 4 — Send a Message to the Standard Queue

```bash
awslocal sqs send-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --message-body '{"orderId": "ORD-2026-001", "item": "Laptop", "quantity": 1, "status": "pending"}' \
  --message-attributes '{
    "OrderType": {
      "DataType": "String",
      "StringValue": "standard"
    },
    "Priority": {
      "DataType": "String",
      "StringValue": "high"
    }
  }'
```

**What this does:**
Sends a single message with a JSON body and two custom message attributes (`OrderType` and `Priority`). Message attributes allow consumers to make routing decisions without parsing the message body.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attribute-names ApproximateNumberOfMessages
```

**Expected Output:**

```json
{
    "MD5OfMessageBody": "...",
    "MD5OfMessageAttributes": "...",
    "MessageId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

Verification shows `"ApproximateNumberOfMessages": "1"`.

---

### Step 5 — Receive a Message from the Standard Queue

```bash
awslocal sqs receive-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --max-number-of-messages 1 \
  --wait-time-seconds 10 \
  --message-attribute-names All \
  --attribute-names All
```

**What this does:**
Polls the queue with long polling (waits up to 10 seconds for a message). Returns:
- The message body.
- All custom message attributes.
- All system attributes (including `ApproximateReceiveCount`).
- The `ReceiptHandle` — **required to delete the message**.

**Expected Output:**

```json
{
    "Messages": [
        {
            "MessageId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "ReceiptHandle": "AQEBxxxxxxxxxxxxxxxxxxxxxxxxxx...",
            "MD5OfBody": "...",
            "Body": "{\"orderId\": \"ORD-2026-001\", \"item\": \"Laptop\", \"quantity\": 1, \"status\": \"pending\"}",
            "Attributes": {
                "SenderId": "000000000000",
                "ApproximateFirstReceiveTimestamp": "...",
                "ApproximateReceiveCount": "1",
                "SentTimestamp": "..."
            },
            "MD5OfMessageAttributes": "...",
            "MessageAttributes": {
                "OrderType": {
                    "StringValue": "standard",
                    "DataType": "String"
                },
                "Priority": {
                    "StringValue": "high",
                    "DataType": "String"
                }
            }
        }
    ]
}
```

> **CRITICAL:** Save the `ReceiptHandle` value. You need it to delete the message in Step 6.

---

### Step 6 — Delete the Message (Acknowledge Processing)

Replace `{receipt-handle}` with the actual `ReceiptHandle` from Step 5.

```bash
awslocal sqs delete-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --receipt-handle "{receipt-handle}"
```

**What this does:**
Permanently removes the message from the queue. This signals that the consumer successfully processed the message. If you do NOT call this before the visibility timeout expires, the message becomes visible again for another consumer.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attribute-names ApproximateNumberOfMessages
```

**Expected Output:**

```json
{
    "Attributes": {
        "ApproximateNumberOfMessages": "0"
    }
}
```

---

### Step 7 — Send a Batch of Messages

Send multiple messages in a single API call (up to 10 per batch).

```bash
awslocal sqs send-message-batch \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --entries '[
    {
      "Id": "msg-1",
      "MessageBody": "{\"orderId\": \"ORD-2026-002\", \"item\": \"Mouse\", \"quantity\": 2, \"status\": \"pending\"}"
    },
    {
      "Id": "msg-2",
      "MessageBody": "{\"orderId\": \"ORD-2026-003\", \"item\": \"Keyboard\", \"quantity\": 1, \"status\": \"pending\"}"
    },
    {
      "Id": "msg-3",
      "MessageBody": "{\"orderId\": \"ORD-2026-004\", \"item\": \"Monitor\", \"quantity\": 1, \"status\": \"pending\"}"
    }
  ]'
```

**What this does:**
Sends 3 messages in a single API call. Each entry needs a unique `Id` (client-side, used only in the response to identify success/failure per message). Batching reduces API call costs and latency.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attribute-names ApproximateNumberOfMessages
```

**Expected Output:**

```json
{
    "Successful": [
        { "Id": "msg-1", "MessageId": "...", "MD5OfMessageBody": "..." },
        { "Id": "msg-2", "MessageId": "...", "MD5OfMessageBody": "..." },
        { "Id": "msg-3", "MessageId": "...", "MD5OfMessageBody": "..." }
    ],
    "Failed": []
}
```

Verification shows `"ApproximateNumberOfMessages": "3"`.

---

### Step 8 — Purge the Standard Queue

Removes all messages from the queue.

```bash
awslocal sqs purge-queue \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue
```

**What this does:**
Deletes every message currently in the queue (both visible and in-flight). On real AWS, this can take up to 60 seconds to complete. In LocalStack, it is typically immediate.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
```

**Expected Output:**

```json
{
    "Attributes": {
        "ApproximateNumberOfMessages": "0",
        "ApproximateNumberOfMessagesNotVisible": "0"
    }
}
```

---

## PART B — FIFO Queue with Dead-Letter Queue

---

### Step 9 — Create the FIFO Dead-Letter Queue

A FIFO main queue **must** have a FIFO DLQ. Standard DLQs cannot be used with FIFO queues.

```bash
awslocal sqs create-queue \
  --queue-name payment-processing-dlq.fifo \
  --attributes '{
    "FifoQueue": "true",
    "MessageRetentionPeriod": "1209600"
  }'
```

**What this does:**
Creates a FIFO dead-letter queue. The `.fifo` suffix is mandatory — omitting it causes an error.

**Verification:**

```bash
awslocal sqs get-queue-url \
  --queue-name payment-processing-dlq.fifo
```

**Expected Output:**

```json
{
    "QueueUrl": "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-dlq.fifo"
}
```

---

### Step 10 — Create the FIFO Main Queue

```bash
awslocal sqs create-queue \
  --queue-name payment-processing-queue.fifo \
  --attributes '{
    "FifoQueue": "true",
    "ContentBasedDeduplication": "true",
    "VisibilityTimeout": "60",
    "MessageRetentionPeriod": "604800",
    "ReceiveMessageWaitTimeSeconds": "10",
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:000000000000:payment-processing-dlq.fifo\",\"maxReceiveCount\":\"3\"}"
  }'
```

**What this does:**
Creates a FIFO queue with:
- **Strict ordering** — messages within the same `MessageGroupId` are delivered in exact send order.
- **Content-based deduplication** — SQS generates a deduplication ID from the message body hash, preventing duplicate messages within the 5-minute deduplication window.
- **Redrive policy** — failed messages route to the FIFO DLQ.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --attribute-names All
```

**Expected Output:**

```json
{
    "Attributes": {
        "QueueArn": "arn:aws:sqs:us-east-1:000000000000:payment-processing-queue.fifo",
        "FifoQueue": "true",
        "ContentBasedDeduplication": "true",
        "VisibilityTimeout": "60",
        "MessageRetentionPeriod": "604800",
        "ReceiveMessageWaitTimeSeconds": "10",
        "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:000000000000:payment-processing-dlq.fifo\",\"maxReceiveCount\":\"3\"}"
    }
}
```

---

### Step 11 — Send Ordered Messages to the FIFO Queue

Send 3 messages in sequence with the same `MessageGroupId` to guarantee ordering.

#### 11a — Message 1 (Authorize)

```bash
awslocal sqs send-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --message-body '{"paymentId": "PAY-001", "action": "authorize", "amount": 299.99}' \
  --message-group-id "payment-group-A"
```

#### 11b — Message 2 (Capture)

```bash
awslocal sqs send-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --message-body '{"paymentId": "PAY-001", "action": "capture", "amount": 299.99}' \
  --message-group-id "payment-group-A"
```

#### 11c — Message 3 (Confirm)

```bash
awslocal sqs send-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --message-body '{"paymentId": "PAY-001", "action": "confirm", "amount": 299.99}' \
  --message-group-id "payment-group-A"
```

**What this does:**
Sends 3 messages to the same message group. SQS guarantees these are delivered in the exact order: authorize → capture → confirm. A consumer MUST delete message 1 before receiving message 2.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --attribute-names ApproximateNumberOfMessages
```

**Expected Output:** `"ApproximateNumberOfMessages": "3"`

---

### Step 12 — Receive and Verify FIFO Ordering

```bash
awslocal sqs receive-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --max-number-of-messages 1 \
  --wait-time-seconds 10 \
  --attribute-names All
```

**What this does:**
Receives the first message in the group. This **must** be the "authorize" message. FIFO guarantees order within the message group.

**Expected Output:**

```json
{
    "Messages": [
        {
            "MessageId": "...",
            "ReceiptHandle": "...",
            "Body": "{\"paymentId\": \"PAY-001\", \"action\": \"authorize\", \"amount\": 299.99}",
            "Attributes": {
                "MessageGroupId": "payment-group-A",
                "SequenceNumber": "...",
                "ApproximateReceiveCount": "1"
            }
        }
    ]
}
```

> Delete this message (using Step 6 pattern) to receive the next one in sequence.

---

## PART C — Queue Management Operations

---

### Step 13 — Tag the Queues

```bash
awslocal sqs tag-queue \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --tags '{"Environment": "local", "Service": "order-service"}'
```

```bash
awslocal sqs tag-queue \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo \
  --tags '{"Environment": "local", "Service": "payment-service"}'
```

**What this does:**
Adds key-value tags to queues for organization, cost tracking, and filtering. Tags are metadata only — they do not affect queue behavior.

**Verification:**

```bash
awslocal sqs list-queue-tags \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue
```

**Expected Output:**

```json
{
    "Tags": {
        "Environment": "local",
        "Service": "order-service"
    }
}
```

---

### Step 14 — Change Message Visibility (Extend Processing Time)

If a consumer needs more time to process a message, it can extend the visibility timeout before it expires.

First, receive a message to get a ReceiptHandle (send a test message if the queue is empty):

```bash
awslocal sqs send-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --message-body '{"orderId": "ORD-2026-005", "item": "Headphones", "status": "pending"}'
```

```bash
awslocal sqs receive-message \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue
```

Then extend the visibility timeout using the ReceiptHandle:

```bash
awslocal sqs change-message-visibility \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --receipt-handle "{receipt-handle}" \
  --visibility-timeout 120
```

**What this does:**
Resets the visibility timeout to 120 seconds from the time of this call. The consumer now has an additional 2 minutes to finish processing before the message becomes visible again.

**Verification:**
No direct output. Verify by attempting to receive from the queue — the message should not appear for 120 seconds.

---

### Step 15 — Update Queue Attributes

Modify an existing queue's configuration without recreating it.

```bash
awslocal sqs set-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attributes '{"VisibilityTimeout": "90"}'
```

**What this does:**
Updates the default visibility timeout from 60 to 90 seconds. This affects all future `receive-message` calls that do not specify their own `--visibility-timeout` override.

**Verification:**

```bash
awslocal sqs get-queue-attributes \
  --queue-url http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue \
  --attribute-names VisibilityTimeout
```

**Expected Output:**

```json
{
    "Attributes": {
        "VisibilityTimeout": "90"
    }
}
```

---

### Step 16 — List All Queues (Full Audit)

```bash
awslocal sqs list-queues
```

**What this does:**
Returns the URLs of all SQS queues in the LocalStack account.

**Expected Output:**

```json
{
    "QueueUrls": [
        "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-dlq",
        "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/order-processing-queue",
        "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-dlq.fifo",
        "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo"
    ]
}
```

### Filter by Prefix

```bash
awslocal sqs list-queues \
  --queue-name-prefix payment
```

**Expected Output:**

```json
{
    "QueueUrls": [
        "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-dlq.fifo",
        "http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/payment-processing-queue.fifo"
    ]
}
```

---

## Execution Summary

| Step | Part | Action | Resource / Operation |
|---|---|---|---|
| 1 | A | Create DLQ | `order-processing-dlq` |
| 2 | A | Get DLQ ARN | ARN for redrive policy |
| 3 | A | Create Standard Queue | `order-processing-queue` (with redrive) |
| 4 | A | Send Message | Single message with attributes |
| 5 | A | Receive Message | Long polling + all attributes |
| 6 | A | Delete Message | Acknowledge processing |
| 7 | A | Send Batch | 3 messages in one API call |
| 8 | A | Purge Queue | Remove all messages |
| 9 | B | Create FIFO DLQ | `payment-processing-dlq.fifo` |
| 10 | B | Create FIFO Queue | `payment-processing-queue.fifo` (with redrive) |
| 11 | B | Send FIFO Messages | 3 ordered messages in group |
| 12 | B | Receive FIFO Message | Verify ordering guarantee |
| 13 | C | Tag Queues | Environment + Service tags |
| 14 | C | Change Visibility | Extend processing time |
| 15 | C | Update Attributes | Modify queue config |
| 16 | C | List All Queues | Full audit + prefix filter |

---
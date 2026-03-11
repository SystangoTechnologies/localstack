# SQS — Simple Queue Service — Service Flow & Architecture

---

## 1. Purpose of SQS

Amazon Simple Queue Service (SQS) is a fully managed **message queuing service** that enables asynchronous, decoupled communication between distributed system components.

Its core responsibilities:

- **Decoupling** — Producers and consumers operate independently. A producer sends messages without knowing if or when a consumer will process them.
- **Buffering** — Absorbs traffic spikes by holding messages until consumers are ready.
- **Reliability** — Messages are persisted across multiple availability zones. A message is never lost once accepted by SQS.
- **At-least-once delivery** — SQS guarantees every message is delivered at least once (Standard Queue) or exactly once (FIFO Queue).

### Why SQS Matters in Architecture

Without SQS, a synchronous system looks like this:

```
Client → API Gateway → Lambda → DynamoDB
                         │
              If DynamoDB is slow or down,
              the entire chain fails and
              the client gets an error.
```

With SQS, the system becomes resilient:

```
Client → API Gateway → Lambda (Producer) → SQS Queue → Lambda (Consumer) → DynamoDB
                         │                                    │
              Returns 202 Accepted                   Processes at its
              immediately.                           own pace. Retries
              Client is not blocked.                 automatically on failure.
```

---

## 2. SQS Queue Types — Deep Comparison

SQS offers two fundamentally different queue types. Choosing the right one is a critical design decision.

### Standard Queue

```
Producer A ──┐                    ┌── Consumer 1
Producer B ──┤   ┌───────────┐   ├── Consumer 2
Producer C ──┴──►│ Standard  │──►├── Consumer 3
                 │   Queue   │   └── Consumer N
                 └───────────┘
                 
 • Best-effort ordering (messages MAY arrive out of order)
 • At-least-once delivery (messages MAY be delivered more than once)
 • Nearly unlimited throughput
```

### FIFO Queue

```
Producer A ──┐                    
Producer B ──┤   ┌───────────┐   ┌── Consumer 1
Producer C ──┴──►│   FIFO    │──►│   (one at a time
                 │   Queue   │   │    per message group)
                 └───────────┘   └──
                 
 • Strict ordering (messages arrive in EXACT send order)
 • Exactly-once processing (no duplicates)
 • 300 messages/sec (3,000 with batching)
 • Queue name MUST end with .fifo
```

### When to Use Which

| Scenario | Queue Type | Reason |
|---|---|---|
| Event notifications | Standard | Order doesn't matter, throughput is critical |
| Log aggregation | Standard | Duplicate log lines are tolerable |
| Payment processing | FIFO | Order matters, duplicates are dangerous |
| Inventory updates | FIFO | Must process in sequence |
| Email sending | Standard | Slight reordering is acceptable |
| Chat message delivery | FIFO | Messages must arrive in order |

---

## 3. SQS Message Lifecycle — Deep Dive

Understanding the message lifecycle is essential. Every message passes through these states:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        SQS MESSAGE LIFECYCLE                            │
│                                                                         │
│  ┌──────────┐    ┌───────────┐    ┌──────────────┐    ┌─────────────┐  │
│  │ PRODUCED │───►│  IN-QUEUE  │───►│  IN-FLIGHT   │───►│  DELETED    │  │
│  │          │    │ (visible)  │    │ (invisible)  │    │ (gone)      │  │
│  └──────────┘    └───────────┘    └──────────────┘    └─────────────┘  │
│                        │                  │                             │
│                        │                  │  If consumer does NOT       │
│                        │                  │  delete within visibility   │
│                        │                  │  timeout:                   │
│                        │                  │                             │
│                        │                  ▼                             │
│                        │          ┌──────────────┐                     │
│                        │◄─────────│  RETURNED    │                     │
│                        │          │  TO QUEUE    │                     │
│                                   └──────────────┘                     │
│                                          │                             │
│                                          │  After maxReceiveCount      │
│                                          │  retries:                   │
│                                          ▼                             │
│                                   ┌──────────────┐                     │
│                                   │  DEAD-LETTER │                     │
│                                   │    QUEUE     │                     │
│                                   └──────────────┘                     │
└─────────────────────────────────────────────────────────────────────────┘
```

### State-by-State Breakdown

**PRODUCED:** The producer calls `send-message`. SQS accepts the message and returns a `MessageId` and `MD5OfMessageBody` for verification.

**IN-QUEUE (Visible):** The message sits in the queue, waiting for a consumer to poll it. The delay can be 0 seconds (immediate) or up to 15 minutes (`DelaySeconds`).

**IN-FLIGHT (Invisible):** A consumer calls `receive-message`. SQS returns the message and starts the **Visibility Timeout** clock. During this window, no other consumer can see the message. The consumer must process it and call `delete-message` before the timeout expires.

**DELETED:** The consumer calls `delete-message` with the `ReceiptHandle`. The message is permanently removed from the queue.

**RETURNED TO QUEUE:** If the consumer fails to delete the message before the Visibility Timeout expires, SQS makes the message visible again for another consumer to pick up.

**DEAD-LETTER QUEUE (DLQ):** After the message has been received (and returned) `maxReceiveCount` times, SQS moves it to the configured DLQ for manual inspection or alerting.

---

## 4. Key SQS Attributes — Explained

| Attribute | Default | Range | What It Controls |
|---|---|---|---|
| `VisibilityTimeout` | 30 sec | 0 sec – 12 hours | How long a message is invisible after being received |
| `MessageRetentionPeriod` | 345600 sec (4 days) | 60 sec – 1,209,600 sec (14 days) | How long an unprocessed message stays in the queue before auto-deletion |
| `MaximumMessageSize` | 262144 bytes (256 KB) | 1,024 – 262,144 bytes | Max size of a single message body |
| `DelaySeconds` | 0 | 0 – 900 sec (15 min) | How long new messages are invisible before becoming available |
| `ReceiveMessageWaitTimeSeconds` | 0 (short polling) | 0 – 20 sec | Long polling wait time — reduces empty responses and API costs |
| `RedrivePolicy` | None | JSON | Configures DLQ (target ARN + maxReceiveCount) |

### Visibility Timeout — The Most Misunderstood Concept

```
Time ──────────────────────────────────────────────────────►

Consumer receives message          Visibility Timeout expires
        │                                    │
        ▼                                    ▼
  ┌─────┬────────────────────────────────────┬──────┐
  │     │◄──── Message is INVISIBLE ────────►│      │
  │     │      (only this consumer can       │      │
  │     │       process it)                  │      │
  │     │                                    │      │
  │     │  Consumer must call delete-message │      │
  │     │  within this window                │      │
  └─────┴────────────────────────────────────┴──────┘
                                             │
                                    If not deleted:
                                    message becomes visible
                                    again for other consumers
```

**Best practice:** Set VisibilityTimeout to **6x your average processing time**. If your Lambda takes 10 seconds on average, set it to 60 seconds.

### Short Polling vs Long Polling

**Short polling (default):** SQS checks a subset of servers, returns immediately (possibly empty). Costs more due to frequent API calls returning empty responses.

**Long polling (`ReceiveMessageWaitTimeSeconds` > 0):** SQS waits up to 20 seconds for a message to arrive before returning. Reduces costs and provides more consistent throughput.

```
Short Polling:                          Long Polling:
  receive → empty                        receive ────────────────► message!
  receive → empty                        (waits up to 20 sec)
  receive → empty                        
  receive → message!                     Much fewer API calls.
  (many wasted API calls)               
```

---

## 5. Dead-Letter Queue (DLQ) — Failure Handling

A DLQ is a separate SQS queue where messages are sent after repeated processing failures.

```
Main Queue                              Dead-Letter Queue
┌──────────────────┐                    ┌──────────────────┐
│                  │  after N failed    │                  │
│  Msg fails to    │  receive attempts  │  Msg lands here  │
│  be processed    │ ─────────────────► │  for inspection  │
│  (returned to    │  (maxReceiveCount) │                  │
│   queue N times) │                    │  Alert ops team  │
│                  │                    │  Manual replay   │
└──────────────────┘                    └──────────────────┘
```

### DLQ Configuration (RedrivePolicy)

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:000000000000:order-processing-dlq",
  "maxReceiveCount": 3
}
```

This means: if a message is received 3 times without being deleted, move it to the DLQ.

### DLQ Best Practices

- **Always configure a DLQ** — Without it, failing messages are silently discarded after the retention period.
- **Set maxReceiveCount between 2–5** — Too low = messages move to DLQ on transient failures. Too high = poison messages block the queue.
- **Monitor DLQ depth** — A growing DLQ indicates a systemic processing issue.
- **DLQ retention should be ≥ main queue** — So you don't lose messages in the DLQ before investigating them.

---

## 6. SQS in LocalStack

| Aspect | LocalStack Behavior |
|---|---|
| **Queue URL Format** | `http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/{queue-name}` |
| **Alternate URL** | `http://localhost:4566/000000000000/{queue-name}` |
| **FIFO Queues** | Fully supported (name must end in `.fifo`) |
| **DLQ (RedrivePolicy)** | Supported — messages are routed to DLQ after maxReceiveCount |
| **Message Attributes** | Fully supported |
| **Delay Queues** | Supported — DelaySeconds is honored |
| **Long Polling** | Supported — ReceiveMessageWaitTimeSeconds works as expected |
| **Visibility Timeout** | Supported — messages return to queue after timeout |
| **Purge Queue** | Supported |
| **Message Size Limit** | 256 KB (same as AWS) |
| **Batch Operations** | `send-message-batch`, `delete-message-batch` supported |
| **Tags** | Supported |

> **Key Note:** LocalStack SQS behaves very closely to real AWS. Unlike IAM, SQS attributes **are actively enforced** — visibility timeouts, delay seconds, long polling, and DLQ routing all function as expected.

---

## 7. Request / Response Flow

<!-- Placeholder: Insert architecture diagram here -->

### 7.1 — Send and Receive Flow (Standard Queue)

```
Producer (Lambda / CLI / Application)
    │
    │  aws sqs send-message --queue-url <url> --message-body "order-123"
    ▼
┌─────────────────────────────────────────────┐
│              SQS Standard Queue              │
│                                              │
│  1. Accept message                           │
│  2. Assign MessageId (UUID)                  │
│  3. Calculate MD5 of body                    │
│  4. Apply DelaySeconds (if configured)       │
│  5. Store durably                            │
│  6. Return MessageId + MD5 to producer       │
└──────────────────┬──────────────────────────┘
                   │
                   │  Message is now IN-QUEUE (visible)
                   │
                   ▼
Consumer (Lambda / CLI / Application)
    │
    │  aws sqs receive-message --queue-url <url>
    ▼
┌─────────────────────────────────────────────┐
│              SQS Returns Message             │
│                                              │
│  {                                           │
│    "MessageId": "uuid-1234",                 │
│    "ReceiptHandle": "AQEBz...",              │
│    "Body": "order-123",                      │
│    "MD5OfBody": "abc123..."                  │
│  }                                           │
│                                              │
│  VisibilityTimeout clock STARTS NOW          │
└──────────────────┬──────────────────────────┘
                   │
                   │  Consumer processes message...
                   │
                   ▼
    │  aws sqs delete-message --receipt-handle "AQEBz..."
    │
    ▼
Message permanently removed from queue ✓
```

### 7.2 — FIFO Queue with Message Groups

```
Producer sends 3 messages with MessageGroupId = "order-group-A"
    │
    │  Message 1: "create-order"    (SequenceNumber: 1)
    │  Message 2: "process-payment" (SequenceNumber: 2)
    │  Message 3: "ship-order"      (SequenceNumber: 3)
    ▼
┌─────────────────────────────────────────────┐
│              SQS FIFO Queue                  │
│                                              │
│  Messages stored in STRICT order             │
│  per MessageGroupId                          │
│                                              │
│  Group "order-group-A":  [1] → [2] → [3]    │
│  Group "order-group-B":  [4] → [5]          │
│                                              │
│  Each group is processed independently       │
│  but within a group, order is guaranteed     │
└──────────────────────────────────────────────┘
                   │
                   ▼
Consumer receives Message 1 first, ALWAYS.
Cannot receive Message 2 until Message 1 is deleted.
```

### 7.3 — Dead-Letter Queue Routing

```
Main Queue (maxReceiveCount = 3)
    │
    │  Attempt 1: Consumer receives → fails to delete → returns to queue
    │  Attempt 2: Consumer receives → fails to delete → returns to queue
    │  Attempt 3: Consumer receives → fails to delete → MOVED TO DLQ
    │
    ▼
Dead-Letter Queue
    │
    │  Message sits here for inspection
    │  Ops team is alerted
    │  Manual investigation / replay
    ▼
```

---

## 8. SQS Message Attributes

Messages can carry metadata beyond the body:

```
┌─────────────────────────────────────────┐
│           SQS Message                    │
│                                          │
│  Body: "order-123"                       │
│                                          │
│  Message Attributes (custom metadata):   │
│  ├── "OrderType"   → "premium"           │
│  ├── "Priority"    → "high"              │
│  └── "Source"      → "web-checkout"      │
│                                          │
│  System Attributes (set by SQS):         │
│  ├── MessageId                           │
│  ├── ReceiptHandle                       │
│  ├── ApproximateReceiveCount             │
│  ├── SentTimestamp                       │
│  └── ApproximateFirstReceiveTimestamp    │
└─────────────────────────────────────────┘
```

Message attributes are useful for routing, filtering, and processing decisions without parsing the message body.

---

## 9. Integration with Other AWS Services

SQS is the most common integration point in event-driven architectures. The table focuses on how SQS connects with the services in this guide.

| Service | Direction | How It Connects |
|---|---|---|
| **Lambda** (as consumer) | SQS → Lambda | Lambda polls SQS via Event Source Mapping. SQS triggers Lambda automatically when messages arrive. |
| **Lambda** (as producer) | Lambda → SQS | Lambda calls `sqs:SendMessage` to enqueue work for downstream processing. |
| **SNS** | SNS → SQS | SNS subscription delivers published messages to SQS (fan-out pattern). |
| **API Gateway** | API GW → SQS | API Gateway can push messages to SQS directly (AWS integration type, no Lambda needed). |
| **DynamoDB Streams** | DynamoDB → Lambda → SQS | DynamoDB changes trigger Lambda, which enqueues messages in SQS. |

---

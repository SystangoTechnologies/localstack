# SNS — Simple Notification Service — Service Flow & Architecture

---

## 1. Purpose of SNS

Amazon Simple Notification Service (SNS) is a fully managed **publish/subscribe (pub/sub) messaging service** that enables one-to-many message distribution.

Its core responsibilities:

- **Fan-out** — A single published message is delivered to multiple subscribers simultaneously.
- **Decoupling** — Publishers have zero knowledge of who or what is subscribing.
- **Push delivery** — SNS actively pushes messages to subscribers (unlike SQS where consumers poll).
- **Protocol diversity** — A single topic can deliver to SQS queues, Lambda functions, HTTP endpoints, email addresses, and SMS — all at once.
- **Message filtering** — Subscribers can receive only the messages they care about using filter policies.

### SNS vs SQS — The Fundamental Difference

This is the most important distinction to understand:

```
SQS = PULL model (Queue)              SNS = PUSH model (Topic)
─────────────────────────              ─────────────────────────

Producer → Queue → Consumer            Publisher → Topic ──► Subscriber A
                    │                                    ├──► Subscriber B
           Consumer pulls               SNS pushes      ├──► Subscriber C
           when ready                   immediately      └──► Subscriber D

One message → One consumer             One message → ALL subscribers
(competing consumers)                   (fan-out)

Messages persist until deleted          Messages are transient
                                        (no persistence after delivery)
```

**Key insight:** SQS holds messages until someone asks for them. SNS delivers messages the instant they are published — if a subscriber is down, the message may be lost (unless the subscriber is an SQS queue, which provides durability).

---

## 2. SNS Topic Types — Deep Comparison

### Standard Topic

```
Publisher ──► Standard Topic ──► Subscriber A (SQS)
                              ├──► Subscriber B (Lambda)
                              ├──► Subscriber C (HTTP)
                              └──► Subscriber D (Email)

 • Best-effort ordering
 • At-least-once delivery
 • Nearly unlimited throughput
 • Supports ALL subscription protocols
```

### FIFO Topic

```
Publisher ──► FIFO Topic ──► Subscriber A (SQS FIFO only)
                          └──► Subscriber B (SQS FIFO only)

 • Strict ordering per message group
 • Exactly-once delivery
 • 300 messages/sec (3,000 with batching)
 • Topic name MUST end with .fifo
 • ONLY supports SQS FIFO subscriptions
```

### When to Use Which

| Scenario | Topic Type | Reason |
|---|---|---|
| Notify multiple services about an event | Standard | Needs diverse protocol support |
| Send alerts via email + Slack webhook | Standard | Requires HTTP + email protocols |
| Order-sensitive event distribution | FIFO | Must maintain message sequence |
| Fan-out to multiple FIFO queues | FIFO | Preserves order across all subscribers |
| Broadcast notifications | Standard | Throughput is critical |
| Financial transaction events | FIFO | Order and deduplication matter |

---

## 3. SNS Subscription Protocols — Complete Reference

SNS supports multiple delivery protocols. Each subscriber specifies how it wants to receive messages.

| Protocol | Endpoint Format | Confirmation Required | Use Case |
|---|---|---|---|
| `sqs` | SQS Queue ARN | Auto-confirmed in same account | Most common — durable message fan-out |
| `lambda` | Lambda Function ARN | Auto-confirmed in same account | Trigger serverless processing |
| `http` | `http://example.com/webhook` | Must confirm via token | Webhook integrations |
| `https` | `https://example.com/webhook` | Must confirm via token | Secure webhook integrations |
| `email` | `user@example.com` | Must click confirmation link | Human notifications |
| `email-json` | `user@example.com` | Must click confirmation link | Structured email (JSON body) |
| `sms` | Phone number (`+1234567890`) | No confirmation needed | Text message alerts |
| `application` | Platform endpoint ARN | No confirmation needed | Mobile push notifications |

### Confirmation Flow

```
Publisher creates subscription
    │
    ▼
SNS sends confirmation request to endpoint
    │
    ├── SQS / Lambda (same account): Auto-confirmed ✓
    │
    ├── HTTP / HTTPS: SNS sends POST with SubscribeURL
    │   │             Endpoint must GET the SubscribeURL to confirm
    │   ▼
    │   Subscription becomes ACTIVE
    │
    └── Email: SNS sends email with confirmation link
        │     Recipient must click link to confirm
        ▼
        Subscription becomes ACTIVE

Until confirmed, the subscription status is "PendingConfirmation"
and NO messages are delivered.
```

---

## 4. SNS Message Flow — Deep Dive

### 4.1 — Standard Publish Flow

```
Publisher (Lambda / CLI / Application)
    │
    │  aws sns publish --topic-arn <arn> --message "order created"
    ▼
┌─────────────────────────────────────────────────────────┐
│                    SNS Standard Topic                     │
│                                                           │
│  1. Accept message                                        │
│  2. Assign MessageId (UUID)                               │
│  3. Evaluate each subscription's filter policy            │
│  4. For matching subscriptions:                           │
│     ├── Format message per protocol                       │
│     ├── Apply delivery policy (retries, backoff)          │
│     └── Push to endpoint                                  │
│  5. Return MessageId to publisher                         │
└────────┬──────────────┬───────────────┬──────────────────┘
         │              │               │
         ▼              ▼               ▼
    SQS Queue      Lambda Fn       HTTP Endpoint
    (enqueued)     (invoked)       (POST request)
```

### 4.2 — Fan-Out Pattern (SNS → Multiple SQS Queues)

This is the most important architectural pattern involving SNS. A single publish delivers to multiple queues for independent processing.

```
                         ┌─────────────────────┐
                    ┌───►│ order-processing-q   │──► Order Service
                    │    └─────────────────────┘
                    │
Order Event ──► SNS │    ┌─────────────────────┐
  (publish)    Topic├───►│ inventory-update-q   │──► Inventory Service
                    │    └─────────────────────┘
                    │
                    │    ┌─────────────────────┐
                    └───►│ notification-q       │──► Notification Service
                         └─────────────────────┘

One publish → Three independent processing pipelines
Each queue processes at its own pace
If one service is down, others are unaffected
```

**Why this matters:** Without fan-out, you would need the publisher to know about every downstream service and send separate messages to each. With SNS, the publisher sends once, and SNS handles distribution. Adding a new consumer means adding a subscription — zero publisher changes.

### 4.3 — Message with Attributes Flow

```
Publisher sends message with attributes:
    │
    │  Message Body: "New order created"
    │  Message Attributes:
    │    orderType = "premium"
    │    region    = "us-west"
    │    amount    = 599.99
    ▼
┌─────────────────────────────────────────────────────────┐
│                      SNS Topic                           │
│                                                           │
│  Subscription A: Filter = {"orderType": ["premium"]}      │
│  ──► MATCH ✓ → Delivers message                          │
│                                                           │
│  Subscription B: Filter = {"orderType": ["standard"]}     │
│  ──► NO MATCH ✗ → Skips delivery                         │
│                                                           │
│  Subscription C: No filter policy                         │
│  ──► DELIVERS ALL ✓ → Receives everything                │
└─────────────────────────────────────────────────────────┘
```

---

## 5. Message Filtering — Deep Dive

Message filtering is one of the most powerful and underutilized SNS features. It allows subscribers to receive only relevant messages without any publisher-side logic.

### Filter Policy Anatomy

A filter policy is a JSON document attached to a **subscription** (not the topic). It defines which message attributes must match for delivery.

```json
{
  "orderType": ["premium", "enterprise"],
  "region": ["us-east", "us-west"],
  "amount": [{"numeric": [">=", 100]}]
}
```

**This means:** Deliver only if `orderType` is "premium" OR "enterprise", AND `region` is "us-east" OR "us-west", AND `amount` is >= 100. All top-level keys use AND logic. Values within an array use OR logic.

### Filter Policy Operators

| Operator | Syntax | Example | Matches |
|---|---|---|---|
| Exact match | `["value"]` | `{"color": ["red"]}` | color = "red" |
| Multiple values (OR) | `["a", "b"]` | `{"size": ["S", "M"]}` | size = "S" or "M" |
| Prefix | `[{"prefix": "v"}]` | `{"version": [{"prefix": "v2"}]}` | version starts with "v2" |
| Numeric exact | `[{"numeric": ["=", 100]}]` | `{"price": [{"numeric": ["=", 100]}]}` | price == 100 |
| Numeric range | `[{"numeric": [">=", 10, "<=", 100]}]` | `{"age": [{"numeric": [">=", 18]}]}` | age >= 18 |
| Exists | `[{"exists": true}]` | `{"color": [{"exists": true}]}` | Attribute "color" is present |
| Not exists | `[{"exists": false}]` | `{"error": [{"exists": false}]}` | Attribute "error" is absent |

### Filter Policy Scope

Filters can apply to two scopes:

```
FilterPolicyScope: "MessageAttributes"  (default)
  → Filters on message attributes (key-value metadata)
  → Publisher must set attributes explicitly

FilterPolicyScope: "MessageBody"
  → Filters on the JSON body content directly
  → No need to set separate attributes
  → Message body MUST be valid JSON
```

---

## 6. SNS Delivery Policies and Retry Behavior

When SNS fails to deliver a message, it retries based on the delivery policy.

### Default Retry Policy (HTTP/HTTPS)

```
Delivery attempt 1 (immediate)
    │ FAIL
    ▼
Retry phase 1: 3 retries, 1 sec apart (no backoff)
    │ FAIL
    ▼
Retry phase 2: 10 retries, exponential backoff (1s → 2s → 4s → ... → 20s cap)
    │ FAIL
    ▼
Retry phase 3: 10 retries, 20 sec apart (max backoff)
    │ FAIL
    ▼
Message dropped (or sent to DLQ if configured)

Total: 24 delivery attempts over ~1 hour
```

### Delivery Guarantees by Protocol

| Protocol | Durability | What Happens on Failure |
|---|---|---|
| SQS | **Durable** — message persists in queue | SQS accepts immediately; never lost |
| Lambda | **Retried** — SNS retries on invocation failure | Up to 3 retries by default |
| HTTP/HTTPS | **Best effort** — retried per delivery policy | Up to 24 retries, then dropped |
| Email | **Best effort** — no retry | If mail server rejects, message is lost |
| SMS | **Best effort** — carrier dependent | No guaranteed delivery |

> **Best Practice:** For critical messages, always include at least one SQS subscription as a durable backup, even if other protocols are the primary consumers.

---

## 7. SNS in LocalStack

| Aspect | LocalStack Behavior |
|---|---|
| **Topic ARN Format** | `arn:aws:sns:us-east-1:000000000000:{topic-name}` |
| **FIFO Topics** | Supported (name must end in `.fifo`) |
| **Subscription Protocols** | `sqs`, `lambda`, `http`, `https`, `email`, `email-json` supported |
| **Subscription Confirmation** | SQS and Lambda auto-confirm. HTTP/email may behave differently than AWS. |
| **Message Filtering** | Filter policies are stored and evaluated on delivery |
| **Message Attributes** | Fully supported |
| **Publish to Topic** | Fully supported |
| **Publish Batch** | Supported (`publish-batch`) |
| **Raw Message Delivery** | Supported (`RawMessageDelivery` attribute on subscription) |
| **Tags** | Supported |
| **DLQ for Subscriptions** | Configurable via `RedrivePolicy` on subscription |
| **SMS Delivery** | Simulated — message is logged but not actually sent |

> **Key Note:** LocalStack SNS actively pushes messages to SQS subscribers. If you publish to a topic with an SQS subscription, the message appears in the queue immediately — this is real, functional pub/sub behavior, not just metadata storage.

---

## 8. Raw Message Delivery

By default, SNS wraps the original message in an SNS envelope before delivering to SQS:

```
Default delivery (wrapped):
{
  "Type": "Notification",
  "MessageId": "...",
  "TopicArn": "arn:aws:sns:...",
  "Subject": "...",
  "Message": "your actual message here",    ◄── buried inside
  "Timestamp": "...",
  "SignatureVersion": "...",
  "Signature": "...",
  "UnsubscribeURL": "..."
}

Raw message delivery (unwrapped):
"your actual message here"                   ◄── clean, direct
```

**When to enable raw delivery:**
- SQS consumers that expect clean JSON payloads.
- Lambda consumers that don't want to unwrap the SNS envelope.
- Any consumer where the envelope metadata is unnecessary overhead.

---

## 9. SNS + SQS Fan-Out — The Most Important Pattern

This pattern is so common it deserves its own section.

```
┌──────────────────────────────────────────────────────────────┐
│                    THE FAN-OUT PATTERN                        │
│                                                               │
│                    ┌─────────────┐                            │
│              ┌────►│  SQS Queue  │──► Consumer A              │
│              │     │  (orders)   │   (processes orders)       │
│              │     └─────────────┘                            │
│              │                                                │
│  Publisher ──┤     ┌─────────────┐                            │
│  (one call)  ├────►│  SQS Queue  │──► Consumer B              │
│              │     │  (analytics)│   (updates dashboards)     │
│              │     └─────────────┘                            │
│              │                                                │
│              │     ┌─────────────┐                            │
│              └────►│  SQS Queue  │──► Consumer C              │
│                    │  (audit)    │   (writes audit log)       │
│                    └─────────────┘                            │
│                                                               │
│  Benefits:                                                    │
│  ✓ Publisher sends ONE message                                │
│  ✓ Each consumer gets its own copy                            │
│  ✓ Each consumer processes independently                     │
│  ✓ Adding new consumers = new subscription (zero code change) │
│  ✓ SQS provides durability (messages persist until processed) │
│  ✓ Each queue can have its own DLQ and retry policy           │
└──────────────────────────────────────────────────────────────┘
```

---

## 10. Integration with Other AWS Services

| Service | Direction | How It Connects |
|---|---|---|
| **SQS** | SNS → SQS | Most common. SNS pushes messages to SQS for durable, decoupled processing. |
| **Lambda** | SNS → Lambda | SNS invokes Lambda directly on publish. No polling required. |
| **API Gateway** | API GW → SNS | API Gateway can publish to SNS directly (AWS integration type). |
| **CloudWatch** | SNS → (Alarms) | CloudWatch Alarms use SNS to send notifications when thresholds are breached. |
| **S3** | S3 → SNS | S3 event notifications (object created/deleted) can publish to SNS topics. |

---